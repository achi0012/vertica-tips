---
layout: post_en
title: "Sequences and IDENTITY in Vertica: Why Auto-increment Gaps Happen on a Cluster"
date: 2026-12-22 05:00:00 +0800
categories: vertica sql
tags: [vertica, sequence, identity, auto-increment, concurrency, cache]
description: "Vertica's IDENTITY and CREATE SEQUENCE both reserve numbers in whole blocks per session, 250,000 by default. On a single-node testdb (v25.4.0-0), the first session inserted three rows and got ids 1, 2 and 3; a second session inserting one row jumped straight to 250,001. Three sessions inserting one row each produced 1, 250,001 and 500,001, while v_catalog.sequences.current_value reached 750,000. The gaps are by design, not a bug: this article measures CACHE sizes, ROLLBACK, concurrent sessions, COPY re-runs and ALTER SEQUENCE, then covers what to do when numbering truly has to be contiguous."
image: /assets/images/og/vertica-sequence-identity-pitfalls-en.png
faq:
  - q: "Why does Vertica's IDENTITY jump by 250,000 numbers at once?"
    a: "Because the default CACHE is 250,000 and it is reserved per session in one block. In this lab, the first session inserted three rows and got ids 1, 2 and 3, while v_catalog.sequences.current_value immediately became 250,000. A second session inserting one row got 250,001 and pushed current_value to 500,000. A new session (or a different node on a cluster) means a new block, and unused values are never returned."
  - q: "Does ROLLBACK restore sequence numbers?"
    a: "No. A NO CACHE sequence returned 102 inside a transaction and 103 after ROLLBACK. On an IDENTITY table with CACHE 1, the first row got id 1, was rolled back, and the next row got id 2. A statement that failed a CHECK constraint also consumed id 1, so the next valid row started at 2."
  - q: "Do two nextval calls in the same SELECT return two different numbers?"
    a: "No. SELECT nextval('s_dup'), nextval('s_dup') returned 1 for both columns, and only the next statement got 2; even nextval('s_dup') + 0 returned 3 and 3. To get one number per row you need a row source (such as FROM a table), and you cannot add ORDER BY, which fails with ERROR 9015."
  - q: "What should I watch for when copying into an IDENTITY table?"
    a: "Keep the IDENTITY column out of the source file. COPY t_copy (id, v) fails with ERROR 2762: Cannot load into IDENTITY column \"id\"; if you omit the column list and the file has two columns, COPY quietly reports Rows Loaded 0, and REJECTED DATA AS TABLE shows Too many columns found for each row. A one-column file with only the non-IDENTITY column works and gets contiguous ids."
  - q: "How do I get contiguous numbers without gaps?"
    a: "Do not use a sequence or IDENTITY for business keys such as invoice or order numbers: uniqueness is guaranteed, continuity is not, and every new session can burn 249,999 numbers. If you need contiguous values, assign them after loading with ROW_NUMBER() OVER (ORDER BY ...) (three rows produced 1, 2 and 3 here), or use a timestamp plus a hash; keep sequences for surrogate keys that do not need continuity."
---
<!--more-->

---

## 1. The short answer

"Why is my auto-increment skipping numbers?" is one of the most frequently reported "bugs" by people new to Vertica, but it is a **direct consequence of the caching design**: values are not requested one row at a time from a central point. Each session (on a cluster, each node) reserves a whole block of CACHE numbers up front, and the part it never uses becomes a permanent hole.

This article builds an `article_lab_seq` schema on testdb (v25.4.0-0, single node) and runs every scenario once. Key results (measured 2026-12-22, Asia/Taipei):

