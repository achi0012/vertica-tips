---
layout: post_en
title: "Query Memory Exhausted in Vertica: Work Area, maxquerymemorysize, and How to Read the Error"
date: 2026-12-24 05:00:00 +0800
categories: vertica performance
tags: [vertica, memory, work-area, maxquerymemorysize, resource-pool, errors]
description: "When a query runs out of memory, Vertica actually speaks at four different gates. On single-node testdb (v25.4.0-0) with a self-built article_lab_mem 100k-row × 1 KB sort, the plan estimated a minimal memory of 77,262 KB: a pool with MAXMEMORYSIZE 64M returned ERROR 3587 Request Too Large (Requested = 77262, Free = 65536), while MAXQUERYMEMORYSIZE 64M returned ERROR 8722 (minimal 77262 exceeds query cap 65536). With MAXCONCURRENCY 1 and QUEUETIMEOUT 1s, a second query waited 1.0 s and got ERROR 3587 Queries Exceeded; RUNTIMECAP 1s produced ERROR 3326. Ten custom-pool configurations matched min(MEMORYSIZE, 0.95 × MAXMEMORYSIZE) ÷ PLANNEDCONCURRENCY, capped by MAXQUERYMEMORYSIZE; the same SQL took 0.25–0.26 s in general but 0.83–0.99 s under a 76–80 MB budget."
image: /assets/images/og/vertica-query-memory-limits-en.png
faq:
  - q: "What is the difference between ERROR 3587 Request Too Large and ERROR 8722?"
    a: "ERROR 3587 Request Too Large means the plan's estimated minimal memory exceeds the pool's MAXMEMORYSIZE: a 100k-row × 1 KB full sort needs 77,262 KB, and a pool with MAXMEMORYSIZE 65,536 KB returned ERROR 3587 [Request Too Large:Memory(KB) Exceeded: Requested = 77262, Free = 65536 (Limit = 65536, Used = 0)]. ERROR 8722 means the per-query cap MAXQUERYMEMORYSIZE is too small: the same query in a pool with MAXMEMORYSIZE 256M and MAXQUERYMEMORYSIZE 64M returned ERROR 8722 (minimal 77262 exceeds query cap size 65536 KB) with a hint to increase MAXQUERYMEMORYSIZE. Both reject before execution and appear in query_requests as success=f, error_count=1, taking 2–3 ms."
  - q: "How does Vertica calculate query_budget_kb for a resource pool?"
    a: "The documented formula for general is 95% × MAXMEMORYSIZE ÷ PLANNEDCONCURRENCY; a custom pool with MEMORYSIZE=0 uses 95% × MAXMEMORYSIZE ÷ PLANNEDCONCURRENCY; when MEMORYSIZE is set, all ten custom-pool configurations measured here matched min(0.95 × MAXMEMORYSIZE, MEMORYSIZE) ÷ PLANNEDCONCURRENCY, then clamped by MAXQUERYMEMORYSIZE (general, with MEMORYSIZE equal to MAXMEMORYSIZE, matched the same formula). On this host general was 0.95 × 25,591,509 ÷ 4 = 6,077,983 KB."
  - q: "What error appears when MAXQUERYMEMORYSIZE is smaller than the query needs?"
    a: "Admission fails with ERROR 8722. For a 100k-row × 1 KB full sort the minimal memory was 77,262 KB: MAXQUERYMEMORYSIZE 65,536 KB returned ERROR 8722 immediately; raising it to 80M (81,920 KB) let the query pass with memory_acquired_mb = 80 in 0.836 s, and 76M (77,824 KB) also passed with memory_acquired_mb = 76 in 980 ms. The docs allow a percentage or NONE to clear the cap; '50%' on a 256M pool became 131,072 KB, and NONE restored query_budget to 249,036 KB."
  - q: "Why does adding LIMIT 1 to the same SQL avoid the memory limit?"
    a: "EXPLAIN shows a LIMIT 1 plan uses SORT [TOPK] with Runtime Filter (SIP1(TopK)), tracking only the top rows; it succeeded in a 64M pool. Wrapping the same sort as SELECT count(*) FROM (... ORDER BY payload) x produces a full SORT with a 77,262 KB minimal memory requirement and is rejected with ERROR 3587 in a 64M pool."
  - q: "Why do concurrent queries hit Queries Exceeded instead of out-of-memory?"
    a: "That is the concurrency gate. With MAXCONCURRENCY 1 and QUEUETIMEOUT 1s, a 1M-row sort ran for 2.2 s while a second query showed position_in_queue = 1, memory_requested_kb = 8,227, priority = 0 in v_monitor.resource_queues; after waiting 1.0 s it got ERROR 3587 [Timedout waiting for resource request: Request exceeds limits: Queries Exceeded: Requested = 1, Free = 0 (Limit = 1, Used = 1) (queueing threshold)]. RUNTIMECAP 1s is yet another error, ERROR 3326, not a memory shortage."
