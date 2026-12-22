---
layout: post_en
title: "Optimizer Toggles and Hints in Vertica: Steering the Plan Where You Want It"
date: 2026-12-23 05:00:00 +0800
categories: vertica performance
tags: [vertica, optimizer, hints, query-plan, configuration-parameters, explain]
description: "When the optimizer picks a poor plan, there are three levels of knobs: SQL hints, session-level parameters, and the root cause—statistics and projections. On a single-node testdb (v25.4.0-0), SET returns ERROR 5286 and you must use ALTER SESSION SET, which a new session forgets. DisableRangeJoin=1 changes JOIN (RANGE JOIN) to JOIN HASH, yet the 7-run median goes from 28.462 to 29.077 ms; DisableJoinCardCapping=1 inflates a 4-way self-join from Rows 200K to 200B and Cost 4K to 158M; SYNTACTIC_JOIN+JTYPE(H) swaps MERGEJOIN for JOIN HASH with median 16.962 → 17.928 ms. A CTAS table without statistics shows the root cause: ANALYZE_STATISTICS moves Rows from 10K to 200K."
image: /assets/images/og/vertica-optimizer-hints-toggles-en.png
faq:
  - q: "How do I change a Vertica optimizer parameter for just one session instead of the whole database?"
    a: "Use ALTER SESSION SET DisableRangeJoin = 1, not SET: SET DisableRangeJoin = 1 returned ERROR 5286 Unsupported SET option. After the ALTER SESSION, configuration_parameters.current_value changed from 0 to 1 and SHOW SESSION DisableRangeJoin showed 1, but a new session saw 0 again. Clear it with ALTER SESSION CLEAR PARAMETER DisableRangeJoin or PARAMETER ALL."
  - q: "Does setting DisableRangeJoin to 1 make a query faster?"
    a: "Not necessarily. On a 200,000-row fact table joined to an 8-row band table with non-overlapping ranges, EXPLAIN did change from JOIN (RANGE JOIN) to JOIN HASH (both Cost 1K), but the 7-run median went from 28.462 ms to 29.077 ms (+2.16%) and both returned 200,000 rows. The toggle proves the plan can be rewritten; it does not guarantee speed."
  - q: "What limit does DisableJoinCardCapping remove?"
    a: "By default the optimizer caps join cardinality estimates at a reasonable value: a 4-way self-join of four 200,000-row fact_orders aliases showed Rows 200K and Cost 4K at every JOIN HASH. Setting it to 1 produced estimates of 20M → 2B → 200B and Cost 158M. That query was only EXPLAINed, never run; a two-way CROSS JOIN of the 200K tables showed Rows 40B with the parameter on or off."
  - q: "Does a typo or unsupported hint make a query fail?"
    a: "No, it only warns and is ignored. BOGUS_HINT, PROJS and FORCE_OUTER returned WARNING 3673 Invalid hint identifier; DISTRIB without SYNTACTIC_JOIN also returned 3673; JTYPE(M) returned WARNING 6799 not feasible; DISTRIB(L,B)/(R,B) with SYNTACTIC_JOIN returned WARNING 6818 and was ignored. The query still runs, which makes it easy to believe the hint worked."
  - q: "Why does adding SKIP_STATISTICS make the plan look so bad?"
    a: "SKIP_STATISTICS deliberately makes the optimizer use minimal statistics: the same join went from Rows 200K and Cost 656 to Rows 10K and Cost 1K, marked (STATISTICS SKIPPED). That is exactly what you want for diagnosing missing statistics. The real fix is statistics: the CTAS fact_nostats table showed Rows 10K (NO STATISTICS) before ANALYZE_STATISTICS and Rows 200K after, matching the actual 200,000 rows."
---
<!--more-->

---

## 1. The short answer

"How do I get the optimizer to pick the plan I want?" is usually answered with "add a hint." But a hint belongs to one query; knowing what to change depends on how wide a blast radius you can accept. This article builds an `article_lab_opt` schema on testdb (Vertica Analytic Database v25.4.0-0, single node) and runs six optimizer parameters and four kinds of hints for real (measured 2026-12-23, Asia/Taipei).

