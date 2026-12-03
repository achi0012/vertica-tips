---
layout: post_en
title: "Diagnosing Locks and Concurrency Contention in Vertica"
date: 2026-12-04 05:00:00 +0800
categories: vertica performance
tags: [vertica, locking, concurrency, v-monitor, ddl, blocking]
description: "Vertica's locks are table-level and transactional: INSERT and COPY take an I lock and run concurrently, UPDATE and DELETE take X, and DDL asks for O. On this host an uncommitted UPDATE made ALTER TABLE wait 21 seconds, a streaming COPY made it wait 12,312 ms, and an uncommitted INSERT made a DELETE wait 11,017 ms, while a plain SELECT blocked nothing at all (0 seconds). Waiting requests show up in v_monitor.locks as lock_scope='REQUESTED' with a NULL grant_timestamp, and give up after the default 300 seconds with ERROR 11692."
image: /assets/images/og/vertica-locks-concurrency-contention-en.png
faq:
  - q: "How do I find out who is blocking my ALTER TABLE?"
    a: "Query v_monitor.locks: a waiting request has lock_scope='REQUESTED' and a NULL grant_timestamp, while the holder shows lock_scope='TRANSACTION'. Join locks to itself on object_name (one side granted, one side requesting), then join each transaction_id to v_monitor.sessions to get session, statement, and elapsed wait. During a live conflict on this host that query returned one row showing 00:00:02.006297 of waiting."
  - q: "How long does Vertica wait for a lock before giving up?"
    a: "300 seconds by default (get_config_parameter('LockTimeout') = 300). With an uncommitted UPDATE holding an X lock, an ALTER TABLE on this host actually waited 303 seconds and returned ROLLBACK 11692: Unavailable: O lock table - timeout error Timed out O locking Table:article_lab_locks.orders2. X held by [user dbadmin (BEGIN)]."
  - q: "Does a SELECT block ALTER TABLE in Vertica?"
    a: "No. After reading 200,000 rows with SELECT count(*) inside an open transaction, v_monitor.locks had zero rows and a concurrent ALTER TABLE finished in 0 seconds. S locks only apply to SELECT at SERIALIZABLE isolation; at READ COMMITTED, which is this host's default, reads never enter the lock table."
  - q: "Can two COPY or INSERT statements run against the same table at once?"
    a: "Yes. INSERT and COPY take an I (Insert) lock, and multiple transactions can hold it simultaneously. Two concurrent INSERTs on this host both showed I / TRANSACTION as granted, 7 microseconds apart. I conflicts with X, though: an uncommitted INSERT made a DELETE wait 11,017 ms."
  - q: "Is it safe to kill the blocking session with close_session?"
    a: "It works, and it rolls back that session's open transaction. On this host the holder had updated 100 rows without committing; after close_session the waiting ALTER completed immediately and a count of amount = 999 returned 0, proving the update was rolled back. Anything else that session was doing disappears too, so confirm it is idle and not mid-batch first."
  - q: "Does is_committed = false in v_monitor.transactions mean someone forgot to commit?"
    a: "No. At query time this host had 12,186 of 21,964 transactions marked false, 7,273 of them internal Tuple Mover transactions (description contains Mergeout), and every read-only SELECT was recorded as false as well. The view is transaction history, not current state; current blocking is still found through the REQUESTED rows in v_monitor.locks."
---

<!--more-->

## The short version

When `ALTER TABLE` hangs in Vertica, it is almost never a deadlock. It is someone holding an open transaction on the same object. Five measured scenarios from this host:

- An **uncommitted UPDATE** holding X made another `ALTER TABLE` wait **21 seconds**, until the holder committed.
- A **streaming COPY** (2,000 rows over roughly 16 seconds) took an **I lock**, and `ALTER TABLE` waited **12,312 ms** behind it.
- An **uncommitted INSERT** made a `DELETE` wait **11,017 ms** — I conflicts with X.
- **Two INSERTs held I simultaneously**, both granted, 7 microseconds apart.
- A **plain SELECT blocked nothing**: 200,000 rows read inside an open transaction left `v_monitor.locks` empty, and `ALTER` finished in 0 seconds.