---
<!--more-->

---

## 1. The Short Answer

"Query cannot run" is not one error in Vertica; it is **four gates**, each with its own message. I built `article_lab_mem` on single-node testdb (Vertica Analytic Database v25.4.0-0, node `v_testdb_node0001`) with a 100,000-row table holding roughly 1 KB of payload per row, then walked through each gate in order (measured 2026-12-24, Asia/Taipei):

| What you see | Lab setting | What it actually means | Where it fails |
|--------------|-------------|------------------------|----------------|
| `ERROR 3587 ... [Request Too Large:Memory(KB) Exceeded: Requested = 77262, Free = 65536 (Limit = 65536, Used = 0)]` | pool `MAXMEMORYSIZE '64M'` | Plan's estimated minimal memory 77,262 KB exceeds the pool's 65,536 KB | Before entering the pool (pre-execution) |
| `ERROR 8722 The minimal memory required by the query [77262 KB] exceeds the query cap size [65536 KB]` | pool `MAXMEMORYSIZE '256M'`, `MAXQUERYMEMORYSIZE '64M'` | Same 77,262 KB minimal requirement exceeds the 65,536 KB per-query cap | Before entering the pool (pre-execution) |
| `ERROR 3587 ... [Timedout waiting for resource request: Request exceeds limits: Queries Exceeded: Requested = 1, Free = 0 (Limit = 1, Used = 1) (queueing threshold)]` | `MAXCONCURRENCY 1`, `QUEUETIMEOUT '1s'` | Concurrency slot occupied; still not admitted after 1.0 s | Queueing |
| `ERROR 3326 Execution time exceeded run time cap of 00:00:01` | `RUNTIMECAP '1s'` | Query ran past 1 second and was killed; unrelated to memory | Running (time cap) |
| 1M-row sort in 2.411 s (`query_requests` 2,397 ms); `memory_acquired_mb = 200` | pool `MAXMEMORYSIZE '256M'`, `MAXQUERYMEMORYSIZE '200M'`, `PLANNEDCONCURRENCY 1` | Budget 204,800 KB; query passes | Success |

In one line: **first decide whether you are hitting the pool limit (`MAXMEMORYSIZE`), the per-query limit (`MAXQUERYMEMORYSIZE`), concurrency queueing, or the time cap (`RUNTIMECAP`); each lives in a different place in EXPLAIN and system tables.**

![Four memory gates: the budget formula, admission failures 3587/8722, concurrency queueing 3587 Queries Exceeded, and the time cap 3326; all numbers are from this test]({{ '/assets/images/memory-limit-gates.svg' | relative_url }}){: loading="lazy" }

---

## 2. Test Environment

| Item | Value |
|------|-------|
| Database | `testdb`, Vertica Analytic Database **v25.4.0-0**, `current_user = dbadmin` |
| Node | 1 node, `node_state = UP` (`v_catalog.nodes` returned 1 row) |
| Host | `host_name = 192.168.100.9`, `total_memory_bytes = 32,969,662,464` (30.71 GiB), `processor_core_count = 6` |
| general pool | `memory_size_kb = 25,591,509` (24.41 GiB), `max_memory_size_kb = 25,591,509`, `planned_concurrency = 4`, `query_budget_kb = 6,077,983` (5.80 GiB), `queueing_threshold_kb = 24,311,932`; `resource_pools.maxmemorysize = 'Special: 95%'` |
| Lab schema | `article_lab_mem` (self-created; no DDL/DML against existing schemas; dropped with `DROP SCHEMA ... CASCADE`; afterwards `tables` for that schema returned 0 rows and `schemata` returned 0) |
| Lab tables | `sortlab`: 100,000 rows; `sum(length(payload)) = 102,400,000` characters (97.66 MiB); compressed `projection_storage.used_bytes = 4,589,642`; `digits`: 10 rows |
| Lab pool / user | self-created `article_lab_mem_pool` and `article_lab_mem_user` (password not reproduced here); cleaned up with `DROP USER`, `DROP RESOURCE POOL`, `DROP SCHEMA ... CASCADE`; afterwards `resource_pools WHERE name LIKE 'article_lab%'` returned 0, `users` by that name returned 0, and general was back at `memory_size_kb = 25,591,509` |
| Tools | `vsql-testdb` as dbadmin; `/opt/vertica/bin/vsql -U article_lab_mem_user` for the restricted pool; timing via `\timing` and `/usr/bin/time` |

