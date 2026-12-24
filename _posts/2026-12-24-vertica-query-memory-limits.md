---
layout: post
title: "Vertica 查詢記憶體超限：work area、maxquerymemorysize 與錯誤訊息怎麼讀"
date: 2026-12-24 05:00:00 +0800
categories: vertica performance
tags: [vertica, memory, work-area, maxquerymemorysize, resource-pool, errors]
description: "查詢被記憶體限制擋下時，Vertica 其實會在四個不同關卡說話。本機 testdb（v25.4.0-0 單節點）以自建 article_lab_mem 的 100k 列 × 1 KB 排序實測：計畫估 minimal memory 77,262 KB，MAXMEMORYSIZE 64M 的池回 ERROR 3587 Request Too Large（Requested = 77262, Free = 65536），MAXQUERYMEMORYSIZE 64M 回 ERROR 8722（minimal 77262 exceeds query cap 65536）；MAXCONCURRENCY 1＋QUEUETIMEOUT 1s 等 1.0 秒後是 ERROR 3587 Queries Exceeded，RUNTIMECAP 1s 是 ERROR 3326。query_budget 實測 10 組自訂池設定符合 min(MEMORYSIZE, 0.95 × MAXMEMORYSIZE) ÷ PLANNEDCONCURRENCY，再受 MAXQUERYMEMORYSIZE 封頂；同一條 SQL 在 general 跑 0.25–0.26 s，在 76–80 MB 預算的池要 0.83–0.99 s。"
image: /assets/images/og/vertica-query-memory-limits-zh.png
faq:
  - q: "ERROR 3587 Request Too Large 和 ERROR 8722 差在哪裡？"
    a: "3587 Request Too Large 是「計畫估的最小記憶體」超過池的 MAXMEMORYSIZE：100k 列 × 1 KB 全排序估 77,262 KB，在 MAXMEMORYSIZE 65,536 KB 的池回 ERROR 3587 [Request Too Large:Memory(KB) Exceeded: Requested = 77262, Free = 65536 (Limit = 65536, Used = 0)]。8722 是超過單查上限 MAXQUERYMEMORYSIZE：同一個查詢在 MAXMEMORYSIZE 256M、MAXQUERYMEMORYSIZE 64M 的池回 ERROR 8722（minimal 77262 exceeds query cap size 65536 KB），HINT 要調高 MAXQUERYMEMORYSIZE。兩者都在執行前就拒絕，query_requests 記為 success=f、error_count=1，耗時 2–3 ms。"
  - q: "Vertica 的 query_budget_kb 是怎麼算出來的？"
    a: "官方公式是 general 池的 95% × MAXMEMORYSIZE ÷ PLANNEDCONCURRENCY；自訂池如果 MEMORYSIZE=0，就是 95% × MAXMEMORYSIZE ÷ PLANNEDCONCURRENCY；有設 MEMORYSIZE 時，本機 10 組實測都符合 min(0.95 × MAXMEMORYSIZE, MEMORYSIZE) ÷ PLANNEDCONCURRENCY，接著再被 MAXQUERYMEMORYSIZE 封頂。以本機 general 為例：0.95 × 25,591,509 ÷ 4 = 6,077,983 KB。"
  - q: "把 MAXQUERYMEMORYSIZE 設得比查詢需要的還小，會出現什麼錯誤？"
    a: "在入池前就回 ERROR 8722。實測 100k 列 × 1 KB 全排序的 minimal memory 是 77,262 KB：MAXQUERYMEMORYSIZE 65,536 KB 時直接 ERROR 8722；調到 80M（81,920 KB）後查詢通過，memory_acquired_mb 記 80、花 0.836 s；調到 76M 也通過，memory_acquired_mb 記 76、花 980 ms。文件說 MAXQUERYMEMORYSIZE 可用百分比或 NONE 清除，實測 '50%' 在 256M 池換算 131,072 KB，NONE 後 query_budget 回到 249,036 KB。"
  - q: "為什麼同一條 SQL 加了 LIMIT 1 就不會被記憶體限制擋下？"
    a: "EXPLAIN 顯示有 LIMIT 1 時計畫是 SORT [TOPK] 加上 Runtime Filter (SIP1(TopK))，只保留前幾列；實測在只有 64M 的池子裡成功回傳。把同一條排序包成 SELECT count(*) FROM (... ORDER BY payload) x 就變成一般 SORT 全排序，最小記憶體需求 77,262 KB，於 64M 池被 ERROR 3587 擋下。"
  - q: "多條查詢同時跑，為什麼出現 Queries Exceeded 而不是記憶體不足？"
    a: "那是併發閘門。實測 MAXCONCURRENCY 1、QUEUETIMEOUT 1s：1M 列排序執行 2.2 s 時，第二條查詢在 v_monitor.resource_queues 是 position_in_queue = 1、memory_requested_kb = 8,227、priority = 0；等 1.0 s 後回 ERROR 3587 [Timedout waiting for resource request: Request exceeds limits: Queries Exceeded: Requested = 1, Free = 0 (Limit = 1, Used = 1) (queueing threshold)]。RUNTIMECAP 1s 則是另一種 ERROR 3326，不是記憶體不足。"