| Operation | EXPLAIN change (measured) | Actual time / result (7-run median) |
|-----------|---------------------------|-------------------------------------|
| Baseline join `fact_orders JOIN dim_customer` | `JOIN HASH` Cost 656, Rows 200K | returned **200,000** rows |
| `DisableRangeJoin=1` | `JOIN (RANGE JOIN)` → `JOIN HASH`; both Cost 1K, Rows 200K | **28.462 → 29.077 ms** (+2.16%) |
| `DisableComplexJoinCondition=1` | OR join plan unchanged (Cost 44, Rows 200) | **28.439 → 29.356 ms** (+3.22%), 460 rows |
| `DisableJoinCardCapping=1` | 4-way self-join Rows **200K → 200B**, Cost **4K → 158M** | EXPLAIN only, **not executed** |
| `EnableAggressiveParallelJoins=0` | 3-way join plan unchanged (RANGE JOIN Cost 2K; JOIN HASH Cost 656) | **52.202 → 51.982 ms** (-0.42%), 200,000 rows |
| `ALTER SESSION SET DisableFlattenSubqueryBelowOuterJoins=1` | session level not allowed | **ROLLBACK 9389** (NODE / DATABASE only) |
| `/*+ SYNTACTIC_JOIN */` + `JTYPE(H)` | `MERGEJOIN(inputs presorted)` Cost 564 → `JOIN HASH` Cost 568 | **16.962 → 17.928 ms** (+5.70%), 2,000 rows |
| `/*+ SKIP_STATISTICS */` | Rows 200K → 10K, Cost 656 → 1K, marked `(STATISTICS SKIPPED)` | EXPLAIN only |
| `ANALYZE_STATISTICS` on a CTAS table | Rows 10K `(NO STATISTICS)` → 200K; Cost 632 → 656 | actual 200,000 rows |

In one sentence: **first confirm the parameter exists and at which level it can be set, then read the EXPLAIN shape, and finally benchmark the query.** Of the six parameters here, none made the query faster, but they exposed how the optimizer sees the world.

![Three layers of optimizer knobs: a SQL hint affects one query, ALTER SESSION affects the current session only, and fixing statistics is durable; all numbers are from this lab]({{ '/assets/images/optimizer-knobs-layers.svg' | relative_url }}){: loading="lazy" }

---

## 2. Lab environment

| Item | Value |
|------|-------|
| Database | `testdb`, Vertica Analytic Database **v25.4.0-0** |
| Node | Single node `v_testdb_node0001`, `node_state = UP` (1 row in `v_catalog.nodes`) |
| Lab schema | `article_lab_opt` (self-built; no DDL/DML against existing schemas; dropped with `DROP SCHEMA ... CASCADE`, afterwards both schema and table counts were 0) |
| Tool | `vsql-testdb`; timing from `\timing on` `First fetch (1 row)` in milliseconds |
| Tables | `dim_customer` 2,000 rows / 4,273 bytes (`hash(cust_id)`); `dim_band` 8 rows / 133 bytes (unsegmented); `fact_orders` 200,000 rows / 801,913 bytes (`hash(cust_id)`); `fact_nostats` built by `CREATE TABLE AS SELECT`, 200,000 rows |
| Statistics | The first three tables were analyzed with `ANALYZE_STATISTICS` (each returned 0); `fact_nostats` was intentionally left unanalyzed until 4.9 |

Data layout: `fact_orders.order_id` runs 1–200,000 and `cust_id = (i % 2000) + 1`; `dim_band` splits the 1–200,000 range into eight non-overlapping 25,000-row ranges (`lo`, `hi`). Every number, error message, and plan below comes from an actual run that day; no plans were simulated and no documentation examples were passed off as local output.

---

## 3. Core idea: three levels of knobs and their reach

### 3.1 SQL hints: attached to one query

The syntax is `/*+ hint-name [, hint-name ]... */` inside the SQL. In 25.4 the documented join hints include `SYNTACTIC_JOIN`, `DISTRIB`, `JTYPE`, `GBYTYPE` and `UTYPE`; general hints include `LABEL` and `SKIP_STATISTICS`. What this lab actually observed:

| Hint | Measured behavior |
|------|-------------------|
| `/*+ label(name) */` | Query succeeded and `v_monitor.query_requests.request_label` contained the name; `v_monitor.query_profiles` has no `label` column (querying it returned ERROR 2624) |
| `/*+ SKIP_STATISTICS */` | EXPLAIN showed `Optimizer Directives / SkipStats = true` and Rows became 10K `(STATISTICS SKIPPED)` |
| `/*+ SYNTACTIC_JOIN */` | EXPLAIN showed `SyntacticOptimizer = true`; it preserved written join order and enabled `JTYPE` |
| `JOIN /*+ JTYPE(H) */` | Successfully turned MERGEJOIN into JOIN HASH; `JTYPE(M)` on an equi-join returned WARNING 6799 and was ignored |
| `/*+ DISTRIB(L,B) */` without `SYNTACTIC_JOIN` | WARNING 3673 Invalid hint identifier 'DISTRIB'; with `SYNTACTIC_JOIN` it became WARNING 6818 not feasible (single node) |
| `/*+ PROJS(...) */`, `/*+ FORCE_OUTER(...) */`, `/*+ BOGUS_HINT(x) */` | All WARNING 3673 Invalid hint identifier; queries still ran |

Two lessons: a misspelled or misplaced hint **does not fail the query**, it only warns; and to see whether it changed anything, inspect the `Optimizer Directives` section and the Access Path, not just the SQL text.

