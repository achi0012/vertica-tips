---
layout: post_en
title: "Assessing K-Safe=0 Risk in EON: Three Nodes, Four Shards, and One Failure"
date: 2027-01-01 05:00:00 +0800
categories: vertica eon operations
tags: [vertica, eon, k-safe, fault-tolerance, risk, shards, availability]
description: "K-Safe=0 in EON is more than 'no HA': every segment shard has exactly one primary subscriber. A read-only check of the three-node eondb cluster on 2027-01-01 (Vertica v25.4.0-0) finds designed_fault_tolerance and current_fault_tolerance both 0 in v_monitor.system, four shards with six ACTIVE subscriptions, and segment0001 through segment0003 each holding one primary and zero secondary subscribers, with all three nodes listed in critical_nodes. Each node holds about one-third of the rows (366,728,134, 366,627,162, and 366,497,243); per the 25.3 documentation, losing any primary node in a K=0 database puts it into read-only mode, and elastic K-safety will not add a subscription when a three-node K=0 cluster drops to two nodes."
image: /assets/images/og/vertica-eon-ksafe-risk-en.png
faq:
  - q: "What happens when a node fails in a K-Safe=0 EON cluster?"
    a: "On the three-node eondb cluster, each of the three segment shards has exactly one primary subscriber (v_catalog.node_subscriptions has six ACTIVE rows: one per segment shard and three for the replica shard). A failure of any node removes the only primary subscriber for its segment shard, taking 366,497,243 to 366,728,134 rows, roughly 33.3% of the data, out of primary coverage. Per Vertica 25.3 documentation, a K=0 database that loses a primary node enters read-only mode. This run did not stop any node, so the failure itself was not tested; v_monitor.critical_nodes lists all three nodes."
  - q: "How do I check the current K-Safe level in EON?"
    a: "Read designed_fault_tolerance and current_fault_tolerance from v_monitor.system; both are 0 here. The same row shows node_count=3, node_down_count=0, current_epoch=671, ahm_epoch=670, and last_good_epoch=670. Connecting also returns WARNING 6046. v_catalog.ksafe does not exist (ERROR 4568), and v_catalog.system_status is absent as well."
  - q: "Does K-Safe=1 in EON store a second copy of communal data?"
    a: "Per the documentation, K in EON is the number of redundant shard subscriptions, not a second copy of communal objects. At K=1 each shard has a primary and a secondary subscriber; the secondary keeps the shard catalog metadata and does not maintain its own depot, so it reads communal directly when it takes over, which hurts performance during failover. All three segment shards currently have zero secondary subscribers; K=1 requires at least three primary nodes, which this three-node cluster meets."
  - q: "Why is the three-node eondb cluster K-Safe=0?"
    a: "Documentation says Vertica automatically sets K=1 with three or more primary nodes, yet this cluster reports designed_fault_tolerance=0 and current_fault_tolerance=0, one subscription per segment shard, and three rows in critical_nodes. The cluster's design value is 0 (when and how it was set cannot be traced from the system tables). Check v_monitor.system rather than inferring from node count."
  - q: "Can a K-Safe=0 cluster still be backed up?"
    a: "Yes, and it should be. K-Safety protects shard coverage during node failures; backups protect against accidental deletes, bad data, and point-in-time recovery, so neither replaces the other. The documentation also notes that shard subscription changes can prevent object-level restore, so take a fresh backup after changing subscriptions. This run was read-only and did not run vbr."
---
<!--more-->

---

## 1. Bottom line first

K-Safe=0 in EON is not captured by the phrase "no HA." It is a specific set of trade-offs: **each segment shard has exactly one primary subscriber**, **every primary node is a critical node**, and **recovery after a failure depends on communal storage and restarting the failed node**.

Read-only results from the three-node EON cluster `eondb` (Vertica **v25.4.0-0**) on 2027-01-01:

