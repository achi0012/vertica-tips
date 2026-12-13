---
layout: post_en
title: "Inside the EON Depot: 1,947 Cached Files and 978 Evictions"
date: 2026-12-14 05:00:00 +0800
categories: vertica eon performance
tags: [vertica, eon, depot, eviction, pin-policy, maxdepotsizepercent, cache, 25.4]
description: "The depot is the local cache layer on an EON node; its size and eviction policy decide whether a query has to go back to communal storage. Read-only measurements on the local three-node cluster (v25.4.0-0, K-Safe=0, 4 shards): each node has a 527.48 GiB ceiling (60%) and uses 3.74 GiB, which is 0.709%. The 1,947 depot files are a complete copy of all 1,409 ROS containers. All 978 evictions carry reason DROP OBJECT, and 174 of the 60.50 GiB moved out had never been read; none of this was capacity pressure."
image: /assets/images/og/vertica-eon-depot-eviction-hit-rate-en.png
faq:
  - q: "How should I compute the EON depot hit rate?"
    a: "From the per-node HTTPS service at /v1/metrics: vertica_depot_lookup_hits_total divided by vertica_depot_lookup_requests_total. Measured here: node0002 410/410, node0001 520/520, node0003 0/0 (no queries landed on it), i.e. 100%. These counters are since node start and this cluster restarted at 2026-12-12 22:25, so read them next to fetch requests (0). Computing the rate from v_monitor.depot_files.number_of_accesses is wrong: it only counts reads of files currently in the depot and restarts from zero."
  - q: "The depot is only 0.709% full, so why were there 978 evictions?"
    a: "Because none of them were caused by capacity. All 978 rows carry reason DROP OBJECT, spread from 2026-11-09 07:31 to 12-12 22:25, and together they moved out 60.50 GiB, 5.4x the 11.22 GiB the depot holds today. The largest single file was 14,876,718,208 bytes (13.86 GiB) on 11-09 15:51, one row per node, all with number_hits = 0: a test table was dropped and its cache files went with it."
  - q: "Can I use number_of_accesses in v_monitor.depot_files as a read counter?"
    a: "Yes, but only as reads of that particular depot file since node start. After the depot was refilled at 12-12 22:25 all 1,947 files read 0; after I ran two queries (count(*) and sum(sales_dollar_amount)) the 54 file rows for online_sales_fact_super went from 0 to 63 accesses while each node's lookup counter rose by 21. For a cluster-wide hit rate it misses fetches and direct communal reads."
  - q: "Where does the 527.48 GiB depot ceiling come from, and can I raise it to 80%?"
    a: "storage_locations shows max_size = 566,381,859,840 bytes (527.48 GiB) with disk_percent = 60% for all three DEPOT paths, the default set when the location was created. The global cap is the parameter MaxDepotSizePercent = 80, alongside UseDepotForReads = 1, UseDepotForWrites = 1 and DepotOperationsForQuery = ALL. Resizing takes the Eon meta-function ALTER_LOCATION_SIZE('depot','','75%'), and the docs warn that shrinking increases evictions and communal reads. Nothing was changed here."
  - q: "depot_fetches only has 30 rows, so this cluster never misses?"
    a: "Not a safe reading. All 30 rows are from 2026-11-09 (build and first load), destination node0002/0003, source_node always node0001, file sizes 33 bytes to 2,471,634 bytes, fetch_time_ms 0 to 3. Since then the depot covers every container (all 1,409 oids present), so fetch requests stayed at 0 after the 12-12 restart. There is no miss because 11.99 GB of data is far below a 527.48 GiB ceiling, not because the cache policy is clever."
---
<!--more-->

---

## 1. The short version

Everyone knows the EON depot is a local cache. What most people get wrong is how big it is, when it empties, and how to compute a hit rate. This article cross-checks six monitoring tables and the per-node `/v1/metrics` endpoint on a three-node EON cluster.

