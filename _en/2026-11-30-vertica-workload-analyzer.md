---
layout: post_en
title: "Reading Vertica Workload Analyzer Output: Should You Take Its Advice?"
date: 2026-11-30 05:00:00 +0800
categories: vertica performance
tags: [vertica, workload-analyzer, analyze-workload, tuning, statistics, projection]
description: "One ANALYZE_WORKLOAD call over seven days and 11,327 queries took 4.42 seconds on Vertica 25.4.0-0 and returned 333 recommendations. But 248 of them were 'run database designer', and 161 of those tables were queried exactly once in the whole window. Following the statistics advice can even make estimates worse: on a 50,000-row table, analysing only the status column moved status='DONE' to an estimate of 50K (actual 2,496) and pushed an unanalysed amount predicate from 10K to 50K (actual 536)."
image: /assets/images/og/vertica-workload-analyzer-en.png
faq:
  - q: "How long does ANALYZE_WORKLOAD take?"
    a: "Measured here: 4.42 seconds for a seven-day window covering 11,327 queries, returning 333 recommendations. A scoped call against a single 300,000-row table took 1.79 seconds."
  - q: "Are all those 'run database designer' recommendations worth acting on?"
    a: "No. Of 248 such recommendations, 161 pointed at tables queried exactly once in the retention window and 207 at tables queried five times or fewer; only 13 tables were queried more than 500 times. Database Designer is a HIGH-cost operation, so designing a table used once is almost pure cost."
  - q: "Does following an ANALYZE_STATISTICS recommendation always improve the plan estimate?"
    a: "No. On a 50,000-row table with no statistics at all, every predicate was estimated at 10K. After analysing only the status column, status='DONE' was estimated at 50K against an actual 2,496 rows, and the unanalysed amount > 990 predicate also rose from 10K to 50K against an actual 536. Row count became valid while per-column selectivity was assumed to be 100%."
  - q: "Why does tuning_recommendations change every time I query it?"
    a: "Because the table only holds the result of the most recent ANALYZE_WORKLOAD call. In this test a full-database run produced 333 rows; one scoped call against a single test table immediately reduced the table to one row. Persist a snapshot yourself if you want history."
  - q: "Is the resource-pool recommendation backed by data?"
    a: "No. That row has an empty tuning_parameter and an empty tuning_command, says only 'create user-defined resource pool', costs LOW, and cites no queue or rejection counts. This database currently has zero user-defined pools and zero rows in v_monitor.resource_queues; the only general-pool memory rejections were five events on 2026-11-10, outside the seven-day window analysed here."
---

<!--more-->

## 1. The short version

Running `ANALYZE_WORKLOAD` is easy; interpreting it is not. It returns hundreds of recommendations that all look like "just do this", while the three categories inside differ completely in evidence, cost, and reliability. I ran it once against the local testdb, broke all 333 results apart, and then validated two of the categories with purpose-built test tables.

Four conclusions you can use immediately:

1. **It is fast, but it is not live monitoring.** For a seven-day window covering 11,327 queries, `ANALYZE_WORKLOAD('', '2026-11-23'::timestamptz)` took **4.42 seconds**. It reads history and current-state system tables such as `query_requests` and `projection_usage` — it does not tell you who is queuing right now.
2. **Most of the output is one recommendation type.** Of 333 rows, **248 were `run database designer on table ...`** (cost HIGH, no `tuning_command`, no timestamps), 82 were `analyze statistics on table column ...` (MEDIUM), and three were partition reorganise / partition expression / resource pool.
3. **Those 248 are mostly not worth doing.** Cross-checking against `v_monitor.projection_usage`: **161 tables were queried exactly once** in the window, 207 were queried five times or fewer, and only 13 were queried more than 500 times. Running Database Designer on a table used once is pure cost.
4. **Statistics advice needs verification; following it can hurt.** With no statistics at all, a 50,000-row table had every predicate estimated at 10K. After analysing only the `status` column as advised, `status='DONE'` was estimated at **50K** (actual 2,496), and the unanalysed `amount > 990` also moved from 10K to **50K** (actual 536) — because that column had no column statistics and its filter selectivity was assumed to be 100%.