| Question | What this lab measured |
|----------|------------------------|
| Default CACHE size | **250,000** for both IDENTITY and `CREATE SEQUENCE`; visible directly in `v_catalog.sequences.session_cache_count` |
| Three rows in one session | ids **1, 2, 3**; `current_value` immediately **250,000** |
| One row in a new session | id **250,001**; `current_value` becomes **500,000**, though the table has only 4 rows |
| Three sessions, one row each | **1 / 250,001 / 500,001**; `current_value` = 750,000 |
| Three sessions sharing a `CACHE 100` sequence | interleaved **1 / 101 / 201**, then 2 / 102 / 202 in the same sessions |
| `CREATE SEQUENCE ... NOCACHE` | **ERROR 4856**; the syntax is `NO CACHE` (two words) |
| Transaction ROLLBACK | no restoration: 102 rolled back, next was **103** |
| Two `nextval` calls in one SELECT | **the same value** (1 and 1) |
| `SELECT nextval(...) FROM t ORDER BY ...` | **ERROR 9015** (outer SELECT list only) |
| Re-running the same COPY file (IDENTITY table) | ids 1–5 then 6–10, but only 5 distinct `v` values: duplicate rows |
| COPY file with the id column | `COPY (id,v)` gives **ERROR 2762**; omitting the column list gives a quiet **Rows Loaded 0** |
| 10,000-row INSERT: default CACHE vs `NO CACHE` | **6.111 ms vs 19,122.704 ms** (about 3,129x) |

In one line: **a sequence guarantees uniqueness, not continuity; the gaps are by design, not a bug.** Every number and error message below comes from an actual run.

![How three sessions each inserting one row reserve separate 250,000-number IDENTITY cache blocks and leave 249,999 unused values]({{ '/assets/images/seq-cache-chunks.svg' | relative_url }}){: loading="lazy" }

---

## 2. Lab environment

