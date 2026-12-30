---
layout: post_en
title: "EON Node Subscription Change Phases: What 31 Phase Records Mean"
date: 2026-12-31 05:00:00 +0800
categories: vertica eon operations
tags: [vertica, eon, node-subscription, phases, resizing, operations]
description: "When you add or remove a node in EON, a subscription does not change in one step: it moves through PENDING, PASSIVE, ACTIVE, and REMOVING, and each transition is split into phases written to v_catalog.node_subscription_change_phases. A read-only check on the three-node eondb cluster finds 31 rows, all from cluster build day 2026-11-09: six CREATE subscriptions of four phases each (24 rows, the whole batch finishing in 14.618 ms in parallel over 68,195 bytes of shard metadata), plus four drop subscription rows and three drop object rows. Four later cluster restarts added nothing, because restarts are recorded in v_monitor.node_states, not here."
image: /assets/images/og/vertica-eon-node-subscription-phases-en.png
faq:
  - q: "Why does an EON node subscription change take more than one step?"
    a: "Because a subscription moves through PENDING, PASSIVE, and ACTIVE (and REMOVING then gone when deleted), and each transition is split into phases. The 31 rows in v_catalog.node_subscription_change_phases on this host come from cluster creation on 2026-11-09: six CREATE SUBSCRIPTION records of four phases each (COLLECT SHARD METADATA, COLLECT SHARD METADATA WITH LOCK, INSTALL SHARD METADATA SMALL, COMMIT) for 24 rows, plus four drop subscription rows and three drop object rows. v_catalog.catalog_subscription_changes also holds 31 rows covering the PENDING to PASSIVE to ACTIVE to REMOVING transitions."
  - q: "Which phase is slowest across the 31 records?"
    a: "COLLECT SHARD METADATA WITH LOCK: six rows between 6.014 and 6.033 ms, average 6.026 ms. Next is COMMIT at 4.106 to 4.281 ms (average 4.23 ms), then INSTALL SHARD METADATA SMALL at 2.924 to 2.941 ms (average 2.935 ms), and COLLECT SHARD METADATA at 1.339 to 1.356 ms (average 1.35 ms). The four phases of the six subscriptions interleave in parallel, so the whole batch spans 14.618 ms from the first phase to the last COMMIT."
  - q: "Why do some phases have a start_time of 2000-01-01?"
    a: "That is the sentinel for drop object phases. The three drop object rows here (subscription_oid = -1, num_objs_affected = 1, end_time between 2026-11-09 07:52:09.919 and .921) all have start_time 2000-01-01 00:00:00+00, so end_time minus start_time yields roughly 847,525,929,921 ms. Exclude action = 'drop object' before computing durations; drop subscription itself takes only 0.016 to 0.040 ms."
  - q: "How do I know an EON subscription change has finished?"
    a: "Check four read-only things together: v_catalog.node_subscriptions has no rows with subscription_state other than ACTIVE (all six are ACTIVE here); every segment shard has at least one primary subscriber (one each on segment0001 to segment0003, and three subscriptions on replica with one primary); node_subscription_change_phases has no rows with phase_result other than SUCCESS, retried other than 0, or phase_limit_reached; and resharding_events and rebalance_operations are both empty, elastic_cluster.is_rebalance_running is false, and the latest v_monitor.node_states entry for all three nodes is UP."
  - q: "Do node restarts leave phase records?"
    a: "No. v_monitor.node_states has 63 rows, with five INITIALIZING, READY, UP cycles per node and the last one on 2026-12-15 between 18:41 and 19:01 UTC, while node_subscription_change_phases still holds 31 rows all dated 2026-11-09. Look at v_monitor.node_states for restarts and the phase table for subscription changes."
---
<!--more-->

---

## 1. Bottom line first

When you add a node, remove a node, or run `REBALANCE_SHARDS` in EON, Vertica does **not** write a single "done" record. Every shard-to-node subscription goes through state transitions, and every transition is broken into phases written row by row to `v_catalog.node_subscription_change_phases`, while the states themselves live in `v_catalog.catalog_subscription_changes`.

Read-only results from the external three-node EON cluster `eondb` on 2026-12-31 (Vertica **v25.4.0-0**, K-Safe=0):