### 3.2 Session parameters: reach = this connection

`configuration_parameters` is the first place to check. Six join/optimizer-related parameters exist here, with different `allowed_levels`:

```sql
=> SELECT parameter_name, current_value, default_value, allowed_levels, change_requires_restart
   FROM configuration_parameters
   WHERE parameter_name IN ('DisableComplexJoinCondition','DisableFlattenSubqueryBelowOuterJoins',
     'DisableJoinCardCapping','DisableRangeJoin','EnableAggressiveParallelJoins','EnableSyntacticOptimizer')
   ORDER BY parameter_name;
            parameter_name             | current_value | default_value |     allowed_levels      | change_requires_restart
---------------------------------------+---------------+---------------+-------------------------+-------------------------
 DisableComplexJoinCondition           | 0             | 0             | SESSION, USER, DATABASE | f
 DisableFlattenSubqueryBelowOuterJoins | 0             | 0             | NODE, DATABASE          | f
 DisableJoinCardCapping                | 0             | 0             | SESSION, USER           | f
 DisableRangeJoin                      | 0             | 0             | SESSION, USER           | f
 EnableAggressiveParallelJoins         | 1             | 1             | SESSION, USER, DATABASE | f
 EnableSyntacticOptimizer              | 0             | 0             | SESSION, USER           | f
```

`allowed_levels` is the most important column here: **`DisableFlattenSubqueryBelowOuterJoins` cannot be set at session level at all** (NODE, DATABASE only). The other five can be tested with `ALTER SESSION`, and none has `change_requires_restart = t`. Per the docs, precedence is USER > SESSION > NODE > DATABASE; the higher the level, the wider the impact. For experiments, only touch the narrowest level, SESSION.

### 3.3 Why `ALTER SESSION`, not `SET`

`SET` is SQL-standard syntax, but these Vertica parameters do not accept it. Three intuitive attempts failed:

```sql
=> SET DisableRangeJoin = 1;
ERROR 5286:  Unsupported SET option DisableRangeJoin
=> SHOW DisableRangeJoin;
ERROR 5287:  Unsupported SHOW option DisableRangeJoin
=> SELECT get_config_parameter('DisableRangeJoin');
ERROR 9388:  Cannot get configuration parameter DisableRangeJoin at DATABASE level; no value to return
```

The right way is `ALTER SESSION SET`; to read it back, supply the level or query the table:

```sql
=> ALTER SESSION SET DisableRangeJoin = 1;
ALTER SESSION
=> SELECT parameter_name, current_value, default_value FROM configuration_parameters
   WHERE parameter_name='DisableRangeJoin';
  parameter_name  | current_value | default_value
------------------+---------------+---------------
 DisableRangeJoin | 1             | 0
=> SELECT get_config_parameter('DisableRangeJoin','session') AS sess_val;
 sess_val
----------
 1
=> ALTER SESSION CLEAR PARAMETER DisableRangeJoin;
ALTER SESSION
```

`get_config_parameter` returns an empty string (not 0) when no session value is set. And `SELECT set_config_parameter('DisableRangeJoin','1')` without a level is treated as DATABASE level and fails:

```sql
=> SELECT set_config_parameter('DisableRangeJoin','1');
ERROR 9389:  Cannot set configuration parameter DisableRangeJoin at DATABASE level; aborting configuration change
```

That error is a guardrail: a database-wide change must be explicit, so a session experiment cannot turn global by accident. With `'session'` it succeeds: `SELECT set_config_parameter('DisableRangeJoin','1','session');` returned `Parameter set successfully`. Every toggle in this article used `ALTER SESSION` only; `ALTER SYSTEM`, `ALTER DATABASE`, and `ALTER NODE` were never executed.

---

## 4. Step-by-step lab

### 4.1 Create tables, load, analyze

```sql
CREATE SCHEMA article_lab_opt;
CREATE TABLE article_lab_opt.dim_customer (cust_id INT NOT NULL, tier VARCHAR(8), region VARCHAR(16), credit_limit INT)
  ORDER BY cust_id SEGMENTED BY HASH(cust_id) ALL NODES;
CREATE TABLE article_lab_opt.dim_band (lo INT NOT NULL, hi INT NOT NULL, band VARCHAR(8))
  ORDER BY lo UNSEGMENTED ALL NODES;
CREATE TABLE article_lab_opt.fact_orders (order_id INT NOT NULL, cust_id INT NOT NULL, amount NUMERIC(12,2), order_date DATE)
  ORDER BY order_id SEGMENTED BY HASH(cust_id) ALL NODES;
-- loaded with COPY ... FROM LOCAL '.../*.csv' DELIMITER ',' DIRECT
=> SELECT count(*) FROM article_lab_opt.fact_orders;   -- 200000
=> SELECT ANALYZE_STATISTICS('article_lab_opt.fact_orders');  -- 0
```