There is also an operational trap: **`v_monitor.tuning_recommendations` only holds the result of the most recent call**. A full-database run produced 333 rows; one scoped call against a single test table left exactly one row. Treating it as a historical trend table produces completely wrong conclusions.

## 2. Environment and method

| Item | Value |
|---|---|
| Version | Vertica Analytic Database v25.4.0-0 (Community Edition) |
| Node | `v_testdb_node0001`, single node, 6 cores, 30.71 GiB |
| Analysis window | from `'2026-11-23 00:00:00'::timestamptz` to now |
| Queries in window | 11,327 (`v_monitor.query_requests`; the oldest actual row is 2026-11-24 05:04) |
| Test schema | `article_lab_wa` (300k-row and 50k-row tables, four projections, two small dimension tables) |
| Cleanup | `DROP SCHEMA ... CASCADE`; verified leftover tables = 0 and projections = 0 |

Version and data volume first:

```sql
=> SELECT version();
 Vertica Analytic Database v25.4.0-0

=> SELECT count(*) AS queries_in_window, min(start_timestamp) AS oldest,
          max(start_timestamp) AS newest
   FROM v_monitor.query_requests
   WHERE start_timestamp >= '2026-11-23 00:00:00+08';
 queries_in_window |            oldest             |            newest
-------------------+-------------------------------+-------------------------------
             11327 | 2026-11-24 05:04:35.193304+08 | 2026-11-30 05:07:44.286183+08
```

One assumption is easy to miss: **the analysis window can never exceed the Data Collector retention**. I asked for everything since 11-23, but the oldest row in `query_requests` is 11-24 05:04, so events from 11-23 simply do not exist. "Analyse last month" is impossible unless you have been exporting `query_requests`.

## 3. What it actually looks at: three categories, two data sources

The return value is just the current content of `v_monitor.tuning_recommendations`, which has seven columns:

| Column | Meaning |
|---|---|
| `tuning_parameter` | Object the advice applies to (table, column, or empty string) |
| `tuning_description` | Human-readable description |
| `tuning_command` | SQL you can copy (not always present, not always runnable) |
| `tuning_cost` | LOW / MEDIUM / HIGH — the cost of *executing the advice* |
| `observation_count` | How many times the condition was observed (meaningful only for event-driven advice) |
| `first_observation_time` / `last_observation_time` | Event times; both NULL for current-state scans |

In practice the rows fall into three buckets, and this split is more useful on call than the documentation's grouping:

| Category | Rows this run | Cost | Timestamps | Basis |
|---|---|---|---|---|
| Projection design (run database designer) | 248 | all HIGH | all NULL | Current-state scan: table has no Database Designer projection |
| Statistics (analyze statistics on table column) | 82 | all MEDIUM | present, 5,295 observations total | Historical events: queries filtered on a column without statistics |
| Other (partition reorganise, partition expression, resource pool) | 3 | MEDIUM / MEDIUM / LOW | all NULL | Mixed |

**The key point is that the 248 "main output" rows do not come from the workload at all.** They have no timestamps, `observation_count` is always 1, and they are regenerated on every call, because the check is "which tables currently lack a DDB projection" — unrelated to what ran in the last seven days. Only the 82 statistics rows are workload-driven.

![How to triage the three kinds of Workload Analyzer advice: projection, statistics, and partition or resource pool]({{ '/assets/images/workload-analyzer-triage.svg' | relative_url }}){: loading="lazy" }

## 4. Step by step: one run, 333 rows taken apart

### 4.1 Calling it, and timing it

The first argument is the scope; the second is either `since-time` (cast explicitly) or `save-data`. It is not "start time, end time":

```sql
=> SELECT ANALYZE_WORKLOAD('', '2026-11-23 00:00:00'::timestamptz);
```

Passing two untyped strings fails, which is the most common first-run syntax trap:

```
=> SELECT ANALYZE_WORKLOAD('2026-11-23 00:00:00','2026-11-30 00:00:00');
ERROR 3459:  Function analyze_workload(unknown, unknown) is not unique
HINT:  Could not choose a best candidate function. You may need to add explicit type casts
```

Wall-clock time measured from outside vsql:

```
ELAPSED 4.42 s
```

333 rows returned. Three runs on the same day gave 5.73, 4.43, and 4.42 seconds — a stable order of magnitude.

### 4.2 Classify before reading individual rows

The first move is not to read 333 rows one by one but to classify them:

```sql
=> SELECT CASE
            WHEN tuning_command ILIKE '%analyze_statistics%' THEN 'statistics'
            WHEN tuning_description ILIKE '%database designer%' THEN 'projection-design'
            ELSE 'other' END AS kind,
          count(*) AS n,
          sum(CASE WHEN first_observation_time IS NULL THEN 1 ELSE 0 END) AS no_timestamp,
          sum(observation_count) AS obs
   FROM v_monitor.tuning_recommendations
   GROUP BY 1 ORDER BY 2 DESC;
      kind         |  n  | no_timestamp | obs
-------------------+-----+--------------+------
 projection-design | 248 |          248 |  248
 statistics        |  82 |            0 | 5295
 other             |   3 |            3 |    3
```

Notice that **the 248 rows have a total observation count of 248** — one observation each — and every one lacks a timestamp. These are enumerated from current state, not observed from history.

The 82 statistics rows cluster on 39 tables with 5,295 observations in total. The top ones:

```sql
=> SELECT observation_count AS obs, tuning_parameter, tuning_cost AS cost
   FROM v_monitor.tuning_recommendations
   WHERE tuning_command ILIKE '%analyze_statistics%'
   ORDER BY observation_count DESC LIMIT 5;
 obs |                  tuning_parameter                  |  cost
-----+----------------------------------------------------+--------
 904 | lowi_vai.scheduler_leader.lock_name                | MEDIUM
 829 | lowi_rap.gcis_companyinfo_1.business_accounting_no | MEDIUM
 685 | neuftek.users.user_id                              | MEDIUM
 415 | lowi.lowi_report_press_release.user_id             | MEDIUM
 244 | lowi.lowi_report_press_release.report_uid          | MEDIUM
```

`observation_count` means "this column appeared in this many queries without statistics". 904 means the scheduler's lock table is queried constantly and its `lock_name` column has never been analysed — that kind of advice is usually safe to act on: low cost, clear benefit.

### 4.3 Statistics advice: verify before applying

The documentation says stale table statistics should trigger `ANALYZE_STATISTICS`. I followed that on a 300,000-row table, and the outcome was not a simple improvement.

**Before analysis** (no statistics at all):

```sql
=> EXPLAIN SELECT count(*) FROM article_lab_wa.wa_orders WHERE status='DONE';
 +-GROUPBY NOTHING [Cost: 666, Rows: 1 (NO STATISTICS)] (PATH ID: 1)
 | +---> STORAGE ACCESS for wa_orders [Cost: 665, Rows: 10K (NO STATISTICS)] (PATH ID: 2)
 | |      Filter: (wa_orders.status = 'DONE')
```

Every predicate is estimated at 10K. The actual counts:

| Predicate | Estimate before | Actual rows |
|---|---|---|
| `status='DONE'` | 10K | 14,991 |
| `amount > 990` | 10K | 3,079 |
| `id <= 100` | 10K | 100 |

**After analysis** (`SELECT analyze_statistics('article_lab_wa.wa_orders')`, 0.06 seconds for 300,000 rows):

| Predicate | Before | After | Actual | Error after |
|---|---|---|---|---|
| `status='DONE'` | 10K | **300K** | 14,991 | 20x over |
| `status='NEW'` | 10K | 277K | 285,009 | 3% |
| `amount > 990` | 10K | 5K | 3,079 | 1.6x over |
| `id <= 100` | 10K | 2K | 100 | 20x over |
| `id = 42` | 10K | 4 | 1 | 4x over |