- `v_catalog.node_subscription_change_phases` holds **31 rows**, all dated **2026-11-09**, the day the cluster was built. Nothing has been added since.
- Those 31 rows break down as **24 CREATE SUBSCRIPTION phases** (six subscriptions times four phases), **4 drop subscription rows**, and **3 drop object rows**.
- Average CREATE phase durations: `COLLECT SHARD METADATA` **1.35 ms**, `COLLECT SHARD METADATA WITH LOCK` **6.026 ms**, `INSTALL SHARD METADATA SMALL` **2.935 ms**, `COMMIT` **4.23 ms**. All six subscriptions interleave in parallel; the batch spans **14.618 ms** from the first phase to the final `COMMIT`, and every row carries `new_content_size = 68,195` bytes.
- Every one of the 31 rows has `phase_result = SUCCESS`, `retried = 0`, and `phase_limit_reached = false`. This is **build-time output from a healthy cluster**, not a record of failures.
- `v_catalog.catalog_subscription_changes` also has **31 rows**, moving from catalog version **6** to **873** across 12 distinct versions: `"" -> PENDING` (6), `PENDING -> PASSIVE` (6), `PASSIVE -> ACTIVE` (6), `ACTIVE -> ACTIVE` (4), `ACTIVE -> REMOVING` (4), `REMOVING -> ""` (4), and `REMOVING -> REMOVING` (1).
- Today `v_catalog.node_subscriptions` has **6 ACTIVE rows**. Each of the three segment shards has exactly **1** primary subscriber (K-Safe=0); the `replica` shard has three subscriptions with one primary.
- The cluster has started up **4 more times** since build day (`v_monitor.node_states` has 63 rows, five `INITIALIZING -> READY -> UP` cycles per node) and produced **no phase rows**; restart state is recorded in `v_monitor.node_states`, not here.
- `v_monitor.resharding_events` has **0 rows**, `v_monitor.rebalance_operations` **0 rows**, and `v_catalog.elastic_cluster.is_rebalance_running = false`. This cluster has never been expanded, shrunk, or resharded.

In one line: **the 31 rows are the construction log of how this cluster attached six subscriptions and later removed three extras; they are not recent activity.**

![EON node subscription changes: state path for 31 phase records and six subscriptions. Top shows catalog_subscription_changes states with transition counts; bottom shows the four CREATE SUBSCRIPTION phases with average durations and the 14.618 ms batch span]({{ '/assets/images/eon-subscription-phases.svg' | relative_url }}){: loading="lazy" }

---

## 2. Lab environment

| Item | Measured value |
|---|---|
| Database | `eondb` (EON), Vertica Analytic Database **v25.4.0-0** |
| Nodes | Three: `v_eondb_node0001` to `0003` (10.89.10.11 to 13), all `PERMANENT`, `is_primary = true` |
| K-Safe | **0** (WARNING 6046 on connect; all three nodes appear in `v_monitor.critical_nodes`) |
| Shards | **Four**: `replica` (Replica) and `segment0001` to `segment0003` (Segment) |
| Namespace | `default_namespace`, `default_shard_count = 3` |
| Current subscriptions | `v_catalog.node_subscriptions`: **6 rows**, all `ACTIVE` |
| Phase records | `v_catalog.node_subscription_change_phases`: **31 rows** |
| State-change records | `v_catalog.catalog_subscription_changes`: **31 rows**, catalog version 6 to 873 |
| Node-state records | `v_monitor.node_states`: **63 rows**; latest 2026-12-15 19:01:15 UTC (all three nodes `UP`) |
| Epoch | `v_catalog.epochs` has just **1 row**: epoch **670**, `epoch_close_time` 2026-12-15 10:05:38 UTC |
| Scaling state | `resharding_events` **0**, `rebalance_operations` **0**, `rebalance_table_status` **201**, `is_rebalance_running = false` |
| Lab objects | **None**; read-only throughout, no tables created and no settings or subscriptions changed |
| Access | `/usr/bin/python3 ~/.hermes/scripts/sched/connect_eondb.py --sql "…"` |
| Time | 2026-12-31 05:00 to 05:20 (Asia/Taipei); database time columns are UTC (`+00`) |

```sql
=> SELECT version();
 Vertica Analytic Database v25.4.0-0

=> SELECT count(*) AS nodes FROM v_catalog.nodes;
 nodes
-------
     3

=> SELECT shard_name, shard_type, is_replicated, has_objects
   FROM v_catalog.shards ORDER BY shard_name;
  shard_name  | shard_type | is_replicated | has_objects
-------------+------------+---------------+-------------
 replica     | Replica    | t             | t
 segment0001 | Segment    | f             | t
 segment0002 | Segment    | f             | t
 segment0003 | Segment    | f             | t
```

