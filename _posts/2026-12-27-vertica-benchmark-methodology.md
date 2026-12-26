---
layout: post
title: "Vertica 效能基準怎麼量才可信：warmup、中位數、冷熱 cache 與五個陷阱"
date: 2026-12-27 05:00:00 +0800
categories: vertica performance
tags: [vertica, benchmark, methodology, performance, cache, measurement]
description: "同一條查詢第一次 2,156.2 ms、第二次 505.3 ms，差 4.3 倍——這不是資料庫變快，是量測方法有問題。本篇在 testdb（v25.4.0-0 單節點）自建 article_lab_bench（1,000,000 列、237.8 MB、237,781,124 bytes）實測五個陷阱：512 MB 資源池讓同一條排序查詢從 1,410.1 ms 變 7,329.7 ms（5.2 倍），8 條並發讓單條排序中位數從 1,433.2 ms 升到 2,202.4 ms，Cost 同為 82K 的兩條查詢實測 255.8 ms 與 663.7 ms（2.6 倍）。結論是先固定環境、暖機後丟掉第一次、重複 5–10 次報中位數與範圍，並同時記錄資料量、資源池與並發度。"
image: /assets/images/og/vertica-benchmark-methodology-zh.png
faq:
  - q: "Vertica 基準測試為什麼不能只跑一次？"
    a: "因為第一次往往不是穩態。本次在 1,000,000 列、237.8 MB 的表上，CREATE TABLE AS SELECT 完成後立刻跑 sum(length(payload))，第 1 次 2,156.2 ms，第 2–5 次是 505.3／504.6／504.2／506.1 ms，中位數 505.3 ms，第一次是它的 4.3 倍。兩次重現同樣形狀：2,210.5 → 508.6／454.0 ms、2,180.8 → 452.8 ms。CTAS 結束時資料已在 ROS（ros_count=1、used_bytes=237,781,124），tuple mover 沒有對這張表新增 mergeout，所以那不是等資料刷進 ROS，而是第一個查詢本身的暖機成本。"
  - q: "EXPLAIN 的 Cost 可以直接換算成毫秒嗎？"
    a: "不行，Cost 只能在同一條查詢的不同計畫之間比較。本次量到 Cost 3 的 count(*) 中位數 6.3 ms、Cost 3K 的 sum(id) 11.0 ms，而 Cost 同為 82K 的 count(payload) 與 sum(length(payload)) 分別是 255.8 ms 與 663.7 ms，足足差 2.6 倍。Cost 是依統計推估的相對成本，實際時間還受運算式、解壓縮與快取影響，不能拿來當秒數。"
  - q: "同一個查詢在 general 池和自訂池會差多少？"
    a: "實測差到 5.2 倍。同一條 1M 列排序查詢在 general 池（query_budget_kb 6,077,983、PLANNED_CONCURRENCY 4）跑 1,645.7／1,399.9／1,414.2／1,405.9 ms，中位數 1,410.1 ms；用 SET SESSION RESOURCE_POOL 切到自建的 512 MB 池（memory_size_kb 524,288、query_budget_kb 498,073、PLANNED_CONCURRENCY 1）後變 7,209.6／7,329.7／7,384.9 ms，中位數 7,329.7 ms。該計畫的 Scratch Memory MB 是 4,130（distributor），遠大於 512 MB 池，查詢只好溢寫磁碟。"
  - q: "為什麼 1,000 列的小表量不出效能？"
    a: "因為時間太短，雜訊與啟動成本會把差距淹掉。同一條 sum(length(payload)) 在 1,000 列（256,000 字元）的表上連跑 10 次是 6.2／4.4／4.4／4.4／4.2／4.4／5.8／4.4／4.5／5.6 ms，中位數 4.4 ms、最小 4.2、最大 6.2，同一個查詢自己就差了 1.5 倍；而同一條 select 1 用 shell time 量是 0.01–0.02 秒（10–20 ms），連 client 啟動成本都比查詢本身大。"
  - q: "同時跑多條查詢時，單條的時間會被拉高多少？"
    a: "本次量到的幅度是 1.5–2 倍。單條排序查詢序列量測中位數 1,433.2 ms（1,381.2／1,433.2／1,457.2 ms）；8 條同時跑時尾端最高 2,936.6 ms、中位數 2,202.4 ms（wall 2,976.0 ms），是單條中位數的 1.54 倍、尾端的 2.05 倍。4 條同時跑 sum(length(payload)) 的中位數則是 785.2 ms（最大 862.9 ms），對比單條 663.7 ms，約 +18%。"
