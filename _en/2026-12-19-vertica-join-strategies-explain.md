---
layout: post_en
title: "Vertica Join Strategies: When It Broadcasts, When It Segments, and Where to See It in EXPLAIN"
date: 2026-12-19 05:00:00 +0800
categories: vertica performance
tags: [vertica, join, explain, query-plan, hash-join, merge-join, broadcast]
description: "A Vertica join plan has to be read at three levels: the algorithm (JOIN HASH, JOIN MERGEJOIN(inputs presorted), CROSS JOIN), how data reaches each node (LOCAL, RESEGMENT, BROADCAST), and which side is outer vs inner. Measured on a single-node v25.4.0-0 instance in a lab schema with a 200,000-row / 801,913-byte fact table and a 2,000-row / 2,168-byte dimension table, both identically and differently segmented joins came out as JOIN HASH, Cost 656, Rows 200K, 200,000 rows, at medians of 22.1 and 22.4 ms — the single node never emits BROADCAST or RESEGMENT; the 25.4 docs state nested loop joins are unsupported. JOIN MERGEJOIN(inputs presorted) appears only when both inputs are already sorted on the join key."
image: /assets/images/og/vertica-join-strategies-explain-en.png
faq:
  - q: "Does Vertica use nested loop joins?"
    a: "No. The Vertica 25.4 Joins documentation states that nested loop joins are not supported. Running EXPLAIN on BETWEEN, less-than and CROSS JOIN shapes here produced JOIN HASH with a Join Filter, JOIN (CROSS JOIN), and a GraphViz [RANGE JOIN] label, but no NESTED LOOP node. The range join returned 200,200 rows (because the dimension band boundaries overlap) with a median runtime of 116.7 ms over 10 runs."
  - q: "When does a join become a broadcast or a resegmentation?"
    a: "It depends on whether the two projections are identically segmented on the join key. The docs say matching segmentation means a local join; when they differ, the optimizer broadcasts if one side is very small, if it can avoid a larger upstream resegmentation, or if outer-join/subquery semantics require replicating a side — otherwise it resegments. Plans mark these as Inner (BROADCAST) and Inner (RESEGMENT). On this single-node host, the co-segmented fact_orders join and the differently segmented fact_by_order join against dim_customer both used JOIN HASH, Cost 656, Rows 200K and returned 200,000 rows, with zero occurrences of BROADCAST or RESEGMENT across all captured EXPLAIN output; DISTRIB(B,B) returned WARNING 6818 saying it was infeasible."
  - q: "What happens to a join plan when statistics are missing?"
    a: "Without statistics, both the 2,000-row dim_customer and the 200,000-row fact_orders were estimated at 10K rows, the nodes were tagged (NO STATISTICS), and the join showed Cost 1K and Rows 10K. After ANALYZE_STATISTICS they became 2K and 200K rows, Cost 656 and Rows 200K, and the small table's column-range estimate changed from 10K to 8. The range join's cost dropped from 60K to 1K. The /*+SKIP_STATISTICS*/ hint reproduces the old estimates: nodes show (STATISTICS SKIPPED), Rows 10K and Cost 1K."
  - q: "Why can a higher EXPLAIN Cost mean a faster query?"
    a: "Cost is the optimizer's relative cost, not wall-clock time. In a separate session, forcing fact_orders to be the inner input with EnableForceOuter=1 and FORCE OUTER 1 raised the join Cost from 656 to 888 (+35%), yet the median of five runs fell from 18.4 ms to 13.3 ms (-27%) and the inner side gained PUSHED GROUPING. Compare performance only by repeating the actual query, never by Cost alone."
  - q: "Can I use a hint to force the join type or distribution?"
    a: "Yes, but placement matters. A /*+JTYPE(H)*/ placed in the SELECT list is rejected with WARNING 3673 Invalid hint identifier 'JTYPE'. Written as SELECT /*+SYNTACTIC_JOIN*/ with JOIN /*+JTYPE(H)*/, it was accepted and MERGEJOIN(inputs presorted) really became JOIN HASH (both Cost 1K and Rows 2K; 10-run median 25.9 -> 21.3 ms). /*+PROJS(...)*/ is still invalid on this 25.4 instance (WARNING 3673); /*+SKIP_STATISTICS*/ works. On one node, DISTRIB(R,R) and DISTRIB(B,B) return WARNING 6818."
---
<!--more-->

---

## 1. The short version

"Why does this join show a broadcast when I built a segmentation key for it?" "The same SQL, written another way, changes Cost by an order of magnitude." Questions like these usually mix three separate things: **which algorithm runs (hash or merge)**, **how data reaches each node (local, resegmented, or broadcast)**, and **which side is outer and which is inner**. If you do not separate the three layers, you look for the wrong thing in EXPLAIN.

This article measures all of it in a self-built `article_lab_join` schema on testdb (Vertica Analytic Database v25.4.0-0, single node). The main results, measured on 2026-12-19 Asia/Taipei:

| Question | Measured answer on this host |
|----------|------------------------------|
| Does different segmentation change the plan? | Not on one node: `fact_orders` (hash(cust_id)) and `fact_by_order` (hash(order_id)) joined to `dim_customer` both produced `JOIN HASH`, Cost **656**, Rows **200K**, **200,000** rows; 10-run medians **22.1 ms** and **22.4 ms** |
| When does a merge join appear? | When both inputs are already sorted on the join key: joining two `GROUPBY HASH (SORT OUTPUT)` subqueries produced `JOIN MERGEJOIN(inputs presorted)`, Cost 1K, Rows 2K |
| Is there a nested loop join? | **No.** The 25.4 docs say "Nested loop joins are not supported"; every non-equi form here produced `JOIN HASH` plus a `Join Filter` |
| Do you ever see `(BROADCAST)` or `(RESEGMENT)` on one node? | **No.** Both strings and `Execute on` occurred 0 times in all captured EXPLAIN text; `DISTRIB(B,B)` returned WARNING 6818 "not feasible" |
| What happens without statistics? | Everything is tagged `(NO STATISTICS)`, Rows 10K, Cost 1K; after ANALYZE_STATISTICS, Rows become 200K / 2K and Cost 656 |
| Does Cost match runtime? | Not necessarily. Forcing `fact_orders` to be the inner side moved Cost from 656 to 888 (+35%) while the median fell from 18.4 to 13.3 ms (-27%) |

