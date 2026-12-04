---
layout: post_en
title: "When COPY Fails: REJECTED Rows, Exceptions Tables, and Recovery"
date: 2026-12-05 05:00:00 +0800
categories: vertica data-load
tags: [vertica, copy, data-load, rejected, exceptions, rejectmax, error-handling]
description: "Vertica's COPY allows unlimited exceptions when REJECTMAX is omitted: a 1,000-row file with 2 bad rows returned Rows Loaded 998, exit code 0, and not one warning — NOT NULL violations behave the same way. Use ABORT ON ERROR for all-or-nothing (ERROR 2035, 0 rows), or REJECTMAX to cap rejections (exceeding it rolls back the whole load, ERROR 7293, 0 rows), and capture evidence with REJECTED DATA AS TABLE. Writing 200 exceptions during a 200,000-row load cost 220-223 ms, indistinguishable from writing none: the expense is not the exception log, it is never noticing the missing rows."
image: /assets/images/og/vertica-copy-error-handling-rejected-en.png
faq:
  - q: "Why did COPY finish successfully when it loaded bad data?"
    a: "Because with no REJECTMAX, Vertica permits an unlimited number of exceptions — the documentation states that omitting it, or setting it to 0, means unlimited. On this host a 1,000-row file with 2 bad rows returned Rows Loaded 998, exit code 0, and no message at all. Replacing those two rows with NOT NULL violations loaded 18 of 20 rows, also silently."
  - q: "Does REJECTMAX 5 stop at the fifth bad row and keep what it already loaded?"
    a: "No — it rolls the whole load back. With 1,000 rows and 2 bad rows (line 250 and 700) and REJECTMAX 1, the first bad row consumed the quota and the second ended the load with ERROR 7293 'COPY: [1] records have been rejected'; the target table held 0 rows. REJECTMAX 5 returned 998 rows because 2 is below the cap."
  - q: "What is the difference between the exceptions file and the REJECTED file?"
    a: "The exceptions file is for humans: one line per rejected row with the file name, record number and reason, such as 'Input record 250 has been rejected (Invalid numeric format 'abc' for column 3 (amount))' — 417 bytes for 2 rows. The REJECTED file keeps only the raw data lines, 64 bytes for 2 rows, so it can be fed back to COPY but carries no reason. For querying, REJECTED DATA AS TABLE creates a 10-column table with row_number, batch_number and rejected_reason."
  - q: "How do I reload only the failed rows without duplicating the batch?"
    a: "Keep the bad rows with REJECTED DATA AS TABLE, fix them, COPY that small file, then MERGE into the target. On this host: 998 rows loaded, 2 fixed rows reloaded, ending at 1,000 rows, 1,000 distinct IDs and sum(amount) 49,396.00 — exactly the expected total from the source formula. Re-running the same file twice also stayed at 1,000 rows because MERGE matches on sale_id."
  - q: "Does a failed COPY destroy everything earlier in the same transaction?"
    a: "No. Inside an explicit transaction, an INSERT of 1 row survived a failing COPY (ERROR 2035), count(*) still returned 1, and the COMMIT kept it. A failed COPY rolls back only its own work and does not put the transaction into an aborted state — the opposite of PostgreSQL's behaviour."
  - q: "Will a primary key stop COPY from loading the same file twice?"
    a: "No. Two consecutive loads of the same 1,000-row file into a table declared with a primary key both reported Rows Loaded 1000, leaving 2,000 rows but only 1,000 distinct sale_id values. In Vertica the primary key is a declaration for the optimizer and MERGE, not a load-time deduplication constraint."
---

<!--more-->

## The short version

Most people assume `COPY` fails when it meets bad data. The measurement says otherwise: **default COPY does not fail, it quietly discards the bad rows.**

One 1,000-row CSV with two problems (an amount of `abc`, and one row with an extra field) produces these results:

| Form | Response | Rows actually in the table |
|---|---|---|
| No `REJECTMAX` | `Rows Loaded 998`, exit 0, no message | 998 |
| `REJECTMAX 0` | same | 998 |
| `ABORT ON ERROR` | `ERROR 2035` (Input record 4 … Too many columns found) | 0 |
| `REJECTMAX 1` | `ERROR 7293` (`COPY: [1] records have been rejected`) | 0 |
| `REJECTMAX 5` | `Rows Loaded 998`, no message | 998 |