- `v_monitor.system` reports `designed_fault_tolerance = 0`, `current_fault_tolerance = 0`, `node_count = 3`, and `node_down_count = 0`. The recommended K=1 is not in effect here.
- `v_catalog.shards` has **four shards**: `replica` (Replica, `is_replicated = t`) and `segment0001` through `segment0003` (Segment, `is_replicated = f`), with hash bounds 0–1,431,655,738, 1,431,655,739–2,863,311,477, and 2,863,311,478–4,294,967,295.
- `v_catalog.node_subscriptions` has just **six ACTIVE rows**: three for `replica` (one primary plus two secondary) and **one primary, zero secondary, for each of `segment0001`–`segment0003`**.
- The three nodes are the sole primary for the three segment shards: `node1 -> segment0001`, `node2 -> segment0002`, `node3 -> segment0003`. `v_monitor.critical_nodes` lists all **three nodes**, and `critical_subclusters` lists `default_subcluster`.
- Each node holds about one third of the data: **470 / 482 / 496 containers**, **366,828,177 / 366,627,162 / 366,497,243 rows**, and row shares of **33.35% / 33.33% / 33.32%**. The cluster total is **1,448 containers, 1,099,952,582 rows, and 11,987,598,320 bytes (11.16 GiB)**.
- Per the 25.3 documentation, **a K=0 database that loses a primary node enters read-only mode**. `ElasticKSafety=1` is set here, but under the documented stopping rule a three-node K=0 cluster with one node down (two up) will not add a new subscription. **The failure was not simulated**; this cluster prohibits stopping nodes, changing K-Safe, or changing any setting.

In one line: **this three-node cluster runs and spreads data evenly, but each node is the only subscriber for its segment shard; losing one node removes about one third of primary coverage and, per the documentation, puts the database into read-only mode.** The database itself says as much on every connection:

```text
WARNING 6046: The database is currently 0-safe, which could result in catastrophic
data loss in the event of a failure. Do not use k=0 in a production environment.
For test, dev or other non-production environments, K=0 may be acceptable however
Vertica still recommends a minimum value of K=1
```

![eondb K-Safe=0 subscription layout: three nodes each sole primary subscriber for segment0001 to segment0003 with row shares 33.35%, 33.33%, and 33.32%; lower panel compares K=0 and K=1 from documentation]({{ '/assets/images/eon-ksafe0-subscriptions.svg' | relative_url }}){: loading="lazy" }

---

## 2. Lab environment

| Item | Measured value |
|---|---|
| Database | `eondb` (EON), Vertica Analytic Database **v25.4.0-0** |
| Nodes | Three: `v_eondb_node0001`–`0003` (10.89.10.11–13), all `UP`, `PERMANENT`, `is_primary = t`, all in `default_subcluster` |
| K-Safe | **0** (`designed_fault_tolerance = 0`, `current_fault_tolerance = 0`; WARNING 6046 on connect) |
| Shards | **Four**: `replica` + `segment0001`–`segment0003`; `default_shard_count = 3` |
| Subscriptions | `v_catalog.node_subscriptions`: **6 rows**, all `ACTIVE` |
| Critical list | `v_monitor.critical_nodes`: **3 rows** (all nodes); `critical_subclusters`: **1 row** (`default_subcluster`) |
| Setting | `ElasticKSafety = 1` |
| Stored data | `v_monitor.storage_containers`: **1,448 rows** (1,438 distinct `storage_oid`), **1,099,952,582 rows**, **11,987,598,320 bytes** (11.16 GiB / 11.99 GB) |
| Depot limit per node | `v_catalog.storage_locations`: `max_size = 566,381,859,840` bytes (527.48 GiB), `disk_percent = 60%` |
| Communal | `s3://verticadb/eondb` (`location_usage = DATA`, `has_catalog = t`) |
| Epoch | `current_epoch = 671`, `ahm_epoch = 670`, `last_good_epoch = 670` (`v_catalog.epochs` has one row: epoch 670) |
| Active events | 6 rows: three `Node State Change` (Informational) and three `Low Disk Space` (Warning, 77%); **0** rows with `event_code = 20` (Cluster Read-only) |
| Lab objects | **None**; read-only throughout, no `CREATE` / `DROP` / `INSERT` / `COPY` / `REBALANCE_SHARDS`, no setting changed |
| Access | `/usr/bin/python3 ~/.hermes/scripts/sched/connect_eondb.py --sql "…"` |
| Time | 2027-01-01 05:00–05:35 (Asia/Taipei); database timestamps are UTC (`+00`) |