| Question | Measured answer (2026-12-14) |
|----------|------------------------------|
| How big is the depot? | Ceiling **527.48 GiB** per node (`disk_percent` 60%); actual **3.74 GiB, 0.709%** |
| What is in it? | **1,947 files, 11.22 GiB**: a complete copy of **1,409 ROS containers** |
| Does it miss? | No. Every container has a depot file; `fetch requests` stayed at **0** after the restart |
| Were the 978 evictions capacity pressure? | **No.** Every row is `DROP OBJECT`, 60.50 GiB in total |
| How do you compute the hit rate? | `lookup_hits_total / lookup_requests_total`: **410/410, 520/520, 0/0**, i.e. 100% |

The counter-intuitive part is rows three and four together: **the depot is 0.709% full yet recorded 978 evictions totalling 60.50 GiB.** Both numbers are correct because they describe different things. `current_usage_bytes` is what is here now; `depot_evictions` is what was moved out over time. Sum the second one and treat it as "the depot is too small" and you will resize a cache that has 44x headroom, creating the pressure you were trying to fix.

![The three EON layers: node ROS, depot cache, communal S3, with the file count, usage and eviction reasons measured here]({{ '/assets/images/eon-depot-layers.svg' | relative_url }}){: loading="lazy" }

---

## 2. Test environment

| Item | Value |
|------|-------|
| Database | `eondb` (Eon), 3 nodes, K-Safe = 0 |
| Version | `Vertica Analytic Database v25.4.0-0` |
| Shards | 4: `replica`, `segment0001`–`segment0003` |
| Nodes | `v_eondb_node0001`–`0003` at 10.89.10.11–13, all `UP` |
| Communal storage | `s3://verticadb/eondb` (`storage_locations.location_usage = DATA`) |
| Depot paths | `/data/depot/eondb/v_eondb_node000N_depot`, label `auto-data-depot` |
| Data volume | 1,419 container rows (1,409 distinct `storage_oid`), 434 projections |
| Node restart | 2026-12-12 22:25:50 UTC (1,924 files with `source = DEPOT FILL AT STARTUP`) |
| Measured | 2026-12-14 from 05:00 Asia/Taipei = 2026-12-13 21:0x UTC |

**Read-only throughout.** Only `SELECT`, `EXPLAIN`, and a scrape of `/v1/metrics` on port 8443 of each node. No `CREATE`/`DROP`/`ALTER`, no `ALTER_LOCATION_SIZE`, no configuration change, no pin policy.

All timestamps are UTC (output carries `+00`); add 8 hours for Taipei. Every GiB below is 1,073,741,824 bytes.

---

## 3. Where the depot sits

First, how many depots there are and where:

```
=> SELECT node_name, location_label, location_usage, max_size, disk_percent
   FROM storage_locations WHERE location_usage = 'DEPOT' ORDER BY node_name;
```

```
     node_name     |  location_label  | location_usage |   max_size    | disk_percent
-------------------+------------------+----------------+---------------+--------------
 v_eondb_node0001  | auto-data-depot  | DEPOT          | 566381859840  | 60%
 v_eondb_node0002  | auto-data-depot  | DEPOT          | 566381859840  | 60%
 v_eondb_node0003  | auto-data-depot  | DEPOT          | 566381859840  | 60%
```

Three rows, one per node (a node can only have a single `DEPOT` location), each with `max_size` = 566,381,859,840 bytes = **527.48 GiB**.

Three different "sizes" get confused constantly:

| Name | Source | Here | Meaning |
|------|--------|------|---------|
| `storage_locations.max_size` | `LIMIT` at location creation, default 60% | 527.48 GiB | What this depot **may** occupy |
| `MaxDepotSizePercent` | Cluster parameter, default 80 | 80 | Ceiling no depot may exceed (so 60% is not clamped) |
| `v_monitor.disk_storage` | Filesystem level | used 696,837 MB / free 203,402 MB / 22% | **Not** depot usage; identical on all three nodes |

That last row is the trap: on this machine all nine paths (`CATALOG`, `DATA,TEMP`, `DEPOT`, times three nodes) return the same used/free pair. It describes the mount point, not the depot. For depot usage, read `v_monitor.depot_sizes`.

One parameter name also needs correcting. Blog posts tell you to tune `DiskSizePercent`; on 25.4 that fails immediately:

