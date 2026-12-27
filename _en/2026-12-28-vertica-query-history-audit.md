---
layout: post_en
title: "Auditing Query History in Vertica: Finding Last Night's Runaways in 431,183 Rows"
date: 2026-12-28 05:00:00 +0800
categories: vertica operations monitoring
tags: [vertica, query-history, query-requests, audit, monitoring, resource-acquisitions]
description: "query_requests is not a complete audit trail; it is a quota-evicted rolling buffer. On testdb (Vertica v25.4.0-0, single node) at capture time it held 431,183 rows, oldest 2026-12-22 16:27, a window of about 5 days 12 hours; the same capture showed only 7,772 rows in resource_acquisitions with oldest 12-26 23:57, down from 10,465 rows five minutes earlier. This article lays out ten practical queries (slowest last night, failures, users, repeated queries, hot tables, hourly peaks, sessions, resource waits) and measures the cost of asking: count(*) 5,095.7 ms, grouping by request text 27,910.3 ms, with the audit queries themselves occupying the top of the slowest list at 29,390 ms."
image: /assets/images/og/vertica-query-history-audit-en.png
faq:
  - q: "How long does query_requests keep query history?"
    a: "On this machine it is not a fixed number of days; it is a Data Collector quota of 256,000 KB. Data from 2026-12-22 16:27:12 through 2026-12-28 05:13:57 was present at capture time: 431,183 rows spanning 5 days 12 hours 46 minutes. v_monitor.data_collector reports RequestsIssued disk_size_kb = 256,000, 1,345,817 retired records, lost_records = 0, and interval_time = 0 (no time cap). By contrast resource_acquisitions has only a 10,000 KB quota: the same capture held 7,772 rows with oldest 2026-12-26 23:57:23, about 29 hours; at 05:05 it still had 10,465 rows with oldest 12-26 22:55, so a batch rotated out within five minutes."
  - q: "How do you find the slowest queries from last night?"
    a: "Restrict start_timestamp to 2026-12-27 00:00:00+08 through 2026-12-28 05:00:00+08, exclude your own v_monitor lookups, and order by request_duration_ms descending. That window contained 8,564 requests, 334.0 seconds in total, 2 users, and 2,082 sessions. The ten slowest were all CTAS and INSERT statements left by dbadmin's benchmark article the previous morning (10,363, 10,328, 9,742, 9,660, 9,531 ms and so on); a2v_app's 6,282 QUERY requests took 55.8 seconds altogether, about 8.9 ms each."
  - q: "What is the difference between query_requests and query_profiles?"
    a: "query_requests is request-level: request_type, success, error_count, and the request text. query_profiles adds table_name, schema_name, and query_duration_us, which makes it the right place to rank tables by time. In this run both had 431,183 rows and the same oldest timestamp, 2026-12-22 16:27:12.748236, but only 162,201 of 431,196 query_profiles rows (37.6%) had a table_name. Also, query_start is a varchar; comparing it directly with a timestamptz fails with ERROR 4286: Operator does not exist: varchar > timestamptz."
  - q: "Can v_monitor.sessions be used to audit historical logins?"
    a: "No. sessions held exactly one row here (dbadmin from 127.0.0.1:36988, login_timestamp 2026-12-28 05:13:57), and joining query_requests to sessions returned 19 rows, all from the current session running this article's audit queries. To trace history by user, use user_name and session_id inside query_requests: a2v_app alone had 429,951 requests from 105,606 sessions inside the retention window."
  - q: "How long does querying query_requests itself take?"
    a: "Measured with \\timing: count(*) took 5,095.7 ms over 431,152 rows; count(*) with a six-hour filter took 3,566.7 ms for 88 rows; grouping by request text to find repeats took 27,910.3 ms; count(*) on query_profiles took 5,935.1 ms; resource_acquisitions count(*) took 352.2 ms. Audit queries are recorded too, which is why the top holds in the sysquery pool (29,379, 29,216, 29,151 ms) carry the timestamps of this article's own queries."
---
<!--more-->

---

## 1. Bottom line first

"Who ran what last night" takes ten-plus minutes in log files and one SQL statement against `v_monitor.query_requests`, provided the answer is still inside the retention window. Read-only checks on `testdb` (Vertica **v25.4.0-0**, single node) between 05:03 and 05:14 on 2026-12-28 showed:

