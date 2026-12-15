---
layout: post_en
title: "Rebalance and Resharding in EON: Moving Shards, Not Data Files"
date: 2026-12-16 05:00:00 +0800
categories: vertica eon operations
tags: [vertica, eon, rebalance, resharding, shard, node-subscription, scaling, 25.4]
description: "When you add or remove nodes in EON, Vertica does not copy data files; it rewires shard subscriptions (REBALANCE_SHARDS) and, when needed, changes the shard count (RESHARD_DATABASE). Read-only measurements on the three-node EON cluster (v25.4.0-0, K-Safe=0): default_namespace has three segment shards plus one replica shard and six ACTIVE subscriptions; 1,448 storage containers (11.99 GB) are spread evenly across the three nodes (0.06% byte skew); resharding_events and rebalance_operations are both empty, yet rebalance_table_status already has 201 rows that will mislead anyone reading percentages alone."
image: /assets/images/og/vertica-eon-rebalance-resharding-en.png
faq:
  - q: "Does adding nodes to an EON cluster move data files?"
    a: "No. Scaling an EON cluster rewires which node subscribes to which shard; it does not copy physical files in communal storage. This three-node cluster has three segment shards plus one replica shard and six ACTIVE subscriptions. Its 1,448 storage containers total 11,987,598,320 bytes, split across the nodes as 3,997,363,839 / 3,995,253,707 / 3,994,980,774 bytes, a 0.06% max-min gap. New subscribers fetch data from communal storage into their own depot as needed; each depot here is about 0.71% full."
  - q: "What is the difference between rebalance and resharding in EON?"
    a: "Rebalance (REBALANCE_SHARDS) changes which node subscribes to which shard while keeping the shard count unchanged. Resharding (RESHARD_DATABASE) changes the number of shards and their hash boundaries. The docs say RESHARD_DATABASE affects only default_namespace, takes a global catalog lock, and does not immediately rewrite storage containers in communal storage; the Tuple Mover aligns them later, or DO_TM_TASK('RESHARDMERGEOUT') can do it immediately. Locally resharding_events has zero rows, so this database has never been resharded."
  - q: "rebalance_table_status has 201 rows and 189 show transferred_percent = 100; does that mean a rebalance is running?"
    a: "No. At the same time rebalance_operations has 0 rows, resharding_events has 0 rows, v_catalog.elastic_cluster.is_rebalance_running = false and version = 0, and start_timestamp and end_timestamp are NULL on all 201 rows. Every row uses rebalance_method = ELASTIC_CLUSTER, elastic_cluster_version = 0 and is_latest = true. Reading only the percentages would label 189 tables as in progress; use rebalance_operations.is_executing and is_rebalance_running instead."
  - q: "Is the rebalance_shards transaction in v_monitor.transactions a scale-out rebalance?"
    a: "Here it is an internal transaction at node startup. The three entries are on 2026-12-08, 12-12 and 12-15, each right after nodes transition to UP; the last two took 62.90 ms and 132.24 ms. At the same time resharding_events is still empty, rebalance_operations is empty, and node_subscription_change_phases gained no rows (all 31 rows date to 2026-11-09)."
  - q: "What does K-Safe=0 mean for a rebalance?"
    a: "Each segment shard has only one primary subscriber, all three nodes appear in v_monitor.critical_nodes, and SYSTEM reports current_fault_tolerance = 0 and designed_fault_tolerance = 0. The docs define a sole subscriber as a critical node: losing it loses shard coverage, and the database can become read-only. During a scale operation, a simultaneous node failure has no second subscriber to take over, which is riskier than K-Safe=1."
  - q: "Can older backups still restore objects after a rebalance?"
    a: "The docs state that after REBALANCE_SHARDS you can no longer restore individual objects from a backup taken before the rebalance (full backups are still possible, and a full restore remains possible). Vertica recommends taking a new full backup after rebalancing. Locally rebalance_operations has zero rows and there are no backup snapshots to inspect, so this section is based on the documentation and was not tested here."
---
<!--more-->

---

## 1. The short version

"EON is going to get more nodes. Do we have to move terabytes of data onto the new nodes? How long is the outage?" That is the most common misconception. **When EON scales out or in, what changes is the subscription relationship between shards and nodes, not the data files in communal storage.** A new node only needs a shard subscription; at query time it pulls the data it needs from communal storage into its own depot. The files stay in communal storage; there is no need to re-split files or copy everything onto the new host.

This article is a read-only measurement on the local three-node EON cluster (2026-12-16 05:xx Asia/Taipei = 2026-12-15 21:xx UTC):

| Question | Measured answer on this cluster |
|----------|--------------------------------|
| How many shards? | **4 rows**: 1 `Replica` + 3 `Segment` (`default_shard_count = 3`) |
| How many subscriptions? | **6 ACTIVE**, two per node (one segment + `replica`) |
| Is data balanced across nodes? | By bytes, almost exactly: 3,997,363,839 / 3,995,253,707 / 3,994,980,774, a **0.06%** gap |
| Has this cluster ever been resharded? | **No**: `v_monitor.resharding_events` has **0 rows** |
| Is a rebalance running? | **No**: `rebalance_operations` has **0 rows**, `elastic_cluster.is_rebalance_running = false` |
| Then what are the 201 rows in `rebalance_table_status`? | All use `ELASTIC_CLUSTER`, version 0, `is_latest = true`, with NULL start/end timestamps; **do not read them by percentage alone** |
| What is the K-Safe=0 risk? | All three nodes are in `critical_nodes`, `current_fault_tolerance = 0`; each segment has a single primary subscriber |

In one sentence: **a shard subscription is a map in the catalog, not a data-movement record.** The latest node state changes here happened between 18:41 and 19:01 UTC on 2026-12-15 (02:41–03:01 Taipei on 12-16), when all three nodes went `INITIALIZING → READY → UP`. At the same time `v_monitor.transactions` recorded a 62.90 ms `rebalance_shards` startup transaction, yet `resharding_events` and `rebalance_operations` still had zero rows.

