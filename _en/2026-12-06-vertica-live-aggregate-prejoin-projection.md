---
layout: post_en
title: "Live Aggregate Projections in Practice: Cutting GROUP BY from 54 ms to 4.7 ms"
date: 2026-12-06 05:00:00 +0800
categories: vertica performance
tags: [vertica, projection, live-aggregate, pre-join, group-by, refresh]
description: "On a two-million-row fact table, a live aggregate projection cut a 200-group GROUP BY from 54 ms to 4.7 ms while occupying only 2,268 bytes. But 25.4 accepts only SUM, MIN, MAX, and COUNT, rejecting AVG and DISTINCT at creation time, and pre-join projections were removed back in 9.2. This article shows the measured errors and plans, plus a denormalised-table-plus-LAP replacement that takes a join from 77.5 ms to 3.1 ms."
image: /assets/images/og/vertica-live-aggregate-prejoin-projection-en.png
faq:
  - q: "Do live aggregate projections actually make GROUP BY faster?"
    a: "Yes, but only for the aggregates they cover. On a 2,000,000-row table with 200 groups, the regular projection took 53.5–55.2 ms and the LAP took 4.6–4.9 ms, roughly 11x. The LAP holds 200 rows in 2,268 bytes; the super projection occupies 14,161,540 bytes."
  - q: "Why is my AVG query still slow?"
    a: "Because aggregate projections in 25.4 accept only SUM, MIN, MAX, and COUNT. Creating one with AVG returns ERROR 6369 (function ID 2100). Even when a LAP exists, a query containing AVG silently falls back to the super projection with Cost 6K and Rows 2M — no error at all."
  - q: "Can I still create a pre-join projection in 25.4?"
    a: "No. Pre-join projections were deprecated in 8.0 and removed in 9.2; the 25.4 CREATE PROJECTION documentation lists only standard, live aggregate, top-k, and UDTF projections. Creating one with a JOIN returns ERROR 9366, 'Projections must select data from only one table', and v_catalog.projections.is_prejoin is always f."
  - q: "Does a new LAP apply to existing data automatically?"
    a: "No. A newly created LAP over existing rows reports is_up_to_date=f and the optimiser ignores it until you run REFRESH('table'). Measured: 131.8 ms for 600,000 rows and 730 groups, 174.0 ms for 2,000,000 rows and 24 groups. Only after that does the plan switch from GROUPBY HASH to GROUPBY PIPELINED."
---

<!--more-->

## The short answer

A live aggregate projection (LAP) is not "a faster projection". It is the **result of a GROUP BY, stored ahead of time**. When a query matches, the engine reads 200 rows instead of two million.

Measured on a single node running `v25.4.0-0`, with 2,000,000 rows and 200 groups:

- Regular super projection: `53.5–55.2 ms`, plan `GROUPBY HASH`, 2M rows scanned.
- LAP: `4.6–4.9 ms`, plan `GROUPBY PIPELINED` with `STORAGE ACCESS ... (Rewritten LAP)`, 200 rows read.
- Storage: LAP `2,268 bytes`; super projection `14,161,540 bytes`.

There are three hard boundaries, and they explain most "I built one and nothing happened" cases:

1. Aggregate projections in 25.4 accept **only SUM, MIN, MAX, and COUNT**. AVG, STDDEV, and `COUNT(DISTINCT ...)` are rejected at creation time.
2. Add one predicate the LAP does not cover (say `WHERE qty > 5`) and the optimiser silently falls back to a full scan, with no error.
3. A new LAP over existing data must be refreshed first; until then `is_up_to_date=f` and the optimiser ignores it completely.

As for the **pre-join projection** in this series' title: it does not exist in 25.4. It was deprecated in 8.0 and removed in 9.2. This article shows the actual error messages and replaces it with a denormalised wide table plus a LAP, taking a join aggregate from 77.5 ms to 3.1 ms.

## Test environment

- Vertica Analytic Database `v25.4.0-0`, single-node Community Edition.
- Lab schema `article_lab_liveagg`, dropped with `DROP SCHEMA ... CASCADE` afterwards.
- Fact table `sales_fact`: 2,000,000 rows, columns `fact_id, sale_date, region_id, product_id, amount, qty`; 200 distinct `(region_id, product_id)` groups of 10,000 rows each.
- Loaded from a 60 MB CSV with `COPY ... DIRECT`; `Rows Loaded = 2000000`.

![Three gates a query must pass before it can read a live aggregate projection]({{ '/assets/images/lap-rewrite-gates.svg' | relative_url }}){: loading="lazy" }

