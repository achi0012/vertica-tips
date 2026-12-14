---
layout: post_en
title: "Epochs and Grooming in EON: Why Only One Epoch Remains"
date: 2026-12-15 05:00:00 +0800
categories: vertica eon operations
tags: [vertica, eon, epoch, grooming, ahm, checkpoint, restore-point, 25.4]
description: "EON uses an epoch map to track visible historical versions, and an advancing AHM plus epoch-map trimming to drop epochs no longer needed. Read-only measurements on the local three-node cluster (v25.4.0-0, K-Safe=0): current_epoch is 666, AHM and LGE are both 665, and v_catalog.epochs holds a single row for epoch 665. Yet 1,436 storage containers still carry epoch numbers from 10 to 665, and all 11.99 GB of data remains queryable. What gets trimmed is the epoch-number-to-time mapping, not the data."
image: /assets/images/og/vertica-eon-epoch-grooming-en.png
faq:
  - q: "v_catalog.epochs has only one row; is the catalog broken?"
    a: "No. The epoch map keeps only closed epochs between the AHM and the latest epoch, and v_catalog.epochs lists that map. Here current_epoch = 666, AHM = 665 and last_good_epoch = 665, so epoch 665 is the only closed epoch in range; the docs also say the table may return a varying number of rows depending on current commit activities. With HistoryRetentionTime = 0 the AHM sits right next to the latest epoch, so a single row is the default outcome."
  - q: "Where did the groomed epochs' data go?"
    a: "It is still there and still the current version. v_monitor.storage_containers has 1,436 rows with 266 distinct start_epoch values (10 to 665) totalling 11,987,595,789 bytes. The largest is mtk.partition_columns_super: one container per node, start_epoch = 194, 1,007,772,484 rows and 8,859,731,258 bytes, all queryable today. Trimming removes the epoch number's timestamp mapping, not the rows in ROS."
  - q: "Why does AT EPOCH 660 fail?"
    a: "It returns ERROR 3183: Epoch number out of range, with the hint Epochs prior to [665] do not exist, because the AHM is 665 and anything earlier is outside the historical window. AT TIME fails the same way: 2026-12-14 17:30 UTC gives ERROR 3185 (less than earliest epoch time 20:05:38.066841+00) and 20:10 UTC gives ERROR 3185 (greater than latest epoch time 20:05:38.066841+00)."
  - q: "How often does grooming run, and what does it cost?"
    a: "AdvanceAHMInterval is 180 seconds here. In the last 24 hours v_monitor.transactions recorded 480 Manage Epoch transactions and 480 Manage Epochs: Advance AHM transactions, all on node0001: one round every three minutes. Manage Epoch averages 3.94 ms (max 19.50 ms); Advance AHM averages 1.61 ms (max 8.96 ms). That is about 2.66 seconds of CPU per day."
  - q: "When does an epoch advance?"
    a: "Only when a write commits. Here v_monitor.transactions spans epochs 468 to 666: 196 epochs and 74,333 transactions, an average of 379 transactions per epoch. The 188 gaps longer than one minute average 2 h 13 m 29 s and reach 3 h 00 m 08 s. In the seven epochs queried (660 to 666), the first transaction of every new epoch is node0001's 'save consumption license metrics'; epoch 666 opened 2.8 ms after epoch 665 closed."
  - q: "How does this relate to restore points and backups?"
    a: "A restore point depends on the catalog versions and data files held in communal storage. v_catalog.catalog_sync_state shows sync_catalog_version = 3,721 and earliest_checkpoint_version = 1,734 here, a gap of 1,987 versions: anything earlier is no longer in communal. archives, archive_restore_points, all_restore_points and database_snapshots are all empty, so there is no restore point to test locally. The docs advise a fresh full backup when the latest backup's epoch already predates the current AHM."
---
<!--more-->

---

## 1. The short version

"How come v_catalog.epochs has only one row?" is one of the questions I hear most often about EON clusters. The catalog is not broken and the old data was not deleted: **the epoch map only lists versions between the AHM and the latest epoch, and the default retention policy shrinks that range to a single slot.**

This article reports read-only measurements on the local three-node EON cluster:

| Question | Measured answer (2026-12-15 05:xx Asia/Taipei) |
|----------|----------------------------------------------|
| How many rows in v_catalog.epochs? | **One**: epoch 665, close time `2026-12-14 20:05:38.066841+00` |
| What epoch are we on? | current_epoch = **666** (open); AHM = last_good_epoch = **665** |
| Was old data deleted? | **No**: 1,436 containers, 266 distinct start_epoch values (10–665), 11.99 GB |
| Can I still query history? | Only **epoch 665**; `AT EPOCH 660` returns ERROR 3183 |
| What is grooming doing? | `Manage Epoch` + `Advance AHM` every 3 minutes, **480 of each** in the last 24 hours |
| Why one row? | Because `HistoryRetentionTime = 0` keeps the AHM next to the latest epoch |

In one sentence: **what gets trimmed is the epoch map (the number-to-time mapping), not the data.** The 1.008-billion-row `mtk.partition_columns_super` was written in epoch 194; epoch 194 is long gone from `v_catalog.epochs`, yet the table queries fine today.

![EON epoch map and grooming measured locally: current epoch 666, AHM and LGE 665, v_catalog.epochs holds one row for 665, while containers still carry epoch numbers 10 through 665]({{ '/assets/images/eon-epoch-map.svg' | relative_url }}){: loading="lazy" }

---

## 2. Test environment

| Item | Value |
|------|-------|
| Database | `eondb` (Eon), 3 nodes, K-Safe = 0 |
| Version | `Vertica Analytic Database v25.4.0-0` |
| Shards | 4: `replica`, `segment0001`–`segment0003` |
| Nodes | `v_eondb_node0001`–`0003` (10.89.10.11–13), all UP |
| Communal storage | `s3://verticadb/eondb` |
| Data volume | 1,436 storage containers, 11,987,595,789 bytes, 1,099,952,567 rows |
| Measured | 2026-12-15 05:00–05:12 Asia/Taipei = 2026-12-14 21:00–21:12 UTC |
| Method | `/usr/bin/python3 ~/.hermes/scripts/sched/connect_eondb.py --sql` |

**Read-only throughout.** Only `SELECT`, system-function calls, and `AT EPOCH` / `AT TIME` historical queries. No `CREATE`, `DROP` or `ALTER`; no `MAKE_AHM_NOW()` or `SET_AHM_EPOCH()`; no configuration change; no node add or remove; no backup or restore.

Timestamps are UTC (the output carries `+00`); add 8 hours for Taipei. GB below is bytes divided by 1,000,000,000 (shown next to the raw `used_bytes`), while GiB means 1,073,741,824 bytes.

---

## 3. The five epoch milestones and the epoch map

The docs split the epoch life cycle into five milestones. Line them up against this cluster:

| Milestone | Definition (docs) | Local value |
|-----------|-------------------|-------------|
| Current epoch (CE) | The open epoch currently taking writes | 666 |
| Latest epoch (LE) | The most recently closed epoch | 665 |
| Checkpoint epoch (CPE) | **Enterprise Mode only**: latest epoch consistent across all projections on a node | Not applicable in EON (see below) |
| Last good epoch (LGE) | Minimum checkpoint epoch consistent across all nodes | 665 (`SYSTEM`) |
| Ancient history mark (AHM) | Oldest epoch accessible to historical queries; deleted data before it is purgable | 665 |

The docs also say that under default settings a healthy system keeps AHM, LGE and CPE equal to the latest epoch, or one less than the current epoch. Here `CE 666 / LE 665 / LGE 665 / AHM 665` fits that shape exactly.

The **epoch map**, per the docs, is a catalog object listing the closed epochs from the AHM to the latest epoch. `v_catalog.epochs` prints that map, so its row count is not "how many epochs ever existed" but "how many remain in the map right now".

One EON wrinkle on CPE: the system-table docs state that `PROJECTION_CHECKPOINT_EPOCHS` **applies only to Enterprise Mode**. Locally:

```sql
=> SELECT count(*) FROM v_catalog.projection_checkpoint_epochs;
 count
-------
     0
```

Zero rows matches the documentation; it is not an anomaly. The count of stale projections is also zero:

```sql
=> SELECT count(*) FROM v_catalog.projections WHERE is_up_to_date = 'f';
 count
-------
     0
```

So the classic Enterprise reason for a frozen AHM (an unrefreshed projection) does not apply here.

---

## 4. Measurement 1: one row in v_catalog.epochs is normal