How the tables were built (25.4 here has no `generate_series(int, int)`; it returned `ERROR 3457: Function generate_series(int, int) does not exist`, so rows come from `row_number()` over `v_monitor.query_requests`):

```sql
CREATE SCHEMA article_lab_mem;
CREATE TABLE article_lab_mem.sortlab (id int, grp int, payload varchar(1024));
INSERT INTO article_lab_mem.sortlab
SELECT rn, rn % 1000, repeat(md5(rn::varchar), 32)
FROM (SELECT row_number() OVER (ORDER BY request_id) AS rn
      FROM v_monitor.query_requests LIMIT 100000) s;
COMMIT;
SELECT ANALYZE_STATISTICS('article_lab_mem.sortlab');
-- returned 0; actual count 100,000, payload 102,400,000 characters

CREATE TABLE article_lab_mem.digits (d int);
INSERT INTO article_lab_mem.digits
SELECT row_number() OVER (ORDER BY request_id) FROM v_monitor.query_requests LIMIT 10;
COMMIT;
```

---

## 3. Aligning the Terms: Work Area, Query Budget, Minimal Memory, Scratch Memory

"Work area" is the general database term for the working memory used by operators such as sort, hash join, and hash group by at execution time. Vertica 25.4 has no per-operator historical view like Oracle's `V$SQL_WORKAREA`; what you can query locally is four different levels of numbers, and mixing them produces contradictory conclusions:

| Name | Where to read it | Measured value here (100k-row × ~1 KB full sort, or 1M-row sort) | Meaning |
|------|-------------------|---------------------------------------------------------------------|---------|
| query budget | `v_monitor.resource_pool_status.query_budget_kb` | general 6,077,983 KB; lab pool 204,800 KB | The budget **each query is tuned to** in that pool |
| minimal memory | error text 3587 / 8722 | 77,262 KB (100k-row sort) | Minimal memory the plan estimates **to start executing**; compared at admission |
| Scratch Memory MB | `EXPLAIN LOCAL VERBOSE` → `Estimated resources for plan` | distributor 4,133 MB, per-node 4,107 MB | Plan's estimate of total operator workspace; much larger than minimal memory |
| memory_acquired_mb | `v_monitor.query_requests` | general 4,107.45 MB; 200 MB under a 200M cap; 80 MB under an 80M cap | The allowance that execution actually acquired; matches per-node Scratch Memory or the cap |
| memory_inuse_kb | `v_monitor.resource_acquisitions` | successful query 204,800 KB, `duration_ms = 2,394` | Memory allowance recorded during execution |
| memory_inuse_kb | `v_monitor.resource_pool_status` | **0** in all 8 polls while the 1M-row sort ran (`running_query_count = 1`) | On 25.4 in this lab this column did not reflect execution-time memory; do not use it as a work-area gauge |

The official description of work areas (a hash join builds an in-memory hash table on the inner side, a sort needs buffers) matches Vertica docs; in practice, distinguish them by **which table you are reading**.

An excerpt of `EXPLAIN LOCAL VERBOSE` for the sample query (per-operator Memory(B) and Estimated resources):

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

When the same query ran in the general pool, `query_requests` recorded `memory_acquired_mb = 4107.45` and `request_duration_ms = 196`, matching per-node `Scratch Memory MB: 4107`. So this column is not "actual bytes used"; it is the plan estimate as modified by the pool's budget ceiling. With caps 200M, 80M, and 76M it recorded 200, 80, and 76 respectively.

---

## 4. How query_budget Is Calculated: 10 Measured Configurations

Read the budget directly:

```sql
SELECT pool_name, memory_size_kb, max_memory_size_kb, max_query_memory_size_kb,
       planned_concurrency, query_budget_kb
FROM v_monitor.resource_pool_status
WHERE pool_name IN ('general','article_lab_mem_pool');
```

Every row below was measured after creating or altering a self-built pool (general settings untouched except as noted):