In one sentence: **read the node name first, then the tags after the node, and look at Cost last — and on a single node the distribution layer is invisible.** Everything measurable is reported below; the parts that cannot be measured here (the network cost of broadcast and resegmentation) are explicitly marked, not filled in with documentation examples.

![Reading a Vertica join plan at three levels: algorithm, data distribution, outer versus inner; single-node measurements show JOIN HASH Cost 656, MERGEJOIN Cost 1K and zero BROADCAST or RESEGMENT markers]({{ '/assets/images/join-strategy-three-questions.svg' | relative_url }}){: loading="lazy" }

---

## 2. Test environment

| Item | Value |
|------|-------|
| Database | `testdb`, `Vertica Analytic Database v25.4.0-0` |
| Nodes | 1: `v_testdb_node0001` (192.168.100.9), `node_state = UP` |
| Lab schema | `article_lab_join` (self-built; no DDL or DML against existing schemas) |
| Client | `vsql-testdb` (single-session scripts, `\timing on`) |
| Tables | 5, all self-built and loaded; dropped with `DROP SCHEMA article_lab_join CASCADE` before finishing |
| Statistics | `SELECT ANALYZE_STATISTICS(...)` run on all 5 tables (each returned 0); "with statistics" below means after that |

| Table | Rows | Projection bytes | Segmentation |
|-------|------|------------------|--------------|
| `dim_customer` | 2,000 | 2,168 | `hash(cust_id)` |
| `dim_region` | 5 | 124 | unsegmented (`is_segmented = f`) |
| `dim_band` | 8 | 111 | unsegmented (`is_segmented = f`) |
| `fact_orders` | 200,000 | 801,913 | `hash(cust_id)` |
| `fact_by_order` | 200,000 | 801,913 | `hash(order_id)` |

`fact_orders` and `fact_by_order` loaded the same CSV: `order_id` 1–200,000, `cust_id = (i % 2000) + 1`, `amount = (i % 5000) / 100 + 1`, and `order_date` cycling through 181 days starting 2026-01-01. Row counts and bytes are identical for the two tables; **the only difference is the segmentation key**, which isolates "same segmentation or not". Bytes are sums of `v_monitor.projection_storage.used_bytes`.

---

## 3. Theory: three questions and where to look for each

### 3.1 Layer 1: the algorithm

These are the join node names that actually appeared in EXPLAIN on this 25.4 host:

| EXPLAIN node text | What it is | When it appeared here (measured) |
|-------------------|------------|----------------------------------|
| `JOIN HASH` + `Join Cond:` | Equality hash join | Both tables have an equality condition and are not presorted; Cost 656, Rows 200K, 200,000 rows |
| `JOIN MERGEJOIN(inputs presorted)` | Merge join over presorted inputs | Both subqueries end in `GROUPBY HASH (SORT OUTPUT)` and are ordered by the join key; Cost 1K, Rows 2K |
| `JOIN HASH [Semi]` | Semi join (`IN` subquery) | Cost 617, Rows 100K; 200,000 rows returned |
| `JOIN HASH [Anti][NotInAnti]` | Anti join (`NOT IN`) | Cost 810, Rows 1K; 0 rows returned |
| `JOIN (CROSS JOIN)` | Unconditional cross product | `dim_customer CROSS JOIN dim_region`: Cost 34, Rows 10K, 10,000 rows |
| `JOIN HASH` + `Join Filter:` (GraphViz label `[RANGE JOIN]`) | Range predicate hashed into buckets, then filtered row by row | `BETWEEN` join: Cost 1K, Rows 200K, 200,200 rows |
| `JOIN HASH [LeftOuter]` / `[RightOuter]` | Outer join (optimizer may rewrite the side) | `LEFT JOIN` subquery (used column) chose `MERGEJOIN [LeftOuter]`; `LEFT JOIN` fact table became `[RightOuter]` |
| `JOIN ... (NESTED LOOP)` | — | **Not in the 25.4 supported list.** The Joins page says: `Nested loop joins are not supported.` It never appeared here |

Beyond node names, learn the modifiers: `(PUSHED GROUPING)` (partial aggregation on the inner side before the join), `Runtime Filter: (SIP1(HashJoin): f.cust_id)` (feed outer values back to filter the inner side; the merge variant is `SIP1(MergeJoin)`), `GROUPBY HASH (SORT OUTPUT) (LOCAL RESEGMENT GROUPS)` (aggregation output already sorted, ready for merge join), and `[Semi]` / `[Anti][NotInAnti]` / `[LeftOuter]` / `[RightOuter]`.

### 3.2 Layer 2: how data reaches each node

The documentation page Data redistribution path splits distributed join movement into two kinds and prints them at the end of the `JOIN HASH` line:

- **Broadcasting**: copy one complete intermediate result to every node; shown as `Inner (BROADCAST)`. The docs list the triggers: one side is very small (usually the inner), Vertica can avoid a larger upstream resegmentation, or outer-join/subquery semantics require one side replicated.
- **Resegmentation**: reshuffle one or both sides by join key so a key lands on one node; shown as `Inner (RESEGMENT)`. The docs call this the most common distributed-join operation when projections are not identically segmented.
- **Identical segmentation**: nothing moves; each node joins locally. The Identical segmentation page gives a direct test: **if a plan contains `RESEGMENT` or `BROADCAST`, the projections are not identically segmented on the join key.**

Put this host's data volumes into that cost model: the broadcast candidate `dim_customer` is 2,000 rows / **2,168 bytes**; the resegmentation candidate `fact_orders` is 200,000 rows / **801,913 bytes** — 100x the rows and roughly **370x** the bytes. Copying the small table moves far fewer bytes than reshuffling the large one, which is the arithmetic behind "small side inner, broadcast". **That is a ratio of stored data, not a network measurement**: testdb has one node, so there is no second node to move anything to and neither marker can appear. Across 5 tables and 10 query shapes, the strings `BROADCAST`, `RESEGMENT` and the documentation's `Execute on: All Nodes` each occurred **0** times. Observing this layer needs a cluster with 2+ nodes (this article did not have one, and does not pass off documentation output as local output).

