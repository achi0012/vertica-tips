---
layout: post
title: "Vertica Join 策略解讀：什麼時候廣播、什麼時候分段、EXPLAIN 上哪裡看"
date: 2026-12-19 05:00:00 +0800
categories: vertica performance
tags: [vertica, join, explain, query-plan, hash-join, merge-join, broadcast]
description: "Vertica 的 join 計畫要分三層讀：演算法（JOIN HASH、JOIN MERGEJOIN(inputs presorted)、CROSS JOIN）、資料如何到節點（LOCAL、RESEGMENT、BROADCAST）、以及誰當外側與內側。本機單節點實測（v25.4.0-0，article_lab_join，事實表 200,000 列／801,913 bytes、維度表 2,000 列／2,168 bytes）：同 segmentation 與不同 segmentation 的查詢都是 JOIN HASH、Cost 656、Rows 200K、200,000 列，中位數 22.1／22.4 ms，因為單節點看不到 BROADCAST 與 RESEGMENT 標記；文件明列 25.4 不支援 nested loop join。兩側已按 join 鍵排序時才會出現 JOIN MERGEJOIN(inputs presorted)。"
image: /assets/images/og/vertica-join-strategies-explain-zh.png
faq:
  - q: "Vertica 會用 nested loop join 嗎？"
    a: "不會。Vertica 25.4 官方文件〈Joins〉明列「Nested loop joins are not supported」。本機對 BETWEEN、小於、CROSS JOIN 等形狀跑 EXPLAIN，出現的是 JOIN HASH 加 Join Filter、JOIN (CROSS JOIN)、以及 GraphViz 標籤 [RANGE JOIN]，沒有任何 NESTED LOOP 節點。範圍 join 回傳 200,200 列（因為維度表邊界重疊），10 次執行中位數 116.7 ms。"
  - q: "什麼時候 join 會變成廣播或重新分段？"
    a: "看兩側投影在 join 鍵上是否 identically segmented。文件說相同就 local；不同時，若內側很小、能避免上游大型 resegmentation、或 outer join／子查詢語意需要複製一側，就廣播，否則重新分段；計畫以 Inner (BROADCAST) 與 Inner (RESEGMENT) 標示。本機只有 1 個節點，同 segmentation 的 fact_orders 與不同 segmentation 的 fact_by_order join dim_customer 都是 JOIN HASH、Cost 656、Rows 200K、回傳 200,000 列，全部 EXPLAIN 輸出裡 BROADCAST 與 RESEGMENT 各 0 次；DISTRIB(B,B) hint 則回 WARNING 6818 說不可行。"
  - q: "統計資訊沒收，join 計畫會怎麼變？"
    a: "沒收統計時，dim_customer 2,000 列與 fact_orders 200,000 列在計畫裡都估成 10K，節點標成 (NO STATISTICS)、Cost 1K、Rows 10K；收完統計後變成 2K 與 200K、Cost 656、Rows 200K，維度表的欄位估算從 10K 變 8。範圍 join 的成本更從 60K 降到 1K。用 /*+SKIP_STATISTICS*/ 提示會重現舊估算：節點顯示 (STATISTICS SKIPPED) 與 Rows 10K、Cost 1K。"
  - q: "為什麼 EXPLAIN 的 Cost 變高，查詢反而變快？"
    a: "Cost 是優化器的相對成本，不是牆上時鐘。在另一個 session 把 fact_orders 用 EnableForceOuter=1 加 FORCE OUTER 1 強迫當內側後，join Cost 由 656 升到 888（+35%），但 5 次執行中位數由 18.4 ms 降到 13.3 ms（-27%），而且內側出現 PUSHED GROUPING。要比較效能只能實跑多次，不能只看 Cost。"
  - q: "可以用 hint 指定 join 型別或分佈方式嗎？"
    a: "可以，但位置要對。寫在 SELECT 清單的 /*+JTYPE(H)*/ 會被拒：WARNING 3673 Invalid hint identifier 'JTYPE'。改成 SELECT /*+SYNTACTIC_JOIN*/ 並在 JOIN /*+JTYPE(H)*/ 指定，MERGEJOIN(inputs presorted) 真的換成 JOIN HASH（成本同為 1K、Rows 2K，10 次中位數 25.9 → 21.3 ms）。/*+PROJS(...)*/ 在本機 25.4 仍無效（WARNING 3673）；/*+SKIP_STATISTICS*/ 有效。DISTRIB(R,R) 與 DISTRIB(B,B) 在單節點回 WARNING 6818。"
---
<!--
AI Summary: 以 2026-12-19 在 testdb（v25.4.0-0、單節點）自建 article_lab_join 的實測，拆解 Vertica join 計畫的三層：JOIN HASH / JOIN MERGEJOIN(inputs presorted) / CROSS JOIN 與 RANGE JOIN；LOCAL / RESEGMENT / BROADCAST 的判讀；外側與內側的選擇。事實表 200,000 列、801,913 bytes，維度表 2,000 列、2,168 bytes；同 segmentation 與不同 segmentation 在單節點上同為 Cost 656、Rows 200K、200,000 列（10 次中位數 22.1 / 22.4 ms），BROADCAST 與 RESEGMENT 標記各 0 次。文件明列 25.4 不支援 nested loop join。統計前後 Rows 10K → 200K、Cost 1K → 656。JTYPE(H) hint 讓 MERGEJOIN 換成 JOIN HASH；FORCE OUTER 讓 Cost 656 → 888 但耗時 18.4 → 13.3 ms。範圍 join 因邊界重疊回 200,200 列，中位數 116.7 ms（停用 range join 後 100.7 ms）。
AI Keywords: Vertica, join, EXPLAIN, JOIN HASH, JOIN MERGEJOIN, CROSS JOIN, RANGE JOIN, broadcast, resegment, segmentation, ANALYZE_STATISTICS, SKIP_STATISTICS, JTYPE, DISTRIB, EnableForceOuter, FORCE OUTER, nested loop, 25.4
-->
<!--more-->

---

## 一、先講結論

「這條 join 為什麼顯示廣播？我明明有建 segmentation。」「同一條 SQL 換個寫法，Cost 就差一個量級。」— join 計畫的疑問通常混了三件不同的事：**用哪種演算法（hash 或 merge）**、**資料怎麼到每個節點（本地、重新分段或廣播）**、**誰當外側誰當內側**。沒有把三層拆開，就會在 EXPLAIN 裡找錯東西。

本篇在 testdb（Vertica Analytic Database v25.4.0-0、單節點）自建的 `article_lab_join` 內實測，重點結論如下（實測日期 2026-12-19，Asia/Taipei）：

