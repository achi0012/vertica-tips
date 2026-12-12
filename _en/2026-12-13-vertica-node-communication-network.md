---
layout: post_en
title: "Node-to-Node Communication in EON: When Nodes Are Alive but the Cluster Is Waiting"
date: 2026-12-13 05:00:00 +0800
categories: vertica eon operations
tags: [vertica, eon, network, spread, point-to-point, communal, node-states, troubleshooting, 25.4]
description: "An EON cluster has three data paths between nodes: spread for control messages, 5434 for node-to-node data, and a detour through communal storage. Read-only measurements on a local three-node cluster (v25.4.0-0, K-Safe=0, 4 shards): v_monitor.node_states is an event log, not a live snapshot (39 rows, no state column), the 2026-12-08 restart took 38.3 seconds from SHUTDOWN to INITIALIZING with all three SHUTDOWN events inside the same millisecond, and all 30 depot_fetches rows show node0002/0003 pulling from node0001 at 2.4 MB in 3 ms (about 0.8 GB/s) — the local network, not S3."
image: /assets/images/og/vertica-node-communication-network-en.png
faq:
  - q: "All nodes are UP but a query hangs. Which table do I check first?"
    a: "Query the latest row per node in v_monitor.node_states, not the whole table. This three-node cluster holds 39 state events, 13 per node (SHUTDOWN 2, DOWN 2, INITIALIZING 3, READY 3, UP 3). Filtering on node_state = 'DOWN' returns 6 historical rows and makes it look like nodes are down right now. Take row_number() over (partition by node_name order by event_timestamp desc) = 1 and all three come back UP at 2026-12-08 22:31:34 UTC."
  - q: "Why does an EON query wait when every node is alive?"
    a: "Because the plan is spread across nodes by design. EXPLAIN shows 'All Nodes Vector: node0001 (initiator), node0002 (executor), node0003 (executor)' with participating subscriptions replica [<0,1,2>], segment0001 [<0>], segment0002 [<1>], segment0003 [<2>], and two Send/Recv pairs: Net id 1000 resegments partial results across all three nodes and Net id 1001 gathers them back to the initiator. Any slow inter-node link looks exactly like 'all nodes UP, query stuck'."
  - q: "Can v_monitor.depot_fetches be used to measure network latency?"
    a: "Not on this cluster. All 30 rows have NULL in submission_time, wait_time_ms and response_time_ms; only fetch_time_ms carries a value (1 to 3 ms). The useful column is source_node: all 30 fetches name v_eondb_node0001 as the source and write into node0002/0003 depots, with 2,471,634 bytes in 3 ms — roughly 0.8 GB/s, LAN speed rather than S3."
  - q: "What should I watch on a K-Safe=0 cluster?"
    a: "v_monitor.critical_nodes lists all three nodes, because get_design_ksafe() returns 0: no replica exists, so any single node loss removes availability. By contrast v_monitor.node_evictions holds 0 rows here, meaning the cluster has never evicted a node. When critical_nodes equals the node count, 'restart one node and see' is a data-loss risk, not a diagnostic step."
  - q: "Which ports must be open between EON nodes?"
    a: "The 25.4 documentation lists 4803/TCP for spread client connections, 4803 and 4804/UDP between spread daemons, 5433/TCP for clients, and 5434/TCP for intra-cluster communication (client port + 1 by default). From 192.168.100.9 to 10.89.10.11 through 10.89.10.13, all 9 combinations of 4803/5433/5434 accepted TCP connections; the nodes themselves live on the 10.89.10.0/24 podman bridge and are published as 1533/2533/3533 on 192.168.100.9."
---
<!--more-->

---

## 1. The short answer

"All nodes are alive and the cluster still does not work" is the hardest EON failure to diagnose. The reason is simple: **in EON a single query never runs on a single machine.** The plan is distributed across nodes and the results come back to one of them, over three different paths — and all three fail in almost the same way. `select 1` returns instantly while the real query hangs.

