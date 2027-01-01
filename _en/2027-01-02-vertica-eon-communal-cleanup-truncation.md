---
layout: post_en
title: "EON Communal Cleanup and Truncation: Why communal_cleanup_records Has Zero Rows"
date: 2027-01-02 05:00:00 +0800
categories: vertica eon operations
tags: [vertica, eon, communal, cleanup, truncation, storage, operations]
description: "communal_cleanup_records lists leaked communal files detected by CLEAN_COMMUNAL_STORAGE, and depot_fetch_queue is a transient fetch queue. On 2027-01-02, read-only checks on the 3-node eondb cluster (Vertica v25.4.0-0, K-Safe=0) returned zero rows from both tables. v_catalog.catalog_truncation_status had one row with current_catalog_version=3755 and truncation_catalog_version=0, which differs from the official definition of up to date; SELECT on v_monitor.communal_truncation_status did not return within 60 seconds, so we can only confirm its three integer columns from the catalog and cannot call it zero rows."
image: /assets/images/og/vertica-eon-communal-cleanup-truncation-en.png
faq:
  - q: "Does zero rows in communal_cleanup_records mean communal storage has no extra files?"
    a: "No. The table lists leaked files detected by cleanup mechanisms such as CLEAN_COMMUNAL_STORAGE. On 2027-01-02, eondb returned zero rows; that only means no leaked file was recorded, not that every object in S3 was checked. We did not run CLEAN_COMMUNAL_STORAGE('false') or read the bucket listing."
  - q: "What should I make of the two different versions in catalog_truncation_status?"
    a: "Vertica's documentation says the catalog is up to date only when current_catalog_version equals truncation_catalog_version. On this eondb the values were 3755 and 0, so they did not match. catalog_sync_state showed sync_catalog_version=-1, sync_trailing_interval=3756, and last_sync_at=2000-01-01 (a sentinel) on all three nodes, while check_cluster_health() still returned Healthy. We did not run SYNC_CATALOG(), and the cause of the gap is unconfirmed."
  - q: "Does zero rows in depot_fetch_queue mean the depot is idle?"
    a: "No. depot_fetch_queue lists only files currently waiting to be fetched into the depot. It is a transient queue. On this cluster, depot_files had 1,976 files and 1,439 distinct storage_oids, storage_containers totaled 11,987,598,320 bytes (11.99 GB), and depot_fetches held 30 historical rows from 2026-11-09."
  - q: "How many rows does communal_truncation_status actually have?"
    a: "Multiple SELECT statements on eondb (v25.4.0-0) failed to return within 60 seconds on 2027-01-02, including count(*), so no row count was obtained; it is not correct to call it zero rows. EXPLAIN generated a plan scanning communal_truncation_status_p, and system_columns lists three integer columns: current_catalog_version, cluster_truncation_version, and epoch."
  - q: "When should I actively clean up communal storage?"
    a: "The 25.4 documentation lists node failure, an interrupted Enterprise-to-Eon migration, and restoring objects from backup, plus cleaning up data created by sandboxes. The flow is to run CLEAN_COMMUNAL_STORAGE('false') to report, then 'true' to enqueue files for the reaper, and optionally FLUSH_REAPER_QUEUE() to delete immediately. It requires a superuser and a maintenance window; this article was read-only and did not run it."
---

<!--more-->

---

## 1. The Short Version

If these four tables appear on an Eon Mode health checklist, it is easy to reach the wrong conclusion: "all zero rows, so communal storage is clean." Read-only checks on `eondb` (3 nodes, K-Safe=0, 4 shards, Vertica **v25.4.0-0**) on 2027-01-02 produced a more nuanced picture:

- **`v_monitor.communal_cleanup_records` = 0 rows.** It records "leaked communal files" detected by cleanup mechanisms such as `CLEAN_COMMUNAL_STORAGE`; it is neither an inventory of the bucket nor a success log for every cleanup.
- **`v_monitor.depot_fetch_queue` = 0 rows.** It shows only files currently waiting to be fetched into the depot; it is transient. Zero rows do not mean no fetch ever happened: `v_monitor.depot_fetches` had 30 historical rows from 2026-11-09.
- **`v_catalog.catalog_truncation_status` = 1 row: `current_catalog_version = 3755`, `truncation_catalog_version = 0`.** The documentation says the catalog is up to date only when the two values are equal; here they are not.
- The companion **`v_catalog.catalog_sync_state`** showed `sync_catalog_version = -1`, `sync_trailing_interval = 3756`, and `last_sync_at = 2000-01-01 00:00:00+00` (clearly a sentinel) on all three nodes—yet `check_cluster_health()` returned `Cluster State: Healthy.`
- **`v_monitor.communal_truncation_status` did not finish within 60 seconds.** Even `count(*)` timed out; after multiple attempts we never received a row, so **it cannot be reported as zero rows**. `system_columns` confirms three `int` columns: `current_catalog_version`, `cluster_truncation_version`, and `epoch`.
- **`v_monitor.truncated_schemata` (0 rows) is a name trap**: it records schemas whose names exceeded 128 characters and were shortened during a restore, not a catalog truncation event.