Diagnosis comes down to two columns: `lock_scope` and `grant_timestamp`. **A waiting request is `REQUESTED` with a NULL grant**; a holder is `TRANSACTION`. As for how long it waits, `LockTimeout` defaults to 300 seconds, and this host measured **303 seconds** before ending in `ROLLBACK 11692`.

The second half of the article gives three things you can copy: a who-blocks-whom query, the waits-for graph produced by `dump_locktable()`, and the exact order for clearing a block with `close_session()` including proof of the rollback. **This host is a single-node Community Edition instance, so distributed cross-node locking was not tested**; anything unmeasured is labelled as such.

## Test environment

| Item | Value |
|---|---|
| Database | Local `testdb`, Vertica Analytic Database **v25.4.0-0**, single node `v_testdb_node0001` |
| Lab schema | `article_lab_locks` (dropped with `CASCADE` at the end) |
| `orders` | 200,000 rows × 5 columns, 1.3 MB compressed |
| `stage` | Load target starting at 2 rows, ending at 2,002 |
| Concurrency | Independent `vsql-testdb` sessions driven from shell background processes |
| Observation | `v_monitor.locks`, `v_monitor.sessions`, `v_monitor.lock_usage`, `v_monitor.transactions`, `dump_locktable()` |

> Every output below comes from an actual run on 2026-12-04. Timestamps are this host's clock; no number is copied from a sample.

## 1. Three dimensions: object, mode, scope

### Object: the granularity is the table, not the row

`object_name` looks like `Table:article_lab_locks.orders`. There are no row locks and no `SELECT ... FOR UPDATE`. That means **two UPDATEs on the same table always queue**, whether or not they touch overlapping rows.

### Mode: I and X are the two you will meet

| lock_mode | Taken by | Measured here |
|---|---|---|
| `I` | INSERT, COPY | Two sessions granted simultaneously; ALTER waited 12,312 ms behind one |
| `X` | UPDATE, DELETE | ALTER waited 21 seconds behind one; DELETE waited 11,017 ms behind an INSERT |
| `O` | DDL (ALTER, DROP, TRUNCATE) | Every waiting DDL request appeared as `O` + `REQUESTED` |
| `S` / `SI` / `T` / `U` / `D` | Other documented modes (serializable reads, Tuple Mover, drop partition) | **Not observed in this lab**; not claimed |

The existence of `I` is the key to Vertica concurrency: **loads do not exclude each other**. Two `INSERT`s, or an `INSERT` and a `COPY`, can write the same table at the same time. `I` does conflict with `X`, which is why a day-time load overlapping a night-time delete produces DELETEs that wait ten-plus seconds.

The official compatibility matrix (excerpt for the three modes measured here):

| Requested → | I | X | O |
|---|---|---|---|
| **I** (held) | I (compatible) | X (waits) | O (waits) |
| **X** | X (waits) | X (waits) | O (waits) |
| **O** | O (waits) | O (waits) | O (waits) |

`O` is the strongest mode and is incompatible with everything; `I` is compatible only with itself and with `D` (drop partition). The two concurrent INSERTs and the DELETE waiting behind an INSERT each confirm one cell of this matrix.

### Scope: before the grant, the scope is REQUESTED

```sql
=> SELECT object_name, lock_mode, lock_scope, transaction_id,
          request_timestamp, grant_timestamp
   FROM v_monitor.locks;

           object_name           | lock_mode | lock_scope  |  transaction_id   |       request_timestamp       |        grant_timestamp
---------------------------------+-----------+-------------+-------------------+-------------------------------+-------------------------------
 Table:article_lab_locks.orders | X         | TRANSACTION | 45035996285634349 | 2026-12-04 05:04:06.969122+08 | 2026-12-04 05:04:06.969125+08
 Table:article_lab_locks.orders | O         | REQUESTED   | 45035996285634364 | 2026-12-04 05:04:14.00552+08  |
```

Two rows, one object, one holder (X) and one waiter (O). **There is no `is_granted` column** in `locks`; the test for waiting is `grant_timestamp IS NULL`. That is more reliable than a name would be, because grant and request can differ by 3 microseconds (first row) or by 20 seconds.

