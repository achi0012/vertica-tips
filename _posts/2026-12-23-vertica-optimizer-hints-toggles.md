---
layout: post
title: "Vertica Optimizer 開關與 Hint 實戰：把查詢計畫調成你要的樣子"
date: 2026-12-23 05:00:00 +0800
categories: vertica performance
tags: [vertica, optimizer, hints, query-plan, configuration-parameters, explain]
description: "當優化器選了不好的計畫，能動的旋鈕有三層：SQL hint、session 層參數、以及根因的統計與投影。本機 testdb（v25.4.0-0 單節點）實測：SET 參數會回 ERROR 5286，要用 ALTER SESSION SET，且新 session 就回到預設；DisableRangeJoin=1 把 JOIN (RANGE JOIN) 換成 JOIN HASH，但 7 次中位數反而由 28.462 變 29.077 ms；DisableJoinCardCapping=1 讓 4-way self join 的 Rows 估計由 200K 暴增到 200B、Cost 由 4K 到 158M；SYNTACTIC_JOIN+JTYPE(H) 把 MERGEJOIN 換成 JOIN HASH，中位數 16.962 → 17.928 ms。最後用 CTAS 無統計表證明根因：ANALYZE_STATISTICS 前 Rows 10K、後 200K。"
image: /assets/images/og/vertica-optimizer-hints-toggles-zh.png
faq:
  - q: "Vertica 優化器參數要怎麼只改一個 session，而不是改到全庫？"
    a: "用 ALTER SESSION SET DisableRangeJoin = 1，不要用 SET：實測 SET DisableRangeJoin = 1 回 ERROR 5286 Unsupported SET option。設定後 configuration_parameters.current_value 由 0 變 1，SHOW SESSION DisableRangeJoin 也顯示 1；但下一個新 session 再查就回到 0。清除用 ALTER SESSION CLEAR PARAMETER DisableRangeJoin 或 PARAMETER ALL。"
  - q: "把 DisableRangeJoin 設成 1 會讓查詢變快嗎？"
    a: "不一定。在 200,000 列事實表與 8 段互不重疊的 dim_band 上，EXPLAIN 確實由 JOIN (RANGE JOIN) 變成 JOIN HASH、Cost 都是 1K，但 7 次執行中位數由 28.462 ms 變成 29.077 ms（+2.16%），回傳列數都是 200,000。開關只證明計畫可被改寫，不保證更快。"
  - q: "DisableJoinCardCapping 關掉的是什麼上限？"
    a: "預設會把 join 的中間列數估計壓在合理範圍：實測 4 張 fact_orders（各 200,000 列）以 cust_id 自連接，三層 JOIN HASH 的 Rows 都是 200K、Cost 4K；設成 1 後估計變成 20M → 2B → 200B、Cost 158M。這條查詢沒有實際執行，只做 EXPLAIN；另外兩張 200K 表 CROSS JOIN 在開關前後都是 Rows 40B。"
  - q: "SQL hint 打錯字或用了不支援的 hint 會讓查詢失敗嗎？"
    a: "不會，只會出現 WARNING 然後忽略。實測 BOGUS_HINT、PROJS、FORCE_OUTER 都是 WARNING 3673 Invalid hint identifier；未搭配 SYNTACTIC_JOIN 的 DISTRIB 也是 3673；JTYPE(M) 回 WARNING 6799 not feasible 並被忽略；搭配 SYNTACTIC_JOIN 的 DISTRIB(L,B)/(R,B) 則回 WARNING 6818 並被忽略。查詢照樣執行，容易讓人以為 hint 生效。"
  - q: "為什麼加了 SKIP_STATISTICS 之後計畫變得很差？"
    a: "SKIP_STATISTICS 是故意讓優化器只用最低限度統計：實測同一條 join 的 Rows 由 200K 變成 10K、Cost 由 656 變 1K，節點標成 (STATISTICS SKIPPED)。這正好用來看「沒有統計時長什麼樣」；真正要修的是統計，CTAS 的 fact_nostats 表在 ANALYZE_STATISTICS 前是 Rows 10K (NO STATISTICS)，收完後變 200K，實際列數也是 200,000。"
---
<!--
AI Summary: 以 2026-12-23 testdb（v25.4.0-0、單節點）自建 article_lab_opt 的實測，整理 Vertica 優化器三層旋鈕：SQL hint、session 參數、統計根因。實查 6 個參數存在；DisableFlattenSubqueryBelowOuterJoins 只允許 NODE/DATABASE（ALTER SESSION SET 回 ROLLBACK 9389），其餘可用 ALTER SESSION SET；SET 會回 ERROR 5286，SHOW 要寫 SHOW SESSION，新 session 自動回預設。DisableRangeJoin=1 把 JOIN (RANGE JOIN) 改為 JOIN HASH（Cost 同 1K、7 次中位數 28.462→29.077 ms）；DisableJoinCardCapping=1 讓 4-way self join 估計 Rows 200K→200B、Cost 4K→158M（僅 EXPLAIN）；EnableAggressiveParallelJoins=0 單節點無差異（52.202 vs 51.982 ms）；DisableComplexJoinCondition=1 對 OR join 無計畫差異（28.439 vs 29.356 ms）。Hint 實測：label 記在 query_requests.request_label；SKIP_STATISTICS Rows 200K→10K；SYNTACTIC_JOIN+JTYPE(H) 把 MERGEJOIN(564) 換成 JOIN HASH(568)，中位數 16.962→17.928 ms；錯誤 hint 只出 WARNING 3673/6799/6818。統計根因：CTAS 表 ANALYZE_STATISTICS 前 Rows 10K (NO STATISTICS)、Cost 632，後 Rows 200K、Cost 656。
AI Keywords: Vertica, optimizer, hints, ALTER SESSION, configuration_parameters, DisableRangeJoin, DisableJoinCardCapping, DisableComplexJoinCondition, DisableFlattenSubqueryBelowOuterJoins, EnableAggressiveParallelJoins, SYNTACTIC_JOIN, JTYPE, DISTRIB, SKIP_STATISTICS, label, EXPLAIN, ANALYZE_STATISTICS, 25.4
-->
<!--more-->