### 3.3 Layer 3: outer versus inner

Every `JOIN HASH` has two branches: `Outer ->` and `Inner ->`. On a single node there is no network movement, yet this layer still changes the plan: the inner side builds the hash table, and `(PUSHED GROUPING)` and the runtime filter follow that choice. Three measured observations:

1. **SQL order is not plan order**: `dim_customer c JOIN fact_orders f` (small table first) and `fact_orders f JOIN dim_customer c` (large table first) both produced outer = `f` (200K), inner = `c` (2K), Cost 656. The optimizer rewrote the `FROM` order.
2. **The default choice**: the Cost 656 plan made the 200,000-row fact table the outer side, the 2,000-row dimension table the inner side with `(PUSHED GROUPING)`, and attached `Runtime Filter: (SIP1(HashJoin): f.cust_id)` to the outer column.
3. **A session switch can force the flip**: the Controlling join inputs page says `force_outer` defaults to 5 and `EnableForceOuter` defaults to 0; with the switch on, a lower `force_outer` becomes inner and a higher one outer. Here, setting `fact_orders` to 1 produced outer = `dim_customer` (2K), inner = `fact_orders` (200K) tagged `Force outer level: 1`, and Cost rose from 656 to 888.

---

## 4. Step-by-step measurements

### 4.1 Schema, five tables, load and statistics

```sql
CREATE SCHEMA article_lab_join;

CREATE TABLE article_lab_join.dim_customer (
  cust_id INT NOT NULL, region VARCHAR(16), tier VARCHAR(8)
) ORDER BY cust_id SEGMENTED BY HASH(cust_id) ALL NODES;

CREATE TABLE article_lab_join.dim_region (
  region VARCHAR(16) NOT NULL, region_name VARCHAR(32)
) ORDER BY region UNSEGMENTED ALL NODES;

CREATE TABLE article_lab_join.dim_band (
  lo INT NOT NULL, hi INT NOT NULL, band VARCHAR(8)
) ORDER BY lo UNSEGMENTED ALL NODES;

CREATE TABLE article_lab_join.fact_orders (
  order_id INT NOT NULL, cust_id INT NOT NULL,
  amount NUMERIC(12,2), order_date DATE
) ORDER BY order_id SEGMENTED BY HASH(cust_id) ALL NODES;

CREATE TABLE article_lab_join.fact_by_order (
  order_id INT NOT NULL, cust_id INT NOT NULL,
  amount NUMERIC(12,2), order_date DATE
) ORDER BY order_id SEGMENTED BY HASH(order_id) ALL NODES;
```

Loaded with `COPY ... FROM LOCAL '.../*.csv' DELIMITER ','`; queried row counts were 2,000 / 5 / 8 / 200,000 / 200,000. Segmentation confirmed from the catalog:

```sql
=> SELECT projection_name, is_segmented, segment_expression
   FROM v_catalog.projections
   WHERE projection_schema = 'article_lab_join' ORDER BY 1;
```

```
   projection_name   | is_segmented |      segment_expression
---------------------+--------------+------------------------------
 dim_band_super      | f            |
 dim_customer_super  | t            | hash(dim_customer.cust_id)
 dim_region_super    | f            |
 fact_by_order_super | t            | hash(fact_by_order.order_id)
 fact_orders_super   | t            | hash(fact_orders.cust_id)
```

Then `SELECT ANALYZE_STATISTICS('article_lab_join.<table>');` once per table; all five returned `0`. **A return value of 0 does not mean "nothing happened"**: afterwards EXPLAIN's Rows moved from 10K to 200K / 2K (see 4.2). If statistics had not been collected the plans would still say `(NO STATISTICS)`.

### 4.2 Before and after statistics: every Rows starts at 10K

Before statistics, all five tables were labelled `(NO STATISTICS)` and estimated at 10K rows: `dim_customer` really has 2,000 and `fact_orders` really has 200,000, but both were estimated identically, with identical costs. The same join, before and after:

```
# Before statistics
+-GROUPBY NOTHING [Cost: 1K, Rows: 1 (NO STATISTICS)] (PATH ID: 1)
| +---> JOIN HASH [Cost: 1K, Rows: 10K (NO STATISTICS)] (PATH ID: 2)
| | +-- Outer -> STORAGE ACCESS for f [Cost: 604, Rows: 10K (NO STATISTICS)] (PATH ID: 3)
| | +-- Inner -> STORAGE ACCESS for c [Cost: 604, Rows: 10K (NO STATISTICS)] (PUSHED GROUPING) (PATH ID: 4)

# After statistics
+-GROUPBY NOTHING [Cost: 735, Rows: 1] (PATH ID: 1)
| +---> JOIN HASH [Cost: 656, Rows: 200K] (PATH ID: 2)
| | +-- Outer -> STORAGE ACCESS for f [Cost: 479, Rows: 200K] (PATH ID: 3)
| | +-- Inner -> STORAGE ACCESS for c [Cost: 17, Rows: 2K] (PUSHED GROUPING) (PATH ID: 4)
```

The biggest gap was the `BETWEEN` range join in 4.7: `Cost: 60K, Rows: 10K (NO STATISTICS)` before, `Cost: 1K, Rows: 200K` after; the `dim_band` row estimate went from 10K to its real 8 rows. **The node shape of this simple join did not change (both are `JOIN HASH`), but the information content did**: without statistics the optimizer cannot tell 2,000 from 200,000, nor that `dim_band` has only 8 rows.

### 4.3 Shape 1: hash join with identical segmentation

```sql
=> EXPLAIN SELECT count(*) FROM article_lab_join.fact_orders f
   JOIN article_lab_join.dim_customer c ON f.cust_id = c.cust_id;
```

```
+-GROUPBY NOTHING [Cost: 735, Rows: 1] (PATH ID: 1)
|  Aggregates: count(*)
| +---> JOIN HASH [Cost: 656, Rows: 200K] (PATH ID: 2)
| |      Join Cond: (f.cust_id = c.cust_id)
| | +-- Outer -> STORAGE ACCESS for f [Cost: 479, Rows: 200K] (PATH ID: 3)
| | |      Projection: article_lab_join.fact_orders_super
| | |      Runtime Filter: (SIP1(HashJoin): f.cust_id)
| | +-- Inner -> STORAGE ACCESS for c [Cost: 17, Rows: 2K] (PUSHED GROUPING) (PATH ID: 4)
| | |      Projection: article_lab_join.dim_customer_super
```

