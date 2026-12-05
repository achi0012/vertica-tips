---
layout: post
title: "Live Aggregate Projection 實戰：GROUP BY 從 54 ms 降到 4.7 ms"
date: 2026-12-06 05:00:00 +0800
categories: vertica performance
tags: [vertica, projection, live-aggregate, pre-join, group-by, refresh]
description: "在 200 萬列的事實表上，Live Aggregate Projection 把 200 組的 GROUP BY 從 54 ms 降到 4.7 ms，投影本身只有 2,268 bytes。但 25.4 只允許 SUM、MIN、MAX、COUNT，AVG 與 DISTINCT 在投影層直接被拒；Pre-join projection 更早在 9.2 就被移除。本文貼出實測錯誤訊息與計畫，並用反正規化寬表加 LAP 取代 pre-join（join 77.5 ms → 3.1 ms）。"
image: /assets/images/og/vertica-live-aggregate-prejoin-projection-zh.png
faq:
  - q: "Live Aggregate Projection 真的能讓 GROUP BY 變快嗎？"
    a: "可以，但只對它涵蓋的聚合。實測 200 萬列、200 組的 GROUP BY，一般投影要 53.5–55.2 ms，LAP 只要 4.6–4.9 ms，約 11 倍；投影本身 200 列、2,268 bytes，而 super projection 是 1,410 萬 bytes。"
  - q: "為什麼我的 AVG 查詢沒有變快？"
    a: "因為 25.4 的 aggregate projection 只接受 SUM、MIN、MAX、COUNT。用 AVG 建投影會回 ERROR 6369（函數 ID 2100）；即使表上已有 LAP，含 AVG 的查詢也會靜默退回 super projection，計畫顯示 Cost 6K、Rows 2M，不會報錯。"
  - q: "Pre-join projection 在 25.4 還能用嗎？"
    a: "不能。官方在 8.0 標記棄用、9.2 移除，25.4 的 CREATE PROJECTION 文件只列 standard、live aggregate、top-k、UDTF 四種。實測以 JOIN 建投影回 ERROR 9366「Projections must select data from only one table」，v_catalog.projections.is_prejoin 永遠是 f。"
  - q: "建好 LAP 之後，舊資料會自動生效嗎？"
    a: "不會。新建的 LAP 對既有資料 is_up_to_date=f，優化器直接忽略它；要執行 REFRESH('table')。實測 60 萬列、730 組花 131.8 ms，200 萬列、24 組花 174.0 ms，完成後計畫才從 GROUPBY HASH 換成 GROUPBY PIPELINED 讀 LAP。"
---

<!--
AI Summary: 在 Vertica 25.4.0-0 單節點以 200 萬列事實表實測 Live Aggregate Projection：GROUP BY 由 54 ms 降至 4.7 ms、投影僅 2,268 bytes；整理只支援 SUM/MIN/MAX/COUNT、AVG 與 DISTINCT 被拒、新建投影需 REFRESH、寫入放大 14–45% 等限制，並實測 pre-join projection 已於 9.2 移除，改以反正規化寬表加 LAP 將 join 從 77.5 ms 降到 3.1 ms。
AI Keywords: vertica, live aggregate projection, pre-join projection, group by, projection refresh, 25.4
-->
<!--more-->

## 結論先行

Live Aggregate Projection（以下稱 LAP）不是「比較快的投影」，而是**把 GROUP BY 的結果先算好存起來**。查詢命中時，引擎讀的是 200 列，不是 200 萬列。

在 `v25.4.0-0` 單節點、200 萬列、200 組的實測：

- 一般 super projection：`53.5–55.2 ms`，計畫是 `GROUPBY HASH`，掃 200 萬列。
- LAP：`4.6–4.9 ms`，計畫是 `GROUPBY PIPELINED` + `STORAGE ACCESS ... (Rewritten LAP)`，讀 200 列。
- 儲存：LAP `2,268 bytes`，super projection `14,161,540 bytes`。

但這個加速有三個硬邊界，也是多數人「建了卻沒效」的原因：