In one sentence: **these tables answer different questions; zero rows is an answer only once you know what the table records and when it is written.** The real finding here is not the three zeros; it is the 3755-versus-0 in `catalog_truncation_status`, plus a `communal_truncation_status` query that would not return.

![Where the EON communal cleanup and truncation tables sit: communal/depot and reaper flow on top; on 2027-01-02 the four tables returned zero rows, one row, and a query timeout]({{ '/assets/images/communal-cleanup-lifecycle.svg' | relative_url }}){: loading="lazy" }

---

## 2. Test Environment

| Item | Measured value |
|---|---|
| Database | `eondb` (EON), Vertica Analytic Database **v25.4.0-0** |
| Nodes | 3: `v_eondb_node0001`–`0003` (10.89.10.11–13), all `UP`, `is_primary = t`, `is_readonly = f` |
| K-Safe / Shards | **0**; 4 shards (`replica` + `segment0001`–`segment0003`), 6 subscriptions (3 replica, 1 each on the three segments) |
| Epoch | `current_epoch = 671`, `ahm_epoch = 670`, `last_good_epoch = 670`; `v_catalog.epochs` had one row (epoch 670, closed 2026-12-15 10:05:38 UTC) |
| Local objects | `v_monitor.storage_containers`: 1,448 rows (1,438 distinct `storage_oid`), `1,099,952,582` rows, `11,987,598,320` bytes (11.99 GB) |
| Depot limit | `storage_locations`: `max_size = 566,381,859,840` bytes per node (527.48 GiB), `disk_percent = 60%` |
| Communal | `s3://verticadb/eondb` (`location_usage = DATA`, `has_catalog = t`) |
| Test objects | **None**; strictly read-only. No DDL/DML, `CLEAN_COMMUNAL_STORAGE`, `FLUSH_REAPER_QUEUE`, `SYNC_CATALOG`, or configuration change |
| Time / tool | 2027-01-02 05:00–05:20 (Asia/Taipei); `/usr/bin/python3 ~/.hermes/scripts/sched/connect_eondb.py --sql "…"` |

```sql
=> SELECT version();
 Vertica Analytic Database v25.4.0-0

=> SELECT node_name, node_address, node_state, is_primary, is_readonly
   FROM v_catalog.nodes ORDER BY node_name;
      node_name      | node_address | node_state | is_primary | is_readonly
---------------------+--------------+------------+------------+-------------
 v_eondb_node0001    | 10.89.10.11  | UP         | t          | f
 v_eondb_node0002    | 10.89.10.12  | UP         | t          | f
 v_eondb_node0003    | 10.89.10.13  | UP         | t          | f
```

> Every number in this article comes from queries run on 2027-01-02. `eondb` is a shared cluster, so we only ran SELECT statements. Behavior and parameter names follow the 25.4 documentation; no change was verified on production.

---

## 3. How the Four Tables Fit Together

### 3.1 Separate data-file cleanup from catalog truncation

EON has two completely different paths:

1. **Data-file cleanup**: data lives in communal storage (`s3://verticadb/eondb` here), with the local depot acting as a cache. When objects expire, are deleted, or are no longer used, the reaper service deletes the communal files. If the normal mechanism misses a file, `CLEAN_COMMUNAL_STORAGE` and `communal_cleanup_records` are the remediation path.
2. **Catalog sync and truncation**: the catalog is stored in communal storage and nodes periodically sync it (`CatalogSyncInterval`, 5 minutes here). `catalog_truncation_status` compares the current version with the last synced CTV (catalog truncation version). `communal_truncation_status` reports cluster state during a catalog truncation event.

These are separate monitoring surfaces; you cannot substitute one table's numbers for another.

