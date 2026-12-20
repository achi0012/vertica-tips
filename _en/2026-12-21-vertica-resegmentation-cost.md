---
layout: post_en
title: "Resegmentation in Practice: What Changing Segmentation Actually Costs"
date: 2026-12-21 05:00:00 +0800
categories: vertica performance
tags: [vertica, resegmentation, segmentation, projection, rebuild, cost]
description: "Vertica 25.4 has no in-place way to change segmentation: ALTER PROJECTION ... SEGMENTED BY fails with ERROR 4856, so you rebuild. In a lab on testdb, 500,000 rows cost 594.7 ms via a new projection plus REFRESH and 367.3 ms via a new table plus INSERT SELECT; 2,000,000 rows cost 1,982.0 ms and 2,111.8 ms, and the new projection is 21.8% to 24.6% larger. Two tails bite: without ANALYZE_STATISTICS the optimizer keeps the old projection (Cost 2K, Rows 500K), and the old projection refuses to drop until MAKE_AHM_NOW() moves the AHM from 2736018 to 2736086 (ERROR 4470)."
image: /assets/images/og/vertica-resegmentation-cost-en.png
faq:
  - q: "Can ALTER PROJECTION change segmentation directly in Vertica?"
    a: "No. On 25.4, ALTER PROJECTION only accepts RENAME TO, ON PARTITION RANGE and ENABLE/DISABLE. Running ALTER PROJECTION article_lab_reseg.events_super SEGMENTED BY hash(id) ALL NODES returns ERROR 4856: Syntax error at or near \"SEGMENTED\" at character 49. You must create a new projection and swap it in, or build a new table and rename."
  - q: "How long does rebuilding a two-million-row projection take?"
    a: "1,975.7 ms on this single node with REFRESH (method scratch); 100,000 rows took 167.9 ms and 500,000 rows 588.2 ms, roughly 0.6 to 1.01 million rows per second and close to linear. Both copies coexist during the rebuild: the old projection is 26,311,734 bytes, the new one 32,772,543 bytes (+24.6%)."
  - q: "Why does the optimizer still pick the old projection after the rebuild?"
    a: "Because statistics are empty. With has_statistics = f on both projections, EXPLAIN for a ts range query chose the old events_super at Cost 2K and Rows 500K (ROW COUNT ONLY). After ANALYZE_STATISTICS set has_statistics = t on both, the same query chose the new events_p2 at Cost 263 and Rows 5K. The new-table path is worse: EXPLAIN marks it (NO STATISTICS)."
  - q: "Why can't the old projection be dropped?"
    a: "It returns ERROR 4470: Projection cannot be dropped because history after AHM would be lost, with DETAIL Current AHM epoch = 2736018 and a HINT to call make_ahm_now(). SELECT MAKE_AHM_NOW() took 17.8 ms and moved the AHM to 2736086; DROP PROJECTION then took 34.1 ms. The cost is that AT EPOCH and AT TIME history before that point is gone."
  - q: "Do reads and writes block while the projection rebuilds?"
    a: "No. During a 2,671.3 ms REFRESH of 2,000,000 rows, a second connection ran 23 count(*) queries: median 15.9 ms, max 261.1 ms. During a separate 1,485.8 ms rebuild, 18 single-row INSERT plus COMMIT statements all succeeded at median 15.5 ms and max 23.4 ms, and afterwards all four projections reported is_up_to_date = t."
---
<!--more-->

---

## 1. The short answer

"Change this table's segmentation from A to B" is not one ALTER in Vertica 25.4; it is a full rebuild: create a new projection (or a new table), rewrite 100% of the rows, refresh statistics, swap names, and only then deal with the old copy. Every step has a cost, and several have a trap.

In a self-built `article_lab_reseg` schema on testdb (v25.4.0-0, single node), I walked both paths end to end at 100,000, 500,000 and 2,000,000 rows. Key results (measured 2026-12-21, Asia/Taipei):