> Every number here was measured on 2026-12-31. This is a shared cluster, so only `SELECT` statements were run: no `REBALANCE_SHARDS`, no `RESHARD_DATABASE`, no `adminTools` node changes, no `DROP`, no `CREATE`, no `DO_TM_TASK`, and no configuration changes.

---

## 3. Four tables, four different jobs

Start with the official descriptions in `system_tables` (measured):

```sql
=> SELECT table_schema, table_name, table_description
   FROM system_tables
   WHERE table_name IN ('node_subscription_change_phases','node_subscriptions',
                        'catalog_subscription_changes','node_states',
                        'resharding_events','rebalance_operations')
   ORDER BY table_name;
        table_schema        |          table_name           |          table_description
----------------------------+-------------------------------+-------------------------------------
 v_catalog                  | catalog_subscription_changes  | History of shard state changes
 v_monitor                  | node_states                   | Node recovery state change history
 v_catalog                  | node_subscription_change_phases | Phases during subscription change execution
 v_catalog                  | node_subscriptions            | Information on shards nodes are subscribed to
 v_monitor                  | rebalance_operations          | Rebalance operations status.
 v_monitor                  | resharding_events             | Current and historical Resharding activities
```

The four tables answer completely different questions:

| Question | Table | State here |
|---|---|---|
| Which node subscribes to which shard right now? | `v_catalog.node_subscriptions` | 6 rows, all `ACTIVE` |
| How did subscription state change (who became primary)? | `v_catalog.catalog_subscription_changes` | 31 rows, version 6 to 873 |
| Which phase is this change on, and how long did it take? | `v_catalog.node_subscription_change_phases` | 31 rows, all 2026-11-09 |
| Are nodes alive, and how often did they restart? | `v_monitor.node_states` | 63 rows, five startup cycles |
| Is a reshard or rebalance running? | `v_monitor.resharding_events`, `rebalance_operations` | 0 rows each |

**The state flow** (from actual `old_state -> new_state` values in `catalog_subscription_changes`):

```
(none) --6--> PENDING --6--> PASSIVE --6--> ACTIVE --4--> REMOVING --4--> (none)
                                              │                │
                                              └─ ACTIVE->ACTIVE ┘
                                                 (4 rows, primary handovers)
                                                 plus 1 REMOVING->REMOVING row
```

- `PENDING`: the subscription exists but has not received the shard metadata yet.
- `PASSIVE`: metadata has arrived, but the subscription is not serviceable yet.
- `ACTIVE`: the subscription is live; `is_primary` and `is_participating_primary` decide who reads and writes communal storage.
- `REMOVING`: removal in progress, after which the row disappears.
- Official docs add that `is_resubscribing = t` appears only on `PENDING` subscriptions created at cluster or node startup; subscriptions created by `REBALANCE_SHARDS` that became `ACTIVE` report `f`. Here all six rows are `ACTIVE` with `is_resubscribing = f`.

---

## 4. Anatomy of the 31 rows: one build, two teardowns

### 4.1 Overview first

```sql
=> SELECT subscription_change_type, action, count(*) AS n,
          round(min(extract(epoch from (end_time-start_time)))*1000,3) AS min_ms,
          round(max(extract(epoch from (end_time-start_time)))*1000,3) AS max_ms
   FROM v_catalog.node_subscription_change_phases
   WHERE action <> 'drop object'
   GROUP BY 1,2 ORDER BY 1, min(start_time);
 subscription_change_type |            action             | n | min_ms | max_ms
--------------------------+-------------------------------+---+--------+--------
 CREATE SUBSCRIPTION      | COLLECT SHARD METADATA        | 6 |  1.339 |  1.356
 CREATE SUBSCRIPTION      | COLLECT SHARD METADATA WITH LOCK | 6 | 6.014 | 6.033
 CREATE SUBSCRIPTION      | INSTALL SHARD METADATA SMALL  | 6 |  2.924 |  2.941
 CREATE SUBSCRIPTION      | COMMIT                        | 6 |  4.106 |  4.281
 DROP SUBSCRIPTION        | drop subscription             | 4 |  0.016 |  0.040
```