```
=> SELECT get_config_parameter('DiskSizePercent');
ERROR 5202:  Unknown configuration parameter
```

The 25.4 parameters that matter (from `configuration_parameters`):

```
        parameter_name         | current_value | default_value
-------------------------------+---------------+---------------
 BackgroundDepotWarming        | 1             | 1
 DepotOperationsForQuery       | ALL           | ALL
 EnableDepotWarmingFromPeers   | 0             | 0
 MaxDepotSizePercent           | 80            | 80
 PreFetchPinnedObjectsToDepotAtStartup | 0     | 0
 UseDepotForReads              | 1             | 1
 UseDepotForWrites             | 1             | 1
```

`DepotOperationsForQuery = ALL` means reads and writes may both use the depot. `BackgroundDepotWarming = 1` warms the cache in the background after a restart, but `EnableDepotWarmingFromPeers = 0` means it will not borrow from peers. The 1,924 files tagged `DEPOT FILL AT STARTUP` are the result of that mechanism.

---

## 4. Test 1: how much each node uses

```
=> SELECT node_name, location_label, max_size_bytes, current_usage_bytes,
          round(current_usage_bytes * 100.0 / max_size_bytes, 3) AS pct
   FROM v_monitor.depot_sizes ORDER BY node_name;
```

```
     node_name     |  location_label  | max_size_bytes | current_usage_bytes |  pct
-------------------+------------------+----------------+---------------------+-------
 v_eondb_node0001  | auto-data-depot  |   566381859840 |          4017431556 | 0.709
 v_eondb_node0002  | auto-data-depot  |   566381859840 |          4015340911 | 0.709
 v_eondb_node0003  | auto-data-depot  |   566381859840 |          4015060015 | 0.709
```

That is 4,017,431,556 / 4,015,340,911 / 4,015,060,015 bytes, all **3.74 GiB**, within 2.4 MB (0.06%) of each other. The symmetry is structural: the `replica` shard exists on all three nodes and segmentation gives each node exactly one third of the data. Which gives `depot_sizes` its most useful reading: **if the three nodes diverge, segmentation is skewed or a shard subscription is off.**

Metrics agree:

```
vertica_depot_size_bytes{node_name="v_eondb_node0001",...} 4017431556
vertica_depot_max_size_bytes{node_name="v_eondb_node0001",...} 566381859840
vertica_depot_usage_percent{node_name="v_eondb_node0001",...} 0.7093150118075646
```

(`node0002` reports 0.7089458889333626 and `node0003` 0.7088962941246448 — differences in used bytes, not ceilings.)

**This depot is 99.3% empty.** A 527.48 GiB ceiling against 11.99 GiB of data is 44x headroom. Everything the eviction counters show has to be read against that.

---

## 5. Test 2: what the 1,947 files are

`v_monitor.depot_files` is the per-file ledger:

```
=> SELECT storage_type, is_pinned, is_anti_pinned, count(*) AS files,
          sum(file_size_bytes) AS bytes, sum(number_of_accesses) AS accesses
   FROM v_monitor.depot_files GROUP BY 1,2,3 ORDER BY 4 DESC;
```

```
 storage_type | is_pinned | is_anti_pinned | files |    bytes    | accesses
--------------+-----------+----------------+-------+-------------+----------
 ROS_BUNDLE   | False     | False          |  1938 | 12047831828 |        0
 DFS          | False     | False          |     9 |         654 |        0
```

1,947 files, **12,048,431,828 bytes (11.22 GiB)**, split 636 / 650 / 661 per node:

```
     node_name     | files |   bytes
-------------------+-------+------------
 v_eondb_node0001  |   636 | 4017431556
 v_eondb_node0002  |   650 | 4015340911
 v_eondb_node0003  |   661 | 4015060015
```

Different file counts but nearly identical bytes, because small containers get bundled together while large ones get a bundle of their own. The size distribution is heavily skewed:

| File size | Files | Note |
|-----------|-------|------|
| < 17.6 MB | 1,902 | 97.7% of files, roughly a third of the bytes |
| 22.5–36.8 MB | 12 | |
| 43.1–43.3 MB | 3 | |
| 75.6–78.2 MB | 3 | |
| 110–565 MB | 27 | largest single file 565,309,281 bytes (539 MiB) |

**1,947 files is not 1,947 containers.** Deduplicate on `storage_oid`:

```
=> SELECT count(*) AS rows_, count(DISTINCT storage_oid) AS oids FROM v_monitor.depot_files;
 rows_ | oids
-------+------
  1947 | 1410
```

1,410 distinct `storage_oid` values, **1,409 of which exist in `storage_containers`** (the left join leaves 9 unmatched, all the 654 bytes of DFS files). `storage_containers` itself is 1,419 rows over 1,409 distinct oids — five oids appear twice because of the `replica` shard.

In other words: **every ROS container in the cluster has a copy in the depot.** That, and not luck, is why nothing misses later.

Who occupies the space:

```
      projection_name        | schema_name | files | depot_bytes
-----------------------------+-------------+-------+-------------
 partition_columns_super     | mtk         |    36 |  8906442218
 vsmart_test_super           | public      |    12 |   382764868
 GCIS_Companyinfo_CmpB_super | ADA         |    18 |   342564203
 projection_usage_super      | mtk         |    36 |   252059286
 judicial_202604_super       | public      |     6 |   233427019
```

One table, `mtk.partition_columns`, takes **8.30 GiB, 73.9% of the depot** (1.008 billion rows in 3 ROS). That is the realistic shape of the "is the depot big enough" question: one large table can eat a node's cache, and hundreds of small tables share what is left.

`is_pinned` is `False` everywhere and `v_monitor.depot_pin_policies` returns 0 rows — no pin or anti-pin policy is in use. Eviction is pure capacity plus object lifetime.

---

## 6. Test 3: what the 978 evictions actually were

Totals and reasons first:

```
=> SELECT reason, count(*) AS n, sum(file_size_bytes) AS bytes, sum(number_hits) AS hits
   FROM v_monitor.depot_evictions GROUP BY 1 ORDER BY 2 DESC;
```

```
    reason    |  n  |    bytes    | hits
--------------+-----+-------------+------
 DROP OBJECT  | 978 | 64963631143 |  804
```

**Exactly one reason: `DROP OBJECT`.** 978 rows, 64,963,631,143 bytes (**60.50 GiB**), which is **5.4x** what the depot holds now (11.22 GiB). Read only the byte total and you conclude the depot is thrashing. In fact every row is a cache file removed because the object it belonged to was dropped.

Distribution:

```
     node_name     |  n  |   bytes
-------------------+-----+------------
 v_eondb_node0001  | 329 | 21463164679
 v_eondb_node0002  | 344 | 21812217543
 v_eondb_node0003  | 305 | 21688248921
```

```
 days | avg_per_day | min_per_day | max_per_day
------+-------------+-------------+-------------
   17 |        57.5 |          32 |         226
```

Seventeen days with records, never fewer than 32 a day, and almost always a multiple of 32: **nine days at exactly 32, four at 64**, the rest 41 / 74 / 93 / 226. A flat multiple-of-32 cadence is not how capacity pressure looks — pressure arrives in bursts. It looks like scheduled test cycles: create, load, drop. The busiest day, 11-09 with 226, is the day the database was built and bulk loaded.

Sizes and hits:

| Metric | Measured |
|--------|----------|
| Smallest evicted file | 34 bytes |
| Largest evicted file | 14,876,718,208 bytes (13.86 GiB) |
| Average | 66,424,981 bytes (63 MiB) |
| Under 1 MB | 808 (82.6%) |
| Never read (`number_hits = 0`) | 174 |
| Read at least once | 804, and `max(number_hits) = 1` |

Two details worth keeping:

1. **The 13.86 GiB file.** On 11-09 at 14:53 each node uploaded a ~14.8 GB container; at 15:51 all three evicted with `number_hits = 0`. That is a full lifecycle of load → upload to communal → drop before anyone queries it, and it shows uploads and evictions come in pairs rather than the depot growing by itself.
2. **`number_hits` never exceeds 1.** All 804 "read" files were read once. It is a different counter from `depot_files.number_of_accesses` (one is frozen at removal, the other is a live total) — do not reconcile the two.