---
<!--
AI Summary: 以 2026-12-24 testdb（v25.4.0-0、單節點）自建 article_lab_mem（100k 列 × ~1 KB payload 排序表、10 列 digits、自建 pool 與 user）實測 Vertica 查詢記憶體限制的四道關卡：預算公式、入池前 Request Too Large、MAXQUERYMEMORYSIZE 上限、併發排隊與 RUNTIMECAP。實測 minimal memory 77,262 KB；MAXMEMORYSIZE 64M 回 ERROR 3587（Requested = 77262, Free = 65536）；MAXMEMORYSIZE 256M + MAXQUERYMEMORYSIZE 64M 回 ERROR 8722（minimal 77262 exceeds query cap 65536 KB）；MAXCONCURRENCY 1 + QUEUETIMEOUT 1s 排隊 1.0 s 回 ERROR 3587 Queries Exceeded（Requested=1, Free=0, Limit=1, Used=1），resource_queues 見 position 1、memory_requested_kb 8,227；RUNTIMECAP 1s 回 ERROR 3326（1.025 s）。10 組池設定驗證 query_budget = min(0.95×MAXMEMORYSIZE, MEMORYSIZE) ÷ PLANNEDCONCURRENCY，MAXQUERYMEMORYSIZE 封頂；general 為 6,077,983 KB。EXPLAIN LOCAL VERBOSE 的 per-node Scratch Memory MB 4,107 與 general 的 query_requests.memory_acquired_mb 4,107.45 對上；cap 200M/80M/76M 時 memory_acquired_mb 分別為 200/80/76。resource_pool_status.memory_inuse_kb 在 1M 列排序執行期間 8 次輪詢皆 0，resource_acquisitions 記 204,800 KB、duration_ms 2,394。LIMIT 1 走 SORT [TOPK] + SIP1(TopK)，在 64M 池成功。自訂池 MEMORYSIZE 128M 讓 general 少 131,072 KB；MAXQUERYMEMORYSIZE 用 NONE 清除（'0' 回 ERROR 2071、UNLIMITED/NULL 回 ERROR 4856）；get_config_parameter('MaxQueryMemorySize') 回 ERROR 5202。清理後 schema/table/pool/user 皆 0。
AI Keywords: Vertica, query memory, work area, MAXQUERYMEMORYSIZE, MAXMEMORYSIZE, resource pool, query_budget_kb, ERROR 3587, ERROR 8722, ERROR 3326, resource_acquisitions, query_requests, EXPLAIN LOCAL VERBOSE, TOPK, 25.4
-->
<!--more-->

---

## 一、先講結論

「查詢跑不動」在 Vertica 不是一個錯誤，而是**四道關卡**各自有話要說。這次在 testdb（Vertica Analytic Database v25.4.0-0、單節點 `v_testdb_node0001`）自建 `article_lab_mem`，用一張 100,000 列、每列約 1 KB payload 的表，依序踩過每一道關卡（實測日期 2026-12-24，Asia/Taipei）：

| 你看到什麼 | 實測設定 | 真正的意思 | 錯誤發生在哪 |
|------------|----------|------------|--------------|
| `ERROR 3587 ... [Request Too Large:Memory(KB) Exceeded: Requested = 77262, Free = 65536 (Limit = 65536, Used = 0)]` | 池 `MAXMEMORYSIZE '64M'` | 計畫估的最小記憶體 77,262 KB 大於池的 65,536 KB | 入池前（執行前） |
| `ERROR 8722 The minimal memory required by the query [77262 KB] exceeds the query cap size [65536 KB]` | 池 `MAXMEMORYSIZE '256M'`、`MAXQUERYMEMORYSIZE '64M'` | 同一個最小需求 77,262 KB 大於單查上限 65,536 KB | 入池前（執行前） |
| `ERROR 3587 ... [Timedout waiting for resource request: Request exceeds limits: Queries Exceeded: Requested = 1, Free = 0 (Limit = 1, Used = 1) (queueing threshold)]` | `MAXCONCURRENCY 1`、`QUEUETIMEOUT '1s'` | 併發槽被佔用，等 1.0 秒仍排不到 | 排隊 |
| `ERROR 3326 Execution time exceeded run time cap of 00:00:01` | `RUNTIMECAP '1s'` | 查詢跑超過 1 秒被砍，和記憶體無關 | 執行中（時間上限） |
| 1M 列排序 2.411 s（`query_requests` 2,397 ms）；`memory_acquired_mb = 200` | 池 `MAXMEMORYSIZE '256M'`、`MAXQUERYMEMORYSIZE '200M'`、`PLANNEDCONCURRENCY 1` | 預算 204,800 KB，查詢通過 | 成功 |

一句話：**先分清楚是「池上限（MAXMEMORYSIZE）」、「單查上限（MAXQUERYMEMORYSIZE）」、「併發排隊」還是「時間上限（RUNTIMECAP）」；這四種在 EXPLAIN 與系統表裡的位置都不一樣。**

![查詢記憶體四道閘門：預算公式、入池檢查的 3587／8722、併發排隊的 3587 Queries Exceeded、時間上限的 3326；圖中數字皆為本次實測]({{ '/assets/images/memory-limit-gates.svg' | relative_url }}){: loading="lazy" }

---

## 二、實測環境