| Setting (custom pool unless noted) | memory_size_kb | max_memory_size_kb | maxquerymemorysize | PLANNEDCONCURRENCY | query_budget_kb |
|------------------------------------|----------------|--------------------|--------------------|--------------------|-----------------|
| general (unchanged) | 25,591,509 | 25,591,509 | none | 4 | **6,077,983** |
| `MAXMEMORYSIZE '64M'` | 0 | 65,536 | none | 1 | **62,259** |
| `MEMORYSIZE '64M' MAXMEMORYSIZE '64M'` | 65,536 | 65,536 | none | 1 | **62,259** |
| `MEMORYSIZE '128M' MAXMEMORYSIZE '256M'` | 131,072 | 262,144 | none | 2 | **65,536** |
| `MEMORYSIZE '128M' MAXMEMORYSIZE '256M'` | 131,072 | 262,144 | none | 1 | **131,072** |
| `MEMORYSIZE '256M' MAXMEMORYSIZE '256M'` | 262,144 | 262,144 | none | 2 | **124,518** |
| `MEMORYSIZE '64M' MAXMEMORYSIZE '128M'` | 65,536 | 131,072 | none | 1 | **65,536** |
| `MEMORYSIZE '128M' MAXMEMORYSIZE '128M'` | 131,072 | 131,072 | none | 1 | **124,518** |
| `MAXMEMORYSIZE '256M'` + `MAXQUERYMEMORYSIZE '200M'` | 0 | 262,144 | 204,800 | 1 | **204,800** |
| same, `MAXQUERYMEMORYSIZE '50%'` | 0 | 262,144 | 131,072 | 1 | **131,072** |
| same, `MAXQUERYMEMORYSIZE NONE` | 0 | 262,144 | none | 1 | **249,036** |

Checking every row, the local pattern is:

```
query_budget_kb = min( 0.95 × MAXMEMORYSIZE , MEMORYSIZE (if set and > 0) )
                  ÷ PLANNEDCONCURRENCY
                  then clamped by MAXQUERYMEMORYSIZE when set
```

The official Query budgeting doc says: general uses queuing threshold (95% × MAXMEMORYSIZE) ÷ PLANNEDCONCURRENCY; a custom pool with `MEMORYSIZE=0` also uses 95% × MAXMEMORYSIZE ÷ PLANNEDCONCURRENCY; with MEMORYSIZE set it is `MEMORYSIZE / PLANNEDCONCURRENCY`. **This machine showed one extra detail**: when `MEMORYSIZE = MAXMEMORYSIZE`, the effective budget is again 95% (64M→62,259, 128M/PC1→124,518, 256M/PC2→124,518), so `min(0.95×MAXMEMORYSIZE, MEMORYSIZE)` matches all eleven rows; in production, trust the live `resource_pool_status.query_budget_kb`. For general it is `24,311,932 ÷ 4 = 6,077,983 KB`.

Three operational details measured along the way:

1. **A custom pool's MEMORYSIZE is subtracted from general**: after `ALTER RESOURCE POOL article_lab_mem_pool MEMORYSIZE '128M'`, general `memory_size_kb` dropped from `25,591,509` to `25,460,437` (exactly −131,072 KB); changing it back to `'64M'` brought general to `25,525,973`. It carves out existing pool memory rather than creating new memory.
2. **`MAXQUERYMEMORYSIZE` accepts percentages and `NONE`**: `'50%'` on a 256M pool became 131,072 KB; `NONE` cleared the cap and restored budget to 249,036 KB. But `'0'` returned `ERROR 2071: '0' is not a valid size description` (hint requires an integer plus unit or %), and both `UNLIMITED` and `NULL` returned `ERROR 4856 Syntax error`.
3. **Time and queue settings are intervals**: `RUNTIMECAP 'UNLIMITED'` returned `ROLLBACK 3679 Invalid input syntax for interval: "UNLIMITED"`; `QUEUETIMEOUT '1s'` was accepted and displayed `queue_timeout = 00:00:01`.

Also, `MAXQUERYMEMORYSIZE` is not a database-level parameter:

```sql
SELECT get_config_parameter('MaxQueryMemorySize');
-- ERROR 5202:  Unknown configuration parameter

SELECT count(*) FROM configuration_parameters
WHERE parameter_name IN ('MaxQueryMemorySize','MaxMemorySize','QueryBudget');
-- 0
```

It is a resource-pool attribute; its home is `v_catalog.resource_pools.maxquerymemorysize`. Pool syntax enforces its own constraints too: trying to lower a 128M pool to `MAXMEMORYSIZE '64M'` returned `ROLLBACK 3922: memorySize 128M [131072 KB] would exceed maxMemorySize 64M [65536 KB]`. If an `ALTER USER ... RESOURCE POOL` lacks USAGE on the target pool, it returns `ROLLBACK 9662` with a hint to `GRANT USAGE ON RESOURCE POOL ...` (and the user must reconnect to pick up the new pool).

---

## 5. Step by Step: Real Output from Each Gate

### 5.1 Create the restricted pool and user

