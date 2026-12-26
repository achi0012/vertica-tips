---
layout: post_en
title: "Making Vertica Benchmarks Trustworthy: Warm-up, Median, Cold vs Warm Cache, and Five Traps"
date: 2026-12-27 05:00:00 +0800
categories: vertica performance
tags: [vertica, benchmark, methodology, performance, cache, measurement]
description: "One query runs in 2,156.2 ms the first time and 505.3 ms the second time — a 4.3x gap that says nothing about the database and everything about the measurement method. Using a self-built article_lab_bench (1,000,000 rows, 237.8 MB, 237,781,124 bytes) on testdb (v25.4.0-0, single node), this article reproduces five traps: a 512 MB resource pool turns the same sort query from 1,410.1 ms into 7,329.7 ms (5.2x), eight concurrent sessions lift the median sort from 1,433.2 ms to 2,202.4 ms, and two queries with the same EXPLAIN Cost of 82K measure 255.8 ms and 663.7 ms (2.6x). Fix the environment, warm up and discard the first run, repeat 5–10 times, report the median and range, and record data volume, resource pool, and concurrency alongside the number."
image: /assets/images/og/vertica-benchmark-methodology-en.png
faq:
  - q: "Why can't you benchmark a Vertica query with a single run?"
    a: "Because the first run is usually not steady state. On a 1,000,000-row, 237.8 MB table, the first sum(length(payload)) immediately after CREATE TABLE AS SELECT took 2,156.2 ms, while runs 2–5 took 505.3, 504.6, 504.2 and 506.1 ms (median 505.3 ms, so the first run was 4.3x the median). Two reproductions showed the same shape: 2,210.5 → 508.6/454.0 ms and 2,180.8 → 452.8 ms. At CTAS completion the data was already in ROS (ros_count = 1, used_bytes = 237,781,124) and tuple mover ran no new mergeout for the table, so this is first-query warm-up cost, not a wait for data to reach ROS."
  - q: "Can EXPLAIN Cost be converted into milliseconds?"
    a: "No; Cost only compares plans for the same query. Here count(*) with Cost 3 had a median of 6.3 ms and sum(id) with Cost 3K had 11.0 ms, while count(payload) and sum(length(payload)) both showed Cost 82K and measured 255.8 ms and 663.7 ms — a 2.6x difference. Cost is a relative estimate driven by statistics; actual time also depends on expression evaluation, decompression and caching."
  - q: "How much difference does the resource pool make to the same query?"
    a: "5.2x in this lab. The same 1M-row sort ran 1,645.7 / 1,399.9 / 1,414.2 / 1,405.9 ms in general (query_budget_kb 6,077,983, planned_concurrency 4; median 1,410.1 ms) and 7,209.6 / 7,329.7 / 7,384.9 ms after SET SESSION RESOURCE_POOL switched the session to a self-built 512 MB pool (memory_size_kb 524,288, query_budget_kb 498,073, planned_concurrency 1; median 7,329.7 ms). The plan's Scratch Memory MB was 4,130 on the distributor, far beyond a 512 MB pool, so it spilled to disk."
  - q: "Why do 1,000-row tables make unreliable benchmarks?"
    a: "The runtime is too short and noise dominates. The same sum(length(payload)) over 1,000 rows (256,000 characters) ran 10 times at 6.2 / 4.4 / 4.4 / 4.4 / 4.2 / 4.4 / 5.8 / 4.4 / 4.5 / 5.6 ms — median 4.4 ms, min 4.2, max 6.2, a 1.5x spread on the identical query. A shell time around select 1 measured 0.01–0.02 s (10–20 ms), which is larger than the query itself."
  - q: "How much does concurrency inflate per-query latency?"
    a: "1.5–2x in this lab. A single sort query measured 1,381.2 / 1,433.2 / 1,457.2 ms (median 1,433.2). With 8 concurrent sort queries the median was 2,202.4 ms, the worst 2,936.6 ms, and wall clock 2,976.0 ms — 1.54x the single-query median and 2.05x its worst case. Four concurrent sum(length(payload)) queries had a median of 785.2 ms (max 862.9 ms) against 663.7 ms single, about +18%."