Once granted, the scope is almost always `TRANSACTION`, meaning it is held until the transaction ends. The documentation also lists `STATEMENT_LOCALPLAN`, `STATEMENT_COMPILE`, `STATEMENT_EXECUTE` and `TRANSACTION_POSTCOMMIT`, which are transient; on ordinary DML this host only ever showed `TRANSACTION`.

## 2. Five measured scenarios

### Scenario A: an uncommitted UPDATE blocks ALTER for 21 seconds

Session A runs `BEGIN; UPDATE ... 100 rows;` and deliberately does not commit; four seconds later session B runs `ALTER TABLE ... ADD COLUMN`.

```sql
-- Session A
=> BEGIN;
=> UPDATE article_lab_locks.orders SET amount = amount + 0 WHERE order_id <= 100;
 OUTPUT
--------
    100
(1 row)
-- ... then it sits for 25 seconds without sending COMMIT
```

B's wall-clock time was **21 seconds**, returning `ALTER TABLE` only after A committed. While B waited, it looked exactly like the `O / REQUESTED` row above.

A practical signal here: **the waiting row appears in `locks` but not in `v_monitor.query_requests`**. While B was stuck I ran:

```sql
=> SELECT session_id, statement_id, is_executing, request
   FROM v_monitor.query_requests WHERE is_executing;

             session_id             | statement_id | is_executing |                              request
------------------------------------+--------------+--------------+--------------------------------------------------------------------
 v_testdb_node0001-3431075:0x2498d8 |            1 | t            | select session_id, statement_id, ... where is_executing;
(1 row)
```

Only my own monitoring query was there. B's `ALTER` was absent because it had not even started executing. That shapes the remedy: `interrupt_statement()` needs `(session_id, statement_id)`, and **a statement waiting on a lock has no statement_id** (`v_monitor.sessions.statement_id` is NULL for it). The only way to stop a waiter is to close its session.

### Scenario B: COPY in progress blocks ALTER for 12.3 seconds

A Python producer fed 2,000 rows into `COPY ... FROM STDIN` at 8 ms per row (about 16 seconds total), and `ALTER TABLE` was issued four seconds in:

```sql
=> SELECT object_name, lock_mode, lock_scope, transaction_id, grant_timestamp
   FROM v_monitor.locks;

          object_name          | lock_mode | lock_scope  |  transaction_id   |        grant_timestamp
-------------------------------+-----------+-------------+-------------------+-------------------------------
 Table:article_lab_locks.stage | I         | TRANSACTION | 45035996285634652 | 2026-12-04 05:09:58.716599+08
```

Three seconds later there was an additional `O / REQUESTED` row whose `current_statement` was the `ALTER TABLE`. The ALTER waited **12,312 ms** in total — exactly until COPY consumed its last row.

This is why nightly batch loads stall DDL: not because the load is slow, but because **the whole table is under an I lock for the duration of the load**, and DDL has to queue behind it.

A small edge case worth knowing: if COPY loads zero rows (I tried `/dev/null`), it never opens a transaction at all:

```sql
=> COPY article_lab_locks.stage FROM LOCAL '/dev/null' DELIMITER ',';
 Rows Loaded
-------------
           0
INFO 2372:  Cannot commit; no transaction in progress
```

No transaction, no lock, and `v_monitor.locks` stays empty. If you use "is there a lock" to decide whether a COPY is still running, remember that boundary.

### Scenario C: an uncommitted INSERT blocks DELETE for 11 seconds

```sql
-- Session A
=> BEGIN;
=> INSERT INTO article_lab_locks.stage VALUES (9100,'holder');
-- no commit, sits for 14 seconds

-- Session B (3 seconds later)
=> DELETE FROM article_lab_locks.stage WHERE id = 9101;
```

The `locks` view during B:

```
 Table:article_lab_locks.stage | I  | TRANSACTION | 2026-12-04 05:11:08.825627+08 | 2026-12-04 05:11:08.825629+08
 Table:article_lab_locks.stage | X  | REQUESTED   | 2026-12-04 05:11:14.840826+08 |
```

DELETE waited **11,017 ms**. Note that it requests `X`, not `I`: the asymmetry matters. INSERTs coexist with each other, but any UPDATE or DELETE waits for all I locks to clear.

### Scenario C-2: three statements queue, and that is not a deadlock