```sql
CREATE RESOURCE POOL article_lab_mem_pool MAXMEMORYSIZE '64M' PLANNEDCONCURRENCY 1;
CREATE USER article_lab_mem_user PASSWORD '<password>' RESOURCE POOL article_lab_mem_pool;
GRANT USAGE ON SCHEMA article_lab_mem TO article_lab_mem_user;
GRANT SELECT ON article_lab_mem.sortlab TO article_lab_mem_user;
GRANT SELECT ON article_lab_mem.digits TO article_lab_mem_user;
```

Pool state: `memory_size_kb = 0`, `max_memory_size_kb = 65,536`, `planned_concurrency = 1`, `query_budget_kb = 62,259`, `queue_timeout = 00:05`. A `memory_size_kb` of 0 does not mean the pool is unusable; a pool without an explicit `MEMORYSIZE` relies on its `MAXMEMORYSIZE` ceiling and borrowing from general.

### 5.2 Gate 1: MAXMEMORYSIZE too small → ERROR 3587 Request Too Large

```sql
-- executed as article_lab_mem_user
SELECT count(*) AS n FROM (
  SELECT id, payload FROM article_lab_mem.sortlab ORDER BY payload
) x;
```

```
ERROR 3587:  Insufficient resources to execute plan on pool article_lab_mem_pool [Request Too Large:Memory(KB) Exceeded: Requested = 77262, Free = 65536 (Limit = 65536, Used = 0)]
```

Field by field: `Requested = 77262` is the plan's minimal memory estimate (75.45 MiB); `Free = 65536` equals `Limit = 65536`, and `Used = 0` means no query holds memory — the **request itself** exceeds the pool ceiling, not contention. This is not queueing; the query never starts, but it still leaves a row in `v_monitor.query_requests`: `request_duration_ms = 2`, `memory_acquired_mb = NULL`, `success = f`, `error_count = 1`.

### 5.3 Gate 2: MAXQUERYMEMORYSIZE too small → ERROR 8722

Grow the pool to 256M but cap the per-query size at 64M:

```sql
ALTER RESOURCE POOL article_lab_mem_pool MAXMEMORYSIZE '256M' MAXQUERYMEMORYSIZE '64M';
-- query_budget_kb = 65,536, max_query_memory_size_kb = 65,536
```

```sql
-- executed as article_lab_mem_user, same query
ERROR 8722:  The minimal memory required by the query [77262 KB] exceeds the query cap size [65536 KB]
HINT:  Increase MAXQUERYMEMORYSIZE parameter of the 'article_lab_mem_pool' resource pool
```

The pool total is sufficient (262,144 KB), but the query cap (65,536 KB) is 11,726 KB below the 77,262 KB minimal requirement, so admission fails with 8722; `query_requests` again records `success = f`, `error_count = 1`, duration 3 ms. The rule of thumb: **3587 Request Too Large compares against MAXMEMORYSIZE; 8722 compares against MAXQUERYMEMORYSIZE**. Both messages contain `[77262 KB]`, letting you tell which ceiling was hit. Raising the cap to 80M (81,920 KB) let the query pass with `memory_acquired_mb = 80` in 836 ms; 76M (77,824 KB) also passed (only 562 KB above 77,262 KB) with `memory_acquired_mb = 76` in 980 ms.

### 5.4 Gate 3: Concurrency queueing → ERROR 3587 Queries Exceeded

Set the pool to `MAXMEMORYSIZE '256M'`, `MAXQUERYMEMORYSIZE '200M'`, `PLANNEDCONCURRENCY 1`, `MAXCONCURRENCY 1`, `QUEUETIMEOUT '1s'`. Start a 1M-row sort (`sortlab` CROSS JOIN `digits`; ran 2.227 s), then 0.2 s later submit `SELECT count(*) FROM article_lab_mem.sortlab`. Poll while the second waits:

```sql
SELECT node_name, pool_name, position_in_queue, memory_requested_kb, priority, queue_entry_timestamp
FROM v_monitor.resource_queues;
```

```
     node_name     |      pool_name       | position_in_queue | memory_requested_kb | priority |     queue_entry_timestamp
-------------------+----------------------+-------------------+---------------------+----------+-------------------------------
 v_testdb_node0001 | article_lab_mem_pool |                 1 |                8227 |        0 | 2026-12-24 05:07:54.801201+08
```

After waiting the full 1.0 second:

```
ERROR 3587:  Insufficient resources to execute plan on pool article_lab_mem_pool [Timedout waiting for resource request: Request exceeds limits: Queries Exceeded: Requested = 1, Free = 0 (Limit = 1, Used = 1) (queueing threshold)]
```