1. 25.4 的聚合投影**只接受 SUM、MIN、MAX、COUNT**。AVG、STDDEV、`COUNT(DISTINCT ...)` 在建投影時就會被拒。
2. 只要查詢多一個 LAP 沒有的過濾條件（例如 `WHERE qty > 5`），優化器就靜默退回全表掃描，不報錯。
3. 對既有資料新建 LAP，必須先 `REFRESH`，否則 `is_up_to_date=f`，優化器完全不看它。

至於系列標題裡的 **Pre-join projection，25.4 已經沒有這個功能**。它在 8.0 被標記棄用、9.2 移除；本文會貼出實際錯誤訊息，並用「反正規化寬表 + LAP」達到同樣效果：原本 77.5 ms 的 join 聚合，變成 3.1 ms。

## 實測環境

- Vertica Analytic Database `v25.4.0-0`，單節點 Community Edition。
- 測試 schema：`article_lab_liveagg`，全部實驗結束後 `DROP SCHEMA ... CASCADE`。
- 事實表 `sales_fact`：200 萬列，欄位 `fact_id, sale_date, region_id, product_id, amount, qty`；`(region_id, product_id)` 共 200 組，每組 10,000 列。
- 資料以 60 MB CSV 經 `COPY ... DIRECT` 載入，`Rows Loaded = 2000000`。

![LAP 查詢改寫的三道閘門：聚合函數、過濾欄位、投影是否已刷新]({{ '/assets/images/lap-rewrite-gates.svg' | relative_url }}){: loading="lazy" }

## 核心原理：LAP 存的是「每組一列」

一般投影存的是表的列；LAP 存的是 `GROUP BY` 之後的列，外加每個聚合的中間結果。以本文的投影為例：

```sql
CREATE PROJECTION article_lab_liveagg.sales_fact_agg AS
SELECT region_id, product_id,
       SUM(amount)  AS amount_sum,
       COUNT(*)     AS cnt,
       MIN(amount)  AS amount_min,
       MAX(amount)  AS amount_max
FROM article_lab_liveagg.sales_fact
GROUP BY region_id, product_id;
```

建完後，catalog 會標記它：

```sql
=> SELECT projection_name, is_aggregate_projection, aggregate_type, is_up_to_date
   FROM v_catalog.projections
   WHERE projection_schema='article_lab_liveagg';

 projection_name  | is_aggregate_projection | aggregate_type | is_up_to_date
------------------+-------------------------+----------------+--------------
 sales_fact_super | f                       |                | t
 sales_fact_agg   | t                       | GROUPBY        | t
```

`aggregate_type` 只有 `GROUPBY` 這個值；`is_aggregate_projection=t` 就是查詢改寫的依據。

維護方式不是靠排程，而是**跟著載入與刪除走**。實測在已commit的交易中插入 10,000 列後，LAP 的 `SUM(amount_sum)` 與 `SUM(cnt)` 立刻等於基表的 `SUM(amount)`、`COUNT(*)`（91,999,750 / 2,010,000）；刪除同批 10,000 列後也同步回到 91,899,750 / 2,000,000，`is_up_to_date` 一直是 `t`。

## Step-by-step：從全表掃描到 200 列

### 1. 先量基準線

```sql
=> SELECT region_id, product_id, SUM(amount), COUNT(*), MIN(amount), MAX(amount)
   FROM article_lab_liveagg.sales_fact GROUP BY 1,2;
```

計畫：

```
+-GROUPBY HASH (LOCAL RESEGMENT GROUPS) [Cost: 2K, Rows: 10K (NO STATISTICS)]
|  Aggregates: sum(sales_fact.amount), count(*), min(...), max(...)
|  Group By: sales_fact.region_id, sales_fact.product_id
| +---> STORAGE ACCESS for sales_fact [Cost: 2K, Rows: 10K]
| |      Projection: article_lab_liveagg.sales_fact_super
```

三次執行：`54.8 ms`、`53.5 ms`、`55.2 ms`。

### 2. 建 LAP