Total: 6 + 6 + 6 + 6 = 24 CREATE rows, 4 drop subscription rows, and 3 drop object rows, giving **31**.

### 4.2 CREATE: six subscriptions times four phases in 14.618 ms

The 24 CREATE rows belong to **six `subscription_oid` values**, exactly four rows each, in a fixed order:

| Order | action | Start offset (vs. first phase) | Average | Range |
|---|---|---|---|---|
| 1 | `COLLECT SHARD METADATA` | 0.000 ms | 1.35 ms | 1.339 to 1.356 ms |
| 2 | `COLLECT SHARD METADATA WITH LOCK` | 1.357 ms | 6.026 ms | 6.014 to 6.033 ms |
| 3 | `INSTALL SHARD METADATA SMALL` | 7.391 ms | 2.935 ms | 2.924 to 2.941 ms |
| 4 | `COMMIT` | 10.337 ms | 4.23 ms | 4.106 to 4.281 ms |

The batch runs from `2026-11-09 07:28:09.931041+00` to `2026-11-09 07:28:09.945659+00`, **14.618 ms**. All six subscriptions start each phase at the same timestamp (all six `COLLECT SHARD METADATA WITH LOCK` rows start at `.932398`, all six `COMMIT` rows at `.941378`), which means one session processed them as a batch rather than one at a time.

```sql
=> SELECT subscription_oid, subscriber_node_name, shard_name,
          listagg(action, ' -> ') WITHIN GROUP (ORDER BY start_time) AS phases
   FROM v_catalog.node_subscription_change_phases
   WHERE subscription_change_type='CREATE SUBSCRIPTION'
   GROUP BY 1,2,3;
ERROR 3457: Function listagg(varchar, unknown) does not exist, or permission is denied...
```

(The comma-separator argument to `listagg` and `string_agg` needs an explicit cast on this host, which the query above omits; this article uses the grouped query below instead.)

```sql
=> SELECT subscription_oid, subscriber_node_name, shard_name, count(*) AS n,
          min(action) AS first_action, max(action) AS last_action
   FROM v_catalog.node_subscription_change_phases
   WHERE subscription_change_type='CREATE SUBSCRIPTION'
   GROUP BY 1,2,3 ORDER BY 1;
    subscription_oid    | subscriber_node_name |  shard_name  | n |         first_action         |     last_action
------------------------+----------------------+--------------+---+------------------------------+---------------------
 45035996273705166      | v_eondb_node0002     | segment0002  | 4 | COLLECT SHARD METADATA       | INSTALL SHARD METADATA SMALL
 45035996273705168      | v_eondb_node0003     | segment0003  | 4 | COLLECT SHARD METADATA       | INSTALL SHARD METADATA SMALL
 45035996273705170      | v_eondb_node0002     | segment0001  | 4 | COLLECT SHARD METADATA       | INSTALL SHARD METADATA SMALL
 45035996273705172      | v_eondb_node0003     | segment0002  | 4 | COLLECT SHARD METADATA       | INSTALL SHARD METADATA SMALL
 45035996273705174      | v_eondb_node0002     | replica      | 4 | COLLECT SHARD METADATA       | INSTALL SHARD METADATA SMALL
 45035996273705176      | v_eondb_node0003     | replica      | 4 | COLLECT SHARD METADATA       | INSTALL SHARD METADATA SMALL
```

(`max(action)` sorts lexically, which is why `INSTALL…` comes after `COMMIT`; use `ORDER BY start_time` for the real sequence.)

Other columns: `new_content_size` is **68,195** bytes on all six times four CREATE phases (the official definition is the total size of catalog objects fetched from the source node for the subscription change); `num_objs_affected` is **0** for all creates; `source_node_name` is **`v_eondb_node0001`** on every create row; `retried` is 0, `phase_limit_reached` is false, and `phase_result` is `SUCCESS` throughout.

### 4.3 DROP: four drop subscription rows and three drop object rows