- At capture time `query_requests` held **431,183 rows**, oldest **2026-12-22 16:27:12**, newest **2026-12-28 05:13:57**: a window of **5 days 12 hours 46 minutes**.
- Eviction is by **Data Collector quota**: `RequestsIssued` has `disk_size_kb = 256,000`, **1,345,817** records retired, `lost_records = 0`.
- `resource_acquisitions` has a **10,000 KB** quota and at the same capture held only **7,772 rows**, oldest **12-26 23:57:23**. At 05:05 it still held 10,465 rows, oldest 12-26 22:55, so **a batch rotated out inside five minutes**.
- `v_monitor.sessions` held **1 row** (the current session). It is not history. Historical users come from `query_requests.user_name`: `a2v_app` alone accounts for **429,951 requests from 105,606 sessions**.
- The window 12-27 00:00 to 12-28 05:00 held **8,564 requests, 334.0 seconds, 2 users, 2,082 sessions**. The ten slowest were all `dbadmin` CTAS/INSERT work left by the previous day's benchmark article, not application traffic.
- Querying the table is not cheap: `count(*)` **5,095.7 ms**, grouping by `request` text **27,910.3 ms**. This article's own audit queries appear among the slowest (**29,390 ms**), and all five longest `sysquery` holds (29,379 / 29,216 / 29,151 / 27,897 / 27,247 ms) match the timestamps of this article's queries.

In one sentence: **`query_requests` is a self-rotating rolling buffer, not an audit trail.** It can answer "last night" within the last few days; it cannot answer "that night three months ago". If you need the latter, persist daily snapshots yourself.

---

## 2. Lab environment

| Item | Value |
|------|-------|
| Database | `testdb`, Vertica Analytic Database **v25.4.0-0** |
| Node | one: `v_testdb_node0001`, `node_state = UP`, `node_address = 192.168.100.9` |
| Host | `total_memory_bytes = 32,969,662,464` (30.71 GiB), `processor_core_count = 6` |
| Session | `current_user = dbadmin`, `current_database = testdb`, `timezone = ROC` (+08) |
| Test objects | none. This article is read-only against `v_monitor`; no schema, table, or pool was created |
| Capture time | main snapshot **2026-12-28 05:13:57**; secondary snapshots 05:05 and 05:10 where stated |
| Tools | `vsql-testdb`, `\timing` |

One thing explains any apparently inconsistent numbers: **the act of querying is recorded**. Each SQL statement against `v_monitor` adds one or two rows to `query_requests`, so Q1 prints 431,183 while the total in Q7b is already 431,196, and `n` values differ by dozens across sections. Every number is tied to the timestamp of the output it came from; nothing was back-filled. Also note `v_monitor.error_messages` starts earlier (12-21 13:22) than `query_requests` (12-22 16:27): **each table's retention window has to be measured separately**, not inferred from another.

---

## 3. What the five tables actually hold

| Table | Rows at 05:13 | Grain | Oldest | Main use |
|-------|--------------:|-------|--------|----------|
| `v_monitor.query_requests` | 431,183 | one row per request | 12-22 16:27:12 | who, when, which SQL, how long, success |
| `v_monitor.query_profiles` | 431,183 | one row per request, plus table_name | 12-22 16:27:12 | slowest table, rows processed, duration_us |
| `v_monitor.resource_acquisitions` | 7,772 | one row per resource acquisition | 12-26 23:57:23 | which pool, queue wait, hold time, KB |
| `v_monitor.sessions` | 1 | current connections | 05:13:57 | who is connected right now, from where |
| `v_monitor.error_messages` | 10,065 | one row per error/warning | 12-21 13:22:45 | error text and error codes (warnings included) |

Retention is not "keep N days"; it is a **per-component disk quota (disk_size_kb)** in the Data Collector. `interval_time` is 0 on every component here (no time cap), so rows stay until the quota fills and the oldest are evicted. The proof is `retired_records` in `v_monitor.data_collector` (Q2). The official docs also state that `DISK_SIZE_KB` determines how much is retained; time policy is only an additional limit.

---

## 4. Ten queries, each with real output

Everything below is real output from `testdb` between 05:03 and 05:14 on 2026-12-28; the SQL can be copied as-is. Queries without `\timing` show results only.

### 1. Panorama and retention window: know how old your data can be

```sql
select 'query_requests' as tbl, count(*) as n,
       min(start_timestamp) as oldest, max(start_timestamp) as newest
from v_monitor.query_requests
union all
select 'resource_acquisitions', count(*), min(queue_entry_timestamp), max(acquisition_timestamp)
from v_monitor.resource_acquisitions
union all
select 'query_profiles', count(*), min(query_start::timestamptz), max(query_start::timestamptz)
from v_monitor.query_profiles
union all
select 'sessions', count(*), min(login_timestamp), max(login_timestamp)
from v_monitor.sessions
order by 1;
```

