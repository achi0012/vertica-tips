---
layout: post_en
title: "At 22% Free Disk: PURGE Returns 881 KB in 8.8 ms While mergeout Sits Still"
date: 2026-12-12 05:00:00 +0800
categories: vertica operations
tags: [vertica, disk, ros-pushback, space, purge, mergeout, operations]
description: "Measured remediation order on a single-node Vertica 25.4.0-0 with 203,516 MB (22%) free: deleting a whole month of 99,693 rows left used_bytes untouched and added a 100,402-byte delete vector, while PURGE_TABLE took 8.8 ms to drop the fully-deleted container and return 881,942 bytes (4 → 3 containers). The same PURGE returned in 1.3 ms and freed nothing on a container that was only 33% deleted — five minutes later the delete vector was still there. A 3.7-second burst of 1,150 single-row inserts created 1,150 ROS containers that mergeout collapsed back to 3 within a minute, so ContainersPerProjectionLimit=1024 pushback never reproduced here."
image: /assets/images/og/vertica-disk-pressure-ros-pushback-en.png
faq:
  - q: "Why does deleting a whole month with DELETE not shrink the disk at all?"
    a: "Because DELETE only writes a delete vector; the ROS container is untouched. After deleting the 99,693 rows of 2026-09 (visible rows 400,000 → 300,307), projection_storage still reported ros_count=4 and used_bytes=3,538,229. The only new object was one delete vector holding 99,693 rows in 100,402 bytes — about 11.4% of the container's 881,942 bytes."
  - q: "How long does PURGE_TABLE take on data that was deleted entirely?"
    a: "8.8 ms. With the container 100% deleted, PURGE_TABLE('article_lab_diskpressure.events') moved ros_count from 4 to 3 and used_bytes from 3,538,229 to 2,656,287 — the 881,942 bytes it released match the container size exactly — and the delete vector went to zero. No data was rewritten; the container was simply discarded."
  - q: "Why does PURGE do nothing for a container that is only partly deleted?"
    a: "Because PURGE can only drop containers where every row is already deleted. After deleting 33,231 rows from the 2026-11 partition (a 33,500-byte delete vector, 3.8% of the container), PURGE_TABLE returned in 1.3 ms without freeing a byte; DO_TM_TASK('mergeout') returned in 1.2 ms, and after 90 seconds and then five minutes the delete vector was still there. Partial deletions need a container rewrite, which follows mergeout's own cadence (MergeOutInterval=300 seconds here)."
  - q: "How do you tell how close a cluster is to ROS pushback?"
    a: "Compare v_monitor.projection_storage.ros_count with ContainersPerProjectionLimit (1024 here). The whole database held 1,480 containers over 75.47 GB; the worst projection, ADA.LOWIDOC_V6_super, had 267 containers — 26.1% of the limit — and the average container was 48.6 MB. Read container count together with the rate of new containers, because pushback only happens when mergeout cannot keep up."
---
<!--more-->

## The short answer

Under disk pressure the expensive mistake is not deleting data — it is **doing it in the wrong order**. On one 400,000-row table with four monthly partitions, four actions, all timed on Vertica 25.4.0-0:

| Action | Measured time | Actually reclaimed | Containers |
|---|---|---|---|
| `DELETE` a whole month (99,693 rows) | 18.9 ms | **0 bytes**, plus a 100,402-byte delete vector | 4 → 4 |
| `DO_TM_TASK('mergeout', …)` after that | returns in 1.2 ms | still 0 bytes after 90 s | 4 → 4 |
| `PURGE_TABLE` (container 100% deleted) | 8.8 ms | **881,942 bytes** | 4 → 3 |
| `PURGE_TABLE` (container 33,231 rows deleted) | returns in 1.3 ms | 0 bytes, delete vector still present after 5 min | 3 → 3 |

In one sentence: **`DELETE` only keeps score, `PURGE` actually drops files, and `PURGE` is instantaneous only when every row in the container is already gone.** The rest waits for `mergeout` to rewrite the container, and rewriting needs free space — which is exactly what you do not have at 22% free.

This article is for the DBA who gets paged at 3 a.m.: inventory first, then work out how far you are from ROS pushback, then act in order — followed by five ways to fool yourself, including a transaction that was never committed.

## Test environment