`v_monitor.projection_storage` confirmed: `dim_customer_super` 2,000 rows / 4,273 bytes, `dim_band_super` 8 rows / 133 bytes, `fact_orders_super` 200,000 rows / 801,913 bytes.

### 4.2 Parameter inventory and session isolation

Beyond the six rows in 3.2, setting two parameters in one `ALTER SESSION SET` statement (`DisableRangeJoin=1, DisableComplexJoinCondition=1`) succeeded, and `ALTER SESSION CLEAR PARAMETER ALL` returned both to 0. **Session isolation** was confirmed too: a session set `DisableRangeJoin=1` and saw `current_value=1`; after disconnecting, a fresh session saw **0**. So "I set it in my test connection, why doesn't my colleague see it?" is expected. Conversely, a DATABASE-level change affects every new connection and needs a change window.

### 4.3 DisableRangeJoin: RANGE JOIN becomes a hash join, but not faster

Query: `fact_orders` (200,000 rows) joined to `dim_band` (8 rows) with `BETWEEN`:

```sql
SELECT count(*) FROM article_lab_opt.fact_orders f
JOIN article_lab_opt.dim_band b ON f.order_id BETWEEN b.lo AND b.hi;
```

**Default (parameter 0):**

```
+-GROUPBY NOTHING [Cost: 1K, Rows: 1] (PATH ID: 1)
| +---> JOIN (RANGE JOIN) [Cost: 1K, Rows: 200K] (PATH ID: 2)
| |      Join Filter: (f.order_id >= b.lo) AND (f.order_id <= b.hi)
| | +-- Outer -> STORAGE ACCESS for f [Cost: 479, Rows: 200K] (PATH ID: 3)
| | |      Projection: article_lab_opt.fact_orders_super
| | +-- Inner -> STORAGE ACCESS for b [Cost: 34, Rows: 8] (PATH ID: 4)
| | |      Projection: article_lab_opt.dim_band_super
```

**After `ALTER SESSION SET DisableRangeJoin = 1;`**, EXPLAIN gains `EE Vertica Options / DISABLE_RANGE_JOIN`:

```
+-GROUPBY NOTHING [Cost: 2K, Rows: 1] (PATH ID: 1)
| +---> JOIN HASH [Cost: 1K, Rows: 200K] (PATH ID: 2)
| |      Join Filter: (f.order_id >= b.lo) AND (f.order_id <= b.hi)
| | +-- Outer -> STORAGE ACCESS for f [Cost: 479, Rows: 200K] (PATH ID: 3)
| | +-- Inner -> STORAGE ACCESS for b [Cost: 34, Rows: 8] (PUSHED GROUPING) (PATH ID: 4)
```

The shape really changed: `JOIN (RANGE JOIN)` became `JOIN HASH`, and the inner side gained `(PUSHED GROUPING)`, while both Cost were 1K and Rows 200K. Seven runs in one session (including the first):

| Run | 1st | 2nd | 3rd | 4th | 5th | 6th | 7th | Median | Min–Max |
|-----|-----|-----|-----|-----|-----|-----|-----|--------|---------|
| Default | 35.686 | 32.507 | 28.382 | 31.091 | 28.462 | 27.265 | 27.220 | **28.462 ms** | 27.220–35.686 |
| `DisableRangeJoin=1` | 29.850 | 29.077 | 31.939 | 30.761 | 29.076 | 28.028 | 28.819 | **29.077 ms** | 28.028–31.939 |

Both returned 200,000 rows. Disabling range join was 2.16% slower (within noise); on this uniformly distributed, non-overlapping 8-range data, the toggle bought nothing. Data shapes that favor `JOIN (RANGE JOIN)` (overlapping ranges, different selectivities) were not tested here, so do not generalize this to all workloads.

### 4.4 DisableJoinCardCapping: estimates explode from 200K to 200B

For a plain two-table join, default and `DisableJoinCardCapping=1` produced the exact same EXPLAIN (`JOIN HASH` Cost 656, Rows 200K). The difference appears on multi-level joins. Four aliases of `fact_orders` joined on `cust_id` (**EXPLAIN only, not executed**):

```sql
EXPLAIN SELECT count(*) FROM article_lab_opt.fact_orders a
JOIN article_lab_opt.fact_orders b ON a.cust_id=b.cust_id
JOIN article_lab_opt.fact_orders c ON a.cust_id=c.cust_id
JOIN article_lab_opt.fact_orders d ON a.cust_id=d.cust_id;
```

**Default** (all three JOIN HASH levels keep Rows at 200K):