| 項目 | 值 |
|------|-----|
| 資料庫 | `testdb`，Vertica Analytic Database **v25.4.0-0**，`current_user = dbadmin` |
| 節點 | 1 個，`node_state = UP`（`v_catalog.nodes` 回 1 列） |
| 主機 | `host_name = 192.168.100.9`，`total_memory_bytes = 32,969,662,464`（30.71 GiB）、`processor_core_count = 6` |
| general 池 | `memory_size_kb = 25,591,509`（24.41 GiB）、`max_memory_size_kb = 25,591,509`、`planned_concurrency = 4`、`query_budget_kb = 6,077,983`（5.80 GiB）、`queueing_threshold_kb = 24,311,932`；`resource_pools.maxmemorysize = 'Special: 95%'` |
| 測試 schema | `article_lab_mem`（自建，未對既有 schema 做任何 DDL／DML；結束前 `DROP SCHEMA ... CASCADE`，事後 `tables` 查該 schema 為 0 列） |
| 測試表 | `sortlab`：100,000 列；`sum(length(payload)) = 102,400,000` 字元（97.66 MiB）；壓縮後 `projection_storage.used_bytes = 4,589,642`；`digits`：10 列 |
| 測試資源池／使用者 | `article_lab_mem_pool`（自建）與 `article_lab_mem_user`（自建，密碼不入文）；結束前 `DROP USER`、`DROP RESOURCE POOL`、`DROP SCHEMA ... CASCADE`；之後查 `resource_pools WHERE name LIKE 'article_lab%'` 為 0、`users` 同名為 0，general 回到 `memory_size_kb = 25,591,509` |
| 工具 | `vsql-testdb`（dbadmin）；受限池用 `/opt/vertica/bin/vsql -U article_lab_mem_user` 連線；時間用 `\timing`／`/usr/bin/time` |

建表的 SQL（本機 25.4 沒有 `generate_series(int, int)`，實測回 `ERROR 3457: Function generate_series(int, int) does not exist`，所以用 `v_monitor.query_requests` 的 `row_number()` 造列）：

```sql
CREATE SCHEMA article_lab_mem;
CREATE TABLE article_lab_mem.sortlab (id int, grp int, payload varchar(1024));
INSERT INTO article_lab_mem.sortlab
SELECT rn, rn % 1000, repeat(md5(rn::varchar), 32)
FROM (SELECT row_number() OVER (ORDER BY request_id) AS rn
      FROM v_monitor.query_requests LIMIT 100000) s;
COMMIT;
SELECT ANALYZE_STATISTICS('article_lab_mem.sortlab');
-- 回傳 0；實際列數 100,000、payload 102,400,000 字元

CREATE TABLE article_lab_mem.digits (d int);
INSERT INTO article_lab_mem.digits
SELECT row_number() OVER (ORDER BY request_id) FROM v_monitor.query_requests LIMIT 10;
COMMIT;
```

---

## 三、名詞先對齊：work area、query budget、minimal memory、Scratch Memory

「work area」是資料庫圈對**排序、hash join、hash group by 等 operator 執行時的工作記憶體**的通用說法。Vertica 25.4 沒有 Oracle `V$SQL_WORKAREA` 那種逐 operator 的歷史檢視；本機查得到的是四種不同層級的數字，混用就會得到互相矛盾的結論：

| 名稱 | 在哪裡看 | 本次實測值（100k 列 × ~1 KB 全排序，或 1M 列排序） | 意義 |
|------|----------|--------------------------------------------------------|------|
| query budget | `v_monitor.resource_pool_status.query_budget_kb` | general 6,077,983 KB；自建池 204,800 KB | 這個池**每條查詢被設定**可用的預算 |
| minimal memory | 錯誤訊息 3587／8722 | 77,262 KB（100k 列排序） | 計畫估計**要能開始執行**的最小記憶體，入池前拿來比 |
| Scratch Memory MB | `EXPLAIN LOCAL VERBOSE` 的 `Estimated resources for plan` | distributor 4,133 MB、per-node 4,107 MB | 計畫估計的作業區總量；比 minimal memory 大得多 |
| memory_acquired_mb | `v_monitor.query_requests` | general 4,107.45 MB；cap 200M 時 200 MB、cap 80M 時 80 MB | 該次查詢實際拿到的額度，與 EXPLAIN 的 per-node Scratch Memory 或 cap 對得上 |
| memory_inuse_kb | `v_monitor.resource_acquisitions` | 成功查詢 204,800 KB、`duration_ms = 2,394` | 執行時記錄到的記憶體額度 |
| memory_inuse_kb | `v_monitor.resource_pool_status` | 執行 1M 列排序期間 8 次輪詢都是 **0**（`running_query_count = 1`） | 25.4 這個欄位在本次 lab 沒有反映執行期記憶體，不能拿來當 work area 儀表 |

官方對 work area 的敘述（hash join 需要把 inner 表建成記憶體 hash table、sort 需要緩衝區）可對照 Vertica 文件；但實務上請以上表「你在哪個表看到」來區分。

`EXPLAIN LOCAL VERBOSE` 對本範例查詢的節錄（節點內 SORT 的 Memory(B) 與 Estimated resources）：

```
+-GROUPBY NOTHING [Cost: 79492.000000, Rows: 1.000000 ... Memory(B): 32.000000 ...] (PATH ID: 1)
| +---> SORT [Cost: 76972.000000, Rows: 100000.000000 ... Memory(B): 103200000.000000 ...] (PATH ID: 3)
...
Estimated resources for plan:
-----------------------------
Scratch Memory MB: 4133
...
Estimated resources for plan:
-----------------------------
Scratch Memory MB: 4107
```