![EON rebalance and resharding measured locally: three nodes, four shards, six ACTIVE subscriptions, 1,448 containers balanced by bytes, resharding_events and rebalance_operations empty]({{ '/assets/images/eon-rebalance-shards.svg' | relative_url }}){: loading="lazy" }

---

## 2. Test environment

| Item | Value |
|------|-------|
| Database | `eondb` (EON), 3 nodes, K-Safe = 0 |
| Version | `Vertica Analytic Database v25.4.0-0` |
| Nodes | `v_eondb_node0001`–`0003` (10.89.10.11–13), all UP, PERMANENT |
| Subcluster | `default_subcluster` (3 nodes, all is_primary) |
| Namespace | `default_namespace` (the only namespace), `default_shard_count = 3` |
| Shards | 4 rows: `replica` (Replica) + `segment0001`–`segment0003` (Segment) |
| Communal storage | `s3://verticadb/eondb` (plus three node-local `DATA,TEMP` and three `DEPOT` paths: 7 storage locations) |
| Data volume | 1,448 storage containers, 11,987,598,320 bytes, 1,099,952,582 rows |
| Method | `/usr/bin/python3 ~/.hermes/scripts/sched/connect_eondb.py --sql` |
| Current epoch | current 671 / AHM 670 / last good 670 |

**Everything here is read-only.** This article ran `SELECT` statements and system-table queries only. No `REBALANCE_SHARDS`, no `RESHARD_DATABASE`, no `adminTools db_add_node` / `db_remove_node`, no configuration changes, no node additions or removals, no `DO_TM_TASK`, and no backup or restore.

Byte counts are raw query results. GB means 1,000,000,000 bytes; GiB means 1,073,741,824 bytes. Timestamps are UTC (with `+00`); add 8 hours for Taipei time.

---

## 3. Terminology: three different "rebalances"

People and docs call several different operations "rebalance". In EON they touch entirely different objects:

| Operation | What changes | What does not change | When it happens | Local state / evidence |
|-----------|--------------|----------------------|-----------------|------------------------|
| **EON rebalance shards** (`REBALANCE_SHARDS`) | Which node subscribes to which shard (catalog subscription) | Shard count, hash boundaries, communal files | Manual call; automatic when removing a node or adding a subcluster via `db_add_subcluster -s` | 6 rows in `node_subscriptions`; 31 rows in `node_subscription_change_phases`, all dated 2026-11-09 |
| **EON resharding** (`RESHARD_DATABASE`) | Number of shards and hash boundaries in `default_namespace` | Does not immediately re-split communal containers; TM mergeout aligns them later | Manual call (needs global catalog lock) | 4 rows in `shards`; 0 rows in `resharding_events` |
| **Elastic Cluster rebalance** | Moves local segments / storage containers on nodes (when local segments are enabled) | — | After topology changes, when the elastic cluster version increments | `elastic_cluster.version = 0`, `is_local_segment_enabled = false`, 0 rows in `rebalance_operations` |
| **Enterprise Mode rebalance** (`REBALANCE_CLUSTER` / `REBALANCE_TABLE`) | Physically re-segments and moves projection data | — | After adding/removing nodes | Not applicable here (this is EON); the June article covered that one |

The Eon Mode architecture page is explicit: Enterprise Mode scale-out has to re-segment and physically move data, and can take 12, 24 or even 36 hours with the database unavailable. EON scale-out does **not** re-segment data; new nodes subscribe to existing shards in communal storage and fill their depots. The database stays available, and the process takes minutes rather than hours.

That does not make `REBALANCE_SHARDS` free. The docs say its runtime scales roughly linearly with the number of objects in the catalog, and the operation aborts immediately if the session ends. They also warn that **after rebalancing you can no longer restore objects from a backup taken before the rebalance** (full backups are still possible), so they recommend a fresh full backup afterward. Both points come from the docs; this cluster is read-only, so no rebalance was executed.

---

## 4. Test 1: what the shards and subscriptions look like today

### 4.1 Shard list: three segments plus one replica

```sql
=> SELECT shard_name, shard_type, lower_hash_bound, upper_hash_bound,
          is_replicated, has_objects
   FROM v_catalog.shards ORDER BY shard_name;
```

```
 shard_name  | shard_type | lower_hash_bound | upper_hash_bound | is_replicated | has_objects
-------------+------------+------------------+------------------+---------------+-------------
 replica     | Replica    |                  |                  | t             | t
 segment0001 | Segment    |                0 |       1431655738 | f             | t
 segment0002 | Segment    |       1431655739 |       2863311477 | f             | t
 segment0003 | Segment    |       2863311478 |       4294967295 | f             | t
```

The three segments split the 32-bit hash space into equal thirds (0–1,431,655,738, 1,431,655,739–2,863,311,477, 2,863,311,478–4,294,967,295), matching `default_shard_count = 3`. `replica` is an additional `Replica` shard with no hash bounds, and all three nodes subscribe to it.

```sql
=> SELECT namespace_name, is_default, default_shard_count FROM v_catalog.namespaces;
```

```
  namespace_name   | is_default | default_shard_count
-------------------+------------+---------------------
 default_namespace | t          |                   3
```

**Note: `default_shard_count = 3`, but `v_catalog.shards` has four rows.** Treating `count(*) FROM v_catalog.shards` as the segment count overcounts by one. Either add `WHERE shard_type = 'Segment'` or remember the replica shard exists.

### 4.2 Subscription list: six ACTIVE, two per node