### 3.2 What each table does and what we saw

| System table | Documentation (25.4) | Columns | eondb on 2027-01-02 |
|---|---|---|---|
| `v_monitor.communal_cleanup_records` | Lists files Vertica considers leaked in communal storage: files detected as needing deletion but missed by normal cleanup | `detection_timestamp`, `location_path`, `file_name`, `size_in_bytes`, `queued_for_delete` | **0 rows** |
| `v_monitor.depot_fetch_queue` | "Files currently in the fetch queue of the Depot" | `node_name`, `sal_storage_id`, `transaction_id`, `source_file_name`, `destination_file_name`, `submission_time`, `arrival_time` | **0 rows** |
| `v_catalog.catalog_truncation_status` | How up to date the catalog is on communal storage; up to date when the two versions match; CTV is the version used to revive after crash/shutdown/hibernation | `current_catalog_version`, `truncation_catalog_version` | **1 row: 3755 \| 0** |
| `v_monitor.communal_truncation_status` | Cluster state during a catalog truncation event; the 25.4 docs list two VARCHAR columns | Actual `system_columns`: `current_catalog_version`, `cluster_truncation_version`, `epoch`, all `int` | **Query timed out; no row count** |
| `v_monitor.truncated_schemata` (name trap) | Original names of restored schemas truncated because the name exceeded 128 characters | `restore_time`, `session_id`, `user_id`, `user_name`, `transaction_id`, `original_schema_name`, `new_schema_name` | **0 rows** |

In addition, `v_catalog.archives`, `archive_restore_points`, `archive_restores`, `archive_restored_schemata`, and `archive_restored_tables` were all empty. That is consistent with `truncated_schemata` being empty, but for different reasons: the former means there were no archives/restore points, while the latter only gets rows when a restored schema name is too long.

### 3.3 Why the values are zero

- **Never triggered**: `communal_cleanup_records` only gets rows when cleanup mechanisms detect leaked files. This cluster has not run `CLEAN_COMMUNAL_STORAGE`, and there was no node failure, interrupted migration, or backup restore to trigger it.
- **A transient table is expected to be empty**: `depot_fetch_queue` is a "currently waiting" list. With no fetch in flight, zero rows is normal; history belongs in `depot_fetches`.
- **No restore event**: all five archive tables were empty, so there is no restore point; `truncated_schemata` would still only populate if a restored schema name were too long.
- **No documented retention guarantee**: the 25.4 docs do not state how long rows stay in `communal_cleanup_records`. Zero rows means "no rows in this table right now," not "no leak ever" or "no orphan files in the bucket." It is not an audit log.

### 3.4 How cleanup and catalog truncation actually work

The documented cleanup flow is:

```sql
-- Syntax illustration only; not executed here (requires superuser and changes communal storage)
SELECT CLEAN_COMMUNAL_STORAGE('false');  -- scan and report extra files without queueing deletes
SELECT CLEAN_COMMUNAL_STORAGE('true');   -- queue files for the reaper; results go to communal_cleanup_records
SELECT FLUSH_REAPER_QUEUE();             -- optionally delete queued files immediately
```

- `CLEAN_COMMUNAL_STORAGE` scans every communal storage location. The documentation lists node failure, an interrupted Enterprise-to-Eon migration, and restoring objects from backup as applicable events; it is also used when removing a sandbox. Only a **superuser** can call it.
- `true` (documented as the default) adds files to the reaper queue and returns immediately; the reaper removes them, or `FLUSH_REAPER_QUEUE` deletes them synchronously.
- Measured parameters here: `FileDeletionServiceInterval` = **60 seconds**, `DelayForDeletes` = **0** (a file is first removed from the depot; 0 means no delay before communal deletion), `ReaperCleanUpTimeoutAtShutdown` = **300 seconds**.
- Catalog sync: `CatalogSyncInterval` measured at **5 minutes**; `TruncationVersionLag` = **500** (the difference between the commit version and current truncation version; when exceeded, Vertica performs a catalog sync; 0 disables the service). The Health Watchdog documentation says it tracks this lag and can block **non-superuser** DDL/DML; our session was `dbadmin` (superuser), so we have no sample of being blocked.

---

## 4. Step-by-Step Measurements

### 4.1 Row counts