```sql
=> SELECT version();
 Vertica Analytic Database v25.4.0-0

=> SELECT node_name, node_address, node_state, is_primary, node_type, is_readonly
   FROM v_catalog.nodes ORDER BY node_name;
      node_name      | node_address | node_state | is_primary | node_type | is_readonly
---------------------+--------------+------------+------------+-----------+-------------
 v_eondb_node0001    | 10.89.10.11  | UP         | t          | PERMANENT | f
 v_eondb_node0002    | 10.89.10.12  | UP         | t          | PERMANENT | f
 v_eondb_node0003    | 10.89.10.13  | UP         | t          | PERMANENT | f
```

> Every number in this article was measured on 2027-01-01. `eondb` is a shared cluster and only `SELECT` statements were run. Claims taken from documentation are marked as such and linked with their version.

---

## 3. How it works: EON K-Safety governs subscriptions, not data copies

### 3.1 What K means in EON

The Vertica 25.3 documentation ("Data integrity and high availability in an Eon Mode database") defines EON K-safety as the **number of redundant shard subscriptions**. K is the number of primary nodes that can fail while the database still runs safely. At K=1 each shard has two subscribers: a primary responsible for running the Tuple Mover and maintaining the shard, and a secondary that keeps a copy of the shard's catalog metadata so it can take over if the primary fails.

This differs from Enterprise mode. Enterprise K-safety uses buddy projections, a second projection copy of the same data. EON redundancy comes from multiple nodes subscribing to the same shard; the data itself lives in communal storage, and the object store provides durability.

```sql
-- Documentation, 25.3:
-- K=1: each shard has a primary and a secondary subscriber.
-- The secondary does not maintain its own depot; when it takes over it reads
-- communal directly, which affects performance.
-- K=0: losing a primary node puts the database into read-only mode.
-- K=1 needs at least 3 primary nodes; K=2 needs at least 5.
```

### 3.2 Two requirements for normal operation

| Requirement | Definition | Here |
|---|---|---|
| Quorum | More than half of the primary nodes are up (at least 2 of 3) | 3 of 3 up, quorum holds |
| Shard coverage | Every shard has at least one primary subscriber online | Each segment shard has exactly one subscriber; losing it loses coverage |

Losing quorum or primary shard coverage puts EON into **read-only mode**: DDL/DML that changes the global catalog fail (`ERROR 10428` / `ERROR 10422`), while queries can still run on a subcluster that has shard coverage. Queries with no coverage fail with `ERROR 9099: Cannot find participating nodes to run the query`.

### 3.3 K=0, K=1, and K=2 compared

| Item | K=0 (this cluster) | K=1 | K=2 |
|---|---|---|---|
| Minimum primary nodes | 1 | 3 | 5 |
| Subscribers per shard | 1 (primary) | 2 (primary + secondary) | 3 |
| Secondary's role | none | Keeps shard metadata; no depot | Same, one more copy |
| One primary node fails | Read-only per documentation | Secondary takes over; database keeps running (reads communal directly, slower) | Keeps running |
| This cluster | 3 nodes, 4 shards, 6 subscriptions | Node count qualifies (3), but K is 0 and segments have no secondary | Not enough nodes (3) |

**Do not read K=1 as doubling communal capacity.** Per the documentation, the secondary keeps only shard catalog metadata and does not maintain a separate depot. That does not mean zero cost: there is extra metadata to maintain, failover performance drops because the secondary reads communal directly, and enabling it requires a change procedure with `MARK_DESIGN_KSAFE` and `REBALANCE_SHARDS`. Those costs cannot be measured read-only, so they are **not tested here**.