| Question | What the lab measured |
|----------|-----------------------|
| Can `ALTER PROJECTION` change segmentation? | **No.** `ERROR 4856: Syntax error at or near "SEGMENTED" at character 49` |
| Path A (new projection + `REFRESH`), 500,000 rows | `CREATE PROJECTION` 6.5 ms + `REFRESH` 588.2 ms = 594.7 ms |
| Path B (new table + `INSERT SELECT`), 500,000 rows | 6.4 + 33.1 + 326.6 + 1.2 ms = 367.3 ms |
| 2,000,000 rows | A: 1,982.0 ms; B: 2,111.8 ms |
| Extra space during the rebuild | 500k: 6,569,815 -> 8,001,995 bytes (**+21.8%**); 2M: 26,311,734 -> 32,772,543 bytes (**+24.6%**) |
| Is the new projection used as soon as it exists? | **No.** `is_up_to_date=f`, `used_bytes=0`; it needs `REFRESH`, and without statistics the optimizer stays on the old one |
| What statistics change | Same ts-range query: Cost 2K / Rows 500K -> **Cost 263 / Rows 5K**, projection switches from `events_super` to `events_p2` |
| How to drop the old projection | `MAKE_AHM_NOW()` first (AHM 2736018 -> 2736086, 17.8 ms), otherwise `ERROR 4470` |
| Can you read and write during the rebuild? | Yes. Over a 2,671.3 ms rebuild, 23 queries had a 15.9 ms median; in another round, 18 writes had a 15.5 ms median |

In one line: **segmentation belongs to the projection, not the table; changing it rewrites the data, and the tail is longer than you expect.**

![Two rebuild paths for changing segmentation: path A, new projection plus REFRESH, 594.7 ms; path B, new table plus INSERT SELECT, 367.3 ms (500,000 rows measured)]({{ '/assets/images/reseg-two-paths.svg' | relative_url }}){: loading="lazy" }

---

## 2. Lab environment

| Item | Value |
|------|-------|
| Database | `testdb`, Vertica Analytic Database **v25.4.0-0**, Community Edition |
| Node | Single node `v_testdb_node0001` (`node_state = UP`, `is_primary = t`) |
| Shards | `v_catalog.shards` returned **0 rows** (a single node has no shards) |
| Storage | `v_monitor.disk_storage` (`DATA,TEMP`) at start: 700,620 MB used / 199,619 MB free |
| Lab schema | `article_lab_reseg` (self-built; 3 tables, up to 9 projections, 163,572,933 bytes total; dropped with `DROP SCHEMA article_lab_reseg CASCADE` before finishing) |
| Data | `events` (500,000 rows), `events_s` (100,000 rows), `events_big` (2,000,000 rows), same columns: `id, user_id, event_type, amount, payload varchar(120), ts` |

The single-node boundary matters, so state it up front: both projections report `segment_range = implicit range: v_testdb_node0001[100.0%]` and `verified_fault_tolerance = 0`. `SEGMENTED BY hash(user_id) ALL NODES` changed only the catalog definition; every row still landed on the same node and the same segment. **Cross-node data movement, network cost and buddy-projection rebuilds were not measured here**, and are flagged as such below.

---

## 3. How it works: segmentation lives on the projection

### 3.1 Where it is defined and who can change it

Segmentation is defined in the `SEGMENTED BY` clause of `CREATE PROJECTION` (the docs call hash segmentation the preferred approach for large projections). When a table does not specify it, Vertica hashes every column:

```
=> SELECT projection_name, segment_expression FROM v_catalog.projections
   WHERE projection_schema = 'article_lab_reseg';
 projection_name |                                segment_expression
-----------------+-----------------------------------------------------------------------------------------------
 events_super    | hash(events.id, events.user_id, events.event_type, events.amount, events.ts, events.payload)
```

On 25.4, `ALTER PROJECTION` offers three actions: `RENAME TO new-name`, `ON PARTITION RANGE BETWEEN ...`, and `ENABLE | DISABLE`. There is no segmentation branch. The lab hit the wall immediately:

```
=> ALTER PROJECTION article_lab_reseg.events_super SEGMENTED BY hash(id) ALL NODES;
ERROR 4856:  Syntax error at or near "SEGMENTED" at character 49
LINE 1: ALTER PROJECTION article_lab_reseg.events_super SEGMENTED BY...
                                                        ^
```