`status` is a `varchar(10)` with two distinct values, yet its equality estimates landed at table-scale numbers (300K and 277K — together 577K, more than the table holds). I did not dig into the planner internals, but the result reproduced twice on this machine and again on a 50,000-row table (`status='DONE'` estimated 50K, actual 2,496). **The lesson is not that statistics are useless; it is that statistics are not a guarantee, and you must compare EXPLAIN against actual counts before trusting the new estimate.**

The "one column only" side effect is worse. On a fresh 50,000-row table with no statistics:

```
 | +---> STORAGE ACCESS for wa_nostats2 [Cost: 664, Rows: 10K (NO STATISTICS)]
```

After analysing only `status`, the never-analysed `amount` column:

```
 | +---> STORAGE ACCESS for wa_nostats2 [Cost: 51, Rows: 50K (ROW COUNT ONLY)]
```

The estimate moved from 10K to 50K against an actual 536. The table row count became valid, but with no column statistics the filter was assumed to pass every row. In other words: **partial statistics can mislead the optimiser more than no statistics at all.** Either analyse the whole table or know exactly what you are doing.

### 4.4 Projection advice: compute the amplification first

The first question for each of the 248 DDB recommendations is "is this table worth it". `projection_usage` answers it:

```sql
=> WITH recs AS (
     SELECT tuning_parameter::varchar(200) AS p
     FROM v_monitor.tuning_recommendations
     WHERE tuning_description ILIKE '%database designer%'
   ), use AS (
     SELECT lower((anchor_table_schema||'.'||anchor_table_name)::varchar(200)) AS t,
            count(DISTINCT request_id) AS reqs
     FROM v_monitor.projection_usage GROUP BY 1
   )
   SELECT count(*) AS ddb_tables,
          sum(CASE WHEN u.reqs = 1 THEN 1 ELSE 0 END) AS used_once,
          sum(CASE WHEN u.reqs <= 5 THEN 1 ELSE 0 END) AS used_le5,
          sum(CASE WHEN u.reqs > 500 THEN 1 ELSE 0 END) AS used_gt500
   FROM recs r LEFT JOIN use u ON lower(r.p) = u.t;
 ddb_tables | used_once | used_le5 | used_gt500
------------+-----------+----------+------------
        248 |       161 |      207 |         13
```

Of 248 tables, 161 (65%) were queried once in the window and 207 (83%) five times or fewer. Many are ETL landing tables, backup schemas (`zz_backup_20261110` alone accounts for 25), or one-off validation tables. Running Database Designer is HIGH cost with near-zero return for those.

The second question is what extra projections cost. On the same 300,000 rows I compared one table with only its super projection against one with four projections (super plus three sorted by `status`, `amount`, and `created_at`):

```sql
=> SELECT anchor_table_name, count(*) AS projections, sum(used_bytes) AS used_bytes
   FROM v_monitor.projection_storage
   WHERE anchor_table_schema='article_lab_wa'
     AND anchor_table_name IN ('wa_proj1','wa_proj4')
   GROUP BY 1 ORDER BY 1;
 anchor_table_name | projections | used_bytes
-------------------+-------------+------------
 wa_proj1          |           1 |    2998898
 wa_proj4          |           4 |   11150814
```

| Metric | 1 projection | 4 projections | Delta |
|---|---|---|---|
| Storage | 2,998,898 bytes | 11,150,814 bytes | **3.72x** |
| COPY 300k rows | 313.6 ms | 379.6 ms | **+21%** |
| `GROUP BY status` | 17.2 ms | 11.2 ms | -35% |
| `ORDER BY amount DESC LIMIT 10` | 5.1 ms | 5.2 ms | no change |

The `GROUP BY` improved because the optimiser chose `wa_proj4_p_status` and used `GROUPBY PIPELINED`:

```
 +-GROUPBY PIPELINED [Cost: 1K, Rows: 2] (PATH ID: 1)
 | +---> STORAGE ACCESS for wa_proj4 [Cost: 873, Rows: 300K] (PATH ID: 2)
 | |      Projection: article_lab_wa.wa_proj4_p_status
```

But `ORDER BY amount DESC LIMIT 10` still chose the super projection with `SORT [TOPK]`, so the ordering projection I built specifically for `amount` was never used. **This is why you compute before you build**: you paid 3.72x storage and 21% more load time, and got one query 35% faster while another did not change at all.

One more thing that trips people up: all four projections show `is_super_projection = t` in `v_catalog.projections`. Any projection containing every table column counts as a super projection, so "adding a sort projection" is really "adding another super".

### 4.5 Partition and resource-pool advice: no numbers behind them

The other three rows look like this:

```sql
=> SELECT tuning_parameter, tuning_description, tuning_command, tuning_cost
   FROM v_monitor.tuning_recommendations
   WHERE tuning_description NOT ILIKE '%database designer%'
     AND tuning_command NOT ILIKE '%analyze_statistics%';
 tuning_parameter |              tuning_description               |                                tuning_command                                | tuning_cost
------------------+---------------------------------------------+------------------------------------------------------------------------------+-------------
 lowi.lowidoc     | reorganize data in partitioned table lowi.lowidoc | ALTER TABLE lowi.lowidoc REORGANIZE                                      | MEDIUM
                  | create user-defined resource pool            |                                                                              | LOW
 lowi.lowidoc     | alter partition expression on table lowi.lowidoc  | alter table lowi.lowidoc partition by <new_partition_expression> reorganize | MEDIUM
```

Three problems:

1. **`tuning_command` is a template, not runnable SQL.** `<new_partition_expression>` is a placeholder; pasting it produces a syntax error.
2. **There is no blast radius.** `ALTER TABLE lowi.lowidoc REORGANIZE` rewrites the whole table. Checking `v_monitor.partitions`: the table has **5,977 partitions, 6,635 ROS containers and 29,049,224 rows**; 5,341 partitions have exactly one ROS, 634 have two, one has three, and one has 23. The 636 problematic partitions do not justify rewriting everything.
3. **The resource-pool row has no parameters at all.** `tuning_parameter` and `tuning_command` are empty and it cites no queue depth or rejection counts. The current state is nine built-in pools, zero user-defined pools, `general` at 25,598,185 KB with `planned_concurrency` 4, and zero rows in `v_monitor.resource_queues`; the only general-pool memory rejections were five events on 2026-11-10 (`Request exceeded high limit`), outside this seven-day window.

## 5. Cost and behaviour analysis

### 5.1 Each call overwrites the previous result

This is the easiest behaviour to misread. Run the full database (333 rows), then run a scoped call against one test table:

```sql
=> SELECT ANALYZE_WORKLOAD('article_lab_wa.wa_orders');
 observation_count | tuning_parameter         | tuning_description
-------------------+--------------------------+--------------------------------------------------------
                 1 | article_lab_wa.wa_orders | run database designer on table article_lab_wa.wa_orders

=> SELECT count(*) FROM v_monitor.tuning_recommendations;
 1
```

333 rows became 1, in 1.79 seconds. That matches the documentation ("returns results from the last ANALYZE_WORKLOAD call"), but operationally it means **anyone — or any scheduled job — running a scoped analysis wipes the full-database list you were just reading**. Persist it yourself:

```sql
=> CREATE TABLE ops.wa_snapshot AS SELECT * FROM v_monitor.tuning_recommendations;
```

### 5.2 Behaviour when since-time is omitted

The documentation says omitting the second argument returns recommendations "since the last time you called the function". Measured:

| Call | Rows | Time | Content |
|---|---|---|---|
| `ANALYZE_WORKLOAD('', '2026-11-23'::timestamptz)` | 333 | 4.42 s | 248 DDB + 82 statistics + 3 other |
| immediately `ANALYZE_WORKLOAD('')` | 251 | 3.88 s | 248 DDB + 3 other, **0 statistics** |
| `ANALYZE_WORKLOAD('', true)` (save data) | 251 | 3.88 s | same, and records the baseline |
| `ANALYZE_WORKLOAD('')` again after saving | 251 | 3.86 s | 248 DDB + 3 other, **0 statistics** |