```sql
=> SELECT 'communal_cleanup_records' AS source, count(*) AS rows,
          coalesce(sum(size_in_bytes),0) AS bytes
   FROM v_monitor.communal_cleanup_records
   UNION ALL SELECT 'depot_fetch_queue', count(*), 0 FROM v_monitor.depot_fetch_queue
   UNION ALL SELECT 'truncated_schemata', count(*), 0 FROM v_monitor.truncated_schemata
   ORDER BY 1;
         source          | rows | bytes
-------------------------+------+-------
 communal_cleanup_records |    0 |     0
 depot_fetch_queue        |    0 |     0
 truncated_schemata       |    0 |     0

=> SELECT count(*) FROM v_monitor.depot_fetches;
 30
=> SELECT count(*) FROM v_catalog.catalog_truncation_status;
 1
```

The archive-related tables were all empty:

```sql
archives = 0; archive_restore_points = 0; archive_restores = 0;
archive_restored_schemata = 0; archive_restored_tables = 0
```

### 4.2 Get columns from `system_columns`

Querying `v_catalog.columns` for these system tables returned zero rows; we used `system_columns` instead:

```sql
=> SELECT table_schema, table_name, column_name, data_type
   FROM v_catalog.system_columns
   WHERE table_name IN ('communal_cleanup_records','communal_truncation_status',
     'catalog_truncation_status','truncated_schemata','depot_fetch_queue')
   ORDER BY table_schema, table_name, ordinal_position;
```

Key results:

| table_name | Columns (schema) |
|---|---|
| `communal_cleanup_records` | `detection_timestamp` timestamptz, `location_path` varchar(8192), `file_name` varchar(8192), `size_in_bytes` int, `queued_for_delete` boolean |
| `communal_truncation_status` | `current_catalog_version` int, `cluster_truncation_version` int, `epoch` int |
| `catalog_truncation_status` | `current_catalog_version` int, `truncation_catalog_version` int |
| `truncated_schemata` | `restore_time` timestamptz, `session_id` varchar(128), `user_id` int, `user_name` varchar(128), `transaction_id` int, `original_schema_name` varchar(128), `new_schema_name` varchar(128) |
| `depot_fetch_queue` | `node_name` varchar(128), `sal_storage_id` varchar(48), `transaction_id` int, `source_file_name` varchar(128), `destination_file_name` varchar(128), `submission_time` timestamptz, `arrival_time` timestamptz |

Note: the 25.4 docs describe the first two columns of `communal_truncation_status` as VARCHAR, but `system_columns` here reported three `int` columns (including `epoch`). For system tables, trust what the live catalog reports.

### 4.3 The strangest numbers: catalog sync state

```sql
=> SELECT current_catalog_version, truncation_catalog_version,
          current_catalog_version - truncation_catalog_version AS lag
   FROM v_catalog.catalog_truncation_status;
 current_catalog_version | truncation_catalog_version | lag
-------------------------+----------------------------+------
                    3755 |                          0 | 3755

=> SELECT node_name, sync_catalog_version, earliest_checkpoint_version,
          sync_trailing_interval, last_sync_at
   FROM v_catalog.catalog_sync_state ORDER BY node_name;
      node_name      | sync_catalog_version | earliest_checkpoint_version | sync_trailing_interval |      last_sync_at
---------------------+----------------------+-----------------------------+------------------------+------------------------
 v_eondb_node0001    |                   -1 |                           4 |                   3756 | 2000-01-01 00:00:00+00
 v_eondb_node0002    |                   -1 |                          15 |                   3756 | 2000-01-01 00:00:00+00
 v_eondb_node0003    |                   -1 |                          15 |                   3756 | 2000-01-01 00:00:00+00

=> SELECT check_cluster_health();
 Cluster State: Healthy.

=> SELECT count(*) FROM v_monitor.health_watchdog_blocked_transactions;
 0
```

How to read this:

- Per `CATALOG_TRUNCATION_STATUS`, the catalog on communal storage is up to date only when the two versions are **equal**; here `3755 ≠ 0`. CTV is the catalog version used when the cluster revives after a crash, shutdown, or hibernation.
- Per `CATALOG_SYNC_STATE`, each node reports the last catalog version it synchronized and when; here `sync_catalog_version = -1`, `last_sync_at` is the 2000-01-01 00:00:00+00 sentinel, and `sync_trailing_interval = 3756`.
- Related parameters are at defaults: `CatalogSyncInterval = 5 minutes`, `TruncationVersionLag = 500`, `HistoryRetentionEpochs = -1`, `EpochMapInterval = 180`. `v_catalog.epochs` has one row (epoch 670, 2026-12-15 10:05:38 UTC); the last node UP event was 2026-12-15 19:01:15 UTC.
- Yet `check_cluster_health()` returns Healthy and `health_watchdog_blocked_transactions` is empty. The docs also say the Health Watchdog only blocks **non-superuser** commands; this connection is `dbadmin` (superuser), so "we were not blocked" is not evidence of health.
- **We did not run `SYNC_CATALOG()`, so we cannot say whether the gap comes from this test cluster's history, display semantics, or a genuinely unsynchronized catalog.** What we can say is: if this cluster were shut down and revived tomorrow, CTV is the documented basis for revival, and on-call staff should not ignore the 3755/0 result.

### 4.4 `communal_truncation_status` is not zero rows; it returns nothing

First, the object and its catalog columns do exist:

```sql
=> EXPLAIN SELECT * FROM v_monitor.communal_truncation_status;
-- Plan excerpt:
-- StorageUnionStep: communal_truncation_status_p
--   Unc: Integer(8) / Unc: Integer(8)
-- ScanStep: communal_truncation_status_p
--   current_catalog_version / cluster_truncation_version
```

Actual SELECT attempts:

| Attempt | Query | Client timeout | Result |
|---|---|---|---|
| 1 | `select count(*) from v_monitor.communal_truncation_status` | 8 s (default) | No response; client timeout (wall 8.24 s) |
| 2 | `select * from v_monitor.communal_truncation_status limit 3` | 8 s | No response |
| 3 | `select count(*) from v_monitor.communal_truncation_status` (alternate port 3533) | 8 s | No response |
| 4 | `select current_catalog_version, cluster_truncation_version from v_monitor.communal_truncation_status` | 60 s | No response |

So the accurate statement is: **columns are visible, EXPLAIN produces a plan, but SELECT on v25.4.0-0 here never returned any row, so we cannot know the row count.** The earlier verification note said "no data found; confirm again"—the confirmation is that it is not zero rows; it is unqueryable within our timeouts.

There is also an operational side effect: after a client timeout, the statements remained as active statements in `v_monitor.sessions`; we tried `CLOSE_SESSION` and `INTERRUPT_STATEMENT`, and they were still visible at publication time. **Do not retry this table repeatedly with short client timeouts on a shared cluster.** In production, schedule a maintenance window and use a controlled session lifetime. We did not restart the cluster or issue further queries against this table.

### 4.5 Depot and upload ledgers: the tables with data show the lifecycle

| Table | Measured on this cluster |
|---|---|
| `v_monitor.depot_files` | 1,976 files, 1,439 distinct `storage_oid`, 3 nodes |
| `v_monitor.storage_containers` | 1,448 rows, 1,438 distinct oids, 1,099,952,582 rows, 11,987,598,320 bytes |
| `v_monitor.depot_uploads` | 2,924 rows, all `COMPLETED`, 77,005,926,489 bytes; 2026-11-09 07:31:24 → 2026-12-15 10:05:38 UTC; **0 rows in the last 7 days** |
| `v_monitor.depot_evictions` | 978 rows, all `DROP OBJECT`, 64,963,631,143 bytes; 2026-11-09 07:31:24 → 2026-12-12 22:25:51 UTC |
| `v_monitor.depot_fetches` | 30 rows, all on 2026-11-09 07:31:24–13:50:00; `fetch_time_ms` 0–3 ms; `wait_time_ms`, `response_time_ms` and similar columns NULL |

```sql
=> SELECT status, count(*) AS n, sum(file_size_bytes) AS bytes,
          min(start_time) AS first_ts, max(start_time) AS last_ts
   FROM v_monitor.depot_uploads GROUP BY 1;
   status  |  n   |     bytes     |            first_ts            |            last_ts
-----------+------+---------------+--------------------------------+-------------------------------
 COMPLETED | 2924 | 77005926489   | 2026-11-09 07:31:24.154172+00  | 2026-12-15 10:05:38.046023+00

=> SELECT count(*) AS n, coalesce(sum(file_size_bytes),0) AS bytes
   FROM v_monitor.depot_uploads WHERE start_time > now() - interval '7 day';
 0 | 0
```

These three populated tables clarify the depot's role: `depot_uploads` is the ledger of files uploaded from the depot to communal storage, `depot_evictions` is the ledger of files evicted from the depot, and `depot_fetches` is the ledger of files fetched from communal storage into the depot. `depot_fetch_queue` is only the **current queue** for that last path.