| Item | Value |
|------|-------|
| Database | `testdb`, Vertica Analytic Database **v25.4.0-0**, Community Edition |
| Node | Single node `v_testdb_node0001` |
| Sequence count at start | `v_catalog.sequences` had **53 rows** (all from existing schemas; read-only) |
| `ClusterSequenceCacheMode` | `get_config_parameter` returned **1** (the default) |
| Lab schema | `article_lab_seq` (self-built; at most 21 sequences, including those auto-created by IDENTITY; dropped with `DROP SCHEMA article_lab_seq CASCADE`; a later check showed 0 lab schemas and sequences back at 53) |
| Second lab | `article_lab_seq2` (only to test ALTER on an IDENTITY sequence's underlying sequence; dropped afterwards) |

**Scope, stated up front**: every "each session reserves a block" measurement here happened on **a single node**. The official documentation describes **each node** holding its own cache per session, with an initiator requesting from the catalog once and distributing blocks to all nodes. This machine has one node, so **multiple nodes holding separate caches, values arriving out of order across nodes, and cross-node cache distribution were not measured locally**. Every statement of that kind is marked "per the docs".

---

## 3. How it works: CACHE is a block reservation, not lazy allocation

### 3.1 IDENTITY versus a named sequence

Both are the same sequence underneath, with different packaging (compared against the official *Sequence types compared* page, plus local measurements):

| Capability | Named sequence (`CREATE SEQUENCE`) | IDENTITY column |
|------------|------------------------------------|-----------------|
| Independent object | Yes | No, belongs to one table |
| Auto-generated name | You choose it | `<table>_<column>_seq` (measured: table `t_id` -> `t_id_id_seq`; table `t` -> `t_id_seq`) |
| Shared across tables | Yes | No |
| Default cache | 250,000 | 250,000 |
| Usable in a `DEFAULT` expression | Yes (`DEFAULT nextval('seq')` worked in this lab) | Not applicable |
| Explicit value on INSERT | Yes | No: `ERROR 2444: Cannot insert into or update IDENTITY/AUTO_INCREMENT column "id"` |
| Syntax | `CREATE SEQUENCE ... [START n] [INCREMENT BY n] [CACHE n \| NO CACHE] [CYCLE]` | `IDENTITY [(start, increment[, cache-size])]`, or shorthand `IDENTITY(100)` = cache 100 |
| Parameter changes | `ALTER SEQUENCE ... CACHE / INCREMENT / RESTART WITH` | The underlying sequence accepts `ALTER SEQUENCE`; `ALTER TABLE ... ALTER COLUMN ... RESTART` gives `ERROR 4856`; `DROP SEQUENCE` gives `ROLLBACK 4698` |
| CYCLE | Yes | No (`allow_cycle = f`) |

### 3.2 How "one block per session" happens

Per the official *Sequence caching* and *Distributing sequences* pages, when a session begins the initiator node requests cache from the catalog and distributes each node's block; **by default each node reserves 250,000 values per session**. Nodes then use their own caches, so:

* every value is unique, but **ordering is not guaranteed** (`v_catalog.sequences.output_ordered = f`);
* if node 2 never uses its cache, the unused numbers become a permanent gap;
* values are lost when a statement fails after `nextval`, when a session disconnects, or when the initiator hands out a new block before the old one is exhausted.

On a single node this is equivalent to "**each session reserves its own block**". The measurements matched exactly: every new session pushed `current_value` forward by 250,000 (sections 4.2 and 4.3).

### 3.3 First, learn to read `v_catalog.sequences`

```sql
=> SELECT sequence_schema, sequence_name, identity_table_name, session_cache_count,
         current_value, increment_by, allow_cycle, output_ordered
   FROM v_catalog.sequences
   WHERE sequence_schema = 'article_lab_seq' ORDER BY sequence_name;
 sequence_schema | sequence_name | identity_table_name | session_cache_count | current_value | increment_by | allow_cycle | output_ordered
-----------------+---------------+---------------------+---------------------+---------------+--------------+-------------+----------------
 article_lab_seq | t_id_id_seq   | t_id                |              250000 |        250000 |            1 | f           | f
```

Three columns are most often misread:

* `session_cache_count`: how many values each node/session reserves (not how many remain).
* `current_value`: **the end of the block already handed out**, not `max(id)`. The `t_id` table below has only 4 rows and `max(id) = 250,001`, yet `current_value` is already 500,000.
* a non-null `identity_table_name` means this sequence was auto-created for an IDENTITY column.

---

## 4. Step-by-step measurements

### 4.1 Basic IDENTITY behaviour and its three forms

```sql
=> CREATE TABLE article_lab_seq.t_id (id IDENTITY, v varchar(20));
=> INSERT INTO article_lab_seq.t_id (v) VALUES ('a'),('b'),('c');
 OUTPUT: 3
=> SELECT id, v FROM article_lab_seq.t_id ORDER BY id;
 id | v
----+---
  1 | a
  2 | b
  3 | c
```

The three argument forms (checked in `v_catalog.sequences` after creating the tables):

```sql
CREATE TABLE article_lab_seq.t_id10   (id IDENTITY(100,10), v varchar(10));   -- start 100, +10 per row
CREATE TABLE article_lab_seq.t_small  (id IDENTITY(1,1,10), v varchar(10));   -- cache 10
CREATE TABLE article_lab_seq.t_small2 (id IDENTITY(100),    v varchar(10));   -- cache 100 (start defaults to 1)
```

* `t_id10` inserted three rows and got **100, 110, 120**; `increment_by = 10` and `current_value = 2,500,090` (100 + 249,999x10, the whole 250,000-value block reserved).
* `t_small` and `t_small2` reported `session_cache_count` of **10** and **100**.

You cannot supply the value yourself:

```sql
=> INSERT INTO article_lab_seq.t_id (id, v) VALUES (999, 'explicit');
ERROR 2444:  Cannot insert into or update IDENTITY/AUTO_INCREMENT column "id"
```

Two syntax traps on named sequences (both hit in this lab):

```sql
=> CREATE SEQUENCE article_lab_seq.s_nocache NOCACHE;
ERROR 4856:  Syntax error at or near "NOCACHE" at character 43
=> CREATE SEQUENCE article_lab_seq.s_nc2 NO CACHE;      -- this works; session_cache_count = 1
CREATE SEQUENCE
```

### 4.2 Default cache 250,000: a new session jumps by 250,000

First session:

```sql
=> CREATE TABLE article_lab_seq.t_id (id IDENTITY, v varchar(20));
=> INSERT INTO article_lab_seq.t_id (v) VALUES ('a'),('b'),('c');   -- ids 1, 2, 3
=> SELECT sequence_name, session_cache_count, current_value
   FROM v_catalog.sequences WHERE sequence_schema='article_lab_seq' AND identity_table_name='t_id';
 sequence_name | session_cache_count | current_value
---------------+---------------------+---------------
 t_id_id_seq   |              250000 |        250000
```

Second session (a separate vsql connection) inserts one row:

```sql
=> INSERT INTO article_lab_seq.t_id (v) VALUES ('d');       -- id = 250001
=> SELECT id, v FROM article_lab_seq.t_id ORDER BY id;
   id   | v
--------+---
      1 | a
      2 | b
      3 | c
 250001 | d
 current_value -> 500000
```

The table has 4 rows and `max(id)` is 250,001, but `current_value` is already 500,000: the second session reserved 250,001–500,000 in one go and used only the first value. **249,997 numbers (4–250,000) will never appear.**

### 4.3 Concurrent sessions: three interleaved connections

**Named sequence, `CACHE 100`** (three connections calling `nextval` in turn):

```
round 1 session A -> 1
round 1 session B -> 101
round 1 session C -> 201
round 2 session A -> 2
round 2 session B -> 102
round 2 session C -> 202
catalog: s_conc | session_cache_count=100 | current_value=300
```

Each session owns a 100-value block (A: 1–100, B: 101–200, C: 201–300), so the second round stays inside the same blocks at 2, 102 and 202. **Concurrency does not mean contiguity**: numbers handed out at the same moment can differ by 100.

**IDENTITY (default cache), three connections inserting one row each** (`article_lab_seq.t_conc2`, autocommit):

```
session A id=1
session B id=250001
session C id=500001
summary: count=3, min=1, max=500001
catalog: t_conc2_id_seq | session_cache_count=250000 | current_value=750000
second round (same three connections, one more row each): A=2, B=250002, C=500002
```

**Consecutive inserts in the same session do not jump** (A went from 1 to 2); only **a new session (or a new node on a cluster)** moves to a new block. That is the mechanism behind "one INSERT SELECT gave some rows 1 and others 250,001" on a cluster. A single node cannot reproduce simultaneous multi-node writes, so **cross-node interleaving and the `ClusterSequenceCacheMode = 0` behaviour were not measured here** (the docs state each node holds its own cache).

### 4.4 ROLLBACK, failed statements and disconnects: values are still consumed

**Named sequence** (`NO CACHE`):

```sql
BEGIN;
SELECT nextval('article_lab_seq.s_nc2') AS in_txn;   -- 102
ROLLBACK;
SELECT nextval('article_lab_seq.s_nc2') AS after_rollback;  -- 103
```

**IDENTITY table (CACHE 1)**:

```
BEGIN;
INSERT INTO article_lab_seq.t_rb2 (v) VALUES ('rolled');   -- id 1
ROLLBACK;
SELECT count(*) FROM article_lab_seq.t_rb2;                 -- 0
INSERT INTO article_lab_seq.t_rb2 (v) VALUES ('kept');      -- id 2
```

Default-cache tables behave the same: on `t_rb`, row rb1 got id 1, the transaction rolled back (count = 0), and the next row rb2 got **id 2**, not 1.

**A failed statement** (CHECK constraint):

```sql
=> CREATE TABLE article_lab_seq.t_fail2 (id IDENTITY(1,1,1), v varchar(5) CHECK (v <> 'bad'));
=> INSERT INTO article_lab_seq.t_fail2 (v) VALUES ('bad');
ERROR 7230:  Check constraint 'article_lab_seq.t_fail2.C_CHECK' (t_fail2.v <> 'bad') violation: 'v=bad'
=> INSERT INTO article_lab_seq.t_fail2 (v) VALUES ('good');
 id |  v
----+-----
  2 | good
```

The failed statement consumed **id 1**. Interestingly, **type checking happens before number allocation**: on another table `t_fail` (`varchar(5)`, cache 1), inserting `'0123456789'` failed first with `ERROR 8682: String of 10 octets is too long for type Varchar(5)`, and the following `'ok'` got **id 1** — no value was consumed. So "a failure always burns a number" is not absolute; it depends on whether the error happens before or after `nextval`.

**Sessions that end without committing still hold their blocks**: in the first round of the 4.3 concurrency test, the three connections' INSERTs were never committed (`vertica_python` defaults to autocommit=False), so all rows disappeared — yet `t_conc`'s `current_value` had reached 750,000, and the re-run's first ids were **750,001 / 1,000,001 / 1,250,001**. This matches the docs' "disconnect: remaining cached values are lost".

### 4.5 Two SQL subtleties: same SELECT and ORDER BY

```sql
=> SELECT nextval('article_lab_seq.s_dup') AS a, nextval('article_lab_seq.s_dup') AS b;
 a | b
---+---
 1 | 1
=> SELECT nextval('article_lab_seq.s_dup') AS next_call;     -- 2
=> SELECT nextval('article_lab_seq.s_dup') AS a, nextval('article_lab_seq.s_dup') + 0 AS b;
 a | b
---+---
 3 | 3
```

**Calling `nextval` twice in the same SELECT list returns the same value** (`s_dup` is `CACHE 1`; this is unrelated to cache). To get one number per row you need a row source:

```sql
=> SELECT nextval('article_lab_seq.s_plain') AS n FROM article_lab_seq.t_rows;   -- t_rows has 5 rows; an earlier session already took 1
 n
---
 2
 3
 4
 5
 6
```

Add `ORDER BY`, however, and it breaks:

```sql
=> SELECT nextval('article_lab_seq.s_plain') AS n FROM article_lab_seq.t_rows ORDER BY 1;
ERROR 9015:  Sequence manipulation functions allowed only in outer SELECT list
```

`currval` is also worth knowing: query it in a session that has not called `nextval` and you get `ERROR 4700: Sequence ... has not been accessed in the session`; after a call it returns the session's last value (measured: nextval 51 -> currval 51).

**CYCLE** trades gaps for duplicates:

```sql
=> CREATE SEQUENCE article_lab_seq.s_cycle START 1 INCREMENT 1 MAXVALUE 3 CYCLE;
=> five consecutive nextval calls -> 1, 2, 3, 1, 2      -- allow_cycle = t
```

### 4.6 COPY: column mapping, re-runs and silent zero rows

```sql
=> CREATE TABLE article_lab_seq.t_copy (id IDENTITY, v varchar(10));
=> COPY article_lab_seq.t_copy (v) FROM LOCAL '/tmp/opencode/seq_v.csv' DELIMITER ',';
 Rows Loaded: 5          -- ids 1..5
=> COPY article_lab_seq.t_copy (v) FROM LOCAL '/tmp/opencode/seq_v.csv' DELIMITER ',';
 Rows Loaded: 5          -- ids 6..10 (same session, same block)
=> SELECT count(*), count(DISTINCT v) FROM article_lab_seq.t_copy;
 count | count
-------+-------
    10 |     5
```

**Re-running COPY does not reuse numbers, but it does duplicate rows**: the second load got fresh ids (6–10) while the business column `v` repeated. A third COPY from a new session got **250,001–250,005** (total 15 rows, min 1, max 250,005, `current_value` 500,000).

Three measured errors and traps:

```sql
-- (1) trying to supply the id
=> COPY article_lab_seq.t_copy (id, v) FROM LOCAL '/tmp/opencode/seq_data.csv' DELIMITER ',';
ERROR 2762:  COPY: Cannot load into IDENTITY column "id"

-- (2) no column list, file includes the id column
=> COPY article_lab_seq.t_copy FROM LOCAL '/tmp/opencode/seq_data.csv' DELIMITER ',';
 Rows Loaded: 0        -- with no error message at all!
=> ... REJECTED DATA AS TABLE article_lab_seq.copy_rej;
 rejected_data | rejected_reason
---------------+-------------------
 1,a           | Too many columns found
 2,b           | Too many columns found

-- (3) no column list, one-column file -> works; ids generated (5 rows -> 250,001..250,005)
```

`(2)` is the dangerous one: COPY reports success with `Rows Loaded 0` and no error. **A source file for an IDENTITY table must contain only the non-IDENTITY columns**, or COPY must name the columns explicitly.

### 4.7 ALTER SEQUENCE: tunable, but know what you are tuning

```sql
=> ALTER SEQUENCE article_lab_seq.s_nc2 RESTART;
ERROR 4856:  Syntax error at or near ";" at character 45        -- missing WITH
=> ALTER SEQUENCE article_lab_seq.s_nc2 RESTART WITH 50;        -- next nextval = 50
=> ALTER SEQUENCE article_lab_seq.s_nc2 RESTART WITH 100;       -- nextval in the same session = 100
-- first nextval in a new session = 101
```

`CACHE` and `INCREMENT` can be changed too (`s_cache100` was past 200):

```sql
=> ALTER SEQUENCE article_lab_seq.s_cache100 CACHE 10;
=> ALTER SEQUENCE article_lab_seq.s_cache100 INCREMENT BY 5;
=> SELECT nextval('article_lab_seq.s_cache100');   -- 205
=> SELECT nextval('article_lab_seq.s_cache100');   -- 210
-- catalog current_value later became 250 (a 10-value block at increment 5)
```

The underlying sequence of an IDENTITY column can also be altered (measured on `article_lab_seq2`'s `t_id_seq`):

```sql
-- table article_lab_seq2.t (id IDENTITY, v int), one row inserted first (id=1)
=> ALTER SEQUENCE article_lab_seq2.t_id_seq CACHE 5;
ALTER SEQUENCE
=> SELECT sequence_name, session_cache_count, current_value FROM v_catalog.sequences WHERE sequence_schema='article_lab_seq2';
 sequence_name | session_cache_count | current_value
---------------+---------------------+---------------
 t_id_seq      |                   5 |        250000

-- there is no column-level RESTART:
=> ALTER TABLE article_lab_seq2.t ALTER COLUMN id RESTART WITH 1000;
ERROR 4856:  Syntax error at or near "RESTART" at character 48
=> DROP SEQUENCE article_lab_seq2.t_id_seq;
ROLLBACK 4698:  Sequence "t_id_seq" has been created by an IDENTITY/AUTO_INCREMENT column and cannot be dropped
```

A smaller cache takes effect for new sessions: after changing `t_id_seq` to `CACHE 5`, a new session inserted 7 rows and got 250,011–250,017 across two 5-value blocks (250,011–250,015 and 250,016–250,020). The 250,001–250,010 gap in front of that came from a 7-row INSERT in the same test that was **never committed**: the rows rolled back when the connection closed (`count(*)` was left at 1), but the numbers did not come back — the rule from 4.4 again.

### 4.8 The cost of `NO CACHE`: 3,129x slower

Same 2,000- and 10,000-row INSERT SELECT batches, differing only in `CACHE`:

| Rows | Default cache 250,000 | `NO CACHE` | Ratio |
|------|-----------------------|------------|-------|
| 2,000 | 136.552 ms | 3,207.435 ms | about 23.5x |
| 10,000 | 6.111 ms | 19,122.704 ms | about 3,129x |

(The 10,000-row default-cache round benefited from a block already reserved in the previous round, so no catalog lock; the first 2,000-row default-cache round did include reserving and still took only 136 ms. With `NO CACHE`, every row has to ask the catalog.)

The official docs warn about the same thing: a small cache makes nodes request blocks frequently, and **supplying a block locks the catalog, blocking other INSERTs**. The `NO CACHE` figures show the upper bound of that cost.

### 4.9 When numbering really must be contiguous

**Option A: add numbers after loading with `ROW_NUMBER()`**

```sql
=> CREATE TABLE article_lab_seq.raw_events (ts timestamp, payload varchar(20));
=> INSERT ... 3 rows: ('2026-12-22 01:00:00','x'),('2026-12-22 01:00:01','y'),('2026-12-22 01:00:02','z')
=> CREATE TABLE article_lab_seq.events_final (id int NOT NULL, ts timestamp, payload varchar(20));
=> INSERT INTO article_lab_seq.events_final (id, ts, payload)
   SELECT row_number() OVER (ORDER BY ts, payload), ts, payload FROM article_lab_seq.raw_events;
=> SELECT * FROM article_lab_seq.events_final ORDER BY id;
 id |         ts          | payload
----+---------------------+---------
  1 | 2026-12-22 01:00:00 | x
  2 | 2026-12-22 01:00:01 | y
  3 | 2026-12-22 01:00:02 | z
```

**Option B: share one named sequence across tables** (unique, still gappy)

```
ta 1,2,3 ; tb 4,5,6   (both tables share s_shared CACHE 10, same session)
```

Other common choices: a millisecond/microsecond timestamp plus a hash or Snowflake-style layout, or a UUID. What they share is that **continuity is no longer promised by the database's sequence value**; the final number is produced after the write, based on a defined order.

---

## 5. Cost analysis

**Gap size**: each new session (single node) advances `current_value` by `C`, and if only `k` values are used, `C − k` numbers are gone. With the default `C = 250,000`:

| Scenario | Rows written | Numbers consumed (`current_value`) | Gap |
|----------|--------------|------------------------------------|-----|
| 3 rows in one session | 3 | 250,000 | 249,997 |
| 1 row in a second session | 1 | 500,000 | 249,999 |
| 1 row in each of three sessions | 3 | 750,000 | 749,997 |
| `IDENTITY(1,1,10)`, 25 rows, then 1 row in a new session | 26 | 40 | the new session's row is 31; 26–30 is a gap of 5 |

**Speed versus price**: larger cache means faster number allocation and larger gaps; smaller cache means more frequent catalog locks. In this lab, 10,000 rows with `250,000` ran about 3,129x faster than `NO CACHE`; after reducing the IDENTITY cache to 5, a new session held only 5 numbers at a time (the 7-row new session spanned 250,011–250,015 and 250,016–250,020, leaving 3 unused after `max(id) = 250,017`). **There is no universal best cache**: bulk loads (COPY/INSERT SELECT) suit a large cache, single-row OLTP-style writes may prefer a smaller one, at the price of more central allocations.

**The cluster multiplier (per the docs, not measured here)**: in one session each node holds C values, so an extreme case of a 3-node cluster with 10 concurrent sessions can consume 3 x 10 x 250,000 = 7,500,000 numbers at once. `v_catalog.sequences.current_value` reflects allocated blocks, not rows used. When estimating "how many numbers will 100 million rows need", remember to multiply by sessions and nodes.

**How to read `current_value`**: it is the upper bound of what has been handed out; `max(id)` is the upper bound of what was actually used. The difference is the reserved area. To look for gaps, compare `max(id)` and actual row counts (and business keys); do not treat `current_value` as "the next number" — it is just one less than the start of the next new session's block.

---

## 6. Common errors and anti-patterns

| Symptom | Real cause | What to do |
|---------|------------|------------|
| A new connection starts ids at 250,001 | Default cache 250,000 reserves a block per session | Expected; specify a smaller cache at CREATE time (`IDENTITY(1,1,100)` / `CACHE n`) if you need smaller gaps |
| `CREATE SEQUENCE ... NOCACHE` -> ERROR 4856 | The keyword is `NO CACHE` | Write it as two words |
| `ALTER SEQUENCE ... RESTART;` -> ERROR 4856 | `WITH` is missing | `RESTART WITH n` |
| `ERROR 2444: Cannot insert into or update IDENTITY/AUTO_INCREMENT column` | IDENTITY columns cannot be written | Remove the column from the insert; if you need caller-supplied values, use a normal column with `DEFAULT nextval()` instead |
| `COPY ... (id,v)` -> ERROR 2762 | COPY cannot load an IDENTITY column | List only the non-IDENTITY columns and keep id out of the file |
| COPY returns `Rows Loaded 0` with no error | The file has more columns than the target (it includes id); rows are rejected and COPY does not abort by default | Use `REJECTED DATA AS TABLE` to see `Too many columns found`; fix the file or the column list |
| Two `nextval` calls in one SELECT return the same value | The optimizer merges duplicate calls | Use a row source (`SELECT nextval(...) FROM ...`) instead of two list items |
| `SELECT nextval(...) FROM t ORDER BY ...` -> ERROR 9015 | Sequence functions are only allowed in the outer SELECT list | Allocate into a temp/table first or rewrite the query |
| `currval` -> ERROR 4700 | This session has not called `nextval` yet | Call `nextval` first, then `currval` |
| Assuming `current_value` = `max(id)` | `current_value` is the allocated block's end | Compare `max(id)` and `count(*)`; gaps are normal under reservation |
| Using a sequence as an invoice number or contiguous document number | Only uniqueness is guaranteed | Assign after load with `ROW_NUMBER()`, or use timestamp+hash / UUID |
| `DROP SEQUENCE` on an IDENTITY sequence -> ROLLBACK 4698 | It was created by an IDENTITY column and cannot be dropped alone | Change the table definition; do not try to drop the underlying sequence |
| Treating cache as a mere "cache" you can clear and recompute | Cache values are already **allocated** numbers | Only `RESTART WITH` can reset, and it may duplicate existing values; needs a maintenance window |

---

## 7. Risks and recommendations

**Safe now (read-only / low risk)**

* Query `v_catalog.sequences` for `session_cache_count`, `current_value`, `identity_table_name` and `allow_cycle` to see which tables use the default 250,000.
* Reconcile with `max(id)`, `count(*)` and `count(DISTINCT business_key)`; do not use `current_value` to detect gaps.
* Separate "number" from "business key" in the application: generate contiguous document numbers yourself with `ROW_NUMBER()` or an application-side generator.
* Monitoring query: `SELECT sequence_schema, sequence_name, identity_table_name, session_cache_count, current_value FROM v_catalog.sequences ORDER BY current_value DESC LIMIT 10;` (this machine started with 53 sequences; the highest, `short_url_log`, was at 6,000,000).

**Needs a change (window / approval)**

* Choose the cache at CREATE time: the default is fast for bulk loading; high-frequency single-row writes might use a smaller value such as `IDENTITY(1,1,1000)`, but measure first.
* `ALTER SEQUENCE ... CACHE / INCREMENT BY` changes allocation for future sessions only; it does not reclaim blocks already handed out. Confirm nothing depends on "continuous" numbers first.
* `ALTER SEQUENCE ... RESTART WITH` only affects future calls and **can duplicate numbers already used**; run it in a window and check for unique-key conflicts downstream.
* `CYCLE` is only for bounded codes (a 1–N loop counter) and accepts duplicates; never use it for a primary key.
* On a cluster, `ClusterSequenceCacheMode = 1` is the documented default for good reason (setting 0 makes nodes contend for the catalog lock at the same time). Multi-node behaviour cannot be validated on this machine; before scaling out, check per-node allocation and session counts.

---

## 8. References

* [CREATE SEQUENCE (Vertica 25.4)](https://docs.vertica.com/25.4.x/en/sql-reference/statements/create-statements/create-sequence/)
* [ALTER SEQUENCE (Vertica 25.4)](https://docs.vertica.com/25.4.x/en/sql-reference/statements/alter-statements/alter-sequence/)
* [IDENTITY sequences (Vertica 25.4)](https://docs.vertica.com/25.4.x/en/admin/working-with-native-tables/sequences/identity-sequences/)
* [Named sequences (Vertica 25.4)](https://docs.vertica.com/25.4.x/en/admin/working-with-native-tables/sequences/named-sequences/)
* [Sequence caching (Vertica 25.4)](https://docs.vertica.com/25.4.x/en/admin/working-with-native-tables/sequences/sequence-caching/)
* [Sequence types compared (Vertica 25.4)](https://docs.vertica.com/25.4.x/en/admin/working-with-native-tables/sequences/sequence-types-compared/)
* [NEXTVAL (Vertica 25.4)](https://docs.vertica.com/25.4.x/en/sql-reference/functions/data-type-specific-functions/sequence-functions/nextval/)
* [Column-constraint: IDENTITY arguments (Vertica 25.4)](https://docs.vertica.com/25.4.x/en/sql-reference/statements/create-statements/create-table/column-constraint/)