```
+-GROUPBY NOTHING [Cost: 4K, Rows: 1] (PATH ID: 1)
| +---> JOIN HASH [Cost: 4K, Rows: 200K] (PATH ID: 2)
| | +-- Outer -> JOIN HASH [Cost: 3K, Rows: 200K] (PATH ID: 3)
| | | +-- Outer -> JOIN HASH [Cost: 1K, Rows: 200K] (PATH ID: 4)
```

**After `ALTER SESSION SET DisableJoinCardCapping = 1;`**, EXPLAIN adds `Opt Vertica Options / DISABLE_JOIN_CARD_CAPPING`, and the estimates multiply out:

```
+-GROUPBY NOTHING [Cost: 158M, Rows: 1] (PATH ID: 1)
| +---> JOIN HASH [Cost: 80M, Rows: 200B] (PATH ID: 2)
| | +-- Outer -> JOIN HASH [Cost: 799K, Rows: 2B] (PATH ID: 3)
| | | +-- Outer -> JOIN HASH [Cost: 9K, Rows: 20M] (PATH ID: 4)
```

That is Rows **200K → 20M → 2B → 200B** (1,000,000× the 200K baseline) and Cost **4K → 158M** (39,500×). This is the disaster-prevention cap: by default the optimizer will not let multi-join estimates grow without bound; disabling it makes the optimizer face the theoretical cardinality of four 200K tables self-joined on `cust_id`. As a control, a two-table `CROSS JOIN` was Cost 958, Rows **40B** both with the parameter off and on—so the cap is not a blanket ceiling on every join. The 4-way query was never executed; 200B rows cannot finish in reasonable time.

### 4.5 DisableComplexJoinCondition: the parameter exists, but two common shapes did not change

The docs put "complex join" in a fairly advanced semantics chapter (for example `CROSS COMPLEX JOIN`). I tested two common "complex condition" shapes. First, an `OR` join:

```sql
SELECT count(*) FROM article_lab_opt.dim_customer a
JOIN article_lab_opt.dim_customer b
  ON (a.cust_id = b.cust_id OR a.credit_limit = b.credit_limit)
WHERE a.cust_id <= 200 AND b.cust_id <= 200;
```

With the default and with `DisableComplexJoinCondition=1`, EXPLAIN was `JOIN HASH [Cost: 44, Rows: 200]` with `Join Filter: ((a.cust_id = b.cust_id) OR (a.credit_limit = b.credit_limit))` and 200-row outer/inner inputs. Both returned **460** rows; the 7-run median was **28.439 ms → 29.356 ms** (+3.22%). Second, a scalar-subquery cross join:

```sql
SELECT (SELECT max(amount) FROM article_lab_opt.fact_orders)
     + (SELECT max(credit_limit) FROM article_lab_opt.dim_customer);
```

Both plans were `JOIN (CROSS JOIN)` Cost 547, Rows 1, with no `COMPLEX` label and no change. **The conclusion stops there**: the parameter exists and allows SESSION/USER/DATABASE, but neither the OR join nor the scalar subquery showed any observable difference; whether other complex-join syntax triggers it was not verified here and is marked unconfirmed.

### 4.6 DisableFlattenSubqueryBelowOuterJoins: cannot set at session level

First, observe the default. A simple subquery with no aggregate or GROUP BY under a LEFT JOIN:

```sql
EXPLAIN SELECT count(*) FROM article_lab_opt.dim_customer c
LEFT JOIN (SELECT cust_id, amount FROM article_lab_opt.fact_orders) s
  ON c.cust_id = s.cust_id;
```

By default the optimizer flattens it away: no subquery node remains, only a `STORAGE ACCESS` to `fact_orders_super`:

```
+-GROUPBY NOTHING [Cost: 696, Rows: 1] (PATH ID: 1)
| +---> JOIN HASH [RightOuter] [Cost: 656, Rows: 200K] (PATH ID: 2)
| |      Join Cond: (c.cust_id = fact_orders.cust_id)
| | +-- Outer -> STORAGE ACCESS for fact_orders [Cost: 479, Rows: 200K] (PATH ID: 3)
| | +-- Inner -> STORAGE ACCESS for c [Cost: 17, Rows: 2K] (PATH ID: 4)
```

But this parameter **cannot be turned off at session level**:

```sql
=> ALTER SESSION SET DisableFlattenSubqueryBelowOuterJoins = 1;
ROLLBACK 9389:  Cannot set configuration parameter DisableFlattenSubqueryBelowOuterJoins at SESSION level; aborting configuration change
```

`configuration_parameters.allowed_levels` says `NODE, DATABASE`. Under this run's rule of session-level settings only, **the toggled behavior is unmeasured**; testing it requires a NODE or DATABASE change window and approval. That is also a good illustration that some parameters are not available as a temporary workaround.

### 4.7 EnableAggressiveParallelJoins: no visible difference on one node