同一條查詢在 general 池執行後，`query_requests` 剛好記 `memory_acquired_mb = 4107.45`、`request_duration_ms = 196`，對上 per-node 的 `Scratch Memory MB: 4107`——所以這個欄位不是「查詢的實際用量」，而是計畫估計且受池預算上限修飾後的額度。在 cap 200M／80M／76M 時，它分別記 200／80／76。

---

## 四、query_budget 怎麼算：10 組實測與公式

查詢預算直接看：

```sql
SELECT pool_name, memory_size_kb, max_memory_size_kb, max_query_memory_size_kb,
       planned_concurrency, query_budget_kb
FROM v_monitor.resource_pool_status
WHERE pool_name IN ('general','article_lab_mem_pool');
```

以下全部是本次在自建池逐組 `CREATE RESOURCE POOL`／`ALTER RESOURCE POOL` 後實查（未動 general 參數）：

| 設定（自建池，除第一列外） | memory_size_kb | max_memory_size_kb | maxquerymemorysize | PLANNEDCONCURRENCY | query_budget_kb |
|----------------------------|----------------|--------------------|--------------------|--------------------|-----------------|
| general（未改） | 25,591,509 | 25,591,509 | 無 | 4 | **6,077,983** |
| `MAXMEMORYSIZE '64M'` | 0 | 65,536 | 無 | 1 | **62,259** |
| `MEMORYSIZE '64M' MAXMEMORYSIZE '64M'` | 65,536 | 65,536 | 無 | 1 | **62,259** |
| `MEMORYSIZE '128M' MAXMEMORYSIZE '256M'` | 131,072 | 262,144 | 無 | 2 | **65,536** |
| `MEMORYSIZE '128M' MAXMEMORYSIZE '256M'` | 131,072 | 262,144 | 無 | 1 | **131,072** |
| `MEMORYSIZE '256M' MAXMEMORYSIZE '256M'` | 262,144 | 262,144 | 無 | 2 | **124,518** |
| `MEMORYSIZE '64M' MAXMEMORYSIZE '128M'` | 65,536 | 131,072 | 無 | 1 | **65,536** |
| `MEMORYSIZE '128M' MAXMEMORYSIZE '128M'` | 131,072 | 131,072 | 無 | 1 | **124,518** |
| `MAXMEMORYSIZE '256M'` + `MAXQUERYMEMORYSIZE '200M'` | 0 | 262,144 | 204,800 | 1 | **204,800** |
| 同上，`MAXQUERYMEMORYSIZE '50%'` | 0 | 262,144 | 131,072 | 1 | **131,072** |
| 同上，`MAXQUERYMEMORYSIZE NONE` | 0 | 262,144 | 無 | 1 | **249,036** |

把所有列對過一次，本機統一成：

```
query_budget_kb = min( 0.95 × MAXMEMORYSIZE , MEMORYSIZE（若有設定且 >0） )
                  ÷ PLANNEDCONCURRENCY
                  再用 MAXQUERYMEMORYSIZE 封頂（有設定時）
```

官方 Query budgeting 文件寫的是：general 用 queueing threshold（95% × MAXMEMORYSIZE）÷ PLANNEDCONCURRENCY；自訂池 `MEMORYSIZE=0` 時一樣用 95% × MAXMEMORYSIZE ÷ PLANNEDCONCURRENCY；有設 MEMORYSIZE 時 `MEMORYSIZE / PLANNEDCONCURRENCY`。**本機實測多了一個細節**：當 `MEMORYSIZE = MAXMEMORYSIZE` 時實際預算會再是 95%（64M→62,259、128M/PC1→124,518、256M/PC2→124,518），所以 `min(0.95×MAXMEMORYSIZE, MEMORYSIZE)` 才對得上全部 11 列（general + 10 組自訂池）；正式環境請以 `resource_pool_status.query_budget_kb` 實查為準。general 就是 `24,311,932 ÷ 4 = 6,077,983 KB`。

三個實測到的操作細節：

1. **自訂池的 MEMORYSIZE 會從 general 扣**：`ALTER RESOURCE POOL article_lab_mem_pool MEMORYSIZE '128M'` 後，general 的 `memory_size_kb` 由 `25,591,509` 變成 `25,460,437`（正好少 131,072 KB）；改回 `'64M'` 後回到 `25,525,973`。不是在旁邊多生一份，而是切走既有的池記憶體。
2. **`MAXQUERYMEMORYSIZE` 可用百分比與 `NONE`**：`'50%'` 在 256M 池 → 131,072 KB；`NONE` 清掉上限後 budget 回到 249,036 KB。但 `'0'` 回 `ERROR 2071: '0' is not a valid size description`（HINT 要求整數＋單位或 %），`UNLIMITED`／`NULL` 都是 `ERROR 4856 Syntax error`。
3. **時限與佇列是 interval**：`RUNTIMECAP 'UNLIMITED'` 回 `ROLLBACK 3679 Invalid input syntax for interval: "UNLIMITED"`；`QUEUETIMEOUT '1s'` 則接受並顯示 `queue_timeout = 00:00:01`。

另外，`MAXQUERYMEMORYSIZE` 不是資料庫層參數：

```sql
SELECT get_config_parameter('MaxQueryMemorySize');
-- ERROR 5202:  Unknown configuration parameter

SELECT count(*) FROM configuration_parameters
WHERE parameter_name IN ('MaxQueryMemorySize','MaxMemorySize','QueryBudget');
-- 0
```