```sql
=> SELECT subscriber_node_name, shard_name, action, subscription_oid,
          round(extract(epoch from (end_time-start_time))*1000,3) AS ms,
          start_time, end_time
   FROM v_catalog.node_subscription_change_phases
   WHERE subscription_change_type='DROP SUBSCRIPTION'
   ORDER BY start_time, subscriber_node_name;
 subscriber_node_name |  shard_name  |      action       | subscription_oid |          ms           |         start_time          |          end_time
----------------------+--------------+-------------------+------------------+-----------------------+-----------------------------+-----------------------------
 v_eondb_node0001     | segment0002  | drop subscription | 45035996273705012 |                 0.017 | 2026-11-09 07:28:09.969146 | 2026-11-09 07:28:09.969163
 v_eondb_node0002     | segment0001  | drop subscription | 45035996273705170 |                 0.040 | 2026-11-09 07:52:09.900962 | 2026-11-09 07:52:09.901002
 v_eondb_node0003     | segment0002  | drop subscription | 45035996273705172 |                 0.019 | 2026-11-09 07:52:09.901032 | 2026-11-09 07:52:09.901051
 v_eondb_node0001     | segment0003  | drop subscription | 45035996273705014 |                 0.016 | 2026-11-09 07:52:09.901066 | 2026-11-09 07:52:09.901082
 v_eondb_node0001     | segment0003  | drop object       |               -1 | 847525929921.176      | 2000-01-01 00:00:00+00      | 2026-11-09 07:52:09.921176
 v_eondb_node0002     | segment0001  | drop object       |               -1 | 847525929919.161      | 2000-01-01 00:00:00+00      | 2026-11-09 07:52:09.919161
 v_eondb_node0003     | segment0002  | drop object       |               -1 | 847525929921.037      | 2000-01-01 00:00:00+00      | 2026-11-09 07:52:09.921037
```

Two points:

1. **`drop subscription` is extremely fast**: all four finish within 0.04 ms because the phase only changes catalog state (`ACTIVE -> REMOVING -> gone`); actual data and depot cleanup are out of scope here.
2. **`drop object` uses the sentinel `start_time` of `2000-01-01 00:00:00+00`**, with `subscription_oid = -1` and `num_objs_affected = 1`. These three rows exist, but their duration must not be computed naively: `end_time - start_time` yields 847,525,929,921 ms, about 26.9 years. Always add `WHERE action <> 'drop object'` before averaging or taking a max.

### 4.4 Reconstructing the timeline: 07:27 to 07:52

Aligning `catalog_subscription_changes` (states) with `node_subscription_change_phases` (phases) on time:

| Time (UTC, 2026-11-09) | Event | Evidence |
|---|---|---|
| 07:27:50.535 (catalog v6) | node1's `segment0002` enters `REMOVING` while `segment0003` records an `ACTIVE -> ACTIVE`; six new subscriptions created as `PENDING` (node2: segment0002, segment0001, replica; node3: segment0003, segment0002, replica) | 8 rows in `catalog_subscription_changes` |
| 07:28:09.931 to 09.945 (v15 to 24) | Six subscriptions each run four phases, 24 rows total; `PENDING -> PASSIVE -> ACTIVE`; node2 becomes primary for `segment0002` and node3 for `segment0003` (`ACTIVE -> ACTIVE` primary handovers) | 24 phase rows plus 12 state rows |
| 07:28:09.969 | Remove node1's `segment0002` (`REMOVING -> ""`, one drop subscription row) | 1 phase row plus 1 state row (v24) |
| 07:52:09.897 to 09.923 (v871 to 873) | Remove three extra subscriptions: node1/`segment0003`, node2/`segment0001`, node3/`segment0002` (`ACTIVE -> REMOVING -> ""`, three drop subscription rows plus three drop object rows) | 6 phase rows plus 6 state rows |

What settles out is the current six `ACTIVE` subscriptions:

```sql
=> SELECT node_name, shard_name, subscription_state, is_primary, is_participating_primary
   FROM v_catalog.node_subscriptions ORDER BY node_name, shard_name;
      node_name      |  shard_name  | subscription_state | is_primary | is_participating_primary
---------------------+--------------+--------------------+------------+--------------------------
 v_eondb_node0001    | replica      | ACTIVE             | t          | t
 v_eondb_node0001    | segment0001  | ACTIVE             | t          | t
 v_eondb_node0002    | replica      | ACTIVE             | f          | t
 v_eondb_node0002    | segment0002  | ACTIVE             | t          | t
 v_eondb_node0003    | replica      | ACTIVE             | f          | t
 v_eondb_node0003    | segment0003  | ACTIVE             | t          | t
```