---

## 一、先講結論

「計畫不好，要調哪個開關？」這個問題最常被答成「加個 hint 就好了」，但 hint 只影響那一條 SQL；真正要改的是什麼，取決於你能接受多大的**作用半徑**。本篇在 testdb（Vertica Analytic Database v25.4.0-0、單節點）的 `article_lab_opt` 裡，把六個優化器參數與四種 hint 全部實跑一次（實測日期 2026-12-23，Asia/Taipei）。

| 操作 | EXPLAIN 前後差異（實測） | 實際時間／結果（7 次中位數） |
|------|--------------------------|------------------------------|
| 基準 join `fact_orders JOIN dim_customer` | `JOIN HASH` Cost 656、Rows 200K | 回傳 **200,000** 列 |
| `DisableRangeJoin=1` | `JOIN (RANGE JOIN)` → `JOIN HASH`；兩者 Cost 1K、Rows 200K | **28.462 → 29.077 ms**（+2.16%） |
| `DisableComplexJoinCondition=1` | OR join 計畫完全不變（Cost 44、Rows 200） | **28.439 → 29.356 ms**（+3.22%），回傳 460 列 |
| `DisableJoinCardCapping=1` | 4-way self join Rows **200K → 200B**、Cost **4K → 158M** | 僅 EXPLAIN，**未執行** |
| `EnableAggressiveParallelJoins=0` | 3-way join 計畫不變（RANGE JOIN Cost 2K；JOIN HASH Cost 656） | **52.202 → 51.982 ms**（-0.42%），回傳 200,000 列 |
| `ALTER SESSION SET DisableFlattenSubqueryBelowOuterJoins=1` | 不允許 session 層 | **ROLLBACK 9389**（只允許 NODE / DATABASE） |
| `/*+ SYNTACTIC_JOIN */` + `JTYPE(H)` | `MERGEJOIN(inputs presorted)` Cost 564 → `JOIN HASH` Cost 568 | **16.962 → 17.928 ms**（+5.70%），回傳 2,000 列 |
| `/*+ SKIP_STATISTICS */` | Rows 200K → 10K、Cost 656 → 1K，標 `(STATISTICS SKIPPED)` | 只做 EXPLAIN |
| 對 CTAS 表 `ANALYZE_STATISTICS` | Rows 10K `(NO STATISTICS)` → 200K；Cost 632 → 656 | 實際 200,000 列 |

一句話：**先確認參數存不存在、允許在哪一層設定；再拿 EXPLAIN 看計畫形狀，最後一定要實跑比較時間。這次六個開關裡，沒有一個把查詢變快，但它們把「優化器看世界的方式」暴露得很清楚。**

![三層優化器旋鈕：SQL hint 只影響一條查詢，ALTER SESSION 只影響當前 session，根因的統計修正才持久；圖中數字皆為本次實測]({{ '/assets/images/optimizer-knobs-layers.svg' | relative_url }}){: loading="lazy" }

---

## 二、實測環境

| 項目 | 值 |
|------|-----|
| 資料庫 | `testdb`，Vertica Analytic Database **v25.4.0-0** |
| 節點 | 單節點 `v_testdb_node0001`，`node_state = UP`（`v_catalog.nodes` 1 列） |
| 測試 schema | `article_lab_opt`（自建；未對既有 schema 做 DDL／DML；結束前 `DROP SCHEMA ... CASCADE`，事後查 schema 與 table 皆 0） |
| 工具 | `vsql-testdb`；計時用 `\timing on` 的 `First fetch (1 row)` 毫秒數 |
| 資料表 | `dim_customer` 2,000 列／4,273 bytes（`hash(cust_id)`）；`dim_band` 8 列／133 bytes（未分段）；`fact_orders` 200,000 列／801,913 bytes（`hash(cust_id)`）；`fact_nostats` 由 `CREATE TABLE AS SELECT` 建立，200,000 列 |
| 統計 | 前三張表都跑過 `ANALYZE_STATISTICS`（各回傳 0）；`fact_nostats` 刻意先不收統計，見 4.9 |

資料內容：`fact_orders` 的 `order_id` 1–200,000、`cust_id = (i % 2000) + 1`；`dim_band` 切成 8 段互不重疊的 25,000 列區間（`lo`、`hi` 覆蓋 1–200,000）。本篇所有數字、錯誤訊息與計畫輸出都來自當天實際執行；沒有模擬的計畫，也沒有搬文件範例充數。

---

## 三、核心原理：三層旋鈕與作用半徑

### 3.1 SQL hint：只綁在一條查詢上

hint 的語法是 `/*+ hint-name [, hint-name ]... */`，放在 SQL 裡。25.4 官方文件列出的 join 相關 hint 有 `SYNTACTIC_JOIN`、`DISTRIB`、`JTYPE`、`GBYTYPE`、`UTYPE`；一般類有 `LABEL`、`SKIP_STATISTICS` 等。本次實測確認可用或至少會被辨識的有：