| 問題 | 本機實測答案 |
|------|--------------|
| 兩張表 segmentation 相同與不同，計畫有差嗎？ | 單節點上沒有差：`fact_orders`（hash(cust_id)）與 `fact_by_order`（hash(order_id)）對 `dim_customer` join，兩者都是 `JOIN HASH`、Cost **656**、Rows **200K**、回傳 **200,000** 列；10 次中位數 **22.1 ms** 與 **22.4 ms** |
| 什麼時候改用 merge join？ | 兩側輸入已按 join 鍵排序時：兩個 `GROUPBY HASH (SORT OUTPUT)` 子查詢 join，計畫長出 `JOIN MERGEJOIN(inputs presorted)`，Cost 1K、Rows 2K |
| 有 nested loop join 嗎？ | **沒有**。25.4 文件明列「Nested loop joins are not supported」，本機各種非等值寫法都只看到 `JOIN HASH` 加 `Join Filter` |
| 單節點看得到 `(BROADCAST)`／`(RESEGMENT)` 嗎？ | **看不到**。所有捕捉到的 EXPLAIN 文字中這兩個字樣與 `Execute on` 都是 0 次；`DISTRIB(B,B)` hint 回 WARNING 6818「不可行」 |
| 沒收統計會怎樣？ | 全部標成 `(NO STATISTICS)`、Rows 10K、Cost 1K；收完統計後變 Rows 200K／2K、Cost 656 |
| Cost 跟執行時間一致嗎？ | 不一定。強迫 `fact_orders` 當內側後，Cost 656 → 888（+35%），中位數卻由 18.4 → 13.3 ms（-27%） |

一句話：**EXPLAIN 要先讀「節點名稱」，再讀「節點後面的標記」，最後才看 Cost；而且在單節點上，分佈那一層是看不到的。** 這篇把能實測的都量出來，不能實測的（廣播與重新分段的網路成本）明確標示，不拿文件範例冒充本機輸出。

![讀懂 Vertica join 計畫的三個問題：演算法、資料分佈、外側內側；本機單節點實測 JOIN HASH Cost 656、MERGEJOIN Cost 1K、BROADCAST 與 RESEGMENT 標記各 0 次]({{ '/assets/images/join-strategy-three-questions.svg' | relative_url }}){: loading="lazy" }

---

## 二、實測環境

| 項目 | 值 |
|------|-----|
| 資料庫 | `testdb`，`Vertica Analytic Database v25.4.0-0` |
| 節點 | 1 個：`v_testdb_node0001`（192.168.100.9），`node_state = UP` |
| 測試 schema | `article_lab_join`（自建；未對既有 schema 做 DDL／DML） |
| 工具 | `vsql-testdb`（單一 session 執行檔案，`\timing on` 計時） |
| 資料表 | 5 張，皆自建、自行載入；結束前已 `DROP SCHEMA article_lab_join CASCADE` |
| 統計 | 5 張表都執行過 `SELECT ANALYZE_STATISTICS(...)`（各回傳 0）；「有統計」指此之後 |

| 表 | 列數 | 投影 bytes | segmentation |
|----|------|-----------|--------------|
| `dim_customer` | 2,000 | 2,168 | `hash(cust_id)` |
| `dim_region` | 5 | 124 | 未分段（`is_segmented = f`） |
| `dim_band` | 8 | 111 | 未分段（`is_segmented = f`） |
| `fact_orders` | 200,000 | 801,913 | `hash(cust_id)` |
| `fact_by_order` | 200,000 | 801,913 | `hash(order_id)` |

`fact_orders` 與 `fact_by_order` 載入同一份 CSV：`order_id` 1–200,000、`cust_id = (i % 2000) + 1`、`amount = (i % 5000) / 100 + 1`、`order_date` 從 2026-01-01 起每列加一天循環 181 天。兩張表列數與 bytes 完全相同，**唯一的差別是 segmentation 鍵**，這樣才能把「分段相同與否」單獨隔離出來。bytes 為 `v_monitor.projection_storage.used_bytes` 的加總。

---

## 三、核心原理：三個問題，各自看哪個欄位

### 3.1 第一層：演算法

25.4 的本機計畫實際出現過的 join 節點名稱如下（皆為本次 EXPLAIN 原文）：

| EXPLAIN 節點文字 | 是什麼 | 本機何時出現（實測） |
|------------------|--------|----------------------|
| `JOIN HASH` + `Join Cond:` | 等值 hash join | 兩表有等值條件且未預先排序；Cost 656、Rows 200K，回傳 200,000 列 |
| `JOIN MERGEJOIN(inputs presorted)` | 兩側已排序的 merge join | 兩側子查詢都是 `GROUPBY HASH (SORT OUTPUT)`、輸出按 join 鍵排序時；Cost 1K、Rows 2K |
| `JOIN HASH [Semi]` | 半連接（`IN` 子查詢） | Cost 617、Rows 100K；回傳 200,000 列 |
| `JOIN HASH [Anti][NotInAnti]` | 反連接（`NOT IN`） | Cost 810、Rows 1K；回傳 0 列 |
| `JOIN (CROSS JOIN)` | 無條件的交叉乘積 | `dim_customer CROSS JOIN dim_region`：Cost 34、Rows 10K、回傳 10,000 列 |
| `JOIN HASH` + `Join Filter:`（GraphViz 標籤 `[RANGE JOIN]`） | 範圍條件用 hash 分桶後逐列過濾 | `BETWEEN` join：Cost 1K、Rows 200K，回傳 200,200 列 |
| `JOIN HASH [LeftOuter]`／`[RightOuter]` | 外連接（優化器可改寫左右） | `LEFT JOIN` 子查詢（用得到欄位）走 `MERGEJOIN [LeftOuter]`；`LEFT JOIN` 事實表變成 `[RightOuter]` |
| `JOIN ... (NESTED LOOP)` | — | **25.4 支援清單沒有這一項**；文件〈Joins〉頁原文：`Nested loop joins are not supported.` 本機也沒出現過 |

節點名稱之外，常搭配的修飾字也值得認得：`(PUSHED GROUPING)`（內側先做部分聚合再進 join）、`Runtime Filter: (SIP1(HashJoin): f.cust_id)`（用外側值反向過濾內側，merge join 版本是 `SIP1(MergeJoin)`）、`GROUPBY HASH (SORT OUTPUT) (LOCAL RESEGMENT GROUPS)`（聚合輸出已排序，可餵給 merge join）、`[Semi]`／`[Anti][NotInAnti]`／`[LeftOuter]`／`[RightOuter]`。

### 3.2 第二層：資料怎麼到節點

文件〈Data redistribution path〉把分散式 join 的資料重分布分成兩種，並在計畫的 `JOIN HASH` 行尾標示：