"Since last call" applies only to event-driven advice: statistics rows drop from 82 to zero. The 248 DDB rows come back every time because they are a current-state scan, not events. So omitting since-time does **not** narrow the output to "only new things"; it zeroes the event-driven part and re-lists the rest.

### 5.3 How to use the cost column

`tuning_cost` reflects only the cost of *executing* the advice, not its value to you:

- **LOW**: settings changes, creating a pool — can be done any time. Only one row this run.
- **MEDIUM**: `ANALYZE_STATISTICS`, `REORGANIZE`. Analysing 300,000 rows took 0.06 seconds here, but reorganising 29 million rows is a different matter.
- **HIGH**: Database Designer — all 248 rows this run.

In other words, **the cost column cannot be used to prioritise**. 161 of the 248 HIGH-cost items should not be done at all, and the single LOW-cost resource-pool item has no data behind it.

## 6. Common mistakes and anti-patterns

1. **Treating `tuning_recommendations` as a history table.** It is overwritten on every call; 333 rows became 1 after one scoped call. Build your own snapshot if you want trends.
2. **Treating the 248 DDB rows as a to-do list.** 161 of those tables were queried once in the window. Running DDB on them costs HIGH effort plus 3.72x storage for one query that might get 35% faster.
3. **Analysing one column and assuming statistics are complete.** After analysing only `status` on a 50,000-row table, `status='DONE'` was estimated at 50K (actual 2,496) and the unanalysed `amount > 990` moved from 10K to 50K (actual 536). Partial statistics make the row count valid while column selectivity stays wrong — often worse than no statistics.
4. **Pasting `tuning_command` verbatim.** The partition command contains `<new_partition_expression>`, and the DDB rows have no command at all. Only the statistics commands are directly runnable.
5. **Expecting it to say who is queuing right now.** It reads history and current-state snapshots, not live load. Use `v_monitor.resource_queues` and `resource_rejections` for that.

## 7. Risks and recommendations

### Safe now (read-only, low risk)

1. Run a full-database analysis, then **immediately snapshot `tuning_recommendations` into your own table** before reading anything.
2. Use `projection_usage` to count queries per recommended table and drop the "queried once" group.
3. For statistics advice, capture the current estimate and actual row count with `EXPLAIN` first, then analyse, then `EXPLAIN` again and compare.
4. For partition advice, check `v_monitor.partitions` to count ROS containers per partition and reorganise only the partitions that need it.
5. For resource-pool advice, check `v_monitor.resource_rejections` and `resource_queues` first — "there are no user pools" is a fact, not evidence of contention.

### Requires change control

1. `ANALYZE_STATISTICS`: MEDIUM. 0.06 seconds for 300,000 rows, but schedule large tables off-peak.
2. Database Designer: HIGH. Estimate storage amplification (3.72x here) and load-time increase (+21%) before choosing which tables to design.
3. `ALTER TABLE ... REORGANIZE`: MEDIUM, but it rewrites whole partitions; prefer `REORGANIZE PARTITION` to limit scope.
4. Creating resource pools: LOW, but it is a global setting — pair it with explicit `GRANT USAGE` and monitoring rather than creating a pool just to silence one recommendation.

## 8. References

- [ANALYZE_WORKLOAD (Vertica 25.4.x SQL Reference)](https://docs.vertica.com/25.4.x/en/sql-reference/functions/performance-analysis-functions/workload-management-functions/analyze-workload/)
- [Getting tuning recommendations (Vertica 25.4.x)](https://docs.vertica.com/25.4.x/en/admin/analyzing-workloads/getting-tuning-recommendations/)
- [Workload analyzer recommendations (Vertica 25.4.x)](https://docs.vertica.com/25.4.x/en/admin/analyzing-workloads/workload-analyzer-recommendations/)