Setting the default 1 to 0 on a three-table join (`fact_orders` joins `dim_customer`, then `BETWEEN` joins `dim_band`) gave identical EXPLAIN: `JOIN (RANGE JOIN)` Cost 2K with an inner `JOIN HASH` Cost 656. The 7-run median was **52.202 ms (default 1) → 51.982 ms (set 0)**, a -0.42% difference, both returning 200,000 rows. The two-table baseline join also stayed Cost 656, Rows 200K. A single node has no cross-node parallel join to observe, so **multi-node behavior is unmeasured here**; the documented purpose is to enable parallel joins in more places at the cost of more resource consumption. Decide whether to disable it with a multi-node, concurrent workload, not a single-node EXPLAIN.

### 4.8 Hints tested: label, SKIP_STATISTICS, JTYPE

**label**: after `SELECT /*+ label(opt_label_demo) */ ...`:

```sql
=> SELECT request_label, success FROM v_monitor.query_requests WHERE request_label='opt_label_demo';
  request_label  | success
-----------------+---------
 opt_label_demo  | t
```

Tracking test queries means querying `query_requests.request_label`; `query_profiles` has no `label` column (`WHERE label=...` returned ERROR 2624 Column "label" does not exist).

**SKIP_STATISTICS**:

```sql
EXPLAIN SELECT /*+ SKIP_STATISTICS */ count(*) FROM article_lab_opt.fact_orders f
JOIN article_lab_opt.dim_customer c ON f.cust_id=c.cust_id;
```

```
Optimizer Directives
----------------------
SkipStats = true

+-GROUPBY NOTHING [Cost: 1K, Rows: 1 (STATISTICS SKIPPED)] (PATH ID: 1)
| +---> JOIN HASH [Cost: 1K, Rows: 10K (STATISTICS SKIPPED)] (PATH ID: 2)
| | +-- Outer -> STORAGE ACCESS for f [Cost: 604, Rows: 10K (STATISTICS SKIPPED)] (PATH ID: 3)
| | +-- Inner -> STORAGE ACCESS for c [Cost: 604, Rows: 10K (STATISTICS SKIPPED)] (PATH ID: 4)
```

Compared with the normal plan (Cost 656, Rows 200K; f 200K and c 2K), both tables are treated as 10K. This is a **diagnostic** for missing statistics, not a performance fix.

**SYNTACTIC_JOIN + JTYPE(H)**: the query whose inputs are grouped and sorted defaults to `JOIN MERGEJOIN(inputs presorted)` (Cost 564, Rows 2K). With `/*+ SYNTACTIC_JOIN */` and `JOIN /*+ JTYPE(H) */`:

```
+-GROUPBY NOTHING [Cost: 570, Rows: 1] (PATH ID: 1)
| +---> JOIN HASH [Cost: 568, Rows: 2K] (PATH ID: 2)
```

EXPLAIN shows `Optimizer Directives / SyntacticOptimizer = true`, and the subqueries no longer use `GROUPBY HASH (SORT OUTPUT)`. Both return 2,000 rows, but the 7-run median went from **16.962 ms to 17.928 ms** (+5.70%): forcing a hash join was not faster. `JTYPE(M)` on an equi-join is rejected: `WARNING 6799: Hint JType(M) is not feasible and will be ignored`.

**Other hint warnings** (actual output):

```sql
/*+ BOGUS_HINT(x) */                → WARNING 3673: Invalid hint identifier 'BOGUS_HINT'
/*+ PROJS('fact_orders_super') */   → WARNING 3673: Invalid hint identifier 'PROJS'
/*+ FORCE_OUTER(f,1) */             → WARNING 3673: Invalid hint identifier 'FORCE_OUTER'
/*+ DISTRIB(B,B) */ (no SYNTACTIC_JOIN)  → WARNING 3673: Invalid hint identifier 'DISTRIB'
/*+ DISTRIB(L,B) */ (with SYNTACTIC_JOIN) → WARNING 6818: Input operations specified for Hint Distrib(L,B) is not feasible and will be ignored
/*+ DISTRIB(R,B) */ (with SYNTACTIC_JOIN) → WARNING 6818: Input operations specified for Hint Distrib(R,B) is not feasible and will be ignored
```

WARNING 6818 is expected on a single node (there is no second node to distribute to); the docs also state that DISTRIB requires SYNTACTIC_JOIN and ANSI join syntax. `FORCE_OUTER` is not a hint: the documented mechanism is the `EnableForceOuter` parameter plus `ALTER TABLE ... FORCE OUTER`. No table was altered here; only the bad-hint error message is recorded.

### 4.9 Root cause: without statistics, every knob is tape

Inside the lab, a CTAS table with no statistics:

```sql
CREATE TABLE article_lab_opt.fact_nostats AS SELECT * FROM article_lab_opt.fact_orders;
EXPLAIN SELECT count(*) FROM article_lab_opt.fact_nostats f
JOIN article_lab_opt.dim_customer c ON f.cust_id=c.cust_id;
```