```text
          tbl          |   n    |            oldest             |            newest
-----------------------+--------+-------------------------------+-------------------------------
 query_profiles        | 431183 | 2026-12-22 16:27:12.748236+08 | 2026-12-28 05:13:57.643495+08
 query_requests        | 431183 | 2026-12-22 16:27:12.748236+08 | 2026-12-28 05:13:57.643495+08
 resource_acquisitions |   7772 | 2026-12-26 23:57:23.719154+08 | 2026-12-28 05:13:57.663022+08
 sessions              |      1 | 2026-12-28 05:13:57.633235+08 | 2026-12-28 05:13:57.633235+08
(4 rows)
```

Check one more table at the same time:

```sql
select count(*) as n, min(event_timestamp) as oldest, max(event_timestamp) as newest
from v_monitor.error_messages;
```

```text
   n   |            oldest             |            newest
-------+-------------------------------+-------------------------------
 10065 | 2026-12-21 13:22:45.812395+08 | 2026-12-28 05:14:06.109566+08
(1 row)
```

The point: on the same machine, on the same day, `query_requests` sees 5.5 days, `resource_acquisitions` sees 29 hours, and `sessions` sees this second. **Measure the window before drawing any "last night" conclusion**, or an evicted window will be mistaken for "nobody ran anything".

### 2. Quota and eviction: why 5.5 days and not 30

```sql
select component, table_name, disk_size_kb, interval_time,
       current_disk_records, retired_records, lost_records
from v_monitor.data_collector
where component in ('RequestsIssued','ResourceAcquisitions')
order by component;
```

```text
      component       |        table_name        | disk_size_kb | interval_time | current_disk_records | retired_records | lost_records
----------------------+--------------------------+--------------+---------------+----------------------+-----------------+--------------
 RequestsIssued       | dc_requests_issued       |       256000 | 0             |               431185 |         1345817 |            0
 ResourceAcquisitions | dc_resource_acquisitions |        10000 | 0             |                16752 |         2883928 |            0
(2 rows)
```

`RequestsIssued` gets 256,000 KB (250 MB): 431,185 records present, 1,345,817 retired, `lost_records = 0`. `ResourceAcquisitions` gets 10,000 KB and has retired 2,883,928 records. `lost_records = 0` matters: it means the memory buffer did not drop records on the way to disk; if it starts growing, query history has holes. The `current_disk_records` figures are raw Data Collector event counts and differ from the view's `count(*)` (7,772 vs 16,752); **row counts in this article always use the view's `count(*)`**.

### 3. Last night's answer: ten slowest plus totals

Define "last night" as 2026-12-27 00:00:00+08 to 2026-12-28 05:00:00+08, excluding your own `v_monitor` queries:

```sql
select to_char(start_timestamp,'MM-DD HH24:MI:SS') as ts, user_name, request_type,
       request_duration_ms as ms, left(request,60) as req
from v_monitor.query_requests
where start_timestamp >= timestamptz '2026-12-27 00:00:00+08'
  and start_timestamp <  timestamptz '2026-12-28 05:00:00+08'
  and request not ilike '%v_monitor.%'
order by request_duration_ms desc
limit 10;
```

```text
       ts       | user_name | request_type |  ms   |                             req
----------------+-----------+--------------+-------+--------------------------------------------------------------
 12-27 05:08:12 | dbadmin   | DDL          | 10363 | CREATE TABLE article_lab_bench.bench_t3 AS SELECT rn + 1 AS
 12-27 05:08:12 | dbadmin   | QUERY        | 10328 | INSERT INTO article_lab_bench.bench_t3 SELECT (s.rn + 1) AS
 12-27 05:07:23 | dbadmin   | DDL          |  9742 | CREATE TABLE article_lab_bench.bench_t2 AS SELECT rn + 1 AS
 12-27 05:07:23 | dbadmin   | QUERY        |  9660 | INSERT INTO article_lab_bench.bench_t2 SELECT (s.rn + 1) AS
 12-27 05:03:06 | dbadmin   | DDL          |  9531 | CREATE TABLE article_lab_bench.bench_big2 AS SELECT rn + 1 A
 12-27 05:03:06 | dbadmin   | QUERY        |  9491 | INSERT INTO article_lab_bench.bench_big2 SELECT (s.rn + 1) A
 12-27 05:06:41 | dbadmin   | DDL          |  9430 | CREATE TABLE article_lab_bench.bench_t AS SELECT rn + 1 AS i
 12-27 05:06:41 | dbadmin   | QUERY        |  9379 | INSERT INTO article_lab_bench.bench_t SELECT (s.rn + 1) AS i
 12-27 05:02:32 | dbadmin   | DDL          |  8584 | CREATE TABLE article_lab_bench.bench_big AS SELECT rn + 1 AS
 12-27 05:02:32 | dbadmin   | QUERY        |  8543 | INSERT INTO article_lab_bench.bench_big SELECT (s.rn + 1) AS
(10 rows)
```