## How it works: one row per group

A normal projection stores table rows. A LAP stores the rows produced by `GROUP BY`, along with the intermediate state of each aggregate:

```sql
CREATE PROJECTION article_lab_liveagg.sales_fact_agg AS
SELECT region_id, product_id,
       SUM(amount)  AS amount_sum,
       COUNT(*)     AS cnt,
       MIN(amount)  AS amount_min,
       MAX(amount)  AS amount_max
FROM article_lab_liveagg.sales_fact
GROUP BY region_id, product_id;
```

The catalog then marks it:

```sql
=> SELECT projection_name, is_aggregate_projection, aggregate_type, is_up_to_date
   FROM v_catalog.projections
   WHERE projection_schema='article_lab_liveagg';

 projection_name  | is_aggregate_projection | aggregate_type | is_up_to_date
------------------+-------------------------+----------------+--------------
 sales_fact_super | f                       |                | t
 sales_fact_agg   | t                       | GROUPBY        | t
```

`aggregate_type` only ever holds `GROUPBY`; `is_aggregate_projection=t` is what enables the rewrite.

Maintenance is not a scheduled job — it follows loads and deletes. After inserting 10,000 rows in a committed transaction, `SUM(amount_sum)` and `SUM(cnt)` immediately matched the base table's `SUM(amount)` and `COUNT(*)` (91,999,750 / 2,010,000). Deleting the same rows brought both back to 91,899,750 / 2,000,000, with `is_up_to_date` staying at `t` throughout.

## Step by step: from a full scan to 200 rows

### 1. Measure the baseline

```sql
=> SELECT region_id, product_id, SUM(amount), COUNT(*), MIN(amount), MAX(amount)
   FROM article_lab_liveagg.sales_fact GROUP BY 1,2;
```

Plan:

```
+-GROUPBY HASH (LOCAL RESEGMENT GROUPS) [Cost: 2K, Rows: 10K (NO STATISTICS)]
|  Aggregates: sum(sales_fact.amount), count(*), min(...), max(...)
|  Group By: sales_fact.region_id, sales_fact.product_id
| +---> STORAGE ACCESS for sales_fact [Cost: 2K, Rows: 10K]
| |      Projection: article_lab_liveagg.sales_fact_super
```

Three runs: `54.8 ms`, `53.5 ms`, `55.2 ms`.

### 2. Create the LAP

First, deliberately try AVG to see the 25.4 boundary:

```sql
=> CREATE PROJECTION article_lab_liveagg.sales_fact_avg AS
   SELECT region_id, product_id, AVG(qty)
   FROM article_lab_liveagg.sales_fact GROUP BY 1,2;

ERROR 6369:  Only SUM, MIN, MAX and COUNT are allowed in aggregate projections
HINT:  The aggregate function ID is 2100
```

Without AVG it succeeds, with a warning:

```
WARNING 4468:  Projection <article_lab_liveagg.sales_fact_agg> is not available for
query processing. Execute the select start_refresh() function to copy data into this projection.
```

### 3. Refresh the existing data

```sql
=> SELECT REFRESH('article_lab_liveagg.sales_fact');
```

Returns `[sales_fact] [refreshed] [scratch] [0] [0]`. On a 600,000-row table with 730 groups this step took `131.8 ms`; on the 2,000,000-row table with 24 monthly groups it took `174.0 ms`. Rows scanned drive the cost; group count only drives the output size.

### 4. Check the plan and the clock

```sql
=> SELECT region_id, product_id, SUM(amount), COUNT(*), MIN(amount), MAX(amount)
   FROM article_lab_liveagg.sales_fact GROUP BY 1,2;
```

```
+-GROUPBY PIPELINED [Cost: 2, Rows: 200 (ROW COUNT ONLY)]
|  Aggregates: sum(sales_fact_agg.amount_sum), count(*), min(...), max(...)
|  Group By: sales_fact_agg.region_id, sales_fact_agg.product_id
| +---> STORAGE ACCESS for article_lab_liveagg.sales_fact_agg (Rewritten LAP) [Cost: 1, Rows: 200]
```

Three runs: `4.9 ms`, `4.6 ms`, `4.7 ms` — about **11x**, with the cost estimate dropping from `2K` to `2`.

Even a `COUNT(*)` with no GROUP BY is rewritten:

```
+-GROUPBY NOTHING [Cost: 2, Rows: 1]
|  Aggregates: count(*)
| +---> STORAGE ACCESS for article_lab_liveagg.sales_fact_agg (Rewritten LAP) [Cost: 1, Rows: 200]
```