---

## 5. Cost and Capacity Analysis: You Cannot Read Communal Size from the Database Alone

### 5.1 Keep three sizes separate

| Item | Measured value | Interpretation |
|---|---|---|
| Current local depot objects | `storage_containers` total **11,987,598,320 bytes (11.99 GB)** | What the three depots actually hold; about 4.0 GB per node |
| Total depot capacity | `566,381,859,840` bytes per node (527.48 GiB); **1,699,145,579,520 bytes** across three | **0.71%** used; plenty of headroom |
| Historical communal uploads | `depot_uploads` cumulative **77,005,926,489 bytes (77.0 GB)** | A cumulative ledger of uploaded files, **not current bucket usage**; no new uploads since 2026-12-15 |
| Current communal total | **Not measured** | The database does not expose it; you need object-store tooling (we did not read the bucket listing) |
| Reclaimable leaked bytes | 0 recorded, since `communal_cleanup_records` has 0 rows | Only means nothing was recorded, not that the bucket has no extra files |

### 5.2 Why zero rows is not proof about the bucket

- `communal_cleanup_records.size_in_bytes` only gets values when leaks are detected. To obtain reclaimable capacity, you must first run `CLEAN_COMMUNAL_STORAGE('false')` or reconcile at the bucket level.
- The documentation warns that files with `queued_for_delete = true` may not be deleted yet, and a subsequent `CLEAN_COMMUNAL_STORAGE` call reports them again if still present. If rows do appear, do not treat `sum(size_in_bytes)` as deduplicated capacity; deduplicate by `location_path + file_name` or take only the latest `detection_timestamp`.
- `v_monitor.disk_storage` is filesystem-level (on this cluster, CATALOG and DATA paths on each node share the same used/free values), so it cannot estimate communal bucket or depot usage; earlier articles on this site documented the same behavior.

---

## 6. Common Mistakes and Anti-Patterns

1. **Treating zero rows as "no extra files in communal storage"**: `communal_cleanup_records` stores detection results, not a bucket inventory. Without a scan there are no rows. To prove cleanliness, run the dry-run or reconcile the bucket.
2. **Using cumulative `depot_uploads` bytes as current communal usage**: the cumulative figure is 77.0 GB, uploads in the last 7 days were 0, and local depot is 11.99 GB. They are three different views.
3. **Calling `communal_truncation_status` "no data"**: every attempt here hit a client timeout. "No response" and "returned zero rows" are different things.
4. **Guessing `truncated_schemata` from its name**: it is the restore-time mapping for schema names shortened past 128 characters, not catalog truncation. Likewise, `communal_truncation_status` is truncation-event state, not the leaked-file list.
5. **Assuming `catalog_truncation_status` always matches**: the 25.4 docs state the two versions must be equal. Here they were 3755 and 0; treating "one row" as "healthy" misses the signal.
6. **Looking for system-table columns in `v_catalog.columns` or tables in `v_catalog.tables`**: `v_catalog.columns` returned no rows for these system tables; use `v_catalog.system_columns` and `system_tables`.
7. **Running `SELECT * FROM v_monitor.communal_truncation_status` at peak**: even `count(*)` did not return here, and statements remained in `v_monitor.sessions` after client timeouts. Start with EXPLAIN and a controlled timeout/window.
8. **Ignoring who the health check applies to**: the Health Watchdog only blocks non-superusers. Seeing Healthy and zero blocked transactions as dbadmin does not prove regular users were unaffected.

---

## 7. Risks and Recommendations

### Safe now (read-only / low risk)

- **Add the three tables to daily checks** (these statements were executed successfully):

```sql
SELECT 'communal_cleanup_records' AS source, count(*) AS rows,
       coalesce(sum(size_in_bytes),0) AS bytes
FROM v_monitor.communal_cleanup_records
UNION ALL SELECT 'depot_fetch_queue', count(*), 0 FROM v_monitor.depot_fetch_queue
UNION ALL SELECT 'truncated_schemata', count(*), 0 FROM v_monitor.truncated_schemata
ORDER BY 1;

SELECT current_catalog_version, truncation_catalog_version,
       current_catalog_version - truncation_catalog_version AS lag
FROM v_catalog.catalog_truncation_status;

SELECT node_name, sync_catalog_version, earliest_checkpoint_version,
       sync_trailing_interval, last_sync_at
FROM v_catalog.catalog_sync_state ORDER BY node_name;
```