Before statistics:

```
+-GROUPBY NOTHING [Cost: 637, Rows: 1 (NO STATISTICS)] (PATH ID: 1)
| +---> JOIN HASH [Cost: 632, Rows: 10K (NO STATISTICS)] (PATH ID: 2)
| | +-- Outer -> STORAGE ACCESS for f [Cost: 604, Rows: 10K (NO STATISTICS)] (PATH ID: 3)
| | +-- Inner -> STORAGE ACCESS for c [Cost: 17, Rows: 2K] (PATH ID: 4)
```

```sql
=> SELECT ANALYZE_STATISTICS('article_lab_opt.fact_nostats');
 ANALYZE_STATISTICS
--------------------
                  0
```

After statistics:

```
+-GROUPBY NOTHING [Cost: 735, Rows: 1] (PATH ID: 1)
| +---> JOIN HASH [Cost: 656, Rows: 200K] (PATH ID: 2)
| | +-- Outer -> STORAGE ACCESS for f [Cost: 479, Rows: 200K] (PATH ID: 3)
| | +-- Inner -> STORAGE ACCESS for c [Cost: 17, Rows: 2K] (PATH ID: 4)
```

Rows corrected from 10K to 200K (actual `count(*)` = 200,000), Cost 632 → 656. That is more fundamental than any hint: when the optimizer does not even know the table has 200,000 rows, every downstream decision—join choice, broadcast or not, resource estimates—is built on wrong numbers. The `SKIP_STATISTICS` result in 4.8 proves the same point from the other direction.

---

## 5. Cost and timing analysis

All four executed experiments, seven runs each (same session, same data, no delete/reload in between):

| Scenario | Default median | Toggled median | Change | Rows returned |
|----------|----------------|----------------|--------|---------------|
| Range join: `DisableRangeJoin=0 → 1` | 28.462 | 29.077 | +2.16% | 200,000 |
| OR join: `DisableComplexJoinCondition=0 → 1` | 28.439 | 29.356 | +3.22% | 460 |
| 3-way join: `EnableAggressiveParallelJoins=1 → 0` | 52.202 | 51.982 | -0.42% | 200,000 |
| Merge→Hash: default vs `SYNTACTIC_JOIN+JTYPE(H)` | 16.962 | 17.928 | +5.70% | 2,000 |

Observations:

1. **A different plan is not automatically a faster plan.** Both the range-join toggle and JTYPE(H) genuinely changed the EXPLAIN node names, yet neither reduced time. The data here is small (200K rows, 0.8 MB projection), so differences are a few milliseconds; to validate a hint, measure at target volume and concurrency, not just EXPLAIN.
2. **Cost is relative, not seconds.** JTYPE(H) had a higher join Cost (568 vs 564) and was slower on average (17.928 vs 16.962 ms); the range toggle had the same Cost (1K) but was 2.16% slower. Cost ranks candidate plans; it is not a stopwatch.
3. **Estimates are shaped by the cap.** The default 4-way self-join plan kept Rows at 200K, while disabling the cap produced 200B. When estimating memory risk, remember the default cap; and do not treat uncapped estimates as actual cardinalities.
4. **A session toggle lasts only one connection.** That is safe (other sessions are unaffected and a new connection reverts), but an application must reset it on every new connection or behavior will be inconsistent. If a setting must persist, go through the DATABASE/NODE change process rather than stuffing `ALTER SESSION` into every connection.

---

## 6. Common mistakes and anti-patterns