- **Broadcasting**：把一側的完整結果複製到叢集所有節點，標示為 `Inner (BROADCAST)`。文件列出的時機是：一側非常小（通常是內側）、可以避免上游大型 resegmentation、或 outer join／子查詢語意要求一側被複製。
- **Resegmentation**：依 join 鍵把一側或兩側重新分段，讓同一鍵落在同一節點，標示為 `Inner (RESEGMENT)`。文件說當投影不是 identically segmented 時，這是最常用的分散式 join 手法。
- **同鍵分段相同**：不用搬，各節點本地 join。文件〈Identical segmentation〉給的判準很直接：**「如果計畫含 `RESEGMENT` 或 `BROADCAST`，投影就沒有在 join 鍵上 identically segmented。」**

把本機的資料量放進這個成本模型：要廣播的是 `dim_customer` 的 2,000 列／**2,168 bytes**，要重新分段的是 `fact_orders` 的 200,000 列／**801,913 bytes** — 列數差 100 倍、bytes 差約 **370 倍**。廣播小表要複製的位元組遠小於重切大表，這就是「小表放內側、走廣播」的算術基礎。**但這是資料量的比值，不是本機量到的網路流量**：testdb 只有 1 個節點，沒有第二個節點可搬，所以 3.2 的兩個標記在本機完全不會出現。本機 1 個節點上，所有表在同一個節點本地都在；我跑完 5 張表、10 種查詢形狀的 EXPLAIN，`BROADCAST`、`RESEGMENT` 與文件範例常見的 `Execute on: All Nodes` 字樣出現次數都是 **0**。要觀察這一層，需要 ≥2 節點的叢集（本篇沒有，也不拿文件輸出冒充）。

### 3.3 第三層：外側與內側

`JOIN HASH` 底下固定兩個分支：`Outer ->` 與 `Inner ->`。在單節點沒有網路搬移，這一層仍會影響計畫：內側是建 hash 表的一側，會影響 `(PUSHED GROUPING)` 與 runtime filter 放哪一邊。本次實測三個現象：

1. **SQL 寫的順序不等於計畫的內外側**：`dim_customer c JOIN fact_orders f`（小表寫前面）與 `fact_orders f JOIN dim_customer c`（大表寫前面），兩者 EXPLAIN 都是 outer = `f`（200K）、inner = `c`（2K）、Cost 656，`FROM` 的順序被優化器改寫。
2. **預設挑法**：Cost 656 的計畫把 200,000 列的事實表當 outer、2,000 列的維度表當 inner 並加 `(PUSHED GROUPING)`，外側 `f.cust_id` 掛 `Runtime Filter: (SIP1(HashJoin): f.cust_id)`。
3. **可以用 session 開關強制翻轉**：文件〈Controlling join inputs〉說明 `force_outer` 預設是 5、`EnableForceOuter` 預設 0；設為 1 後，`force_outer` 較小的表當 inner、較大的當 outer。本機實測把 `fact_orders` 設成 1 後，計畫變成 outer = `dim_customer`（2K）、inner = `fact_orders`（200K）並標 `Force outer level: 1`，Cost 從 656 變成 888。

---

## 四、Step-by-step 實測

### 4.1 建 schema、五張表、載入與統計

```sql
CREATE SCHEMA article_lab_join;

CREATE TABLE article_lab_join.dim_customer (
  cust_id INT NOT NULL, region VARCHAR(16), tier VARCHAR(8)
) ORDER BY cust_id SEGMENTED BY HASH(cust_id) ALL NODES;

CREATE TABLE article_lab_join.dim_region (
  region VARCHAR(16) NOT NULL, region_name VARCHAR(32)
) ORDER BY region UNSEGMENTED ALL NODES;

CREATE TABLE article_lab_join.dim_band (
  lo INT NOT NULL, hi INT NOT NULL, band VARCHAR(8)
) ORDER BY lo UNSEGMENTED ALL NODES;

CREATE TABLE article_lab_join.fact_orders (
  order_id INT NOT NULL, cust_id INT NOT NULL,
  amount NUMERIC(12,2), order_date DATE
) ORDER BY order_id SEGMENTED BY HASH(cust_id) ALL NODES;

CREATE TABLE article_lab_join.fact_by_order (
  order_id INT NOT NULL, cust_id INT NOT NULL,
  amount NUMERIC(12,2), order_date DATE
) ORDER BY order_id SEGMENTED BY HASH(order_id) ALL NODES;
```

以 `COPY ... FROM LOCAL '.../*.csv' DELIMITER ','` 載入，載入後列數實查為 2,000／5／8／200,000／200,000。分段設定用系統表確認：

```sql
=> SELECT projection_name, is_segmented, segment_expression
   FROM v_catalog.projections
   WHERE projection_schema = 'article_lab_join' ORDER BY 1;
```

```
   projection_name   | is_segmented |      segment_expression
---------------------+--------------+------------------------------
 dim_band_super      | f            |
 dim_customer_super  | t            | hash(dim_customer.cust_id)
 dim_region_super    | f            |
 fact_by_order_super | t            | hash(fact_by_order.order_id)
 fact_orders_super   | t            | hash(fact_orders.cust_id)
```

接著對 5 張表各跑一次 `SELECT ANALYZE_STATISTICS('article_lab_join.<表>');`，五次都回傳 `0`。**回傳 0 不是「沒收」**：收完後 EXPLAIN 的 Rows 由 10K 變成 200K／2K（見 4.2），若沒收成功會一直停在 `(NO STATISTICS)`。

### 4.2 統計前後：所有 Rows 都從 10K 開始

收統計前，5 張表在計畫裡全標 `(NO STATISTICS)`，每張都估 10K 列：`dim_customer` 實際 2,000、`fact_orders` 實際 200,000，估值一模一樣，成本也一樣。同一個 join 的 EXPLAIN 對照：

```
# 收統計前
+-GROUPBY NOTHING [Cost: 1K, Rows: 1 (NO STATISTICS)] (PATH ID: 1)
| +---> JOIN HASH [Cost: 1K, Rows: 10K (NO STATISTICS)] (PATH ID: 2)
| | +-- Outer -> STORAGE ACCESS for f [Cost: 604, Rows: 10K (NO STATISTICS)] (PATH ID: 3)
| | +-- Inner -> STORAGE ACCESS for c [Cost: 604, Rows: 10K (NO STATISTICS)] (PUSHED GROUPING) (PATH ID: 4)

# 收統計後
+-GROUPBY NOTHING [Cost: 735, Rows: 1] (PATH ID: 1)
| +---> JOIN HASH [Cost: 656, Rows: 200K] (PATH ID: 2)
| | +-- Outer -> STORAGE ACCESS for f [Cost: 479, Rows: 200K] (PATH ID: 3)
| | +-- Inner -> STORAGE ACCESS for c [Cost: 17, Rows: 2K] (PUSHED GROUPING) (PATH ID: 4)
```

差別最大的是 4.7 的 `BETWEEN` 範圍 join：收統計前是 `Cost: 60K, Rows: 10K (NO STATISTICS)`，收完變 `Cost: 1K, Rows: 200K`；維度表 `dim_band` 的列估從 10K 變成實際的 8 列。**單純這個 join 的節點形狀沒變（前後都是 `JOIN HASH`），但資訊量完全不同**：沒有統計時，優化器看不出 2,000 與 200,000 的差別，也不知道 `dim_band` 只有 8 列。