Each of the three segment shards has one primary subscriber, which is what K-Safe=0 looks like in practice; the `replica` shard has three subscriptions with node1 as primary and node2 and node3 at `is_primary = f`.

---

## 5. Reading the columns: five easy mistakes

### 5.1 `node_name` is the node running the phase, not the node being subscribed

```sql
=> SELECT node_name, count(*) AS n FROM v_catalog.node_subscription_change_phases GROUP BY 1 ORDER BY 1;
      node_name      |  n
---------------------+-----
 v_eondb_node0001    | 29
 v_eondb_node0002    |  1
 v_eondb_node0003    |  1
```

29 rows carry `node_name` node1 (the dbadmin session that initiated the change on node1), while the actual subscriber is in **`subscriber_node_name`** (node2 and node3). Grouping by `node_name` would suggest node1 was subscribed 29 times. The two exceptions, one row each on node2 and node3, are `drop object` rows executed by the node being removed.

Likewise, `source_node_name` names the node catalog metadata was fetched from; all 24 CREATE rows here say `v_eondb_node0001`.

### 5.2 `min_time` and `max_time` are not the phase boundaries

`min_time` and `max_time` are separate columns from `start_time` and `end_time`: all 31 rows have `min_time` different from `start_time`, and 26 rows have `max_time` different from `end_time`. Use `end_time - start_time` for phase duration, and reserve `min_time` and `max_time` for the overall change window.

### 5.3 The phase table has no `catalog_version`; the state table does

`catalog_subscription_changes` carries `catalog_version` (6 to 873 here, 12 distinct values); `node_subscription_change_phases` does not. To correlate the two, use `session_id`, `transaction_id`, `shard_name`, `subscriber_node_name`, and timestamps.

### 5.4 `v_catalog.columns` returns nothing for system tables

```sql
=> SELECT count(*) FROM v_catalog.columns WHERE table_schema='v_catalog';
 0
=> SELECT count(*) FROM v_catalog.columns WHERE table_schema='v_monitor';
 0
```

`v_catalog.columns` covers user schemas only and returns zero rows for system tables. For column names and descriptions, query `system_tables` or run `SELECT * … LIMIT 1` and read the cursor description. This table has 23 columns here: `node_name`, `subscription_change_type`, `session_id`, `transaction_id`, `user_id`, `user_name`, `subscription_oid`, `subscriber_node_oid`, `subscriber_node_name`, `shard_oid`, `shard_name`, `min_time`, `max_time`, `source_node_oid`, `source_node_name`, `num_objs_affected`, `action`, `new_content_size`, `phase_limit_reached`, `start_time`, `end_time`, `retried`, `phase_result`.

### 5.5 The table has no retention window, only event records

All 31 rows are from 2026-11-09 and none has aged out; the time-window rotation described for `query_requests` does not apply. "Only 31 rows" means "only 31 phases ever happened," not "the history was purged."

---

## 6. How to tell it is done, and what to check first when it stalls

### 6.1 Four health checks (all empty or matching here)

```sql
-- 1) Any subscription not ACTIVE? (0 rows here)
SELECT node_name, shard_name, subscription_state, is_primary, is_resubscribing
FROM v_catalog.node_subscriptions
WHERE subscription_state <> 'ACTIVE';

-- 2) Any failed, retried, or limit-hit phase? (0 rows here)
SELECT node_name, subscription_change_type, subscriber_node_name, shard_name,
       action, start_time, end_time, phase_result, retried, phase_limit_reached
FROM v_catalog.node_subscription_change_phases
WHERE phase_result <> 'SUCCESS' OR retried <> 0 OR phase_limit_reached;

-- 3) Active and primary subscribers per shard (4 rows here)
SELECT shard_name,
       sum(CASE WHEN subscription_state='ACTIVE' THEN 1 ELSE 0 END) AS active_subs,
       sum(CASE WHEN is_primary THEN 1 ELSE 0 END) AS primary_subs
FROM v_catalog.node_subscriptions
GROUP BY 1 ORDER BY 1;
```

Measured output:

```sql
  shard_name  | active_subs | primary_subs
--------------+-------------+--------------
 replica      |           3 |            1
 segment0001  |           1 |            1
 segment0002  |           1 |            1
 segment0003  |           1 |            1
```

```sql
-- 4) Any phase active in the last 10 minutes? (0 here)
SELECT count(*) AS phases_last_10min
FROM v_catalog.node_subscription_change_phases
WHERE end_time > now() - interval '10 minutes';
```