One more column matters: `source_node` does not exist on this table, but `session_id`, `user_name` and `statement_id` do. Here `user_name` takes only two values, `dbadmin` (733 rows) and `NULL` (245), and `statement_id` only `-1` (490) and `1` (488) — no trace of ad-hoc user sessions. That points at scripted DDL and load routines, not at queries pushing data out.

---

## 7. Test 4: uploads versus fetches

**Uploads** (depot → communal, the write path):

```
=> SELECT status, count(*) AS n, sum(file_size_bytes) AS bytes
   FROM v_monitor.depot_uploads GROUP BY 1;
   status   |  n  |    bytes
------------+-----+-------------
 COMPLETED  | 2895 | 77005888501
```

2,895 uploads, all successful, **71.72 GiB** total, split 965 / 979 / 951 across nodes. But **the last seven days produced only 153 uploads and 222,681 bytes (217 KiB)**:

```
     d      | n  | bytes
------------+----+-------
 2026-12-06 |  2 |  2623
 2026-12-07 | 20 | 31393
 2026-12-08 | 22 | 34021
 2026-12-09 | 22 | 28795
 2026-12-10 | 19 | 24886
 2026-12-11 | 22 | 28807
 2026-12-12 | 27 | 47236
 2026-12-13 | 19 | 24920
```

19 to 27 small files a day, 20 to 47 KB. That is steady state. Almost all of the 71.72 GiB comes from the first days of 11-09, so treating it as a monthly S3 traffic number overestimates by more than 10x.

**Fetches** (communal or peer → depot, the read path) number 30:

```
     node_name     |    source_node    | n  | min_ms | max_ms | min_b |  max_b
-------------------+-------------------+----+--------+--------+-------+---------
 v_eondb_node0002  | v_eondb_node0001  | 15 |      0 |      3 |    33 | 2471634
 v_eondb_node0003  | v_eondb_node0001  | 15 |      0 |      3 |    33 | 2471634
```

All on 2026-11-09 (three batches at 07:31, 10:53 and 13:48), `is_successful` true on all 30, `source_node` always `node0001` — these were **peer fetches, not S3 reads**. Nothing since, including the 1.008-billion-row scan I ran for this article.

`submission_time`, `wait_time_ms` and `response_time_ms` are NULL for all 30 rows here; only `fetch_time_ms` has values (0–3 ms). So this table answers "did it miss and where did it get it from", not "how many seconds did the miss cost".

---

## 8. Test 5: computing a hit rate that means something

This is the important section, because the same cluster yields three different answers depending on how you compute.

### Method A: `number_of_accesses` (misleading)

```
 files | accesses
-------+----------
  1947 |        0
```

All 1,947 files at zero. Concluding "the depot is never used" would be wrong: the node restarted and refilled at 12-12 22:25 and nothing had read data since. So I ran two queries:

```
=> SELECT count(*) FROM online_sales.online_sales_fact;                    -- 5,000,000 rows, 12 ms
=> SELECT sum(sales_dollar_amount) FROM online_sales.online_sales_fact;    -- 75 ms
```

and checked the same rows again:

```
 files | accesses
-------+----------
    54 |       63
```

54 file rows went from 0 to **63** accesses. The column works, but it means "reads of this depot file since node start". It is not a hit rate, and comparing it across a restart is meaningless.

### Method B: `depot_fetches` (a miss count, with no denominator)

30 rows, all from 11-09, zero since the restart. It proves there are no misses. It cannot produce a ratio because it has no total-read count.

### Method C: `/v1/metrics` (the only one that gives a ratio)

Each node's HTTPS service on 8443 exposes two counters:

```
$ curl -sk -u dbadmin:*** https://10.89.10.12:8443/v1/metrics | grep lookup
vertica_depot_lookup_hits_total{node_name="v_eondb_node0002",...} 410
vertica_depot_lookup_requests_total{node_name="v_eondb_node0002",...} 410
```