```sql
=> SELECT n.node_name, ns.shard_name, ns.subscription_state,
          ns.is_primary, ns.is_participating_primary, ns.is_resubscribing
   FROM v_catalog.nodes n
   LEFT JOIN v_catalog.node_subscriptions ns ON n.node_name = ns.node_name
   ORDER BY n.node_name, ns.shard_name;
```

```
     node_name     |  shard_name  | subscription_state | is_primary | is_participating_primary | is_resubscribing
-------------------+--------------+--------------------+------------+--------------------------+------------------
 v_eondb_node0001  | replica      | ACTIVE             | t          | t                        | f
 v_eondb_node0001  | segment0001  | ACTIVE             | t          | t                        | f
 v_eondb_node0002  | replica      | ACTIVE             | f          | t                        | f
 v_eondb_node0002  | segment0002  | ACTIVE             | t          | t                        | f
 v_eondb_node0003  | replica      | ACTIVE             | f          | t                        | f
 v_eondb_node0003  | segment0003  | ACTIVE             | t          | t                        | f
```

- **All six subscriptions are `ACTIVE`**, two per node: one segment plus `replica`.
- `is_primary`: `node0001` is the primary for `replica`; the other two are secondary for `replica`. Each node is primary for its own segment.
- `is_resubscribing` is `false` everywhere and no subscription is in `PENDING` or `REMOVING`. No subscription change is in progress.
- `v_catalog.vs_node_subscriptions.type` tells the same story: `node0001` has two `PRIMARY` subscriptions, while `node0002` and `node0003` each have one `PRIMARY` (their segment) and one `SECONDARY` (`replica`).

```sql
=> SELECT node_name, shard_name, is_participating, is_collaborating
   FROM v_catalog.session_subscriptions ORDER BY node_name, shard_name;
```

```
     node_name     |  shard_name  | is_participating | is_collaborating
-------------------+--------------+------------------+------------------
 v_eondb_node0001  | replica      | t                | f
 v_eondb_node0001  | segment0001  | t                | f
 v_eondb_node0002  | replica      | t                | f
 v_eondb_node0002  | segment0002  | t                | f
 v_eondb_node0003  | replica      | t                | f
 v_eondb_node0003  | segment0003  | t                | f
```

All six subscriptions participate in this session and none are collaborating (no ECS split here). Each node processes its own segment, and all three can see `replica`.

### 4.3 Critical nodes: all three

Because K-Safe = 0, each segment shard has a single subscriber. `v_catalog.shards` has three segments, and `v_monitor.critical_nodes` returns three rows:

```sql
=> SELECT node_name FROM v_monitor.critical_nodes ORDER BY node_name;
```

```
      node_name
---------------------
 v_eondb_node0001
 v_eondb_node0002
 v_eondb_node0003
```

```sql
=> SELECT node_count, current_fault_tolerance, designed_fault_tolerance,
          current_epoch, ahm_epoch, last_good_epoch, ros_used_bytes
   FROM system;
```

```
 node_count | current_fault_tolerance | designed_fault_tolerance | current_epoch | ahm_epoch | last_good_epoch |  ros_used_bytes
------------+-------------------------+--------------------------+---------------+-----------+-----------------+------------------
          3 |                       0 |                        0 |           671 |       670 |             670 |     11987598320
```

`current_fault_tolerance = 0`, `designed_fault_tolerance = 0`, and all three nodes are critical. The docs define a critical node as the sole subscriber to a shard: losing it loses shard coverage, and the database may go read-only to protect integrity. **Rebalancing on this cluster carries far more risk than on K-Safe=1**: if a node fails around a scale event, there is no second subscriber to step in. `v_monitor.node_evictions` also has zero rows here.

---

## 5. Test 2: subscription change history (node_subscription_change_phases)

EON does not keep a record of "which data file moved where". It keeps **phase records of subscription changes**. Locally, `v_catalog.node_subscription_change_phases` has 31 rows, all from database creation on 2026-11-09.

### 5.1 What the 31 rows contain: 24 CREATE + 7 DROP

```sql
=> SELECT subscription_change_type, action, phase_result,
          count(*) AS n, min(end_time) AS first_end, max(end_time) AS last_end
   FROM v_catalog.node_subscription_change_phases
   GROUP BY 1, 2, 3 ORDER BY 4 DESC;
```

```
 subscription_change_type |              action              | phase_result | n |            first_end            |            last_end
--------------------------+----------------------------------+--------------+---+---------------------------------+---------------------------------
 CREATE SUBSCRIPTION      | COLLECT SHARD METADATA           | SUCCESS      | 6 | 2026-11-09 07:28:09.932380+00   | 2026-11-09 07:28:09.932397+00
 CREATE SUBSCRIPTION      | COLLECT SHARD METADATA WITH LOCK | SUCCESS      | 6 | 2026-11-09 07:28:09.938412+00   | 2026-11-09 07:28:09.938431+00
 CREATE SUBSCRIPTION      | COMMIT                           | SUCCESS      | 6 | 2026-11-09 07:28:09.945484+00   | 2026-11-09 07:28:09.945659+00
 CREATE SUBSCRIPTION      | INSTALL SHARD METADATA SMALL     | SUCCESS      | 6 | 2026-11-09 07:28:09.941356+00   | 2026-11-09 07:28:09.941373+00
 DROP SUBSCRIPTION        | drop subscription                | SUCCESS      | 4 | 2026-11-09 07:28:09.969163+00   | 2026-11-09 07:52:09.901082+00
 DROP SUBSCRIPTION        | drop object                      | SUCCESS      | 3 | 2026-11-09 07:52:09.919161+00   | 2026-11-09 07:52:09.921176+00
```

Quantified details:

- **Six CREATE SUBSCRIPTION changes, four phases each** (COLLECT SHARD METADATA → COLLECT SHARD METADATA WITH LOCK → INSTALL SHARD METADATA SMALL → COMMIT): 24 rows, all `SUCCESS`.
- The entire batch of six CREATE changes ran from the first phase start (`07:28:09.931041`) to the last COMMIT end (`07:28:09.945659`) in **14.6 ms**. Every phase has `new_content_size = 68,195 bytes` and `num_objs_affected = 0`.
- Of the seven DROP rows, **four are `drop subscription` and three are `drop object`**; all `SUCCESS`.