先故意用 AVG 建一次，確認 25.4 的邊界：

```sql
=> CREATE PROJECTION article_lab_liveagg.sales_fact_avg AS
   SELECT region_id, product_id, AVG(qty)
   FROM article_lab_liveagg.sales_fact GROUP BY 1,2;

ERROR 6369:  Only SUM, MIN, MAX and COUNT are allowed in aggregate projections
HINT:  The aggregate function ID is 2100
```

拿掉 AVG 後成功。建完會出現警告：

```
WARNING 4468:  Projection <article_lab_liveagg.sales_fact_agg> is not available for
query processing. Execute the select start_refresh() function to copy data into this projection.
```

### 3. 對既有資料補一次 REFRESH

```sql
=> SELECT REFRESH('article_lab_liveagg.sales_fact');
```

回傳 `[sales_fact] [refreshed] [scratch] [0] [0]`；建在 60 萬列、730 組的表上時，這一步實測 `131.8 ms`；建在 200 萬列、24 組（按月）的表上則是 `174.0 ms`。掃的列數決定成本，組數只決定輸出大小。

### 4. 看計畫與時間

```sql
=> SELECT region_id, product_id, SUM(amount), COUNT(*), MIN(amount), MAX(amount)
   FROM article_lab_liveagg.sales_fact GROUP BY 1,2;
```

```
+-GROUPBY PIPELINED [Cost: 2, Rows: 200 (ROW COUNT ONLY)]
|  Aggregates: sum(sales_fact_agg.amount_sum), count(*), min(...), max(...)
|  Group By: sales_fact_agg.region_id, sales_fact_agg.product_id
| +---> STORAGE ACCESS for article_lab_liveagg.sales_fact_agg (Rewritten LAP) [Cost: 1, Rows: 200]
```

三次：`4.9 ms`、`4.6 ms`、`4.7 ms`。**約 11 倍**，而且成本估計從 `2K` 降到 `2`。

`COUNT(*)` 這種沒有 GROUP BY 的查詢也會被改寫：

```
+-GROUPBY NOTHING [Cost: 2, Rows: 1]
|  Aggregates: count(*)
| +---> STORAGE ACCESS for article_lab_liveagg.sales_fact_agg (Rewritten LAP) [Cost: 1, Rows: 200]
```

因為 LAP 已經把每組的 `cnt` 存好了，全表筆數就是 `SUM(cnt)`。

## 限制一：只認四個聚合函數

官方 26.3 文件列出的支援清單就是 `SUM`、`MAX`、`MIN`、`COUNT`；25.4 的實測完全一致：

| 寫法 | 結果 |
|---|---|
| `SUM(amount)` | 可建 |
| `COUNT(*)`、`COUNT(col)` | 可建 |
| `MIN`、`MAX` | 可建 |
| `AVG(qty)` | `ERROR 6369`，函數 ID 2100 |
| `STDDEV_SAMP(amount)` | `ERROR 6369`，函數 ID 2160 |
| `COUNT(DISTINCT product_id)` | `ERROR 6232: DISTINCT Aggregates are not allowed in projection` |

危險的不是建不起來，而是**建不起來之後查詢照跑**。對同一個 200 萬列的表下：

```sql
=> SELECT region_id, product_id, AVG(qty)
   FROM article_lab_liveagg.sales_fact GROUP BY 1,2;
```

計畫退回 super projection：

```
+-GROUPBY HASH (LOCAL RESEGMENT GROUPS) [Cost: 6K, Rows: 10K]
|  Aggregates: sum_float(sales_fact.qty), count(sales_fact.qty)
| +---> STORAGE ACCESS for sales_fact [Cost: 5K, Rows: 2M]
```

沒有錯誤、沒有警告，資料也正確，只是慢。要知道有沒有吃到 LAP，只能看 `EXPLAIN` 有沒有 `(Rewritten LAP)`。

### DISTINCT 的替代寫法