- Vertica **v25.4.0-0**, Community Edition, single node `v_testdb_node0001`
- File system: 696,723 MB used / 203,516 MB free (22%); CATALOG and DATA,TEMP share it
- Lab schema `article_lab_diskpressure`: `PARTITION BY date_trunc('month', ts)`, 400,000 rows across four months, 3,538,229 bytes
- EON comparison: `eondb` v25.4.0-0, 3 nodes, K-Safe=0, 4 shards, **read-only throughout**
- Every lab object was dropped with `DROP SCHEMA … CASCADE` before publishing; all cluster-wide numbers were re-queried the same day

## Step one: inventory before you touch anything

The first query at 3 a.m. is not `DROP`. It is "who is holding what". All five queries below are read-only.

### 1. Node headroom

```sql
=> SELECT storage_usage, disk_space_used_mb, disk_space_free_mb, disk_space_free_percent
   FROM v_monitor.disk_storage ORDER BY 1;
 storage_usage | disk_space_used_mb | disk_space_free_mb | disk_space_free_percent
---------------+---------------------+--------------------+-------------------------
 CATALOG       |              696,723 |            203,516 | 22%
 DATA,TEMP     |              696,723 |            203,516 | 22%
```

The two identical rows are not a bug: `v_monitor.disk_storage` reports at the **file-system** level, and here CATALOG and DATA,TEMP live on the same file system. That also means the view cannot size the catalog directory — only show what the whole file system has left.

### 2. Total ROS containers and average size

```sql
=> SELECT count(*) AS containers, sum(used_bytes) AS bytes,
          round(sum(used_bytes)/1024.0^3, 2) AS gib
   FROM v_monitor.storage_containers;
 containers |     bytes      | gib
------------+----------------+-------
      1,480 | 75,465,522,102 | 70.28
```

1,480 containers averaging **48.6 MB**. Too many small containers is the leading indicator that mergeout will fall behind.

### 3. Who owns the most containers (pushback risk ranking)

```sql
=> SELECT anchor_table_schema AS sch, projection_name, ros_count, row_count, used_bytes
   FROM v_monitor.projection_storage ORDER BY ros_count DESC LIMIT 5;
 sch |       projection_name        | ros_count | row_count | used_bytes
-----+------------------------------+-----------+-----------+------------
 ADA | LOWIDOC_V6_super             |       267 |   920,871 | 137,250,436
 lowi| lowidoc_super                |       131 |   854,597 | 7,222,899,969
 lowi| lowidoc_by_date              |        73 |   854,548 |  10,357,721
 lowi_rap | judicial_super          |        57 | 22,661,209| 44,225,562,112
 lowi| lowi_simulation_action_super |        38 |       226 |      41,933
```

The limit is `ContainersPerProjectionLimit` (1024 here), so the worst projection sits at **267 / 1024 = 26.1%**. Note `lowi.lowidoc_super`: 854,597 rows in 131 containers. Size is not the problem — the **write pattern** is.

### 4. Delete vector share

```sql
=> SELECT count(*) AS dv_files, sum(deleted_row_count) AS dv_rows, sum(used_bytes) AS dv_bytes
   FROM v_monitor.delete_vectors;
 dv_files | dv_rows | dv_bytes
----------+---------+----------
      153 | 291,648 |   682,801
```

Across 75.47 GB of ROS, delete vectors account for 682,801 bytes — **0.0009%** — covering 0.027% of the rows. That number matters: if the disk is filling up and your delete vectors are in this range, the problem is **the data itself**, not deletions, and running PURGE a hundred times will not help. The worst single table is `lowi_rap.judicial_super` with 111 delete-vector files, 143,151 rows, 370,602 bytes against 44.2 GB of containers — still 0.0008%.

### 5. The parameters that define the thresholds

```sql
=> SELECT parameter_name, current_value FROM configuration_parameters
   WHERE parameter_name IN ('ContainersPerProjectionLimit','MergeOutInterval',
         'MaxMrgOutROSSizeMB','MaxDVROSPerContainer','SmallROSSize') ORDER BY 1;
        parameter_name        | current_value
------------------------------+---------------
 ContainersPerProjectionLimit | 1024
 MaxDVROSPerContainer         | 10
 MaxMrgOutROSSizeMB           | -1
 MergeOutInterval             | 300
 SmallROSSize                 | 0
```

`MaxMrgOutROSSizeMB = -1` means mergeout puts no cap on the resulting container size, and `SmallROSSize = 0` means small ROS get no special treatment. Both make mergeout aggressive here, which directly shapes the pushback test below.

## ROS pushback: the limit is 1,024, and this box cannot reach it

### What causes it

Each projection on each node has a cap on ROS containers (`ContainersPerProjectionLimit`, 1,024 by default). If containers appear faster than mergeout consumes them, the count climbs; hitting the cap triggers **ROS pushback**: new writes are pushed back, `COPY`/`INSERT` start failing or slowing down, and queries degrade because every plan has more containers to scan.