### 4.3 形狀一：同 segmentation 的 hash join

```sql
=> EXPLAIN SELECT count(*) FROM article_lab_join.fact_orders f
   JOIN article_lab_join.dim_customer c ON f.cust_id = c.cust_id;
```

```
+-GROUPBY NOTHING [Cost: 735, Rows: 1] (PATH ID: 1)
|  Aggregates: count(*)
| +---> JOIN HASH [Cost: 656, Rows: 200K] (PATH ID: 2)
| |      Join Cond: (f.cust_id = c.cust_id)
| | +-- Outer -> STORAGE ACCESS for f [Cost: 479, Rows: 200K] (PATH ID: 3)
| | |      Projection: article_lab_join.fact_orders_super
| | |      Runtime Filter: (SIP1(HashJoin): f.cust_id)
| | +-- Inner -> STORAGE ACCESS for c [Cost: 17, Rows: 2K] (PUSHED GROUPING) (PATH ID: 4)
| | |      Projection: article_lab_join.dim_customer_super
```

實跑 `count(*)` 回傳 **200,000** 列。這是兩張表都以 `cust_id` 分段的基準計畫。

### 4.4 形狀二：不同 segmentation — 單節點上看不出差別

把事實表換成 `fact_by_order`（`hash(order_id)`），join 鍵仍是 `cust_id`：

```sql
=> EXPLAIN SELECT count(*) FROM article_lab_join.fact_by_order f
   JOIN article_lab_join.dim_customer c ON f.cust_id = c.cust_id;
```

```
+-GROUPBY NOTHING [Cost: 735, Rows: 1] (PATH ID: 1)
| +---> JOIN HASH [Cost: 656, Rows: 200K] (PATH ID: 2)
| |      Join Cond: (f.cust_id = c.cust_id)
| | +-- Outer -> STORAGE ACCESS for f [Cost: 479, Rows: 200K] (PATH ID: 3)
| | |      Projection: article_lab_join.fact_by_order_super
| | |      Runtime Filter: (SIP1(HashJoin): f.cust_id)
| | +-- Inner -> STORAGE ACCESS for c [Cost: 17, Rows: 2K] (PUSHED GROUPING) (PATH ID: 4)
| | |      Projection: article_lab_join.dim_customer_super
```

**除了投影名稱，其餘完全相同**：Cost 656、Rows 200K，實際也回 200,000 列；10 次中位數 A 是 22.1 ms、B 是 22.4 ms，落在彼此範圍內（A 20.5–26.1、B 20.4–27.2 ms）。原因不是「segmentation 不重要」，而是 **testdb 只有 1 個節點**：兩張表都只有本機這一份，不管 hash 鍵是什麼，這個節點都必須讀完整張表，沒有 `RESEGMENT` 或 `BROADCAST` 可選。文件的多節點範例在這種查詢上會出現 `Inner (RESEGMENT)`（例如 `T1 SEGMENTED BY HASH(a)`、`T2 SEGMENTED BY HASH(x)`、`ON T1.a = T2.y`），本機的 0 次標記就是這條限制的直接證據。

所以「同一條 join 換寫法 Cost 差一個量級」在單節點看不到；能比較的只有演算法與內外側。**在正式叢集上，這一步要改看 `Inner (BROADCAST)` 或 `Inner (RESEGMENT)` 有沒有出現，而不是看 Cost 差多少。**

### 4.5 形狀三：merge join 在什麼時候出現

兩側都是聚合子查詢、且輸出剛好按 join 鍵排序時，計畫自己換成 `MERGEJOIN`：

```sql
=> EXPLAIN SELECT count(*)
   FROM (SELECT cust_id, count(*) AS n FROM article_lab_join.fact_orders GROUP BY cust_id) a
   JOIN (SELECT cust_id, sum(amount) AS s FROM article_lab_join.fact_by_order GROUP BY cust_id) b
   ON a.cust_id = b.cust_id;
```

```
+-GROUPBY NOTHING [Cost: 1K, Rows: 1] (PATH ID: 1)
| +---> JOIN MERGEJOIN(inputs presorted) [Cost: 1K, Rows: 2K] (PATH ID: 2)
| |      Join Cond: (a.cust_id = b.cust_id)
| | +-- Outer -> SELECT [Cost: 522, Rows: 2K] (PATH ID: 3)
| | | +---> GROUPBY HASH (SORT OUTPUT) (LOCAL RESEGMENT GROUPS) [Cost: 522, Rows: 2K] (PATH ID: 4)
| | | | +---> STORAGE ACCESS for fact_by_order [Cost: 479, Rows: 200K] (PATH ID: 5)
| | | | |      Runtime Filter: (SIP1(MergeJoin): b.cust_id)
| | +-- Inner -> SELECT [Cost: 522, Rows: 2K] (PATH ID: 6)
| | | +---> GROUPBY HASH (SORT OUTPUT) (LOCAL RESEGMENT GROUPS) [Cost: 522, Rows: 2K] (PATH ID: 7)
| | | | +---> STORAGE ACCESS for fact_orders [Cost: 479, Rows: 200K] (PATH ID: 8)
```

關鍵字是 `MERGEJOIN(inputs presorted)`：兩側子查詢的 `GROUPBY HASH` 都帶 `(SORT OUTPUT)`，所以優化器不必再插 SORT，直接用已經排序好的輸入做 merge join。實際回傳 2,000 列。**同一條 SQL 但沒有聚合時不會變 merge**（4.3 是 `JOIN HASH`）；重點是「輸入是否本來就按 join 鍵有序」，而不是 SQL 裡有沒有寫 `ORDER BY`（4.5 的查詢在子查詢加不加 `ORDER BY`，計畫都是 `MERGEJOIN`）。

外連接也會走這條路：把上面的事實表子查詢換成 `dim_customer c LEFT JOIN (SELECT cust_id, count(*) AS n FROM fact_orders GROUP BY cust_id) a ON c.cust_id = a.cust_id`，並在 SELECT 清單用到 `a.n`，計畫是 `JOIN MERGEJOIN(inputs presorted) [LeftOuter] [Cost: 542, Rows: 2K]`，外側是 `c`（2K）、內側是聚合子查詢（523／2K）。

### 4.6 形狀四：SEMI 與 ANTI — `IN` 不是一般的 join

```sql
=> EXPLAIN SELECT count(*) FROM article_lab_join.fact_orders f
   WHERE f.cust_id IN (SELECT c.cust_id FROM article_lab_join.dim_customer c);
```

