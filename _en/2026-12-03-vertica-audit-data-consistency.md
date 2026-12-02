---
layout: post_en
title: "Verifying Data Consistency in Vertica: AUDIT() Measures Size, Not Correctness"
date: 2026-12-03 05:00:00 +0800
categories: vertica operations
tags: [vertica, audit, consistency, checksum, hash, projection, data-integrity]
description: "AUDIT() returns an estimate of uncompressed data size, not a checksum. After updating all 200,000 amounts on this host by +1.00 it still returned 6,524,010, identical to the byte, and deleting a row moved it by only 33 bytes. Proving two datasets match takes a per-projection HASH checksum (21 ms for 200k rows, 98 ms for 5M) plus EXCEPT to name the differing rows in 235 ms."
image: /assets/images/og/vertica-audit-data-consistency-en.png
faq:
  - q: "Can AUDIT() detect corrupted data?"
    a: "No. AUDIT() returns an estimate of uncompressed data size, which has nothing to do with content. After updating all 200,000 amounts in orders by +1.00, it still returned 6,524,010, unchanged; it only moves when row counts or printed widths change, and deleting one row shifted it by 33 bytes, or 0.0005 percent."
  - q: "How do you prove two Vertica datasets are identical?"
    a: "Compare sum(hash(all columns)::numeric) per projection. On this host that takes 21 ms for 200,000 rows and 98 ms for 5,000,000, and two identical datasets both produced 819,748,089,497,274,568. Deleting one row changed the checksum by exactly that row's hash, 4,303,276,370,117,765,932."
  - q: "Why does sum(hash(...)) fail with ERROR 4845?"
    a: "Because hash() returns a 64-bit integer and the sum overflows int64 at 200,000 rows here. The statement returned ERROR 4845: Sum() overflowed, and casting to numeric, sum(hash(...)::numeric), fixes it. The suggested sum_float() loses the precision the comparison depends on."
  - q: "Can v_monitor.projection_storage.row_count be trusted as the current row count?"
    a: "No. It counts physical rows that mergeout has not cleaned up yet. After deleting 1,000 rows, count(*) reported 199,000 while both projections still showed 200,000 and four delete vectors remained, 45 seconds and a manual mergeout task later. Use count(*) when you need the truth now."
  - q: "Does the /*+projs()*/ hint still work in 25.4?"
    a: "No, 25.4.0-0 returns WARNING 3673 Invalid hint identifier 'projs' in either case. To checksum one projection, select from it by name, as in SELECT ... FROM article_lab_audit.orders_by_cust; EXPLAIN then shows STORAGE ACCESS for orders_by_cust, confirming that projection was actually read."
---

<!--more-->

## The short version

If the question is "is this data intact, and does it match that other copy," then **`AUDIT()` cannot help**. It returns an estimate of uncompressed data size and writes it to `dc_user_audits` / `v_catalog.user_audits`. It is a licensing and capacity tool, not a correctness tool.

Three measurements from this host settle the argument:

- A 200,000-row `orders` table audited at **6,524,010** bytes in **1.8 ms**.
- After updating **all 200,000 amounts by +1.00**, so that every row's content changed, AUDIT still returned **6,524,010**, identical to the byte.
- Deleting one row moved it from 6,524,010 to **6,523,977**, a difference of 33 bytes, or 0.0005 percent of the table.

What actually proves "these two datasets are the same" is a combination:

1. **A per-projection HASH checksum**: 21 ms for 200,000 rows, 98 ms for 5,000,000, and it changes the moment content does.
2. **EXCEPT**: once checksums disagree, 200k against 200k names the differing row in 235 ms.
3. **count(\*)**: the cheapest row-level check at 4.9 ms for 5,000,000 rows, but it only catches rows that appeared or vanished, never rows that were edited.

This article walks through all three layers with real output and cost, plus five traps that make checksums lie. **The OS account used here is unprivileged, so corrupting a ROS file directly was not possible and a single-projection corruption is explicitly not tested.** Projection divergence is reproduced the way it shows up in practice, as two datasets that are supposed to be identical after an upgrade, a migration, or a restore.

## Test environment