With two DDLs waiting, `locks` shows one holder and several `REQUESTED` rows:

```
 Table:article_lab_locks.orders | X | TRANSACTION | 45035996285634417 | 2026-12-04 05:05:35.266683+08
 Table:article_lab_locks.orders | O | REQUESTED   | 45035996285634421 | (NULL)
 Table:article_lab_locks.orders | O | REQUESTED   | 45035996285634424 | (NULL)
```

Their `current_statement` values were `ADD COLUMN pad_e` and `ADD COLUMN pad_f`, requested three seconds apart. Both ALTERs eventually **succeeded in order** (each returned `ALTER TABLE`), because `O` conflicts with `O` and the documented rule is that when requests cannot be upgraded to a common mode, they queue and are granted in sequence.

The practical reading: **lock waiting in Vertica is a queue, not a cycle**. As long as the holder ends, waiters pass through in order. The real problem is a holder that never ends (application crashed, connection still open), which is what runs into the 300-second timeout. A deadlock on a single object cannot happen; it takes two objects locked in opposite order, which I did not construct here and do not claim.

### Scenario D: two INSERTs hold I at the same time

Same table, two sessions, each `BEGIN; INSERT;` and pausing for 8 seconds:

```
 Table:article_lab_locks.stage | I | TRANSACTION | 45035996285634700 | 2026-12-04 05:10:52.02072+08
 Table:article_lab_locks.stage | I | TRANSACTION | 45035996285634701 | 2026-12-04 05:10:52.020727+08
```

Both granted, **7 microseconds** apart. This is by design: parallel loading is one of Vertica's selling points. The corollary is that **a lock is not a problem**; a `REQUESTED` row is. Seeing `I` should not worry anyone.

### Scenario E: a plain SELECT blocks DDL for 0 seconds

This is the easiest one to get wrong. I ran `SELECT count(*)` over 200,000 rows inside an open transaction, sat in that transaction for 20 seconds, and then issued `ALTER TABLE` from another session:

```sql
=> SELECT object_name, lock_mode, lock_scope, transaction_id, grant_timestamp
   FROM v_monitor.locks;
 object_name | lock_mode | lock_scope | transaction_id | grant_timestamp
-------------+-----------+------------+----------------+-----------------
(0 rows)
```

`locks` was empty and the `ALTER TABLE` **completed in 0 seconds**.

So "the reports are running, we cannot change the table" is usually false in Vertica. What blocks DDL is **writing** (I or X), not reading. The documentation is precise about why: `S` locks apply to SELECT only at SERIALIZABLE isolation, and "select operations in READ COMMITTED transaction mode do not require S table locks" — which is this host's default, so reads never enter the lock table. That is also why online schema changes are far easier here than in an OLTP database.

### Cost comparison across the five scenarios

| Holder | Waiter | Wait | Reading |
|---|---|---|---|
| `UPDATE` (uncommitted) | `ALTER TABLE` | 21 s (until COMMIT) | X vs O |
| `COPY ... FROM STDIN` (2,000-row stream) | `ALTER TABLE` | 12,312 ms | I vs O |
| `INSERT` (uncommitted) | `DELETE` | 11,017 ms | I vs X |
| `INSERT` × 2 (concurrent) | each other | 0 (both granted) | I vs I compatible |
| `SELECT` (open transaction) | `ALTER TABLE` | 0 s | reads never enter the lock table |
| Idle after `BEGIN` | `ALTER TABLE` | ERROR 11692 at 303 s | ran into LockTimeout |

The last row comes from section 5. One conclusion covers the table: **the wait equals the lifetime of the holder's transaction**, regardless of how fast the waiting statement itself is.

## 3. Diagnosis: one query answers "who blocks whom"

