---
layout: post_en
title: "Partition Lifecycle Management: One DROP Returns 3.27 MB, One DELETE Holds the Same 3.27 MB"
date: 2026-12-07 05:00:00 +0800
categories: vertica operations
tags: [vertica, partition, archiving, export, purge, retention, space]
description: "A seven-month, 2.1-million-row partitioned table on Vertica 25.4.0-0: DROP_PARTITIONS took used_bytes from 22.87 MB to 19.61 MB inside a single statement because it discards a whole ROS container, while deleting the same 300,000 rows left a 3.27 MB container plus a 302 KB delete vector that mergeout would not reclaim until a second ROS existed. Includes the archive paths (EXPORT PARQUET 169 ms, MOVE_PARTITIONS_TO_TABLE 94 ms) and the retention query, including the trap that interval '3 months' is really 90 days."
image: /assets/images/og/vertica-partition-lifecycle-archive-en.png
faq:
  - q: "Does DROP PARTITION return disk space immediately?"
    a: "Yes, as long as each partition's data sits in its own ROS container. On a 2.1-million-row table with seven monthly partitions, DROP_PARTITIONS('2026-06-01') moved projection_storage.used_bytes from 22,871,724 to 19,606,157 — a drop of 3,265,567 bytes, essentially the partition's own 3,265,442 bytes — and the container count fell from 7 to 6 in the same statement."
  - q: "Why does deleting a whole month with DELETE not shrink the database?"
    a: "Because DELETE only attaches a delete vector to the ROS container. After deleting all 300,000 rows of 2026-07, the container was still 3,276,274 bytes and a 302,029-byte delete vector had been added; used_bytes did not move at all. v_monitor.partitions still reported 300,000 rows, with deleted_row_count also at 300,000, so the visible row count is zero only if you subtract."
  - q: "When does mergeout actually reclaim space from deleted rows?"
    a: "Only when the partition has a second ROS to merge with. With a single, fully deleted container, DO_TM_TASK('mergeout') reported success in 1.243 ms and changed nothing. After copying 10,000 new rows into the same partition to create a second ROS and running mergeout again, the old container disappeared and used_bytes fell from 19,606,157 to 16,427,912."
  - q: "What is wrong with using date_trunc('month', now()) - interval '3 months' for retention?"
    a: "On 25.4 that interval is evaluated as 90 days, so 2026-12-01 minus three months lands on 2026-09-02, not 2026-09-01. In testing, the retention list built on that cutoff included the 2026-09 partition; switching to add_months(date_trunc('month', now()), -3) produced the correct 2026-09-01 cutoff and an empty list."
---

<!--more-->

## The short answer

The value of partitioning is not faster queries — it is that deleting data becomes deleting files. Same table, same month removed, two completely different outcomes:

| Action | Measured result |
|---|---|
| `DROP_PARTITIONS` one month (300,000 rows) | `used_bytes` 22,871,724 → 19,606,157, **3,265,567 bytes gone in the same statement**, containers 7 → 6 |
| `DELETE` the same month (300,000 rows) | Container still 3,276,274 bytes plus a 302,029-byte delete vector, `used_bytes` **unchanged** |
| `DO_TM_TASK('mergeout')` afterwards (single container) | Reported success in 1.243 ms, **nothing reclaimed** |
| Add 10,000 rows to that partition, mergeout again | `used_bytes` 19,606,157 → 16,427,912, old container finally removed |

This article walks the whole operational path: how partitions appear automatically, where the hard limits are, how to inventory them correctly, what `DROP_PARTITIONS` and `DELETE` actually do, two archive flows tested end to end (`EXPORT TO PARQUET` and `MOVE_PARTITIONS_TO_TABLE`), and a retention query you can schedule — including a date-arithmetic trap that silently shifts your cutoff by a day.

Written for the DBA who is being chased by "how long must we keep this data" and "when does the disk fill up".

## Test environment

- Vertica Analytic Database `v25.4.0-0`, single-node Community Edition, session time zone `ROC` (UTC+8).
- Data directory: `/opt/data/testdb/v_testdb_node0001_data`.
- Test schema: `article_lab_partition`, dropped with `DROP SCHEMA ... CASCADE` at the end.
- Fact table `sales`: `PARTITION BY date_trunc('month', sale_ts)`, columns `sale_id, sale_ts, region, amount, payload(40)`.
- Data: seven months (2026-06 through 2026-12), 300,000 rows each, 2,100,000 rows total; each CSV about 23 MB, loaded with `COPY ... DIRECT`; the whole script including DDL took 1.44 s.