### 5.2 Which subscriptions were created and dropped

```sql
=> SELECT subscriber_node_name, shard_name, count(*) AS phases, min(start_time) AS started
   FROM v_catalog.node_subscription_change_phases
   WHERE subscription_change_type = 'CREATE SUBSCRIPTION'
   GROUP BY 1, 2 ORDER BY 1, 2;
```

```
 subscriber_node_name |  shard_name  | phases |            started
----------------------+--------------+--------+--------------------------------
 v_eondb_node0002     | replica      |      4 | 2026-11-09 07:28:09.931041+00
 v_eondb_node0002     | segment0001  |      4 | 2026-11-09 07:28:09.931041+00
 v_eondb_node0002     | segment0002  |      4 | 2026-11-09 07:28:09.931041+00
 v_eondb_node0003     | replica      |      4 | 2026-11-09 07:28:09.931041+00
 v_eondb_node0003     | segment0002  |      4 | 2026-11-09 07:28:09.931041+00
 v_eondb_node0003     | segment0003  |      4 | 2026-11-09 07:28:09.931041+00
```

```sql
=> SELECT subscriber_node_name, shard_name, action, start_time, end_time
   FROM v_catalog.node_subscription_change_phases
   WHERE subscription_change_type = 'DROP SUBSCRIPTION'
   ORDER BY start_time, end_time;
```

```
 subscriber_node_name |  shard_name  |       action        |            start_time            |             end_time
----------------------+--------------+---------------------+----------------------------------+----------------------------------
 v_eondb_node0002     | segment0001  | drop object         | 2000-01-01 00:00:00+00           | 2026-11-09 07:52:09.919161+00
 v_eondb_node0003     | segment0002  | drop object         | 2000-01-01 00:00:00+00           | 2026-11-09 07:52:09.921037+00
 v_eondb_node0001     | segment0003  | drop object         | 2000-01-01 00:00:00+00           | 2026-11-09 07:52:09.921176+00
 v_eondb_node0001     | segment0002  | drop subscription   | 2026-11-09 07:28:09.969146+00    | 2026-11-09 07:28:09.969163+00
 v_eondb_node0002     | segment0001  | drop subscription   | 2026-11-09 07:52:09.900962+00    | 2026-11-09 07:52:09.901002+00
 v_eondb_node0003     | segment0002  | drop subscription   | 2026-11-09 07:52:09.901032+00    | 2026-11-09 07:52:09.901051+00
 v_eondb_node0001     | segment0003  | drop subscription   | 2026-11-09 07:52:09.901066+00    | 2026-11-09 07:52:09.901082+00
```

(For the three `drop object` rows, `start_time` is literally `2000-01-01 00:00:00+00` in the system table; that is the raw value. `end_time` is the actual completion time.)

Putting CREATE and DROP together: six subscriptions were created, four were later removed (`node0001/segment0002`, `node0002/segment0001`, `node0003/segment0002`, `node0001/segment0003`), leaving the six ACTIVE subscriptions visible today:

- `node0001`: `replica`, `segment0001`
- `node0002`: `replica`, `segment0002`
- `node0003`: `replica`, `segment0003`

All 31 rows are **catalog metadata changes**, not file copies. Everything happened between 2026-11-09 07:28:09 and 07:52:09 (about 24 minutes); in the month since, `node_subscription_change_phases` has not gained a single row.

### 5.3 State transitions: catalog_subscription_changes

The same events are recorded as state transitions in `v_catalog.catalog_subscription_changes`, also 31 rows:

```sql
=> SELECT old_state, new_state, count(*) AS n
   FROM v_catalog.catalog_subscription_changes
   GROUP BY 1, 2 ORDER BY 3 DESC, 1, 2;
```

```
 old_state | new_state | n
-----------+-----------+---
           | PENDING   | 6
 PENDING   | PASSIVE   | 6
 PASSIVE   | ACTIVE    | 6
 ACTIVE    | ACTIVE    | 4
 ACTIVE    | REMOVING  | 4
 REMOVING  |           | 4
 REMOVING  | REMOVING  | 1
```

The paths are `(none) → PENDING → PASSIVE → ACTIVE` and `ACTIVE/(none) → REMOVING → (removed)`. That is why `node_subscriptions` only shows the final ACTIVE state: the intermediate PENDING, PASSIVE and REMOVING states live in these two history tables.

---

## 6. Test 3: three empty tables and one 201-row trap

### 6.1 No resharding and no rebalance operation history

```sql
=> SELECT count(*) FROM v_monitor.resharding_events;
 0
=> SELECT count(*) FROM v_monitor.rebalance_operations;
 0
=> SELECT version, is_enabled, is_local_segment_enabled,
          is_rebalance_running, scaling_factor, maximum_skew_percent
   FROM v_catalog.elastic_cluster;
```

```
 version | is_enabled | is_local_segment_enabled | is_rebalance_running | scaling_factor | maximum_skew_percent
---------+------------+--------------------------+----------------------+----------------+----------------------
       0 | t          | f                        | f                    |              4 |                   15
```