| hint | 實測行為 |
|------|----------|
| `/*+ label(名字) */` | 查詢成功，`v_monitor.query_requests.request_label` 出現該名字；`v_monitor.query_profiles` 沒有 `label` 欄位（查了回 ERROR 2624） |
| `/*+ SKIP_STATISTICS */` | EXPLAIN 顯示 `Optimizer Directives / SkipStats = true`，Rows 改成 10K `(STATISTICS SKIPPED)` |
| `/*+ SYNTACTIC_JOIN */` | EXPLAIN 顯示 `SyntacticOptimizer = true`，讓 join 順序照寫、也讓 `JTYPE` 生效 |
| `JOIN /*+ JTYPE(H) */` | 成功把 MERGEJOIN 換成 JOIN HASH；`JTYPE(M)` 在等值 join 回 WARNING 6799 並被忽略 |
| `/*+ DISTRIB(L,B) */`（未搭 `SYNTACTIC_JOIN`） | WARNING 3673 Invalid hint identifier 'DISTRIB'；加上 `SYNTACTIC_JOIN` 後變 WARNING 6818 not feasible（單節點不可行） |
| `/*+ PROJS(...) */`、`/*+ FORCE_OUTER(...) */`、`/*+ BOGUS_HINT(x) */` | 全部 WARNING 3673 Invalid hint identifier，查詢照跑 |

這代表兩件事：第一，hint 拼錯或寫在不對的位置**不會報錯失敗**，只會有警告；第二，對計畫的影響要看 EXPLAIN 的 `Optimizer Directives` 區塊與 Access Path，不能只看 SQL 有沒有加註解。

### 3.2 Session 參數：有效範圍是「這條連線」

`configuration_parameters` 是查參數的第一站。本機實查六個與 join／優化器相關的參數都在，且各有不同的 `allowed_levels`：

```sql
=> SELECT parameter_name, current_value, default_value, allowed_levels, change_requires_restart
   FROM configuration_parameters
   WHERE parameter_name IN ('DisableComplexJoinCondition','DisableFlattenSubqueryBelowOuterJoins',
     'DisableJoinCardCapping','DisableRangeJoin','EnableAggressiveParallelJoins','EnableSyntacticOptimizer')
   ORDER BY parameter_name;
            parameter_name             | current_value | default_value |     allowed_levels      | change_requires_restart
---------------------------------------+---------------+---------------+-------------------------+-------------------------
 DisableComplexJoinCondition           | 0             | 0             | SESSION, USER, DATABASE | f
 DisableFlattenSubqueryBelowOuterJoins | 0             | 0             | NODE, DATABASE          | f
 DisableJoinCardCapping                | 0             | 0             | SESSION, USER           | f
 DisableRangeJoin                      | 0             | 0             | SESSION, USER           | f
 EnableAggressiveParallelJoins         | 1             | 1             | SESSION, USER, DATABASE | f
 EnableSyntacticOptimizer              | 0             | 0             | SESSION, USER           | f
```

`allowed_levels` 是這次最重要的欄位：**`DisableFlattenSubqueryBelowOuterJoins` 根本不能設在 session 層**（只有 NODE、DATABASE），其餘五個都能用 `ALTER SESSION` 測試；沒有任何一個 `change_requires_restart = t`。優先順序依官方文件是 USER > SESSION > NODE > DATABASE，層級越高影響越廣；要做實驗，當然只碰最窄的 SESSION。

### 3.3 為什麼是 `ALTER SESSION`，不是 `SET`

`SET` 是 SQL 標準語法，但 Vertica 這些參數不認它。實測三種直覺寫法全部失敗：

```sql
=> SET DisableRangeJoin = 1;
ERROR 5286:  Unsupported SET option DisableRangeJoin
=> SHOW DisableRangeJoin;
ERROR 5287:  Unsupported SHOW option DisableRangeJoin
=> SELECT get_config_parameter('DisableRangeJoin');
ERROR 9388:  Cannot get configuration parameter DisableRangeJoin at DATABASE level; no value to return
```

正確寫法是 `ALTER SESSION SET`，查值要帶層級或看 `configuration_parameters`：

```sql
=> ALTER SESSION SET DisableRangeJoin = 1;
ALTER SESSION
=> SELECT parameter_name, current_value, default_value FROM configuration_parameters
   WHERE parameter_name='DisableRangeJoin';
  parameter_name  | current_value | default_value
------------------+---------------+---------------
 DisableRangeJoin | 1             | 0
=> SELECT get_config_parameter('DisableRangeJoin','session') AS sess_val;
 sess_val
----------
 1
=> ALTER SESSION CLEAR PARAMETER DisableRangeJoin;
ALTER SESSION
-- current_value 回到 0；SHOW SESSION DisableRangeJoin;
```

`get_config_parameter` 在沒設 session 值時回空字串（不是 0）；而 `SELECT set_config_parameter('DisableRangeJoin','1')` 沒寫 `level` 會被當成 DATABASE 層而失敗：

```sql
=> SELECT set_config_parameter('DisableRangeJoin','1');
ERROR 9389:  Cannot set configuration parameter DisableRangeJoin at DATABASE level; aborting configuration change
```