The first query completed normally (`n = 1,000,000`, 2.227 s). The error code is again 3587, but the bracket text is `Timedout waiting for resource request ... Queries Exceeded: Requested = 1, Free = 0 (Limit = 1, Used = 1)`, different from the memory-size `Request Too Large`; `resource_queues` showing `position_in_queue = 1` and `memory_requested_kb = 8,227` proves it was queued rather than oversized. `query_requests` later records `request_duration_ms = 1,002`, `memory_acquired_mb = NULL`, `success = f`, `error_count = 1`.

### 5.5 Gate 4: RUNTIMECAP → ERROR 3326 (not memory)

Run the same 1M-row sort alone in a pool with `RUNTIMECAP '1s'`:

```sql
ALTER RESOURCE POOL article_lab_mem_pool RUNTIMECAP '1s';
```

```
ERROR 3326:  Execution time exceeded run time cap of 00:00:01
```

Wall clock was `1.025 s` and `v_monitor.resource_pool_status.runtimecap_in_seconds = 1`. This error has nothing to do with query size or pool memory; it is a time cap. Adding memory because "the query failed" fixes the wrong lever.

### 5.6 A Passing Query: Full Evidence at a 204,800 KB Budget

Set the pool to `MAXMEMORYSIZE '256M'`, `MAXQUERYMEMORYSIZE '200M'`, `PLANNEDCONCURRENCY 1`, with no queue or time cap, and run the 1M-row sort:

```sql
SELECT count(*) AS n FROM (
  SELECT a.id, a.payload
  FROM article_lab_mem.sortlab a CROSS JOIN article_lab_mem.digits b
  ORDER BY a.payload
) x;
--  n = 1,000,000, wall clock 2.411 s (query_requests request_duration_ms = 2,397)
```

Polling `resource_pool_status` every 0.2 s during execution showed `running_query_count` moving from 0 to 1 (seven consecutive polls), while `memory_inuse_kb` and `memory_inuse_session_kb` **stayed 0**. After the query:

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

The last two are the `RUNTIMECAP 1s` run (1016 ms) and the queue timeout (1002 ms). The successful `resource_acquisitions` row is:

```
      pool_name       | request_type | memory_inuse_kb | duration_ms
----------------------+--------------+-----------------+-------------
 article_lab_mem_pool | Reserve      |          204800 |        2394
```

`memory_inuse_kb = 204,800` equals `query_budget_kb`, and `duration_ms = 2,394` matches `query_requests.request_duration_ms = 2,397`. To reconcile "what did this query get", use those two tables plus EXPLAIN LOCAL VERBOSE, not `resource_pool_status.memory_inuse_kb` (0 throughout here).

### 5.7 A Useful Twist: LIMIT 1 Turns SORT into SORT [TOPK]

On the same table with `LIMIT 1`:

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

With LIMIT the plan is `SORT [TOPK]` plus `Runtime Filter (SIP1(TopK))`; it succeeded in a pool with only `MAXMEMORYSIZE '64M'` (21–22 ms). Wrap the sort in a `count(*)` subquery and it becomes a regular `SORT` with a 77,262 KB minimal memory requirement, immediately returning 3587. That is why "the same SQL suddenly exceeds the limit when rewritten" — the plan shape really changed.

---

## 6. Performance and Cost

The same 100k-row full sort run in pools with different query budgets (`/usr/bin/time` vsql wall clock, including client startup; every run returned 100,000 rows; measured 2026-12-24):

| Pool / query budget | 3 wall-clock runs (s) | Median | Note |
|---------------------|-----------------------|--------|------|
| general (6,077,983 KB) | 0.26 / 0.25 / 0.26 | **0.26** | Corresponding `query_requests` row: 196 ms, memory_acquired 4,107.45 MB |
| custom pool 200M (204,800 KB) | 0.42 / 0.54 / 0.56 | **0.54** | Same `MAXMEMORYSIZE 256M` |
| custom pool 150M (153,600 KB) | 0.45 / 0.48 / 0.61 | **0.48** | 3 runs |
| custom pool 80M (81,920 KB) | 0.97 / 0.83 / 0.77 | **0.83** | 3 runs |
| custom pool 76M (77,824 KB) | 0.99 | 0.99 | Single wall-clock run; `query_requests` 980 ms; cap only 562 KB above minimal |

Observations:

1. **Budget is not just a pass/fail threshold; it affects speed**: general's 6,077,983 KB query budget vs 80M's 81,920 KB gave a median of 0.26 s vs 0.83 s (~3.2×) for the same query. But 150M and 200M measurements fell at 0.48–0.54 s with overlapping individual runs, because on this shared host (with background `a2v_app` queries) the small dataset cannot produce a precise budget-performance curve; that is why this article gives only direction, not "each extra MB saves X ms".
2. **The cost is not the switch; it is retry and queueing**: with `MAXCONCURRENCY 1`, the second query waited 1.0 s and failed (1002 ms); if `QUEUETIMEOUT` is left at the default 00:05 (300 s) seen on a fresh custom pool, an application connection pool waits 5 minutes before receiving 3587. `configuration_parameters` shows `MaxQueryRetries` defaulting to 3, which would multiply that wait; no retry parameter was changed in this test.
3. **Memory-type rejections return in 2–3 ms**: 3587 Request Too Large and 8722 are decided at plan time, with `query_requests.request_duration_ms` of 2 and 3 ms respectively. Failures after execution started were the `RUNTIMECAP` run at 1016 ms and the queue timeout at 1002 ms. That is useful for alerting: if a query "fails after running a long time", it is usually not a pre-admission memory rejection but a runtime cap or queue timeout.

---

## 7. Common Mistakes and Anti-patterns

| Symptom | Real cause | What to do |
|---------|------------|------------|
| Seeing `ERROR 3587` and only raising `MAXMEMORYSIZE` | 3587 comes in two flavors: `Request Too Large` (request > pool limit) and `Queries Exceeded` (concurrency timeout); memory does not help the latter | Read the bracket keyword: for Request Too Large compare minimal memory with pool limit; for Queries Exceeded check `MAXCONCURRENCY`/`QUEUETIMEOUT` and `v_monitor.resource_queues` |
| Treating `ERROR 3326` as out-of-memory | `Execution time exceeded run time cap` is `RUNTIMECAP` | Check `resource_pool_status.runtimecap_in_seconds`; adjust `RUNTIMECAP` or the query, not memory |
| Raising `MAXQUERYMEMORYSIZE` and seeing no change or still getting 8722 | Each query's effective budget is also limited by `MEMORYSIZE`/`0.95 × MAXMEMORYSIZE` ÷ `PLANNEDCONCURRENCY`; `MAXQUERYMEMORYSIZE` is only a ceiling | Read `query_budget_kb` first; adjust `MEMORYSIZE` and `PLANNEDCONCURRENCY` together when needed (the docs warn about this too) |
| Thinking `query_requests.memory_acquired_mb` is the query's requirement | It is the allowance actually acquired: 4,107.45 MB in general while admission minimal memory was only 77,262 KB; with caps 200M/80M/76M it equals 200/80/76 | Use 3587/8722 messages for minimal requirement; use `memory_acquired_mb` with EXPLAIN LOCAL VERBOSE's Scratch Memory MB for actual allowance |
| Using `resource_pool_status.memory_inuse_kb` to monitor execution memory | In this 1M-row sort, that column stayed 0 in all 8 polls while `running_query_count = 1` | Use `resource_acquisitions.memory_inuse_kb` (successful run: 204,800 KB, `duration_ms = 2,394`) or `query_requests` |
| Trying `MAXQUERYMEMORYSIZE '0'`, `UNLIMITED`, or `NULL` to clear the cap | `'0'` returns `ERROR 2071` (invalid size), `UNLIMITED`/`NULL` return `ERROR 4856 Syntax error` | Use `MAXQUERYMEMORYSIZE NONE` (measured: column becomes NULL, budget returns to 249,036 KB) |
| `RUNTIMECAP 'UNLIMITED'` fails | `ROLLBACK 3679 Invalid input syntax for interval: "UNLIMITED"` | Check the `ALTER RESOURCE POOL` doc before guessing keywords |
| `get_config_parameter('MaxQueryMemorySize')` returns `ERROR 5202` | It is a pool property, not a database parameter; `configuration_parameters` has 0 rows for it | Query `v_catalog.resource_pools.maxquerymemorysize` and `v_monitor.resource_pool_status` |
| `ALTER USER ... RESOURCE POOL` returns `ROLLBACK 9662` after creating a pool | The new pool has not been granted to that user | `GRANT USAGE ON RESOURCE POOL <pool> TO <user>` before `ALTER USER`, then reconnect |
| Assuming a custom pool's `MEMORYSIZE` does not affect general | Measured `MEMORYSIZE '128M'` lowered general `memory_size_kb` from 25,591,509 to 25,460,437 (−131,072 KB) | Before changing, check remaining general memory and other pools (tm 3G, sysquery 1.4G, etc.) are safe |
| Assuming 25.4 has `generate_series` for test data | Local error: `ERROR 3457: Function generate_series(int, int) does not exist` | Generate rows with `row_number()` over `v_monitor.query_requests` or another existing table |
| Assuming `ORDER BY ... LIMIT` uses the same memory as a full sort | LIMIT 1 becomes `SORT [TOPK]` + `SIP1(TopK)` and succeeds in a 64M pool; wrapping in `count(*)` is a full 77,262 KB sort | Check EXPLAIN for TOPK; prepare enough budget for full sorts |