Running `count(*)` returned **200,000** rows. This is the baseline plan where both tables are segmented on `cust_id`.

### 4.4 Shape 2: different segmentation — invisible on one node

Replace the fact table with `fact_by_order` (`hash(order_id)`), still joining on `cust_id`:

```sql
=> EXPLAIN SELECT count(*) FROM article_lab_join.fact_by_order f
   JOIN article_lab_join.dim_customer c ON f.cust_id = c.cust_id;
```

```
+-GROUPBY NOTHING [Cost: 735, Rows: 1] (PATH ID: 1)
| +---> JOIN HASH [Cost: 656, Rows: 200K] (PATH ID: 2)
| |      Join Cond: (f.cust_id = c.cust_id)
| | +-- Outer -> STORAGE ACCESS for f [Cost: 479, Rows: 200K] (PATH ID: 3)
| | |      Projection: article_lab_join.fact_by_order_super
| | |      Runtime Filter: (SIP1(HashJoin): f.cust_id)
| | +-- Inner -> STORAGE ACCESS for c [Cost: 17, Rows: 2K] (PUSHED GROUPING) (PATH ID: 4)
| | |      Projection: article_lab_join.dim_customer_super
```

**Everything except the projection name is identical**: Cost 656, Rows 200K and 200,000 rows returned; 10-run medians were 22.1 ms for A and 22.4 ms for B, inside each other's ranges (A 20.5–26.1, B 20.4–27.2 ms). The reason is not that "segmentation does not matter", it is that **testdb has one node**: each table has only this one local copy, so whichever hash key it uses, this node must read the whole table and there is no `RESEGMENT` or `BROADCAST` option. The documentation's multi-node example for the same kind of query shows `Inner (RESEGMENT)` (e.g. `T1 SEGMENTED BY HASH(a)`, `T2 SEGMENTED BY HASH(x)`, `ON T1.a = T2.y`); the zero occurrences here are direct evidence of that limit.

So the "same join, different plan, order-of-magnitude Cost" scenario is not observable on one node; only algorithm and outer/inner choice can be compared. **On a real cluster, look at whether `Inner (BROADCAST)` or `Inner (RESEGMENT)` appears, not at a Cost difference.**

### 4.5 Shape 3: when merge join appears

When both sides are aggregation subqueries whose output happens to be ordered by the join key, the plan switches to `MERGEJOIN`:

```sql
=> EXPLAIN SELECT count(*)
   FROM (SELECT cust_id, count(*) AS n FROM article_lab_join.fact_orders GROUP BY cust_id) a
   JOIN (SELECT cust_id, sum(amount) AS s FROM article_lab_join.fact_by_order GROUP BY cust_id) b
   ON a.cust_id = b.cust_id;
```

```
+-GROUPBY NOTHING [Cost: 1K, Rows: 1] (PATH ID: 1)
| +---> JOIN MERGEJOIN(inputs presorted) [Cost: 1K, Rows: 2K] (PATH ID: 2)
| |      Join Cond: (a.cust_id = b.cust_id)
| | +-- Outer -> SELECT [Cost: 522, Rows: 2K] (PATH ID: 3)
| | | +---> GROUPBY HASH (SORT OUTPUT) (LOCAL RESEGMENT GROUPS) [Cost: 522, Rows: 2K] (PATH ID: 4)
| | | | +---> STORAGE ACCESS for fact_by_order [Cost: 479, Rows: 200K] (PATH ID: 5)
| | | | |      Runtime Filter: (SIP1(MergeJoin): b.cust_id)
| | +-- Inner -> SELECT [Cost: 522, Rows: 2K] (PATH ID: 6)
| | | +---> GROUPBY HASH (SORT OUTPUT) (LOCAL RESEGMENT GROUPS) [Cost: 522, Rows: 2K] (PATH ID: 7)
| | | | +---> STORAGE ACCESS for fact_orders [Cost: 479, Rows: 200K] (PATH ID: 8)
```

The keyword is `MERGEJOIN(inputs presorted)`: both subqueries' `GROUPBY HASH` carry `(SORT OUTPUT)`, so the optimizer needs no extra SORT and merges already-ordered input. It returned 2,000 rows. **The same SQL without aggregation does not become a merge join** (4.3 is `JOIN HASH`); the trigger is whether the inputs are already ordered by the join key, not whether the SQL contains `ORDER BY` (the query in 4.5 produced `MERGEJOIN` with or without `ORDER BY` in the subqueries).

Outer joins can take this path too: replacing the fact subquery with `dim_customer c LEFT JOIN (SELECT cust_id, count(*) AS n FROM fact_orders GROUP BY cust_id) a ON c.cust_id = a.cust_id` and selecting `a.n` yields `JOIN MERGEJOIN(inputs presorted) [LeftOuter] [Cost: 542, Rows: 2K]`, with `c` (2K) as outer and the aggregated subquery (523 / 2K) as inner.

### 4.6 Shape 4: SEMI and ANTI — `IN` is not an ordinary join

```sql
=> EXPLAIN SELECT count(*) FROM article_lab_join.fact_orders f
   WHERE f.cust_id IN (SELECT c.cust_id FROM article_lab_join.dim_customer c);
```

```
+-GROUPBY NOTHING [Cost: 657, Rows: 1] (PATH ID: 1)
| +---> JOIN HASH [Semi] [Cost: 617, Rows: 100K] (PATH ID: 2)
| |      Join Cond: (f.cust_id = VAL(2))
| | +-- Outer -> STORAGE ACCESS for f [Cost: 479, Rows: 200K] (PATH ID: 3)
| | +-- Inner -> SELECT [Cost: 17, Rows: 2K] (PATH ID: 4)
| | | +---> STORAGE ACCESS for c [Cost: 17, Rows: 2K] (PATH ID: 5)
```