And confirm nothing else is running:

```sql
=> SELECT count(*) FROM v_monitor.resharding_events;         -- 0
=> SELECT count(*) FROM v_monitor.rebalance_operations;      -- 0
=> SELECT is_rebalance_running FROM v_catalog.elastic_cluster; -- f
=> SELECT epoch_number, epoch_close_time FROM v_catalog.epochs ORDER BY epoch_number DESC;
 epoch_number |       epoch_close_time
--------------+-------------------------------
          670 | 2026-12-15 10:05:38.078547+00
```

`v_catalog.epochs` holds a single row here (epoch 670), not a full history; do not use it as a time series for "did the epoch move." Use `v_monitor.node_states` to see when nodes restarted.

### 6.2 What to check first when it stalls

1. **Are the nodes alive?** Look at the latest `v_monitor.node_states` row per node. All three nodes here last reached `UP` at 2026-12-15 19:01:15 UTC. If a node is not UP, the subscription cannot progress.
2. **Where is the subscription state stuck?** A `node_subscriptions.subscription_state` that sits at `PENDING` or `PASSIVE` means metadata is not installed or the subscription has not turned ACTIVE; `PENDING` rows with `is_resubscribing = t` come from startup, so check whether the node is READY/UP first.
3. **Which action is the phase stuck on?** Query the latest phase for that `session_id` / `transaction_id`, with `phase_result`, `retried`, and `phase_limit_reached`. There are no failure samples on this host (all SUCCESS), so what a failure looks like is described from the documented column semantics and is **not tested here**.
4. **Is this a reshard rather than a subscription change?** Check `resharding_events` (0 rows) and `rebalance_operations` (0 rows) separately. `rebalance_table_status` has 201 rows here, but earlier testing established that their `start/end` are all NULL and `transferred_percent` cannot be read on its own.
5. **Check the epoch**: `v_catalog.epochs` gives the current epoch and close time; here it is a single row (670).

### 6.3 Criteria for "done"

- `node_subscriptions` has no rows outside `ACTIVE`, and every segment shard has at least one primary subscriber (two for K-Safe=1).
- The latest batch of `node_subscription_change_phases` is all `SUCCESS`, with no `retried` and no `phase_limit_reached`, and no new rows are appearing.
- `resharding_events` shows no ongoing reshard, `rebalance_operations` has no `is_executing` row, and `elastic_cluster.is_rebalance_running = false`.
- The latest `v_monitor.node_states` entry for all three nodes is `UP`.

---

## 7. How this relates to K-Safe=0, restarts, and resharding

- **With K-Safe=0 each segment has one primary subscriber** (one each on segment0001 to segment0003), and all three nodes appear in `v_monitor.critical_nodes`. If a subscription creation or move fails along the way, that shard has no second subscriber to take over, which is why "is every phase SUCCESS and is every subscription ACTIVE" matters more on a K=0 cluster. Official documentation describes K=1 as giving each shard a primary and a secondary subscriber, with the secondary holding catalog metadata so it can fill in; there is no K=1 cluster here, so that part is **not tested**.
- **Node restarts leave no phases**: `v_monitor.node_states` shows five `INITIALIZING -> READY -> UP` cycles and three `SHUTDOWN -> DOWN` events per node, 63 rows in all, while `node_subscription_change_phases` still has 31 rows. The last restart was on 2026-12-15 between 18:41 and 19:01 UTC; the three nodes hit `INITIALIZING` at different times (node1 18:41:04, node3 18:50:19, node2 19:01:14) but all reached `UP` before 19:01:15.
- **Resharding does not live in this table**: `v_monitor.resharding_events` has 0 rows and `rebalance_operations` 0 rows. All 31 rows are **subscription-level** installs and removals, not changes to shard count or hash bounds. `default_shard_count = 3` and `v_catalog.shards` still has four rows (one replica plus three segments with bounds 0 to 1431655738, 1431655739 to 2863311477, and 2863311478 to 4294967295), unchanged since build.
- **`EnableBatchSubscriptions = 1`** is the measured value in `configuration_parameters`. All six subscriptions completing their four phases in one session within 14.618 ms is consistent with batch processing; the setting was not turned off for comparison, so "how much slower without it" is **not tested**.

---

## 8. Common mistakes and anti-patterns