So resegmentation on 25.4 takes one of two forms; the official *Rebuilding tables* page describes the second.

### 3.2 The two paths

| | Path A: rebuild the projection | Path B: rebuild the table |
|---|---|---|
| Steps | `CREATE PROJECTION` (new segmentation) -> `REFRESH` -> rename swap -> `DROP PROJECTION` old | `CREATE TABLE` new -> `CREATE PROJECTION` -> `INSERT SELECT` -> `ALTER TABLE ... RENAME` -> `DROP TABLE ... CASCADE` |
| Table OID, grants, foreign keys, dependent views | **Unchanged** (same table) | **All have to be re-pointed** (new OID) |
| Statistics | Travel with the projection, but the new one starts empty | New table has none; EXPLAIN says `(NO STATISTICS)` |
| Dropping the old copy | `DROP PROJECTION` runs into the AHM (section 4.4) | `DROP TABLE ... CASCADE` runs into dependencies (section 4.5) |
| Good for | Changing segmentation or sort order only | Also changing column types, encodings, or a messy table |

### 3.3 Five hidden costs

1. **Every row is rewritten.** There is no incremental option; the `Refresh Method` column literally reports `scratch`.
2. **Both copies coexist** during the rebuild, about 1.22x to 1.25x the space (section 5).
3. **Statistics do not appear by themselves.** Both the new projection (path A) and the new table (path B) need another `ANALYZE_STATISTICS`.
4. **The old copy cannot be dropped right away.** AHM blocks `DROP PROJECTION`; projection dependencies force `CASCADE` on `DROP TABLE`.
5. **On a cluster there are buddies.** The docs state that with K-Safe > 0 every segment needs a buddy projection, so the buddies get rebuilt too (not measured here: single node, K-Safe 0).

---

## 4. Step by step

### 4.1 Baseline: a 500,000-row table

```
=> CREATE TABLE article_lab_reseg.events (
     id int NOT NULL, user_id int NOT NULL, event_type int NOT NULL,
     amount numeric(12,2) NOT NULL, payload varchar(120) NOT NULL, ts timestamp NOT NULL);
CREATE TABLE
=> INSERT INTO article_lab_reseg.events SELECT ...;   -- 500,000 rows
 OUTPUT
--------
 500000
```

The auto-created `events_super` has `hash(6 columns)`, one ROS, 500,000 rows, `used_bytes = 6,569,815`, `has_statistics = f`.

### 4.2 Path A: `CREATE PROJECTION` does not move data

```
=> CREATE PROJECTION article_lab_reseg.events_p2 AS
   SELECT id, user_id, event_type, amount, payload, ts
   FROM article_lab_reseg.events
   ORDER BY ts, id
   SEGMENTED BY hash(user_id) ALL NODES;
WARNING 4468:  Projection <article_lab_reseg.events_p2> is not available for query processing.
               Execute the select start_refresh() function to copy data into this projection.
CREATE PROJECTION
Time: First fetch (0 rows): 6.455 ms
```

Right after creation: `is_up_to_date = f`, `used_bytes = 0`, `row_count = 0`. **The definition exists; the data does not.** Two ways to fill it:

```
=> SELECT REFRESH('article_lab_reseg.events');
 Refresh completed with the following outcomes:
Projection Name: [Anchor Table] [Status] [Refresh Method] [Error Count] [Duration (sec)]
"article_lab_reseg"."events_p2": [events] [refreshed] [scratch] [0] [0]
Time: First fetch (1 row): 588.228 ms
```

* `REFRESH('table')` is synchronous, only processes projections with `is_up_to_date = f`, and took **588.2 ms**. The `Duration (sec)` column is whole seconds (it prints 0), so measure wall clock.
* `SELECT start_refresh()` is asynchronous: it returns `Starting refresh background process.` in 1.1 ms, the projection is still `f` right after, and turns `t` a moment later.
* Afterwards `used_bytes` is **8,001,995** for 500,000 rows while the old `events_super` still holds 6,569,815. Both copies exist.