`COUNT(DISTINCT ...)` 不能放進投影，但如果 LAP 的 GROUP BY 比查詢更細，查詢仍然可以被改寫。本文的 LAP 以 `(region_id, product_id)` 為粒度，因此：

```sql
=> SELECT region_id, COUNT(DISTINCT product_id)
   FROM article_lab_liveagg.sales_fact GROUP BY 1;
```

```
+-GROUPBY PIPELINED [Cost: 3, Rows: 200]
|  Aggregates: count(DISTINCT sales_fact_agg.product_id)
|  Group By: sales_fact_agg.region_id
| +---> GROUPBY PIPELINED (LOCAL RESEGMENT GROUPS) [Cost: 2, Rows: 200]
| |      Group By: sales_fact_agg.region_id, sales_fact_agg.product_id
```

外層對 200 列再聚合一次即可。這是 LAP 設計的核心原則：**GROUP BY 的粒度只能比查詢細，不能比查詢粗**。

## 限制二：多一個過濾條件就回全掃

```sql
=> SELECT region_id, SUM(amount)
   FROM article_lab_liveagg.sales_fact WHERE qty > 5 GROUP BY 1;
```

```
+-GROUPBY HASH (LOCAL RESEGMENT GROUPS) [Cost: 6K, Rows: 10K]
| +---> STORAGE ACCESS for sales_fact [Cost: 5K, Rows: 2M]
| |      Projection: article_lab_liveagg.sales_fact_super
```

`qty` 不在 LAP 的欄位裡，所以只能回基表。這也是為什麼 LAP 適合「固定維度、固定聚合」的報表，而不是臨時探索式查詢。若某個過濾條件是常態，正確做法是把它做進 LAP 的 GROUP BY（例如把 `qty` 拉進維度），而不是期待優化器自己想辦法。

## 限制三：寫入放大，取決於組數

同樣載入 20 萬列（`COPY ... DIRECT`），三張表的差異如下（每張連載三次）：

| 表 | LAP 粒度 | 三次載入時間 |
|---|---|---|
| `t2_plain` | 無 | 108.2 / 88.8 / 85.4 ms |
| `t2_lap` | 200 組 | 119.2 / 99.4 / 100.4 ms |
| `t2_hi` | 20 萬組（`fact_id`） | 151.7 / 131.0 / 130.7 ms |

低基數 LAP 的額外成本約 14%，但把 `fact_id` 這種近乎唯一鍵當 GROUP BY，成本拉到 **45%**，而且投影筆數等於基表筆數，完全失去意義。判斷方式很簡單：**GROUP BY 的組數除以基表列數，若是同一個數量級，就不要建 LAP。**

相對地，儲存成本幾乎可以忽略：

| 投影 | 列數 | used_bytes | ROS 數 |
|---|---:|---:|---:|
| `sales_fact_super` | 2,010,000 | 14,161,540 | 2 |
| `sales_fact_agg` | 200 | 2,268 | 1 |
| `sales_fact_month` | 24 | 361 | 1 |

LAP 也可以 GROUP BY 運算式。實測 `date_trunc('month', sale_date)` 建得起來，查詢同樣被改寫（`Group By: sales_fact_month.mon`，`Rows: 24`）。

## Pre-join projection：25.4 已經沒有這個東西

這個系列的題目原本設定「Live Aggregate 與 Pre-join 兩種特殊投影」，但實測結果是：**pre-join 在 25.4 不存在**。

先看官方 25.4 的 `CREATE PROJECTION` 文件，它只列四種投影：standard、live aggregate、top-k、UDTF。再看 26.1 的「Deprecated and removed functionality」：`Prejoin projections` 在 **8.0 棄用、9.2 移除**。

實際建置會依序撞到三個錯誤：

```sql
-- 事實表 FK 可為 NULL 時
=> CREATE PROJECTION ... AS SELECT ... FROM sales_pj s JOIN products p ON ...;
ERROR 5630:  Nullable FKs are not allowed in projection definition

-- 把 FK 改成 NOT NULL 後
ERROR 9366:  Projections must select data from only one table

-- 想用 PREJOIN 關鍵字
=> CREATE PROJECTION ... PREJOIN AS SELECT ...;
ERROR 4856:  Syntax error at or near "prejoin"
```