| Node | lookups hit | lookups requested | Ratio |
|------|-------------|-------------------|-------|
| node0001 | 520 | 520 | 100% |
| node0002 | 410 | 410 | 100% |
| node0003 | 0 | 0 | no queries |

Re-running those two queries moved both counters by **+21 on every node** (node0001 520→541, node0002 410→431, node0003 0→21) while `fetches_requests_total` stayed 0. So each query generates 21 lookups per node, all hits.

The caveat has to be stated: these counters are since node start (here 12-12 22:25) and reset on restart, while tables like `depot_evictions` keep much longer history (back to 11-09 here). Put both on one slide and you get the "978 evictions at a 100% hit rate" contradiction — it is only a difference in observation windows.

For a dashboard, take `rate()` and use `lookup_requests_total` as the denominator, not a file count:

```promql
sum by (node_name) (rate(vertica_depot_lookup_hits_total[5m]))
  /
sum by (node_name) (rate(vertica_depot_lookup_requests_total[5m]))
```

With zero requests the division yields NaN, not 0 — node0003 here. The panel should show No data, not 0%.

---

## 9. Cost analysis: how fast is a hit

Three read costs, measured:

| Operation | Volume | Time |
|-----------|--------|------|
| `count(*)`, 5 million rows | 171 MB | 12 ms |
| `sum(sales_dollar_amount)`, 5 million rows | same | 75 ms |
| `count(*)`, 1.008 billion rows | 8.30 GiB, 3 ROS | 404 ms |
| `count(*) + sum(char_length(column_name))`, 1.008 billion rows | really scans 8.30 GiB | 5,120–5,174 ms |

The gap between rows three and four is plan shape, not caching:

```
=> EXPLAIN SELECT count(*) FROM mtk.partition_columns;
 +---> STORAGE ACCESS for partition_columns [Cost: 1, Rows: 1B (1 RLE) (ROW COUNT ONLY)]
 | |      Projection: default_namespace.mtk.partition_columns_super
 | |      Execute on: All Nodes
```

No `Materialize`: `count(*)` reads ROS row-count metadata. Adding a column aggregation changes it:

```
 +---> STORAGE ACCESS for partition_columns [Cost: 2M, Rows: 1B (ROW COUNT ONLY)]
 | |      Projection: default_namespace.mtk.partition_columns_super
 | |      Materialize: partition_columns.column_name
```

One `Materialize` line, and 404 ms becomes 5.17 s. That is 8.30 GiB in 5.17 s, about **1.6 GiB/s across three nodes** (a derived rate, not a measured bandwidth). Not a single row was added to `depot_fetches` during it — every byte came from the local depot.

The second run took 5,120 ms, barely faster, because the first run was already fully cached; there is no warm-up to gain. That inverts the usual intuition: **on a cluster where the depot covers everything, repeat-query speed comes from projections and encoding, not from the cache warming up.**

Write amplification, for capacity planning:

| Metric | Value |
|--------|-------|
| Data in the depot now | 11.22 GiB |
| Cumulative upload to communal | 71.72 GiB (6.4x) |
| Cumulative evicted | 60.50 GiB (5.4x) |
| ROS containers now | 11.16 GiB |

Each load pays three times: a depot file, bytes uploaded to communal, and an eviction record when the object is dropped. Size the depot from `storage_containers` (what exists) and traffic from `depot_uploads` (history). Using 71.72 GiB as "how big the depot is" overshoots by 6x.

---

## 10. Common mistakes and anti-patterns

**1. Summing `depot_evictions` bytes to decide the depot is too small**

60.50 GiB summed, 5.4x what exists, but all 978 rows say `DROP OBJECT`, `number_hits` maxes at 1, and the daily count lands on 32 or 64. That is DDL fallout. The real capacity signal is `current_usage_bytes / max_size_bytes` approaching 1; here it is **0.709%**.

**2. Computing a hit rate from `number_of_accesses`**

All 1,947 files read 0, which only means "nothing has been read since the restart". Two queries turned it into 63. It cannot cross a restart and it cannot serve as a denominator.