The same window summed by user and type:

```sql
select user_name, request_type, count(*) as n,
       round(sum(request_duration_ms)/1000.0,1)::float8 as total_s,
       max(request_duration_ms) as max_ms
from v_monitor.query_requests
where start_timestamp >= timestamptz '2026-12-27 00:00:00+08'
  and start_timestamp <  timestamptz '2026-12-28 05:00:00+08'
group by 1,2 order by 3 desc limit 8;
```

```text
 user_name | request_type |  n   | total_s | max_ms
-----------+--------------+------+---------+--------
 a2v_app   | QUERY        | 6282 |    55.8 |   1532
 a2v_app   | SET          | 2025 |     0.1 |      1
 dbadmin   | QUERY        |  201 |   217.7 |  10328
 dbadmin   | DDL          |   31 |    59.2 |  10363
 dbadmin   | UTILITY      |   17 |     1.2 |    642
 dbadmin   | SHOW         |    4 |       0 |      4
 dbadmin   | SET          |    3 |       0 |      0
 dbadmin   | TRUNCATE     |    1 |       0 |      5
(8 rows)
```

```text
  n   | total_s | users | sessions
------+---------+-------+----------
 8564 |     334 |     2 |     2082
(1 row)
```

Reading: 8,564 requests and 334.0 seconds in total. `dbadmin` had only 257 requests yet consumed 278.1 seconds (201 QUERYs 217.7 s, 31 DDLs 59.2 s, the rest small); `a2v_app` sent 8,307 requests (6,282 QUERY + 2,025 SET) for 55.9 seconds. All ten slowest were CTAS and INSERT statements from the benchmark lab run at dawn on 12-27, matching the previous article's lab tables. **Without checking first, "dbadmin averages 1,006.8 ms, a2v_app averages 7.1 ms" could make the app look innocent and the DBA look reckless**; the DBA's average is driven by a handful of table builds, while the app fires `SELECT 1` across tens of thousands of short-lived sessions.

### 4. Failed queries: 36, or 0.008%

```sql
select success, count(*) as n,
       round(100.0*count(*)/sum(count(*)) over (),3)::float8 as pct
from v_monitor.query_requests group by 1 order by 1;
```

```text
 success |   n    |  pct
---------+--------+-------
 f       |     36 |  0.008
 t       | 431152 | 99.991
         |      1 |      0
(3 rows)
```

The single NULL `success` row is **the query currently running** (the one reading this table). Failures are 0.008%, concentrated on a few lab days:

```sql
select user_name, date_trunc('day', start_timestamp) as day, count(*) as n
from v_monitor.query_requests where success=false group by 1,2 order by 3 desc;
```

```text
      user_name       |          day           | n
----------------------+------------------------+----
 article_lab_mem_user | 2026-12-24 00:00:00+08 | 14
 dbadmin              | 2026-12-23 00:00:00+08 | 12
 dbadmin              | 2026-12-24 00:00:00+08 |  8
 dbadmin              | 2026-12-26 00:00:00+08 |  2
(4 rows)
```

```sql
select to_char(start_timestamp,'MM-DD HH24:MI:SS') as ts, user_name, error_count,
       request_duration_ms as ms, left(request,70) as req
from v_monitor.query_requests where success=false
order by start_timestamp desc limit 5;
```

```text
       ts       |      user_name       | error_count |  ms  |                           req
----------------+----------------------+-------------+------+---------------------------------------------------------
 12-26 05:10:30 | dbadmin              |           1 | 2561 | select session_id, transaction_id, statement_id, query_
 12-26 05:10:11 | dbadmin              |           1 | 2837 | select session_id, transaction_id, statement_id, query_
 12-24 05:11:59 | article_lab_mem_user |           1 |    2 | SELECT count(*) AS n FROM (SELECT id, payload FROM arti
 12-24 05:11:41 | article_lab_mem_user |           1 |    3 | SELECT count(*) AS n FROM (SELECT id, payload FROM arti
 12-24 05:10:02 | dbadmin              |           1 |    0 | SELECT get_config_parameter('MaxQueryMemorySize');
(5 rows)
```