The LAP already stores `cnt` per group, so the table count is just `SUM(cnt)`.

## Limit 1: only four aggregate functions

The 26.3 documentation lists `SUM`, `MAX`, `MIN`, and `COUNT`; 25.4 behaves exactly the same:

| Expression | Result |
|---|---|
| `SUM(amount)` | accepted |
| `COUNT(*)`, `COUNT(col)` | accepted |
| `MIN`, `MAX` | accepted |
| `AVG(qty)` | `ERROR 6369`, function ID 2100 |
| `STDDEV_SAMP(amount)` | `ERROR 6369`, function ID 2160 |
| `COUNT(DISTINCT product_id)` | `ERROR 6232: DISTINCT Aggregates are not allowed in projection` |

The dangerous part is not the failed CREATE — it is that **queries keep running afterwards**:

```sql
=> SELECT region_id, product_id, AVG(qty)
   FROM article_lab_liveagg.sales_fact GROUP BY 1,2;
```

The plan falls back to the super projection:

```
+-GROUPBY HASH (LOCAL RESEGMENT GROUPS) [Cost: 6K, Rows: 10K]
|  Aggregates: sum_float(sales_fact.qty), count(sales_fact.qty)
| +---> STORAGE ACCESS for sales_fact [Cost: 5K, Rows: 2M]
```

No error, no warning, correct results — just slow. The only way to know whether the LAP was used is to look for `(Rewritten LAP)` in `EXPLAIN`.

### A workaround for DISTINCT

`COUNT(DISTINCT ...)` cannot go into a projection, but if the LAP is grouped more finely than the query, the query can still be rewritten. This LAP is keyed on `(region_id, product_id)`, so:

```sql
=> SELECT region_id, COUNT(DISTINCT product_id)
   FROM article_lab_liveagg.sales_fact GROUP BY 1;
```

```
+-GROUPBY PIPELINED [Cost: 3, Rows: 200]
|  Aggregates: count(DISTINCT sales_fact_agg.product_id)
|  Group By: sales_fact_agg.region_id
| +---> GROUPBY PIPELINED (LOCAL RESEGMENT GROUPS) [Cost: 2, Rows: 200]
| |      Group By: sales_fact_agg.region_id, sales_fact_agg.product_id
```

The outer node aggregates 200 rows a second time. That is the core design rule: **a LAP's GROUP BY may be finer than the query's, never coarser.**

## Limit 2: one extra predicate means a full scan

```sql
=> SELECT region_id, SUM(amount)
   FROM article_lab_liveagg.sales_fact WHERE qty > 5 GROUP BY 1;
```

```
+-GROUPBY HASH (LOCAL RESEGMENT GROUPS) [Cost: 6K, Rows: 10K]
| +---> STORAGE ACCESS for sales_fact [Cost: 5K, Rows: 2M]
| |      Projection: article_lab_liveagg.sales_fact_super
```

`qty` is not in the LAP, so the engine goes back to the base table. This is why LAPs suit fixed-dimension, fixed-aggregate reporting rather than ad-hoc exploration. If a predicate is permanent, build it into the LAP's GROUP BY instead of hoping the optimiser improvises.

## Limit 3: write amplification depends on group count

Loading the same 200,000 rows (`COPY ... DIRECT`) three times into each of three tables:

| Table | LAP granularity | Three load times |
|---|---|---|
| `t2_plain` | none | 108.2 / 88.8 / 85.4 ms |
| `t2_lap` | 200 groups | 119.2 / 99.4 / 100.4 ms |
| `t2_hi` | 200,000 groups (`fact_id`) | 151.7 / 131.0 / 130.7 ms |

The low-cardinality LAP costs about 14% extra; grouping by a near-unique key such as `fact_id` pushes that to **45%**, and the projection ends up as large as the base table with no benefit. The rule of thumb: **if the number of groups is the same order of magnitude as the number of rows, do not build a LAP.**

Storage, by contrast, is almost free:

| Projection | Rows | used_bytes | ROS count |
|---|---:|---:|---:|
| `sales_fact_super` | 2,010,000 | 14,161,540 | 2 |
| `sales_fact_agg` | 200 | 2,268 | 1 |
| `sales_fact_month` | 24 | 361 | 1 |

A LAP can group by expressions too. `date_trunc('month', sale_date)` worked, and the query was rewritten (`Group By: sales_fact_month.mon`, `Rows: 24`).

## Pre-join projections: gone since 9.2