In other words, **only "no cap" and "cap above the number of bad rows" succeed, and success never mentions the two missing rows.** Keeping evidence requires adding `EXCEPTIONS`, `REJECTED DATA` or `REJECTED DATA AS TABLE` yourself.

This article runs all four strategies, three evidence formats, the transaction boundaries, and a "reload only the broken batch" recovery, and every number comes from execution on `testdb` on 2026-12-05.

## Test environment

| Item | Value |
|---|---|
| Database | Local `testdb`, Vertica Analytic Database **v25.4.0-0**, single node `v_testdb_node0001` |
| Lab schema | `article_lab_copy` (dropped with `CASCADE` at the end) |
| Target table | `(sale_id int NOT NULL, region varchar(16) NOT NULL, amount numeric(10,2), sale_ts timestamp)` |
| Test files | `/tmp/opencode/copylab/`: 1,000 clean rows, a 2-bad-row variant, a column-count mismatch, NOT NULL violations, invalid UTF-8, CRLF, and a 200,000-row file |
| Observation | `vsql` exit code, `Rows Loaded`, `EXCEPTIONS` / `REJECTED` files, `REJECTED DATA AS TABLE`, `v_monitor.load_streams` |

## 1. What the four strategies actually do

### Strategy 1: specify nothing — unlimited exceptions, silent loss

```sql
=> COPY article_lab_copy.t_def2 FROM LOCAL '/tmp/opencode/copylab/bad_two.csv' DELIMITER ',';
 Rows Loaded
-------------
         998
(1 row)
```

Exit code 0, not a single `WARNING`. The table really holds 998 rows:

```sql
=> SELECT count(*) AS rows, min(sale_id) AS lo, max(sale_id) AS hi
   FROM article_lab_copy.t_def2;
 rows | lo |  hi
------+----+------
  998 |  1 | 1000
```

`min = 1` and `max = 1000` make it look like the whole range arrived, but rows 250 and 700 are absent:

```sql
=> SELECT sale_id FROM (SELECT 250 AS sale_id UNION ALL SELECT 700) g
   WHERE NOT EXISTS (SELECT 1 FROM article_lab_copy.t_def2 t WHERE t.sale_id = g.sale_id);
 sale_id
---------
     250
     700
```