1. **Using `node_name` to find which node was subscribed**: `node_name` is the node executing the phase (29/1/1 here). Use `subscriber_node_name` in the phase table, or `node_name` in `node_subscriptions`, which really is the subscriber.
2. **Treating `min_time` and `max_time` as phase boundaries**: all 31 `min_time` values differ from `start_time` here. Compute duration with `end_time - start_time`.
3. **Running `avg(end_time - start_time)` and letting `drop object` poison it**: the three rows with the 2000-01-01 sentinel contribute 847,525,929,921 ms each and drag the average into the astronomical range. Exclude `action = 'drop object'` first.
4. **Expecting node restarts to create phase rows**: four restarts and 63 `node_states` rows later, the phase table still has 31 rows. Restart state and subscription changes are separate.
5. **Expecting resharding in the phase table**: resharding appears in `v_monitor.resharding_events` (0 rows here); the phase table only records subscription creation and removal.
6. **Querying `v_catalog.columns` for system-table columns**: it returns 0 rows for both `v_catalog` and `v_monitor` here. Use `system_tables` descriptions or `SELECT * … LIMIT 1`.
7. **Assuming 31 SUCCESS rows mean "recently healthy"**: all 31 are from build day, 2026-11-09. Nothing has changed since, so there has been nothing to fail.
8. **Reading the 201 `rebalance_table_status` rows as work in progress**: those rows have NULL start and end timestamps and `is_latest = true`; judge progress from `rebalance_operations.is_executing` and `elastic_cluster.is_rebalance_running`, both false here.

---

## 9. Risks and recommendations

### Safe to do now (read-only, low risk)

- Save the four checks from section 6 as a routine inspection list: non-ACTIVE subscriptions, non-SUCCESS or retried phases, primary subscribers per shard, and recent phase count.
- Before scaling nodes, run them once and record row counts plus the latest `catalog_version` from `catalog_subscription_changes` as a baseline; compare which phases and state transitions appear afterwards.
- Make sure monitoring reads the right table: subscription completion from `node_subscriptions` plus `node_subscription_change_phases`, node health from `node_states`, resharding from `resharding_events`.
- Document two quirks in runbooks: `drop object` rows carry the 2000-01-01 sentinel as `start_time`, and `node_name` is the executing node.

### Requires change (maintenance window or approval; not tested here)

- **Adding or removing nodes, or `REBALANCE_SHARDS`**: this is what generates new phase and state rows, and it is prohibited on this host, so how many phases a real scale-out produces and how long it takes is **not tested here**. Based on official docs and the columns above, the flow is a `PENDING` subscription, a phase group that collects and installs metadata and commits, then `ACTIVE`; removal goes `REMOVING` then gone.
- **Raising K-Safe from 0 to 1**: this adds a second subscriber per shard and changes `node_subscriptions` and `critical_nodes`; changes are prohibited here. Try it on a test cluster first and confirm communal and depot capacity.
- **Large-scale resharding**: `RESHARD_DATABASE` territory, recorded in `resharding_events`, separate from subscription phases; 0 rows here and not tested.
- **Failure and retry behaviour**: this host has no failure samples (`retried = 0`, `phase_limit_reached = false`, everything SUCCESS), so column values and alert thresholds during failures are **not tested**; do not treat the all-SUCCESS state here as a reference for failure handling.

---

## 10. References

- Vertica documentation: `NODE_SUBSCRIPTION_CHANGE_PHASES` (25.1, column definitions and example)  
  https://docs.vertica.com/25.1.x/en/sql-reference/system-tables/v-catalog-schema/node-subscription-change-phases/
- Vertica documentation: `NODE_SUBSCRIPTIONS` (25.3, `is_resubscribing` and `is_participating_primary`)  
  https://docs.vertica.com/25.3.x/en/sql-reference/system-tables/v-catalog-schema/node-subscriptions/
- Vertica documentation: `CATALOG_SUBSCRIPTION_CHANGES` (25.2, states and catalog version)  
  https://docs.vertica.com/25.2.x/en/sql-reference/system-tables/v-catalog-schema/catalog-subscription-changes/
- Vertica documentation: Data integrity and high availability in an Eon Mode database (K-Safety, elastic K-safety, primary and secondary subscribers, 23.3)  
  https://docs.vertica.com/23.3.x/en/architecture/eon-concepts/data-integrity-and-high-availability-an-eon-database