---
<!--
AI Summary: 以 2026-12-27 testdb（Vertica v25.4.0-0、單節點、6 核、general query_budget_kb 6,077,983）自建 article_lab_bench（1,000,000 列、sum(length(payload)) 256,000,000 字元、used_bytes 237,781,124、1 container）實測效能基準方法論：CTAS 後的第 1 次查詢 2,156.2 ms、後續 505.3/504.6/504.2/506.1 ms（中位數 505.3，第一次 4.3 倍；另兩次重現 2,210.5→508.6/454.0、2,180.8→452.8），CTAS 後 ROS 已 1 個 container、tuple mover 未新增 mergeout。同一條排序查詢 general 1,410.1 ms vs 自建 512 MB 池（524,288 KB、budget 498,073 KB、PC 1）7,329.7 ms（5.2 倍），SET SESSION RESOURCE_POOL 有效、新連線回 general，建池使 general memory_size_kb 由 25,591,509 降為 25,067,221、刪池後復原。8 條並發排序中位數 2,202.4 ms／最大 2,936.6 ms（單條 1,433.2）；4 條並發 sum 中位數 785.2 vs 663.7 ms。Cost 同為 82K 的 count(payload) 255.8 ms 與 sum(length(payload)) 663.7 ms（2.6 倍）；count(*) Cost 3 / 6.3 ms、sum(id) Cost 3K / 11.0 ms。1,000 列小表 10 次 4.2–6.2 ms；select 1 的 vsql \timing 3.674–8.333 ms、shell time 0.01–0.02 s；client 量測與 query_requests.request_duration_ms 對得上（2,210.5 vs 2,209）。無法清 OS page cache（無 root、/opt/data/testdb 子目錄 Permission denied），冷熱 cache 以「載入後第一次」為代理，未做真正 cold cache 對照。清理後 schema、resource pool 皆 0、general 設定復原。"
AI Keywords: Vertica, benchmark methodology, warm-up, median, EXPLAIN cost, resource pool, SET SESSION RESOURCE_POOL, concurrency, query_requests, cache, 25.4
-->
<!--more-->

---

## 一、先講結論

同一個資料庫、同一張表、同一條 SQL，可以量出 **2,156.2 ms** 與 **505.3 ms** 兩種答案，差 4.3 倍；也可以量出 **1,405.9 ms** 與 **7,329.7 ms**，差 5.2 倍。這些差距不是資料庫在鬧脾氣，而是量測條件沒有被記錄下來。本次在 `testdb`（Vertica Analytic Database **v25.4.0-0**、單節點）自建 `article_lab_bench`，用 1,000,000 列、`used_bytes = 237,781,124` 的表把五個常見陷阱逐一重現（實測日期 2026-12-27）：

| 陷阱 | 本次實測的差距 |
|------|----------------|
| 把第 1 次當真實時間 | 同一條查詢 2,156.2 ms → 505.3 ms（**4.3 倍**） |
| 沒固定 session 資源池 | general 1,410.1 ms vs 512 MB 池 7,329.7 ms（**5.2 倍**） |
| 忽略並發 | 單條排序中位數 1,433.2 ms；8 條並發中位數 2,202.4、最大 2,936.6 ms |
| 拿 EXPLAIN Cost 當時間 | Cost 同為 82K：255.8 ms vs 663.7 ms（**2.6 倍**） |
| 沒記錄資料量 | 1,000,000 列／256,000,000 字元／237,781,124 bytes；1,000 列小表已掉到 4.2–6.2 ms |

一句話：**基準測試的產物不是一個數字，而是「數字＋資料量＋資源池＋連線方式＋並發度＋重複次數＋離散程度」**。少了後面那串，這個數字不能拿來做決策，也不能拿來跟別人的數字比。

![可複製的基準量測流程：五步，對應五個會讓數字差 1.2–5.2 倍的坑；圖中數字皆為本次實測]({{ '/assets/images/benchmark-protocol.svg' | relative_url }}){: loading="lazy" }

---

## 二、實測環境