### 3.4 How to check the current K-Safe level

```sql
=> SELECT node_count, node_down_count, designed_fault_tolerance,
          current_fault_tolerance, current_epoch, ahm_epoch, last_good_epoch,
          ros_row_count, total_used_bytes
   FROM v_monitor.system;
 node_count | node_down_count | designed_fault_tolerance | current_fault_tolerance | current_epoch | ahm_epoch | last_good_epoch | ros_row_count | total_used_bytes
------------+-----------------+--------------------------+-------------------------+---------------+-----------+-----------------+---------------+------------------
          3 |               0 |                        0 |                       0 |           671 |       670 |             670 |   1099952582 |      11987598320
```

`designed_fault_tolerance` is the configured level and `current_fault_tolerance` the actual state. Both are 0 here, consistent with WARNING 6046 and the three rows in `critical_nodes`.

A common wrong turn is to query `v_catalog.ksafe`:

```sql
=> SELECT * FROM v_catalog.ksafe;
ERROR 4568: Relation "v_catalog.ksafe" does not exist
```

That table does not exist on 25.4 (nor does `v_catalog.system_status`). Read K-Safe from `v_monitor.system`, or derive shard coverage from `v_catalog.shards` and `v_catalog.node_subscriptions`.

---

## 4. Step-by-step measurements

### 4.1 Four shards and their hash bounds

```sql
=> SELECT shard_name, shard_type, is_replicated, has_objects,
          lower_hash_bound, upper_hash_bound
   FROM v_catalog.shards ORDER BY shard_name;
  shard_name  | shard_type | is_replicated | has_objects | lower_hash_bound | upper_hash_bound
-------------+------------+---------------+-------------+------------------+------------------
 replica     | Replica    | t             | t           |                  |
 segment0001 | Segment    | f             | t           |                0 |       1431655738
 segment0002 | Segment    | f             | t           |       1431655739 |       2863311477
 segment0003 | Segment    | f             | t           |       2863311478 |       4294967295
```

`replica` is a Replica shard with `is_replicated = t` and holds replicated objects needed on every node. The three segment shards hold segmented data and have `is_replicated = f`. **Only the replica shard is replicated; the segment shards are not** — a point easily misread from the `is_replicated` column.

### 4.2 Six subscriptions: who subscribes to what

```sql
=> SELECT node_name, shard_name, subscription_state, is_primary,
          is_participating_primary, is_resubscribing
   FROM v_catalog.node_subscriptions ORDER BY node_name, shard_name;
      node_name      |  shard_name  | subscription_state | is_primary | is_participating_primary | is_resubscribing
---------------------+--------------+--------------------+------------+--------------------------+-----------------
 v_eondb_node0001    | replica      | ACTIVE             | t          | t                        | f
 v_eondb_node0001    | segment0001  | ACTIVE             | t          | t                        | f
 v_eondb_node0002    | replica      | ACTIVE             | f          | t                        | f
 v_eondb_node0002    | segment0002  | ACTIVE             | t          | t                        | f
 v_eondb_node0003    | replica      | ACTIVE             | f          | t                        | f
 v_eondb_node0003    | segment0003  | ACTIVE             | t          | t                        | f
```

Aggregated by shard:

```sql
=> SELECT shard_name, count(*) AS subscriptions,
          sum(CASE WHEN is_primary THEN 1 ELSE 0 END) AS primary_subs,
          sum(CASE WHEN NOT is_primary THEN 1 ELSE 0 END) AS secondary_subs
   FROM v_catalog.node_subscriptions GROUP BY 1 ORDER BY 1;
  shard_name  | subscriptions | primary_subs | secondary_subs
--------------+---------------+--------------+----------------
 replica      |             3 |            1 |              2
 segment0001  |             1 |            1 |              0
 segment0002  |             1 |            1 |              0
 segment0003  |             1 |            1 |              0
```