```sql
=> SELECT w.object_name,
          hs.session_id            AS held_by,
          ws.session_id            AS waiting_session,
          ws.current_statement     AS waiting_statement,
          now() - w.request_timestamp AS waited
   FROM v_monitor.locks w
   JOIN v_monitor.locks h
     ON h.object_name = w.object_name
    AND h.grant_timestamp IS NOT NULL
   JOIN v_monitor.sessions hs ON hs.transaction_id = h.transaction_id
   JOIN v_monitor.sessions ws ON ws.transaction_id = w.transaction_id
   WHERE w.grant_timestamp IS NULL;

          object_name           |              held_by               |          waiting_session           |                       waiting_statement                       |     waited
--------------------------------+------------------------------------+------------------------------------+---------------------------------------------------------------+-----------------
 Table:article_lab_locks.orders | v_testdb_node0001-3431075:0x249d2d | v_testdb_node0001-3431075:0x249d35 | ALTER TABLE article_lab_locks.orders ADD COLUMN pad_hero int; | 00:00:02.006297
```

Three joins matter:

1. `locks` joined to itself on `object_name`, one side granted and one side requesting.
2. `locks.transaction_id` matches `sessions.transaction_id`, which yields `session_id`, `user_name` and `current_statement`.
3. `now() - request_timestamp` gives the wait directly, with no mental timestamp arithmetic.

The holder's `current_statement` is frequently empty, because it is sitting waiting for its client to send the next statement. **The blank is the clue**: it means an open transaction that is not doing anything, which usually means an application forgot to commit.

### dump_locktable(): the wait as a graph

```sql
=> SELECT dump_locktable();
```

It returns Graphviz DOT text (excerpt from this run):

```
digraph Lock_Wait_Graph {
graph [rankdir=BT label="\nNode 'v_testdb_node0001' Locktable (1 entries)
(This is a Waits-For graph
Circles are transactions, Squares are things locked
Edges from Txns to Oids ==> Txn waiting for Lock
Edges from Oids to Txns ==> Lock in use by Txn)\n" labelloc=t]
1[label="Table:article_lab_locks.orders(a0000002fbc1de)" shape=box];
2[label="Txn: a0000000b6090f \'BEGIN\'" shape=ellipse];
3[label="Txn: a0000000b60913 \'ALTER TABLE article_lab_locks.orders ADD COLUMN pad_hero int;\'" shape=ellipse];
1->2[label="X; TRANSACTION; 2026-12-04 05:18:40.835592+08; 2026-12-04 05:18:40.835593+08" color="red"];
3->1[label="O; TRANSACTION; 2026-12-04 05:18:46.845217+08; Null" color="purple"];
}
```

The function returns two graphs with the same content (a single-node view and a combined view); only the title differs. Paste the DOT into Graphviz and you have a ready-made waits-for diagram; the edge with `Null` is the waiter. **The transaction description in the graph reads `BEGIN`** — the session that only did `BEGIN` is the culprit.