The failures are from earlier articles' memory experiments, not a business account. Note that **`error_messages` is not a failed-query table**: it held 10,065 rows back to 12-21 13:22 while `query_requests` showed only 36 `success = false` rows, because `error_messages` also collects WARNING and NOTICE. The largest group is mergeout warnings:

```sql
select error_code, left(message,60) as msg, count(*) as n
from v_monitor.error_messages group by 1,2 order by 3 desc limit 4;
```

```text
 error_code |                             msg                              |  n
------------+--------------------------------------------------------------+------
   67264837 | A Mergeout operation is already in progress on projection a2 | 9309
   84148677 | Detected slow delete for projection a2v.instance_super       |  581
   33554534 | Current system KSAFE level is not fault tolerant             |   27
   16932996 | Relation "value" does not exist                              |   15
(4 rows)
```

So use `query_requests.success = false` to find which SQL failed, and `error_messages` for the original error text and code, knowing most of it is background warnings.

### 5. User volume: 99.71% of requests come from one account

```sql
select user_name, count(*) as n,
       round(sum(request_duration_ms)/1000.0,1)::float8 as total_s,
       round(avg(request_duration_ms),1)::float8 as avg_ms,
       max(request_duration_ms) as max_ms,
       round(100.0*count(*)/sum(count(*)) over (),2)::float8 as pct
from v_monitor.query_requests group by 1 order by n desc;
```

```text
      user_name       |   n    | total_s | avg_ms | max_ms |  pct
----------------------+--------+---------+--------+--------+-------
 a2v_app              | 429951 |  3039.2 |    7.1 |   1532 | 99.71
 dbadmin              |   1198 |  1205.1 | 1006.8 |  29390 |  0.28
 article_lab_mem_user |     44 |    29.8 |  678.1 |   3757 |  0.01
(3 rows)
```

Note `dbadmin`'s `max_ms = 29,390` is this article's own audit query (see section 5 on cost), not production work. The real traffic is `a2v_app`: 429,951 requests, 3,039.2 seconds, 7.1 ms average.

### 6. Most repeated queries: `SELECT 1` 54,058 times

```sql
select count(*) as n, round(avg(request_duration_ms),2)::float8 as avg_ms, left(request,90) as req
from v_monitor.query_requests
where request_type='QUERY' and success
group by request
having count(*) > 10
order by n desc limit 10;
```

```text
   n   | avg_ms |                                                 req
-------+--------+-----------------------------------------------------------------------------------------------------
 54058 |   4.25 | SELECT 1
 54057 |   4.83 | SELECT cfg_value FROM a2v.app_config WHERE cfg_key = 'key.fingerprint.enforce'
 27030 |   9.88 | UPDATE a2v.node_command SET status='done', finished_at=NOW(), note='節點重啟後確認生效' WHERE node_
 27030 |   8.96 | SELECT DISTINCT master_key_fp FROM a2v.instance WHERE node_id <> '82063e96-16bb-4690-81d7-
 27030 |   6.07 | DELETE FROM a2v.instance WHERE node_key = 'host09:8096' AND node_id <> '82063e96-16bb-4690
 27028 |   6.19 | DELETE FROM a2v.instance WHERE node_key = 'host09:8099' AND node_id <> 'dc3bf345-4120-4d2c
 27028 |   9.89 | UPDATE a2v.node_command SET status='done', finished_at=NOW(), note='節點重啟後確認生效' WHERE node_
 27027 |   9.03 | SELECT DISTINCT master_key_fp FROM a2v.instance WHERE node_id <> 'dc3bf345-4120-4d2c-af88-
   122 | 593.98 | SELECT sum(length(payload)) AS s FROM article_lab_bench.bench_fact
    40 |  747.2 | SELECT sum(length(payload)) FROM article_lab_bench.bench_big
(10 rows)
```

The value of this list is not catching plagiarism; it is **spotting polling and connection churn**. `SELECT 1` ran 54,058 times at 4.25 ms average, 229.7 seconds in total; the fingerprint lookup on `app_config` ran 54,057 times at 4.83 ms. Meanwhile `a2v_app`'s 429,951 requests spread across 105,606 sessions, **about 4.07 requests per session**. That is the signal for the connection-pool article that follows.