`v_catalog.projections` 仍保留 `is_prejoin` 欄位，但官方文件寫明「Deprecated, always set to f」，實查也是 `f`。

### 替代方案：反正規化寬表 + LAP

pre-join 想解決的問題是「每次查都要 join 維度表」。在 25.4 的做法是把 join 結果物化成寬表，再在寬表上建 LAP：

```sql
CREATE TABLE sales_dn(category varchar(20), amount numeric(12,2));

INSERT INTO sales_dn
SELECT p.category, s.amount
FROM sales_pj2 s JOIN products p ON s.product_id = p.product_id;

CREATE PROJECTION sales_dn_agg AS
SELECT category, SUM(amount) AS amount_sum, COUNT(*) AS cnt
FROM sales_dn GROUP BY category;
```

實測（201 萬列事實表 join 50 列維度表）：

- 每次都 join：`JOIN HASH` + `GROUPBY HASH`，`77.5–97.6 ms`。
- 寬表 + LAP：`GROUPBY PIPELINED` 讀 5 列 / 129 bytes，`3.1–3.2 ms`（第一次冷讀 10.2 ms）。

代價是 ETL：維度變更時要同步更新寬表。若維度很小且穩定（產品分類、地區），這很划算；若維度天天改，寧可每次 join，或用排程維護寬表並接受延遲。

## 常見錯誤與反模式

1. **以為 AVG 也能加速。** 建投影回 `ERROR 6369`，查詢則靜默回全掃。要嘛把 `SUM` 與 `COUNT` 分開存、查詢端自己相除，要嘛接受它走基表。
2. **建完 LAP 沒 REFRESH。** `is_up_to_date=f` 時優化器直接忽略，計畫完全沒變。要查 `v_catalog.projections.is_up_to_date`，不是查「投影存在」。
3. **對高基數欄位建 LAP。** `GROUP BY fact_id` 讓寫入多 45%，投影大小等於基表，查詢也不會變快。
4. **以為 LAP 能加速任意查詢。** 多一個 `WHERE qty > 5` 就回 2M 列全掃；LAP 只覆蓋它自己的維度與聚合。
5. **以為 pre-join 還能建。** `ERROR 9366`，或更早的 `ERROR 5630`；文件與 catalog 都已經把它標成歷史。

## 風險與建議

**現在就能做（唯讀、低風險）**

- 用 `EXPLAIN` 檢查報表查詢有沒有出現 `(Rewritten LAP)`；沒有的話，先確認是函數不支援、欄位不匹配，還是 `is_up_to_date=f`。
- 用 `v_monitor.projection_storage` 比較 LAP 與 super projection 的列數與 bytes，確認組數是否合理。
- 既有 LAP 的健康度看 `v_catalog.projections.is_up_to_date`；不要用「有這個投影」當成有效。

**需要變更（要窗口、要核准）**

- 新建 LAP 會改變載入路徑與寫入成本，尖峰時段避開；初次 `REFRESH` 會掃全表。
- 把 pre-join 改成寬表是資料模型變更，ETL 與回溯補資料都要一起設計。
- 調整 `GROUP BY` 粒度前，先量組數；組數接近列數就是反模式。

## 參考資料

- Vertica 25.4 `CREATE PROJECTION`（四種投影類型）：<https://docs.vertica.com/25.4.x/en/sql-reference/statements/create-statements/create-projection/>
- Vertica 26.3「Functions supported for live aggregate projections」（SUM / MAX / MIN / COUNT）：<https://docs.vertica.com/26.3.x/en/data-analysis/data-aggregation/pre-aggregating-data-projections/live-aggregate-projections/functions-supported-live-aggregate-projections/>
- Vertica 26.1「Deprecated and removed functionality」（Prejoin projections：8.0 棄用、9.2 移除）：<https://docs.vertica.com/26.1.x/en/new-features/deprecated-and-removed-functionality/>