![Waits-for graph: session A holds an X lock from an uncommitted UPDATE while session B's ALTER TABLE requests an O lock and waits 21 seconds]({{ '/assets/images/locks-waits-for-graph.svg' | relative_url }}){: loading="lazy" }

### lock_usage: the postmortem view of who waits

`v_monitor.locks` is now; `v_monitor.lock_usage` is a per-session cumulative record:

```sql
=> SELECT object_name, mode, wait_count, max_wait_time, max_hold_time
   FROM v_monitor.lock_usage
   WHERE wait_count > 0
   ORDER BY max_wait_time DESC LIMIT 5;

           object_name           | mode | wait_count |  max_wait_time  |  max_hold_time
---------------------------------+------+------------+-----------------+-----------------
 Table:article_lab_locks.orders | O    |          2 | 00:00:43.959367 | 00:00:00.003435
 Table:article_lab_locks.orders | O    |          2 | 00:00:38.963727 | 00:00:00.013822
 Table:article_lab_locks.stage  | O    |          2 | 00:00:09.295511 | 00:00:00.00281
 Table:article_lab_locks.stage  | X    |          2 | 00:00:07.980086 | 00:00:00.007972
```

The 43.9 and 39.0 second rows are ALTERs that got stuck during my repeated tests. The whole host has recorded only **31 waits** in its history (`sum(wait_count)`), with a maximum of 43.96 seconds — this single-node development box has essentially no lock contention, which is good news: it means the effects above are all mine, not environmental noise.

`max_hold_time` is in milliseconds while `wait_time` reaches seconds for the same rows, and that contrast is the whole story: **the lock is cheap; someone holding it is what costs.**

### Do not use transactions.is_committed to find forgotten commits

This is the trap that looks like a gift. `v_monitor.transactions` has an `is_committed` column, which appears purpose-built for finding "opened a transaction and never finished":

```sql
=> SELECT count(*) AS total,
          sum(CASE WHEN NOT is_committed THEN 1 ELSE 0 END) AS not_committed,
          sum(CASE WHEN NOT is_committed AND description ILIKE '%mergeout%' THEN 1 ELSE 0 END) AS tm_internal,
          sum(CASE WHEN isolation = 'SERIALIZABLE' THEN 1 ELSE 0 END) AS serializable,
          sum(CASE WHEN isolation = 'READ COMMITTED' THEN 1 ELSE 0 END) AS read_committed
   FROM v_monitor.transactions;

 total | not_committed | tm_internal | serializable | read_committed
-------+---------------+-------------+--------------+----------------
 21964 |         12186 |        7273 |        14653 |           7311
```

12,186 of 21,964 are false, and 7,273 of those are internal Tuple Mover transactions (their `description` contains `Mergeout`). Worse: **every read-only SELECT I ran was recorded as false too** — the query above becomes one of them, so re-running it will never give you my numbers. The view is transaction history, not a current-state snapshot; `is_committed = false` only means "this transaction did not end with COMMIT", which includes rollbacks, internal work, and the query you just ran.

The same view explains the SERIALIZABLE line in the timeout error: 14,653 transactions here carry SERIALIZABLE isolation (DDL and internal work) against 7,311 at READ COMMITTED (ordinary DML sessions).

To find current blocking, go back to the `REQUESTED` rows in `v_monitor.locks`.

## 4. Lock waits versus other kinds of "stuck"

| Symptom | REQUESTED row in `locks` | Present in `query_requests.is_executing` | Reading |
|---|---|---|---|
| Waiting for a table lock | yes | no | The main case in this article |
| Executing but slow | no | yes | Look at `execution_engine_profiles`, resource pools |
| Blocked on the client | no | no | `sessions.current_statement` blank, transaction open |
| Queued in a resource pool | no | yes | **Not tested** (no queue constructed here) |

The first two rows are measured. For the fourth I did not create pool queuing on testdb (it needs a pool configuration change), so it stays labelled "not tested" rather than becoming a conclusion. What is certain: **a REQUESTED row always means a lock wait**; its absence means look elsewhere.

## 5. Clearing it: look, wait, and only then close the session

### Step 1: confirm the holder is merely sitting on an open transaction

```sql
=> SELECT s.session_id, s.user_name, s.transaction_start,
          now() - s.transaction_start AS open_for,
          left(s.current_statement, 60) AS stmt
   FROM v_monitor.sessions s
   WHERE s.transaction_id IN (
     SELECT transaction_id FROM v_monitor.locks WHERE grant_timestamp IS NOT NULL
   );
```

A blank `current_statement` plus an `open_for` of several minutes means an application forgot to commit. The fastest fix is not to kill it, but to make that application commit.

### Step 2: wait. 300 seconds by default, 303 measured

I let a holder run for 340 seconds and left the waiter on defaults:

```
B end: 05:18:01 wall=303s
ROLLBACK 11692:  Unavailable: [Txn 0xa0000000b608d8] O lock table - timeout error
Timed out O locking Table:article_lab_locks.orders2. X held by [user dbadmin (BEGIN)].
Your current transaction isolation level is SERIALIZABLE
```

Three facts are in there: **the waiter wanted O, the object is orders2, and the holder is dbadmin with a transaction described as `BEGIN`**. The isolation line matters too: DDL transactions are recorded as SERIALIZABLE in `v_monitor.transactions` while ordinary DML sessions run READ COMMITTED, so DDL conflicts are judged more strictly.

`LockTimeout` is a database-level parameter (`get_config_parameter('LockTimeout')` = 300) and **cannot be changed per session with `SET LockTimeout = 8`** — 25.4 answers `ERROR 5286: Unsupported SET option LockTimeout`.

### Step 3: if you really must clear it, close_session

```sql
=> SELECT close_session('v_testdb_node0001-3431075:0x24994b');
                               closed
--------------------------------------------------------------------
 Session close command sent. Check v_monitor.sessions for progress.
```

Measured result: the waiting `ALTER TABLE` completed **immediately** (0 seconds) and `v_monitor.locks` went back to zero rows. What about the holder? I had it run `UPDATE ... SET amount = 999 WHERE order_id <= 100` first, then checked after the close:

```sql
=> SELECT count(*) FROM article_lab_locks.orders WHERE amount = 999;
 count
-------
     0
```

**All 100 rows were rolled back.** That is the semantics of `close_session`: closing a session means rolling it back, not committing it. It fits "the application died and the transaction is stuck"; it does not fit "that session is running an important batch" — for the latter you wait, or you ask the owner to commit.

## 6. Common mistakes and anti-patterns

1. **Restarting a node first.** A restart rolls back every open transaction and drops every session, with recovery measured in minutes, when 90 percent of cases are a single `BEGIN` sitting there. All three steps above are read-only and cost milliseconds.
2. **Assuming `BEGIN; ALTER TABLE ...; ROLLBACK;` undoes the DDL.** It does not. Measured here: after `BEGIN` → `ALTER TABLE ADD COLUMN rollback_me` → `ROLLBACK`, the column was **still present** in `v_catalog.columns` (count = 1). DDL commits implicitly; `ROLLBACK` only affects later DML.
3. **Using `SELECT count(*)` to decide whether a lock exists.** An empty `locks` does not mean all is well: the query may be queued in a pool, stuck in the client, or simply slow. Lock waits are identified by `REQUESTED` rows.
4. **Believing long queries block DDL.** Measured at 0 seconds. That misbelief makes teams avoid maintenance windows they could safely use.
5. **Calling `interrupt_statement` on a waiting statement.** A lock waiter has no `statement_id` (`sessions.statement_id` is NULL and `query_requests` does not contain it), so you get an empty value and a syntax error. Only `close_session` stops a waiter.
6. **Putting `v_monitor.transactions.is_committed` on a dashboard.** 12,186 of 21,964 rows were false here, and the count grows with every SELECT. As a health signal it only generates false alarms.

## 7. Risks and recommendations

**Safe now (read-only, low risk)**

- Wrap the who-blocks-whom query in an operations script and run it first when things hang, before looking at CPU.
- Alert on the count of `REQUESTED` rows in `v_monitor.locks` whose `now() - request_timestamp` exceeds 30 seconds. The historical maximum on this host was 43.96 seconds; a healthy environment should sit near zero.
- Review `max_wait_time` in `v_monitor.lock_usage` to find objects and sessions that wait repeatedly, and fix the application's transaction boundaries.

An alerting query can look like this; 0 means healthy:

```sql
=> SELECT count(*) AS stuck_waits
   FROM v_monitor.locks
   WHERE grant_timestamp IS NULL
     AND now() - request_timestamp > interval '30 seconds';
```

Why 30 seconds rather than 0: a DDL hitting a short-lived I lock (say a 2,000-row COPY) legitimately waits a few seconds, and that is healthy queuing. Anything past 30 seconds means the holder is not a short transaction but a forgotten one. The 21 s, 12.3 s and 11.0 s cases in this article all sit under that threshold — I built them deliberately, and real batch loads often exceed it.

**Requires change (window and approval)**

- Adjusting `LockTimeout` (`ALTER DATABASE ... SET PARAMETER`) — not done here; it is a database-wide parameter.
- Using `close_session` to break a block — it rolls back the other side's uncommitted work, so confirm that session is not mid-batch.
- Separating DDL from load schedules. It is the most effective "fix" and needs no privileges at all.

## 8. References

- [Lock modes (Vertica 26.1 documentation)](https://docs.vertica.com/26.1.x/en/admin/db-locks/lock-modes/): definitions of the U/T/S/I/IV/SI/X/D/O modes, the compatibility matrix, and lock strength.
- [LOCKS (Vertica 25.2 system table reference)](https://docs.vertica.com/25.2.x/en/sql-reference/system-tables/v-monitor-schema/locks/): the five `lock_scope` values and what `REQUESTED` means.
- [DB locks](https://docs.vertica.com/26.1.x/en/admin/db-locks/): object locks versus system locks.
- Local signatures from `\df interrupt_statement`, `\df close_session`, `\df dump_locktable` on 25.4.0-0.