### 7. Hottest tables: `query_requests` has no table name, switch to `query_profiles`

```sql
select schema_name, table_name, count(*) as n,
       round(sum(query_duration_us)/1000.0,1)::float8 as total_ms,
       round(avg(query_duration_us)/1000.0,1)::float8 as avg_ms,
       round(max(query_duration_us)/1000.0,1)::float8 as max_ms
from v_monitor.query_profiles
where table_name is not null and table_name <> ''
group by 1,2 order by total_ms desc limit 10;
```

```text
    schema_name    |  table_name  |   n    | total_ms  | avg_ms  | max_ms
-------------------+--------------+--------+-----------+---------+---------
 a2v               | instance     | 108116 | 1522724.6 |    14.1 |  1532.5
 a2v               | node_command |  54058 |  536120.8 |     9.9 |  1018.1
 article_lab_bench | bench_fact   |      3 |   22926.4 |  7642.1 | 12983.8
 article_lab_bench | bench_t2     |      2 |   18039.5 |  9019.8 |  9660.3
 article_lab_bench | bench_t3     |      1 |   10327.9 | 10327.9 | 10327.9
 article_lab_bench | bench_big2   |      1 |    9491.1 |  9491.1 |  9491.1
 article_lab_bench | digits       |      2 |    9382.7 |  4691.4 |  4692.6
 article_lab_bench | bench_t      |      1 |    9379.6 |  9379.6 |  9379.6
 article_lab_bench | bench_big    |      1 |    8543.2 |  8543.2 |  8543.2
 article_lab_mem   | sortlab      |      1 |    7552.2 |  7552.2 |  7552.2
(10 rows)
```

Coverage check:

```text
 with_table | total
------------+--------
     162201 | 431196
(1 row)
```

Only 162,201 of 431,196 rows (37.6%) carry `table_name`, and 108,116 + 54,058 = 162,174 comes from just two tables; `SET`, `DDL`, and `SHOW` have none. **Rank tables with `query_profiles`; filter by account or success with `query_requests`; the two agree on request count (431,183 each).**

### 8. When the load peaks: 23:00 is busiest, 15:00 quietest

```sql
select extract(hour from start_timestamp) as hr, count(*) as n,
       round(avg(request_duration_ms),1)::float8 as avg_ms,
       max(request_duration_ms) as max_ms
from v_monitor.query_requests group by 1 order by 2 desc limit 6;
```

```text
 hr |   n   | avg_ms | max_ms
----+-------+--------+--------
 23 | 24314 |    7.1 |    625
 21 | 24070 |    6.9 |    795
 22 | 23992 |      7 |   1013
  0 | 23879 |    7.4 |   1532
  1 | 22967 |    6.9 |    140
 20 | 22118 |    6.9 |    126
(6 rows)
```

The quietest hour is 15:00 with 10,523 requests. Hours are shown in the session's `timezone = ROC`; in a UTC session the same 23:00 bucket would land at 15:00, so confirm `SHOW timezone` before scheduling maintenance off this chart. This distribution covers the full 5.5 days, not one day; 12-27 (a Sunday) had only 8,564 requests between 00:00 and 05:08, then almost no `a2v_app` traffic.

### 9. `sessions` has one row; historical users live in `query_requests`

```sql
select session_id, user_name, client_hostname, client_type,
       to_char(login_timestamp,'MM-DD HH24:MI:SS') as login
from v_monitor.sessions;
```

```text
            session_id            | user_name | client_hostname  | client_type |     login
----------------------------------+-----------+------------------+-------------+----------------
 v_testdb_node0001-11219:0x25355b | dbadmin   | 127.0.0.1:36988  | vsql        | 12-28 05:13:57
(1 row)
```

```sql
select user_name, count(distinct session_id) as sessions, count(*) as requests
from v_monitor.query_requests group by 1 order by 2 desc;
```

```text
      user_name       | sessions | requests
----------------------+----------+----------
 a2v_app              |   105606 |   429951
 dbadmin              |      337 |     1205
 article_lab_mem_user |       44 |       44
(3 rows)
```

If you naively join history to `sessions`:

```sql
select count(*) as joined_rows
from v_monitor.query_requests q
join v_monitor.sessions s on q.session_id = s.session_id;
```

```text
 joined_rows
-------------
          19
(1 row)
```

Nineteen rows, all from the current `vsql` session running this article's queries. **`sessions` is "who is connected now", not a login history**; to trace what someone ran yesterday, use `query_requests.user_name` and `session_id`, not a join against `sessions`.

