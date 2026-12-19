---
layout: post_en
title: "Diagnosing Data Skew in Vertica: 470, 482, 496 Containers per Node — Is That Skew?"
date: 2026-12-20 05:00:00 +0800
categories: vertica eon performance
tags: [vertica, skew, segmentation, eon, storage-containers, distribution]
description: "470, 482 and 496 containers per node look like a 5.4% gap, but the same data differs by only 0.090% in rows and 0.060% in used bytes — container count is not data skew. The 31-container gap comes entirely from an internal table, license_consumption_metrics_super (17/18/48 containers holding just 1,176 rows in total); remove it and the nodes are 453/464/448, with node3 the lowest. Read-only queries on eondb plus three 200,000-row lab tables on testdb show which three numbers to measure, how a low-cardinality segmentation key collapses 200,000 hashes into 8 landing points, and when action is actually warranted."
image: /assets/images/og/vertica-data-skew-diagnosis-en.png
faq:
  - q: "Do a 5.4% difference in containers per node count as data skew?"
    a: "No. On eondb the three nodes hold 470, 482 and 496 containers, a range of 26 (5.4%), but their row counts are 366,828,177, 366,627,162 and 366,497,243 — a range of only 330,934 (0.090%). used_bytes is 3,997,363,839, 3,995,253,707 and 3,994,980,774, a range of 2,383,065 (0.060%). The actual data gap is under 0.1%; the container gap comes almost entirely from small containers."
  - q: "Where do the extra 26 containers come from?"
    a: "From the internal table license_consumption_metrics_super: 17, 18 and 48 containers on the three nodes, 83 in total (5.7% of all 1,448 containers) holding only 1,176 rows and 34,847 bytes — 0.000107% of rows. Remove it and the per-node container counts become 453, 464 and 448, so node3, which looked like the outlier, actually has the fewest."
  - q: "How do you create real data skew in a lab?"
    a: "Use a low-cardinality segmentation key. In the article_lab_skew schema on testdb, three 200,000-row tables had 200,000, 8 and 1 distinct segment-key values, and count(distinct hash(seg_key)) returned 200,000, 8 and 1 respectively. The largest single hash share jumped from 0.0005% to 12.5% to 100%. All three tables still had exactly one container and 600,560, 600,513 and 600,513 used_bytes on the single node, showing that neither container count nor bytes reveals hash concentration."
  - q: "Can a single-node testdb measure per-node skew?"
    a: "No. testdb returned one node (v_testdb_node0001) and zero rows from v_catalog.shards; all three lab tables appeared as one row for that node with segment bounds 0–4294967295 and a blank shard_name. The lab can measure hash concentration and container/byte counts, but per-node placement is marked not measured here; eondb is read-only and cannot be used to build skewed tables."
  - q: "Containers are numerous but used_bytes is even — should I fix it?"
    a: "Break it down by projection first. Of the 1,448 containers on eondb, 155 hold one row (10.7%) and 478 hold ten rows or fewer (33.0%); a single projection, partition_columns_super, accounts for 1,007,772,484 rows (91.62%) and 8,859,731,258 bytes (73.91%) in just three containers. Container count reflects ROS splitting and small tables, not cross-node skew; what matters is which large containers queries scan, not making the count even."
---
<!--more-->

---

## 1. The short version

"The three nodes have 470, 482 and 496 containers — a gap of 26. Is that data skew?" The answer is: **by container count it looks like a 5.4% gap, but by data volume it is not one at all — row counts differ by 0.090% and used bytes by 0.060%.**

This article reads `v_monitor.storage_containers` and `v_catalog.shards` on eondb (Vertica v25.4.0-0, 3 nodes, 4 shards, K-Safe=0) read-only, then builds three 200,000-row tables in `article_lab_skew` on testdb to verify that a low-cardinality segmentation key collapses hashes into a few landing points. Main results (measured 2026-12-20 Asia/Taipei):