This is K-Safe=0 in plain sight: **every segment shard has `secondary_subs = 0`**. `replica` has three because it is a replicated shard subscribed by all three nodes, not because segment data has a backup.

### 4.3 All three nodes are critical

```sql
=> SELECT node_name FROM v_monitor.critical_nodes ORDER BY node_name;
      node_name
---------------------
 v_eondb_node0001
 v_eondb_node0002
 v_eondb_node0003

=> SELECT subcluster_name FROM v_monitor.critical_subclusters;
  subcluster_name
------------------
 default_subcluster
```

The `system_tables` description for `critical_nodes` reads "Nodes whose failure will result in cluster shutdown" (and "Subclusters whose failure will result in cluster shutdown" for `critical_subclusters`). In the 25.3 EON documentation, however, the consequence is going into read-only mode, not shutdown; the table description carries Enterprise-style wording. In practice follow the EON documentation. This run **did not simulate a failure**, so the wording difference cannot be settled experimentally here.

### 4.4 How much does each node hold? Containers and rows

```sql
=> SELECT node_name, count(*) AS containers,
          sum(total_row_count) AS rows, sum(used_bytes) AS bytes
   FROM v_monitor.storage_containers GROUP BY 1 ORDER BY 1;
      node_name      | containers |    rows    |    bytes
---------------------+------------+------------+-------------
 v_eondb_node0001    |        470 |  366828177 |  3997363839
 v_eondb_node0002    |        482 |  366627162 |  3995253707
 v_eondb_node0003    |        496 |  366497243 |  3994980774
```

Broken down by shard and node:

```sql
=> SELECT shard_name, node_name, count(*) AS containers,
          sum(total_row_count) AS rows, sum(used_bytes) AS bytes
   FROM v_monitor.storage_containers GROUP BY 1,2 ORDER BY 1,2;
  shard_name  |      node_name      | containers |    rows    |   bytes
--------------+---------------------+------------+------------+------------
 replica      | v_eondb_node0001    |          5 |     100043 |    2779178
 replica      | v_eondb_node0002    |          5 |     100043 |    2779178
 replica      | v_eondb_node0003    |          5 |     100043 |    2779178
 segment0001  | v_eondb_node0001    |        465 |  366728134 | 3994584661
 segment0002  | v_eondb_node0002    |        477 |  366527119 | 3992474529
 segment0003  | v_eondb_node0003    |        491 |  366397200 | 3992201596
```

Key points:

- **Each segment shard's data appears on exactly one node in `storage_containers`**: segment0001 only on node1, segment0002 only on node2, segment0003 only on node3. This is the storage-layer counterpart of `secondary_subs = 0`.
- Row shares are **33.35% / 33.33% / 33.32%** (a spread of 0.03 percentage points). The container counts 470 / 482 / 496 differ mostly because of many small containers, which is not the same as data skew (the same 470 / 482 / 496 were dissected in the skew article).
- Totals: 1,448 containers, 1,099,952,582 rows, 11,987,598,320 bytes (11.16 GiB).

### 4.5 Storage locations and depot headroom

```sql
=> SELECT node_name, location_label, location_path, location_usage,
          has_catalog, max_size, disk_percent
   FROM v_catalog.storage_locations ORDER BY location_usage, node_name;
      node_name      |   location_label   |              location_path               | location_usage | has_catalog |   max_size   | disk_percent
---------------------+--------------------+------------------------------------------+----------------+-------------+--------------+--------------
                     |                    | s3://verticadb/eondb                     | DATA           | t           |            0 |
 v_eondb_node0001    |                    | /data/eondb/v_eondb_node0001_data        | DATA,TEMP      | f           |            0 |
 v_eondb_node0002    |                    | /data/eondb/v_eondb_node0002_data        | DATA,TEMP      | f           |            0 |
 v_eondb_node0003    |                    | /data/eondb/v_eondb_node0003_data        | DATA,TEMP      | f           |            0 |
 v_eondb_node0001    | auto-data-depot    | /data/depot/eondb/v_eondb_node0001_depot | DEPOT          | f           | 566381859840 | 60%
 v_eondb_node0002    | auto-data-depot    | /data/depot/eondb/v_eondb_node0002_depot | DEPOT          | f           | 566381859840 | 60%
 v_eondb_node0003    | auto-data-depot    | /data/depot/eondb/v_eondb_node0003_depot | DEPOT          | f           | 566381859840 | 60%
```