這個錯誤其實是保護：想改全庫必須明確指定，不會不小心把 session 實驗變成全域設定。加上 `'session'` 才成功：`SELECT set_config_parameter('DisableRangeJoin','1','session');` 回 `Parameter set successfully`。本篇所有開關都只用 `ALTER SESSION`；`ALTER SYSTEM`、`ALTER DATABASE`、`ALTER NODE` 一次都沒有執行。

---

## 四、Step-by-step 實測

### 4.1 建表、載入與統計

```sql
CREATE SCHEMA article_lab_opt;
CREATE TABLE article_lab_opt.dim_customer (cust_id INT NOT NULL, tier VARCHAR(8), region VARCHAR(16), credit_limit INT)
  ORDER BY cust_id SEGMENTED BY HASH(cust_id) ALL NODES;
CREATE TABLE article_lab_opt.dim_band (lo INT NOT NULL, hi INT NOT NULL, band VARCHAR(8))
  ORDER BY lo UNSEGMENTED ALL NODES;
CREATE TABLE article_lab_opt.fact_orders (order_id INT NOT NULL, cust_id INT NOT NULL, amount NUMERIC(12,2), order_date DATE)
  ORDER BY order_id SEGMENTED BY HASH(cust_id) ALL NODES;
-- 以 COPY ... FROM LOCAL '.../*.csv' DELIMITER ',' DIRECT 載入
=> SELECT count(*) FROM article_lab_opt.fact_orders;   -- 200000
=> SELECT ANALYZE_STATISTICS('article_lab_opt.fact_orders');  -- 0
```

`v_monitor.projection_storage` 實查：`dim_customer_super` 2,000 列／4,273 bytes、`dim_band_super` 8 列／133 bytes、`fact_orders_super` 200,000 列／801,913 bytes。

### 4.2 參數存在性與 session 隔離

除了 3.2 的六列，還實測了同一條 `ALTER SESSION SET` 一次設兩個參數（`DisableRangeJoin=1, DisableComplexJoinCondition=1`）成功；`ALTER SESSION CLEAR PARAMETER ALL` 後兩個都回到 0。**session 隔離**也確認了：在一個 session 內設完 `DisableRangeJoin=1` 並查到 `current_value=1`，關掉後另開一個新 session 查同一個參數，得到 **0**。所以「我在測試連線設了，怎麼同事那邊沒生效？」是正常行為；反過來說，如果設在 DATABASE 層，所有新連線都會受影響，才需要變更窗口。

### 4.3 DisableRangeJoin：RANGE JOIN 換成雜湊 join，但沒有變快

查詢：`fact_orders`（200,000 列）與 `dim_band`（8 列）用 `BETWEEN` 連接：

```sql
SELECT count(*) FROM article_lab_opt.fact_orders f
JOIN article_lab_opt.dim_band b ON f.order_id BETWEEN b.lo AND b.hi;
```

**預設（參數 0）**：

```
+-GROUPBY NOTHING [Cost: 1K, Rows: 1] (PATH ID: 1)
| +---> JOIN (RANGE JOIN) [Cost: 1K, Rows: 200K] (PATH ID: 2)
| |      Join Filter: (f.order_id >= b.lo) AND (f.order_id <= b.hi)
| | +-- Outer -> STORAGE ACCESS for f [Cost: 479, Rows: 200K] (PATH ID: 3)
| | |      Projection: article_lab_opt.fact_orders_super
| | +-- Inner -> STORAGE ACCESS for b [Cost: 34, Rows: 8] (PATH ID: 4)
| | |      Projection: article_lab_opt.dim_band_super
```

**`ALTER SESSION SET DisableRangeJoin = 1;` 之後**，EXPLAIN 最上面多出 `EE Vertica Options / DISABLE_RANGE_JOIN`：

```
+-GROUPBY NOTHING [Cost: 2K, Rows: 1] (PATH ID: 1)
| +---> JOIN HASH [Cost: 1K, Rows: 200K] (PATH ID: 2)
| |      Join Filter: (f.order_id >= b.lo) AND (f.order_id <= b.hi)
| | +-- Outer -> STORAGE ACCESS for f [Cost: 479, Rows: 200K] (PATH ID: 3)
| | +-- Inner -> STORAGE ACCESS for b [Cost: 34, Rows: 8] (PUSHED GROUPING) (PATH ID: 4)
```

計畫形狀真的變了：`JOIN (RANGE JOIN)` 變成 `JOIN HASH`，內側多了 `(PUSHED GROUPING)`，但 Cost 都是 1K、Rows 都是 200K。實跑 7 次（同一 session，含第一次）：

| 執行 | 第 1 次 | 第 2 次 | 第 3 次 | 第 4 次 | 第 5 次 | 第 6 次 | 第 7 次 | 中位數 | 最小–最大 |
|------|---------|---------|---------|---------|---------|---------|---------|--------|-----------|
| 預設 | 35.686 | 32.507 | 28.382 | 31.091 | 28.462 | 27.265 | 27.220 | **28.462 ms** | 27.220–35.686 |
| `DisableRangeJoin=1` | 29.850 | 29.077 | 31.939 | 30.761 | 29.076 | 28.028 | 28.819 | **29.077 ms** | 28.028–31.939 |

兩邊回傳都是 200,000 列。關掉 range join 反而慢 2.16%（在量測波動內）；至少這份「8 段、均勻、互不重疊」的資料上，這個開關沒有帶來好處。`JOIN (RANGE JOIN)` 需要的邊界條件（例如重疊區間或不同選擇率）本次沒有測到，不能推論它對所有資料都無效。