![Partition lifecycle and space reclamation: DROP is immediate, DELETE waits for a merge candidate]({{ '/assets/images/partition-lifecycle-space.svg' | relative_url }}){: loading="lazy" }

## How it works: a partition is a set of ROS containers

Partitioning is a **table property**, implemented on every projection of that table. The Tuple Mover places rows sharing a partition key into dedicated ROS containers:

```
rows --partition expression--> partition key --Tuple Mover--> one ROS container set per partition
```

Everything else follows from that:

1. **Dropping a partition drops containers.** Once no catalog entry references the container, the files can be removed, so space returns immediately.
2. **Deleting rows adds a delete vector.** The container cannot be discarded (it may hold other rows), so deletion is recorded as metadata; space is only reclaimed when mergeout rewrites the container.
3. **One partition can have many containers.** Loading the same month in several batches produces several ROS files, and `v_monitor.partitions` is a container-by-projection detail list, not one row per partition.

## Step by step

### 1. Create the table: the expression and its warning

```sql
=> CREATE TABLE article_lab_partition.sales (
     sale_id int NOT NULL,
     sale_ts timestamp NOT NULL,
     region  varchar(8),
     amount  numeric(10,2),
     payload varchar(40)
   ) PARTITION BY date_trunc('month', sale_ts);

WARNING 6100:  Using PARTITION expression that returns a Timestamp value
HINT:  This PARTITION expression may cause too many data partitions. ...
```

`WARNING 6100` is not an error and loads proceed; it is a hint that a timestamp expression lets the partition count grow with the time span, and that a bad granularity (for example `PARTITION BY sale_ts` itself) will hit the 1024 limit described in section 3.

One syntax note for this version: `CREATE TABLE ... ORDER BY` and `SEGMENTED BY` are both rejected by 25.4, with `ERROR 4856: Syntax error at or near "ORDER"`. Sort order and segmentation are projection properties; create a projection explicitly if you need them.

### 2. Partitions appear at load time

Right after `CREATE TABLE` there are none:

```sql
=> SELECT count(*) FROM v_monitor.partitions
   WHERE table_schema='article_lab_partition';
 partition_rows
----------------
              0
```

Insert a row and the matching partition exists — nothing is pre-declared:

```sql
=> INSERT INTO article_lab_partition.sales VALUES
     (1,'2026-10-15 10:00:00','TW',10.00,'p'),
     (2,'2026-11-15 10:00:00','TW',11.00,'p'),
     (3,'2026-12-31 23:59:59','TW',13.00,'p'),
     (4,'2027-01-01 00:00:00','TW',14.00,'p');
```

```sql
    partition_key    | rows
---------------------+------
 2026-10-01 00:00:00 |    1
 2026-11-01 00:00:00 |    1
 2026-12-01 00:00:00 |    2
 2027-01-01 00:00:00 |    1
```

`2026-12-31 23:59:59` and `2027-01-01 00:00:00` land in different partitions, so year boundaries work as expected; the key is simply the value returned by `date_trunc('month', ...)`, i.e. the first day of the month at 00:00:00.

Bulk loads behave the same way. Seven CSVs, seven `COPY ... DIRECT` statements, seven partitions with one container each:

```sql
    partition_key    |  rows  |  bytes  | ros_containers
---------------------+--------+---------+----------------
 2026-06-01 00:00:00 | 300000 | 3265567 |              1
 2026-07-01 00:00:00 | 300000 | 3268858 |              1
 ...
 2026-12-01 00:00:00 | 300000 | 3268581 |              1
```

Totals from `projection_storage`: `row_count=2,100,000`, `used_bytes=22,871,724`, `ros_count=7`.

### 3. Hard limit: at most 1024 new partitions per load

A table partitioned by `year*10000+month*100+day` accepts a single `COPY` that creates 1024 partitions:

```sql
=> COPY article_lab_partition.daily_1024 ... FROM '.../days_1024.csv' DELIMITER ',' DIRECT;
 Rows Loaded
-------------
        1024
```

One more day in the same file (1025 partitions):

```sql
=> COPY article_lab_partition.daily_1025 ... FROM '.../days_1025.csv' DELIMITER ',' DIRECT;
ERROR 5060:  Too many data partitions
HINT:  Verify that the table partitioning expression is correct
```