This article reads a local three-node EON cluster, separates the three paths, and then gives a "symptom → table → column" order. Four practical findings:

| Question | Measured answer |
|----------|-----------------|
| Is `node_states` a live view? | No, it is an **event log**: 39 rows, 13 per node, and it has no `state` column (querying it raises 42703) |
| How do I see the current state? | Take the newest row per node: all three are `UP`, at `2026-12-08 22:31:34 UTC` |
| How many cross-node paths does a query use? | The All Nodes Vector plus `Send`/`Recv` in the plan: this aggregate used two pairs (Net id 1000 and 1001) |
| Does a depot fetch use the network or S3? | Check `depot_fetches.source_node`: all 30 rows name `node0001`, 2.4 MB in 3 ms ≈ **0.8 GB/s** — LAN, not S3 |

One prerequisite is easy to miss: `get_design_ksafe()` returns **0** here, so `v_monitor.critical_nodes` lists all three nodes as critical. On a cluster like this, "restart a node and see" is not a diagnostic technique; it is a data-loss risk.

![EON's three paths: clients enter through 5433, spread carries control messages and 5434 carries data between nodes, while depot talks to communal storage over S3; numbers are measured on this cluster]({{ '/assets/images/eon-node-paths.svg' | relative_url }}){: loading="lazy" }

---

## 2. Test environment

| Item | Value |
|------|-------|
| Database | `eondb` (EON), 3 nodes, K-Safe = 0 (`get_design_ksafe()` returns 0) |
| Version | `Vertica Analytic Database v25.4.0-0` |
| Shards | 4: `replica` plus `segment0001`–`segment0003` |
| Node addresses | `v_eondb_node0001` 10.89.10.11, `0002` 10.89.10.12, `0003` 10.89.10.13 (`node_address` equals `export_address`) |
| Client entry points | 1533 / 2533 / 3533 on 192.168.100.9 (three ports into the same cluster; connection fallback, not HA) |
| Communal storage | `s3://verticadb/eondb` (`sharing_type = DATA`) |
| Depot | `/data/depot/eondb/v_eondb_node000N_depot`, three copies |
| Data volume | 1,487 containers, 1,099,952,501 rows (504 / 505 / 478 per node) |
| Control group | Enterprise `testdb` (same version, single node, 192.168.100.9) |
| Run time | From 2026-12-13 05:00 Asia/Taipei |

**Read-only throughout.** Only `SELECT` and `EXPLAIN`, plus host-side `ss` and `nc`. No `CREATE`/`DROP`/`ALTER`, no `STOP_NODE`, `START_NODE` or `REBALANCE_SHARDS`, no configuration parameter changed.

About timestamps: `now()` and every `timestamptz` on the EON side are UTC (output carries `+00`). Unless noted, times below are UTC; add 8 hours for Taipei.

---

## 3. Three paths: spread, 5434, communal

There is more than one wire between EON nodes. Combining the documentation with what this cluster shows:

| Path | Purpose | Documented port (25.4) | Observed here |
|------|---------|------------------------|---------------|
| spread | Cluster control: node join/leave, state changes, DDL broadcast | 4803 TCP (client connections), 4803/4804 UDP (daemon to daemon) | TCP 4803 reachable on all three nodes; the three `SHUTDOWN` events landed in the **same millisecond**, which is this path's signature |
| point-to-point | Data movement between nodes: `Send`/`Recv` in a plan, depot-to-depot file access | 5434 TCP (client port + 1) | 5434 reachable on all three nodes; `depot_fetches.source_node` names the peer directly |
| communal storage | Durable layer: fetch a file the depot lacks, push a dirty depot file back | Determined by the S3 endpoint, not a cluster port | `s3://verticadb/eondb`; `depot_fetches.destination_file` is a node-local depot path |

All three fail in similar ways; what differs is the blast radius:

- **spread problems** hit every node at once: state flapping, bursts of `node_states` events, DDL stuck in broadcast.
- **5434 problems** hit one query: it stalls while others are fine and `EXPLAIN` looks perfectly healthy, because the plan is fine and the movement is not.
- **communal problems** show up as a slow first read of a projection and a fast second read (the depot has it now), with `depot_fetches` growing.

That classification is not copied from the docs; the next four sections are where it comes from.

---

## 4. Test 1: `node_states` is an event log, not a live view

The first trap is the column name. The intuitive `where state = 'DOWN'` fails outright on 25.4:

```
=> SELECT node_name, state FROM v_monitor.node_states;
ERROR 2624:  Column "state" does not exist
```

The table has exactly four columns: `event_timestamp`, `node_id`, `node_name`, `node_state`. And it is a **history table**, 13 rows per node:

```
=> SELECT node_name, node_state, count(*) AS events
   FROM v_monitor.node_states GROUP BY 1,2 ORDER BY 1,2;

  node_name        | node_state   | events
-------------------+--------------+--------
 v_eondb_node0001  | DOWN         |      2
 v_eondb_node0001  | INITIALIZING |      3
 v_eondb_node0001  | READY        |      3
 v_eondb_node0001  | SHUTDOWN     |      2
 v_eondb_node0001  | UP           |      3
 ... (node0002 and node0003 follow the same shape; 39 rows total)
```

So "now" has to be derived per node:

```sql
SELECT node_name, node_state, event_timestamp
FROM (
  SELECT node_name, node_state, event_timestamp,
         row_number() OVER (PARTITION BY node_name ORDER BY event_timestamp DESC) AS rn
  FROM v_monitor.node_states
) x
WHERE rn = 1
ORDER BY node_name;
```

```
  node_name        | node_state |        event_timestamp
-------------------+------------+-------------------------------
 v_eondb_node0001  | UP         | 2026-12-08 22:31:34.845158+00
 v_eondb_node0002  | UP         | 2026-12-08 22:31:34.845065+00
 v_eondb_node0003  | UP         | 2026-12-08 22:31:34.845338+00
```

All three are `UP`. Count `DOWN` across the whole table instead and you get **6 rows** — and file a false "nodes are down" report. This is the most common misreading of the view.

---

## 5. Test 2: the timeline of a whole-cluster restart

The value of `node_states` is the timeline it preserves. The most recent restart was 2026-12-08 (06:30 Taipei on 12-09), 15 events across three nodes:

```
  node_name        | node_state   |        event_timestamp
-------------------+--------------+-------------------------------
 v_eondb_node0001  | SHUTDOWN     | 2026-12-08 22:30:55.563458+00
 v_eondb_node0002  | SHUTDOWN     | 2026-12-08 22:30:55.563500+00
 v_eondb_node0003  | SHUTDOWN     | 2026-12-08 22:30:55.563502+00
 v_eondb_node0002  | DOWN         | 2026-12-08 22:30:56.246040+00
 v_eondb_node0001  | DOWN         | 2026-12-08 22:30:56.530329+00
 v_eondb_node0003  | DOWN         | 2026-12-08 22:30:56.543720+00
 v_eondb_node0002  | INITIALIZING | 2026-12-08 22:31:34.810382+00
 v_eondb_node0003  | INITIALIZING | 2026-12-08 22:31:34.821911+00
 v_eondb_node0001  | INITIALIZING | 2026-12-08 22:31:34.837975+00
 v_eondb_node0003  | READY        | 2026-12-08 22:31:34.844514+00
 v_eondb_node0002  | READY        | 2026-12-08 22:31:34.844519+00
 v_eondb_node0001  | READY        | 2026-12-08 22:31:34.844687+00
 v_eondb_node0002  | UP           | 2026-12-08 22:31:34.845065+00
 v_eondb_node0001  | UP           | 2026-12-08 22:31:34.845158+00
 v_eondb_node0003  | UP           | 2026-12-08 22:31:34.845338+00
```

Three numbers worth remembering:

1. **The three SHUTDOWN events are 44 microseconds apart** (.563458 / .563500 / .563502). Only a cluster-level stop command produces that; three independent failures never do.
2. **DOWN to INITIALIZING is a 38.3 second gap** (22:30:56.246 → 22:31:34.810). That is the operating system restarting the service, and nothing in Vertica's monitoring tables records it — which is exactly why "I restarted it and can't find the cause" happens.
3. **READY to UP takes 0.4 milliseconds** (.844519 → .845065). `READY` means the node accepts connections but has not joined cluster broadcast; `UP` means it is actually queryable.

So "the node looks alive" means three different things: `READY` (service up), `UP` (joined the cluster), and "can read data" (subscription `ACTIVE`). Verify them separately.

---

## 6. Test 3: subscriptions, critical nodes, evictions

Once the state table says UP, confirm data ownership. Three tables together:

```
=> SELECT s.shard_name, s.shard_type, ns.node_name, ns.is_primary, ns.subscription_state
   FROM v_catalog.shards s
   JOIN v_catalog.node_subscriptions ns ON ns.shard_name = s.shard_name
   ORDER BY 1,3;

  shard_name  | shard_type |     node_name     | is_primary | subscription_state
--------------+------------+-------------------+------------+--------------------
 replica      | Replica    | v_eondb_node0001  | True       | ACTIVE
 replica      | Replica    | v_eondb_node0002  | False      | ACTIVE
 replica      | Replica    | v_eondb_node0003  | False      | ACTIVE
 segment0001  | Segment    | v_eondb_node0001  | True       | ACTIVE
 segment0002  | Segment    | v_eondb_node0002  | True       | ACTIVE
 segment0003  | Segment    | v_eondb_node0003  | True       | ACTIVE
```

Six rows, all `ACTIVE`, `is_resubscribing` all `False`. That combination means **no resharding in flight and no node catching up on subscriptions**. If `is_resubscribing` were `True`, queries would be slow even with all three nodes `UP`, because data is physically moving between nodes.

Next, who cannot die:

```
=> SELECT * FROM v_monitor.critical_nodes;
       node_id       |     node_name
---------------------+-------------------
 45035996273704992   | v_eondb_node0001
 45035996273705162   | v_eondb_node0003
 45035996273705158   | v_eondb_node0002
```

Three rows, equal to the node count, because `get_design_ksafe()` returns 0 — no replicas, so any node can take availability away. That directly changes troubleshooting strategy: on a K=0 cluster every "just restart it" step has to be preceded by "where is the only copy of the data".

Then evictions:

```
=> SELECT * FROM v_monitor.node_evictions;
(0 rows)
```

`node_evictions` records the cluster kicking a node out; zero rows since the database was created. So the earlier `SHUTDOWN`/`DOWN` events were **clean stops** (SHUTDOWN → DOWN → restart), not nodes lost and evicted. The follow-up differs completely: a clean stop can be restarted on plan, while an evicted node needs its subscriptions verified after it returns.

---

## 7. Test 4: which path does a depot fetch take?

`v_monitor.depot_fetches` is the most misused table here. What it actually records:

```
=> SELECT node_name, count(*) AS fetches, min(fetch_time_ms) AS min_ms,
          max(fetch_time_ms) AS max_ms,
          sum(CASE WHEN submission_time IS NULL THEN 1 ELSE 0 END) AS null_submit,
          sum(CASE WHEN wait_time_ms   IS NULL THEN 1 ELSE 0 END) AS null_wait
   FROM v_monitor.depot_fetches GROUP BY 1 ORDER BY 1;

     node_name     | fetches | min_ms | max_ms | null_submit | null_wait
-------------------+---------+--------+--------+-------------+-----------
 v_eondb_node0002  |      15 |      0 |      3 |          15 |        15
 v_eondb_node0003  |      15 |      0 |      3 |          15 |        15
```

30 rows, all on node0002 and node0003, with `submission_time` and `wait_time_ms` **NULL in 30 of 30** — so measuring wait time from this table is impossible here. What is usable is `source_node`:

```
=> SELECT node_name, source_node, file_size_bytes, fetch_time_ms, reason
   FROM v_monitor.depot_fetches ORDER BY fetch_time_ms DESC LIMIT 3;

     node_name     |    source_node    | file_size_bytes | fetch_time_ms | reason
-------------------+-------------------+-----------------+---------------+--------
 v_eondb_node0002  | v_eondb_node0001  |         2471634 |             3 |
 v_eondb_node0002  | v_eondb_node0001  |          311364 |             3 |
 v_eondb_node0003  | v_eondb_node0001  |         2471634 |             2 |
```

All three name `v_eondb_node0001` as the source, and `destination_file` is the local depot path on node0002/0003. In other words: **these two nodes pulled files from node0001's depot, not from S3.**

The arithmetic backs it up: 2,471,634 bytes in 3 ms ≈ 0.82 GB/s (the same file on node0003 takes 2 ms, ≈1.24 GB/s). S3 does not deliver that; the 10.89.10.0/24 bridge does. (`fetch_time_ms` is integer milliseconds — use it to judge order of magnitude, not to compute an SLA.)

One timing detail matters: all 30 fetches happened on 2026-11-09, the day the database was created and first loaded (earliest 07:31, latest 13:50), and none since. The data is small relative to the depot, so everything hits the local cache. **This cluster cannot reproduce "depot miss slows a query",** and this article will not pretend it measured that.

---

## 8. Test 5: where a query crosses the network

Everything so far is the cluster describing itself. This section is how a query actually runs, on a 5-million-row table:

```
=> EXPLAIN SELECT count(*) AS n, sum(net_dollar_amount) AS revenue
   FROM online_sales.online_sales_fact;

 Access Path:
 +-GROUPBY HASH (SORT OUTPUT) ... (PATH ID: 2)
 |  Execute on: All Nodes
 | +---> STORAGE ACCESS for online_sales_fact [Cost: 3K, Rows: 5M] (PATH ID: 3)
 | |      Projection: default_namespace.online_sales.online_sales_fact_super
 | |      Execute on: All Nodes

 All Nodes Vector:
   node[0]=v_eondb_node0001 (initiator) Up
   node[1]=v_eondb_node0002 (executor)  Up
   node[2]=v_eondb_node0003 (executor)  Up

 Participating subscriptions:
   replica: [<0, 1, 2>]
   segment0001: [<0>]
   segment0002: [<1>]
   segment0003: [<2>]
```

Two `Send`/`Recv` pairs appear in the plan, and that is the point:

- **Net id 1000**: `Send to: node0001, node0002, node0003` with `Resegment` — each node distributes its partial results by group key to all nodes.
- **Net id 1001**: `Send to: node0001` — each node ships its final result back to the initiator.

Running it:

```
=> SELECT count(*) AS n, sum(net_dollar_amount) AS revenue FROM online_sales.online_sales_fact;
    n     |    revenue
----------+----------------
 5000000  | 1408490351.0

(v_monitor.query_requests) node_name = v_eondb_node0001, request_duration_ms = 34, success = True
```

Five million rows in 34 ms. The same table grouped by `sale_date_key / 10000` (1,461 groups) takes **400 ms** — the difference is resegment and sort cost.

All three nodes really participated. `v_monitor.execution_engine_profiles` for the same statement:

```
     node_name     | counters
-------------------+----------
 v_eondb_node0001  |     3291
 v_eondb_node0002  |     3298
 v_eondb_node0003  |     3298
```

(`counters` is the number of profile rows for that statement on each node.) To be honest about the limits: these counters are mostly memory (`reserved rid memory` peaks at 25,165,824 bytes), and `bytes sent`/`bytes received` are 0 for this statement, so **per-hop network byte counts are not available here**. What is established is "all three nodes ran it", not "this hop was slow".

That is precisely why "nodes UP, query stuck" is hard: `node_states` only reflects cluster membership, and a query blocked in `Send`/`Recv` leaves membership perfectly healthy.

---

## 9. Network layer: ports and addresses

The database says it is fine, so go one layer down. The nodes run on a podman `10.89.10.0/24` bridge (host side `10.89.10.1`) and are published through 192.168.100.9.

What the host listens on:

```
$ ss -ltnp | grep -E "4803|5433|5434|1533|2533|3533"
LISTEN 0 128    0.0.0.0:5433   0.0.0.0:*
LISTEN 0 256    0.0.0.0:5434   0.0.0.0:*
LISTEN 0 4096   0.0.0.0:1533   0.0.0.0:*
LISTEN 0 4096   0.0.0.0:2533   0.0.0.0:*
LISTEN 0 4096   0.0.0.0:3533   0.0.0.0:*
LISTEN 0 25  192.168.100.9:4803 0.0.0.0:*
```

`5433`/`5434`/`4803` belong to Enterprise `testdb`, which runs directly on the host bound to 192.168.100.9; `1533`/`2533`/`3533` are the EON entry points. **Note that EON's spread 4803 does not appear on the host** — it lives inside the containers, on the bridge.

Probing the three ports on all three nodes from the host:

```
$ for h in 10.89.10.11 10.89.10.12 10.89.10.13; do
    for p in 4803 5433 5434; do nc -z -w2 $h $p && echo "$h:$p open"; done
  done
10.89.10.11:4803 open   10.89.10.11:5433 open   10.89.10.11:5434 open
10.89.10.12:4803 open   10.89.10.12:5433 open   10.89.10.12:5434 open
10.89.10.13:4803 open   10.89.10.13:5433 open   10.89.10.13:5434 open
```

All nine combinations answered. This round tested TCP only: spread's daemon-to-daemon traffic is UDP 4803/4804, which `nc -z` does not verify — use the documented `nc -l 4804` two-ended test for that.

Two address columns also matter:

```
=> SELECT node_name, node_address, export_address FROM v_catalog.nodes;

  node_name        | node_address | export_address
-------------------+--------------+----------------
 v_eondb_node0001  | 10.89.10.11  | 10.89.10.11
 v_eondb_node0002  | 10.89.10.12  | 10.89.10.12
 v_eondb_node0003  | 10.89.10.13  | 10.89.10.13
```

**Nodes only know their bridge addresses**, not 192.168.100.9. A client config pointing at `export_address` will never connect from outside; conversely, if 5434 is blocked between nodes, a client-side test of 1533 is always green — different path. That is the classic "connects fine, cannot query" setup.

Which node my session landed on is visible too:

```
=> SELECT node_name, client_hostname, client_type FROM v_monitor.sessions;

     node_name     |   client_hostname   |   client_type
-------------------+---------------------+----------------
 v_eondb_node0001  | 192.168.100.9:58552 | vertica-python
```

Coming in through 1533 put me on node0001. A different entry port can land elsewhere — which is why "the same SQL is sometimes fast and sometimes slow": a different initiator means different distances across nodes.

---

## 10. Symptom → table → column

The order above, turned into a list you can run:

| Symptom | Check first | Look at | Baseline here |
|---------|-------------|---------|---------------|
| Unsure whether nodes are really UP | `v_monitor.node_states` (latest row per node) | `node_state`, `event_timestamp` | 3 rows, all `UP`, 2026-12-08 22:31:34 UTC |
| A node seems stuck restarting | Same | Whether it sits in `READY` without reaching `UP` | READY→UP is 0.4 ms; anything longer is abnormal |
| Slow query, all nodes UP | `EXPLAIN`, All Nodes Vector | initiator / executor list | node0001 initiator, the rest executors |
| Cross-node movement stalls | `v_monitor.execution_engine_profiles` | Whether all three nodes have profiles | 3,291 / 3,298 / 3,298 |
| Suspect the depot keeps going back to S3 | `v_monitor.depot_fetches` | `source_node`, `fetch_time_ms` | 30 rows, source always node0001, 1–3 ms |
| Suspect unfinished resharding | `v_catalog.node_subscriptions` | `is_resubscribing`, `subscription_state` | 6 rows, all `ACTIVE`, `False` |
| How many nodes can still be lost | `v_monitor.critical_nodes` + `get_design_ksafe()` | Row count | 3 rows, K=0 |
| Was a node evicted? | `v_monitor.node_evictions` | Any rows | 0 rows (all clean stops) |
| Cannot connect at all | `v_catalog.nodes` address columns + `nc` | `node_address` vs client config | 10.89.10.x vs 192.168.100.9 |

The ordering principle: **confirm membership (`node_states`) → confirm data ownership (`subscriptions`) → confirm the plan crosses nodes (`EXPLAIN`) → only then look at ports and addresses.** Doing it backwards (ping first, restart first) usually burns time on the layer that was never broken.

---

## 11. Common mistakes and anti-patterns

**1. Treating `node_states` as a live view**

```
ERROR 2624: Column "state" does not exist
```

Even with the right column, `where node_state = 'DOWN'` returns 6 historical rows. The table has no notion of "current"; always take the newest row per node with `row_number()`.

**2. Reading "node UP" as "cluster healthy"**

All three nodes are UP here, and `critical_nodes` is also three rows with K=0. UP means membership is fine — not that a replica exists, not that the depot is warm, not that queries can run.

**3. Using `ping` to judge inter-node communication**

ICMP working says nothing about 5434. The three paths are different ports and directions; `ping` only tests IP reachability. Test 4803/5433/5434, and test them **node to node**, not from the client.

**4. Computing latency from `depot_fetches.wait_time_ms`**

All 30 rows are NULL here. Other versions or configurations may populate it, but on this cluster it holds nothing — copying a blog post gets you an empty table and a false "no latency" conclusion.

**5. Restarting first**

On a K=0 cluster a restart is not elimination, it is taking the only copy of the data offline. The 38.3-second window here was total unavailability; in production that window is a change event, not a diagnostic step.

---

## 12. Risks and recommendations

**Safe now (read-only, low risk)**

- Turn "latest state per node" into a fixed query in routine checks instead of writing it each time.
- Monitor `node_subscriptions.is_resubscribing`: `True` means data is moving and slow queries are expected.
- Monitor the `critical_nodes` count: when it equals the node count, every maintenance action carries data-loss exposure.
- Keep a baseline of the host-side `ss -ltnp` and `nc` output (the nine open ports above) so a failure can be diffed immediately.

**Requires change (window and approval)**

- Move spread onto a dedicated control network (`install_vertica --control-network`): an install-time parameter; changing it later means rebuilding.
- Raise K-Safe: needs enough nodes and space, and changes resharding behaviour.
- Enlarge the depot or change pin policies: this squeezes DATA/TEMP, so compute disk headroom first.

**Explicitly not tested**: this cluster cannot be made to show "node UP but 5434 blocked" (that needs firewall changes or stopping a service, both outside read-only scope), so the "one query stalls, others are fine" description is inferred from plan shape and the division of labour between the three paths, not reproduced. Likewise, spread's UDP 4803/4804 was not tested — only TCP.

---

## 13. References

- Vertica 25.4 Documentation — Reserved ports: <https://docs.rocketsoftware.com/r/vertica_25.4/en-us/ensure-ports-are-available.html>
- Vertica 25.4 Documentation — Configure the network (`--control-network`, point-to-point): <https://docs.rocketsoftware.com/bundle/vertica_25.4/page/setup/set-up-on-premises/before-you-install/configure-network/index.html>
- Vertica 25.4 Documentation — Large cluster and Spread's 120-node limit: <https://docs.rocketsoftware.com/r/vertica_25.4/en-us/admin/managing-db/managing-nodes/large-cluster/index.html>