This is not a bug; it is the documented default: **"If you do not specify a value for REJECTMAX, or if the value is 0, COPY allows an unlimited number of exceptions to occur."** (Vertica's *Handling messy data* page has said this since 24.4.) So `REJECTMAX 0` does not mean zero tolerance, it means no limit — the single most misread parameter in this article.

Swap the bad rows for NOT NULL violations and the outcome is equally quiet: 20 rows with 2 empty `region` values returned `Rows Loaded 18`, exit code 0. Only an `EXCEPTIONS` file (if you asked for one) records `Null value for NOT NULL column 2 (region)`.

### Strategy 2: ABORT ON ERROR — all or nothing

```sql
=> COPY article_lab_copy.t_rejectmax FROM LOCAL '/tmp/opencode/copylab/bad_count.csv'
   DELIMITER ',' ABORT ON ERROR;
ERROR 2035:  COPY: Input record 4 has been rejected (Too many columns found)
```

```sql
=> SELECT count(*) FROM article_lab_copy.t_rejectmax;
 count
-------
     0
```

The message carries three facts at once: code `2035`, **record number 4 in the file**, and the reason (too many columns). The table is empty — `ABORT ON ERROR` rolls back the entire COPY rather than keeping the first three rows.

Use it for **dimension tables, small files and rerunnable batches**: all correct or nothing. It is wrong for log or sensor feeds, where one bad row would cost you an entire day of data.

### Strategy 3: REJECTMAX n — a cap on total rejects, not a stopping row

1,000 rows, 2 bad, cap set to 1:

```sql
=> COPY article_lab_copy.t_rm1 FROM LOCAL '/tmp/opencode/copylab/bad_two.csv'
   DELIMITER ',' REJECTMAX 1;
ERROR 7293:  COPY: [1] records have been rejected
```

```sql
=> SELECT count(*) FROM article_lab_copy.t_rm1;
 count
-------
     0
```

Row 250 used the only slot, so row 700 ended the load and **the 997 rows already parsed were rolled back too**. This is not what most people expect: `REJECTMAX` is not "discard at most n rows and load the rest", it is "the load fails once rejects reach n". The semantics are tolerance plus a hard stop.

Raise the cap to 5:

```sql
=> COPY article_lab_copy.t_rm5 FROM LOCAL '/tmp/opencode/copylab/bad_two.csv'
   DELIMITER ',' REJECTMAX 5;
 Rows Loaded
-------------
         998
(1 row)
```

`ERROR 7293` has a second trap: the `[1]` is the number of rejects accumulated at the moment of failure, not the number of bad rows in the file. Seeing `[1]` does not mean only one row was bad.

### Strategy 4: ERROR TOLERANCE — source-level tolerance, not a percentage

Plenty of blog posts describe `ERROR TOLERANCE` as "allow n% bad rows". In 25.4 it is a **valueless flag**, and it only applies to server-side sources:

```sql
=> COPY article_lab_copy.t_tol FROM LOCAL '/tmp/opencode/copylab/bad_two.csv'
   DELIMITER ',' ERROR TOLERANCE 0.5 PERCENT;
ERROR 4856:  Syntax error at or near "0.5" at character 106

=> COPY article_lab_copy.t_tol FROM LOCAL '/tmp/opencode/copylab/bad_two.csv'
   DELIMITER ',' ERROR TOLERANCE;
ERROR 7179:  ERROR TOLERANCE is not supported for LOCAL loads
```

Dropping `LOCAL` and using a server-side path works, but what it does is judge each source independently, skipping an entirely invalid source and loading the rest:

```sql
=> COPY article_lab_copy.t_tol FROM '/tmp/opencode/copylab/bad_count.csv'
   DELIMITER ',' ERROR TOLERANCE;
INFO 7198:  Successfully loaded from all 1 source(s)
 Rows Loaded
-------------
           8
```

Two things to notice: there is no percentage concept, and it does nothing about bad rows — 8 of 10 rows loaded, plus one extra `INFO 7198` line. **`ERROR TOLERANCE` governs sources, not rows**, so it is not a substitute for `REJECTMAX`. With a single source on a single node, the "skip the invalid source" behaviour **could not be tested here**.

### Cost comparison

200,000 rows with one bad row every 1,000 (200 rejects), server-side time from `\timing on`:

| Form | Rows loaded | Server time | Extra output |
|---|---|---|---|
| `REJECTMAX 1000` | 199,800 | 220.2 ms | none |
| `REJECTMAX 1000 EXCEPTIONS 'file'` | 199,800 | 222.9 ms | 38,476 bytes (200 lines) |
| `REJECTMAX 1000 REJECTED DATA AS TABLE` | 199,800 | 219.9 ms | 200-row table |

The spread is under 3 ms, less than the measurement noise. **Writing the reject log costs almost nothing; not writing it costs the hours you spend hunting 200 missing rows.**

## 2. Keeping the bad rows: three evidence formats

### EXCEPTIONS file: for humans

```sql
=> COPY article_lab_copy.t_exc FROM LOCAL '/tmp/opencode/copylab/bad_two.csv'
   DELIMITER ',' REJECTMAX 5 EXCEPTIONS '/tmp/opencode/copylab/exc.out';
 Rows Loaded
-------------
         998
```

`exc.out` (2 lines, 417 bytes):

```
COPY: Input record 250 has been rejected (Invalid numeric format 'abc' for column 3 (amount)).  Please see , record 1 for the rejected record. This record was record 250 from bad_two.csv
COPY: Input record 700 has been rejected (Invalid timestamp format '34' for column 4 (sale_ts).Date/time field value out of range: "34").  Please see , record 2 for the rejected record. This record was record 700 from bad_two.csv
```

Practical details:

- `Input record 250` is the **record number in the file** (1-based, header included), not the target table's `sale_id`. When they happen to match, it is easy to misread.
- The reason names the column and the value: `Invalid numeric format 'abc' for column 3 (amount)`.
- The span after `Please see` is empty because no `REJECTED DATA` file was requested; that field links the two logs when both are specified.
- With 200 rejects the file is 38,476 bytes, roughly 192 bytes per row — a usable estimate of reject volume.

### REJECTED file: for machines

```sql
=> COPY article_lab_copy.t_rejd FROM LOCAL '/tmp/opencode/copylab/bad_two.csv'
   DELIMITER ',' REJECTMAX 5 REJECTED DATA '/tmp/opencode/copylab/rej.out';
```

`rej.out` holds raw lines only (2 lines, 64 bytes):

```
250,TW,abc,2026-11-01 10:00:00
700,TW,12,34,2026-11-02 10:00:00
```

The format is clean and can be fed straight back to `COPY`, but **it carries no reason** — and it preserves the row exactly as broken, so a blind rerun fails again. Its value is byte fidelity: a good base for manual repair.

### REJECTED DATA AS TABLE: a 10-column table you can query

```sql
=> COPY article_lab_copy.t_partial FROM LOCAL '/tmp/opencode/copylab/bad_count.csv'
   DELIMITER ',' REJECTMAX 5 REJECTED DATA AS TABLE article_lab_copy.rej_tbl;
 Rows Loaded
-------------
           8
```

The table is created automatically with these columns:

```
node_name, file_name, session_id, transaction_id, statement_id,
batch_number, row_number, rejected_data, rejected_data_orig_length, rejected_reason
```

Contents:

```
 v_testdb_node0001 | /tmp/opencode/copylab/bad_count.csv | ... | 4 | 4,TW,4.50,2026-11-04 10:00:00,EXTRA | 35 | Too many columns found
 v_testdb_node0001 | /tmp/opencode/copylab/bad_count.csv | ... | 7 | 7,TW,7.50                       |  9 | Too few columns found
```

This is the format to build into operations: `rejected_reason` groups directly, `row_number` locates the line, and `session_id` / `statement_id` identify the batch. The downside is that it is a real table, so repeated loads need periodic cleanup.

One syntax trap: the `EXCEPTIONS AS TABLE` form that appears in documentation summaries and blog posts does not exist in 25.4.

```sql
=> COPY ... EXCEPTIONS AS TABLE article_lab_copy.exc_tbl;
ERROR 4856:  Syntax error at or near "TABLE" at character 115
```

**Only `REJECTED DATA AS TABLE` exists; there is no `EXCEPTIONS AS TABLE`.** That is why this article keeps the colloquial "exceptions table" in the title but uses `REJECTED DATA AS TABLE` everywhere in the code.

## 3. Error codes and messages

| Situation | Code | Message (verbatim) | Default behaviour |
|---|---|---|---|
| Too many columns | 2035 | `Input record 4 has been rejected (Too many columns found)` | Drop that row |
| Too few columns | 2035 | `Input record 7 has been rejected (Too few columns found)` | Drop that row |
| Type mismatch | 2035 | `Invalid numeric format 'abc' for column 3 (amount)` | Drop that row |
| NOT NULL violation | 2035 | `Null value for NOT NULL column 2 (region)` | Drop that row |
| Reject cap exceeded | 7293 | `COPY: [1] records have been rejected` | Roll back the load |
| Transformation error | 3117 | `Division by zero` | Roll back the load (default) |
| File missing | 5783 | `Client error: Could not open file [...] for reading (in function statFiles() at Bulkload.cpp:338)` | Nothing executed |

### Edge cases: encoding and line endings

**Invalid UTF-8 is not blocked.** I placed a single `0xFF` byte in `region`:

```sql
=> SELECT length(region) AS len, ascii(substr(region,3,1)) AS byte_val
   FROM article_lab_copy.t_nc WHERE sale_id = 5;
 len | byte_val
-----+----------
   3 |    56575
```

All 20 rows loaded with no error; the byte was stored as Unicode `U+DCFF` (decimal 56,575), a lone surrogate. **COPY does not validate UTF-8 on load**, so a bad byte silently becomes a `�`-looking character. The only way to catch it is after the fact: `length()` differing from expectations, or a diff of an export.

**CRLF is fine.** A 20-row file with `\r\n` endings loaded all 20 rows, with `max(sale_ts)` intact.

**Newlines inside quotes need a different parser.** The default parser treats `"TW\nnorth"` as two records:

```sql
=> COPY ... FROM LOCAL '.../quoted_newline.csv' DELIMITER ',' ABORT ON ERROR;
ERROR 2035:  COPY: Input record 2 has been rejected (Too few columns found)
```

`PARSER FCSVPARSER()` parses it correctly as `TW\north` (length 8), but **it consumes the first line as a header by default**: a 2-row file loads 1 row, and the 1,000-row clean file loads 999 (with `min(sale_id)` becoming 2). You must write `PARSER FCSVPARSER(header=false)` to get all 1,000:

```sql
=> COPY article_lab_copy.t_fcsv FROM LOCAL '/tmp/opencode/copylab/clean.csv'
   PARSER FCSVPARSER(header=false) DELIMITER ',';
 Rows Loaded
-------------
        1000
```

The `PARSER` clause goes after the source and before `DELIMITER`; putting it later yields `ERROR 4856: Syntax error at or near "PARSER"`.

## 4. Transaction boundaries: what survives a failure

### NO COMMIT: look before you leap

`COPY ... NO COMMIT` leaves the result uncommitted in the transaction, so you can verify in the same session:

```sql
=> COPY article_lab_copy.t_nc2 FROM LOCAL '/tmp/opencode/copylab/bad_two.csv'
   DELIMITER ',' REJECTMAX 5 NO COMMIT;
 Rows Loaded
-------------
         998
=> SELECT count(*) FROM article_lab_copy.t_nc2;
 998
=> ROLLBACK;
=> SELECT count(*) FROM article_lab_copy.t_nc2;
 0
```

This is my preferred pattern for a new source: `NO COMMIT` → check row count and sums → `COMMIT` only if they match. **Closing the session without committing rolls everything back** — querying from another connection returned 0 rows, so nothing was committed behind my back.

### A failed COPY does not poison the transaction

This runs against PostgreSQL instincts. Inside one transaction, write a row and then run a COPY that must fail:

```sql
=> BEGIN;
=> INSERT INTO article_lab_copy.t_txn VALUES (9999,'MANUAL',1.00,'2026-11-30 23:59:59');
=> SELECT count(*) FROM article_lab_copy.t_txn;
 1
=> COPY article_lab_copy.t_txn FROM LOCAL '.../bad_count.csv' DELIMITER ',' ABORT ON ERROR;
ERROR 2035:  COPY: Input record 4 has been rejected (Too many columns found)
=> SELECT count(*) FROM article_lab_copy.t_txn;
 1
=> COMMIT;
=> SELECT count(*) FROM article_lab_copy.t_txn;
 1
```

The failed COPY rolls back only itself; the transaction stays usable and commits. The practical meaning: **load and post-processing can share one transaction** without re-running everything after one bad file — but it also means a failed COPY will not undo the rest of the transaction for you, so roll back deliberately when that is what you want.

(If an implicit transaction is already open, `BEGIN` emits `WARNING 2362: Cannot begin transaction; transaction is already running`; that is vsql connection state and does not change the result above.)

## 5. Recovery: reload only the failed batch

### Step 1: capture evidence during the load

```sql
=> COPY article_lab_copy.t_rec FROM LOCAL '/tmp/opencode/copylab/bad_two.csv'
   DELIMITER ',' REJECTMAX 100 REJECTED DATA AS TABLE article_lab_copy.rec_rej;
 Rows Loaded
-------------
         998
```

`rec_rej` holds 2 rows: `row_number` 250 and 700, with reasons `Invalid numeric format 'abc'` and `Invalid timestamp format '34'`.

### Step 2: fix the file, reload just those two rows

Correct both rows (`250.50`, `700.50`), save as `fixed_two.csv`, and COPY it:

```sql
=> COPY article_lab_copy.t_rec FROM LOCAL '/tmp/opencode/copylab/fixed_two.csv' DELIMITER ',';
 Rows Loaded
-------------
           2
```

### Step 3: reconcile, do not just read "success"

```sql
=> SELECT count(*) AS rows, count(DISTINCT sale_id) AS distinct_ids, sum(amount) AS total
   FROM article_lab_copy.t_rec;
 rows | distinct_ids |  total
------+--------------+----------
 1000 |         1000 | 49396.00
```

`sum(amount)` matches the source's expected **49,396.00** exactly (recomputed in Python from the original formula). That is proof of a complete load; `Rows Loaded 998` alone proves nothing.

### Why max(id) is a bad resume point

After the 998-row load, `min(sale_id) = 1` and `max(sale_id) = 1000`. A design that says "we are at 1000, resume from 1001" will never recover rows 250 and 700. **File order does not imply load completeness**; resume points need row-count reconciliation or a batch marker, never a maximum value.

### Re-running the same batch stays idempotent: staging plus MERGE

The safe pattern is stage first, then MERGE. Two consecutive loads of the same 1,000-row file on this host:

```sql
=> COPY article_lab_copy.m_stage FROM LOCAL '/tmp/opencode/copylab/clean.csv' DELIMITER ',';
=> MERGE INTO article_lab_copy.m_target t
   USING (SELECT DISTINCT sale_id, region, amount, sale_ts
          FROM article_lab_copy.m_stage WHERE sale_id IS NOT NULL) s
   ON t.sale_id = s.sale_id
   WHEN MATCHED THEN UPDATE SET amount = s.amount
   WHEN NOT MATCHED THEN INSERT (sale_id, region, amount, sale_ts)
        VALUES (s.sale_id, s.region, s.amount, s.sale_ts);
```

After the second load staging held 2,000 rows, yet the target stayed at **1,000 rows, 1,000 distinct, sum 48,525.00** (the clean file's expected total). The `MERGE` `OUTPUT` reported 1,000 processed rows.

**A primary key will not deduplicate for you.** Two runs of the same 1,000-row file into a table declared `sale_id int primary key` both succeeded:

```sql
=> SELECT count(*) AS rows, count(DISTINCT sale_id) AS distinct_ids FROM article_lab_copy.t_dup;
 rows | distinct_ids
------+--------------
 2000 |         1000
```

In Vertica the PK is an optimizer declaration, not a load-time constraint. Deduplication belongs in staging plus `MERGE` / `DISTINCT`, or in a key-range check before loading.

## 6. Monitoring: there is no built-in load history

I expected `v_monitor.load_streams` to report `accepted_row_count` and `rejected_row_count` per batch, but after the whole test run (including the 200,000-row load) the view was still empty:

```sql
=> SELECT count(*) AS streams FROM v_monitor.load_streams;
 streams
---------
       0
```

So **an ordinary single-node COPY leaves no queryable load ledger**. To answer "which batch, how many rows lost" afterwards you must keep your own `REJECTED DATA AS TABLE`, keep the exceptions file, or add `load_batch` / `source_file` columns to the target.

For observing a load **in progress**, `v_monitor.load_streams` has exactly the right columns (`accepted_row_count`, `rejected_row_count`, `read_bytes`, `parse_complete_percent`), but this host had no long-running load to prove when they populate. That part is labelled **not tested** rather than written up as a conclusion.

`FROM LOCAL` and `FROM '<path>'` behave identically on a single node (I ran both; the server-side path was readable), and they diverge on a cluster: server-side paths are opened by each node, and `REJECTED DATA '<path>'` is written once per node, while `FROM LOCAL` streams from the client. With one node here, that difference **could not be measured**.

## 7. Common mistakes and anti-patterns

1. **Treating "COPY succeeded" as "the data is complete".** The default allows unlimited exceptions; 1,000 rows with 2 bad ones still returns `Rows Loaded 998` and exit 0. A job that only checks the exit code will never notice. Compare source row counts, or inspect the `REJECTED DATA AS TABLE` output.
2. **Reading `REJECTMAX n` as "tolerate n, load the rest".** It means "the load fails once rejects reach n", leaving 0 rows and `ERROR 7293`. To keep partial data, `REJECTMAX` must exceed the actual number of bad rows.
3. **Reading `REJECTMAX 0` as zero tolerance.** The documented meaning is unlimited, identical to omitting it — both loaded 998 rows here.
4. **Using `max(id)` as a resume point.** A 998-row table with `min = 1` and `max = 1000` has holes in the middle; that design never fills them.
5. **Assuming a primary key blocks duplicate loads.** 2,000 rows with 1,000 distinct keys, both COPYs successful. Deduplicate yourself.
6. **Shipping `EXCEPTIONS AS TABLE` in a script.** 25.4 answers `ERROR 4856`; only `REJECTED DATA AS TABLE` exists.
7. **Ignoring transformation errors.** As soon as the COPY column list contains an `AS` expression (`FILLER` plus a cast), a failing conversion aborts the batch with `ERROR 3117`, and `REJECTMAX` has no effect. Setting `CopyFaultTolerantExpressions` to 1 turned the same file into per-row rejects: all 10 rows in exceptions, 0 loaded.
8. **Believing a failed COPY invalidates the transaction.** It does not: an earlier INSERT in the same transaction still commits. Which also means a failure will not clean up after you.
9. **Treating `ERROR TOLERANCE` as percentage tolerance.** It takes no value, only applies to server-side sources (`LOCAL` returns `ERROR 7179`), and governs "skip the whole invalid source", not "drop a few rows". Bad rows are still dropped silently.

## 8. Risks and recommendations

**Safe now (read-only or low risk)**

- Add `REJECTED DATA AS TABLE <schema>.<table>` to every production COPY and check its row count as part of the batch. The cost is unmeasurable (under 3 ms at 200,000 rows / 200 rejects), while the time it saves is measured in hours.
- Have the batch script compare three numbers: source record count, rows added to the target, and a `sum()` or `count(DISTINCT key)`. Report success only when all three agree.
- Load a new source with `NO COMMIT` first, verify in the same session, then `COMMIT`.
- Write `REJECTMAX` explicitly in scheduled COPY statements instead of relying on the default. Set the cap at 2-3× the historical reject rate so that exceeding it is an incident.

**Needs a change window (approval required)**

- Set `CopyFaultTolerantExpressions` to 1 (database-level parameter) so transformation errors can be rejected per row. Only the session scope was tested here (`ALTER SESSION` works; `SHOW` is unsupported), not the global change.
- Move large loads to the staging + `MERGE` idempotent pattern; it costs extra staging space and one MERGE write, which storage owners should sign off on.
- On a cluster, the interaction between `ON ANY NODE` / apportioned load and `REJECTMAX` (the documentation says `REJECTMAX` disables apportioned load, i.e. gives up parallel loading) **could not be verified** on a single node. Measure it on a test cluster before scaling out.

## 9. References

- [COPY parameters (Vertica 25.4.x)](https://docs.vertica.com/25.4.x/en/sql-reference/statements/copy/parameters/): definitions of `ABORT ON ERROR`, `REJECTMAX`, `REJECTED DATA AS TABLE` and `EXCEPTIONS`, plus the note that `REJECTMAX` disables apportioned load.
- [Handling messy data (Vertica 24.4.x)](https://docs.vertica.com/24.4.x/en/data-load/handling-messy-data/): "If you do not specify a value for REJECTMAX, or if the value is 0, COPY allows an unlimited number of exceptions", and the default of `CopyFaultTolerantExpressions`.
- [COPY (Vertica 25.4.x)](https://docs.vertica.com/25.4.x/en/sql-reference/statements/copy/): full syntax, including where `NO COMMIT`, `SKIP` and `PARSER` belong.
- Local checks: `\d v_monitor.load_streams` and `get_config_parameter('CopyFaultTolerantExpressions')` on v25.4.0-0.

![Four COPY error-handling paths: only the default returns success while missing two rows]({{ '/assets/images/copy-reject-outcomes.svg' | relative_url }}){: loading="lazy" }