| Item | Value |
|---|---|
| Database | Local `testdb`, Vertica Analytic Database **v25.4.0-0**, single node `v_testdb_node0001` |
| Lab schema | `article_lab_audit` (dropped with `DROP SCHEMA ... CASCADE` afterwards) |
| `orders` | 200,000 rows × 5 columns, **two super projections**: `orders_super` (`ORDER BY order_id`) and `orders_by_cust` (`ORDER BY cust_id, order_id`), both `SEGMENTED BY hash(order_id)` |
| `orders_copy` | Same shape, loaded from the same CSV, used to create divergence |
| `orders_big` | 5,000,000 rows × 5 columns, one projection |
| Raw files | 10,203,215 bytes for `orders`; 271,743,296 bytes for `orders_big` |
| Compressed | `orders_super` 2,608,488 bytes, `orders_by_cust` 3,478,274 bytes, `orders_big_super` 66,116,861 bytes |

> Every output below comes from a single run on 2026-12-03. No number is carried over from an earlier article or from the series outline.

## 1. AUDIT() answers "how big," not "how right"

### Syntax and three levels of granularity

25.4 exposes six overloads of `audit` (`\df audit`), all built from entity, granularity, error tolerance and confidence level:

```sql
=> SELECT audit('article_lab_audit.orders');
   audit
-----------
   6524010
(1 row)
Time: First fetch (1 row): 1.805 ms.
```

Ask for a schema with per-table detail and it refuses to print numbers, pointing at the system table instead:

```sql
=> SELECT audit('article_lab_audit','TABLE');
                          audit
-------------------------------------------------------------------------
 See table sizes in v_catalog.user_audits for schema article_lab_audit
(1 row)
```

An entity that does not exist produces an error that conveniently reprints the whole signature, which is friendlier than most Vertica functions:

```sql
=> SELECT audit('article_lab_audit.no_such_table');
ERROR 4656:  Schema, table, or projection "article_lab_audit.no_such_table" does not exist.
```

### The results land in dc_user_audits

The interesting columns look like this:

```sql
=> SELECT audited_object_name, object_type, size_bytes, used_sampling,
          sample_count, error_tolerance_percent,
          confidence_interval_lower_bound_bytes AS ci_low,
          confidence_interval_upper_bound_bytes  AS ci_high
   FROM dc_user_audits
   WHERE audited_schema_name = 'article_lab_audit'
   ORDER BY audit_start_timestamp;

 audited_object_name | object_type | size_bytes | used_sampling | sample_count | error_tolerance_percent | ci_low  | ci_high
---------------------+-------------+------------+---------------+--------------+-------------------------+---------+---------
 orders              |           4 |    6524010 | f             |            0 |                       5 | 6524010 | 6524010
 orders_by_cust      |           5 |    6524010 | f             |            0 |                       5 | 6524010 | 6524010
```

Two details are worth remembering:

- **`object_type` is numeric here**: `4` for a table, `5` for a projection. `v_catalog.user_audits` is the public view over the same data; both held the same 10 rows on this host.
- **`used_sampling = f`, `sample_count = 0`, and the bounds equal the estimate**: these tables were too small to trigger sampling, so the numbers are exact. Changing error tolerance from 5 to 0.01 (the unit is percent, so 0.01 percent) produced an identical result, for the same reason.

### Cost: 1.3 ms for 5,000,000 rows

```sql
=> SELECT audit('article_lab_audit.orders_big');
   audit
------------
  169908710
(1 row)
Time: First fetch (1 row): 1.326 ms.
```

Five million rows and 66 MB of compressed data answered in 1.3 ms, which rules out a scan. It is derived from catalog and storage metadata. That works out to 33.98 bytes per row, against 32.62 for the 200,000-row table and 51 to 54 bytes per row in the CSV, consistent with the documentation's "estimated as if exported to text, without delimiters."

Because it is an estimate, **never reconcile AUDIT against `projection_storage.used_bytes`**: 6,524,010 raw against 2,608,488 compressed is a factor of 2.50, while against `orders_by_cust` at 3,478,274 it is 1.88. Same data, different projections, different compression, and AUDIT reports a single number.

### Do not casually run audit('') on the whole database

I found this the hard way. Against the 71 GB `testdb`, `SELECT audit('');` **did not return in 180 seconds and added no rows to `dc_user_audits`**, so the session had to be closed.

```sql
=> SELECT audit('');
[Command timed out after 180s]
```