| 項目 | 值 |
|------|-----|
| 資料庫 | `testdb`，Vertica Analytic Database **v25.4.0-0**，`current_user = dbadmin` |
| 節點 | 1 個：`v_testdb_node0001`，`node_state = UP`，`node_address = 192.168.100.9` |
| 主機 | `total_memory_bytes = 32,969,662,464`（30.71 GiB）、`processor_core_count = 6` |
| general 池 | `memory_size_kb = 25,591,509`、`max_memory_size_kb = 25,591,509`、`planned_concurrency = 4`、`query_budget_kb = 6,077,983` |
| 測試 schema | `article_lab_bench`（自建；未對既有 schema 做任何 DDL／DML；結束前 `DROP SCHEMA ... CASCADE`，之後查 `schemata` 為 0 列） |
| 測試表 | `bench_big`：1,000,000 列；`sum(length(payload)) = 256,000,000` 字元；`projection_storage.used_bytes = 237,781,124`；`storage_containers` 1 個 |
| 測試資源池 | `article_lab_bench_pool`（自建，512 MB；用完 `DROP RESOURCE POOL`，之後 `v_catalog.resource_pools` 查 `article_lab%` 為 0 列、general 回到 `25,591,509`／`6,077,983`） |
| 工具 | `vsql-testdb`（dbadmin）、`vertica_python 1.4.0`（`/usr/bin/python3`）、`\timing`、`/usr/bin/time` |

先說兩個限制，後面不再重複：

1. **本機沒有 root**，`/opt/data/testdb/v_testdb_node0001_data` 對目前帳號是 `Permission denied`，所以**無法清 OS page cache**，也**沒有重啟資料庫**。本文的「冷」一律指「資料剛載入後的第 1 次查詢」，不是乾淨的 cold page cache；真正的冷快取對照今回沒做。
2. 這台主機**不是閒置的**：`v_monitor.query_profiles` 裡看得到 `a2v_app` 的背景 `DELETE`（例如 `query_duration_us = 8,805`）。這解釋了為什麼同一條件重複量還是會有 10–20% 的漂移；本文因此一律報**中位數＋最小／最大**，不假裝是固定值。

---

## 三、先對齊：你量到的「時間」有四層

在發比較表之前，先確定兩邊量的是同一件事。本次在同一台機器上對到的四種時間：

| 你看到的時間 | 從哪裡來 | 本次實測 |
|--------------|----------|----------|
| 伺服器查詢時間 | `v_monitor.query_requests.request_duration_ms` | 2,209／507／453 ms（對應 client 的 2,210.5／508.6／454.0） |
| Client 端 wall clock | `vertica_python` 前後包 `perf_counter()` | 2,210.5／508.6／454.0 ms |
| vsql `\timing` | 同一 session 的往返（含 first fetch） | `select 1`：8.333／4.659／3.674 ms；`sum(length(payload))` 851.588／862.562 ms |
| Shell `time` | 整個 vsql process，含啟動與連線 | `select 1`：0.01／0.01／0.02 s（10–20 ms）；`vertica_python` connect 7.4 ms |

兩個推論：

- **客戶端量到的與 `query_requests` 幾乎一致**（差距 1–2 ms），所以事後用 `query_requests` 稽核別人跑的數字是可信的，這比翻 log 快得多。
- **別拿 shell `time` 量毫秒級的查詢**：`select 1` 本身 3.7–8.3 ms，但 shell 量到 10–20 ms，全是 process 啟動與連線；拿來量 1,000 列的小表（4.2–6.2 ms）會量到自己的開銷。

EXPLAIN 的 Cost 也是「時間」的鄰居但不是時間，下一節的陷阱四會給實測。

---

## 四、Step-by-step：建立可重複的 lab

```sql
CREATE SCHEMA article_lab_bench;
CREATE TABLE article_lab_bench.digits (d int);
INSERT INTO article_lab_bench.digits
SELECT row_number() OVER (ORDER BY request_id) FROM v_monitor.query_requests LIMIT 10;

CREATE TABLE article_lab_bench.bench_big AS
SELECT rn + 1 AS id, rn % 1000 AS grp,
       md5(rn::varchar || 'a') || md5(rn::varchar || 'b') || md5(rn::varchar || 'c') || md5(rn::varchar || 'd') ||
       md5(rn::varchar || 'e') || md5(rn::varchar || 'f') || md5(rn::varchar || 'g') || md5(rn::varchar || 'h') AS payload
FROM (
  SELECT a.d + 10*b.d + 100*c.d + 1000*e.d + 10000*f.d + 100000*g.d AS rn
  FROM article_lab_bench.digits a, article_lab_bench.digits b, article_lab_bench.digits c,
       article_lab_bench.digits e, article_lab_bench.digits f, article_lab_bench.digits g
) s;
```