### 4.3 Without statistics the optimizer does not switch

This is the step people miss. The new projection exists and holds data, yet EXPLAIN still picks the old one:

```
=> EXPLAIN SELECT id, user_id, amount FROM article_lab_reseg.events
   WHERE ts >= '2026-01-01 12:00:00' AND ts < '2026-01-01 12:10:00';
 Access Path:
 +-STORAGE ACCESS for events [Cost: 2K, Rows: 500K (ROW COUNT ONLY)] (PATH ID: 1)
 |  Projection: article_lab_reseg.events_super
 |  Materialize: events.id, events.user_id, events.amount
```

Both projections report `has_statistics = f`, so the optimizer cannot price the benefit of `ORDER BY ts, id` and falls back to a whole-table estimate. Run statistics once:

```
=> SELECT ANALYZE_STATISTICS('article_lab_reseg.events');
 ANALYZE_STATISTICS
--------------------
                  0
=> SELECT projection_name, has_statistics FROM v_catalog.projections WHERE projection_schema='article_lab_reseg';
 events_super | t
 events_p2    | t
=> EXPLAIN SELECT id, user_id, amount FROM article_lab_reseg.events
   WHERE ts >= '2026-01-01 12:00:00' AND ts < '2026-01-01 12:10:00';
 Access Path:
 +-STORAGE ACCESS for events [Cost: 263, Rows: 5K] (PATH ID: 1)
 |  Projection: article_lab_reseg.events_p2
```

Cost drops from 2K to **263**, Rows from 500K to **5K**, and the projection becomes `events_p2`. Conversely, `WHERE user_id = 42` still chose `events_super` after statistics (Cost 3K / Rows 3K): a single node has no "scan one segment" benefit, so the segmentation key does not win there. That is another reminder that this lab cannot measure what segmentation is really worth.

### 4.4 Name swap, and the AHM blocking DROP

To take back the name `events_super`, the old one has to move first. Renaming straight over it collides:

```
=> ALTER PROJECTION article_lab_reseg.events_p2 RENAME TO events_super;
ROLLBACK 4564:  Relation "events_super" already exists
```

The right order is two metadata-only steps:

```
=> ALTER PROJECTION article_lab_reseg.events_super RENAME TO events_old;   -- 7.883 ms
=> ALTER PROJECTION article_lab_reseg.events_p2    RENAME TO events_super; -- 2.979 ms
```

After the swap, `is_super_projection` and `has_statistics` follow the projection (still `t` on both), and EXPLAIN confirms the new one is used. Dropping the old one is refused:

```
=> DROP PROJECTION article_lab_reseg.events_old;
ROLLBACK 4470:  Projection cannot be dropped because history after AHM would be lost
DETAIL:  Current AHM epoch = 2736018
HINT:  Use make_ahm_now() to move the AHM epoch to the present.
```

The old projection still holds historical versions after the AHM; dropping it would lose what `AT EPOCH` and `AT TIME` can still read. Following the hint:

```
=> SELECT MAKE_AHM_NOW();
           MAKE_AHM_NOW
----------------------------------
 AHM set (New AHM Epoch: 2736086)
Time: 17.807 ms
=> DROP PROJECTION article_lab_reseg.events_old;
DROP PROJECTION
Time: 34.083 ms
```

`used_bytes` now shows only the new projection's 8,001,995. **`MAKE_AHM_NOW()` is a global action**: it moves the whole database's AHM, not just this table, and invalidates historical queries before that point. Treat it as a maintenance-window step, not a casual one.

### 4.5 Path B: new table plus `INSERT SELECT`

Same 500,000 rows, other road:

```
=> CREATE TABLE article_lab_reseg.events_b ( ... same column definitions ... );   -- 6.354 ms
=> CREATE PROJECTION article_lab_reseg.events_b_super AS SELECT ...
   FROM article_lab_reseg.events_b ORDER BY ts, id SEGMENTED BY hash(user_id) ALL NODES;  -- 33.099 ms
=> INSERT INTO article_lab_reseg.events_b SELECT * FROM article_lab_reseg.events;         -- 326.578 ms
 OUTPUT: 500000
=> COMMIT;                                                                        -- 1.209 ms
```