```
+-GROUPBY NOTHING [Cost: 657, Rows: 1] (PATH ID: 1)
| +---> JOIN HASH [Semi] [Cost: 617, Rows: 100K] (PATH ID: 2)
| |      Join Cond: (f.cust_id = VAL(2))
| | +-- Outer -> STORAGE ACCESS for f [Cost: 479, Rows: 200K] (PATH ID: 3)
| | +-- Inner -> SELECT [Cost: 17, Rows: 2K] (PATH ID: 4)
| | | +---> STORAGE ACCESS for c [Cost: 17, Rows: 2K] (PATH ID: 5)
```

`NOT IN` 則是 `JOIN HASH [Anti][NotInAnti] [Cost: 810, Rows: 1K]`，外側是 `dim_customer`（17／2K）、內側是事實表子查詢（479／200K）。兩者實際列數：`IN` 回 200,000 列、`NOT IN` 回 0 列（每個客戶都有訂單）。估算值跟實際差很多：Semi 估 100K、實際 200,000；Anti 估 1K、實際 0。**半連接與反連接不會顯示成 `JOIN HASH` 普通形式，看到 `[Semi]`／`[Anti]` 就知道優化器把子查詢改寫成半連接，不需要自己寫 `DISTINCT`。**

### 4.7 形狀五：CROSS JOIN、RANGE JOIN 與那個 200,200

```sql
=> EXPLAIN SELECT count(*) FROM article_lab_join.dim_customer c CROSS JOIN article_lab_join.dim_region r;
```

```
+-GROUPBY NOTHING [Cost: 37, Rows: 1] (PATH ID: 1)
| +---> JOIN  (CROSS JOIN) [Cost: 34, Rows: 10K] (PATH ID: 2)
| | +-- Outer -> STORAGE ACCESS for c [Cost: 17, Rows: 2K] (PATH ID: 3)
| | +-- Inner -> STORAGE ACCESS for r [Cost: 17, Rows: 5] (PATH ID: 4)
```

`2,000 × 5 = 10,000`，實際回傳 10,000 列。

範圍條件則不是另一種演算法，而是 `JOIN HASH` 加 `Join Filter`，差別藏在 GraphViz 標籤的 `[RANGE JOIN]`：

```sql
=> EXPLAIN SELECT count(*) FROM article_lab_join.fact_orders f
   JOIN article_lab_join.dim_band b ON f.amount BETWEEN b.lo AND b.hi;
```

```
+-GROUPBY NOTHING [Cost: 2K, Rows: 1] (PATH ID: 1)
| +---> JOIN HASH [Cost: 1K, Rows: 200K] (PATH ID: 2)
| |      Join Filter: (f.amount >= b.lo) AND (f.amount <= b.hi)
| | +-- Outer -> STORAGE ACCESS for f [Cost: 479, Rows: 200K] (PATH ID: 3)
| | +-- Inner -> STORAGE ACCESS for b [Cost: 34, Rows: 8] (PUSHED GROUPING) (PATH ID: 4)
```

注意這裡沒有 `Join Cond`，只有 `Join Filter`；`[RANGE JOIN]` 只出現在後面的 GraphViz 區塊，Access Path 的文字仍是 `JOIN HASH`。**這一查詢回傳 200,200 列，不是 200,000 列**：`dim_band` 的區間是 `0-10, 10-20, …, 70-80`，`amount = 10.00` 同時命中 `0-10` 與 `10-20` 兩個 band，`20.00`、`30.00`… 同理，邊界重疊多出 200 列。要避免這種放大，條件寫成半開區間（`amount >= lo AND amount < hi`）或先確認維度區間不重疊，不要只看 `count(*)` 差不多就放過。

把 `DisableRangeJoin` 設為 1 再跑同一條：Access Path 的文字一模一樣（`JOIN HASH [Cost: 1K, Rows: 200K]`、同一個 `Join Filter`），只有 GraphViz 標籤從 `[RANGE JOIN]` 變成 `[CROSS JOIN]`。但實測時間有差：兩個 session 各跑 5 次，`[RANGE JOIN]` 中位數是 116.7 ms（範圍 115.9–120.1），停用後是 100.7 ms（範圍 99.0–103.7）——在這個只有 8 列的維度表上，range join 反而慢約 14%。**成本估計兩者同為 1K，差別只能在實際執行看出來。**

### 4.8 三表 join：順序與估算誤差

```sql
=> EXPLAIN SELECT count(*) FROM article_lab_join.fact_orders f
   JOIN article_lab_join.dim_customer c ON f.cust_id = c.cust_id
   JOIN article_lab_join.dim_region r ON c.region = r.region;
```

```
+-GROUPBY NOTHING [Cost: 894, Rows: 1] (PATH ID: 1)
| +---> JOIN HASH [Cost: 892, Rows: 1K] (PATH ID: 2)
| | +-- Outer -> JOIN HASH [Cost: 678, Rows: 200K] (PATH ID: 3)
| | | +-- Outer -> STORAGE ACCESS for f [Cost: 479, Rows: 200K] (PATH ID: 4)
| | | +-- Inner -> STORAGE ACCESS for c [Cost: 35, Rows: 2K] (PATH ID: 5)
| | +-- Inner -> STORAGE ACCESS for r [Cost: 17, Rows: 5] (PUSHED GROUPING) (PATH ID: 6)
```

優化器把 join 排成 `(f × c) 再 × r`：先 join 大的事實表與 2K 的客戶表（Rows 200K），再跟 5 列的區域表 join。實際 `count(*)` 是 **200,000**，但最上層 `JOIN HASH` 的 `Rows` 估 **1K**，低估 200 倍。即使收了統計，`Rows` 仍然是估計值；要驗證真實列數，只能查 `count(*)` 或看 profiling 的實際輸出。

### 4.9 Session 開關：哪幾個真的能改計畫

三件事先實查：`configuration_parameters` 的 `allowed_levels`、`ALTER SESSION SET` 是否被接受、以及 EXPLAIN 有沒有變：

| 參數 | allowed_levels | `ALTER SESSION SET` | 本機觀察 |
|------|----------------|---------------------|----------|
| `DisableComplexJoinCondition` | SESSION, USER, DATABASE | 接受 | 測 1 個 BETWEEN 查詢，計畫未變 |
| `DisableFlattenSubqueryBelowOuterJoins` | NODE, DATABASE | `ROLLBACK 9389` 拒絕 | 無法 session 層設定 |
| `DisableJoinCardCapping` | SESSION, USER | 接受 | 2 表與 3 表 join 的 Rows 未變 |
| `DisableRangeJoin` | SESSION, USER | 接受 | 標籤 `[RANGE JOIN]` → `[CROSS JOIN]`，Access Path 不變；中位數 116.7 → 100.7 ms |
| `EnableAggressiveParallelJoins` | SESSION, USER, DATABASE | 接受 | 設 0 後單節點計畫未變 |
| `DisableLocalResegmentation` | NODE, DATABASE | `ROLLBACK 9389` 拒絕 | 無法 session 層設定 |
| `EnableForceOuter` | SESSION, USER, DATABASE | 接受 | 搭配 `FORCE OUTER 1` 翻轉內外側（4.10） |
| `PlanBiasHashjoin` | SESSION, USER | 接受 | 設 1 後 merge join 查詢仍是 `MERGEJOIN` |
| `PlanSortMergeJoin` | SESSION, USER | 接受 | 設 1 後 4.3 的簡單 join 仍是 `JOIN HASH` |