The whole batch rolls back; `count(*)` stays 0. Two consequences: do not choose hour- or second-level granularity, and when backfilling history, load in batches rather than one statement.

### 4. Boundaries and types: three limits to know up front

**(a) The partition key cannot be time-zone dependent.** With a `timestamptz` column, all four natural formulations are rejected:

```sql
-- PARTITION BY date_trunc('month', ts_tz)
-- PARTITION BY (ts_tz::timestamp)
-- PARTITION BY (year(ts_tz)*100 + month(ts_tz))
-- PARTITION BY (to_char(ts_tz, 'YYYY-MM'))
ERROR 2552:  Cannot use meta function or non-deterministic function in PARTITION BY expression
```

The same `timestamptz` value would fall into different months depending on the loading session's time zone, so the engine refuses the definition outright. That is protection, not a limitation: a partition key must give one answer per instant.

**(b) The partition key cannot be NULL.** The table warns at creation and the load is rejected:

```sql
WARNING 9249:  Using PARTITION expression that may result in NULL values
HINT:  DML statements which produce NULL values for partition expressions will roll back

=> INSERT INTO article_lab_partition.null_key VALUES (1, NULL, 1), (2, '2026-12-05', 2);
ERROR 4195:  NULL value detected in data partitioning expression
```

Both rows roll back together; `count(*)` is 0. **A single NULL can kill an entire load**, so coalesce or filter in the ETL — there is no default partition to catch it.

**(c) Prefer INT or VARCHAR keys.** Encoding the month as an integer avoids `WARNING 6100` and makes drops explicit:

```sql
=> CREATE TABLE article_lab_partition.monthly_int (...)
   PARTITION BY (year(ts) * 100 + month(ts));

 partition_key | rows
---------------+------
 202611        |    1
 202612        |    1
 202701        |    1
```

```sql
=> SELECT DROP_PARTITIONS('article_lab_partition.monthly_int', 202611, 202611);
 Partition dropped
```

### 5. Inventory: three traps in `v_monitor.partitions`

```sql
=> SELECT p.partition_key, sum(p.ros_row_count) AS ros_rows, sum(p.ros_size_bytes) AS bytes
   FROM v_monitor.partitions p
   JOIN v_catalog.projections pr ON pr.projection_id = p.projection_id
   JOIN v_catalog.tables t ON t.table_id = pr.anchor_table_id
   WHERE t.table_schema='article_lab_partition' AND t.table_name='sales'
   GROUP BY 1 ORDER BY 1;
```

1. **It only lists partitioned tables.** The unpartitioned `plain` table in the same schema (2 rows, 41 bytes) has a container in `v_monitor.storage_containers` but **zero rows** in `v_monitor.partitions`. Summing this view undercounts every unpartitioned table in the database.
2. **`ros_row_count` includes deleted rows.** After deleting 300,000 rows from July, the partition still reports `ros_row_count=300,000` and adds `deleted_row_count=300,000`; subtract to get the visible count.
3. **It is container × projection, not one row per partition.** Two loads in the same month produce two rows, and every projection contributes its own row, so a naive `count(*)` double-counts space. Aggregate per projection.

### 6. `DROP_PARTITIONS`: space comes back in the same statement

```sql
=> SELECT DROP_PARTITIONS('article_lab_partition.sales', '2026-06-01', '2026-06-01');
 Partition dropped
```

Query again in the same session:

```sql
 projection_name | row_count | used_bytes | disk_size | ros_count
-----------------+-----------+------------+-----------+-----------
 sales_super     |   1800000 |   19606157 |  19650653 |         6
```

`22,871,724 → 19,606,157`, a difference of **3,265,567 bytes**, essentially the June partition's `ros_size_bytes=3,265,442`; containers went 7 → 6 and the container vanished from `storage_containers` without a delete vector.

Ranges work too — two partitions gone in one statement:

```sql
=> SELECT DROP_PARTITIONS('article_lab_partition.sales', '2026-10-01', '2026-11-01');
 Partition dropped
```

Measured edge behaviour:

| Call | Result |
|---|---|
| Key is not a partition boundary (`'2026-09-15'`) | `Partition does not exist`, no accidental month drop |
| Partition never existed (`'2024-01-01'`) | `Partition does not exist` |
| Min greater than max (`'2026-12-01','2026-10-01'`) | `ERROR 3741: Invalid range` |
| `ALTER TABLE ... DROP PARTITION '...'` | `ERROR 4856: Syntax error` — 25.4 only has the function |