Total **367.3 ms**, faster than path A's 594.7 ms. The new projection reports `used_bytes = 7,998,715`. Then the swap:

```
=> ALTER TABLE article_lab_reseg.events   RENAME TO events_a;   -- 5.882 ms
=> ALTER TABLE article_lab_reseg.events_b RENAME TO events;     -- 4.295 ms
=> SELECT projection_name, anchor_table_name FROM v_catalog.projections WHERE projection_schema='article_lab_reseg';
 events_a_super | events_a
 events_super   | events
```

Renaming the table **renames its projections too** (`events_b_super` -> `events_super`). Statistics do not come along:

```
 Access Path:
 +-STORAGE ACCESS for events [Cost: 2K, Rows: 10K (NO STATISTICS)] (PATH ID: 1)
 |  Projection: article_lab_reseg.events_super
```

Dropping the old table then hits a dependency:

```
=> DROP TABLE article_lab_reseg.events_a;
ROLLBACK 3128:  DROP failed due to dependencies
DETAIL:  Cannot drop Table events_a because other objects depend on it
HINT:  Use DROP ... CASCADE to drop the dependent objects too
=> DROP TABLE article_lab_reseg.events_a CASCADE;   -- 48.478 ms
```

### 4.6 Data volume versus rebuild time

Three tables, same `REFRESH` path:

| Rows | `REFRESH` time | Old projection bytes | New projection bytes | Size change |
|------|----------------|----------------------|----------------------|-------------|
| 100,000 | 167.9 ms | 1,312,147 | 1,402,016 | +6.8% |
| 500,000 | 588.2 ms | 6,569,815 | 8,001,995 | +21.8% |
| 2,000,000 | 1,975.7 ms | 26,311,734 | 32,772,543 | +24.6% |

Path B at 2,000,000 rows: `CREATE TABLE` 4.7 ms + `CREATE PROJECTION` 40.0 ms + `INSERT SELECT` 2,011.3 ms + `COMMIT` 55.8 ms = **2,111.8 ms**, slightly slower than path A's 1,982.0 ms. Below 500k path B wins (367.3 vs 594.7 ms); at scale they converge at roughly **0.6 to 1.01 million rows per second**.

The new projection is 21.8% to 24.6% larger, and that is not a fault: the old sort key followed the SELECT list (`id, user_id, event_type, amount, payload, ts`), the new one is `ts, id`, and compression follows the sort order. **Budget for the new copy being about a fifth larger** instead of investigating it as an incident afterwards.

### 4.7 Reads and writes keep working during the rebuild

Two connections against the 2,000,000-row `events_big`:

| Scenario | Rebuild wall time | Other connection | Samples | Median | Max |
|----------|-------------------|------------------|---------|--------|-----|
| `SELECT count(*)` loop while rebuilding `events_big_p3` | 2,671.3 ms | every 0.1 s | 23 | 15.9 ms | 261.1 ms |
| single-row `INSERT` + `COMMIT` loop while rebuilding `events_big_p4` | 1,485.8 ms | every 0.1 s | 18 | 15.5 ms | 23.4 ms |

Every write succeeded; `count(*)` afterwards was 2,000,018, and all four projections (`events_big_super`, `p2`, `p3`, `p4`) reported `is_up_to_date = t`. **INSERT writes to every projection of the table**, so the new projection does not fall behind again once the rebuild finishes. Reads were not blocked, but the 261.1 ms maximum is over ten times the baseline, so the rebuild still competes for CPU and IO. **Do it off-peak.**

---

## 5. Cost analysis

**Time.** At 2,000,000 rows in 1.98 s, throughput is about 1.01 million rows per second on one node. Linear extrapolation: 100 million rows about 99 seconds, 1 billion rows about 16.5 minutes. That is **extrapolation** and covers local CPU/IO only, not cross-node network, buddy rebuilds, or write amplification.