---
<!--more-->

---

## 1. Bottom line first

Same database, same table, same SQL — and yet you can measure **2,156.2 ms** or **505.3 ms**, a 4.3x difference; and **1,405.9 ms** or **7,329.7 ms**, a 5.2x difference. None of that is the database being temperamental: it is the measurement conditions going unrecorded. On `testdb` (Vertica Analytic Database **v25.4.0-0**, single node) I built `article_lab_bench` with 1,000,000 rows and `used_bytes = 237,781,124` to reproduce five common traps (measured 2026-12-27):

| Trap | What it produced in this lab |
|------|------------------------------|
| Treating the first run as truth | same query: 2,156.2 ms → 505.3 ms (**4.3x**) |
| Session resource pool not fixed | general 1,410.1 ms vs 512 MB pool 7,329.7 ms (**5.2x**) |
| Ignoring concurrency | single sort median 1,433.2 ms; 8 concurrent median 2,202.4, max 2,936.6 ms |
| Reading EXPLAIN Cost as time | both Cost 82K: 255.8 ms vs 663.7 ms (**2.6x**) |
| Not recording data volume | 1,000,000 rows / 256,000,000 chars / 237,781,124 bytes; a 1,000-row table is already at 4.2–6.2 ms |

In one sentence: **a benchmark result is not a number; it is the number plus data volume, pool, connection method, concurrency, repeat count, and spread.** Without the rest, the number cannot drive a decision and cannot be compared with anyone else's number.

![A reproducible benchmark protocol: five steps mapped to five traps that shift results by 1.2–5.2x; all numbers measured in this run]({{ '/assets/images/benchmark-protocol.svg' | relative_url }}){: loading="lazy" }

---

## 2. Lab environment

| Item | Value |
|------|-------|
| Database | `testdb`, Vertica Analytic Database **v25.4.0-0**, `current_user = dbadmin` |
| Node | one: `v_testdb_node0001`, `node_state = UP`, `node_address = 192.168.100.9` |
| Host | `total_memory_bytes = 32,969,662,464` (30.71 GiB), `processor_core_count = 6` |
| general pool | `memory_size_kb = 25,591,509`, `max_memory_size_kb = 25,591,509`, `planned_concurrency = 4`, `query_budget_kb = 6,077,983` |
| Lab schema | `article_lab_bench` (self-built; no DDL/DML on existing schemas; `DROP SCHEMA ... CASCADE` at the end, after which `schemata` showed 0 rows) |
| Lab table | `bench_big`: 1,000,000 rows; `sum(length(payload)) = 256,000,000` chars; `projection_storage.used_bytes = 237,781,124`; 1 `storage_containers` row |
| Lab pool | `article_lab_bench_pool` (self-built, 512 MB; dropped afterwards, `v_catalog.resource_pools` showed 0 `article_lab%` rows and general was back at `25,591,509` / `6,077,983`) |
| Tools | `vsql-testdb` (dbadmin), `vertica_python 1.4.0` via `/usr/bin/python3`, `\timing`, `/usr/bin/time` |

Two constraints, stated once so I do not repeat them:

1. **There is no root here**: `/opt/data/testdb/v_testdb_node0001_data` is `Permission denied` for the current account, so I **could not drop the OS page cache**, and I **did not restart the database**. "Cold" in this article always means "the first query after the data was loaded", not a clean cold-page-cache test; no true cold-cache comparison was run.
2. The host is **not idle**: `v_monitor.query_profiles` shows background `DELETE`s from `a2v_app` (for example `query_duration_us = 8,805`). That explains the 10–20% drift even when conditions are held constant, which is why every result below is a **median plus min/max**, never a pretend fixed value.

---

## 3. Align the vocabulary: "time" has four layers

Before comparing two tables, make sure both sides measure the same thing. Four timings observed on the same machine:

| What you see | Where it comes from | Measured here |
|--------------|---------------------|---------------|
| Server query time | `v_monitor.query_requests.request_duration_ms` | 2,209 / 507 / 453 ms (client saw 2,210.5 / 508.6 / 454.0) |
| Client wall clock | `perf_counter()` around `vertica_python` execute+fetch | 2,210.5 / 508.6 / 454.0 ms |
| vsql `\timing` | round trip within one session (including first fetch) | `select 1`: 8.333 / 4.659 / 3.674 ms; `sum(length(payload))`: 851.588 / 862.562 ms |
| Shell `time` | the whole vsql process, including startup and connect | `select 1`: 0.01 / 0.01 / 0.02 s (10–20 ms); `vertica_python` connect: 7.4 ms |

Two takeaways:

- **Client timing and `query_requests` agree to within 1–2 ms**, so auditing someone else's numbers through `query_requests` afterwards is trustworthy — and much faster than digging through logs.
- **Do not use shell `time` for millisecond queries**: `select 1` is 3.7–8.3 ms in `\timing` but 10–20 ms through shell `time`, all of it process startup and connect. That overhead swamps a 1,000-row table (4.2–6.2 ms).

EXPLAIN Cost is a neighbour of time, not a unit of time; trap 4 has the measurements.

---

## 4. Step by step: a reproducible lab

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

(`digits` holds 1–10, so `rn` spans 111,111–1,111,110 with 1,000,000 distinct values. That does not affect the measurements, but a filter like `id <= 1000` would return nothing; the small table here was built with `LIMIT 1000`.)

Measured at load time:

```
CTAS duration (bench_big)              : 8,633.0 ms
SELECT count(*), sum(length(payload))  : 1,000,000 / 256,000,000
projection_storage.used_bytes          : 237,781,124
storage_containers (this table)        : 1
```

Three CTAS runs of the same shape took **8,633.0 / 9,534.3 / 9,744.0 ms** — even loading the table drifts by 13%.

---

## 5. Trap 1: treating the first run as truth (4.3x)

Right after the CTAS that created `bench_big2`, on **the same connection and the same SQL** (`SELECT sum(length(payload)) FROM article_lab_bench.bench_big2`), five consecutive runs:

```
run 1   2,156.2 ms
run 2     505.3 ms
run 3     504.6 ms
run 4     504.2 ms
run 5     506.1 ms
median    505.3 ms     min 504.2     max 2,156.2
```

![The same query run five times: first run 2,156.2 ms, median 505.3 ms; all numbers measured in this run]({{ '/assets/images/benchmark-warmup-series.svg' | relative_url }}){: loading="lazy" }

Two independent reproductions with the same shape:

| Reproduction | Run 1 | Run 2 | Run 3 |
|--------------|-------|-------|-------|
| `bench_t2` (query right after CTAS) | 2,210.5 ms | 508.6 ms | 454.0 ms |
| `bench_t3` (query right after CTAS) | 2,180.8 ms | 452.8 ms | — |

**This is not "waiting for WOS to flush to ROS".** Measured at CTAS completion:

```
v_monitor.projection_storage (bench_t2_super): ros_count = 1, used_bytes = 237,781,124
v_monitor.tuple_mover_operations (before/after queries): identical counts, no new mergeout
```

The data was already in ROS and tuple mover did nothing; the slow part is the first query itself (decompression, data cache, runtime allocation warm-up). I did not break the 2,210 ms down to a single operator here, so the conclusion stops there: **either discard the first run or report it separately — never mix it into the sample.**

One related fact: warm-up is not a one-time switch. After `ANALYZE_STATISTICS`, `bench_big` ran 10 times at **869.1 / 890.9 / 772.9 / 678.4 / 632.3 / 578.6 / 627.6 / 685.2 / 667.4 / 671.5 ms** (median 675.0, min 578.6, max 890.9, mean 707.4) — the first run was still 29% above the median. In the same experiment, the first `count(payload)` took **1,791.6 ms** while its median was 255.8 ms.

---

## 6. Trap 2: session settings not fixed (5.2x)

"The same SQL" is not the same as "the same execution conditions". The resource pool is the easiest layer to miss, because it can be switched inside a session:

```sql
CREATE RESOURCE POOL article_lab_bench_pool
  MEMORYSIZE '512M' MAXMEMORYSIZE '512M' PLANNEDCONCURRENCY 1;

-- in another connection
SET SESSION RESOURCE_POOL='article_lab_bench_pool';
SHOW RESOURCE_POOL;
--  resource_pool
--  article_lab_bench_pool
```

Pool state measured from `v_monitor.resource_pool_status`:

| Pool | memory_size_kb | max_memory_size_kb | planned_concurrency | query_budget_kb |
|------|----------------|--------------------|---------------------|-----------------|
| general (unchanged) | 25,591,509 | 25,591,509 | 4 | 6,077,983 |
| `article_lab_bench_pool` | 524,288 | 524,288 | 1 | 498,073 |

The query needs a sort:

```sql
SELECT count(*) FROM (
  SELECT payload FROM article_lab_bench.bench_big ORDER BY payload
) x;
```

`EXPLAIN LOCAL VERBOSE` shows the root node at `Cost: 220K`, the `SORT` node at `Cost: 213K`, and `Estimated resources for plan: Scratch Memory MB: 4,130` (per-node 4,106 MB) — far beyond a 512 MB pool.

| Pool | Runs (ms) | Median |
|------|-----------|--------|
| general | 1,645.7 / 1,399.9 / 1,414.2 / 1,405.9 | **1,410.1 ms** |
| 512 MB pool (session switch) | 7,209.6 / 7,329.7 / 7,384.9 | **7,329.7 ms (5.2x)** |

Three operational details, all measured:

1. **Creating a pool takes memory directly from general**: after creating the 512 MB pool, general's `memory_size_kb` went from `25,591,509` to `25,067,221` (exactly 524,288 less) and `query_budget_kb` from `6,077,983` to `5,953,464`; `DROP RESOURCE POOL` restored both. Even "I'll just make a pool to test" changes someone else's budget.
2. **`SET SESSION RESOURCE_POOL` applies to that connection only**: `SHOW RESOURCE_POOL` in the same connection reports the new pool, while a newly opened connection reports `general`. Any before/after comparison must state how the pool was changed.
3. **`v_catalog.resource_pools` has no `memory_size_kb`** (measured: `ERROR 2624: Column "memory_size_kb" does not exist`); to see real KB figures and `query_budget_kb`, query `v_monitor.resource_pool_status`.

---

## 7. Trap 3: concurrency (1.43 s single → 2.20 s median)

The same sort query, now under concurrency. Sequential baseline: **1,381.2 / 1,433.2 / 1,457.2 ms** (median 1,433.2).

| Scenario | Per-query times (ms) | Median | Max |
|----------|----------------------|--------|-----|
| single, sequential | 1,381.2 / 1,433.2 / 1,457.2 | 1,433.2 | 1,457.2 |
| 4 concurrent (sort) | 1,600.8 / 1,620.4 / 1,635.3 / 1,900.7 | 1,627.9 | 1,900.7 |
| 8 concurrent (sort) | 1,377.0 / 1,514.1 / 1,679.0 / 1,766.9 / 2,637.9 / 2,906.9 / 2,932.4 / 2,936.6 | 2,202.4 | **2,936.6** |
| 4 concurrent (`sum(length)`) | 758.6–862.9 (12 samples) | 785.2 | 862.9 |

The single `sum(length)` at 663.7 ms rose to a 785.2 ms median with 4 concurrent sessions (+18%); the sort query under 8 concurrent sessions reached 1.54x the single median and 2.05x in the tail, with 2,976.0 ms wall clock for all eight. **If your benchmark runs next to an ETL job, you are measuring the ETL plus your query, not your query.** On a 6-core box the inflation was not 10x, but 1.5–2x is enough to flip a "20% improvement" claim.

---

## 8. Trap 4: reading EXPLAIN Cost as time (same cost, 2.6x time)

Four queries on `bench_big`, with EXPLAIN and 7 timed runs each:

| Query | EXPLAIN Access Path | Cost | Median | Min / Max |
|-------|---------------------|------|--------|-----------|
| `count(*)` | GROUPBY NOTHING → STORAGE ACCESS | **3** | 6.3 ms | 6.1 / 6.5 |
| `sum(id)` | GROUPBY NOTHING → STORAGE ACCESS | **3K** | 11.0 ms | 10.9 / 19.6 |
| `count(payload)` | GROUPBY NOTHING → STORAGE ACCESS (Materialize payload) | **82K** | 255.8 ms | 246.2 / 1,791.6 |
| `sum(length(payload))` | same plus ExprEval `length(...)` | **82K** | 663.7 ms | 648.8 / 886.7 |

`count(payload)` and `sum(length(payload))` share the same access path `[Cost: 82K, Rows: 1]` and the same STORAGE ACCESS `[Cost: 76K, Rows: 1M]`, yet they measured 255.8 ms and 663.7 ms. Conversely `sum(id)` at Cost 3K runs in 11.0 ms, nowhere near a linear "3K is 1/27 of 82K" ratio. **Cost exists to compare two plans for the same query under the same statistics, not to predict milliseconds.**

(Also note that `count(*)` showed `Rows: 1M (1 RLE)` and `sum(id)` reads one int column, which is why they need only 6.3 ms and 11.0 ms — another example of how the same table can differ by two orders of magnitude across columns.)

---

## 9. Trap 5: not recording data volume (and report the median)

The main table here: **1,000,000 rows, 256-character payload, `sum(length(payload)) = 256,000,000` chars, `used_bytes = 237,781,124`, 1 container**. Without these five numbers, the 255.8 ms result cannot be reproduced or compared by anyone else.

Move the same query to `bench_small` (1,000 rows, 256,000 chars), 10 runs:

```
6.2 / 4.4 / 4.4 / 4.4 / 4.2 / 4.4 / 5.8 / 4.4 / 4.5 / 5.6 ms
median 4.4   min 4.2   max 6.2
```

The identical query spreads 1.5x on its own, and 4.4 ms is smaller than a shell `select 1` (10–20 ms). **At that size, measurement is meaningless**; if you want to compare compression or projections, size the data so a single query runs longer than ~100 ms.

The statistic you pick also changes the story. With this five-run sample `[2,156.2, 505.3, 504.6, 504.2, 506.1]`:

| Statistic | Value | Difference from median |
|-----------|-------|------------------------|
| median | 505.3 ms | — |
| mean | 835.3 ms | +65% |
| mean (first 3 only) | 1,055.4 ms | +109% |
| min | 504.2 ms | −0.2% |

Include the first run in the mean and the result jumps 65%; take the mean of just three runs and it doubles. **Report the median, attach min/max and n, and list the first run separately when it matters.**

---

## 10. Cold vs warm cache — what this box can and cannot do

- **This is single-node Enterprise**: data sits on local disk; there is no EON depot to evict, and views like `v_monitor.disk_storage` are not per-table cache state.
- **Dropping the OS page cache needs root**: the current account gets `Permission denied` on `/opt/data/testdb/v_testdb_node0001_data`, and `/proc/sys/vm/drop_caches` was not an option; the database was not restarted either (it would affect other workloads). So this article contains no "first query after restart" cold-cache number.
- **What you can control is "which run after load"**: the 2,156.2 → 505.3 ms pattern above is "first query vs steady state after loading", it reproduces three times (first run 2,150–2,210 ms each time), and it is useful to readers.
- **If you truly need a cold-cache comparison**: on Enterprise it takes a maintenance window and a restart (or clearing the OS cache, which needs root); on EON you must also account for depot warming and communal reads, which affect a shared cluster. Both are "needs a window and approval" and neither was done here.

---

## 11. A copyable measurement skeleton (median of 5)

```python
# bench_skeleton.py — one warm-up discarded, then five runs, median and range
import statistics, time, vertica_python

conn = vertica_python.connect(host="127.0.0.1", port=5433, user="<user>",
                              database="testdb", password="<password>", tlsmode="disable")
cur = conn.cursor()
SQL = "SELECT sum(length(payload)) FROM article_lab_bench.bench_big"

def run():
    t0 = time.perf_counter()
    cur.execute(SQL); cur.fetchall()
    return round((time.perf_counter() - t0) * 1000, 1)

run()                                   # warm-up, not part of the sample
samples = [run() for _ in range(5)]
print("samples", samples)
print("median", statistics.median(samples), "min", min(samples), "max", max(samples))
```