| Question | Measured answer on this host |
|----------|------------------------------|
| How far apart are container counts? | 470 / 482 / 496, range 26 (5.4%); node3 highest |
| How far apart are row counts? | 366,828,177 / 366,627,162 / 366,497,243, range 330,934 (0.090%) |
| How far apart is used_bytes? | 3,997,363,839 / 3,995,253,707 / 3,994,980,774, range 2,383,065 (0.060%) |
| Where does the container gap come from? | `license_consumption_metrics_super` holds 17 / 18 / 48 containers; 1,176 rows and 34,847 bytes in total |
| After removing it? | 453 / 464 / 448 containers; node3 goes from highest to lowest |
| Largest projection? | `partition_columns_super`: 3 containers, 1,007,772,484 rows (91.62%), 8,859,731,258 bytes (73.91%) |
| Can the lab create skew? | Yes. Distinct hashes drop from 200,000 to 8 and to 1; the top hash share rises from 0.0005% to 12.5% and 100%; but testdb is one node and each table has one container |
| Can one node show per-node placement? | **No.** `v_catalog.shards` returned 0 rows and `storage_containers` shows only `v_testdb_node0001`; per-node skew is marked not measured |

In one sentence: **container count measures how storage is split; row count and used_bytes measure how much data is stored.** Separate the three, and 470 / 482 / 496 stops looking like skew.