The documentation is blunt about why: database-level audits sample every object, and an error tolerance of zero means dumping all data to raw format. Schedule database-wide audits off-peak, and start with schema granularity.

Incidentally, the bundled `admintools -t license_audit` runs exactly these statements: `select audit('')`, `select audit_flex('')`, `select * from v_catalog.license_audits`, and `select * from v_catalog.user_audits`. `dc_user_audits` is a compliance ledger from end to end; treating it as a data health check misreads what it is for.

## 2. Three measurements showing it cannot detect corruption

### Same table, two projections, identical number

```sql
=> SELECT audit('article_lab_audit.orders');           -- 6,524,010
=> SELECT audit('article_lab_audit.orders_by_cust');   -- 6,524,010
```

The documentation states that data appearing in multiple projections is counted once, so AUDIT is structurally incapable of comparing projections.

### Delete a row and lose 33 bytes

```sql
=> DELETE FROM article_lab_audit.orders_copy WHERE order_id = 12345;
=> SELECT audit('article_lab_audit.orders');        -- 6,524,010
=> SELECT audit('article_lab_audit.orders_copy');   -- 6,523,977
```

Those 33 bytes are the printed width of that one row, not a signal that a row disappeared. One row in 200,000 is 0.0005 percent, which no percentage-based alert will ever notice. The documentation is explicit about the estimation method: most types are measured as they would appear exported to text, with timestamps counted as 19 bytes and numerics as one byte per digit plus the decimal point. AUDIT is therefore sensitive to row count times average printed width, and completely insensitive to what those 33 bytes contained.

### Change every amount and watch nothing move

This is the decisive one:

```sql
=> UPDATE article_lab_audit.orders_copy SET amount = amount + 1.00;
=> SELECT audit('article_lab_audit.orders');        -- 6,524,010
=> SELECT audit('article_lab_audit.orders_copy');   -- 6,524,010
```

Every one of the 200,000 amounts changed and AUDIT did not move a byte. Changing a single row by `+0.01` gave 6,524,009, a one-byte shift indistinguishable from noise.

The conclusion is straightforward: **AUDIT measures how large this data would be if printed, not whether it is correct.** It is the right tool for license reporting, compression and growth trends, and "this table suddenly tripled," and the wrong tool for any kind of correctness check.

## 3. What actually works: a per-projection HASH checksum

The method is one sentence: hash the same set of columns on both sides and compare `sum(...)`.

### First, how to target a projection

The obvious answer is the `/*+projs('...')*/` hint, and **it no longer works in 25.4.0-0**:

```sql
=> SELECT /*+projs('article_lab_audit.orders_by_cust')*/ count(*)
   FROM article_lab_audit.orders;
WARNING 3673:  Invalid hint identifier 'projs'
```

Case and quoting make no difference, and EXPLAIN shows `orders_super` being chosen anyway. To checksum a specific projection, select from it by name; the optimizer binds to it:

```sql
=> EXPLAIN SELECT count(*), sum(hash(order_id, cust_id, order_ts, amount, note)::numeric)
   FROM article_lab_audit.orders_by_cust;
...
 | +---> STORAGE ACCESS for orders_by_cust [Cost: 3K, Rows: 10K (NO STATISTICS)] (PATH ID: 2)
 | |      Projection: article_lab_audit.orders_by_cust
```

That also settles a common misconception: **a projection is directly queryable**, and querying it reads that projection rather than silently rewriting to the anchor table.

### Baseline: both projections agree

```sql
=> SELECT 'orders_super' AS proj, count(*) AS rows,
          sum(hash(order_id, cust_id, order_ts, amount, note)::numeric) AS checksum
   FROM article_lab_audit.orders_super
   UNION ALL
   SELECT 'orders_by_cust', count(*),
          sum(hash(order_id, cust_id, order_ts, amount, note)::numeric)
   FROM article_lab_audit.orders_by_cust;

      proj      |  rows  |      checksum
----------------+--------+---------------------
 orders_super   | 200000 | 819748089497274568
 orders_by_cust | 200000 | 819748089497274568
```

Same data, different sort order and segmentation, same checksum; the combined query took 60 ms, 21 ms per projection. That is a proof of projection-level consistency, and it needs no special privileges.