它是資源池屬性，`configuration_parameters` 查不到；`v_catalog.resource_pools` 的 `maxquerymemorysize` 才是它的家。設定限制也一樣走池語法：想把 128M 的池改成 `MAXMEMORYSIZE '64M'` 會得到 `ROLLBACK 3922: memorySize 128M [131072 KB] would exceed maxMemorySize 64M [65536 KB]`；`ALTER USER ... RESOURCE POOL` 若對目標池沒有 USAGE 權限，則會 `ROLLBACK 9662` 並提示 `GRANT USAGE ON RESOURCE POOL ...`（新連線要重連才套用新池）。

---

## 五、Step-by-step：四道關卡的真實輸出

### 5.1 建立受限池與使用者

```sql
CREATE RESOURCE POOL article_lab_mem_pool MAXMEMORYSIZE '64M' PLANNEDCONCURRENCY 1;
CREATE USER article_lab_mem_user PASSWORD '<password>' RESOURCE POOL article_lab_mem_pool;
GRANT USAGE ON SCHEMA article_lab_mem TO article_lab_mem_user;
GRANT SELECT ON article_lab_mem.sortlab TO article_lab_mem_user;
GRANT SELECT ON article_lab_mem.digits TO article_lab_mem_user;
```

池狀態：`memory_size_kb = 0`、`max_memory_size_kb = 65,536`、`planned_concurrency = 1`、`query_budget_kb = 62,259`、`queue_timeout = 00:05`。注意 `memory_size_kb` 是 0 不代表池不能用——沒設 `MEMORYSIZE` 的池靠 `MAXMEMORYSIZE` 上限與 general 借還。

### 5.2 關卡一：MAXMEMORYSIZE 不夠 → ERROR 3587 Request Too Large

```sql
-- 以 article_lab_mem_user 執行
SELECT count(*) AS n FROM (
  SELECT id, payload FROM article_lab_mem.sortlab ORDER BY payload
) x;
```

```
ERROR 3587:  Insufficient resources to execute plan on pool article_lab_mem_pool [Request Too Large:Memory(KB) Exceeded: Requested = 77262, Free = 65536 (Limit = 65536, Used = 0)]
```

解讀逐欄：`Requested = 77262` 是計畫估的 minimal memory（75.45 MiB）；`Free = 65536` 是這個池目前「可用」與 `Limit = 65536` 相同，`Used = 0` 表示沒有任何查詢佔用——不是別人搶走，是**這個請求本身就大於池上限**。這不是 queue，查詢根本沒開始跑；但它仍會在 `v_monitor.query_requests` 留一列：`request_duration_ms = 2`、`memory_acquired_mb = NULL`、`success = f`、`error_count = 1`。

### 5.3 關卡二：MAXQUERYMEMORYSIZE 不夠 → ERROR 8722

把池放大到 256M，但把單查上限壓到 64M：

```sql
ALTER RESOURCE POOL article_lab_mem_pool MAXMEMORYSIZE '256M' MAXQUERYMEMORYSIZE '64M';
-- query_budget_kb = 65,536、max_query_memory_size_kb = 65,536
```

```sql
-- 以 article_lab_mem_user 執行同一個查詢
ERROR 8722:  The minimal memory required by the query [77262 KB] exceeds the query cap size [65536 KB]
HINT:  Increase MAXQUERYMEMORYSIZE parameter of the 'article_lab_mem_pool' resource pool
```

這次池總量夠（262,144 KB），但單查 cap（65,536 KB）比最小需求 77,262 KB 小 11,726 KB，於是在入池前就被 8722 擋下；`query_requests` 同樣記 `success = f`、`error_count = 1`、耗時 3 ms。對照條件是：**3587 Request Too Large 比的是 MAXMEMORYSIZE，8722 比的是 MAXQUERYMEMORYSIZE**；兩者訊息裡都有 `[77262 KB]` 這個估計值，所以可以從數字反推瓶頸在哪。把 cap 調到 80M（81,920 KB）後，同一個查詢通過，`memory_acquired_mb = 80`、耗時 836 ms；cap 76M（77,824 KB）也通過（只比 77,262 KB 多 562 KB），`memory_acquired_mb = 76`、耗時 980 ms。

### 5.4 關卡三：併發排隊 → ERROR 3587 Queries Exceeded

把池設成 `MAXMEMORYSIZE '256M'`、`MAXQUERYMEMORYSIZE '200M'`、`PLANNEDCONCURRENCY 1`、`MAXCONCURRENCY 1`、`QUEUETIMEOUT '1s'`。先跑一條 1M 列排序（`sortlab` CROSS JOIN `digits`，實際執行 2.227 s），0.2 秒後再送一條 `SELECT count(*) FROM article_lab_mem.sortlab`。在第二條等待期間輪詢：

```sql
SELECT node_name, pool_name, position_in_queue, memory_requested_kb, priority, queue_entry_timestamp
FROM v_monitor.resource_queues;
```

```
     node_name     |      pool_name       | position_in_queue | memory_requested_kb | priority |     queue_entry_timestamp
-------------------+----------------------+-------------------+---------------------+----------+-------------------------------
 v_testdb_node0001 | article_lab_mem_pool |                 1 |                8227 |        0 | 2026-12-24 05:07:54.801201+08
```

第二條查詢等滿 1.0 秒後：