實際錯誤訊息（都是本次輸出原字）：

```
=> SET DisableJoinCardCapping = 1;
ERROR 5286:  Unsupported SET option DisableJoinCardCapping
=> SET SESSION DisableJoinCardCapping = 1;
ERROR 5286:  Unsupported SET option DisableJoinCardCapping
=> RESET DisableJoinCardCapping;
ERROR 2676:  Command RESET is not supported
=> ALTER SESSION SET DisableFlattenSubqueryBelowOuterJoins = 1;
ROLLBACK 9389:  Cannot set configuration parameter DisableFlattenSubqueryBelowOuterJoins at SESSION level; aborting configuration change
```

所以 25.4 的 session 層要用 `ALTER SESSION SET`，還原就再 `ALTER SESSION SET <參數> = <預設值>`（`SET` 與 `RESET` 都不行）。而且 `allowed_levels` 只有 NODE、DATABASE 的參數硬要設 SESSION 會整個 transaction rollback，錯誤碼 9389。

### 4.10 強迫內外側：Cost 變高，時間反而變短

`EnableForceOuter` 與 `ALTER TABLE ... FORCE OUTER` 的組合（只動 lab 表，測完已還原）：

```sql
ALTER SESSION SET EnableForceOuter = 1;
ALTER TABLE article_lab_join.fact_orders FORCE OUTER 1;
EXPLAIN SELECT count(*) FROM article_lab_join.fact_orders f JOIN article_lab_join.dim_customer c ON f.cust_id = c.cust_id;
```

```
 EnableForceOuter is on
 Access Path:
 +-GROUPBY NOTHING [Cost: 967, Rows: 1] (PATH ID: 1)
 | +---> JOIN HASH [Cost: 888, Rows: 200K] (PATH ID: 2)
 | |      Join Cond: (f.cust_id = c.cust_id)
 | | +-- Outer -> STORAGE ACCESS for c [Cost: 17, Rows: 2K] (PATH ID: 3)
 | | |      Runtime Filter: (SIP1(HashJoin): c.cust_id)
 | | +-- Inner -> STORAGE ACCESS for f [Cost: 479, Rows: 200K] (PUSHED GROUPING) (PATH ID: 4)
 | | |      Force outer level: 1
```

大表被塞進內側，Cost 656 → 888（+35%）；但內側出現 `(PUSHED GROUPING)`，`count(*)` 可以在建 hash 表前先聚合。同一個 session 各跑 5 次：預設中位數 18.4 ms、強迫後 13.3 ms（-27%）。這個 session 的預設基準和 4.3 的 22.1 ms 是不同次執行，不要跨表比；要看的是**同一 session 內的 18.4 → 13.3**。另外，`ALTER TABLE ... FORCE OUTER` 若在 `EnableForceOuter=0` 時執行會回 `WARNING 7196: Set configuration parameter EnableForceOuter for the current session or the database in order to use force_outer value`；測完我已把五張表的 `force_outer` 全部設回 5（實查 5 列皆為 5）。

### 4.11 Hint：`JTYPE` 要放對位置，`PROJS` 在 25.4 無效

| 寫法 | 結果（原文） | 計畫 |
|------|--------------|------|
| `SELECT /*+SKIP_STATISTICS*/ count(*) ...` | 接受 | 節點顯示 `(STATISTICS SKIPPED)`、Rows 10K、Cost 1K（原 Rows 200K、Cost 656） |
| `SELECT /*+LABEL('join_demo')*/ count(*) ...` | 接受 | Access Path 未變 |
| `SELECT /*+PROJS('article_lab_join.fact_orders_super')*/ ...` | `WARNING 3673: Invalid hint identifier 'PROJS'` | 未生效，仍讀 super projection |
| `SELECT /*+JTYPE(H)*/ ...`（寫在 SELECT 清單） | `WARNING 3673: Invalid hint identifier 'JTYPE'` | 未生效 |
| `SELECT /*+SYNTACTIC_JOIN*/ ... FROM (a JOIN /*+JTYPE(H)*/ b ON ...)` | 接受 | 4.5 的 `MERGEJOIN(inputs presorted)` 變成 `JOIN HASH`；兩者 Cost 1K、Rows 2K；10 次中位數 25.9 → 21.3 ms |
| `... JOIN /*+DISTRIB(L,L)*/ dim_customer ...`（搭配 `SYNTACTIC_JOIN`） | 接受 | 未變（本來就是 local） |
| `... JOIN /*+DISTRIB(R,R)*/ ...`、`DISTRIB(B,B)`、`DISTRIB(R,F)` | `WARNING 6818: Input operations specified for Hint Distrib(R,R) is not feasible and will be ignored` | 未生效；單節點沒有重新分段／廣播可做 |
| `... JOIN /*+JTYPE(M)*/ ...`（未預排序的兩表） | `WARNING 6799: Hint JType(M) is not feasible and will be ignored` | 未生效，仍是 `JOIN HASH` |

文件〈DISTRIB〉寫明：用 DISTRIB 的查詢必須同時有 `SYNTACTIC_JOIN` hint，而且 hint 要放在 `JOIN` 之後，不是 SELECT 清單。本機測試完全符合：放在 SELECT 清單的 `JTYPE`、`DISTRIB` 都被當成「無效識別字」，加上 `SYNTACTIC_JOIN` 並移到 `JOIN /*+...*/` 才被接受。`JTYPE(H)` 真的把 4.5 的 merge join 換成 hash join（`GROUPBY HASH (SORT OUTPUT)` 的 `(SORT OUTPUT)` 也消失），證明這個開關有作用；但 `JTYPE(M)` 只有在輸入本來就排序好時才可行，硬加在普通 join 上只會得到 6799 警告。

---

## 五、效能與成本分析

同一組查詢在兩個 session 各跑 5 次、共 10 次的中位數（單位 ms；`count(*)` 的第一次抓取時間）。兩個 session 的逐次值都保存在同一輪實測裡，變異大約 ±3 ms，所以小差距不要當成定論。