- **Suggested alert thresholds**:
  - Any rows in `communal_cleanup_records`, especially with `queued_for_delete = f` or growing bytes → inspect `location_path`, `file_name`, and `detection_timestamp`, and schedule cleanup if needed.
  - `depot_fetch_queue` > 0 across several consecutive checks → check whether the depot is full or load/eviction is abnormal (currently 0).
  - `catalog_truncation_status` versions unequal, or `catalog_sync_state.last_sync_at` stuck at the 2000-01-01 sentinel → this is the current state here. Do not dismiss it because `check_cluster_health()` says Healthy; investigate, especially before a planned shutdown.
  - Rows in `truncated_schemata` → only appear after restore; verify renamed schemas (currently 0).
- **Check CTV before maintenance, not node count**: per documentation, CTV determines the catalog version used to revive after crash/shutdown/hibernation. Record `catalog_truncation_status` and `catalog_sync_state` before a planned shutdown or migration.
- **Do not repeatedly query `communal_truncation_status` on a shared cluster**: it hung here and left sessions behind; agree on a window first.

### Requires change (window / approval; not tested here)

- **Leaked-file cleanup flow (superuser)**: first run `SELECT CLEAN_COMMUNAL_STORAGE('false');` to report only; after confirming `Total leaked files` and `Total size`, run with `'true'` to enqueue for the reaper and inspect `communal_cleanup_records.queued_for_delete`; use `SELECT FLUSH_REAPER_QUEUE();` when immediate deletion is needed. Not executed here.
- **Catch up catalog sync**: if the CTV gap is confirmed to be unexpected, the 25.4 docs allow `SELECT SYNC_CATALOG();` to sync the catalog to communal storage. Confirm with the team that this is a maintenance action, not part of a read-only check. We did not run it; the cause of 3755/0 remains unconfirmed.
- **Post-sandbox cleanup**: the documented flow is to remove active sandboxes, delete the `metadata/<sandbox>` path on communal storage, then call `CLEAN_COMMUNAL_STORAGE`. No sandbox exists here; not tested.
- **Tune cleanup parameters**: `FileDeletionServiceInterval` (60 s here), `DelayForDeletes` (0), and `ReaperCleanUpTimeoutAtShutdown` (300 s) are at defaults. Change only with a clear capacity or shutdown-time need, a change window, and a rollback plan.
- **Truly observe a truncation event**: this requires a crash/revive or restore drill on a disposable cluster. This cluster forbids such changes, so the root cause of the `communal_truncation_status` SELECT hang was not investigated further; only the symptom is recorded.

---

## 8. References

- Vertica 25.4 Documentation — COMMUNAL_CLEANUP_RECORDS  
  https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-monitor-schema/communal-cleanup-records/
- Vertica 25.4 Documentation — COMMUNAL_TRUNCATION_STATUS  
  https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-monitor-schema/communal-truncation-status/
- Vertica 25.4 Documentation — CATALOG_TRUNCATION_STATUS  
  https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-catalog-schema/catalog-truncation-status/
- Vertica 25.4 Documentation — CATALOG_SYNC_STATE  
  https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-catalog-schema/catalog-sync-state/
- Vertica 25.4 Documentation — TRUNCATED_SCHEMATA  
  https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-monitor-schema/truncated-schemata/
- Vertica 25.4 Documentation — CLEAN_COMMUNAL_STORAGE  
  https://docs.vertica.com/25.4.x/en/sql-reference/functions/management-functions/eon-functions/clean-communal-storage/
- Vertica 25.4 Documentation — Synchronizing metadata (CatalogSyncInterval, SYNC_CATALOG, CATALOG_SYNC_STATE, CATALOG_TRUNCATION_STATUS)  
  https://docs.vertica.com/25.4.x/en/eon/synchronizing-metadata
- Vertica 25.4 Documentation — Health Watchdog (Truncation Version Lag, WatchdogTimeoutInterval, non-superuser blocking)  
  https://docs.vertica.com/25.4.x/en/admin/monitoring/health-watchdog/
- Vertica 25.4 Documentation — Eon Mode parameters (DelayForDeletes, FileDeletionServiceInterval, ReaperCleanUpTimeoutAtShutdown, CatalogSyncInterval)  
  https://docs.vertica.com/25.4.x/en/sql-reference/config-parameters/eon-parameters