---

## 8. Risks and Recommendations

**You can do now (read-only / low risk)**

* Start with `v_monitor.resource_pool_status` (`query_budget_kb`, `max_memory_size_kb`, `max_query_memory_size_kb`, `planned_concurrency`, `queue_timeout`, `runtimecap_in_seconds`) and write down the pool ceiling and the per-query cap separately.
* For a slow query, run `EXPLAIN LOCAL VERBOSE` and read `Estimated resources for plan: Scratch Memory MB` plus per-operator `Memory(B)`; record minimal memory (the error text gives it directly) separately from the scratch estimate.
* Query `v_monitor.query_requests` for recent `success = f` rows and triage by `request_duration_ms`: 2–3 ms failures are usually pre-admission (3587 Request Too Large / 8722); failures around a second or after a long run are `RUNTIMECAP` or queue timeout and need `v_monitor.resource_queues` and pool settings.
* On `Queries Exceeded`, first inspect `resource_queues` (`position_in_queue`, `memory_requested_kb`, `priority`); do not blindly add memory. Consider `MAXCONCURRENCY`/`QUEUETIMEOUT` or application retry, remembering the wait lands on the application connection pool.
* Inspect EXPLAIN for memory-friendly shapes such as `SORT [TOPK]`, `SIP1(TopK)`, and `GROUPBY PIPE`; fix SQL and projections before tuning pools.

**Requires change (window / approval)**

* Creating or altering resource pools (`CREATE/ALTER RESOURCE POOL`): changing `MEMORYSIZE` takes memory directly from general (128M removed 131,072 KB here), and changing `MAXMEMORYSIZE`/`PLANNEDCONCURRENCY`/`MAXQUERYMEMORYSIZE` changes both query budget and admission thresholds. Validate with representative queries in a lab first, and record current `SHOW`/`resource_pools` values for rollback.
* `ALTER USER ... RESOURCE POOL` requires `GRANT USAGE ON RESOURCE POOL` and is **bound at connection time**: existing sessions do not switch pools immediately; reconnect to verify. Do not put passwords into command history or logs.
* Changes to `MAXQUERYMEMORYSIZE` apply retroactively to currently executing queries (official docs note that lowering it may make queries budgeted under the old value fail if they try to allocate more). Avoid peaks and confirm no long queries are running.
* If the real cause is query shape (full sort, large hash join), fix SQL and projections first (less scanning, pre-sorted projections, partition pruning); a bigger pool only defers the problem. After any change, measure at target data volume and concurrency rather than trusting EXPLAIN Cost alone.

---

## 9. References

* [Query budgeting (Vertica 25.4)](https://docs.vertica.com/25.4.x/en/admin/managing-db/managing-workloads/resource-pool-architecture/query-budgeting/)
* [CREATE RESOURCE POOL (Vertica 25.4)](https://docs.vertica.com/25.4.x/en/sql-reference/statements/create-statements/create-resource-pool/)
* [ALTER RESOURCE POOL (Vertica 25.4)](https://docs.vertica.com/25.4.x/en/sql-reference/statements/alter-statements/alter-resource-pool/)
* [RESOURCE_POOL_STATUS (Vertica 25.4)](https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-monitor-schema/resource-pool-status/)
* [RESOURCE_ACQUISITIONS (Vertica 25.4)](https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-monitor-schema/resource-acquisitions/)
* [RESOURCE_QUEUES (Vertica 25.4)](https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-monitor-schema/resource-queues/)
* [QUERY_REQUESTS (Vertica 25.4)](https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-monitor-schema/query-requests/)
* [EXPLAIN (Vertica 25.4)](https://docs.vertica.com/25.4.x/en/sql-reference/statements/explain/)
* [Query plan information and structure (Vertica 25.4)](https://docs.vertica.com/25.4.x/en/admin/managing-queries/query-plans/query-plan-information-and-structure/)
* [Setting the Max Memory Available by Query (Vertica Forum)](https://forum.vertica.com/discussion/239875/setting-the-max-memory-available-by-query)
* [How to determine the memory need of a query? (Vertica Forum)](https://forum.vertica.com/discussion/227099/how-to-determine-the-memory-need-of-a-query)
* [Understanding Linux OOM Kills in Vertica Clusters (this site)]({{ '/en/2026/06/vertica-oom-prevention/' | relative_url }})