Three classic causes, all about "small and frequent": streaming loads of a few hundred rows at a time, one `COPY` per file, and single-row `INSERT` transaction patterns.

### Test: 1,150 containers in 3.7 seconds, then mergeout eats them

A two-column table in the lab schema, hammered with 1,150 single-row `INSERT`s (one transaction each):

```sql
-- burst3.sql: \set AUTOCOMMIT on, then 1,150 statements
INSERT INTO article_lab_diskpressure.rosburst VALUES (1, repeat('y',100));
...
```

Result (`time`, `vsql -f`):

```
real    0m3.730s
 ros_containers | bytes
----------------+-------
          1,150 |  2,973
 rows_in_table  | 1,150
```

3.7 seconds produced 1,150 ROS containers with **no error at all**; `v_monitor.storage_containers` really did hold 1,150 rows for that table, already past the 1,024 threshold. One minute later, the same query:

```sql
=> SELECT ros_count, row_count, used_bytes
   FROM v_monitor.projection_storage WHERE anchor_table_name = 'rosburst';
 ros_count | row_count | used_bytes
-----------+-----------+------------
         3 |     1,150 |      2,973
```

1,150 containers collapsed into 3, 2,973 bytes in total. **So this machine cannot reproduce the pushback error message.** A single node absorbing roughly 310 containers per second still loses to mergeout. That is reported as measured: this article observed containers crossing the limit and being merged away quickly, not an error code.

What you should judge is the **rate ratio**, not my absolute numbers:

- containers per second ≈ committed write statements per second (each small committed batch ≈ one container)
- mergeout's consumption rate depends on `MergeOutInterval` (300 s here) and `MaxMrgOutROSSizeMB`
- below the crossover point, `ros_count` rises monotonically; three days of rising counts on every check is the real pushback warning

On a cluster, divide by node count: the same 1,150 containers across 12 nodes is under 100 each, a completely different situation. **That is why "someone's blog says 1,024 blows up" does not hold here** — it depends on your own container distribution.

## Step two: DELETE does not give space back

```sql
=> BEGIN;
=> DELETE FROM article_lab_diskpressure.events
   WHERE ts >= '2026-09-01' AND ts < '2026-10-01';
 OUTPUT
--------
 99,693
Time: First fetch (1 row): 18.900 ms.
=> COMMIT;

=> SELECT count(*) FROM article_lab_diskpressure.events;
 300,307

=> SELECT ros_count, row_count, used_bytes FROM v_monitor.projection_storage
   WHERE anchor_table_schema = 'article_lab_diskpressure';
 ros_count | row_count | used_bytes
-----------+-----------+------------
         4 |   400,000 |   3,538,229     -- not one byte moved

=> SELECT count(*) AS dv_files, sum(deleted_row_count) AS dv_rows, sum(used_bytes) AS dv_bytes
   FROM v_monitor.delete_vectors WHERE schema_name = 'article_lab_diskpressure';
 dv_files | dv_rows | dv_bytes
----------+---------+----------
        1 |  99,693 |   100,402
```

Three things at once: 99,693 fewer visible rows, `used_bytes` unchanged to the byte, and a new 100,402-byte delete vector — about **11.4%** of the 881,942-byte container. Delete vectors cost roughly **1 byte per row**, small, but it is the invoice for space not yet returned.

`row_count` still showing 400,000 is normal: `projection_storage` does not refresh its row count after a DELETE. Read `v_monitor.partitions.deleted_row_count`, or just `count(*)`.

## Step three: PURGE does reclaim — but only whole containers, instantly

```sql
=> SELECT PURGE_TABLE('article_lab_diskpressure.events');
Time: First fetch (1 row): 8.803 ms.

=> SELECT ros_count, row_count, used_bytes FROM v_monitor.projection_storage
   WHERE anchor_table_schema = 'article_lab_diskpressure';
 ros_count | row_count | used_bytes
-----------+-----------+------------
         3 |   300,307 |   2,656,287

=> SELECT count(*) AS dv_files FROM v_monitor.delete_vectors
   WHERE schema_name = 'article_lab_diskpressure';
 dv_files
----------
        0
```

**8.8 ms.** Containers 4 → 3, `used_bytes` 3,538,229 → 2,656,287 — the 881,942 bytes released equal the partition container's size. This is a metadata operation: a container with no live rows is simply discarded, no rewrite, no temporary space. With a disk filling up, this is the only zero-cost reclamation available.