（`digits` 的值是 1–10，所以 `rn` 的範圍是 111,111–1,111,110，共 1,000,000 個不重複值；這不影響後續量測，但如果你想用 `id <= 1000` 篩小表會撈不到，本實驗的小表是用 `LIMIT 1000` 建的。）

建表與資料量實查：

```
CTAS 耗時（bench_big）            : 8,633.0 ms
SELECT count(*), sum(length(payload)): 1,000,000 / 256,000,000
projection_storage.used_bytes      : 237,781,124
storage_containers（該表）          : 1
```

三次同型 CTAS 的時間是 **8,633.0／9,534.3／9,744.0 ms**——連建表自己都有 13% 的漂移。

---

## 五、陷阱一：把第 1 次當真實時間（4.3 倍）

`bench_big2` 以 CTAS 建好後，**同一個連線、同一條 SQL** 立刻連跑 5 次 `SELECT sum(length(payload)) FROM article_lab_bench.bench_big2`：

```
第 1 次  2,156.2 ms
第 2 次    505.3 ms
第 3 次    504.6 ms
第 4 次    504.2 ms
第 5 次    506.1 ms
中位數    505.3 ms     最小 504.2     最大 2,156.2
```

![同一條查詢連跑 5 次：第 1 次 2,156.2 ms，中位數 505.3 ms；圖中數字皆為本次實測]({{ '/assets/images/benchmark-warmup-series.svg' | relative_url }}){: loading="lazy" }

兩個獨立重現，形狀一樣：

| 重現 | 第 1 次 | 第 2 次 | 第 3 次 |
|------|---------|---------|---------|
| `bench_t2`（CTAS 後立刻查） | 2,210.5 ms | 508.6 ms | 454.0 ms |
| `bench_t3`（CTAS 後立刻查） | 2,180.8 ms | 452.8 ms | — |

**這不是「等 WOS 刷進 ROS」。** 同樣在 CTAS 剛結束時實查：

```
v_monitor.projection_storage（bench_t2_super）: ros_count = 1, used_bytes = 237,781,124
v_monitor.tuple_mover_operations（查詢前後） : 各 operation 筆數完全相同，沒有新增 mergeout
```

也就是資料早就在 ROS 裡、tuple mover 也沒有跑；慢的是第一個查詢本身（解壓縮、資料快取、執行期配置的暖機）。本次沒有進一步把 2,210 ms 拆到單一 operator，所以只下這個結論：**第一個查詢要嘛丟掉，要嘛單獨報告，不能混進樣本。**

順帶一個常被忽略的事實：暖機不是一次就永久有效。`bench_big` 在 `ANALYZE_STATISTICS` 之後連跑 10 次，仍有 **869.1／890.9／772.9／678.4／632.3／578.6／627.6／685.2／667.4／671.5 ms**（中位數 675.0、最小 578.6、最大 890.9、平均 707.4）——第一次還是比中位數高 29%。同一次實驗裡 `count(payload)` 的第一次甚至是 **1,791.6 ms**，中位數只有 255.8 ms。

---

## 六、陷阱二：沒固定 session 設定（5.2 倍）

「同一條 SQL」不等於「同一個執行條件」。資源池是最容易被忽略的一層，因為它可以在 session 內切換：

```sql
CREATE RESOURCE POOL article_lab_bench_pool
  MEMORYSIZE '512M' MAXMEMORYSIZE '512M' PLANNEDCONCURRENCY 1;

-- 在另一個連線
SET SESSION RESOURCE_POOL='article_lab_bench_pool';
SHOW RESOURCE_POOL;
--  resource_pool
--  article_lab_bench_pool
```

實測池狀態（`v_monitor.resource_pool_status`）：

| 池 | memory_size_kb | max_memory_size_kb | planned_concurrency | query_budget_kb |
|----|----------------|--------------------|---------------------|-----------------|
| general（未改） | 25,591,509 | 25,591,509 | 4 | 6,077,983 |
| `article_lab_bench_pool` | 524,288 | 524,288 | 1 | 498,073 |