`NOT IN` becomes `JOIN HASH [Anti][NotInAnti] [Cost: 810, Rows: 1K]`, with `dim_customer` (17 / 2K) as outer and the fact subquery (479 / 200K) as inner. Actual results: `IN` returned 200,000 rows, `NOT IN` returned 0 (every customer has orders). The estimates are far from reality: Semi estimated 100K vs 200,000 actual; Anti estimated 1K vs 0 actual. **Semi and anti joins do not appear as a plain `JOIN HASH`; `[Semi]` / `[Anti]` tell you the optimizer rewrote the subquery, so you do not need to add `DISTINCT` yourself.**

### 4.7 Shape 5: CROSS JOIN, RANGE JOIN, and that 200,200

```sql
=> EXPLAIN SELECT count(*) FROM article_lab_join.dim_customer c CROSS JOIN article_lab_join.dim_region r;
```

```
+-GROUPBY NOTHING [Cost: 37, Rows: 1] (PATH ID: 1)
| +---> JOIN  (CROSS JOIN) [Cost: 34, Rows: 10K] (PATH ID: 2)
| | +-- Outer -> STORAGE ACCESS for c [Cost: 17, Rows: 2K] (PATH ID: 3)
| | +-- Inner -> STORAGE ACCESS for r [Cost: 17, Rows: 5] (PATH ID: 4)
```

`2,000 x 5 = 10,000`; it returned 10,000 rows.

A range predicate is not a separate algorithm either; it is `JOIN HASH` plus a `Join Filter`, with the difference hidden in the GraphViz `[RANGE JOIN]` label:

```sql
=> EXPLAIN SELECT count(*) FROM article_lab_join.fact_orders f
   JOIN article_lab_join.dim_band b ON f.amount BETWEEN b.lo AND b.hi;
```

```
+-GROUPBY NOTHING [Cost: 2K, Rows: 1] (PATH ID: 1)
| +---> JOIN HASH [Cost: 1K, Rows: 200K] (PATH ID: 2)
| |      Join Filter: (f.amount >= b.lo) AND (f.amount <= b.hi)
| | +-- Outer -> STORAGE ACCESS for f [Cost: 479, Rows: 200K] (PATH ID: 3)
| | +-- Inner -> STORAGE ACCESS for b [Cost: 34, Rows: 8] (PUSHED GROUPING) (PATH ID: 4)
```

Notice there is no `Join Cond`, only `Join Filter`; `[RANGE JOIN]` appears only in the GraphViz block, while the Access Path text still says `JOIN HASH`. **This query returned 200,200 rows, not 200,000**: `dim_band` intervals are `0-10, 10-20, ..., 70-80`, so `amount = 10.00` matches both `0-10` and `10-20`, and the same happens at `20.00`, `30.00` and so on — overlapping boundaries added 200 rows. To avoid this multiplication, write half-open intervals (`amount >= lo AND amount < hi`) or verify the dimension intervals do not overlap; do not wave it away because `count(*)` looks close.

Set `DisableRangeJoin` to 1 and run the same query: every character of the Access Path is identical (`JOIN HASH [Cost: 1K, Rows: 200K]`, same `Join Filter`), only the GraphViz label changes from `[RANGE JOIN]` to `[CROSS JOIN]`. Runtime does differ: five runs per session across two sessions gave a median of 116.7 ms for `[RANGE JOIN]` (range 115.9–120.1) and 100.7 ms disabled (range 99.0–103.7) — with an 8-row dimension table, the range join is about 14% slower. **Both plans estimate Cost 1K; only execution shows the difference.**

### 4.8 Three-table join: order and estimation error

```sql
=> EXPLAIN SELECT count(*) FROM article_lab_join.fact_orders f
   JOIN article_lab_join.dim_customer c ON f.cust_id = c.cust_id
   JOIN article_lab_join.dim_region r ON c.region = r.region;
```

```
+-GROUPBY NOTHING [Cost: 894, Rows: 1] (PATH ID: 1)
| +---> JOIN HASH [Cost: 892, Rows: 1K] (PATH ID: 2)
| | +-- Outer -> JOIN HASH [Cost: 678, Rows: 200K] (PATH ID: 3)
| | | +-- Outer -> STORAGE ACCESS for f [Cost: 479, Rows: 200K] (PATH ID: 4)
| | | +-- Inner -> STORAGE ACCESS for c [Cost: 35, Rows: 2K] (PATH ID: 5)
| | +-- Inner -> STORAGE ACCESS for r [Cost: 17, Rows: 5] (PUSHED GROUPING) (PATH ID: 6)
```

The optimizer orders it `(f x c)` then `x r`: first the large fact table with the 2K customer table (Rows 200K), then the 5-row region table. The actual `count(*)` is **200,000**, but the top `JOIN HASH` estimates `Rows` at **1K**, a 200x underestimate. Even with statistics, `Rows` is still an estimate; verify actual row counts with `count(*)` or profiling output.

### 4.9 Session toggles: which ones actually change the plan

Three facts were checked first: `allowed_levels` in `configuration_parameters`, whether `ALTER SESSION SET` is accepted, and whether EXPLAIN changes:

| Parameter | allowed_levels | `ALTER SESSION SET` | Observed here |
|-----------|----------------|---------------------|---------------|
| `DisableComplexJoinCondition` | SESSION, USER, DATABASE | accepted | 1 tested BETWEEN query unchanged |
| `DisableFlattenSubqueryBelowOuterJoins` | NODE, DATABASE | rejected with `ROLLBACK 9389` | cannot be set at session level |
| `DisableJoinCardCapping` | SESSION, USER | accepted | Rows unchanged for 2-table and 3-table joins |
| `DisableRangeJoin` | SESSION, USER | accepted | label `[RANGE JOIN]` -> `[CROSS JOIN]`, Access Path unchanged; median 116.7 -> 100.7 ms |
| `EnableAggressiveParallelJoins` | SESSION, USER, DATABASE | accepted | setting 0 left the single-node plan unchanged |
| `DisableLocalResegmentation` | NODE, DATABASE | rejected with `ROLLBACK 9389` | cannot be set at session level |
| `EnableForceOuter` | SESSION, USER, DATABASE | accepted | with `FORCE OUTER 1` flips outer/inner (4.10) |
| `PlanBiasHashjoin` | SESSION, USER | accepted | setting 1 still left the merge-join query as `MERGEJOIN` |
| `PlanSortMergeJoin` | SESSION, USER | accepted | setting 1 still left the simple join in 4.3 as `JOIN HASH` |