The first row matters for scheduling: a retention job can run every day harmlessly, because a missing key returns a message instead of an error.

There is also an operational detail that is easy to miss: per the documentation, `DROP_PARTITIONS` requires an **exclusive D lock** on the table and is compatible only with I locks. INSERT and COPY can continue while the drop runs, but ordinary SELECTs are blocked (or, conversely, a long-running query makes your drop queue). Schedule partition drops off-peak, not next to the reporting window.

### 7. The control case: why `DELETE` keeps the space

Delete a whole month the other way:

```sql
=> DELETE FROM article_lab_partition.sales
   WHERE sale_ts >= '2026-07-01' AND sale_ts < '2026-08-01';
 OUTPUT
--------
 300000
```

The rows are gone from queries (`count(*)` is 0), but both storage and metadata remain:

```sql
    storage_oid    | deleted_row_count | delete_vector_count | total_row_count | disk_size | used_bytes | dv_disk_size
-------------------+-------------------+---------------------+-----------------+-----------+------------+--------------
 45035996323767145 |            300000 |                   1 |          300000 |   3276274 |    3268858 |       306333
```

`used_bytes` stays at 19,606,157 and the delete vector costs an extra **306,333 bytes**. `v_monitor.partitions` still lists the partition at 300,000 rows.

Now run mergeout:

```sql
=> SELECT DO_TM_TASK('mergeout', 'article_lab_partition.sales');
 Task: mergeout
(Table: article_lab_partition.sales) (Projection: article_lab_partition.sales_super)
```

It reports success in 1.243 ms, and **the container, `used_bytes`, and free disk space are all unchanged**. The reason is simple: mergeout merges ROS containers, this partition has only one, so there is nothing to merge and the delete vector stays put.

Copy 10,000 rows into the same month to create a second ROS:

```sql
 Rows Loaded
-------------
       10000
```

Run mergeout again:

```sql
 row_count | used_bytes | disk_size | ros_count
-----------+------------+-----------+-----------
   1510000 |   16427912 |  16465952 |         6
```

`19,606,157 → 16,427,912`; the old 3.27 MB container is finally removed (the new July container holds 10,000 rows in 90,613 bytes).

**This is the most useful takeaway: space not coming back after a `DELETE` does not mean the statement failed.** It is waiting for a merge worth doing. If that partition never receives data again, it will never be reclaimed — drop the partition instead, or force a merge with other data.

Watching `v_monitor.disk_storage.disk_space_free_mb` for this is nearly useless: the DATA path here is a 204 GB filesystem, and a 3 MB delta disappears into noise (204,049 → 204,052 MB across the drop, back to 204,047 two minutes later). **Verify reclamation with catalog `used_bytes`, not with `df`.**

### 8. Archiving: land it, verify it, then drop it

#### Path A: EXPORT TO PARQUET plus an external table

```sql
=> EXPORT TO PARQUET(directory='/tmp/pq_sales_2026_08') AS
     SELECT sale_id, sale_ts, region, amount, payload
     FROM article_lab_partition.sales
     WHERE sale_ts >= '2026-08-01' AND sale_ts < '2026-09-01';
 Rows Exported
---------------
        300000
```

300,000 rows in 169.2 ms. Read it back through an external table — do not stop at "Rows Exported":

```sql
=> CREATE EXTERNAL TABLE article_lab_partition.sales_2026_08_parquet (
     sale_id int, sale_ts timestamp, region varchar(8),
     amount numeric(10,2), payload varchar(40)
   ) AS COPY FROM '/tmp/pq_sales_2026_08/*.parquet' PARQUET;

=> SELECT count(*), sum(amount), min(sale_ts), max(sale_ts)
   FROM article_lab_partition.sales_2026_08_parquet;
  rows  |  amount_sum  |       min_ts        |       max_ts
--------+--------------+---------------------+---------------------
 300000 | 149861306.93 | 2026-08-01 00:00:04 | 2026-08-31 23:59:48
```

Identical to the source partition (`sum(amount)=149,861,306.93`, same time range), so it is safe to drop:

```sql
=> SELECT DROP_PARTITIONS('article_lab_partition.sales', '2026-08-01', '2026-08-01');
 Partition dropped

-- used_bytes 16,427,912 → 13,159,374 (−3,268,538), containers 6 → 5
```

The external table still returns 300,000 rows afterwards — archive files and database partitions are independent, which is exactly what you want to prove before deleting.

The export also emits a warning about timestamps:

```
WARNING 8762:  SQL TIMESTAMPTZ is more appropriate for PARQUET TIMESTAMP
               because values are stored in UTC
```

Parquet stores TIMESTAMP in UTC. Exporting a `timestamp` column writes local wall-clock time as if it were UTC; read it back under a different time zone and the values shift. For cross-system archives use `timestamptz`, or convert explicitly and record the zone alongside the files.

#### Path B: MOVE_PARTITIONS_TO_TABLE (the documented archive flow)

The official procedure is: move to a staging table, back the staging table up as an object-level backup, then drop it. The move itself is metadata-only:

```sql
=> SELECT MOVE_PARTITIONS_TO_TABLE('article_lab_partition.sales',
                                   '2026-09-01', '2026-09-01',
                                   'article_lab_partition.sales_archive');
 1 distinct partition values moved at epoch 2348814.

Time: First fetch (1 row): 93.871 ms
```

**300,000 rows and 3,265,442 bytes in 93.9 ms**, because no data moves — only the catalog's container ownership changes. Verification:

```sql
=> SELECT count(*), sum(amount) FROM article_lab_partition.sales_archive;
  rows  |  amount_sum
--------+--------------
 300000 | 150119665.18
```

The trade-offs:

| | EXPORT PARQUET | MOVE_PARTITIONS_TO_TABLE |
|---|---|---|
| Output | External files (object storage friendly) | A staging table in the same cluster |
| Measured time | 169.2 ms for 300,000 rows | 93.9 ms for 300,000 rows |
| Database space | Released after the drop | Still in the database, in the staging table |
| Restore | Query the external table, or load it back | Move it back to the original table |
| Best for | Long-term cold data, cross-system | Short-term archives plus object-level backup |

## Retention: a query you can schedule

Generate the list first, check row counts and bytes, then execute — never let a job drop blind:

```sql
SELECT p.partition_key,
       sum(p.ros_row_count) AS ros_rows,
       sum(p.ros_size_bytes) AS bytes,
       'SELECT DROP_PARTITIONS(''article_lab_partition.sales'', '''
         || p.partition_key || ''', ''' || p.partition_key || ''');' AS stmt
FROM v_monitor.partitions p
JOIN v_catalog.projections pr ON pr.projection_id = p.projection_id
JOIN v_catalog.tables t ON t.table_id = pr.anchor_table_id
WHERE t.table_schema = 'article_lab_partition'
  AND t.table_name   = 'sales'
  AND p.partition_key <> ''
GROUP BY p.partition_key
HAVING p.partition_key::timestamp < add_months(date_trunc('month', now()), -3)
ORDER BY 1;
```

### The trap: `interval '3 months'` is 90 days

Write it the usual way (`... - interval '3 months'`) and 25.4 gives you this:

```sql
=> SELECT interval '3 months' AS iv, interval '1 year' AS iy,
          interval '2 years 1 month' AS iym;
 iv | iy  | iym
----+-----+-----
 90 | 365 | 760

=> SELECT date_trunc('month', now()) - interval '3 months' AS cutoff;
          cutoff
------------------------
 2026-09-02 00:00:00+08
```

Year and month intervals are converted to days (30 per month, 365 per year) before the addition, so "December 1 minus three months" is September 2. With that cutoff, the retention list above included the `2026-09-01` partition because it compared as older; with `add_months()` the cutoff is `2026-09-01` and the same list is empty.

One day of drift means one extra month deleted. **Always build cutoffs with `add_months()`, never `interval 'N months'`.**

## Performance: partition pruning is invisible at this size

Honest result: at 2.1 million rows and 3.27 MB per partition, pruning shows up nowhere in wall-clock time.

| Query | Three runs |
|---|---|
| `count(*)` whole table (1,210,000 rows, 4 partitions) | 4.222 / 4.070 / 3.949 ms |
| `count(*)` single partition (300,000 rows) | 4.580 / 4.458 / 4.546 ms |

The single partition is slightly slower; the difference is noise. After `ANALYZE_STATISTICS` the plan's cardinality does reflect the partition range (whole table `Rows: 1M`, single partition `Rows: 306K`), but the cost estimate actually rises from `Cost: 2` to `Cost: 3K` because of the added filter.

So state it plainly: **the main benefit of partitioning is operational — deleting data becomes deleting files — not query speed.** Query speed comes from projection design and encoding; pruning pays off on wide scans with many containers, and this article does not claim to have measured a speedup at 2.1 million rows.

## Common mistakes and anti-patterns