```
ERROR 3587:  Insufficient resources to execute plan on pool article_lab_mem_pool [Timedout waiting for resource request: Request exceeds limits: Queries Exceeded: Requested = 1, Free = 0 (Limit = 1, Used = 1) (queueing threshold)]
```

第一條查詢正常跑完（回 `n = 1,000,000`，2.227 s）。注意這條錯誤的開頭也是 `3587`，但中括號內容是 `Timedout waiting for resource request ... Queries Exceeded: Requested = 1, Free = 0 (Limit = 1, Used = 1)`，跟記憶體大小寫的 `Request Too Large` 不同；`resource_queues` 的 `position_in_queue = 1`、`memory_requested_kb = 8,227` 則證明它真的在排隊，而非請求過大。`query_requests` 事後記為 `request_duration_ms = 1,002`、`memory_acquired_mb = NULL`、`success = f`、`error_count = 1`。

### 5.5 關卡四：RUNTIMECAP → ERROR 3326（不是記憶體）

同一個 1M 列排序查詢，單獨在 `RUNTIMECAP '1s'` 的池執行：

```sql
ALTER RESOURCE POOL article_lab_mem_pool RUNTIMECAP '1s';
```

```
ERROR 3326:  Execution time exceeded run time cap of 00:00:01
```

實際 wall clock `1.025 s`、`v_monitor.resource_pool_status.runtimecap_in_seconds = 1`。這個錯誤和查詢大小、池記憶體都無關；它是時間上限。若使用者只看到「查詢失敗」就狂加記憶體，會改錯地方。

### 5.6 通過的查詢：預算 204,800 KB 的完整證據

池設為 `MAXMEMORYSIZE '256M'`、`MAXQUERYMEMORYSIZE '200M'`、`PLANNEDCONCURRENCY 1`、無 queue／time cap，執行 1M 列排序：

```sql
SELECT count(*) AS n FROM (
  SELECT a.id, a.payload
  FROM article_lab_mem.sortlab a CROSS JOIN article_lab_mem.digits b
  ORDER BY a.payload
) x;
--  n = 1,000,000，wall clock 2.411 s（query_requests request_duration_ms = 2,397）
```

執行期間每 0.2 秒查 `resource_pool_status` 八次，`running_query_count` 由 0 變 1（連續 7 次），但 `memory_inuse_kb` 與 `memory_inuse_session_kb` **一直是 0**；查詢結束後：

```sql
SELECT user_name, request_duration_ms, memory_acquired_mb, success, error_count
FROM v_monitor.query_requests
WHERE user_name = 'article_lab_mem_user'
ORDER BY start_timestamp DESC LIMIT 3;
```

```
      user_name       | request_duration_ms | memory_acquired_mb | success | error_count
----------------------+---------------------+--------------------+---------+-------------
 article_lab_mem_user |                2397 |                200 | t       |
 article_lab_mem_user |                1016 |                200 | f       |           1
 article_lab_mem_user |                1002 |                    | f       |           1
```

後兩列就是前面的 `RUNTIMECAP 1s`（1016 ms）與排隊逾時（1002 ms）。`resource_acquisitions` 的成功紀錄則是：

```
      pool_name       | request_type | memory_inuse_kb | duration_ms
----------------------+--------------+-----------------+-------------
 article_lab_mem_pool | Reserve      |          204800 |        2394
```

`memory_inuse_kb = 204,800` 正好等於 `query_budget_kb`；`duration_ms = 2,394` 與 `query_requests.request_duration_ms = 2,397` 對得上。要對帳「這次查詢拿了多少」請以這兩個表和 EXPLAIN LOCAL VERBOSE 為主，不要看 `resource_pool_status.memory_inuse_kb`（本次全程 0）。

### 5.7 一個實用轉折：LIMIT 1 讓計畫從 SORT 變 SORT [TOPK]

同一張表，加上 `LIMIT 1`：

```sql
EXPLAIN SELECT id FROM article_lab_mem.sortlab ORDER BY payload LIMIT 1;
```

```
+-SELECT  LIMIT 1 [Cost: 78K, Rows: 1] (PATH ID: 0)
| +---> SORT [TOPK] [Cost: 78K, Rows: 100K] (PATH ID: 1)
| |      Order: sortlab.payload ASC
| |      Output Only: 1 tuples
| |      Runtime Filter: (SIP1(TopK): sortlab.payload)
```

有 LIMIT 時是 `SORT [TOPK]` 加 `Runtime Filter (SIP1(TopK))`，在只有 `MAXMEMORYSIZE '64M'` 的池子裡查詢成功（21–22 ms）；把排序包成 `count(*)` 子查詢就變成一般 `SORT`，minimal memory 77,262 KB，立刻回 3587。這也是為什麼「同一條 SQL 換個寫法突然就超限」——不是引擎大小眼，是計畫形狀真的變了。

---

## 六、效能／成本分析

同一條 100k 列全排序查詢，以不同 query budget 的池執行（`/usr/bin/time` 的 vsql wall clock，含 client 啟動；每組列數皆為 100,000，實測日 2026-12-24）：

| 執行池／query budget | 3 次 wall clock（s） | 中位數 | 備註 |
|----------------------|----------------------|--------|------|
| general（6,077,983 KB） | 0.26／0.25／0.26 | **0.26** | `query_requests` 對應那次 196 ms、memory_acquired 4,107.45 MB |
| 自建池 200M（204,800 KB） | 0.42／0.54／0.56 | **0.54** | 同樣 `MAXMEMORYSIZE 256M` |
| 自建池 150M（153,600 KB） | 0.45／0.48／0.61 | **0.48** | 此組 3 次 |
| 自建池 80M（81,920 KB） | 0.97／0.83／0.77 | **0.83** | 3 次 |
| 自建池 76M（77,824 KB） | 0.99 | 0.99 | 單次 wall clock；`query_requests` 記 980 ms、cap 只比 minimal 多 562 KB |