Actual error messages (verbatim from this run):

```
=> SET DisableJoinCardCapping = 1;
ERROR 5286:  Unsupported SET option DisableJoinCardCapping
=> SET SESSION DisableJoinCardCapping = 1;
ERROR 5286:  Unsupported SET option DisableJoinCardCapping
=> RESET DisableJoinCardCapping;
ERROR 2676:  Command RESET is not supported
=> ALTER SESSION SET DisableFlattenSubqueryBelowOuterJoins = 1;
ROLLBACK 9389:  Cannot set configuration parameter DisableFlattenSubqueryBelowOuterJoins at SESSION level; aborting configuration change
```

So on 25.4 use `ALTER SESSION SET` for session scope, and restore with `ALTER SESSION SET <parameter> = <default>` (`SET` and `RESET` both fail). And a parameter whose `allowed_levels` are only NODE and DATABASE, forced to SESSION, rolls back the whole transaction with error 9389.

### 4.10 Forcing outer/inner: higher Cost, shorter runtime

The `EnableForceOuter` plus `ALTER TABLE ... FORCE OUTER` combination (lab table only; restored afterwards):

```sql
ALTER SESSION SET EnableForceOuter = 1;
ALTER TABLE article_lab_join.fact_orders FORCE OUTER 1;
EXPLAIN SELECT count(*) FROM article_lab_join.fact_orders f JOIN article_lab_join.dim_customer c ON f.cust_id = c.cust_id;
```

```
 EnableForceOuter is on
 Access Path:
 +-GROUPBY NOTHING [Cost: 967, Rows: 1] (PATH ID: 1)
 | +---> JOIN HASH [Cost: 888, Rows: 200K] (PATH ID: 2)
 | |      Join Cond: (f.cust_id = c.cust_id)
 | | +-- Outer -> STORAGE ACCESS for c [Cost: 17, Rows: 2K] (PATH ID: 3)
 | | |      Runtime Filter: (SIP1(HashJoin): c.cust_id)
 | | +-- Inner -> STORAGE ACCESS for f [Cost: 479, Rows: 200K] (PUSHED GROUPING) (PATH ID: 4)
 | | |      Force outer level: 1
```

The big table went inside and Cost rose from 656 to 888 (+35%); but the inner side gained `(PUSHED GROUPING)`, so `count(*)` can aggregate before building the hash table. Five runs each in the same session: baseline median 18.4 ms, forced 13.3 ms (-27%). The baseline in this session is not the 22.1 ms from 4.3 (different runs); compare **18.4 -> 13.3 ms within the same session**. Also, running `ALTER TABLE ... FORCE OUTER` while `EnableForceOuter=0` returns `WARNING 7196: Set configuration parameter EnableForceOuter for the current session or the database in order to use force_outer value`; after the test all five tables' `force_outer` values were set back to 5 (verified, all 5 labelled 5).

### 4.11 Hints: `JTYPE` needs the right position, `PROJS` is dead on 25.4

| Form | Result (verbatim) | Plan |
|------|-------------------|------|
| `SELECT /*+SKIP_STATISTICS*/ count(*) ...` | accepted | nodes show `(STATISTICS SKIPPED)`, Rows 10K, Cost 1K (was Rows 200K, Cost 656) |
| `SELECT /*+LABEL('join_demo')*/ count(*) ...` | accepted | Access Path unchanged |
| `SELECT /*+PROJS('article_lab_join.fact_orders_super')*/ ...` | `WARNING 3673: Invalid hint identifier 'PROJS'` | no effect; still reads the super projection |
| `SELECT /*+JTYPE(H)*/ ...` (in the SELECT list) | `WARNING 3673: Invalid hint identifier 'JTYPE'` | no effect |
| `SELECT /*+SYNTACTIC_JOIN*/ ... FROM (a JOIN /*+JTYPE(H)*/ b ON ...)` | accepted | the `MERGEJOIN(inputs presorted)` in 4.5 becomes `JOIN HASH`; both Cost 1K, Rows 2K; 10-run median 25.9 -> 21.3 ms |
| `... JOIN /*+DISTRIB(L,L)*/ dim_customer ...` (with `SYNTACTIC_JOIN`) | accepted | unchanged (already local) |
| `... JOIN /*+DISTRIB(R,R)*/ ...`, `DISTRIB(B,B)`, `DISTRIB(R,F)` | `WARNING 6818: Input operations specified for Hint Distrib(R,R) is not feasible and will be ignored` | no effect; there is nothing to resegment or broadcast on one node |
| `... JOIN /*+JTYPE(M)*/ ...` (two unsorted tables) | `WARNING 6799: Hint JType(M) is not feasible and will be ignored` | no effect, still `JOIN HASH` |

The DISTRIB documentation says a query using DISTRIB must also include `SYNTACTIC_JOIN`, and the hint goes after `JOIN`, not in the SELECT list. Local tests matched exactly: `JTYPE` and `DISTRIB` in the SELECT list were treated as invalid identifiers; adding `SYNTACTIC_JOIN` and moving them to `JOIN /*+...*/` made them accepted. `JTYPE(H)` really replaced the merge join from 4.5 with a hash join (including removing the `(SORT OUTPUT)` from `GROUPBY HASH`), proving the switch acts; `JTYPE(M)` is only feasible when inputs are already sorted, and forcing it on an ordinary join just returns warning 6799.

---

## 5. Performance and cost analysis

The same queries were run five times in each of two sessions, ten runs total; below are the medians in ms (the `First fetch` time of `count(*)`). Individual values from both sessions stay within roughly +-3 ms, so do not over-read small gaps.