Partial deletion is a different story. Delete the first ten days of 2026-11 (33,231 rows):

```sql
=> DELETE FROM article_lab_diskpressure.events
   WHERE ts >= '2026-11-01' AND ts < '2026-11-11';
 OUTPUT: 33,231          -- 28.0 ms
=> SELECT count(*) AS dv_files, sum(deleted_row_count) AS dv_rows, sum(used_bytes) AS dv_bytes
   FROM v_monitor.delete_vectors WHERE schema_name = 'article_lab_diskpressure';
 dv_files | dv_rows | dv_bytes
----------+---------+----------
        1 |  33,231 |    33,500     -- 3.8% of 881,940

=> SELECT PURGE_TABLE('article_lab_diskpressure.events');
Time: First fetch (1 row): 1.313 ms.      -- returned, did nothing
```

After 90 seconds of polling the delete vector was still one file, 33,231 rows, 33,500 bytes. A follow-up `DO_TM_TASK('mergeout','article_lab_diskpressure.events')` returned in 1.2 ms, another 90 seconds passed, still nothing. Five minutes later:

```sql
=> SELECT ros_count, used_bytes FROM v_monitor.projection_storage
   WHERE anchor_table_name = 'events';
 ros_count | used_bytes
-----------+------------
         3 |   2,656,287
=> SELECT partition_key, ros_row_count, deleted_row_count, ros_size_bytes
   FROM v_monitor.partitions WHERE table_schema='article_lab_diskpressure' ORDER BY 1;
    partition_key    | ros_row_count | deleted_row_count | ros_size_bytes
---------------------+---------------+-------------------+----------------
 2026-10-01 00:00:00 |       100,307 |                 0 |        887,277
 2026-11-01 00:00:00 |        99,693 |            33,231 |        881,940
 2026-12-01 00:00:00 |       100,307 |                 0 |        887,070
```

Be precise about the conclusion: **reclaiming partial deletes is asynchronous, and issuing the command does not make it happen**. `PURGE`/`mergeout` queue work for the tuple mover, the rewrite happens on mergeout's cycle (`MergeOutInterval` = 300 s here), and it has to rewrite the whole container — which needs scratch space and can therefore fail precisely when the disk is nearly full.

For the record, I also ran a **database-wide** `DO_TM_TASK('mergeout')` without a target: it had not returned after 180 seconds, and I had to `close_session` to cancel it. At 1,480 containers and 75 GB, database-wide mergeout is not a "just run it while you're there" operation.

## Common mistakes and anti-patterns

### 1. Assuming DELETE returns space

Measured: after deleting 99,693 rows, `used_bytes` did not move by a single byte. Space comes back via `DROP_PARTITIONS`, `PURGE` (whole containers), or a mergeout rewrite — three actions whose costs differ by three orders of magnitude.

### 2. Deleted, but never committed — the 3 a.m. false alarm

`vsql` on this build defaults to **AUTOCOMMIT = off**:

```
$ printf '\\set\n' | vsql-testdb -f -
AUTOCOMMIT = 'off'
```

Which produces this:

```sql
=> DELETE FROM article_lab_diskpressure.events WHERE ts < '2026-10-01';
 OUTPUT: 99,693              -- looks successful
=> SELECT count(*) FROM article_lab_diskpressure.events;
 300,307                     -- consistent inside the same connection
-- connection closes without COMMIT
=> -- new connection
=> SELECT count(*) FROM article_lab_diskpressure.events;
 400,000                     -- everything is back, delete vector gone too
```

My first run of this experiment was fooled exactly this way: "deleted 99,693 rows", and after reconnecting the data was intact and no space had been reclaimed. The 100,402-byte delete vector vanished with the transaction.

Two correct habits: wrap DML in `BEGIN; … COMMIT;`, or put `\set AUTOCOMMIT on` at the top of the script. **And always verify a cleanup from a new connection** — never trust the session that ran the statement.

### 3. Reading small reclamations off `disk_space_free_mb`

Around a PURGE that returned 881,942 bytes, free MB measured 203,534 → 203,531 → 203,516 — it went **down**. Other workloads are writing to the same file system, and a megabyte-resolution gauge cannot show a sub-megabyte change. Watch `projection_storage.used_bytes` and `v_monitor.storage_containers` instead.

### 4. Running mergeout first when the disk is nearly full

mergeout rewrites containers, so the old and new container must coexist — it needs **a second copy's worth of space**. Starting a database-wide mergeout at 22% free can push you into write failures, after which even DROP will not work. The order is: `DROP_PARTITIONS` or `PURGE` first (metadata operations, no extra space), get headroom back, then deal with what needs rewriting.