Start with the three core queries.

```sql
=> SELECT current_epoch, ahm_epoch, last_good_epoch, refresh_epoch,
          catalog_revision_number, ros_used_bytes, ros_row_count
   FROM system;
```

```
current_epoch | ahm_epoch | last_good_epoch | refresh_epoch | catalog_revision_number | ros_used_bytes | ros_row_count
--------------+-----------+-----------------+---------------+-------------------------+----------------+---------------
          666 |       665 |             665 |            -1 |                    3721 |    11987595789 |    1099952567
```

```sql
=> SELECT epoch_close_time, epoch_number FROM v_catalog.epochs;
```

```
       epoch_close_time        | epoch_number
-------------------------------+--------------
 2026-12-14 20:05:38.066841+00 |          665
```

```sql
=> SELECT get_current_epoch() AS ce, get_last_good_epoch() AS lge, get_ahm_epoch() AS ahm;
```

```
 ce  | lge | ahm
-----+-----+-----
 666 | 666 | 665
```

Put the numbers together: current 666, latest closed 665, AHM 665. The epoch map's range is `[AHM, LE] = [665, 665]`, so **there is room for exactly one closed epoch**, hence one row in `v_catalog.epochs`. Nothing is corrupted; the mechanism is working as designed.

`get_ahm_time()` confirms the boundary:

```sql
=> SELECT get_ahm_time();
        get_ahm_time
-----------------------------
 Current AHM Time: 2026-12-14 20:05:38.066841+00
```

One small discrepancy deserves an honest note: **`SYSTEM.last_good_epoch` is 665 while `get_last_good_epoch()` returns 666**, consistently across two back-to-back calls. The docs do not explain the off-by-one (the function page only says "Returns the last good epoch number", and the `SYSTEM` page says the column stores the cluster LGE), so I will not invent a reason. For monitoring, stick with the `SYSTEM` columns: they share a snapshot view with `v_catalog.epochs` and `ahm_epoch`.

---

## 5. Measurement 2: where the old epochs' data went

The answer is "still in place, just without a timestamp mapping". Start with the epoch labels on containers:

```sql
=> SELECT count(*) AS containers, count(DISTINCT start_epoch) AS epochs,
          min(start_epoch) AS min_e, max(start_epoch) AS max_e,
          sum(used_bytes) AS used_bytes
   FROM v_monitor.storage_containers;
```

```
 containers | epochs | min_e | max_e | used_bytes
------------+--------+-------+-------+------------
       1436 |    266 |    10 |   665 | 11987595789
```

1,436 containers carry **266 distinct `start_epoch` values, from 10 to 665**. Run `start_epoch` through `to_timestamp()` and you get 1970-01-01, because it is a logical version number, not Unix seconds.

Who holds the space:

```sql
=> SELECT start_epoch, count(*) AS containers, sum(used_bytes) AS bytes
   FROM v_monitor.storage_containers GROUP BY 1 ORDER BY bytes DESC LIMIT 3;
```

```
 start_epoch | containers |    bytes
-------------+------------+------------
         194 |          3 | 8859731258
         229 |          3 |  382685908
          19 |          3 |  341623643
```