跑的是需要排序的查詢：

```sql
SELECT count(*) FROM (
  SELECT payload FROM article_lab_bench.bench_big ORDER BY payload
) x;
```

`EXPLAIN LOCAL VERBOSE` 顯示根節點 `Cost: 220K`、`SORT` 節點 `Cost: 213K`，`Estimated resources for plan: Scratch Memory MB: 4,130`（per-node 4,106 MB）——作業區需求遠大於 512 MB 的池。

| 執行池 | 各次時間（ms） | 中位數 |
|--------|----------------|--------|
| general | 1,645.7／1,399.9／1,414.2／1,405.9 | **1,410.1 ms** |
| 512 MB 池（session 切換） | 7,209.6／7,329.7／7,384.9 | **7,329.7 ms（5.2 倍）** |

三個操作細節，都是本次實查：

1. **建自訂池會直接從 general 扣記憶體**：建完 512 MB 池後，general 的 `memory_size_kb` 由 `25,591,509` 變成 `25,067,221`（正好少 524,288），`query_budget_kb` 由 `6,077,983` 變成 `5,953,464`；`DROP RESOURCE POOL` 後回到原位。所以連「我只是建個池來測」都會改動別人的預算。
2. **`SET SESSION RESOURCE_POOL` 只作用在該連線**：同一條連線 `SHOW RESOURCE_POOL` 顯示新池，新開的連線顯示 `general`。任何「換池前後」的比較都必須寫清楚池是怎麼換的。
3. **`v_catalog.resource_pools` 沒有 `memory_size_kb`**（實查回 `ERROR 2624: Column "memory_size_kb" does not exist`）；要看實際的 KB 與 `query_budget_kb`，查 `v_monitor.resource_pool_status`。

---

## 七、陷阱三：並發互搶（單條 1.43 s → 中位數 2.20 s）

上面的排序查詢再測並發。序列基準是 **1,381.2／1,433.2／1,457.2 ms**（中位數 1,433.2）。

| 情境 | 各查詢時間（ms） | 中位數 | 最大 |
|------|------------------|--------|------|
| 單條序列 | 1,381.2／1,433.2／1,457.2 | 1,433.2 | 1,457.2 |
| 4 條同時（排序） | 1,600.8／1,620.4／1,635.3／1,900.7 | 1,627.9 | 1,900.7 |
| 8 條同時（排序） | 1,377.0／1,514.1／1,679.0／1,766.9／2,637.9／2,906.9／2,932.4／2,936.6 | 2,202.4 | **2,936.6** |
| 4 條同時（`sum(length)`） | 758.6–862.9（12 次） | 785.2 | 862.9 |

單條 663.7 ms 的 `sum(length)` 在 4 條並發時中位數變 785.2 ms（+18%）；排序查詢在 8 條並發時，中位數是單條的 1.54 倍、尾端是 2.05 倍，而且 8 條的 wall clock 是 2,976.0 ms。**如果你的基準測試是「一邊跑 ETL 一邊量」，你量到的是 ETL 加上你的查詢，不是你的查詢。** 同一台 6 核主機上，並發造成的膨脹沒有到 10 倍那麼誇張，但 1.5–2 倍足以讓「改善 20%」的結論翻盤。

---

## 八、陷阱四：拿 EXPLAIN Cost 當時間（同 Cost、2.6 倍時間）

四條查詢在 `bench_big` 上的 EXPLAIN 與 7 次實測：

| 查詢 | EXPLAIN Access Path | Cost | 中位數 | 最小／最大 |
|------|---------------------|------|--------|------------|
| `count(*)` | GROUPBY NOTHING → STORAGE ACCESS | **3** | 6.3 ms | 6.1／6.5 |
| `sum(id)` | GROUPBY NOTHING → STORAGE ACCESS | **3K** | 11.0 ms | 10.9／19.6 |
| `count(payload)` | GROUPBY NOTHING → STORAGE ACCESS（Materialize payload） | **82K** | 255.8 ms | 246.2／1,791.6 |
| `sum(length(payload))` | 同上＋ExprEval `length(...)` | **82K** | 663.7 ms | 648.8／886.7 |