**3. Treating `v_monitor.disk_storage` as depot usage**

All nine paths return the same used/free pair (696,837 / 203,402 MB). It is filesystem level; the `storage_usage = 'DEPOT'` row tells you nothing about the depot.

**4. Querying `DiskSizePercent`**

```
ERROR 5202:  Unknown configuration parameter
```

25.4 has no such parameter. The ceiling comes from `storage_locations.max_size` (the `LIMIT` at creation, default 60%) plus `MaxDepotSizePercent` (80).

**5. Assuming evictions mean pin policies are missing**

`depot_pin_policies` is empty and `is_pinned` is false everywhere, yet every eviction came from `DROP OBJECT`. Pin policies decide who gets evicted when capacity is short, not whether files are deleted when an object is dropped. Conflating them leads to setting policies that change nothing.

**6. Looking up system-view columns in `v_catalog.columns`**

On this build, querying `v_catalog.columns` for views like `v_monitor.depot_files` or `depot_sizes` returns **0 rows**. To discover columns, run `SELECT * ... LIMIT 1` and read the header, or let one deliberate error tell you.

---

## 11. Risks and recommendations

**Safe today (read-only)**

- Record `current_usage_bytes / max_size_bytes` per node daily. A >5% spread across nodes means segmentation or a shard subscription is off — far more useful than the total.
- Compute the hit rate from `/v1/metrics` (`lookup_hits_total / lookup_requests_total`) and label it "since node start". Panels with a zero denominator must show No data.
- Monitor `depot_uploads` (write traffic) separately from `depot_evictions.reason` (why things left). Only reasons other than `DROP OBJECT` indicate capacity trouble.
- Reconcile coverage periodically: `count(distinct storage_oid)` in `depot_files` versus `storage_containers`. Here it is 1,410 versus 1,409, and the difference is a DFS file — that level of drift is normal.

**Needs a change window**

- Resize the depot: `SELECT ALTER_LOCATION_SIZE('depot','','75%')`. It is at 60% now; raising it squeezes `DATA,TEMP` on the same filesystem, and the docs note that shrinking increases evictions and communal reads.
- Set pin policies (`SET_DEPOT_PIN_POLICY_TABLE/PROJECTION/PARTITION`). None are in use here; proving they help requires capacity pressure, which is outside read-only scope.
- Turn off `BackgroundDepotWarming` or `UseDepotForReads`: cluster-wide read behaviour, i.e. a change event.

**Explicitly not measured**

1. **The latency cost of a depot miss.** All 1,409 containers are cached, and there is no way to create a miss without writing data; the 30 fetch rows are peer fetches from 11-09 at 0–3 ms and do not represent S3 retrieval. No "a miss costs N seconds" number appears here.
2. **The effect of `ALTER_LOCATION_SIZE` or pin policies.** Everything was read-only; consequences described come from the 25.4 documentation.
3. **What capacity-triggered eviction looks like.** All 978 rows are `DROP OBJECT`; there is no sample of the other reasons.

---

## 12. References

- Vertica 25.4 Documentation — Managing depot caching (pin/anti-pin policies, `MaxDepotSizePercent`): <https://docs.vertica.com/25.4.x/en/eon/depot-management/managing-depot-caching/>
- Vertica 25.4 Documentation — `ALTER_LOCATION_SIZE` (80% ceiling, percentage syntax): <https://docs.vertica.com/25.4.x/en/sql-reference/functions/management-functions/eon-functions/alter-location-size/>
- Vertica 25.4 Documentation — `DEPOT_SIZES`: <https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-monitor-schema/depot-sizes/>
- Vertica 25.4 Documentation — `DEPOT_FILES`: <https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-monitor-schema/depot-files/>
- Vertica 25.4 Documentation — `DEPOT_EVICTIONS`: <https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-monitor-schema/depot-evictions/>
- Vertica 25.4 Documentation — `DEPOT_UPLOADS`: <https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-monitor-schema/depot-uploads/>
- Vertica 25.4 Documentation — `DEPOT_PIN_POLICIES`: <https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-monitor-schema/depot-pin-policies/>