- Communal storage is the object store `s3://verticadb/eondb` (`has_catalog = t`); durability of the data rests with that object store. **K-Safety is not a communal backup mechanism.**
- Each node's depot limit is 566,381,859,840 bytes (527.48 GiB, 60%), and each node currently uses about 3.72 GiB (one third of 11.99 GB), or **0.71%** of its limit. Depot space is not the main obstacle to enabling K=1, but this is only depot, not metadata or operational cost.
- `ElasticKSafety = 1` is set. Per the 25.3 documentation, elastic K-safety adds subscriptions only while the number of up primary nodes is greater than N ÷ 2 + K + 1. Here N=3 and K=0, so the threshold is > 2.5; with one node down only two are up, which is not > 2.5, so **no new subscription is added**. Establishing a new subscription also takes time to fetch shard metadata, so it is not an instantaneous rescue. This is a documentation-based deduction, **not tested here**.

---

## 5. What happens when one node fails (documentation; not simulated)

### 5.1 Single-node failure impact matrix

| Failed node | Segment shard losing its only primary | Rows affected | Share of rows | Bytes affected |
|---|---|---:|---:|---:|
| `v_eondb_node0001` | `segment0001` (465 containers) | 366,728,134 | 33.35% | 3,994,584,661 |
| `v_eondb_node0002` | `segment0002` (477 containers) | 366,527,119 | 33.33% | 3,992,474,529 |
| `v_eondb_node0003` | `segment0003` (491 containers) | 366,397,200 | 33.32% | 3,992,201,596 |

(Each node also holds five replica containers with 100,043 rows; that is small and does not change the conclusion.)

Per the 25.3 documentation, the sequence is:

1. Two of three nodes remain up, so quorum still holds (2 > 1.5).
2. But the failed node was the only primary subscriber for its segment shard, so **primary shard coverage disappears immediately**.
3. "In a K=0 database, the loss of a primary node will result in the database going into read-only mode" → **read-only**.
4. In read-only mode, DDL/DML that changes the global catalog fail: `CREATE TABLE` returns `ERROR 10428: Transaction commit aborted since the database is currently in read-only mode`, and `COPY` returns `ERROR 10422: Running DML statements is not possible in read-only mode` (documentation examples).
5. Queries can run on subclusters that have shard coverage; queries without coverage return `ERROR 9099: Cannot find participating nodes to run the query` (documentation example). This cluster has only `default_subcluster`, so there is no second subcluster to serve the uncovered shard.
6. Recovery, per the documentation, is to restart the failed node. After it rejoins, the nodes that stayed up restart to resubscribe to shards; client connections drop during that restart.

### 5.2 What makes it worse

- **Two simultaneous failures**: one of three nodes remains, quorum fails (1 is not > 1.5), read-only is certain, and most queries cannot complete.
- **All three down**: the cluster is unavailable until restarted.
- **No elastic rescue**: as noted in 4.5, a three-node K=0 cluster losing one node does not meet the documented elastic K-safety threshold; even when the threshold is met, fetching shard metadata takes time.
- **WARNING 6046's "catastrophic data loss"**: this is Vertica's official warning for K=0. The data lives in communal, but shard subscriptions and metadata have no redundancy; writes stop during the failure and recovery adds risk. Do not interpret "communal has the data" as "K=0 carries no data risk."

### 5.3 Where to look when monitoring

Current healthy-state measurements:

- `v_catalog.nodes.is_readonly`: all three nodes `f`.
- `v_monitor.active_events` with `event_code = 20` (Cluster Read-only): **0 rows**; the six current events are three `Node State Change` (Informational) and three `Low Disk Space` (Warning, 77%).
- `v_monitor.system.node_down_count = 0`.
- `v_monitor.node_states`: latest state for all three nodes is `UP` (last 2026-12-15 19:01:15 UTC).

On failure, the documentation says to expect `is_readonly = t`, an active event with `event_code = 20`, and `node_down_count > 0`. These are post-hoc signals; **there is no failure sample on this host to verify them**.

### 5.4 Where the K=0 risk boundary actually is

Separate three things. **Communal data durability** is the job of `s3://verticadb/eondb`; losing one node does not make committed ROS data vanish from communal storage. **Shard availability and metadata redundancy** are governed by subscriptions; at K=0 a segment shard has only one subscription and the metadata served by that node, so losing it loses primary coverage. **Backups and restore points** protect against accidental deletes, logical errors, and going back to an earlier point in time, which is unrelated to K-Safe. The core risk of K=0 is therefore "one node failure immediately leaves about 33.3% of the data without primary coverage (read-only per documentation) plus extra recovery work," not "communal data disappears on its own." Still, WARNING 6046's catastrophic data loss wording is a reminder that when metadata has no redundancy, both the outage and the recovery carry more risk than at K=1. If the data can be rebuilt (tests, or the source still exists), rerunning the load can absorb that risk; if the data is the only copy, it should not depend on K=0 alone. This is also why the article separates "the node can be restarted after a failure" from "the data does not disappear": the first rests on K-Safe and subscriptions, the second on communal storage and backups, and each needs its own verification. An on-call document that says only "K=0 is still readable and writable" will make responders underestimate the impact of a failure.

---

## 6. Common mistakes and anti-patterns

1. **Inferring K-Safe from node count**: documentation says three or more primary nodes are automatically set to K=1, yet this three-node cluster has `designed_fault_tolerance = 0` and `current_fault_tolerance = 0`, with zero secondary subscriptions on the segment shards. **Trust the `v_monitor.system` columns**, not the node count.
2. **Querying `v_catalog.ksafe`**: on 25.4 this returns `ERROR 4568: Relation "v_catalog.ksafe" does not exist`; `v_catalog.system_status` is absent too. Use `v_monitor.system`, or count primary and secondary subscriptions per shard yourself.
3. **Reading `v_catalog.shards.is_replicated = t` as "everything is replicated"**: that is the `replica` shard; all three segment shards have `is_replicated = f` and one primary subscriber each.
4. **Treating the three `replica` subscriptions as "every shard has three subscribers"**: aggregate per shard; `segment0001`–`segment0003` each have one ACTIVE row. `replica` has three because it is a replicated shard.
5. **Assuming K=1 doubles communal or depot capacity**: per documentation, EON's K is subscription redundancy; the secondary keeps shard catalog metadata and no depot, reading communal directly on takeover. Keep the accounts separate: communal durability is the object store's job, depot is a local cache, K-Safety is subscription redundancy.
6. **Treating `ElasticKSafety = 1` as automatic rescue**: under the documented stopping rule, a three-node K=0 cluster with two nodes up does not add a subscription, and a new subscription needs metadata before it can take over. It is not instantaneous.
7. **Applying `critical_nodes`' "cluster shutdown" description to EON**: the 25.3 EON documentation says read-only. This run did not test failure; follow the EON chapter rather than arguing from the table comment.
8. **Calling 470 / 482 / 496 containers data skew**: actual distribution is measured by rows and bytes, which here are 33.35% / 33.33% / 33.32%; the container count difference was broken down in the earlier skew article (small containers and system tables).

---

## 7. Risks and recommendations

### Do now (read-only, low risk)