| Symptom | Real cause | Fix |
|---------|-----------|-----|
| `SET DisableRangeJoin = 1` returns ERROR 5286 Unsupported SET option | These parameters are not supported by SQL `SET` | Use `ALTER SESSION SET DisableRangeJoin = 1;` |
| `SHOW DisableRangeJoin` returns ERROR 5287 Unsupported SHOW option | Wrong syntax | Use `SHOW SESSION DisableRangeJoin;` or query `configuration_parameters` |
| `get_config_parameter('X')` returns ERROR 9388 | Omitting level reads DATABASE level, and there is no value there | Pass `'session'`, or read `configuration_parameters.current_value` |
| `set_config_parameter('X','1')` returns ERROR 9389 | Omitting level means change DATABASE | Pass `'session'`; database-wide changes need a change process |
| Assuming `DisableFlattenSubqueryBelowOuterJoins` can be set per session | `allowed_levels` is NODE, DATABASE; measured ROLLBACK 9389 | Plan a NODE/DATABASE change window instead of forcing it in a test session |
| Thinking a hint took effect | Misspelled or unsupported hints only emit WARNING 3673/6799/6818 and the query runs | Check `Optimizer Directives`, the Access Path, and `SHOW WARNINGS`; compare EXPLAIN before and after |
| Expecting `/*+ PROJS(...) */` to pick a projection | In 25.4 it measured WARNING 3673 Invalid hint identifier 'PROJS' | Query the projection directly with `SELECT ... FROM schema.projection`, or redesign projections |
| Expecting `/*+ DISTRIB(B,B) */` to force broadcast | Requires `SYNTACTIC_JOIN`; even then a single node returns WARNING 6818 not feasible | Validate with EXPLAIN on a 2+ node cluster; do not expect distributed join behavior on one node |
| Using `SKIP_STATISTICS` as a performance fix | It deliberately ignores statistics: Rows 10K, Cost 1K | Use as a diagnostic; fix with `ANALYZE_STATISTICS` |
| Assuming lower Cost means faster | Range join had equal Cost 1K; JTYPE(H) had higher Cost but was slower; Cost is a model | Run 7 times on the same data and concurrency, take the median |
| Actually running the 4-way self-join with `DisableJoinCardCapping=1` | Estimated Rows 200B, Cost 158M; may exhaust resources | EXPLAIN only; constrain or shrink data first |
| Looking for a `label` column in `query_profiles` | In 25.4 the label lives in `v_monitor.query_requests.request_label`; `query_profiles` has no such column | Query `query_requests`; `query_profiles.identifier` is not the label |

---

## 7. Risks and recommendations

**Safe now (read-only / low risk)**

* Check `configuration_parameters.allowed_levels`, `default_value`, and `change_requires_restart` first to confirm the parameter exists and is session-settable.
* Experiment with `ALTER SESSION SET ...` on one connection; clear with `ALTER SESSION CLEAR PARAMETER ...` or simply disconnect; confirm with `SHOW SESSION <param>`.
* Put `/*+ label(name) */` on every experiment query and find it later with `SELECT ... FROM v_monitor.query_requests WHERE request_label='name'`.
* For any hint or parameter change, compare the Access Path, `EE Vertica Options`, `Opt Vertica Options`, and `Optimizer Directives` in EXPLAIN, then run multiple times and use the median. All four toggles here failed to speed things up—that is a valid result.
* Use `/*+ SKIP_STATISTICS */` as a "what does missing statistics look like?" check: if adding it changes the plan significantly, go back and check whether `ANALYZE_STATISTICS` has run and is current.

**Needs change control (window / approval)**

* `ALTER DATABASE`, `ALTER NODE`, and `ALTER USER` settings affect other sessions or the cluster; in particular `DisableFlattenSubqueryBelowOuterJoins` is NODE/DATABASE only, so schedule a window, define the `CLEAR` rollback, and verify from a new connection.
* Before putting hints in production SQL, confirm they cannot be silently defeated by a version or statistics change: `PROJS` only warns in 25.4, and `JTYPE(M)` can be ignored for feasibility. Code that depends on hints must tolerate hints being ignored.
* The durable order remains: **fix statistics or projection design first; then consider a hint or session parameter.** Here `fact_nostats` moved from Rows 10K to 200K after `ANALYZE_STATISTICS`, more directly than any join toggle.
* Document and retest: if the team decides to use a hint on a query, store the EXPLAIN and timing evidence and rerun after upgrades or large loads. Do not treat "it was faster last month" as a permanent guarantee.

---

## 8. References

* [Hints (Vertica 25.4)](https://docs.vertica.com/25.4.x/en/sql-reference/language-elements/hints/)
* [LABEL hint (Vertica 25.4)](https://docs.vertica.com/25.4.x/en/sql-reference/language-elements/hints/label/)
* [SKIP_STATISTICS hint (Vertica 25.4)](https://docs.vertica.com/25.4.x/en/sql-reference/language-elements/hints/skip-statistics/)
* [SYNTACTIC_JOIN hint (Vertica 25.4)](https://docs.vertica.com/25.4.x/en/sql-reference/language-elements/hints/syntactic-join/)
* [JTYPE hint (Vertica 25.4)](https://docs.vertica.com/25.4.x/en/sql-reference/language-elements/hints/jtype/)
* [DISTRIB hint (Vertica 25.4)](https://docs.vertica.com/25.4.x/en/sql-reference/language-elements/hints/distrib)
* [ALTER SESSION (Vertica 25.4)](https://docs.vertica.com/25.4.x/en/sql-reference/statements/alter-statements/alter-session/)
* [Configuration parameters (Vertica 25.4)](https://docs.vertica.com/25.4.x/en/sql-reference/config-parameters/)
* [Configuration parameter management (Vertica 25.4)](https://docs.vertica.com/25.4.x/en/admin/configuring-db/config-parameter-management/)
* [Collecting database statistics (Vertica 25.4)](https://docs.vertica.com/25.4.x/en/admin/collecting-db-statistics)