### 10. Resource acquisitions: who queued, for how long, how much memory

```sql
select pool_name, count(*) as n,
       round(avg(duration_ms),1)::float8 as avg_ms, max(duration_ms) as max_ms,
       max(memory_inuse_kb) as max_kb
from v_monitor.resource_acquisitions group by 1 order by 2 desc;
```

```text
       pool_name        |  n   | avg_ms | max_ms | max_kb
------------------------+------+--------+--------+---------
 general                | 5462 |   32.3 |  10171 | 6700576
 sysquery               | 1247 |  451.9 |  29379 | 2699999
 tm                     | 1074 |    9.6 |     43 |   97835
 article_lab_bench_pool |    8 | 3229.4 |   7382 |  498073
(4 rows)
```

```sql
select round(avg(extract(epoch from acquisition_timestamp - queue_entry_timestamp))*1000,1)::float8 as avg_wait_ms,
       round(max(extract(epoch from acquisition_timestamp - queue_entry_timestamp))*1000,1)::float8 as max_wait_ms
from v_monitor.resource_acquisitions;
```

```text
 avg_wait_ms | max_wait_ms
-------------+-------------
         0.6 |      1665.1
(1 row)
```

Longest queue waits:

```sql
select to_char(queue_entry_timestamp,'MM-DD HH24:MI:SS') as queued, pool_name,
       round(extract(epoch from acquisition_timestamp - queue_entry_timestamp)*1000,1)::float8 as wait_ms,
       duration_ms as hold_ms, memory_inuse_kb as kb
from v_monitor.resource_acquisitions
order by extract(epoch from acquisition_timestamp - queue_entry_timestamp) desc limit 5;
```

```text
     queued     | pool_name | wait_ms | hold_ms |   kb
----------------+-----------+---------+---------+---------
 12-27 05:05:31 | general   |  1665.1 |    1232 | 4204878
 12-27 05:05:31 | general   |  1478.9 |    1438 | 4204878
 12-27 05:05:31 | general   |  1351.5 |    1574 | 4204878
 12-27 00:19:45 | tm        |     1.2 |       7 |   97835
 12-27 00:16:45 | tm        |     0.7 |      10 |   97835
(5 rows)
```

Longest holds:

```text
      acq       | pool_name | hold_ms |   kb
----------------+-----------+---------+---------
 12-28 05:06:21 | sysquery  |   29379 | 1611480
 12-28 05:14:33 | sysquery  |   29216 | 1611480
 12-28 05:10:20 | sysquery  |   29151 | 1611480
 12-28 05:07:53 | sysquery  |   27897 | 1587927
 12-28 05:03:34 | sysquery  |   27247 | 1592023
(5 rows)
```

Average wait is only **0.6 ms**, max 1,665.1 ms (three general acquisitions at 05:05 on 12-27 asking for 4,204,878 KB). The long holds are `sysquery` at 29,379 / 29,216 / 29,151 ms, **all of them this article's own `query_requests` reads**, timestamped 05:03–05:14. That is the most useful warning here: **monitoring queries consume resources and enter history themselves; think about cost before putting an audit SQL into a high-frequency schedule.**

---

## 5. Cost: how slow is querying history itself?

Measured with `\timing` around 05:06 on the same machine and session:

| Query | Rows | Time |
|-------|-----:|-----:|
| `select count(*) from v_monitor.query_requests` | 431,152 | **5,095.7 ms** |
| same plus `where start_timestamp >= now() - interval '6 hours'` | 88 | **3,566.7 ms** |
| same plus `user_name = 'a2v_app'` | 429,951 | 5,706.5 ms |
| `query_requests` grouped by `request` (Q6) | 21 groups | **27,910.3 ms** |
| `select count(*) from v_monitor.query_profiles` | 431,153 | **5,935.1 ms** |
| `select count(*) from v_monitor.resource_acquisitions` | 7,745 | 352.2 ms |

Three conclusions:

1. **A full scan of `query_requests` is seconds, not milliseconds.** Even with a six-hour predicate, `count(*)` still took 3,566.7 ms because there is no useful partition pruning; for speed, narrow the columns and use `LIMIT`, or start from `query_profiles` to find the table.
2. **Grouping by request text is the most expensive (27,910.3 ms)**, because it reads the 64,000-character `request` column and hashes it. For duplicate hunting, restrict the time window and `request_type='QUERY'`.
3. **Audit queries put themselves on the board**: the top three were 29,390 ms at 05:06:21, 27,254 ms at 05:03:34, and 12,842 ms at 05:03:12; Q7 and Q3a each exceeded ten seconds while running. The single `is_executing` row in `query_requests` is likewise the query reading the table itself (the same observation as the EON monitoring article).