### 5. Counting the catalog twice

`v_monitor.disk_storage` reports `CATALOG` and `DATA,TEMP` with identical numbers (696,723 MB used / 203,516 MB free here) because it reports the file system. To size the catalog you need `du -s -BG` on each node, and a normal account gets `Permission denied` (`/opt/data/<db>` belongs to dbadmin).

## Risks and recommendations

**Safe now (read-only / low risk)**

1. Snapshot the five inventory queries daily, keeping history for `ros_count` and `dv_bytes` — trends are what you can act on.
2. Set the alert at 50% of the limit (512 containers), not at 1,024.
3. Confirm whether your alerting reads `v_monitor.disk_storage` or an external agent; they drift apart.
4. Look for one-`COPY`-per-small-file loading. Batching or `COPY … SOURCE` drops container counts immediately (the burst test above is the counter-example).

**Needs a change window and approval**

1. `DROP_PARTITIONS`: fastest and safest, but only when the whole partition is disposable. The partition-lifecycle article in this series measured 3,265,567 bytes and 7 → 6 containers from a single statement on a seven-month table.
2. `PURGE_TABLE`: good for finishing off fully-deleted containers; do not expect instant results for partial deletes.
3. Changing `MergeOutInterval` or `MaxMrgOutROSSizeMB`: affects the tuple mover cluster-wide; measure I/O in a test environment first.
4. Adding disks or moving storage locations: last resort, and on EON you must reason about depot and communal storage separately.

## How EON differs (read-only measurements)

Same day on `eondb` (3 nodes, K-Safe=0, 4 shards):

```sql
=> SELECT s.node_name, count(*) AS containers, sum(s.used_bytes) AS bytes
   FROM v_monitor.storage_containers s GROUP BY 1 ORDER BY 1;
 v_eondb_node0001 | 495 | 3,997,367,922
 v_eondb_node0002 | 497 | 3,995,255,975
 v_eondb_node0003 | 471 | 3,994,975,354
```

1,463 containers, 11.16 GiB, averaging 751,555 rows per container. These containers are much "fatter" in rows but much smaller in bytes (about 8 MB each versus 48.6 MB on the Enterprise node), because EON ROS are cached objects in the depot that get uploaded and evicted as queries demand.

```sql
=> SELECT node_name, max_size_bytes, used_bytes FROM v_monitor.depot_sizes;  -- per node
 v_eondb_node0001 | 566,381,859,840 | 4,017,476,164
```

Depot ceiling 527.48 GB, actually used 3.74 GB — **0.709%**. `MaxDepotSizePercent` = 80, `DepotOperationsForQuery` = ALL, `UseDepotForReads/Writes` = 1. `v_monitor.disk_storage` on EON returns nine rows (CATALOG / DATA,TEMP / DEPOT × 3 nodes), all with the same used/free (696,655 MB used / 203,584 MB free / 22%) — again file-system level, useless for sizing the depot.

Three EON-specific judgement calls:

- **Dropping ROS does not free communal storage.** The data lives in communal storage; what disappears locally is a depot cache. Actually removing communal objects waits for retention/grooming after the purge, so watching only the local disk solves half the problem.
- **The depot has its own watermark.** `MaxDepotSizePercent` = 80 is relative to DATA; a full depot triggers eviction (this cluster: 1,991 depot files, 885 evictions, 2,846 uploads, 30 fetches). Writes do not fail outright, but queries go back to communal storage and latency rises.
- **`DO_TM_TASK` is not a universal lever.** On EON the tuple mover's work distribution follows shards and subscriptions, and `v_monitor.tuple_mover_operations` shows who is executing what; Enterprise has no such table, so observation techniques cannot be copied between the two.

## References

- Vertica 25.4 SQL Reference — PURGE: <https://docs.vertica.com/25.4.x/en/sql-reference/statements/purge/>
- Vertica 25.4 SQL Reference — DO_TM_TASK: <https://docs.vertica.com/25.4.x/en/sql-reference/statements/do-tm-task/>
- Vertica 25.4 Administrator's Guide — Managing storage: <https://docs.vertica.com/25.4.x/en/administrator-guide/managing-storage/>
- Vertica 25.4 Administrator's Guide — Managing data storage: <https://docs.vertica.com/25.4.x/en/administrator-guide/managing-data-storage/>
- Vertica 25.4 Administrator's Guide — Mergeout: <https://docs.vertica.com/25.4.x/en/administrator-guide/tuning/mergeout/>