- `v_monitor.resharding_events` has **0 rows**. It monitors historic and ongoing resharding and exposes `old_shard_name`, `old_shard_lower_bound`, `old_shard_upper_bound`, `catalog_size`, `running_status` and more. Zero rows means `RESHARD_DATABASE` has never run on this database. The docs say nodes log only `RESHARDED` and `RUNNING`, while `START` and `COMPLETE` are logged only on the initiator; here there is not even those.
- `v_monitor.rebalance_operations` has **0 rows**. It records historic and ongoing rebalance operations (`operation_name`, `operation_status`, `is_executing`, `operation_start_timestamp`, etc.); zero rows means there is no traceable rebalance operation.
- `v_catalog.elastic_cluster`: `version = 0`, `is_rebalance_running = false`, `is_local_segment_enabled = false`. The docs state `scaling_factor` and `maximum_skew_percent` **are only meaningful when local segments are enabled**; with `is_local_segment_enabled = false` here, the values 4 and 15 are not this cluster's skew threshold or capacity setting. `version` increments whenever cluster topology changes per the docs, so 0 is consistent with no nodes having been added or removed.

### 6.2 Yet `rebalance_table_status` has 201 rows

```sql
=> SELECT count(*) AS rows_, count(DISTINCT table_id) AS tables,
          sum(to_separate_bytes) AS to_sep, sum(separated_bytes) AS sep,
          sum(to_transfer_bytes) AS to_xfer, sum(transferred_bytes) AS xfer
   FROM v_monitor.rebalance_table_status;
```

```
 rows_ | tables |   to_sep   | sep | to_xfer | xfer
-------+--------+------------+-----+---------+------
   201 |    201 | 7984676125 |   0 |     192 |    0
```

```sql
=> SELECT rebalance_method, is_latest, elastic_cluster_version, count(*) AS n
   FROM v_monitor.rebalance_table_status
   GROUP BY 1, 2, 3;
```

```
 rebalance_method | is_latest | elastic_cluster_version | n
------------------+-----------+-------------------------+-----
 ELASTIC_CLUSTER  | t         |                       0 | 201
```

```sql
=> SELECT separated_percent, transferred_percent, count(*) AS n
   FROM v_monitor.rebalance_table_status
   GROUP BY 1, 2 ORDER BY 3 DESC;
```

```
 separated_percent | transferred_percent | n
-------------------+---------------------+-----
              0.00 |              100.00 | 189
              0.00 |                0.00 |  12
```

Across all 201 rows, `start_timestamp` and `end_timestamp` are NULL, and `separated_bytes` / `transferred_bytes` are 0. `to_separate_bytes` totals 7,984,676,125 bytes; `to_transfer_bytes` totals only **192 bytes**, spread across 12 tables (the largest is 162 bytes on `mtk.partition_columns`). The three biggest `to_separate_bytes` entries:

```sql
=> SELECT table_schema, table_name, to_separate_bytes, to_transfer_bytes
   FROM v_monitor.rebalance_table_status
   ORDER BY to_separate_bytes DESC LIMIT 3;
```

```
 table_schema |      table_name       | to_separate_bytes | to_transfer_bytes
--------------+-----------------------+-------------------+-------------------
 mtk          | partition_columns     |        5905135315 |               162
 public       | vsmart_test           |         256079872 |                 6
 ADA          | GCIS_Companyinfo_CmpB |         227754033 |                 6
```

`v_monitor.rebalance_projection_status` matches: 206 rows for 206 projections, the same `to_separate_bytes` total of 7,984,676,125, the same 192 bytes of `to_transfer_bytes`, zero `separated_bytes` / `transferred_bytes`, all `ELASTIC_CLUSTER`, version 0, `is_latest = true`.

**This is the central reading trap in this article.** An old Vertica KB offered a formula: `separated_percent + transferred_percent = 200` means REBALANCED, and anything between 0 and 200 means REBALANCING. Applied to these 201 rows, it would label 189 tables "REBALANCING" while `rebalance_operations` is empty, `resharding_events` is empty, `is_rebalance_running = false`, and every `start_timestamp` is NULL. **Percentage columns alone do not prove a rebalance is running.** To decide whether one is active, check `rebalance_operations.is_executing`, `v_catalog.elastic_cluster.is_rebalance_running`, and whether actual start/end timestamps exist. As for why these 201 rows carry 7.98 GB of `to_separate_bytes` (66.6% of the current 11.99 GB of ROS) and `transferred_percent = 100` with `transferred_bytes = 0`, the docs do not explain these non-running rows column by column. This article reports the values as found, does not invent a reason, and advises against using them as a backlog list or capacity estimate.

### 6.3 The startup `rebalance_shards` transaction is not a scale-out rebalance

`v_monitor.transactions` does contain the string `rebalance_shards`, but the timestamps show it is not a node-scaling event:

```sql
=> SELECT description, start_timestamp, end_timestamp,
          round(extract(epoch FROM (end_timestamp - start_timestamp)) * 1000, 2) AS ms
   FROM v_monitor.transactions
   WHERE description ILIKE '%rebalance_shards%'
      OR description ILIKE '%Remove out-of-date sharded storage catalog%'
   ORDER BY start_timestamp DESC;
```

```
                       description                        |         start_timestamp         |          end_timestamp          |    ms
----------------------------------------------------------+---------------------------------+---------------------------------+----------
 Txn: a000000001db1d 'rebalance_shards'                   | 2026-12-15 19:01:15.132299+00   | 2026-12-15 19:01:15.195203+00   |   62.90
 Txn: a000000001db1b 'Remove out-of-date sharded storage catalog' | 2026-12-15 19:01:15.132241+00 | 2026-12-15 19:01:15.151828+00 | 19.59
 Txn: a000000001b385 'rebalance_shards'                   | 2026-12-12 22:25:50.938888+00   | 2026-12-12 22:25:51.071125+00   |  132.24
 Txn: a000000001b388 'Remove out-of-date sharded storage catalog' | 2026-12-12 22:25:50.938538+00 | 2026-12-12 22:25:50.947926+00 | 9.39
 Txn: a0000000017db2 'Remove out-of-date sharded storage catalog' | 2026-12-08 22:31:34.852047+00 |                                |
 Txn: a0000000017db1 'rebalance_shards'                   | 2026-12-08 22:31:34.852033+00   |                                |
```