### 4.4 DisableJoinCardCapping：估計值會從 200K 爆到 200B

先看一般兩表 join：對 `fact_orders JOIN dim_customer`，預設與 `DisableJoinCardCapping=1` 的 EXPLAIN 完全相同（`JOIN HASH` Cost 656、Rows 200K）。真正有差的是多層 join。用四張 `fact_orders` 別名以 `cust_id` 串接（**只做 EXPLAIN，不執行**）：

```sql
EXPLAIN SELECT count(*) FROM article_lab_opt.fact_orders a
JOIN article_lab_opt.fact_orders b ON a.cust_id=b.cust_id
JOIN article_lab_opt.fact_orders c ON a.cust_id=c.cust_id
JOIN article_lab_opt.fact_orders d ON a.cust_id=d.cust_id;
```

**預設**（三層 JOIN HASH 的 Rows 全部維持 200K）：

```
+-GROUPBY NOTHING [Cost: 4K, Rows: 1] (PATH ID: 1)
| +---> JOIN HASH [Cost: 4K, Rows: 200K] (PATH ID: 2)
| | +-- Outer -> JOIN HASH [Cost: 3K, Rows: 200K] (PATH ID: 3)
| | | +-- Outer -> JOIN HASH [Cost: 1K, Rows: 200K] (PATH ID: 4)
```

**`ALTER SESSION SET DisableJoinCardCapping = 1;`** 之後，EXPLAIN 會多一段 `Opt Vertica Options / DISABLE_JOIN_CARD_CAPPING`，估計值一路乘下去：

```
+-GROUPBY NOTHING [Cost: 158M, Rows: 1] (PATH ID: 1)
| +---> JOIN HASH [Cost: 80M, Rows: 200B] (PATH ID: 2)
| | +-- Outer -> JOIN HASH [Cost: 799K, Rows: 2B] (PATH ID: 3)
| | | +-- Outer -> JOIN HASH [Cost: 9K, Rows: 20M] (PATH ID: 4)
```

也就是 Rows **200K → 20M → 2B → 200B**（200K 的 1,000,000 倍）、Cost **4K → 158M**（39,500 倍）。這正是「預防災難」的 cap：預設不讓多層 join 的估計無限乘積；關掉後優化器會認真面對「4 張 20 萬列的表照 cust_id 自連接」的理論列數。另外補測兩張表的 `CROSS JOIN`：預設與關閉後都是 `JOIN (CROSS JOIN)` Cost 958、Rows **40B**，可見 cap 不是對所有 join 一律截斷。這條 4-way 查詢沒有實際執行；若真跑，200B 列不可能在合理時間內完成。

### 4.5 DisableComplexJoinCondition：有這個參數，但本次兩個形狀看不出差異

官網把「complex join」放在比較進階的語意章節（例如 `CROSS COMPLEX JOIN`）。本機用兩個常見的「複雜條件」查詢測試：一是 `OR` 連接：

```sql
SELECT count(*) FROM article_lab_opt.dim_customer a
JOIN article_lab_opt.dim_customer b
  ON (a.cust_id = b.cust_id OR a.credit_limit = b.credit_limit)
WHERE a.cust_id <= 200 AND b.cust_id <= 200;
```

預設與 `DisableComplexJoinCondition=1` 的 EXPLAIN 都是 `JOIN HASH [Cost: 44, Rows: 200]`、`Join Filter: ((a.cust_id = b.cust_id) OR (a.credit_limit = b.credit_limit))`，Outer/Inner 各 200 列；兩邊都回傳 **460** 列，7 次中位數 **28.439 ms → 29.356 ms**（+3.22%）。二是純量與子查詢的交叉連接：

```sql
SELECT (SELECT max(amount) FROM article_lab_opt.fact_orders)
     + (SELECT max(credit_limit) FROM article_lab_opt.dim_customer);
```

兩邊都是 `JOIN (CROSS JOIN)` Cost 547、Rows 1，沒有出現 `COMPLEX` 字樣，計畫也相同。**結論只能到這裡**：參數確實存在且允許 SESSION/USER/DATABASE，但本次的 OR join 與 scalar subquery 形狀沒有可觀察的差異；其他 complex join 語法是否觸發，本機未驗證，標為未確認。

### 4.6 DisableFlattenSubqueryBelowOuterJoins：不能只改 session

先看預設行為。把一個沒有聚合、沒有 GROUP BY 的子查詢放在 LEFT JOIN 下方：

```sql
EXPLAIN SELECT count(*) FROM article_lab_opt.dim_customer c
LEFT JOIN (SELECT cust_id, amount FROM article_lab_opt.fact_orders) s
  ON c.cust_id = s.cust_id;
```

預設計畫直接把它攤平，子查詢節點消失，變成對 `fact_orders_super` 的 `STORAGE ACCESS`：

```
+-GROUPBY NOTHING [Cost: 696, Rows: 1] (PATH ID: 1)
| +---> JOIN HASH [RightOuter] [Cost: 656, Rows: 200K] (PATH ID: 2)
| |      Join Cond: (c.cust_id = fact_orders.cust_id)
| | +-- Outer -> STORAGE ACCESS for fact_orders [Cost: 479, Rows: 200K] (PATH ID: 3)
| | +-- Inner -> STORAGE ACCESS for c [Cost: 17, Rows: 2K] (PATH ID: 4)
```

但這個參數**無法在 session 層關掉**：