`count(payload)` 與 `sum(length(payload))` 的 EXPLAIN 存取路徑同為 `[Cost: 82K, Rows: 1]`，STORAGE ACCESS 同為 `[Cost: 76K, Rows: 1M]`，但實測一個 255.8 ms、一個 663.7 ms。反過來，`sum(id)` 的 Cost 只有 3K，時間 11.0 ms，也不是「3K 是 82K 的 1/27」那樣的線性。**Cost 的用途是同一條查詢、同一份統計下比較兩個計畫哪個便宜，不是預測毫秒。**

（另外 `count(*)` 的 `Rows: 1M (1 RLE)` 與 `sum(id)` 只讀一個 int 欄位，讓它們各自只要 6.3 ms 與 11.0 ms；這也是「同一張表、不同欄位」時間可以差兩個數量級的例子。）

---

## 九、陷阱五：沒記錄資料量（以及統計要報中位數）

本次主表：**1,000,000 列、payload 256 字元、`sum(length(payload)) = 256,000,000` 字元、`used_bytes = 237,781,124`、1 個 container**。沒有這五個數字，255.8 ms 這個結果無法被任何別人重現或比較。

把同樣的查詢搬到 `bench_small`（1,000 列、256,000 字元）連跑 10 次：

```
6.2／4.4／4.4／4.4／4.2／4.4／5.8／4.4／4.5／5.6 ms
中位數 4.4   最小 4.2   最大 6.2
```

同一個查詢自己就差了 1.5 倍，而且 4.4 ms 比一條 `select 1` 的 shell 啟動成本（10–20 ms）還小。**資料量小到這個程度，量測沒有意義**；要比賽壓縮率或 projection 差異，至少要把資料量拉到「單次查詢 > 100 ms」的級別。

統計方式也會翻盤，用本次的 5 次樣本 `[2,156.2, 505.3, 504.6, 504.2, 506.1]`：

| 統計量 | 值 | 與中位數的差 |
|--------|----|--------------|
| 中位數 | 505.3 ms | — |
| 平均 | 835.3 ms | +65% |
| 平均（只取前 3 次） | 1,055.4 ms | +109% |
| 最小 | 504.2 ms | −0.2% |

只要把第一次算進平均，結果就被拉高 65%；只跑 3 次取平均更是直接翻倍。**報中位數，附最小／最大與次數（n），必要時把第一次單獨列出。**

---

## 十、冷熱 cache 怎麼控制（以及本機做不到什麼）

- **這台是單節點 Enterprise**：資料在本地磁碟，沒有 EON depot 可以 evict，`v_monitor.disk_storage` 這類檢視也不是「這張表的快取狀態」。
- **清 OS page cache 需要 root**：目前帳號對 `/opt/data/testdb/v_testdb_node0001_data` 是 `Permission denied`，`/proc/sys/vm/drop_caches` 也不用想；本機也沒有重啟資料庫（會影響別的工作負載）。所以本文沒有「重啟後第一次」的真冷快取數字。
- **可以控制的是「載入後的第幾次」**：本次示範的 2,156.2 → 505.3 ms 就是「資料剛進庫的第 1 次 vs 穩態」；它可重現（三次都得到 2,150–2,210 ms 的第 1 次），而且對讀者有用。
- **如果你真的需要冷快取對照**：Enterprise 得靠維護窗口重啟（或清 OS cache，一樣要 root）；EON 則要考慮 depot 暖機與 communal 讀取，會影響共用叢集。這兩件事都屬於「要窗口、要核准」，本篇一律沒做。

---

## 十一、可複製的量測骨架（5 次取中位數）

```python
# bench_skeleton.py — 暖機 1 次丟掉，再跑 5 次報中位數與範圍
import statistics, time, vertica_python

conn = vertica_python.connect(host="127.0.0.1", port=5433, user="<user>",
                              database="testdb", password="<password>", tlsmode="disable")
cur = conn.cursor()
SQL = "SELECT sum(length(payload)) FROM article_lab_bench.bench_big"

def run():
    t0 = time.perf_counter()
    cur.execute(SQL); cur.fetchall()
    return round((time.perf_counter() - t0) * 1000, 1)

run()                                   # 暖機，不列入樣本
samples = [run() for _ in range(5)]
print("samples", samples)
print("median", statistics.median(samples), "min", min(samples), "max", max(samples))
```