**Space.** Both copies coexist, so budget about 1.22x to 1.25x the original size. For 2,000,000 rows: old 26,311,734 bytes, new 32,772,543 bytes, total 59,084,277 bytes. The real gate is "free disk >= new projection size", not a percentage.

**Measure in the right place.** Across the whole session, `v_monitor.disk_storage` used moved only from 700,620 MB to 700,668 MB (+48 MB); a 6.5 MB or 32.8 MB change disappears into filesystem granularity. To audit rebuild space, read `v_monitor.projection_storage.used_bytes`.

**What was not measured (cluster).** Redistribution moves all the data (32.77 MB compressed here) over the internal network, and K-Safe > 0 adds buddy copies, i.e. the same data written more than once. The 1 million rows/s from one node is a **floor**, not a cluster estimate.

---

## 6. Common errors and anti-patterns

| Symptom | Real cause | Fix |
|---------|-----------|-----|
| `ERROR 4856: Syntax error at or near "SEGMENTED"` | `ALTER PROJECTION` has no segmentation branch | Use one of the two paths in 3.2 |
| `WARNING 4468 ... not available for query processing`, `is_up_to_date = f` | `CREATE PROJECTION` creates the definition only | `REFRESH('table')` (sync) or `start_refresh()` (background) |
| EXPLAIN still picks the old projection after the rebuild | Statistics are empty (`has_statistics = f`) | `ANALYZE_STATISTICS('schema.table')` |
| `ROLLBACK 4564: Relation "events_super" already exists` | The target name is taken | Rename the old one out of the way first |
| `ROLLBACK 4470: ... history after AHM would be lost` | The old projection holds history past the AHM | `MAKE_AHM_NOW()` (global action, needs a window) |
| `ROLLBACK 3128: DROP failed due to dependencies` | Projections still hang off the renamed table | `DROP TABLE ... CASCADE` |
| Capacity up by a fifth after the rebuild | Sort key changed, compression changed | Budget for it up front; do not treat it as a fault |

Anti-patterns: reading the `Duration (sec)` column of `REFRESH` as milliseconds (it is whole seconds); using `disk_storage` as evidence of rebuild space; running `MAKE_AHM_NOW()` at peak; expecting segmentation to pay off immediately on a single node, where there is no segment pruning.

---

## 7. Risks and recommendations

**Safe now (read-only or low risk)**

* Check `segment_expression`, `is_up_to_date` and `has_statistics` in `v_catalog.projections` to know the current state.
* Build the new projection and `REFRESH` it, then compare `EXPLAIN` and `projection_storage.used_bytes` while leaving the old one untouched. This part rolls back trivially (drop the new projection).
* Measure the real rebuild time and space before deciding on a window.

**Needs a change window or approval**

* `MAKE_AHM_NOW()`: global, invalidates historical queries, must be announced.
* `DROP PROJECTION` / `DROP TABLE ... CASCADE`: only after the new projection has statistics, EXPLAIN has switched, and application queries look right.
* Resegmentation on a cluster: confirm K-Safe and buddy count, estimate network movement, run off-peak, and keep the rollback ready (until the old copy is dropped, swapping the names back is the rollback).

---

## 8. References

* [ALTER PROJECTION (Vertica 25.4)](https://docs.vertica.com/25.4.x/en/sql-reference/statements/alter-statements/alter-projection)
* [CREATE PROJECTION (Vertica 25.4)](https://docs.vertica.com/25.4.x/en/sql-reference/statements/create-statements/create-projection)
* [Creating projections (Vertica 25.4)](https://docs.vertica.com/25.4.x/en/admin/projections/creating-projections)
* [Rebuilding tables (Vertica 25.4)](https://docs.vertica.com/25.4.x/en/admin/working-with-native-tables/rebuilding-tables)
* [REFRESH (Vertica 25.4)](https://docs.vertica.com/25.4.x/en/sql-reference/functions/management-functions/refresh/)
* [MAKE_AHM_NOW (Vertica 25.4)](https://docs.vertica.com/25.4.x/en/sql-reference/functions/management-functions/epoch-functions/make-ahm-now/)