```sql
=> ALTER SESSION SET DisableFlattenSubqueryBelowOuterJoins = 1;
ROLLBACK 9389:  Cannot set configuration parameter DisableFlattenSubqueryBelowOuterJoins at SESSION level; aborting configuration change
```

`configuration_parameters.allowed_levels` 寫的是 `NODE, DATABASE`。依照本次「只使用 session 層 SET、不改全域」的原則，**切換後的行為未實測**；要驗它必須有 NODE 或 DATABASE 層變更窗口與核准，這也正好說明為什麼有些參數不能拿來做臨時 workaround。

### 4.7 EnableAggressiveParallelJoins：單節點上沒有可見差異

把預設值 1 改成 0，測三表 join（`fact_orders` join `dim_customer`，再 `BETWEEN` join `dim_band`）：兩邊 EXPLAIN 完全一致，都是 `JOIN (RANGE JOIN)` Cost 2K、內層 `JOIN HASH` Cost 656。7 次執行中位數 **52.202 ms（預設 1）→ 51.982 ms（設 0）**，差 -0.42%，回傳都是 200,000 列。兩表基準 join 的 EXPLAIN 也沒變（Cost 656、Rows 200K）。單節點沒有跨節點的平行 join 可觀察，**多節點上的效果本機未實測**；官方描述是「在更多地方啟用平行 join，代價是較大的資源消耗」，要不要關，應該用多節點與實際並發來驗。

### 4.8 Hints 實測：label、SKIP_STATISTICS、JTYPE

**label**：`SELECT /*+ label(opt_label_demo) */ ...` 執行後，查 `v_monitor.query_requests`：

```sql
=> SELECT request_label, success FROM v_monitor.query_requests WHERE request_label='opt_label_demo';
  request_label  | success
-----------------+---------
 opt_label_demo  | t
```

要追蹤測試查詢，查 `query_requests.request_label`；`query_profiles` 沒有 `label` 欄位（`WHERE label=...` 回 ERROR 2624 Column "label" does not exist）。

**SKIP_STATISTICS**：

```sql
EXPLAIN SELECT /*+ SKIP_STATISTICS */ count(*) FROM article_lab_opt.fact_orders f
JOIN article_lab_opt.dim_customer c ON f.cust_id=c.cust_id;
```

```
Optimizer Directives
----------------------
SkipStats = true

+-GROUPBY NOTHING [Cost: 1K, Rows: 1 (STATISTICS SKIPPED)] (PATH ID: 1)
| +---> JOIN HASH [Cost: 1K, Rows: 10K (STATISTICS SKIPPED)] (PATH ID: 2)
| | +-- Outer -> STORAGE ACCESS for f [Cost: 604, Rows: 10K (STATISTICS SKIPPED)] (PATH ID: 3)
| | +-- Inner -> STORAGE ACCESS for c [Cost: 604, Rows: 10K (STATISTICS SKIPPED)] (PATH ID: 4)
```

跟正常計畫（Cost 656、Rows 200K，f 是 200K、c 是 2K）相比，兩張表都被當成 10K。這是**診斷**缺統計的好工具，不是修效能的手段。

**SYNTACTIC_JOIN + JTYPE(H)**：原本兩側先分組排序的查詢，優化器預設選 `JOIN MERGEJOIN(inputs presorted)`（Cost 564、Rows 2K）。加上 `/*+ SYNTACTIC_JOIN */` 與 `JOIN /*+ JTYPE(H) */` 後：

```
+-GROUPBY NOTHING [Cost: 570, Rows: 1] (PATH ID: 1)
| +---> JOIN HASH [Cost: 568, Rows: 2K] (PATH ID: 2)
```

EXPLAIN 上方出現 `Optimizer Directives / SyntacticOptimizer = true`；子查詢的 `GROUPBY HASH (SORT OUTPUT)` 也不再強制排序輸出。結果都是 2,000 列，但 7 次中位數從 **16.962 ms 變 17.928 ms**（+5.70%），強制改 hash 並沒有更快。`JTYPE(M)` 寫在等值 join 上則被拒：`WARNING 6799: Hint JType(M) is not feasible and will be ignored`。

**其他 hint 警告**（全部是實際輸出）：

```sql
/*+ BOGUS_HINT(x) */                → WARNING 3673: Invalid hint identifier 'BOGUS_HINT'
/*+ PROJS('fact_orders_super') */   → WARNING 3673: Invalid hint identifier 'PROJS'
/*+ FORCE_OUTER(f,1) */             → WARNING 3673: Invalid hint identifier 'FORCE_OUTER'
/*+ DISTRIB(B,B) */（無 SYNTACTIC_JOIN）→ WARNING 3673: Invalid hint identifier 'DISTRIB'
/*+ DISTRIB(L,B) */（有 SYNTACTIC_JOIN）→ WARNING 6818: Input operations specified for Hint Distrib(L,B) is not feasible and will be ignored
/*+ DISTRIB(R,B) */（有 SYNTACTIC_JOIN）→ WARNING 6818: Input operations specified for Hint Distrib(R,B) is not feasible and will be ignored
```

`DISTRIB` 的 6818 在單節點上不可行是合理的（只有一個節點可放）；官方文件也說明 DISTRIB 必須搭配 SYNTACTIC_JOIN 與 ANSI join 語法。`FORCE_OUTER` 不是 hint，官方機制是 `EnableForceOuter` 參數加 `ALTER TABLE ... FORCE OUTER`；本次沒有改任何表，僅記錄 hint 寫法的錯誤訊息。