觀察：

1. **預算不只是「能不能跑」的門檻，也影響跑多快**：general 的 query budget 6,077,983 KB 對上 80M 的 81,920 KB，同一條查詢中位數 0.26 s 對 0.83 s（約 3.2 倍）。但 150M 與 200M 的量測落在 0.48–0.54 s、甚至個別值重疊，表示在共用主機（同時有 `a2v_app` 背景查詢）上，這種小資料量不足以做精確的 budget 效能曲線；這也是為什麼文章只說方向，不宣稱「多 1 MB 快幾毫秒」。
2. **費用不在「開關」，在「重試與排隊」**：`MAXCONCURRENCY 1` 時第二條查詢等 1.0 秒才失敗（1002 ms）；若 `QUEUETIMEOUT` 用自建池看到的預設 00:05（300 秒），應用端連線池就要等 5 分鐘才收到 3587。`configuration_parameters` 的 `MaxQueryRetries` 預設是 3，重試會把等待時間再放大；本次沒有改任何重試參數，只做觀察。
3. **記憶體型的錯誤都在 2–3 ms 內回來**：3587 Request Too Large、8722 都是計畫階段就判定，`query_requests.request_duration_ms` 分別 2 與 3 ms；真正執行後才失敗的是 `RUNTIMECAP` 的 1016 ms 與排隊逾時的 1002 ms。這對報警規則很有用：若一張查詢「跑很久才失敗」，通常不是入池前記憶體拒絕，而是執行中被砍或排隊等到逾時。

---

## 七、常見錯誤與反模式

| 現象 | 真正原因 | 處理 |
|------|----------|------|
| 看到 `ERROR 3587` 就一直調大 `MAXMEMORYSIZE` | 3587 有兩種：`Request Too Large`（請求 > 池上限）與 `Queries Exceeded`（併發逾時）；後者加記憶體沒用 | 看中括號關鍵字；前者看 minimal memory 與池上限，後者看 `MAXCONCURRENCY`／`QUEUETIMEOUT` 與 `v_monitor.resource_queues` |
| 把 `ERROR 3326` 當成記憶體不足 | `Execution time exceeded run time cap` 是 `RUNTIMECAP` | 查 `resource_pool_status.runtimecap_in_seconds`；調 `RUNTIMECAP` 或改查詢，不是加記憶體 |
| 調高 `MAXQUERYMEMORYSIZE` 後更慢／仍然 8722 | 每條查詢的實際預算還受 `MEMORYSIZE`／`0.95 × MAXMEMORYSIZE` ÷ `PLANNEDCONCURRENCY` 限制；`MAXQUERYMEMORYSIZE` 只是天花板 | 先查 `query_budget_kb`；必要時同時調 `MEMORYSIZE` 與 `PLANNEDCONCURRENCY`（文件也提醒兩者要一起調） |
| 把 `query_requests.memory_acquired_mb` 當查詢需求 | 它是實際拿到的額度：general 為 4,107.45 MB，但 admission minimal 只要 77,262 KB；cap 200M／80M／76M 時它又等於 200／80／76 | 看「最小需求」用 3587／8722 訊息或實驗；看實際額度才用 `memory_acquired_mb`，並和 EXPLAIN LOCAL VERBOSE 的 Scratch Memory MB 對照 |
| 用 `resource_pool_status.memory_inuse_kb` 監控執行期用量 | 本次 1M 列排序執行期間 8 次輪詢該欄都是 0（`running_query_count = 1`） | 看 `resource_acquisitions` 的 `memory_inuse_kb`（成功那次 204,800 KB、`duration_ms = 2,394`）或 `query_requests` |
| `MAXQUERYMEMORYSIZE '0'`、`UNLIMITED`、`NULL` 想清除上限 | `'0'` 回 `ERROR 2071`（不是合法大小）、`UNLIMITED`／`NULL` 回 `ERROR 4856 Syntax error` | 用 `MAXQUERYMEMORYSIZE NONE`（實測成功、欄位變 NULL、預算回到 249,036 KB） |
| `RUNTIMECAP 'UNLIMITED'` 失敗 | `ROLLBACK 3679 Invalid input syntax for interval: "UNLIMITED"` | 先查 `ALTER RESOURCE POOL` 文件再設；不要猜關鍵字 |
| `get_config_parameter('MaxQueryMemorySize')` 回 `ERROR 5202` | 它是資源池屬性，不是資料庫參數；`configuration_parameters` 0 列 | 查 `v_catalog.resource_pools.maxquerymemorysize` 與 `v_monitor.resource_pool_status` |
| 建池後 `ALTER USER ... RESOURCE POOL` 回 `ROLLBACK 9662` | 新池未授權給該使用者 | 先 `GRANT USAGE ON RESOURCE POOL <pool> TO <user>` 再 `ALTER USER`，並重新連線 |
| 以為自訂池 `MEMORYSIZE` 不影響 general | 實測 `MEMORYSIZE '128M'` 讓 general `memory_size_kb` 由 25,591,509 降到 25,460,437（-131,072 KB） | 變更前先算 general 剩餘與其他池（tm 3G、sysquery 1.4G 等）是否安全 |
| 以為 25.4 有 `generate_series` 可以造測試資料 | 本機回 `ERROR 3457: Function generate_series(int, int) does not exist` | 用 `v_monitor.query_requests` 的 `row_number()` 或其他既有表交叉產生列數 |
| 以為 `ORDER BY ... LIMIT` 跟全排序吃一樣記憶體 | LIMIT 1 是 `SORT [TOPK]`＋`SIP1(TopK)`，在 64M 池成功；包成 `count(*)` 才是全排序 77,262 KB | 用 EXPLAIN 確認是否有 TOPK；要全量排序就準備足夠預算 |