三件一定要跟著輸出的東西：`SHOW RESOURCE_POOL`（或 `resource_pool_status.query_budget_kb`）、`count(*)` 與 `sum(length(col))`、以及當時有幾條並發。少了這三項，半年後連你自己都不知道那個數字是在什麼條件下量的。

---

## 十二、常見錯誤與反模式

1. **只跑一次就宣告改善**：本次第 1 次與中位數差 4.3 倍。任何「改善 30%」的結論，至少要有暖機後 5 次的中位數。
2. **拿 EXPLAIN Cost 當毫秒**：Cost 同為 82K 的兩條查詢實測 255.8 vs 663.7 ms；Cost 只能用來比同一條查詢的兩個計畫。
3. **換了 session 池卻沒記**：`SET SESSION RESOURCE_POOL` 切到 512 MB 池，同一條 SQL 從 1,410.1 ms 變 7,329.7 ms；沒記錄池，這個差距會被誤讀成「SQL 變差」。
4. **在並發環境量單條**：8 條並發時排序查詢中位數 2,202.4 ms、最大 2,936.6 ms，對單條 1,433.2 ms。基準環境必須寫清楚「有沒有別的負載」。
5. **用 shell `time` 量毫秒級查詢**：`select 1` 的 shell time 是 10–20 ms，vsql `\timing` 是 3.674–8.333 ms；小表（4.2–6.2 ms）的量測全被啟動成本淹沒。
6. **只報平均**：5 次樣本平均 835.3 ms vs 中位數 505.3 ms（+65%）；3 次平均更是 1,055.4 ms。

---

## 十三、風險與建議

**現在就能做（唯讀／低風險）**

* 量測前先 `SHOW RESOURCE_POOL` 並記下 `v_monitor.resource_pool_status` 的 `memory_size_kb`、`planned_concurrency`、`query_budget_kb`。
* 固定 protocol：同節點、同 session、同池、暖機 1 次丟掉、重複 5–10 次、報中位數＋min/max＋n。
* 事後用 `v_monitor.query_requests.request_duration_ms` 對帳（本次 client 2,210.5 vs 伺服器 2,209 ms）；這是查別人數字的免費工具。
* 一併記錄資料量（列數、`sum(length(col))`、`projection_storage.used_bytes`、container 數）；單次查詢低於 ~100 ms 就不要拿來比。
* 並發測試用不同連線同時送，記錄每條的時間與 wall clock；不要用「一邊跑 ETL 一邊量」的數字當基準。

**需要變更（要窗口／要核准）**

* 建立或修改資源池：建 512 MB 池會讓 general 的 `memory_size_kb` 少 524,288 KB（測完要 `DROP RESOURCE POOL` 並確認回到 25,591,509）。正式環境改池前先抄下 `resource_pool_status` 的值以便回滾。
* 真正的冷快取測試：Enterprise 需重啟或清 OS page cache（root），EON 需處理 depot 暖機；都會影響他人，排維護窗口再做。
* 跨節點或跨版本比較：本次只有單節點與 v25.4.0-0，跨環境比較前先把節點數、並發、池預算與資料量對齊。

---

## 十四、參考資料

* [Query Requests（v_monitor，Vertica 25.4）](https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-monitor-schema/query-requests/)
* [Resource Pool Status（v_monitor，Vertica 25.4）](https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-monitor-schema/resource-pool-status/)
* [SET SESSION RESOURCE POOL（Vertica 25.4）](https://docs.vertica.com/25.4.x/en/sql-reference/statements/set-statements/set-session-resource-pool/)
* [EXPLAIN（Vertica 25.4）](https://docs.vertica.com/25.4.x/en/sql-reference/statements/explain/)
* [Query plan information and structure（Vertica 25.4）](https://docs.vertica.com/25.4.x/en/admin/managing-queries/query-plans/query-plan-information-and-structure/)
* [Tuple Mover Operations（v_monitor，Vertica 25.4）](https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-monitor-schema/tuple-mover-operations/)
* [Query Profiles（v_monitor，Vertica 25.4）](https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-monitor-schema/query-profiles/)
* [vertica-python（GitHub）](https://github.com/vertica/vertica-python)
* [Vertica 查詢記憶體超限：work area、maxquerymemorysize 與錯誤訊息怎麼讀（本站）]({{ '/2026/12/vertica-query-memory-limits/' | relative_url }})