Always report three more things with the numbers: `SHOW RESOURCE_POOL` (or `resource_pool_status.query_budget_kb`), `count(*)` and `sum(length(col))`, and how many queries were running concurrently. Without them, six months from now even you will not know under which conditions the number was taken.

---

## 12. Common mistakes and anti-patterns

1. **One run, then declaring an improvement**: the first run and the median differed 4.3x here. Any "30% better" claim needs a median of at least five warmed-up runs.
2. **Treating EXPLAIN Cost as milliseconds**: two queries at Cost 82K measured 255.8 vs 663.7 ms; Cost only compares plans for one query.
3. **Switching the session pool without recording it**: `SET SESSION RESOURCE_POOL` moved the same SQL from 1,410.1 ms to 7,329.7 ms; unrecorded, that gap gets misread as "the SQL got worse".
4. **Measuring one query in a concurrent environment**: with 8 concurrent sessions the sort median was 2,202.4 ms and the max 2,936.6 ms against 1,433.2 ms single. A benchmark must state whether anything else was running.
5. **Timing millisecond queries with shell `time`**: `select 1` was 10–20 ms in shell and 3.674–8.333 ms in vsql `\timing`; the small-table numbers (4.2–6.2 ms) are drowned in startup cost.
6. **Reporting only the mean**: the five-run mean is 835.3 ms against a 505.3 ms median (+65%); the first-three mean is 1,055.4 ms.

---

## 13. Risks and recommendations

**Doable now (read-only / low risk)**

* Before measuring, run `SHOW RESOURCE_POOL` and record `v_monitor.resource_pool_status` values: `memory_size_kb`, `planned_concurrency`, `query_budget_kb`.
* Fix the protocol: same node, same session, same pool, one warm-up discarded, 5–10 repeats, median + min/max + n.
* Audit afterwards through `v_monitor.query_requests.request_duration_ms` (client 2,210.5 vs server 2,209 ms here); it is a free way to check other people's numbers.
* Record data volume (row count, `sum(length(col))`, `projection_storage.used_bytes`, container count); do not compare queries that run under ~100 ms.
* For concurrency tests, send from separate connections and capture per-query times plus wall clock; never use "measured while ETL was running" as a baseline.

**Requires change (window / approval)**

* Creating or altering resource pools: a 512 MB pool removed 524,288 KB from general (drop it afterwards and confirm general is back at 25,591,509). Snapshot `resource_pool_status` before touching pools in production so you can roll back.
* True cold-cache tests: restart or clearing the OS page cache on Enterprise (root), or depot warming on EON; both affect others, so schedule a maintenance window.
* Cross-node or cross-version comparisons: this lab has one node and v25.4.0-0 only; align node count, concurrency, pool budget, and data volume before comparing.

---

## 14. References

* [Query Requests (v_monitor, Vertica 25.4)](https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-monitor-schema/query-requests/)
* [Resource Pool Status (v_monitor, Vertica 25.4)](https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-monitor-schema/resource-pool-status/)
* [SET SESSION RESOURCE POOL (Vertica 25.4)](https://docs.vertica.com/25.4.x/en/sql-reference/statements/set-statements/set-session-resource-pool/)
* [EXPLAIN (Vertica 25.4)](https://docs.vertica.com/25.4.x/en/sql-reference/statements/explain/)
* [Query plan information and structure (Vertica 25.4)](https://docs.vertica.com/25.4.x/en/admin/managing-queries/query-plans/query-plan-information-and-structure/)
* [Tuple Mover Operations (v_monitor, Vertica 25.4)](https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-monitor-schema/tuple-mover-operations/)
* [Query Profiles (v_monitor, Vertica 25.4)](https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-monitor-schema/query-profiles/)
* [vertica-python (GitHub)](https://github.com/vertica/vertica-python)
* [Query Memory Exhausted in Vertica: Work Area, maxquerymemorysize, and How to Read the Error (this site)]({{ '/en/2026/12/vertica-query-memory-limits/' | relative_url }})