| 形狀 | EXPLAIN 節點 | Cost | Rows 估計 | 實際列數 | 10 次中位數 |
|------|---------------|------|-----------|----------|-------------|
| A 同 segmentation | `JOIN HASH` | 656 | 200K | 200,000 | 22.1 ms |
| B 不同 segmentation | `JOIN HASH` | 656 | 200K | 200,000 | 22.4 ms |
| F0 兩側已排序聚合 | `JOIN MERGEJOIN(inputs presorted)` | 1K | 2K | 2,000 | 25.9 ms |
| F1 同 F0 加 `JTYPE(H)` | `JOIN HASH` | 1K | 2K | 2,000 | 21.3 ms |
| Semi（`IN`） | `JOIN HASH [Semi]` | 617 | 100K | 200,000 | 15.1 ms |
| Anti（`NOT IN`） | `JOIN HASH [Anti][NotInAnti]` | 810 | 1K | 0 | 12.4 ms |
| CROSS | `JOIN (CROSS JOIN)` | 34 | 10K | 10,000 | 5.7 ms |
| RANGE（預設） | `JOIN HASH` + `Join Filter` | 1K | 200K | 200,200 | 116.7 ms |
| RANGE（`DisableRangeJoin=1`） | `JOIN HASH` + `Join Filter` | 1K | 200K | 200,200 | 100.7 ms |
| `LEFT JOIN` 事實表 | `JOIN HASH [RightOuter]` | 656 | 200K | 200,000 | 20.4 ms |

可以從表裡讀出四件事：

1. **單節點上 A 與 B 一模一樣**（Cost 656、Rows 200K、皆 200,000 列、中位數 22.1 對 22.4 ms）。不同 segmentation 在單節點不會產生任何可見成本差異，不能用這台機器回答「改 segmentation 值不值得」；那是多節點才量得到的問題（也才是下一篇 resegmentation 的主題）。
2. **merge join 的成本估計比 hash join 低**（1K 對 656）但實測中位數反過來略高（25.9 對 22.1 ms），因為這兩個子查詢本來就要各做一次 `GROUPBY HASH`，merge join 省下的是 hash 表，不是掃描。F0 與 F1 的 25.9 對 21.3 ms 也是小差距，方向一致但量級只約 4.6 ms，不能宣稱 hint 一定更快；能確定的是節點形狀確實被換掉了。
3. **Cost 不是時間**：`FORCE OUTER 1` 讓 Cost 從 656 升到 888（+35%），同一 session 的 5 次中位數卻是 18.4 → 13.3 ms（-27%）。因為它改的是「誰先聚合」，不是掃描量。
4. **統計的影響大於 segmentation 鍵**：沒收統計時所有表都估 10K、Cost 1K；收完統計 `fact_orders` 變 200K、`dim_customer` 變 2K、Cost 656。在這個 lab 裡，光是把統計收起來，估算就從「兩張表一樣大」變成「差 100 倍」。

把分佈層的帳算給讀者看（**概念計算，不是本機量測**）：若這個 schema 放到 3 節點叢集，廣播 `dim_customer` 要複製的是 2,168 bytes／節點的完整維度表；把 `fact_orders` 重新分段要搬的是 801,913 bytes 的 hash 分片。兩者差約 370 倍，這正是「小表廣播、大表重新分段」的來源。但本機只有 1 節點，沒有辦法量網路時間、也沒有 `Inner (BROADCAST)`／`Inner (RESEGMENT)` 可以對照，這一層的實測標為**未在本機驗證**。

---

## 六、常見錯誤與反模式

**1. 在 EXPLAIN 裡找 nested loop join**
25.4 的〈Joins〉文件直接寫 `Nested loop joins are not supported.`；本機對 `BETWEEN`、`<`、`CROSS JOIN` 三種形狀都沒有出現 NESTED LOOP 節點，只有 `JOIN HASH` 加 `Join Filter`、`JOIN (CROSS JOIN)` 與 `[RANGE JOIN]`。如果你的計畫比較有 nested loop，先確認版本與節點名稱，不要拿 PostgreSQL／Oracle 的經驗套。

**2. 把 `[RANGE JOIN]` 當成第四種 join 演算法**
Access Path 的文字是 `JOIN HASH [Cost: 1K, Rows: 200K]` 加一行 `Join Filter: (f.amount >= b.lo) AND (f.amount <= b.hi)`；`[RANGE JOIN]` 只出現在後面的 GraphViz 區塊。把 `DisableRangeJoin` 設 1 後，Access Path 每個字都一樣，只有標籤變 `[CROSS JOIN]`，時間反而從 116.7 降到 100.7 ms。

**3. 覺得 `ANALYZE_STATISTICS` 回 0 是沒做事**
五次 `SELECT ANALYZE_STATISTICS(...)` 都回 0，但 EXPLAIN 從 `(NO STATISTICS)`／Rows 10K／Cost 1K 變成 Rows 200K／2K／Cost 656。判斷統計有沒有生效要看 EXPLAIN 的 Rows 與有沒有 `(NO STATISTICS)`，不要看函式回傳值。

**4. 直接 `SET 參數 = 1` 或 `RESET 參數`**
`SET DisableJoinCardCapping = 1` 與 `SET SESSION ...` 都是 `ERROR 5286: Unsupported SET option DisableJoinCardCapping`；`RESET` 是 `ERROR 2676: Command RESET is not supported`。25.4 要 `ALTER SESSION SET`。而且 `DisableFlattenSubqueryBelowOuterJoins`、`DisableLocalResegmentation` 的 `allowed_levels` 是 `NODE, DATABASE`，硬設 SESSION 會 `ROLLBACK 9389`，整個交易回滾。

**5. 以為 hint 寫在 SELECT 清單就能改 join 型別**
`/*+JTYPE(H)*/`、`/*+DISTRIB(L,L)*/`、`/*+PROJS(...)*/` 放在 SELECT 清單都會 `WARNING 3673: Invalid hint identifier`。正確是 `SELECT /*+SYNTACTIC_JOIN*/` 加上 `JOIN /*+JTYPE(H)*/ 表`；實測這樣才讓 `MERGEJOIN(inputs presorted)` 換成 `JOIN HASH`。`PROJS` 即使照文件寫法仍回 WARNING 3673，本機 25.4 不支援（要單獨查某個 projection，就 `SELECT ... FROM <schema>.<projection>`）。

**6. 忽略範圍 join 的邊界重疊**
`BETWEEN b.lo AND b.hi` 在 `dim_band` 的 `0-10, 10-20, …` 上會讓 `amount = 10.00` 這類邊界值同時命中兩個 band，`count(*)` 是 200,200 而不是 200,000（多 200 列）。這種放大在事實表越大時越明顯，寫條件用半開區間或先驗證維度表區間彼此不重疊。

**7. 只看 Cost 決定誰快、或拿單節點計畫推論多節點**
`FORCE OUTER 1` 讓 Cost +35%、實際時間 -27%；另一方面，單節點上 10 種形狀的 EXPLAIN 都沒有 `BROADCAST`／`RESEGMENT`，`DISTRIB(B,B)` 直接回 `WARNING 6818` 說不可行。單節點的 Cost 與計畫不能回答多節點的網路成本問題；要驗證只能用 ≥2 節點叢集，或看實際 profiling。