| Shape | EXPLAIN node | Cost | Estimated Rows | Actual rows | 10-run median |
|-------|--------------|------|----------------|-------------|---------------|
| A same segmentation | `JOIN HASH` | 656 | 200K | 200,000 | 22.1 ms |
| B different segmentation | `JOIN HASH` | 656 | 200K | 200,000 | 22.4 ms |
| F0 two presorted aggregates | `JOIN MERGEJOIN(inputs presorted)` | 1K | 2K | 2,000 | 25.9 ms |
| F1 F0 plus `JTYPE(H)` | `JOIN HASH` | 1K | 2K | 2,000 | 21.3 ms |
| Semi (`IN`) | `JOIN HASH [Semi]` | 617 | 100K | 200,000 | 15.1 ms |
| Anti (`NOT IN`) | `JOIN HASH [Anti][NotInAnti]` | 810 | 1K | 0 | 12.4 ms |
| CROSS | `JOIN (CROSS JOIN)` | 34 | 10K | 10,000 | 5.7 ms |
| RANGE (default) | `JOIN HASH` + `Join Filter` | 1K | 200K | 200,200 | 116.7 ms |
| RANGE (`DisableRangeJoin=1`) | `JOIN HASH` + `Join Filter` | 1K | 200K | 200,200 | 100.7 ms |
| `LEFT JOIN` fact table | `JOIN HASH [RightOuter]` | 656 | 200K | 200,000 | 20.4 ms |

Four things follow from the table:

1. **On one node A and B are identical** (Cost 656, Rows 200K, 200,000 rows, medians 22.1 vs 22.4 ms). Different segmentation produces no observable cost difference here; this host cannot answer "is changing segmentation worth it?" That is a multi-node question — and the subject of the next resegmentation article.
2. **Merge join estimates a lower Cost (1K vs 656) but measured slightly slower** (25.9 vs 22.1 ms median), because both subqueries must run `GROUPBY HASH` anyway; merge join saves the hash table, not the scan. F0 vs F1 (25.9 vs 21.3 ms) is also a small gap with a consistent direction of about 4.6 ms; do not claim a hint is always faster, the proven part is that the node shape changed.
3. **Cost is not time**: `FORCE OUTER 1` raised Cost from 656 to 888 (+35%), yet the same-session median of five runs went from 18.4 to 13.3 ms (-27%). What changed was who aggregates first, not how much is scanned.
4. **Statistics matter more than the segmentation key**: without statistics every table was estimated at 10K and Cost 1K; after statistics `fact_orders` became 200K, `dim_customer` 2K and Cost 656. In this lab, collecting statistics alone changed "both tables look the same size" into "a 100x difference".

For the distribution layer, here is the arithmetic for the reader (**a conceptual calculation, not a local measurement**): if this schema lived on a 3-node cluster, broadcasting `dim_customer` would copy the whole 2,168-byte dimension table per node, while resegmenting `fact_orders` would move 801,913 bytes of hash partitions — a roughly 370x difference, the origin of "broadcast the small side, resegment the large side". On this single-node host there is no way to measure network time and no `Inner (BROADCAST)` / `Inner (RESEGMENT)` to compare; that layer is marked **not verified on this host**.

---

## 6. Common mistakes and antipatterns

**1. Looking for a nested loop join in EXPLAIN**
The 25.4 Joins documentation states `Nested loop joins are not supported.` Three non-equi shapes here (`BETWEEN`, `<`, `CROSS JOIN`) produced no NESTED LOOP node — only `JOIN HASH` with `Join Filter`, `JOIN (CROSS JOIN)` and `[RANGE JOIN]`. If a plan you are reading has a nested loop, check the product and version first; do not apply PostgreSQL/Oracle habits.

**2. Treating `[RANGE JOIN]` as a fourth join algorithm**
The Access Path text is `JOIN HASH [Cost: 1K, Rows: 200K]` plus a `Join Filter: (f.amount >= b.lo) AND (f.amount <= b.hi)` line; `[RANGE JOIN]` only appears in the GraphViz block. Setting `DisableRangeJoin` to 1 leaves every word of the Access Path intact, changes only the label to `[CROSS JOIN]`, and runtime actually dropped from 116.7 to 100.7 ms.

**3. Thinking `ANALYZE_STATISTICS` returning 0 means it did nothing**
All five `SELECT ANALYZE_STATISTICS(...)` calls returned 0, yet EXPLAIN moved from `(NO STATISTICS)` / Rows 10K / Cost 1K to Rows 200K / 2K / Cost 656. Judge whether statistics took effect by the Rows in EXPLAIN and the absence of `(NO STATISTICS)`, not by the function's return value.

**4. Using `SET parameter = 1` or `RESET parameter`**
`SET DisableJoinCardCapping = 1` and `SET SESSION ...` both give `ERROR 5286: Unsupported SET option DisableJoinCardCapping`; `RESET` gives `ERROR 2676: Command RESET is not supported`. On 25.4 use `ALTER SESSION SET`. Moreover `DisableFlattenSubqueryBelowOuterJoins` and `DisableLocalResegmentation` have `allowed_levels` of `NODE, DATABASE`; forcing them at SESSION gives `ROLLBACK 9389` and aborts the whole transaction.

**5. Assuming a hint in the SELECT list changes the join type**
`/*+JTYPE(H)*/`, `/*+DISTRIB(L,L)*/` and `/*+PROJS(...)*/` in the SELECT list all return `WARNING 3673: Invalid hint identifier`. The working form is `SELECT /*+SYNTACTIC_JOIN*/` plus `JOIN /*+JTYPE(H)*/ table`; only then did `MERGEJOIN(inputs presorted)` become `JOIN HASH`. `PROJS` still returns WARNING 3673 even with the documented syntax — not supported on this 25.4 instance (to read a specific projection, query `SELECT ... FROM <schema>.<projection>` directly).

**6. Ignoring overlapping boundaries in a range join**
`BETWEEN b.lo AND b.hi` over `dim_band`'s `0-10, 10-20, ...` lets boundary values such as `amount = 10.00` match two bands, so `count(*)` is 200,200 instead of 200,000 (200 extra rows). The multiplication grows with the fact table; use half-open intervals or verify the dimension intervals are disjoint first.

**7. Judging speed by Cost alone, or extrapolating a single-node plan to multiple nodes**
`FORCE OUTER 1` raised Cost 35% while runtime fell 27%; conversely, none of the 10 shapes here produced `BROADCAST` or `RESEGMENT` and `DISTRIB(B,B)` returned `WARNING 6818` saying it was infeasible. A single-node Cost and plan cannot answer a multi-node network-cost question; verify on a 2+ node cluster or with real profiling.