![Vertica skew diagnosis: eondb's three nodes hold 470/482/496 containers (5.4% apart) while rows differ by only 0.090%; 31 of the container gap comes from license_consumption_metrics_super, an internal table]({{ '/assets/images/skew-container-vs-data.svg' | relative_url }}){: loading="lazy" }

---

## 2. Test environment

| Item | Value |
|------|-------|
| EON cluster | `eondb`, Vertica Analytic Database v25.4.0-0, 3 nodes (`v_eondb_node0001`–`0003`, all `UP`, `is_primary = t`) |
| Shards | `v_catalog.shards` returned 4: `replica` (Replica) plus `segment0001` / `segment0002` / `segment0003` (Segment) |
| K-Safe | 0 (the server returned `WARNING 6046: The database is currently 0-safe...` at connect time) |
| eondb scale | `storage_containers`: 1,448 rows, `sum(total_row_count)` 1,099,952,582, `sum(used_bytes)` 11,987,598,320, 221 distinct projections |
| eondb access | `/usr/bin/python3 ~/.hermes/scripts/sched/connect_eondb.py --sql "..."`, **read-only throughout** (SELECT/EXPLAIN-style queries only; no DDL, no configuration changes) |
| Lab database | `testdb`, Vertica Analytic Database v25.4.0-0, single node `v_testdb_node0001`, `v_catalog.shards` returned 0 rows |
| Lab schema | `article_lab_skew` (self-built, three 200,000-row tables; dropped with `DROP SCHEMA article_lab_skew CASCADE` before finishing) |
| Statistics | `SELECT ANALYZE_STATISTICS(...)` was run on all three lab tables and returned 0 each time |

The `STORAGE_CONTAINERS` documentation attaches the same caveat to both `total_row_count` and `used_bytes`: **after a database reshard, these values are inaccurate until the Tuple Mover realigns storage containers to the new shard layout** (Vertica 25.4 STORAGE_CONTAINERS page). Before reading per-node numbers, confirm there was no recent `RESHARD_DATABASE`, or count containers with `original_segment_lower_bound IS NOT NULL`.

---

## 3. Theory: three quantities that must be kept apart

### 3.1 What container count, rows, and bytes each measure

`v_monitor.storage_containers` has one row per ROS storage container per node. For skew diagnosis only three columns matter:

| Column | Represents | Affected by | Value here |
|--------|------------|-------------|------------|
| `count(*)` | Number of containers | How often ROS splits, number of partitions, number of small/internal tables loaded | 470 / 482 / 496 |
| `sum(total_row_count)` | Rows stored | Hash landing points of the segmentation key, the data's own distribution | 366,828,177 / 366,627,162 / 366,497,243 |
| `sum(used_bytes)` | Compressed bytes | Rows × bytes per row × compression ratio | 3,997,363,839 / 3,995,253,707 / 3,994,980,774 |

On the same cluster, those three gaps are **5.4% / 0.090% / 0.060%**: the container range is roughly 60 times the row range. Treat container count as a skew metric and you raise a false alarm on a cluster whose data distribution is nearly perfect.

### 3.2 On EON, placement follows shards, not nodes

`v_catalog.shards` (measured 2026-12-20):

```sql
=> SELECT shard_name, shard_type, is_replicated, lower_hash_bound, upper_hash_bound
   FROM v_catalog.shards ORDER BY shard_name;
```

```
   shard_name   | shard_type | is_replicated | lower_hash_bound | upper_hash_bound
----------------+------------+---------------+------------------+------------------
 replica        | Replica    | t             |                  |
 segment0001    | Segment    | f             | 0                | 1431655738
 segment0002    | Segment    | f             | 1431655739       | 2863311477
 segment0003    | Segment    | f             | 2863311478       | 4294967295
```

The three Segment shards split the 0–4,294,967,295 hash space into thirds of about 1.43 billion each. `v_catalog.node_subscriptions` returned 6 rows: each node has `is_primary = t` on one segment (node1→segment0001, node2→segment0002, node3→segment0003); on the `replica` shard only node1 has `is_primary = t`, while node2 and node3 are `f`. **With K-Safe=0 each segment has exactly one primary copy** — that is an availability risk, a separate topic from skew.

`CREATE TABLE ... SEGMENTED BY HASH(column) ALL NODES` on EON chooses the shard whose hash range contains the row's hash value, not "hash mod node count". So skew comes directly from **too many rows landing on one hash range (or one of a few hash points).**

### 3.3 Three common sources of skew

1. **Low-cardinality segmentation key**: segmenting on `region_id` (8 values), `status` (3 values) or a boolean column creates only as many distinct hashes as there are values. All of them may fall in one hash range while other shards idle. In the lab, a `seg_key` with 8 values gave `count(distinct hash(seg_key)) = 8`; one value gave 1.
2. **Naturally concentrated data**: one customer, device or region owns most rows. Even a high-cardinality key can produce a hot hash point if the hot value dominates.
3. **One oversized chunk (partition/ROS)**: one partition or one huge load batch far exceeds the others and dominates a node. The eondb `partition_columns_super` is exactly that: three containers hold 91.62% of rows, spread evenly across the three nodes (see 4.5).

Conversely, **uneven container counts** have a fourth cause: **many tiny containers.** Internal tables, a new ROS per small batch and too many partitions inflate the count with almost no data — precisely the story behind 470 vs 496.

### 3.4 When skew is harmless

- The table is small, or queries almost always filter on the segmentation key and touch one shard.
- Per-node rows/bytes are within 1%: eondb's 0.090% / 0.060% here is a healthy sample.
- Partition/shard pruning already cuts queries into small scans, so a concentration inside one shard does not dominate wall-clock time.
- Only container counts differ while rows and bytes are even: that is an ROS-structure issue, not skew.

---

## 4. Step-by-step measurements

### 4.1 Nodes, version, and K-Safe first

```sql
=> SELECT node_name, node_state, is_primary FROM v_catalog.nodes ORDER BY 1;
```

```
node_name        | node_state | is_primary
-----------------+------------+-----------
v_eondb_node0001 | UP         | t
v_eondb_node0002 | UP         | t
v_eondb_node0003 | UP         | t
```

The actual warning returned at connect time:

```
WARNING 6046: The database is currently 0-safe, which could result in catastrophic data loss in the event of a failure.  Do not use k=0 in a production environment. For test, dev or other non-production environments, K=0 may be acceptable however Vertica still recommends a minimum value of K=1
```

### 4.2 Read all three metrics per node together

```sql
=> SELECT node_name,
          count(*) AS containers,
          sum(total_row_count) AS rows,
          sum(used_bytes) AS used_bytes,
          max(total_row_count) AS max_rows,
          sum(deleted_row_count) AS del_rows
   FROM v_monitor.storage_containers
   GROUP BY node_name ORDER BY node_name;
```

```
   node_name      | containers |    rows    | used_bytes | max_rows  | del_rows
------------------+------------+------------+------------+-----------+----------
 v_eondb_node0001 |        470 | 366828177  | 3997363839 | 336125677 | 0
 v_eondb_node0002 |        482 | 366627162  | 3995253707 | 335881586 | 0
 v_eondb_node0003 |        496 | 366497243  | 3994980774 | 335765221 | 0
```

At first glance only 470 / 482 / 496 stand out. Put the three metrics side by side and **the container ranking is the opposite of the row ranking**: node3 has the most containers (496) and the fewest rows and bytes. `max_rows` also matters: the biggest single container on every node holds more than 335 million rows, about 91.6% of that node's rows — the three big containers are almost all of `partition_columns_super` (verified in 4.5).

### 4.3 Breaking down the 26-container gap: the internal table `license_consumption_metrics_super`

```sql
=> SELECT node_name,
          sum(CASE WHEN projection_name = 'license_consumption_metrics_super' THEN 1 ELSE 0 END) AS sys_containers,
          sum(CASE WHEN projection_name = 'license_consumption_metrics_super' THEN total_row_count ELSE 0 END) AS sys_rows,
          sum(CASE WHEN projection_name <> 'license_consumption_metrics_super' THEN 1 ELSE 0 END) AS other_containers,
          sum(CASE WHEN projection_name <> 'license_consumption_metrics_super' THEN total_row_count ELSE 0 END) AS other_rows
   FROM v_monitor.storage_containers
   GROUP BY node_name ORDER BY node_name;
```

```
   node_name      | sys_containers | sys_rows | other_containers | other_rows
------------------+----------------+----------+------------------+------------
 v_eondb_node0001 |             17 |      375 |              453 |  366827802
 v_eondb_node0002 |             18 |      415 |              464 |  366626747
 v_eondb_node0003 |             48 |      386 |              448 |  366496857
```

And that projection on its own:

```sql
=> SELECT node_name, count(*) AS containers, sum(total_row_count) AS rows, sum(used_bytes) AS used_bytes
   FROM v_monitor.storage_containers
   WHERE projection_name = 'license_consumption_metrics_super'
   GROUP BY node_name ORDER BY node_name;
```

```
   node_name      | containers | rows | used_bytes
------------------+------------+------+------------
 v_eondb_node0001 |         17 |  375 |       9342
 v_eondb_node0002 |         18 |  415 |       9962
 v_eondb_node0003 |         48 |  386 |      15543
```

Its `schema_name` in `storage_containers` is `v_internal_tables`: this is the database's own license-usage bookkeeping, not user data. In total it accounts for:

- **83 containers** (17+18+48), **5.73%** of all 1,448;
- **1,176 rows** (375+415+386), **0.000107%** of 1,099,952,582;
- **34,847 bytes** (9,342+9,962+15,543), **0.000291%** of 11,987,598,320.

Remove it and the per-node counts are **453 / 464 / 448**: node3 drops from 496 to 448 and becomes the smallest. The "5.4% imbalance" was not only not data skew — **it pointed the wrong way.**

### 4.4 Tiny containers: 478 of 1,448 hold ten rows or fewer

```sql
=> SELECT node_name,
          sum(CASE WHEN used_bytes < 1024 THEN 1 ELSE 0 END) AS lt_1kb,
          sum(CASE WHEN used_bytes < 65536 THEN 1 ELSE 0 END) AS lt_64kb,
          sum(CASE WHEN used_bytes >= 104857600 THEN 1 ELSE 0 END) AS ge_100mb,
          min(used_bytes) AS min_b, max(used_bytes) AS max_b, count(*) AS total
   FROM v_monitor.storage_containers
   GROUP BY node_name ORDER BY node_name;
```

```
   node_name      | lt_1kb | lt_64kb | ge_100mb | min_b |   max_b    | total
------------------+--------+---------+----------+-------+------------+-------
 v_eondb_node0001 |     96 |     379 |        3 |    39 | 2954595943 |   470
 v_eondb_node0002 |     98 |     391 |        3 |    41 | 2952943511 |   482
 v_eondb_node0003 |    122 |     406 |        3 |    41 | 2952191804 |   496
```

Each node has **379 / 391 / 406 containers under 64 KB** (80.6% / 81.1% / 81.9% of that node's containers), and 96 / 98 / 122 under 1 KB — the extra containers on node3 live mostly in this group. Cluster-wide:

```sql
=> SELECT count(DISTINCT projection_id) AS projections,
          sum(CASE WHEN total_row_count = 1 THEN 1 ELSE 0 END) AS one_row_containers,
          sum(CASE WHEN total_row_count <= 10 THEN 1 ELSE 0 END) AS le10_containers
   FROM v_monitor.storage_containers;
```

```
 projections | one_row_containers | le10_containers
-------------+--------------------+-----------------
         221 |                155 |             478
```

**155 containers hold one row (10.7%) and 478 hold ten rows or fewer (33.0%).** That is direct evidence that container count cannot stand in for data volume: a third of the containers hold almost nothing.

### 4.5 Where the big data sits: three containers hold 91.62% of rows in `partition_columns_super`

```sql
=> SELECT shard_name, count(*) AS containers, sum(total_row_count) AS rows
   FROM v_monitor.storage_containers
   WHERE projection_name = 'partition_columns_super'
   GROUP BY 1 ORDER BY 1;
```

```
  shard_name  | containers |    rows
--------------+------------+------------
 segment0001  |          1 | 336125677
 segment0002  |          1 | 335881586
 segment0003  |          1 | 335765221
```

The whole projection is 1,007,772,484 rows and 8,859,731,258 bytes — **91.62%** of rows and **73.91%** of bytes cluster-wide — with **exactly one container per node**. Its row counts, 336,125,677 / 335,881,586 / 335,765,221, differ by only 0.107% between max and min. This is the classic case of "even between nodes, extremely concentrated inside each node": not skew, but it means whether queries can prune that big container matters more to scan cost than inter-node balance.

### 4.6 Lab: collapsing 200,000 rows into 8 and 1 hash landing points

In `article_lab_skew` on testdb, three tables were created with `SEGMENTED BY HASH(seg_key) ALL NODES` and 200,000 rows each:

| Table | Rows | Distinct `seg_key` | Distinct `hash(seg_key)` | Largest single hash | Top hash share |
|-------|------|--------------------|--------------------------|---------------------|----------------|
| `uniform_keys` | 200,000 | 200,000 | 200,000 | 1 | 0.0005% |
| `skewed_keys` | 200,000 | 8 | 8 | 25,000 | 12.5% |
| `single_key` | 200,000 | 1 | 1 | 200,000 | 100% |

Actual SQL output:

```
uniform | 200000 | 200000 | 200000
skewed  | 200000 |      8 |      8
single  | 200000 |      1 |      1
```

The 8 hashes in `skewed_keys` range from `1618211815126016456` to `9046158759674539325`, each with 25,000 rows (12.5%). **Splitting 8 equal landing points across 3 nodes has an ideal integer split of 3 / 3 / 2 — 37.5% / 37.5% / 25%; `single_key` sends 100% into one hash range.** That is arithmetic, not a measured multi-node placement on this host (see below).

Container totals for the lab tables:

```sql
=> SELECT node_name, projection_name, count(*) AS containers, sum(total_row_count) AS rows,
          sum(used_bytes) AS used_bytes, min(used_bytes) AS min_b, max(used_bytes) AS max_b
   FROM v_monitor.storage_containers
   WHERE schema_name = 'article_lab_skew'
   GROUP BY 1,2 ORDER BY 2;
```

```
     node_name     |   projection_name   | containers |  rows  | used_bytes | min_b  | max_b
-------------------+---------------------+------------+--------+------------+--------+--------
 v_testdb_node0001 | single_key_super    |          1 | 200000 |     600513 | 600513 | 600513
 v_testdb_node0001 | skewed_keys_super   |          1 | 200000 |     600513 | 600513 | 600513
 v_testdb_node0001 | uniform_keys_super  |          1 | 200000 |     600560 | 600560 | 600560
```

Then the segment bounds and shard:

```sql
=> SELECT node_name, projection_name, total_row_count, used_bytes,
          segment_lower_bound, segment_upper_bound, shard_name
   FROM v_monitor.storage_containers
   WHERE schema_name = 'article_lab_skew' ORDER BY 2;
```

```
     node_name     |   projection_name   | total_row_count | used_bytes | segment_lower_bound | segment_upper_bound | shard_name
-------------------+---------------------+-----------------+------------+---------------------+---------------------+------------
 v_testdb_node0001 | single_key_super    |          200000 |     600513 |                   0 |          4294967295 |
 v_testdb_node0001 | skewed_keys_super   |          200000 |     600513 |                   0 |          4294967295 |
 v_testdb_node0001 | uniform_keys_super  |          200000 |     600560 |                   0 |          4294967295 |
```

Distinct hashes differ by a factor of 200,000, yet on the single node **every table has one container and nearly identical used_bytes (600,513–600,560)**. `v_catalog.shards` returned 0 rows on testdb, and `v_catalog.projections.segment_expression` is `hash(<table>.seg_key)` for all three. **This proves two things: container count cannot detect hash concentration, and a single-node testdb has no second shard to place data on, so per-node row skew cannot be reproduced here and is marked not measured.**

(All lab tables were dropped with `DROP SCHEMA article_lab_skew CASCADE`; nothing was written to eondb.)

---

## 5. Performance and cost analysis

Putting the eondb per-node shares side by side makes the contradiction obvious (all computed from 4.2):

| Metric | node1 | node2 | node3 | Highest |
|--------|-------|-------|-------|---------|
| Containers | 470 (32.46%) | 482 (33.29%) | 496 (34.25%) | node3 |
| Rows | 366,828,177 (33.349%) | 366,627,162 (33.331%) | 366,497,243 (33.319%) | node1 |
| used_bytes | 3,997,363,839 (33.346%) | 3,995,253,707 (33.328%) | 3,994,980,774 (33.326%) | node1 |
| bytes/row | 10.897 | 10.897 | 10.900 | nearly identical |

Four actionable conclusions:

1. **Per-node data is within 0.1% and healthy.** Rows range 330,934 (0.090%) and bytes range 2,383,065 (0.060%); the container range of 26 (5.4%) is about 60 times larger. Using container count as an SLA metric will produce false alarms.
2. **Bytes per row is about 10.9 on every node**, so encoding and compression look consistent. If skew came from compression or wide columns, this ratio would separate.
3. **The container gap is dominated by tiny containers**: 5.7% of containers (the 83 for license_consumption_metrics_super) hold 0.0001% of rows, and 33.0% of containers hold ten rows or fewer. Container count is useful for tracking ROS fragmentation and mergeout pressure, not for measuring skew.
4. **The lab says hash landing-point count is the predictive metric**: distinct hashes 200,000 → 8 → 1 moved the top share 0.0005% → 12.5% → 100%. On a 3-shard cluster like eondb, an 8-value segmentation key puts 8 points across 3 shards (ideal 3/3/2); a single hot key sends 100% of rows to one segment shard. **This is a structural limit derived from landing-point counts, not a measured "how many times slower" runtime**; no table was changed and no query was timed on eondb.

---

## 6. Common mistakes and anti-patterns

**1. Raising a skew alarm from container counts alone**
The 5.4% container gap (470 / 482 / 496) becomes 0.090% in rows and 0.060% in bytes. Always print `count(*)`, `sum(total_row_count)` and `sum(used_bytes)` together before deciding to investigate.

**2. Counting system internal tables as user data**
`license_consumption_metrics_super` belongs to `v_internal_tables` and has 17 / 18 / 48 containers holding 1,176 rows and 34,847 bytes in total. It drives the container gap; check `schema_name` and separate system schemas before drawing conclusions.

**3. Copying absolute numbers from other articles or examples**
On this cluster the measured values are 1,448 containers, 1,099,952,582 rows and 11,987,598,320 bytes today; earlier posts on this site recorded 1,428 and 1,435 containers on other days. Containers change with loads and mergeouts — **track the ratios and re-run the query daily**, do not hard-code 470 / 482 / 496.

**4. Using single-node testdb to validate multi-node skew**
testdb has one node and `v_catalog.shards` returned 0 rows; all three lab tables show one row for `v_testdb_node0001` with bounds 0–4294967295. It can validate `count(distinct hash(key))` and the gap between container counts and bytes, but **cannot reproduce per-node placement**. Measuring that requires a cluster with two or more nodes (or read-only queries on eondb).

**5. Expecting a segmentation change to fix naturally concentrated data**
If one customer or region owns 90% of rows, switching segmentation keys just moves the hot key to another hash point; it still lands on one shard. Replace low-cardinality keys with high-cardinality columns; handle a hot key with pre-aggregation, splitting the table, or isolating the hot entity.

**6. Treating even bytes as proof there is no hot spot**
eondb's per-node bytes are almost identical, yet a single container on node1 holds 336,125,677 rows — 91.63% of that node's rows. Inter-node balance does not mean no large container; large containers raise single-scan cost and must be handled with partition pruning and query predicates, not labelled "cross-node skew".

**7. Confusing K-Safe=0 with skew**
This cluster has 3 nodes and 4 shards (three segments with one primary each plus the replica shard) and K-Safe=0. Its risk is that **a node failure can make the corresponding segment unavailable**, not that data is unevenly distributed. Actions that fix skew (changing segmentation, rebuilding projections) do nothing for K-Safe.

**8. Trusting `total_row_count` / `used_bytes` immediately after a reshard**
The 25.4 STORAGE_CONTAINERS docs state these values are inaccurate after a reshard until the Tuple Mover realigns containers. First run `SELECT count(*) FROM v_monitor.storage_containers WHERE original_segment_lower_bound IS NOT NULL AND original_segment_upper_bound IS NOT NULL;` and confirm it is 0 before reading the numbers.

---

## 7. Risks and recommendations

**Safe now (read-only, low risk)**

- Run the three-metric query from 4.2 daily or weekly and report the range percentages for containers, rows and bytes together; read rows and bytes first and treat containers as secondary. eondb's current 0.090% / 0.060% is a good baseline.
- Break container gaps down with the `CASE WHEN projection_name = ...` or `schema_name` query in 4.3 to check for `v_internal_tables` containers, then use the `< 1 KB`, one-row and ≤10-row counts from 4.4.
- Check concentration per projection (4.5): `GROUP BY shard_name` with `sum(total_row_count)` and `sum(used_bytes)`, especially projections above 50% share.
- Check segmentation-key cardinality with `count(distinct hash(seg_key))` and top-hash share in a lab or on a sample; if distinct hashes approach distinct keys and top share is under 1%, even cross-node placement is possible. Do not run a full-table `count(distinct hash(...))` on a large production table; sample or inspect the projection definition first.
- Put large-container projections like `partition_columns_super` (3 containers, 91.62% of rows) first on the query-tuning list: confirm queries include partition predicates and that EXPLAIN shows pruning, instead of rushing to balance skew.

**Requires change (window, approval)**

- **Changing the segmentation key or expression**: requires rebuilding the projection, with data volume, rebuild time and temporary disk space to plan (the next article measures resegmentation cost). Validate the new key's hash distribution in a lab first, then schedule a window.
- **Handling a natural hot key**: consider pre-aggregation (live aggregate projections or summary tables), splitting hot entities into their own table, or application-level sharding; this is a data-model discussion, not a simple DDL change.
- **Raising K-Safe from 0 to 1**: needs enough nodes/capacity and a rebalance; it is an availability change with its own request, separate from skew.
- **Running `RESHARD_DATABASE` or moving shards on production**: `storage_containers` row and byte columns are inaccurate for a period afterwards; record a baseline before and after and wait for the Tuple Mover to realign before interpreting them.

**Explicitly not measured on this host**

1. Per-node row/byte skew caused by segmentation keys cannot be reproduced on single-node testdb: `v_catalog.shards` returned 0 rows and the lab tables have one row of containers on one node (actual output in 4.6).
2. eondb is read-only: no tables created, no loads, no `REBALANCE_SHARDS`, no K-Safe change; all skew construction happened in the testdb lab only.
3. Actual placement of the 8 hash points across 3 shards was not measured; the 3/3/2 split (37.5% / 37.5% / 25%) is integer arithmetic on 8 equal points, not cluster output.
4. This article did not measure query-time impact of skew (no timed queries on eondb), so there are no wall-clock slowdown multipliers — only measured container, row and byte values plus hash landing-point concentration.

---

## 8. References

- Vertica 25.4 Documentation — STORAGE_CONTAINERS: <https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-monitor-schema/storage-containers/>
- Vertica 25.4 Documentation — SHARDS: <https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-catalog-schema/shards/>
- Vertica 25.4 Documentation — Hash segmentation clause: <https://docs.vertica.com/25.4.x/en/sql-reference/statements/create-statements/create-projection/hash-segmentation-clause/>