**8. `LEFT JOIN` 子查詢在 SELECT 清單用不到欄位時被整個剪掉**
`SELECT count(*) FROM dim_customer c LEFT JOIN (SELECT cust_id, count(*) AS n FROM fact_orders GROUP BY cust_id) a ON c.cust_id = a.cust_id` 的 EXPLAIN 只剩 `STORAGE ACCESS for c [Cost: 2, Rows: 2K (1 RLE)]`，並印出：`EnableUniquenessOptimization is on`、`The following JGNodes/Tables have been pruned due to uniqueness guarantee:`、`Node 1 a (article_lab_join.fact_orders)`。把 SELECT 清單改成 `c.cust_id, a.n` 才會真的執行子查詢，計畫變成 `JOIN MERGEJOIN(inputs presorted) [LeftOuter] [Cost: 542, Rows: 2K]`。用 `count(*)` 檢查 LEFT JOIN 有沒有生效，會得到「有 join 但被剪掉」的假象。

（補充：`LEFT JOIN` 事實表而 `SELECT count(*)` 時，計畫顯示的是 `JOIN HASH [RightOuter] [Cost: 656, Rows: 200K]`，外側變成事實表 `f`；優化器把左外連接改寫成右外連接，因為 `count(*)` 不在乎哪一側補 NULL。看 `[RightOuter]` 時不要以為自己寫錯方向。）

---

## 七、風險與建議

**現在就能做（唯讀、低風險）**

- 先看投影的 segment key，再猜 join 策略：
  ```sql
  SELECT projection_name, is_segmented, segment_expression
  FROM v_catalog.projections
  WHERE projection_schema = '<你的 schema>' ORDER BY 1;
  ```
- EXPLAIN 檢查表（由外而內讀）：
  1. 節點名稱：`JOIN HASH`／`JOIN MERGEJOIN(inputs presorted)`／`JOIN (CROSS JOIN)`／`JOIN HASH [Semi]`／`[Anti]`。
  2. 條件類型：`Join Cond` 是等值；只有 `Join Filter` 表示非等值，要留意列數放大。
  3. 修飾字：`(PUSHED GROUPING)`、`(SORT OUTPUT)`、`Runtime Filter: (SIP1(HashJoin|MergeJoin): 欄位)`。
  4. 多節點才看得到：`Inner (BROADCAST)`／`Inner (RESEGMENT)`／`Execute on: All Nodes`（本機 0 次）。
  5. 最後才看 Cost 與 Rows：並用實際 `count(*)` 對照，不要相信 Rows 一定準（本機三表 join 估 1K、實際 200,000）。
- 沒收統計或剛建表時，EXPECT 看到 `(NO STATISTICS)`＋所有 Rows 都是 10K；先把 `ANALYZE_STATISTICS` 做完再解讀計畫。
- 要驗證開關是否生效，用 session 層 `ALTER SESSION SET`，並把預設值記下來還原；`SHOW` 這台不支援，改用 `configuration_parameters` 查預設值。
- 用 `/*+SKIP_STATISTICS*/` 可以快速重現「沒統計」的計畫，但不要拿它當正式解，它只是讓優化器回到 10K 估算。

**需要變更（要窗口、要核准）**

- `ALTER TABLE ... FORCE OUTER <n>` 是會持久化的 DDL（`v_catalog.tables.force_outer` 會留在 5 以外的值），且要先有 `EnableForceOuter=1`（session 或 database）；本機測試後已還原為 5。正式環境要先在 session 練習，套用到資料庫層級要變更單。
- 要用 `SYNTACTIC_JOIN`／`JTYPE`／`DISTRIB` hint 的查詢，先確認應用程式 SQL 位置與測試環境版本；hint 放錯只會得到 WARNING 3673 並默默沿用原計畫，不會報錯，很容易以為生效了。
- 要改 projection 的 segmentation（例如讓事實表與維度表在 join 鍵上 identically segmented）屬於重建投影，需要資料量評估、時間窗口與回滾計畫；本機單節點量不到它的收益，別用這台的 22.1 對 22.4 ms 當依據，下一篇會專門量重建代價。
- 把 `PlanBiasHashjoin`、`PlanSortMergeJoin`、`DisableRangeJoin` 等參數改到 database 層級屬於全域影響，本機只測 session 層；沒有量到穩定收益前不建議改全域。

**明確未在本機實測**

1. `Inner (BROADCAST)`、`Inner (RESEGMENT)` 節點與其網路傳輸時間（需 ≥2 節點叢集）。
2. `Executor` 的 `Execute on: All Nodes` 輸出與 `EXPLAIN LOCAL`（本機單節點 EXPLAIN 沒有這幾行）。
3. `DISTRIB(L,R)`、`DISTRIB(R,B)` 等 hint 在真正需要重新分段／廣播的叢集上是否改變計畫（本機皆回 WARNING 6818 或無變化）。
4. 大型資料量（數百萬列以上）下 merge join 與 hash join 的效能差異；本篇事實表只有 200,000 列，差異落在 3–5 ms 的雜訊範圍。
5. 這次沒有執行 `PROFILE`，所有時間都是 vsql `\timing on` 的 client 端 `First fetch`，不是伺服器端 profiling。

---

## 八、參考資料

- Vertica 25.4 Documentation — Joins：<https://docs.vertica.com/25.4.x/en/data-analysis/queries/joins/>（`Nested loop joins are not supported.`）
- Vertica 25.4 Documentation — Controlling join inputs：<https://docs.vertica.com/25.4.x/en/data-analysis/queries/joins/controlling-join-inputs/>（`force_outer` 預設 5、`EnableForceOuter`、`WARNING 7196`）
- Vertica 25.4 Documentation — Range joins：<https://docs.vertica.com/25.4.x/en/data-analysis/queries/joins/range-joins/>
- Vertica 25.4 Documentation — Data redistribution path：<https://docs.vertica.com/25.4.x/en/admin/managing-queries/query-plans/query-plan-information-and-structure/data-redistribution-path/>（`Inner (BROADCAST)`／`Inner (RESEGMENT)`）
- Vertica 25.4 Documentation — Identical segmentation：<https://docs.vertica.com/25.4.x/en/data-analysis/query-optimization/join-queries/identical-segmentation/>
- Vertica 25.4 Documentation — Hints：<https://docs.vertica.com/25.4.x/en/sql-reference/language-elements/hints/>
- Vertica 25.4 Documentation — DISTRIB hint：<https://docs.vertica.com/25.4.x/en/sql-reference/language-elements/hints/distrib/>（需搭配 `SYNTACTIC_JOIN`，hint 放在 JOIN 後）
- Vertica 25.4 Documentation — SKIP_STATISTICS hint：<https://docs.vertica.com/25.4.x/en/sql-reference/language-elements/hints/skip-statistics/>