This series' topic assumed both "special" projection types. The measurement says otherwise: **pre-join projections do not exist in 25.4.**

The 25.4 `CREATE PROJECTION` documentation lists exactly four types: standard, live aggregate, top-k, and UDTF. The 26.1 "Deprecated and removed functionality" page records `Prejoin projections` as **deprecated in 8.0, removed in 9.2**.

Trying to create one hits three errors in sequence:

```sql
-- fact-table FK nullable
=> CREATE PROJECTION ... AS SELECT ... FROM sales_pj s JOIN products p ON ...;
ERROR 5630:  Nullable FKs are not allowed in projection definition

-- after making the FK NOT NULL
ERROR 9366:  Projections must select data from only one table

-- trying a PREJOIN keyword
=> CREATE PROJECTION ... PREJOIN AS SELECT ...;
ERROR 4856:  Syntax error at or near "prejoin"
```

`v_catalog.projections` still carries an `is_prejoin` column, but the documentation states "Deprecated, always set to f", and it reads `f` here.

### The replacement: denormalise, then aggregate

Pre-join projections existed to avoid joining a dimension on every query. The 25.4 answer is to materialise the join into a wide table and put a LAP on top:

```sql
CREATE TABLE sales_dn(category varchar(20), amount numeric(12,2));

INSERT INTO sales_dn
SELECT p.category, s.amount
FROM sales_pj2 s JOIN products p ON s.product_id = p.product_id;

CREATE PROJECTION sales_dn_agg AS
SELECT category, SUM(amount) AS amount_sum, COUNT(*) AS cnt
FROM sales_dn GROUP BY category;
```

Measured on a 2.01-million-row fact table joined to a 50-row dimension:

- Join every time: `JOIN HASH` + `GROUPBY HASH`, `77.5–97.6 ms`.
- Wide table plus LAP: `GROUPBY PIPELINED` over 5 rows / 129 bytes, `3.1–3.2 ms` (10.2 ms on the first, cold read).

The price is ETL: dimension changes must be propagated into the wide table. For small, stable dimensions (product category, region) that is a bargain. For dimensions that change daily, join at query time or accept a scheduled lag.

## Common mistakes and anti-patterns

1. **Assuming AVG gets faster.** The CREATE fails with `ERROR 6369`, and the query silently scans the base table. Either store `SUM` and `COUNT` separately and divide in the query, or accept the fallback.
2. **Creating a LAP without refreshing it.** With `is_up_to_date=f` the optimiser ignores it and the plan does not change. Check `v_catalog.projections.is_up_to_date`, not merely that the projection exists.
3. **Building a LAP on a high-cardinality column.** `GROUP BY fact_id` adds 45% to load time, makes the projection as large as the table, and speeds nothing up.
4. **Expecting a LAP to accelerate any query.** One `WHERE qty > 5` sends it back to a 2M-row scan; a LAP only covers its own dimensions and aggregates.
5. **Expecting pre-join projections to work.** You get `ERROR 9366`, or `ERROR 5630` earlier; both the docs and the catalog treat it as history.

## Risks and recommendations

**Safe now (read-only, low risk)**

- Run `EXPLAIN` on reporting queries and look for `(Rewritten LAP)`. If it is missing, check in order: unsupported function, uncovered column, `is_up_to_date=f`.
- Compare `v_monitor.projection_storage` row counts and bytes between the LAP and the super projection to confirm the group count is sensible.
- Track existing LAP health through `v_catalog.projections.is_up_to_date`; "the projection exists" is not the same as "the projection is used".

**Requires change control**

- Adding a LAP changes the load path and write cost; avoid peak hours, and remember the initial `REFRESH` scans the whole table.
- Replacing a pre-join design with a wide table is a data-model change; ETL and backfill must be designed together.
- Before changing GROUP BY granularity, measure the group count. Groups close to the row count is an anti-pattern.

## References

- Vertica 25.4 `CREATE PROJECTION` (four projection types): <https://docs.vertica.com/25.4.x/en/sql-reference/statements/create-statements/create-projection/>
- Vertica 26.3 "Functions supported for live aggregate projections" (SUM / MAX / MIN / COUNT): <https://docs.vertica.com/26.3.x/en/data-analysis/data-aggregation/pre-aggregating-data-projections/live-aggregate-projections/functions-supported-live-aggregate-projections/>
- Vertica 26.1 "Deprecated and removed functionality" (pre-join projections: deprecated 8.0, removed 9.2): <https://docs.vertica.com/26.1.x/en/new-features/deprecated-and-removed-functionality/>