- **Add K-Safe checks to routine inspection**: `v_monitor.system` (`designed_fault_tolerance`, `current_fault_tolerance`, `node_down_count`), per-shard primary and secondary subscription counts in `v_catalog.node_subscriptions`, and the row count of `v_monitor.critical_nodes`. Also confirm `v_catalog.nodes.is_readonly` is `f` for all nodes and `active_events` has no `event_code = 20`.
- **Write a "one node down" runbook**: the local impact map is "failed node -> its only segment shard -> about 33.3% of rows -> read-only -> restart the node". Put that mapping in the on-call documentation so nobody has to improvise during an incident.
- **Define where K=0 is acceptable**: documentation recommends at least K=1 for production and reserves K=0 for test, development, or rebuildable data. This three-node `eondb` is a shared test cluster, so K=0 is acceptable; if it ever holds data that cannot be rebuilt, plan an upgrade.
- **Govern backup and K-Safety separately**: K=0 does not prevent backups, and backups do not replace K=1. Subscription changes can affect object-level restore per documentation, so take a full backup and record restore points before and after any change. This run did not execute backups.
- **Watch local disk warnings**: all three nodes have `Low Disk Space` (77%) warnings in active events. That is unrelated to K-Safe, but verify OS disk space before enabling K=1 or rebalancing.

### Requires change (maintenance window / approval; not tested here)

- **Raise K-Safe to 1**: per the 25.3 documentation, a superuser calls `SELECT MARK_DESIGN_KSAFE(1);` and then `REBALANCE_SHARDS()` for the subscription configuration to take effect (`MARK_DESIGN_KSAFE` alone does not change subscriptions immediately). Three primary nodes satisfy the minimum for K=1; `replica` already has three subscriptions, so the missing piece is a secondary subscription on each of the three segment shards.
- **Pre/post check list**: `v_monitor.system.designed_fault_tolerance / current_fault_tolerance` should move from 0 to 1; every shard should have at least two subscribers (segment shards currently have zero secondary); `critical_nodes` should no longer contain all three nodes (actual rows to be verified after the change); `v_catalog.node_subscriptions` and `v_monitor.node_states` should show no non-ACTIVE subscriptions or DOWN nodes. **All of this is documentation-driven; this cluster prohibits the change, so it is not tested.**
- **Costs and cautions**: plan a maintenance window (`REBALANCE_SHARDS` creates new subscriptions and writes phase records; duration depends on data and network); takeover by a secondary reads communal directly and can slow queries; take a fresh backup afterward so object-level restore is tied to the new subscription layout.
- **K=2 is out of reach here**: it needs at least five primary nodes and this cluster has three; reaching K=2 would require adding nodes and rebalancing first.
- **Failure drills**: this cluster prohibits stopping nodes, so read-only behavior, `ERROR 10422` / `10428` / `9099`, and the elastic K-safety threshold could not be tested. Any drill belongs on a disposable test cluster with a backup taken first.

---

## 8. References

- Vertica 25.3 documentation: Data integrity and high availability in an Eon Mode database (K-Safety, quorum, shard coverage, elastic K-safety, read-only mode, critical nodes)  
  https://docs.vertica.com/25.3.x/en/architecture/eon-concepts/data-integrity-and-high-availability-an-eon-db
- Vertica 25.3 documentation: MARK_DESIGN_KSAFE (setting K; in EON it takes effect with REBALANCE_SHARDS)  
  https://docs.vertica.com/25.3.x/en/sql-reference/functions/management-functions/catalog-functions/mark-design-ksafe/
- Vertica 25.3 documentation: REBALANCE_SHARDS  
  https://docs.vertica.com/25.3.x/en/sql-reference/functions/management-functions/eon-functions/rebalance-shards/
- Vertica 25.3 documentation: CRITICAL_NODES system table  
  https://docs.vertica.com/25.3.x/en/sql-reference/system-tables/v-monitor-schema/critical-nodes/
- Vertica 25.3 documentation: Designing for K-safety (K=1 needs 3+ nodes, K=2 needs 5+ nodes)  
  https://docs.vertica.com/25.3.x/en/admin/configuring-db/creating-db-design/creating-custom-designs/planning-your-design/designing-k-safety/