Comparing with node state history, all three follow node startup:

```sql
=> SELECT node_name, node_state, event_timestamp
   FROM (SELECT *, row_number() OVER (PARTITION BY node_name ORDER BY event_timestamp DESC) AS rn
         FROM v_monitor.node_states) x
   WHERE rn <= 3 ORDER BY node_name, event_timestamp;
```

```
     node_name     |   node_state   |          event_timestamp
-------------------+----------------+---------------------------------
 v_eondb_node0001  | INITIALIZING   | 2026-12-15 18:41:04.956004+00
 v_eondb_node0001  | READY          | 2026-12-15 19:01:15.119310+00
 v_eondb_node0001  | UP             | 2026-12-15 19:01:15.121547+00
 v_eondb_node0002  | INITIALIZING   | 2026-12-15 19:01:14.449091+00
 v_eondb_node0002  | READY          | 2026-12-15 19:01:15.120501+00
 v_eondb_node0002  | UP             | 2026-12-15 19:01:15.120649+00
 v_eondb_node0003  | INITIALIZING   | 2026-12-15 18:50:19.898967+00
 v_eondb_node0003  | READY          | 2026-12-15 19:01:15.119137+00
 v_eondb_node0003  | UP             | 2026-12-15 19:01:15.123533+00
```

`v_monitor.node_states` has 63 rows, 21 per node (3 DOWN, 3 SHUTDOWN, 5 INITIALIZING, 5 READY, 5 UP). The latest return to UP was 2026-12-15 19:01:15 UTC (03:01 Taipei on 12-16). The `node0001` `rebalance_shards` transaction started at `19:01:15.132299`, 8.8 ms after `node0003` became UP (`19:01:15.123533`). During all of this, `node_subscription_change_phases` gained no rows, `resharding_events` stayed empty, and `rebalance_operations` stayed empty.

**Conclusion:** the startup `rebalance_shards` is an internal reconciliation transaction when a node joins the cluster, measured in milliseconds here (62.90 ms and 132.24 ms). It is not the node-scaling `REBALANCE_SHARDS` or `RESHARD_DATABASE` described in the docs. Seeing that transaction string does not mean someone rebalanced the cluster last night.

---

## 7. Test 4: data distribution, containers and depot

### 7.1 Bytes are nearly identical across nodes; container counts are not

```sql
=> SELECT node_name, count(*) AS containers, count(DISTINCT projection_id) AS projs,
          sum(used_bytes) AS bytes, sum(total_row_count) AS rows_
   FROM v_monitor.storage_containers GROUP BY 1 ORDER BY 1;
```

```
     node_name     | containers | projs |    bytes    |    rows_
-------------------+------------+-------+-------------+-------------
 v_eondb_node0001  |        470 |   188 |  3997363839 | 366828177
 v_eondb_node0002  |        482 |   193 |  3995253707 | 366627162
 v_eondb_node0003  |        496 |   185 |  3994980774 | 366497243
```

- **Bytes** per node are 3,997,363,839 / 3,995,253,707 / 3,994,980,774, totalling 11,987,598,320. The max-min gap is 2,383,065 bytes, only **0.06%**; the shares are 33.35% / 33.33% / 33.33%.
- **Container counts** are 470 / 482 / 496, a 5.24% gap. Using `count(*)` as a balance metric would suggest node0003 holds 5% more data than node0001; by bytes they differ by 0.06%.
- `v_monitor.projection_storage` has **434 rows per node** (716 / 723 / 745 ROS per node), with the same byte totals; `SYSTEM.ros_used_bytes` is also 11,987,598,320.

Why? Shards split a hash space into three equal ranges; they do not split container counts evenly. Projection sizes vary widely (the largest, `mtk.partition_columns_super`, is 2.95 GB per node and 8.86 GB across the cluster, 73.9% of all bytes), so container counts can differ by 5% while bytes stay almost equal. **In EON, judge balance by bytes, not container counts.**

### 7.2 Depot usage: all three nodes at 0.71%

```sql
=> SELECT node_name, max_size_bytes, current_usage_bytes
   FROM v_monitor.depot_sizes ORDER BY node_name;
```

```
     node_name     | max_size_bytes  | current_usage_bytes
-------------------+-----------------+---------------------
 v_eondb_node0001  | 566381859840    |          4017444681
 v_eondb_node0002  | 566381859840    |          4015351373
 v_eondb_node0003  | 566381859840    |          4015074416
```

Each depot's maximum is 566,381,859,840 bytes (about 527.48 GiB); usage is 4,017,444,681 / 4,015,351,373 / 4,015,074,416 bytes, about **0.71%** each. The three nodes total 12,047,870,470 bytes, 60,272,150 bytes more than the 11,987,598,320 bytes in `storage_containers`. This article simply reports both sources without speculating about the difference. **The depot is not permanent storage for a shard; it is a local cache.** After a rebalance changes subscriptions, the new subscriber does not "receive" the old node's depot files; it refetches from communal storage into its own depot as needed. That is why EON scale-out finishes in minutes: the work is rewiring subscriptions and warming caches, not copying 11.99 GB from one host to another.

---

## 8. Cost analysis: what we measured and what only the docs cover

| Item | Measured / queried locally | Note |
|------|----------------------------|------|
| Shards | 4 (3 Segment + 1 Replica) | `default_shard_count = 3` counts segments only |
| Current subscriptions | 6 ACTIVE, 2 per node | `is_resubscribing = false` |
| Subscription change history | 31 rows, all 2026-11-09 | 6 CREATE × 4 phases + 4 drop subscription + 3 drop object |
| Full CREATE batch phase time | 14.6 ms (07:28:09.931041 → 07:28:09.945659) | 68,195 bytes of catalog content per phase |
| Startup `rebalance_shards` txn | 62.90 ms (12-15), 132.24 ms (12-12) | Right after nodes go UP; not in `resharding_events` |
| `resharding_events` | 0 rows | No `RESHARD_DATABASE` ever |
| `rebalance_operations` | 0 rows | No active or historical operation |
| `elastic_cluster.version` | 0 | No topology change recorded |
| `storage_containers` | 1,448 rows, 11,987,598,320 bytes | 0.06% byte skew across nodes |
| Depot usage | 4.017 / 4.015 / 4.015 GB, 0.71% each | Max 566.38 GB per node |