---

## 6. Common mistakes and anti-patterns

1. **Joining `v_monitor.sessions` as if it were login history.** `sessions` had one row here, and the join returned 19 rows, all from the current session. Use `query_requests.user_name` for history; ended sessions exist only in `query_requests`.
2. **Comparing `query_start` (varchar) with a timestamp directly.** The actual error is `ERROR 4286: Operator does not exist: varchar > timestamptz`. Cast `query_profiles.query_start::timestamptz`; also `query_start_epoch` is not a Unix epoch (2,999,991 mapped to 2026-12-26 05:04:33 here), so do not feed it to `to_timestamp()`.
3. **Treating `query_requests` as a complete audit trail.** Eviction starts when the quota fills: `retired_records = 1,345,817` and only 5 days 12 hours remained; `resource_acquisitions` kept about 29 hours and a batch rotated out inside the five minutes of this test (10,465 → 7,772 rows, oldest 22:55 → 23:57). Compliance audit needs its own persistence and a watch on `lost_records`.
4. **Running a full-table audit every minute in cron.** One `count(*)` is 5.1 s and the grouping query is 27.9 s; each run also adds rows and ranks itself as slowest. Fix the window, add `LIMIT`, lower the frequency, or store a minute-level summary in your own schema.
5. **Using `query_requests` to find the slowest table.** It has no `table_name`; and even `query_profiles` had a table name for only 37.6% of rows (162,201 / 431,196). Either use `query_profiles` and accept the 37.6% coverage, or match table names inside the `request` text.
6. **Ignoring time zone and self-reference.** `start_timestamp` is `timestamptz` rendered in the session's `timezone = ROC` (+08); the definition of "last night" depends on it. And the top five slowest included 29,390 ms from the article itself; without excluding `v_monitor.%` a monitoring query looks like an application incident.

---

## 7. Risks and recommendations

**Do now (read-only, low risk)**

- Make Q1 (window check) and Q2 (quota / `retired_records` / `lost_records`) the first step every day: confirm the data still exists before saying anything about last night.
- Keep three templates with fixed windows: slowest last night (Q3a, excluding `v_monitor.%`), failures (Q4a–Q4c, fixed day), user volume (Q5, fixed start and end).
- Use `query_profiles` for hot tables (Q7), knowing only 37.6% of rows have `table_name`.
- Watch `v_monitor.data_collector.lost_records`; it is 0 here, and any growth means holes in query history.
- For trends beyond a few days, schedule your own `date_trunc('hour')` summaries into your own schema or an external store; do not expect `query_requests` to keep them.

**Requires change (window / approval)**

- Retention is adjusted with functions such as `set_data_collector_policy('RequestsIssued', memKB, diskKB)` (`DISK_SIZE_KB` sets retention; a time policy adds a cap). The docs warn this affects Data Collector memory buffering and disk. Per the rules, this run **did not execute** it, only read the policy.
- On EON, `query_requests` and `resource_acquisitions` are per-node Data Collector data; inspect `node_name` and confirm whether the `v_monitor` view aggregates across nodes. This article tested only `testdb`; retention differences on eondb were not verified.

---

## 8. References

- Vertica docs: `v_monitor.query_requests` — https://docs.vertica.com/26.1.x/en/sql-reference/system-tables/v-monitor-schema/query-requests
- Vertica docs: `v_monitor.query_profiles` — https://docs.vertica.com/23.4.x/en/sql-reference/system-tables/v-monitor-schema/query-profiles/
- Vertica docs: `v_monitor.resource_acquisitions` — https://docs.vertica.com/23.4.x/en/sql-reference/system-tables/v-monitor-schema/resource-acquisitions/
- Vertica docs: Configuring data retention policies — https://docs.vertica.com/23.4.x/en/admin/monitoring/data-collector-utility/configuring-data-retention-policies
- Vertica docs: `SET_DATA_COLLECTOR_POLICY` — https://docs.vertica.com/23.4.x/en/sql-reference/functions/management-functions/data-collector-functions/set-data-collector-policy

> All numbers were measured on `testdb` (v25.4.0-0) between 05:03 and 05:14 on 2026-12-28. During the run this article's queries moved `query_requests` from 431,124 to 431,196 rows and rotated `resource_acquisitions` from 10,465 down to 7,772; cite the capture time when quoting them.