---

## 八、風險與建議

**現在就能做（唯讀／低風險）**

* 先查 `v_monitor.resource_pool_status`（`query_budget_kb`、`max_memory_size_kb`、`max_query_memory_size_kb`、`planned_concurrency`、`queue_timeout`、`runtimecap_in_seconds`），把「池上限」與「單查上限」分別抄下來。
* 對慢查詢先 `EXPLAIN LOCAL VERBOSE` 看 `Estimated resources for plan: Scratch Memory MB` 與各 operator 的 `Memory(B)`；把 minimal memory（錯誤訊息會直接給）與 scratch estimate 分開記錄。
* 用 `v_monitor.query_requests` 查 `success = f` 的最近失敗，依 `request_duration_ms` 粗分：2–3 ms 的通常是入池前（3587 Request Too Large／8722）；執行到一半才失敗或 1 秒上下的是 `RUNTIMECAP` 或排隊逾時，需再看 `v_monitor.resource_queues` 與池設定。
* 遇到 `Queries Exceeded` 先看 `resource_queues` 的 `position_in_queue`、`memory_requested_kb`、`priority`；不要直接加記憶體，必要時調 `MAXCONCURRENCY`／`QUEUETIMEOUT` 或應用端重試，並注意等候時間會落在應用連線池上。
* 檢視任何排序／join 查詢的 EXPLAIN 是否有 `SORT [TOPK]`、`SIP1(TopK)`、`GROUPBY PIPE` 等較省記憶體的形狀；先改查詢與投影，再考慮調資源池。

**需要變更（要窗口／要核准）**

* 建立或調整資源池（`CREATE/ALTER RESOURCE POOL`）：變更 `MEMORYSIZE` 會直接從 general 扣除（本次 128M 少了 131,072 KB），`MAXMEMORYSIZE`／`PLANNEDCONCURRENCY`／`MAXQUERYMEMORYSIZE` 會同時改變 query budget 與 admission 門檻。變更前先在 lab 用代表性查詢驗證，並記錄變更前的 `SHOW`／`resource_pools` 值做回滾。
* `ALTER USER ... RESOURCE POOL` 需要 `GRANT USAGE ON RESOURCE POOL`，且是**連線時綁定**：既有 session 不會立刻換池，需重新連線驗證；不要把密碼寫進指令歷史或 log。
* `MAXQUERYMEMORYSIZE` 的變更對正在執行的查詢是追溯生效（官方文件註明：調小時，已按舊額度預算的執行中查詢可能因後續配置失敗）；避開尖峰、先確認沒有長查詢在跑。
* 若真正問題是查詢本身（全排序、大表 hash join）：先從 SQL 與投影下手（降低掃描、利用預先排序、分區裁剪），調池只是把問題延後；調整後仍要在目標資料量與並發下量測，不要只憑 EXPLAIN Cost 判斷。

---

## 九、參考資料

* [Query budgeting（Vertica 25.4）](https://docs.vertica.com/25.4.x/en/admin/managing-db/managing-workloads/resource-pool-architecture/query-budgeting/)
* [CREATE RESOURCE POOL（Vertica 25.4）](https://docs.vertica.com/25.4.x/en/sql-reference/statements/create-statements/create-resource-pool/)
* [ALTER RESOURCE POOL（Vertica 25.4）](https://docs.vertica.com/25.4.x/en/sql-reference/statements/alter-statements/alter-resource-pool/)
* [RESOURCE_POOL_STATUS（Vertica 25.4）](https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-monitor-schema/resource-pool-status/)
* [RESOURCE_ACQUISITIONS（Vertica 25.4）](https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-monitor-schema/resource-acquisitions/)
* [RESOURCE_QUEUES（Vertica 25.4）](https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-monitor-schema/resource-queues/)
* [QUERY_REQUESTS（Vertica 25.4）](https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-monitor-schema/query-requests/)
* [EXPLAIN（Vertica 25.4）](https://docs.vertica.com/25.4.x/en/sql-reference/statements/explain/)
* [Query plan information and structure（Vertica 25.4）](https://docs.vertica.com/25.4.x/en/admin/managing-queries/query-plans/query-plan-information-and-structure/)
* [Setting the Max Memory Available by Query（Vertica Forum）](https://forum.vertica.com/discussion/239875/setting-the-max-memory-available-by-query)
* [How to determine the memory need of a query?（Vertica Forum）](https://forum.vertica.com/discussion/227099/how-to-determine-the-memory-need-of-a-query)
* [理解 Linux OOM Kill 在 Vertica 叢集中的成因與預防（本站）]({{ '/2026/06/vertica-oom-prevention/' | relative_url }})