**Not measured on this cluster** (blocked by the read-only rule):

- Actual runtime and query impact of `REBALANCE_SHARDS`. No nodes were added or removed, and the statement was not run; only the 2026-11-09 creation-time subscription phases show that catalog work runs in milliseconds. The docs say runtime scales roughly with the number of catalog objects and the operation aborts if the session ends.
- Actual `RESHARD_DATABASE` execution, rollback behavior, and the effect of `RESHARDMERGEOUT`. `resharding_events` has zero rows, so there is nothing to observe. The docs say it takes a global catalog lock (GCLX), does not disrupt most queries but can affect loads and DDL, and does not immediately rewrite communal containers; the Tuple Mover's reflexive mergeout aligns them later, or `DO_TM_TASK('RESHARDMERGEOUT')` does it immediately.
- Actual behavior of `adminTools db_add_node` / `db_remove_node`. The task SOP forbids adding or removing nodes. The docs say removing a node rebalances shards automatically, and adding a subcluster with `db_add_subcluster -s` does too; but **after adding nodes to an existing subcluster, the new nodes have no subscriptions yet, and you must call `REBALANCE_SHARDS`** (optionally with the subcluster name).
- Object-level restore failing from backups taken before a rebalance. This is a documented warning, not reproduced here.
- Subscription layouts at K-Safe=1 or higher. This cluster is K-Safe=0 with a single primary subscriber per segment.

---

## 9. Common mistakes and anti-patterns

**1. Assuming EON scale-out moves data files and takes hours of downtime**

Enterprise Mode rebalance re-segments projection data and physically moves it. EON adds subscriptions to existing shards and warms depots from communal storage. The docs explicitly say EON scale-out does not re-segment data, and the database remains available. Here 1,448 containers and 11.99 GB sit at 33.35 / 33.33 / 33.33% across nodes; that balance comes from hash-range shard placement in communal storage, not from copying files.

**2. Reading `rebalance_table_status` percentages as current progress**

Of 201 rows, 189 show `transferred_percent = 100.00` and `separated_percent = 0.00`, while `transferred_bytes` is 0, `rebalance_operations` has no rows, `is_rebalance_running = false`, and `start_timestamp` is NULL on all 201. The old KB formula "0 < separated + transferred < 200 means REBALANCING" would mark all 189 as in progress. To check whether work is running, prefer `v_monitor.rebalance_operations WHERE is_executing = true`, `SELECT is_rebalance_running FROM v_catalog.elastic_cluster`, and whether `resharding_events` has new rows. The TO_* columns are only worth reading while an operation is confirmed active, and the docs say they are valid only for the current `elastic_cluster_version`.

**3. Mistaking the startup `rebalance_shards` transaction for a scale-out rebalance**

All three `rebalance_shards` entries in `v_monitor.transactions` immediately follow node startup (2026-12-08, 12-12, 12-15). The last two took only 62.90 ms and 132.24 ms, while `v_catalog.elastic_cluster.version` is still 0, `resharding_events` is empty, and `node_subscription_change_phases` has no new rows. A real scale-out rebalance changes subscriptions: new rows appear in `node_subscription_change_phases` and the elastic cluster version increments; it is not a millisecond transaction.

**4. Treating `default_shard_count` as the total shard count**

Here `v_catalog.namespaces.default_shard_count = 3`, but `v_catalog.shards` has four rows because of the extra `Replica` shard. Count with `WHERE shard_type = 'Segment'`, or you include the replica shard; on the other hand, counting only segments misses that all three nodes also subscribe to the replica shard.

**5. Judging balance by container count**

Container counts are 470 / 482 / 496, which looks like node0003 carries 5.24% more data; bytes are 3,997,363,839 / 3,995,253,707 / 3,994,980,774, a 0.06% difference. Container sizes vary enormously by projection and partition, so balance means `sum(used_bytes)`.

**6. Scaling a K-Safe=0 cluster while assuming redundancy**

`critical_nodes` returns three rows (all nodes), and `current_fault_tolerance = 0`. Per the docs, the sole subscriber to a shard is its critical node; losing it loses shard coverage, and the database may go read-only. At K-Safe=0 any node loss can lose coverage; check node health and backups before scaling.

**7. Assuming communal containers are rewritten the moment `RESHARD_DATABASE` finishes**

The docs state `RESHARD_DATABASE` does not immediately alter storage containers in communal storage. The new shards keep pointing to existing containers, queries add a filtering step, and the Tuple Mover's reflexive mergeout realigns them later; `DO_TM_TASK('RESHARDMERGEOUT')` forces it immediately. This was not tested here (`resharding_events` has zero rows); it is from the docs.

**8. Treating `elastic_cluster.scaling_factor` / `maximum_skew_percent` as this cluster's tuning targets**

Here `is_local_segment_enabled = false`, and the docs say those two columns are only meaningful when local segments are enabled. Treating 15 as "our skew threshold" or 4 as "our scaling factor" would tune the wrong thing.

---

## 10. Risks and recommendations

**Safe to run now (read-only, low risk)**