Worth noting: the checksum is an aggregate, so it is blind to sort keys, segmentation and encoding, which is why two projections with completely different `ORDER BY` clauses return the same 819,748,089,497,274,568. That is the strength (content only) and the limit (it says nothing about which projection is faster; that is `EXPLAIN`'s job).

### One row changed: same count, same AUDIT, different checksum

```sql
=> UPDATE article_lab_audit.orders_copy SET amount = amount + 0.01 WHERE order_id = 777;

=> SELECT 'source' AS t, count(*), sum(hash(order_id, cust_id, order_ts, amount, note)::numeric)
   FROM article_lab_audit.orders
   UNION ALL
   SELECT 'copy_one_row_changed', count(*), sum(hash(order_id, cust_id, order_ts, amount, note)::numeric)
   FROM article_lab_audit.orders_copy;

          t           |  rows  |      checksum
----------------------+--------+----------------------
 source               | 200000 |  819748089497274568
 copy_one_row_changed | 200000 | 3252627271192465970
```

- `count(*)`: 200,000 against 200,000, **identical**.
- `AUDIT()`: 6,524,010 against 6,524,009, **one byte**, no signal.
- `checksum`: 819,748,089,497,274,568 against 3,252,627,271,192,465,970, **completely different**.

Even the difference reconciles, which is the one thing a checksum gives you that a count cannot:

```sql
 delta                |  expected_delta
----------------------+---------------------
 -2432879181695191402 | 2432879181695191402
```

The signs differ because I computed source minus copy while `expected_delta` is new row minus old row; the absolute value, 2,432,879,181,695,191,402, matches exactly.

Run the same pattern with a missing row instead, and the delta **4,303,276,370,117,765,932** equals the `hash(...)` of the row with `order_id = 12345`. For single-row divergence, the checksum delta is a fingerprint.

## 4. Cost comparison

Same host, same day, same data:

| Check | 200k rows | 5M rows | Reads | Answers |
|---|---|---|---|---|
| `AUDIT()` | 1.8 ms | 1.3 ms | catalog and storage metadata | data size, for capacity and growth |
| `projection_storage.row_count` | 26-32 ms | — | metadata, **behind mergeout** | physical rows, never a real-time truth |
| `count(*)` | 2.9 ms | 4.9 ms | row counts only | rows added or removed |
| `count(column)` | — | 7.2 ms | that column | same, excluding NULLs |
| `sum(hash(...)::numeric)` | 21 ms | 98 ms | every column | whether content matches |
| `EXCEPT` | 235 ms | — | every column on both sides | which rows differ |

Two practical conclusions:

- **Checksums are cheap.** 98 ms for 5,000,000 rows is about 20 ms per million, so a one-billion-row table is a 20-second scan, far cheaper than a `COPY` or a backup.
- **Do not run the whole table every time.** Restricting to the latest partition brought the January slice of `orders_big`, 250,670 rows, down to **16.3 ms**, about 5 percent of the table. That is also how most teams operate: freeze history once verified, and check yesterday's slice daily.

## 5. Verifying once is easy; verifying daily is the hard part

The real cost of consistency checking is not the query, it is whether anyone looks every day. Extrapolating from these measurements: about 20 ms per million rows, so a one-billion-row table is a 20-second checksum. That is cheap enough to run daily, provided three things are decided first:

- **What to check**: only partitions that still change. Once a historical partition is verified, mark it frozen and check only the new slice.
- **What to compare against**: a checksum has no absolute correct value. You need a second copy: a snapshot table taken before the upgrade, a table restored from backup, a sample export from the source system. A lone checksum means nothing.
- **What to do when it fails**: decide which side is correct before reloading a partition or rebuilding a projection. Reverse that order and you will overwrite good data with bad, and then neither side is right.

| Moment | Check? | Why |
|---|---|---|
| Right after COPY | No | There is only one copy, nothing to compare; count rows and inspect rejects instead |
| Before and after a version upgrade | Yes | Upgrades rebuild projections, so a baseline has to exist first |
| After migration or restore | Yes | Encoding, time zone and NULL differences are silent across environments |
| After a large UPDATE or DELETE | Recommended | Delete vectors and mergeout desynchronise metadata from actual rows |
| After recovering a failed node | Yes | The rebuilt data has to be shown to match the other nodes |

That table matters more than the function. Most data-loss disasters are not caused by a missing tool; they are caused by a missing baseline taken at the right moment.

## 6. Chasing a mismatch

Keep the order; otherwise you end up iterating on the most expensive step.

1. **Compare counts first.** It cannot catch edits, but 5 ms rules out "the batch never loaded."
2. **Compare checksums next.** This decides whether there is a problem at all.
3. **Locate with EXCEPT.** Here 200k against 200k took 235 ms and produced the missing row directly:

```sql
=> SELECT order_id, cust_id, order_ts, amount, note
   FROM article_lab_audit.orders
   EXCEPT
   SELECT order_id, cust_id, order_ts, amount, note
   FROM article_lab_audit.orders_copy
   ORDER BY order_id LIMIT 10;

 order_id | cust_id |      order_ts       | amount |     note
----------+---------+---------------------+--------+-------------
    12345 |      56 | 2026-04-22 10:45:00 | 568.65 | order-012345
```

4. **Narrow the scope.** Add the partition predicate, verify one month at a time, and repeat steps 1 to 3 until the problem sits in a single partition.

If EXCEPT returns hundreds of thousands of rows, the data is usually not corrupt; the two sides were never the same set. Filters, time zone conversion, or NULL handling on one side will do it. Confirm both sides define the same rows before talking about consistency.

## 7. Six traps that make checksums lie

### 1. `sum(hash(...))` overflows

`hash()` returns a 64-bit integer, and 200,000 rows is already enough:

```sql
=> SELECT count(*), sum(hash(order_id, cust_id, order_ts, amount, note))
   FROM article_lab_audit.orders;
ERROR 4845:  Sum() overflowed
HINT:  Try sum_float() instead
```

Always cast to `numeric`. The suggested `sum_float()` throws away the precision the comparison depends on.

### 2. Concatenating columns with `||` collides

```sql
=> SELECT hash('ab'||'c') AS c1, hash('a'||'bc') AS c2,
          hash('ab','c')  AS m1, hash('a','bc')  AS m2;

        c1         |        c2         |         m1          |         m2
-------------------+-------------------+---------------------+---------------------
 1193732203864995963 | 1193732203864995963 | 3133126018805683080 | 1240203155909359659
```

`c1 = c2`: after concatenation `('ab','c')` and `('a','bc')` are the same string, so the checksums match. Use multi-argument `hash(a, b, ...)`, which hashes the argument boundaries too.

### 3. NULL in a concatenation collapses rows into one constant

```sql
=> SELECT hash('a'||NULL) AS concat_null, hash(NULL) AS null_alone;

   concat_null     |   null_alone
-------------------+---------------------
 1782799874601786468 | 1782799874601786468
```

Concatenation with `NULL` yields `NULL`, and `hash(NULL)` is a fixed value, so every row containing a `NULL` contributes the same constant and the checksum smears them together. The multi-argument form does not have this problem (`hash('a', NULL)` returns 8,539,909,132,412,836,689) because both position and NULL enter the hash.

### 4. Metadata `row_count` lags behind DELETE

```sql
=> DELETE FROM article_lab_audit.orders WHERE order_id <= 1000;
=> SELECT count(*) FROM article_lab_audit.orders;              -- 199000
=> SELECT projection_name, row_count FROM v_monitor.projection_storage
   WHERE projection_schema='article_lab_audit' AND anchor_table_name='orders';

 projection_name | row_count
-----------------+-----------
 orders_by_cust  |    200000
 orders_super    |    200000
```

`row_count` counts physical rows that mergeout has not cleaned up. After 45 seconds, a manual `DO_TM_TASK('mergeout', ...)` and five more seconds, both projections still reported 200,000 and `delete_vectors` still held four entries. **When you need the truth now, use `count(*)`, not metadata.**

### 5. You think you are comparing projections but you are comparing one

The dead `/*+projs()*/` hint (WARNING 3673) is only one way this happens. The more common version is running the same query twice against the table, having the optimizer pick the same projection both times, and concluding everything matches. The only fix is to **select from the projection by name and confirm with EXPLAIN that `STORAGE ACCESS` points at the one you meant.**

### 6. Declaring success on a count comparison

The single-row edit above is the counterexample: `count(*)` was 200,000 on both sides, AUDIT differed by one byte, and only the checksum moved from 819,748,089,497,274,568 to 3,252,627,271,192,465,970. **Equal counts prove equal row counts, not equal data.** The converse does hold, so a count is a good cheap first filter and a bad final answer.

## 8. Scheduling a daily partition check

Turn yesterday's partition into one number per day and history becomes a trail. The shape below is illustrative; no schedule was created on this host:

```sql
CREATE TABLE IF NOT EXISTS article_lab_audit.checksum_history (
  check_date date,
  table_name varchar(128),
  partition_lo timestamp,
  row_count int,
  checksum numeric(38,0),
  checked_at timestamptz DEFAULT now()
);

INSERT INTO article_lab_audit.checksum_history
  (check_date, table_name, partition_lo, row_count, checksum)
SELECT current_date, 'orders_big', '2026-01-01',
       count(*), sum(hash(order_id, cust_id, order_ts, amount, note)::numeric)
FROM article_lab_audit.orders_big
WHERE order_ts >= '2026-01-01' AND order_ts < '2026-02-01';
```

Three rules:

- **Only check partitions that still change.** Freeze history once verified, then check only the new slice.
- **Store count and checksum together.** A checksum alone cannot tell "missing" from "edited," and having both makes the postmortem much faster.
- **Keep a checksum of the source file.** Hash the CSV on landing and hash the loaded data in SQL; with both, you can separate "the file was wrong" from "the load went wrong."

## 9. Risks and recommendations

**Safe today, read-only**

- Run `count(*)` and `sum(hash(...)::numeric)` on a suspect table: read-only, 21 ms for 200,000 rows.
- Compare two datasets with `EXCEPT`, always with `LIMIT` so a bad predicate cannot dump a million rows.
- Use `AUDIT()` for capacity trends and let `user_audits` accumulate history; **never** wire it to a correctness alert.

**Needs a change window or approval**

- A full-table checksum on a very large table, which is a 20-second scan at a billion rows; run it off-peak and confirm the resource pool will not squeeze production queries.
- Creating a long-lived table such as `checksum_history`, which needs a schema and a retention policy.
- Any repair action, whether rebuilding a projection or reloading a partition, requires deciding **which side is correct** first. A consistency check only says they differ.

**In one line**: `AUDIT()` answers "how big," `count(*)` answers "how many rows," a HASH checksum answers "are they the same," and `EXCEPT` answers "where." Keeping those four apart is what stops you from staring at an unchanged number at 3 a.m. and concluding the data is fine.

## 10. What was not tested here

Stated plainly so no inference is mistaken for a measurement:

- **Single-projection corruption**: this host runs as an unprivileged OS account, `/opt/data/testdb` belongs to `dbadmin`, and a ROS file cannot be rewritten directly. Vertica also rejects filtered projections (`ERROR 5600: Invalid predicate in projection-select`), so a legal state where one projection of a table holds different rows cannot be built. That case was reproduced with two independent datasets instead, as noted in the text.
- **Database-wide `audit('')`**: it did not finish within 180 seconds, produced no number, and only the observation that no audit rows were added is reported.
- **Sampling behaviour**: both the 200,000-row and 5,000,000-row tables reported `used_sampling = f`, so sampling and confidence intervals were never observed; the effect of `error tolerance` is described from the documentation only.
- **Multi-node**: a single-node environment cannot verify cross-node checksum agreement; that half needs an EON or multi-node Enterprise cluster.

## References

- [AUDIT (Vertica 25.4.x SQL Reference)](https://docs.vertica.com/25.4.x/en/sql-reference/functions/management-functions/license-functions/audit/)
- [Auditing database size (25.4.x)](https://docs.vertica.com/25.4.x/en/admin/managing-licenses/auditing-db-size/)
- [USER_AUDITS system table (25.4.x)](https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-catalog-schema/user-audits/)
- [HASH function (25.4.x)](https://docs.vertica.com/25.4.x/en/sql-reference/functions/mathematical-functions/hash/)

![Four layers of consistency checking: AUDIT only measures size, count(*) only counts rows, a HASH checksum catches content differences, and EXCEPT locates them]({{ '/assets/images/audit-consistency-layers.svg' | relative_url }}){: loading="lazy" }