1. **Assuming `DROP_PARTITIONS` accepts any timestamp inside the month.** Passing `'2026-09-15'` returns `Partition does not exist`; it compares the exact partition key, not "the partition containing this instant". Feed it values from `v_monitor.partitions.partition_key`.
2. **Using `DELETE` for retention.** Deleting 300,000 rows left the space untouched plus 302 KB of delete vectors, and the partition view still reported 300,000 rows. Dropping whole time ranges should use `DROP_PARTITIONS`.
3. **Expecting mergeout to always reclaim.** A single-container partition has no merge partner; the measured mergeout reported success and reclaimed 0 bytes. Either wait for new data or drop the partition.
4. **Computing retention with `interval 'N months'`.** It becomes 30×N days; `- interval '3 months'` gives 09-02 instead of 09-01 and deletes one month too many.
5. **Partitioning on `timestamptz` or a nullable column.** The first returns `ERROR 2552`; the second makes the whole load fail with `ERROR 4195` and there is no default partition to catch it.
6. **Treating `v_monitor.partitions` as a database-wide space report.** Unpartitioned tables are absent entirely, and `ros_row_count` includes deleted rows.

## Risks and recommendations

**Safe now (read-only, low risk)**

- Join `v_monitor.partitions` with `v_catalog.projections` and `v_catalog.tables` to list rows and bytes per table per partition before deciding what to drop.
- Review key types: timestamp expressions raise `WARNING 6100`; an integer `year*100+month` key avoids it.
- Look for partitions where `deleted_row_count` is close to `ros_row_count`; that is space stuck behind delete vectors.

**Requires change (window, approval)**

- `DROP_PARTITIONS` takes an exclusive D lock compatible only with I locks; schedule off-peak and expect long queries to make it queue.
- Always verify the archive by reading it back: external-table `count(*)` and `sum()` must match. In this test 300,000 rows and `149,861,306.93` matched exactly.
- `MOVE_PARTITIONS_TO_TABLE` is fast (93.9 ms), but it only moves data into a staging table in the same cluster; space leaves the cluster only after the backup and the staging-table drop.
- One load can create at most 1024 partitions (`ERROR 5060`), so backfill history in batches.

## Differences on EON (read-only checks)

All DDL and drops in this article ran on the single-node Enterprise `testdb`; the EON cluster was only queried, never modified.

Measured on `eondb` (3 nodes, K-Safe=0, 4 shards):

```sql
-- each node has a depot; DATA,TEMP is local, the data itself is communal
/data/depot/eondb/v_eondb_node0001_depot | DEPOT       | NONE
/data/eondb/v_eondb_node0001_data        | DATA,TEMP   | NONE
s3://verticadb/eondb                     | DATA        | COMMUNAL

-- partition containers spread across three nodes
v_eondb_node0001 | 271
v_eondb_node0002 | 278
v_eondb_node0003 | 270
```

819 partition containers across 6 projections, 932,819 rows and 151,116,590 bytes in total; each node's depot is capped at 566,381,859,840 bytes with about 4.01 GB in use. `v_monitor.partitions.location_label` is an empty string on this cluster, so it tells you nothing about depot versus communal — use the depot views instead.

The operational consequence: on EON, dropping a partition removes objects from communal storage, while the local depot is only a cache. Physical files are removed by grooming once no epoch references them. So "when does the communal bill go down after a DROP" is not the same question as Enterprise's "the file disappears immediately", and you verify it differently (object counts and capacity on the communal endpoint, not local `df`). This paragraph is documentation-based and was not exercised on the cluster.

## References

- Vertica 25.4, Partitioning tables (partitioning is a table property applied to every projection; the Tuple Mover creates ROS containers): <https://docs.vertica.com/25.4.x/en/admin/partitioning-tables/>
- Vertica 25.4, Dropping partitions (`DROP_PARTITIONS`, `force_split`, D lock compatibility): <https://docs.vertica.com/25.4.x/en/admin/partitioning-tables/managing-partitions/dropping-partitions/>
- Vertica 25.4, Archiving partitions (`MOVE_PARTITIONS_TO_TABLE`, object-level backup, staging table): <https://docs.vertica.com/25.4.x/en/admin/partitioning-tables/managing-partitions/archiving-partitions/>
- Vertica 25.4, `DROP_PARTITIONS` function reference: <https://docs.vertica.com/25.4.x/en/sql-reference/functions/management-functions/partition-functions/drop-partitions/>