- Start with shards and subscriptions:
  ```sql
  SELECT shard_name, shard_type, lower_hash_bound, upper_hash_bound
  FROM v_catalog.shards ORDER BY shard_name;

  SELECT node_name, count(*) AS subs,
         sum(CASE WHEN is_primary THEN 1 ELSE 0 END) AS primary_subs
  FROM v_catalog.node_subscriptions GROUP BY 1 ORDER BY 1;

  SELECT node_name, shard_name, subscription_state, is_primary, is_resubscribing
  FROM v_catalog.node_subscriptions ORDER BY 1, 2;
  ```
- Check for in-progress subscription changes: `SELECT * FROM v_catalog.node_subscriptions WHERE subscription_state <> 'ACTIVE' OR is_resubscribing;` (0 rows here).
- Check whether a rebalance or reshard is really running:
  ```sql
  SELECT is_rebalance_running, version, is_local_segment_enabled
  FROM v_catalog.elastic_cluster;
  SELECT count(*) FROM v_monitor.rebalance_operations WHERE is_executing;
  SELECT count(*) FROM v_monitor.resharding_events;
  ```
- Check K-Safety and critical nodes:
  ```sql
  SELECT current_fault_tolerance, designed_fault_tolerance FROM system;
  SELECT node_name FROM v_monitor.critical_nodes ORDER BY 1;
  ```
- Measure balance in bytes, not container counts:
  ```sql
  SELECT node_name, count(*) AS containers, sum(used_bytes) AS bytes
  FROM v_monitor.storage_containers GROUP BY 1 ORDER BY 1;
  ```
- For subscription history, read `v_catalog.node_subscription_change_phases` (which subscription, shard, phase, success/failure) and `v_catalog.catalog_subscription_changes` (state evolution). Locally all rows date to 2026-11-09.

**Requires change control (window and approval)**

- `SELECT REBALANCE_SHARDS();` or `SELECT REBALANCE_SHARDS('subcluster');`: reassigns shard subscriptions. Runtime scales with catalog objects and the operation aborts if the session ends. After rebalancing, older backups can no longer restore individual objects; **take a new full backup afterward**.
- `SELECT RESHARD_DATABASE(n);`: changes shard count and boundaries in `default_namespace`; takes a global catalog lock and can affect loads and DDL. Containers are not re-split immediately; use `DO_TM_TASK('RESHARDMERGEOUT')` when needed.
- `adminTools db_add_node` / `db_remove_node` / `db_add_subcluster`: change cluster topology and may trigger automatic shard rebalancing. Forbidden on this cluster.
- `ENABLE_ELASTIC_CLUSTER()`, `ENABLE_LOCAL_SEGMENTS()`, `SET_SCALING_FACTOR()`: change elastic cluster behavior and `elastic_cluster.version`; local segments are disabled here and out of scope for this test.
- Any rebalance/mergeout-related configuration change (`EnableBackgroundReshardMergeout = 1`, `EnableBatchSubscriptions = 1`, `RebalanceDataMode = 0` are visible here) requires a change window and impact review.

**Explicitly not tested locally**

1. Real `REBALANCE_SHARDS` runtime, locking behavior and query impact.
2. Real `RESHARD_DATABASE` execution, rollback conditions and `RESHARDMERGEOUT` effects.
3. Node addition/removal (`adminTools db_add_node` / `db_remove_node` / `db_add_subcluster`) and automatic rebalancing.
4. The actual error text when restoring an individual object from a pre-rebalance backup.
5. Multi-subscriber shard layouts at K-Safe ≥ 1 (this cluster is K-Safe=0).
6. Wide clusters (e.g. 6 or 12 nodes) or ECS collaborating sessions; here there are 3 nodes, 6 subscriptions and `is_collaborating` is false everywhere.

---

## 11. References

- Vertica 25.4 Documentation — Eon Mode architecture: <https://docs.vertica.com/25.4.x/en/architecture/eon-concepts/eon-architecture>
- Vertica 25.4 Documentation — Adding and removing nodes from subclusters: <https://docs.vertica.com/25.4.x/en/eon/managing-subclusters/adding-and-removing-nodes-from-subclusters>
- Vertica 25.4 Documentation — Reshard the default namespace: <https://docs.vertica.com/25.4.x/en/eon/scaling-your-eon-db/change-number-of-shards-db>
- Vertica 25.4 Documentation — RESHARD_DATABASE: <https://docs.vertica.com/25.4.x/en/sql-reference/functions/management-functions/eon-functions/reshard-db>
- Vertica 25.4 Documentation — REBALANCE_SHARDS: <https://docs.vertica.com/25.4.x/en/sql-reference/functions/management-functions/eon-functions/rebalance-shards>
- Vertica 25.4 Documentation — SHARDS system table: <https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-catalog-schema/shards/>
- Vertica 25.4 Documentation — NODE_SUBSCRIPTIONS: <https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-catalog-schema/node-subscriptions/>
- Vertica 25.4 Documentation — NODE_SUBSCRIPTION_CHANGE_PHASES: <https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-catalog-schema/node-subscription-change-phases/>
- Vertica 25.4 Documentation — ELASTIC_CLUSTER: <https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-catalog-schema/elastic-cluster/>
- Vertica 25.4 Documentation — REBALANCE_TABLE_STATUS: <https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-monitor-schema/rebalance-table-status/>
- Vertica 25.4 Documentation — REBALANCE_PROJECTION_STATUS: <https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-monitor-schema/rebalance-projection-status/>
- Vertica 25.4 Documentation — REBALANCE_OPERATIONS: <https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-monitor-schema/rebalance-operations/>
- Vertica 25.4 Documentation — RESHARDING_EVENTS: <https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-monitor-schema/resharding-events/>
- Vertica 25.4 Documentation — Monitoring elastic cluster rebalancing: <https://docs.vertica.com/25.4.x/en/admin/monitoring/monitoring-elastic-cluster-rebalancing/>
- Vertica 25.4 Documentation — Local data segmentation: <https://docs.vertica.com/25.4.x/en/admin/managing-db/managing-nodes/elastic-cluster/local-data-segmentation/>