The top entry is three containers at epoch 194, 8,859,731,258 bytes (73.9% of the cluster's 11.99 GB). Which table is that?

```sql
=> SELECT node_name, schema_name, projection_name, total_row_count,
          used_bytes, start_epoch, end_epoch
   FROM v_monitor.storage_containers WHERE start_epoch = 194 ORDER BY node_name;
```

```
     node_name     | schema_name |     projection_name     | total_row_count | used_bytes | start_epoch | end_epoch
-------------------+-------------+-------------------------+-----------------+------------+-------------+-----------
 v_eondb_node0001  | mtk         | partition_columns_super |       336125677 | 2954595943 |         194 |       194
 v_eondb_node0002  | mtk         | partition_columns_super |       335881586 | 2952943511 |         194 |       194
 v_eondb_node0003  | mtk         | partition_columns_super |       335765221 | 2952191804 |         194 |       194
```

That is **1,007,772,484 rows and 8,859,731,258 bytes, all written in epoch 194**. Today `current_epoch` is 666, 472 epochs later, and the table still queries and returns data. So what grooming removed was not "the data at that version" but "that version's time coordinate in the epoch map".

Two more witnesses that old numbers remain alive:

```sql
=> SELECT count(*) AS rows_, count(DISTINCT query_start_epoch) AS epochs,
          min(query_start_epoch) AS min_e, max(query_start_epoch) AS max_e
   FROM v_monitor.query_profiles;
```

```
 rows_ | epochs | min_e | max_e
-------+--------+-------+-------
  6969 |    639 |     1 |   666
```

```sql
=> SELECT count(*) AS txns, count(DISTINCT start_epoch) AS epochs,
          min(start_timestamp) AS oldest, max(start_timestamp) AS newest
   FROM v_monitor.transactions;
```

```
 txns  | epochs |              oldest               |              newest
-------+--------+-----------------------------------+-----------------------------------
 74333 |    196 | 2026-11-27 09:50:36.007458+00:00 | 2026-12-14 21:10:13.098115+00:00
```

`query_profiles` still shows **639 distinct `query_start_epoch` values from 1 to 666**, and `transactions` still holds **196 epochs from 468 to 666 starting 2026-11-27**. In other words:

- **The epoch map was trimmed**: `v_catalog.epochs` has only 665.
- **Data and records kept their numbers**: containers span 10–665, query_profiles 1–666, transactions 468–666.

These are consistent because each one preserves "the number written at the time", not the time mapping. The epoch label on a row persists; but a historical query only works if that epoch is still in the map.

---

## 6. Measurement 3: when grooming runs and what it costs

"Grooming" is not a Vertica command name; this article uses it as an umbrella for a set of automatic clean-up steps: **advancing the AHM, keeping the epoch map to AHM–LE, having the Tuple Mover purge deleted data once its epoch is before the AHM, plus catalog sync and truncation in communal storage on EON**. All of it is background work, not something a DBA runs.

### 6.1 Heartbeat: every three minutes

`AdvanceAHMInterval` controls how often retention is checked; here it is 180 seconds (the default):

```sql
=> SELECT parameter_name, current_value FROM configuration_parameters
   WHERE parameter_name IN ('HistoryRetentionTime','HistoryRetentionEpochs',
                            'AdvanceAHMInterval','EpochMapInterval',
                            'AHMBackupManagement','TruncationVersionLag',
                            'SnapshotRetentionTime','CatalogSyncInterval')
   ORDER BY 1;
```

```
        parameter_name         | current_value
-------------------------------+---------------
 AHMBackupManagement           | 0
 AdvanceAHMInterval            | 180
 CatalogSyncInterval           | 5 minutes
 EpochMapInterval              | 180
 HistoryRetentionEpochs        | -1
 HistoryRetentionTime          | 0
 SnapshotRetentionTime         | 691200
 TruncationVersionLag          | 500
```

`v_monitor.transactions` shows it actually happening. Over the last 24 hours:

```sql
=> SELECT split_part(description, '''', 2) AS label, count(*) AS n,
          round(avg(extract(epoch FROM (end_timestamp - start_timestamp)) * 1000), 2) AS avg_ms,
          round(max(extract(epoch FROM (end_timestamp - start_timestamp)) * 1000), 2) AS max_ms
   FROM v_monitor.transactions
   WHERE start_timestamp > now() - interval '1 day'
     AND (description LIKE 'Txn: % ''Manage Epoch'''
          OR description LIKE 'Txn: % ''Manage Epochs: Advance AHM''')
   GROUP BY 1 ORDER BY 2 DESC;
```

```
             label            |  n  | avg_ms | max_ms
------------------------------+-----+--------+--------
 Manage Epoch                 | 480 |   3.94 |  19.50
 Manage Epochs: Advance AHM   | 480 |   1.61 |   8.96
```

**480 of each per 24 hours is exactly one round every three minutes**, all on `v_eondb_node0001`. The same filter over the last hour returns 40 rows, consistent with about 20 rounds. Each call is millisecond-scale: 3.94 ms + 1.61 ms, under three seconds of CPU a day. That is the counter-example to "grooming is expensive, do not run it often": it is cheap and it never stops.

### 6.2 When an epoch advances

An epoch does not increment on every transaction; **a write commit** closes the open epoch and opens a new one. The cadence here:

```sql
=> SELECT min(n) AS min_txn, round(avg(n),1) AS avg_txn, max(n) AS max_txn,
          count(*) AS epochs
   FROM (SELECT start_epoch, count(*) AS n FROM v_monitor.transactions GROUP BY 1) x;
```

```
 min_txn | avg_txn | max_txn | epochs
---------+---------+---------+--------
       3 |   379.0 |    6802 |    196
```

196 epochs absorbed 74,333 transactions: **an average of 379 transactions share one epoch**. Now the boundaries:

```sql
=> SELECT min(gap) AS min_gap, avg(gap) AS avg_gap, max(gap) AS max_gap
   FROM (SELECT start_ts - lag(start_ts) OVER (ORDER BY start_ts) AS gap
         FROM (SELECT start_epoch, min(start_timestamp) AS start_ts
               FROM v_monitor.transactions GROUP BY 1) x) y
   WHERE gap > interval '1 minute';
```

```
       min_gap        |          avg_gap           |       max_gap
----------------------+----------------------------+---------------------
 0:19:46.927964        | 2:13:29.051231             | 3:00:08.890289
```

(Minimum 19 m 46 s, maximum 3 h 00 m 08 s; only gaps above one minute are counted, excluding the very short gaps produced around the node restart.)

Why do the boundaries look like that? Look at the first transaction of each epoch:

```sql
=> SELECT start_epoch, start_timestamp, node_name, description
   FROM (SELECT *, row_number() OVER (PARTITION BY start_epoch ORDER BY start_timestamp) AS rn
         FROM v_monitor.transactions WHERE start_epoch >= 660) x
   WHERE rn = 1 ORDER BY start_epoch;
```

```
 start_epoch |          start_timestamp          |     node_name     |                    description
-------------+-----------------------------------+-------------------+---------------------------------------------------
         660 | 2026-12-14 03:25:38.077832+00:00 | v_eondb_node0001  | Txn: a000000001ca38 'save consumption license metrics'
         661 | 2026-12-14 06:05:38.074079+00:00 | v_eondb_node0001  | Txn: a000000001cb75 'save consumption license metrics'
         662 | 2026-12-14 08:45:38.075570+00:00 | v_eondb_node0001  | Txn: a000000001ccb2 'save consumption license metrics'
         663 | 2026-12-14 11:45:38.080118+00:00 | v_eondb_node0001  | Txn: a000000001ce17 'save consumption license metrics'
         664 | 2026-12-14 14:25:38.076018+00:00 | v_eondb_node0001  | Txn: a000000001cf56 'save consumption license metrics'
         665 | 2026-12-14 17:25:38.066155+00:00 | v_eondb_node0001  | Txn: a000000001d0ba 'save consumption license metrics'
         666 | 2026-12-14 20:05:38.069636+00:00 | v_eondb_node0001  | Txn: a000000001d1f4 'save consumption license metrics'
```

In the queried **seven epochs 660 through 666, the first transaction of every new epoch is node0001's "save consumption license metrics"**; no other writes moved the boundary, so it lands on that periodic commit. Epoch 665 closed at `20:05:38.066841` and the first transaction of epoch 666 started at `20:05:38.069636`, **2.8 ms later**.

At query time (21:08 UTC), epoch 666 had been open for 1 h 2 m 37 s. This also explains why today's epoch count is not today's commit count: **666 is an epoch number, not a commit counter.**

---

## 7. Measurement 4: the historical window is a single point

The `AT EPOCH` and `AT TIME` errors are the most direct evidence of where the old epochs went:

```sql
=> AT EPOCH 660 SELECT count(*) FROM online_sales.online_sales_fact;
ERROR 3183:  Epoch number out of range
HINT:  Epochs prior to [665] do not exist. Epochs [666] and later have not yet closed
```

```sql
=> AT EPOCH 665 SELECT count(*) FROM online_sales.online_sales_fact;
 count
---------
 5000000
```

```sql
=> AT EPOCH LATEST SELECT count(*) FROM online_sales.online_sales_fact;
 count
---------
 5000000
```

Both directions of `AT TIME` were tried:

```sql
=> AT TIME '2026-12-14 17:30:00+00' SELECT count(*) FROM online_sales.online_sales_fact;
ERROR 3185:  Epoch time out of range
DETAIL:  Specified time is less than earliest epoch time: 2026-12-14 20:05:38.066841+00

=> AT TIME '2026-12-14 20:10:00+00' SELECT count(*) FROM online_sales.online_sales_fact;
ERROR 3185:  Epoch time out of range
DETAIL:  Specified time is greater than latest epoch time: 2026-12-14 20:05:38.066841+00
```

A subtle detail: the `AT TIME` error messages compare against "earliest epoch time" and "latest epoch time", and both land on epoch 665's close time `20:05:38.066841` here. With AHM = LE = 665, **the only queryable instant is that point**. One minute earlier or later both return ERROR 3185.

Why so narrow? Two retention parameters:

- `HistoryRetentionTime = 0`: documented as how long deleted data is kept (seconds); 0 means **history is kept only while nodes are down**, so in normal operation the AHM sits next to the current epoch. This is the default.
- `HistoryRetentionEpochs = -1`: epoch-map trimming by epoch count is disabled.

The docs are explicit: when both are set, `HistoryRetentionTime` takes precedence, and with 0 "the AHM is 1 less than the current epoch when the database is running properly". Here that is `AHM 665 / current 666`. Nobody ate the history; **the default policy only keeps one closed epoch of it**.

---

## 8. EON-specific: communal catalog truncation and restore points

EON adds a layer: catalog versions in communal storage. `v_catalog.catalog_sync_state`:

```sql
=> SELECT node_name, sync_catalog_version, earliest_checkpoint_version,
          sync_trailing_interval, last_sync_at
   FROM v_catalog.catalog_sync_state ORDER BY node_name;
```

```
     node_name     | sync_catalog_version | earliest_checkpoint_version | sync_trailing_interval |           last_sync_at
-------------------+----------------------+-----------------------------+------------------------+----------------------------------
 v_eondb_node0001  |                 3721 |                        1734 |                      0 | 2026-12-14 20:10:51.039097+00:00
 v_eondb_node0002  |                 3721 |                        1734 |                      0 | 2026-12-14 20:10:48.038874+00:00
 v_eondb_node0003  |                 3721 |                        1734 |                      0 | 2026-12-14 20:10:48.038653+00:00
```

- All three nodes show `sync_catalog_version` **3,721** and `sync_trailing_interval = 0`, so nobody is behind.
- `earliest_checkpoint_version` is **1,734**, the oldest catalog checkpoint still held in communal storage. From 1,734 to 3,721 is **1,987 versions**; anything older is gone from communal.
- Sync state:

```sql
=> SELECT current_catalog_version, truncation_catalog_version FROM v_catalog.catalog_truncation_status;
 current_catalog_version | truncation_catalog_version
-------------------------+----------------------------
                    3721 |                       3721

=> SELECT current_catalog_version, cluster_truncation_version FROM v_monitor.communal_truncation_status;
 current_catalog_version | cluster_truncation_version
-------------------------+---------------------------
                    3721 |                       3721
```

Both read 3,721/3,721: the catalog is synced to communal and there is no truncation lag. `CatalogSyncInterval` is 5 minutes and `TruncationVersionLag` is 500 (the Health Watchdog threshold). `last_sync_at` sits at 20:10 UTC, about an hour before the query; there had been no new catalog version (`catalog_revision_number` is still 3,721), so there was nothing to record. That does not mean the sync service is down.

As for restore points and backups, **there is nothing local to test**:

```sql
=> SELECT count(*) FROM v_monitor.archives;
 0
=> SELECT count(*) FROM v_monitor.archive_restore_points;
 0
=> SELECT count(*) FROM v_catalog.all_restore_points;
 0
=> SELECT count(*) FROM v_monitor.database_snapshots;
 0
```

`archives`, `archive_restore_points`, `all_restore_points` and `database_snapshots` are all empty. From the documentation (not tested here):

- An in-db restore point is a copy-free backup of the catalog state and object references; you first `CREATE ARCHIVE`, and each archive caps its count with `LIMIT`, dropping the oldest when full.
- Restore points live in-database, so they are lost if communal storage is lost; the docs recommend `vbr` for external copies.
- On the backup side, the docs say to take a new full backup **if the epoch of the latest backup predates the current ancient history mark**. With `HistoryRetentionTime = 0`, the AHM hugs the current epoch, so a backup's epoch can fall behind the AHM within a few epochs.

`SnapshotRetentionTime = 691200` seconds (8 days) governs database snapshots like those in `v_monitor.database_snapshots`; that table is empty here, so nothing was verified. Confusing it with a restore point's archive `LIMIT` will tune the wrong knob.

> **Not tested on this cluster**: `CREATE ARCHIVE`, `SAVE RESTORE POINT`, `REMOVE RESTORE POINT`, any revive, `MAKE_AHM_NOW()`, `SET_AHM_EPOCH()`, changing `HistoryRetentionTime` / `HistoryRetentionEpochs`, or creating a database snapshot. All are mutating operations; per the SOP this article stays read-only and labels those passages as documentation summaries.

---

## 9. Cost analysis: grooming is nearly free; the price is the history window

The measured costs side by side:

| Item | Measured | Note |
|------|----------|------|
| Manage Epoch | 480/24h, avg 3.94 ms, max 19.50 ms | all on node0001 |
| Manage Epochs: Advance AHM | 480/24h, avg 1.61 ms, max 8.96 ms | paired with Manage Epoch |
| Combined | about 5.55 ms/round × 480 = 2.66 s/day | millisecond-scale background work |
| `v_catalog.epochs` | 1 row | a projection of the epoch map, not a table scan |
| Communal catalog | current 3,721, earliest 1,734 | a 1,987-version gap retained |
| `v_monitor.transactions` | 74,333 rows, 196 epochs, ~17.4 days | this table remembers far longer than the epoch map |

"Grooming is cheap" does not mean it is irrelevant, because **what it sets is not cost but how far back you can look**:

- Here the historical window is **one epoch** (roughly the version three minutes ago, pinned at 20:05:38).
- Want "this time yesterday"? You must push the AHM back 24 hours, i.e. `ALTER DATABASE DEFAULT SET HistoryRetentionTime = 86400` (needs approval, and keeps more deleted data on disk until purge).
- Want "last week's restore point"? Beyond the archive `LIMIT`, communal storage must still hold that catalog version; here the earliest checkpoint is 1,734, and anything earlier is truncated.

Put differently, **the epoch map is O(1), not a resource that blows up; what shrinks is your ability to go back.** Under `HistoryRetentionTime = 0`, `v_catalog.epochs` will always have about one row. That is by design, not a fault.

---

## 10. Common mistakes and anti-patterns

**1. Seeing one row in `v_catalog.epochs` and assuming the catalog is broken**

One row is the correct result of `AHM = LE = 665`; the docs say the table's row count varies with commit activity. Judge health by the `SYSTEM` triple (`current_epoch / ahm_epoch / last_good_epoch`, here 666/665/665), not by the number of rows in `epochs`.

**2. Treating `storage_containers.start_epoch` as a timestamp**

It is a logical epoch number (10–665 here); `to_timestamp()` gives 1970-01-01. To convert, look up `epoch_close_time` in `v_catalog.epochs` — and old numbers are no longer there.

**3. Reading `HistoryRetentionEpochs = -1` as "keep maximal history"**

`-1` only disables trimming the epoch map by epoch count. The AHM is still driven by `HistoryRetentionTime = 0` (the default), so it stays next to the current epoch. Setting both to -1 preserves all historical data; setting only epochs = -1 does not widen the window.

**4. Treating zero rows in `projection_checkpoint_epochs` as a failure on EON**

The docs say this table applies only to Enterprise Mode. Zero rows in EON is expected; watch the other milestones and `v_monitor.system`.

**5. Mixing a meta-function into a table query**

```sql
=> SELECT s.current_epoch, get_current_epoch() FROM system s;
ERROR 6809:  Inappropriate usage of meta-function ("get_current_epoch")
```

`get_current_epoch()`, `get_ahm_epoch()` and friends must be top-level SELECTs with no `FROM`; split them into two queries or read the `SYSTEM` columns directly.

**6. Assuming a saved restore point is restorable forever**

There are no archives or restore points here (all zero). Even if there were, restore points depend on catalog versions in communal storage, and the earliest checkpoint here is already 1,734 (current 3,721). "I saved a restore point" does not mean "I can always go back to that moment" once catalog versions are truncated.

---

## 11. Risks and recommendations

**Safe now (read-only, low risk)**

- Watch three numbers: `SELECT current_epoch, ahm_epoch, last_good_epoch FROM system;`. Healthy defaults put current one above the other two and AHM = LGE.
- Check the epoch heartbeat: `SELECT max(start_timestamp) FROM v_monitor.transactions WHERE description ILIKE '%Manage Epoch%';` runs every three minutes here; if it is silent for more than 10 minutes, check node state and `AdvanceAHMInterval`.
- Verify communal sync: the two columns of `v_catalog.catalog_truncation_status` match and `v_catalog.catalog_sync_state.sync_trailing_interval = 0`.
- Check what holds the AHM back: `v_catalog.projections WHERE is_up_to_date = 'f'` (0 rows here) and `AHMBackupManagement` (0 here).
- Probe historical boundaries with `AT EPOCH` first instead of assuming `AT TIME` can reach far back; here it only reaches the most recent closed epoch.

**Needs a change window and approval**

- `ALTER DATABASE DEFAULT SET HistoryRetentionTime = 86400;` widens the window to a day, at the cost of more deleted data on disk before purge and an `epochs` table that grows per commit instead of one row. The documented alternative is `HistoryRetentionEpochs = N`, but when both are set, Time wins.
- `MAKE_AHM_NOW()` / `SET_AHM_EPOCH()` / `SET_AHM_TIME()` force the AHM forward, making old epochs unqueryable and deleted data purgable immediately; if a node is down this can force a full recovery. Not run here.
- Creating archives and restore points (`CREATE ARCHIVE ... LIMIT N`, `SAVE RESTORE POINT TO ARCHIVE`) needs planning for how many copies to keep. Not run here.
- `CatalogSyncInterval`, `TruncationVersionLag` and similar parameters affect cluster-wide sync and Health Watchdog behaviour; outside this read-only review.

**Explicitly not tested**

1. Anything that changes epochs, the AHM, or the catalog (`MAKE_AHM_NOW`, `SET_AHM_EPOCH`, `ALTER DATABASE ... HistoryRetention*`, `CREATE ARCHIVE`, `SAVE/RESTORE FROM ARCHIVE`, `REMOVE RESTORE POINT`, `vbr` backup and restore).
2. The actual restore-point revive flow and the error you get when the catalog version has been truncated — no restore point exists here to reproduce it.
3. Database snapshot expiry and `SnapshotRetentionTime = 691200` — `v_monitor.database_snapshots` is empty.
4. A real case of the latest backup's epoch predating the AHM — `v_monitor.database_backups` is empty.
5. Epoch advancement under heavy concurrent writes, or catalog version growth rate — there was no heavy write traffic in this window; `catalog_sync_state.last_sync_at` stayed at `20:10:51 UTC` and the version at 3,721.

---

## 12. References

- Vertica 25.4 Documentation — Epochs: <https://docs.vertica.com/25.4.x/en/admin/failure-recovery/epochs>
- Vertica 25.4 Documentation — Epoch life cycle: <https://docs.vertica.com/25.4.x/en/admin/failure-recovery/epochs/epoch-life-cycle>
- Vertica 25.4 Documentation — Managing epochs: <https://docs.vertica.com/25.4.x/en/admin/failure-recovery/epochs/managing-epochs>
- Vertica 25.4 Documentation — Configuring epochs: <https://docs.vertica.com/25.4.x/en/admin/failure-recovery/epochs/configuring-epochs>
- Vertica 25.4 Documentation — Epoch management parameters: <https://docs.vertica.com/25.4.x/en/sql-reference/config-parameters/epoch-management-parameters/>
- Vertica 25.4 Documentation — EPOCHS system table: <https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-catalog-schema/epochs/>
- Vertica 25.4 Documentation — PROJECTION_CHECKPOINT_EPOCHS: <https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-catalog-schema/projection-checkpoint-epochs/>
- Vertica 25.4 Documentation — Synchronizing metadata (EON): <https://docs.vertica.com/25.4.x/en/eon/synchronizing-metadata>
- Vertica 25.4 Documentation — CATALOG_SYNC_STATE: <https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-catalog-schema/catalog-sync-state/>
- Vertica 25.4 Documentation — Save restore points (EON): <https://docs.vertica.com/25.4.x/en/eon/revive-eon-db/in-db-restore-points/create-restore-points/>
- Vertica 25.4 Documentation — Setting a purge policy: <https://docs.vertica.com/25.4.x/en/admin/working-with-native-tables/removing-table-data/purging-deleted-data/setting-purge-policy/>