**8. A `LEFT JOIN` subquery gets pruned when the SELECT list does not use its columns**
`SELECT count(*) FROM dim_customer c LEFT JOIN (SELECT cust_id, count(*) AS n FROM fact_orders GROUP BY cust_id) a ON c.cust_id = a.cust_id` produces an EXPLAIN with only `STORAGE ACCESS for c [Cost: 2, Rows: 2K (1 RLE)]`, plus: `EnableUniquenessOptimization is on`, `The following JGNodes/Tables have been pruned due to uniqueness guarantee:`, `Node 1 a (article_lab_join.fact_orders)`. Change the SELECT list to `c.cust_id, a.n` and the subquery really runs, with `JOIN MERGEJOIN(inputs presorted) [LeftOuter] [Cost: 542, Rows: 2K]`. Checking whether a LEFT JOIN runs by `count(*)` gives the false impression that it was eliminated.

(Also: for `LEFT JOIN fact_orders` with `SELECT count(*)`, the plan is `JOIN HASH [RightOuter] [Cost: 656, Rows: 200K]`, with the fact table `f` as outer. The optimizer rewrote the left outer join into a right outer join because `count(*)` does not care which side is null-extended; seeing `[RightOuter]` does not mean your SQL direction was wrong.)

---

## 7. Risks and recommendations

**You can do now (read-only, low risk)**

- Check a projection's segment key before guessing join strategy:
  ```sql
  SELECT projection_name, is_segmented, segment_expression
  FROM v_catalog.projections
  WHERE projection_schema = '<your schema>' ORDER BY 1;
  ```
- EXPLAIN checklist (read outside-in):
  1. Node name: `JOIN HASH`, `JOIN MERGEJOIN(inputs presorted)`, `JOIN (CROSS JOIN)`, `JOIN HASH [Semi]`, `[Anti]`.
  2. Condition type: `Join Cond` is equality; a lone `Join Filter` means non-equi, so watch for row multiplication.
  3. Modifiers: `(PUSHED GROUPING)`, `(SORT OUTPUT)`, `Runtime Filter: (SIP1(HashJoin|MergeJoin): column)`.
  4. Multi-node only: `Inner (BROADCAST)`, `Inner (RESEGMENT)`, `Execute on: All Nodes` (0 occurrences here).
  5. Cost and Rows last, and compare Rows with an actual `count(*)` — the three-table join estimated 1K while returning 200,000 rows.
- On a new table or before statistics exist, expect `(NO STATISTICS)` and every Rows at 10K; finish `ANALYZE_STATISTICS` before interpreting plans.
- To test a switch, use session-scoped `ALTER SESSION SET` and note the default for restoring; `SHOW` is not supported here — read defaults from `configuration_parameters`.
- `/*+SKIP_STATISTICS*/` quickly reproduces the no-statistics plan, but do not treat it as a production fix; it only pushes the optimizer back to 10K estimates.

**Changes requiring a window or approval**

- `ALTER TABLE ... FORCE OUTER <n>` is persistent DDL (the value in `v_catalog.tables.force_outer` stays away from 5), and needs `EnableForceOuter=1` (session or database) first; this test restored all values to 5. Practise at session scope first; applying it at database scope needs a change ticket.
- Queries using `SYNTACTIC_JOIN` / `JTYPE` / `DISTRIB` hints must be checked for SQL placement and version in the target environment; a misplaced hint only emits WARNING 3673 and silently keeps the old plan, so it is easy to believe it worked.
- Changing projection segmentation (for example to make the fact and dimension tables identically segmented on the join key) means rebuilding projections and needs volume assessment, a time window and a rollback plan. The benefit cannot be measured on this single node; do not use 22.1 vs 22.4 ms here as justification — the next article measures rebuild cost.
- Moving `PlanBiasHashjoin`, `PlanSortMergeJoin`, `DisableRangeJoin` and similar parameters to database scope has global impact; only session scope was tested here. Do not change global settings without a repeatable measured benefit.

**Explicitly not verified on this host**

1. `Inner (BROADCAST)` and `Inner (RESEGMENT)` nodes and their network transfer time (needs a 2+ node cluster).
2. `Execute on: All Nodes` and `EXPLAIN LOCAL` output (the single-node EXPLAIN here has neither line).
3. Whether `DISTRIB(L,R)`, `DISTRIB(R,B)` and similar hints change plans on a cluster that genuinely needs resegmentation/broadcast (here they returned WARNING 6818 or no change).
4. Merge join vs hash join performance at larger volumes; the fact table here has only 200,000 rows and the difference is in the 3–5 ms noise band.
5. `PROFILE` was not run; all timings are client-side `First fetch` from vsql `\timing on`, not server-side profiling.

---

## 8. References

- Vertica 25.4 Documentation — Joins: <https://docs.vertica.com/25.4.x/en/data-analysis/queries/joins/> (`Nested loop joins are not supported.`)
- Vertica 25.4 Documentation — Controlling join inputs: <https://docs.vertica.com/25.4.x/en/data-analysis/queries/joins/controlling-join-inputs/> (`force_outer` default 5, `EnableForceOuter`, `WARNING 7196`)
- Vertica 25.4 Documentation — Range joins: <https://docs.vertica.com/25.4.x/en/data-analysis/queries/joins/range-joins/>
- Vertica 25.4 Documentation — Data redistribution path: <https://docs.vertica.com/25.4.x/en/admin/managing-queries/query-plans/query-plan-information-and-structure/data-redistribution-path/> (`Inner (BROADCAST)` / `Inner (RESEGMENT)`)
- Vertica 25.4 Documentation — Identical segmentation: <https://docs.vertica.com/25.4.x/en/data-analysis/query-optimization/join-queries/identical-segmentation/>
- Vertica 25.4 Documentation — Hints: <https://docs.vertica.com/25.4.x/en/sql-reference/language-elements/hints/>
- Vertica 25.4 Documentation — DISTRIB hint: <https://docs.vertica.com/25.4.x/en/sql-reference/language-elements/hints/distrib/> (requires `SYNTACTIC_JOIN`, hint placed after JOIN)
- Vertica 25.4 Documentation — SKIP_STATISTICS hint: <https://docs.vertica.com/25.4.x/en/sql-reference/language-elements/hints/skip-statistics/>