### 4.9 根因：統計沒收，所有開關都只是貼膠帶

在 lab 裡用 CTAS 建一張沒有統計的 200,000 列表：

```sql
CREATE TABLE article_lab_opt.fact_nostats AS SELECT * FROM article_lab_opt.fact_orders;
EXPLAIN SELECT count(*) FROM article_lab_opt.fact_nostats f
JOIN article_lab_opt.dim_customer c ON f.cust_id=c.cust_id;
```

收統計前：

```
+-GROUPBY NOTHING [Cost: 637, Rows: 1 (NO STATISTICS)] (PATH ID: 1)
| +---> JOIN HASH [Cost: 632, Rows: 10K (NO STATISTICS)] (PATH ID: 2)
| | +-- Outer -> STORAGE ACCESS for f [Cost: 604, Rows: 10K (NO STATISTICS)] (PATH ID: 3)
| | +-- Inner -> STORAGE ACCESS for c [Cost: 17, Rows: 2K] (PATH ID: 4)
```

```sql
=> SELECT ANALYZE_STATISTICS('article_lab_opt.fact_nostats');
 ANALYZE_STATISTICS
--------------------
                  0
```

收統計後：

```
+-GROUPBY NOTHING [Cost: 735, Rows: 1] (PATH ID: 1)
| +---> JOIN HASH [Cost: 656, Rows: 200K] (PATH ID: 2)
| | +-- Outer -> STORAGE ACCESS for f [Cost: 479, Rows: 200K] (PATH ID: 3)
| | +-- Inner -> STORAGE ACCESS for c [Cost: 17, Rows: 2K] (PATH ID: 4)
```

Rows 從 10K 校正到 200K（實際 `count(*)` = 200,000），Cost 632 → 656。這比任何 hint 都根本：優化器連表有 20 萬列都不知道時，後面的 join 選擇、廣播與否、資源估算都建立在錯的數字上。`SKIP_STATISTICS` 的 4.8 結果正好反過來證明同一件事。

---

## 五、成本與時間分析

把四組有實際執行的 7 次量測放在一起（毫秒；同一個 session、同一份資料、無刪除重跑）：

| 情境 | 預設中位數 | 切換後中位數 | 變化 | 回傳列數 |
|------|------------|--------------|------|----------|
| Range join：`DisableRangeJoin=0 → 1` | 28.462 | 29.077 | +2.16% | 200,000 |
| OR join：`DisableComplexJoinCondition=0 → 1` | 28.439 | 29.356 | +3.22% | 460 |
| 3-way join：`EnableAggressiveParallelJoins=1 → 0` | 52.202 | 51.982 | -0.42% | 200,000 |
| Merge→Hash：預設 vs `SYNTACTIC_JOIN+JTYPE(H)` | 16.962 | 17.928 | +5.70% | 2,000 |

幾個觀察：

1. **計畫改變 ≠ 變快**：Range join 與 JTYPE(H) 都真的改了 EXPLAIN 的節點名稱，但時間都沒有下降。此次資料量小（200K 列、0.8 MB 投影），差異多在幾毫秒內；若要驗證 hint 的收益，至少要在目標資料量、目標並發下量測，而不是只看 EXPLAIN。
2. **Cost 是相對值，不是秒數**：JTYPE(H) 的 join Cost 568 比 MERGEJOIN 的 564 高，時間也較慢（17.928 vs 16.962 ms）；但 Range join 的 JOIN HASH Cost 與 RANGE JOIN 都是 1K，時間卻慢 2.16%。成本模型只能幫你排序候選計畫，不能當 stopwatch。
3. **估計值會被 cap 修飾**：4-way self join 的預設計劃 Rows 全部 200K，關掉 cap 後變 200B。對「會不會爆記憶體」的預判，要記得 default 有 capping；也別拿關掉 cap 的估計直接當真實列數。
4. **Session 開關的生命週期只有一條連線**：好處是安全（不影響其他 session，新連線就回預設）；壞處是應用程式每次新連線都要重設，否則行為不一致。若確實需要長期生效，應該走 DATABASE/NODE 變更流程，而不是把 `ALTER SESSION` 塞進每次連線。

---

## 六、常見錯誤與反模式

| 現象 | 真正原因 | 處理 |
|------|----------|------|
| `SET DisableRangeJoin = 1` 回 ERROR 5286 Unsupported SET option | 這些不是 SQL `SET` 支援的參數 | 用 `ALTER SESSION SET DisableRangeJoin = 1;` |
| `SHOW DisableRangeJoin` 回 ERROR 5287 Unsupported SHOW option | `SHOW` 不是這樣用 | 用 `SHOW SESSION DisableRangeJoin;` 或查 `configuration_parameters` |
| `get_config_parameter('X')` 回 ERROR 9388 | 省略 level 會去讀 DATABASE 層，沒有值就報錯 | 帶 `'session'` 讀 session，或直接查 `configuration_parameters.current_value` |
| `set_config_parameter('X','1')` 回 ERROR 9389 | 省略 level 等於改 DATABASE 層 | 明確傳 `'session'`；全庫變更要另外走變更流程 |
| 以為 `DisableFlattenSubqueryBelowOuterJoins` 可以用 session 設 | `allowed_levels` 只有 NODE、DATABASE；實測回 ROLLBACK 9389 | 規劃 NODE/DATABASE 變更窗口，不在測試 session 硬試 |
| 加了 hint 以為生效 | 拼錯或不支援只出 WARNING 3673、6799、6818，查詢照跑 | 看 EXPLAIN 的 `Optimizer Directives`、Access Path 與 `SHOW WARNINGS`；用 EXPLAIN 驗證前後 |
| `/*+ PROJS(...) */` 以為可以指定投影 | 25.4 實測 WARNING 3673 Invalid hint identifier 'PROJS' | 用 `SELECT ... FROM schema.projection` 直接讀指定投影，或重新設計投影 |
| `/*+ DISTRIB(B,B) */` 以為可以強制廣播 | 必須搭配 `SYNTACTIC_JOIN`；單節點即使加上也只 WARNING 6818 不可行 | 在 ≥2 節點叢集用 `EXPLAIN` 驗證；單節點不要期待看得到分散式 join 行為 |
| 把 `SKIP_STATISTICS` 當成效能修正 | 它是故意忽略統計，Rows 會變 10K、Cost 變 1K | 當診斷工具；修正方式是 `ANALYZE_STATISTICS` |
| 以為 Cost 下降一定變快 | 本次 Range join 同 Cost 1K、JTYPE(H) Cost 較高但時間較慢；Cost 是模型值 | 以相同資料與並發實跑 7 次，取中位數 |
| 把 4-way self join 在 `DisableJoinCardCapping=1` 下真的執行 | 估計 Rows 200B、Cost 158M，可能吃爆資源 | 只做 EXPLAIN；需要的話先加限制或縮小資料 |
| 以為 `query_profiles` 有 label 欄位 | 25.4 的 label 記在 `v_monitor.query_requests.request_label`，`query_profiles` 沒有此欄 | 查 `query_requests`；`query_profiles` 的 `identifier` 不是 label |

---

## 七、風險與建議

**現在就能做（唯讀／低風險）**

* 先查 `configuration_parameters` 的 `allowed_levels`、`default_value` 與 `change_requires_restart`，確認參數真的存在且可以在 SESSION 層設定。
* 用 `ALTER SESSION SET ...` 做單一連線實驗，結束時 `ALTER SESSION CLEAR PARAMETER ...` 或直接關連線；用 `SHOW SESSION <param>` 確認目前值。
* 每個實驗查詢加 `/*+ label(名稱) */`，事後用 `SELECT ... FROM v_monitor.query_requests WHERE request_label='名稱'` 找回原始 SQL 與成功狀態。
* 對任何 hint 或參數變更，先比 `EXPLAIN` 的 Access Path、`EE Vertica Options`、`Opt Vertica Options` 與 `Optimizer Directives`，再實跑多次取中位數；本次四組切換全部沒有加速，這是正常的實驗結果。
* 把 `/*+ SKIP_STATISTICS */` 當「缺統計長什麼樣」的檢查：若加上後計畫明顯改變，先回頭檢查 `ANALYZE_STATISTICS` 是否收過、是否過期。

**需要變更（要窗口／要核准）**

* `ALTER DATABASE`、`ALTER NODE`、`ALTER USER` 層級的參數變更會影響其他連線或整個叢集；尤其是 `DisableFlattenSubqueryBelowOuterJoins` 只允許 NODE/DATABASE，必須先排變更窗口、確認回滾（`CLEAR`）步驟，並在變更後用新連線驗證。
* 把 hint 寫進正式應用 SQL 前，先確認它沒有被版本或統計變化打敗：`PROJS` 在 25.4 已經只給警告，`JTYPE(M)` 可能因可行性被忽略；依賴 hint 的程式要能容忍 hint 被忽略。
* 真正持久的修正順序仍是：**補統計／修正投影設計 → 再看是否需要 hint 或 session 參數**。本次 `fact_nostats` 在 `ANALYZE_STATISTICS` 後 Rows 由 10K 變 200K，這比任何 join 開關都直接。
* 分類與追蹤：若 team 決定在某條 SQL 使用 hint，記錄當時的 EXPLAIN 與量測數據，之後升級版本或大量載入後重跑一次；不要把「上個月加了 hint 變快」當成永久保證。

---

## 八、參考資料

* [Hints（Vertica 25.4）](https://docs.vertica.com/25.4.x/en/sql-reference/language-elements/hints/)
* [LABEL hint（Vertica 25.4）](https://docs.vertica.com/25.4.x/en/sql-reference/language-elements/hints/label/)
* [SKIP_STATISTICS hint（Vertica 25.4）](https://docs.vertica.com/25.4.x/en/sql-reference/language-elements/hints/skip-statistics/)
* [SYNTACTIC_JOIN hint（Vertica 25.4）](https://docs.vertica.com/25.4.x/en/sql-reference/language-elements/hints/syntactic-join/)
* [JTYPE hint（Vertica 25.4）](https://docs.vertica.com/25.4.x/en/sql-reference/language-elements/hints/jtype/)
* [DISTRIB hint（Vertica 25.4）](https://docs.vertica.com/25.4.x/en/sql-reference/language-elements/hints/distrib)
* [ALTER SESSION（Vertica 25.4）](https://docs.vertica.com/25.4.x/en/sql-reference/statements/alter-statements/alter-session/)
* [Configuration parameters（Vertica 25.4）](https://docs.vertica.com/25.4.x/en/sql-reference/config-parameters/)
* [Configuration parameter management（Vertica 25.4）](https://docs.vertica.com/25.4.x/en/admin/configuring-db/config-parameter-management/)
* [Collecting database statistics（Vertica 25.4）](https://docs.vertica.com/25.4.x/en/admin/collecting-db-statistics)
