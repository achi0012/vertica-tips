---
layout: post
title: "Vertica 查詢歷史稽核：query_requests 43.1 萬列裡找「昨晚誰在跑什麼」"
date: 2026-12-28 05:00:00 +0800
categories: vertica operations monitoring
tags: [vertica, query-history, query-requests, audit, monitoring, resource-acquisitions]
description: "query_requests 不是完整審計軌跡，而是一個配額淘汰的滾動緩衝。本次在 testdb（Vertica v25.4.0-0 單節點）實查：擷取時 431,183 列、最舊 2026-12-22 16:27，保留約 5 天 12 小時；同一次 resource_acquisitions 只有 7,772 列、最舊 12-26 23:57，五分鐘前還是 10,465 列。本文整理 10 支查詢（昨晚最慢、失敗、使用者、重複、熱表、時段、session、資源等待），並實測查一次的代價：count(*) 5,095.7 ms、依 request 分組 27,910.3 ms，而稽核查詢自己佔了最慢榜 29,390 ms。"
image: /assets/images/og/vertica-query-history-audit-zh.png
faq:
  - q: "query_requests 的查詢歷史保留多久？"
    a: "本機不是固定天數，而是 256,000 KB 的 Data Collector 配額。2026-12-22 16:27:12 到 2026-12-28 05:13:57 的資料都在，擷取時 431,183 列、跨度 5 天 12 小時 46 分；v_monitor.data_collector 顯示 RequestsIssued 的 disk_size_kb = 256,000、已淘汰 1,345,817 列、lost_records = 0，interval_time = 0（未設時間上限）。對照 resource_acquisitions 配額只有 10,000 KB，同一次擷取剩 7,772 列、最舊 2026-12-26 23:57:23，約 29 小時；而且 05:05 時它還有 10,465 列、最舊 12-26 22:55，5 分鐘內就換掉了一批。"
  - q: "怎麼找昨晚最慢的查詢？"
    a: "把 start_timestamp 限定在 2026-12-27 00:00:00+08 到 2026-12-28 05:00:00+08，排除自己對 v_monitor 的查詢，再依 request_duration_ms 降序取 10 筆。這個窗口有 8,564 筆請求、合計 334.0 秒、2 個使用者、2,082 個 session；最慢 10 筆全是 dbadmin 在前一篇 benchmark 文章留下的 CTAS／INSERT（10,363、10,328、9,742、9,660、9,531 ms…），a2v_app 的 6,282 筆 QUERY 合計 55.8 秒（平均約 8.9 ms）。"
  - q: "query_requests 和 query_profiles 差在哪？"
    a: "query_requests 是 request 層，有 request_type、success、error_count、request 原文；query_profiles 多了 table_name、schema_name 與 query_duration_us，適合找「哪張表在燒時間」。本次兩表列數同為 431,183、最舊時間同為 2026-12-22 16:27:12.748236，但 query_profiles 只有 162,201 列（37.6%）有 table_name；另外 query_start 是 varchar，直接跟 timestamptz 比會回 ERROR 4286: Operator does not exist: varchar > timestamptz。"
  - q: "v_monitor.sessions 可以拿來查歷史登入嗎？"
    a: "不行。本次 sessions 只有 1 列（dbadmin 從 127.0.0.1:36988 連入，login_timestamp 2026-12-28 05:13:57），把 query_requests join sessions 只回 19 列，全部是本文當下 session 自己跑的查詢。要按使用者追歷史，query_requests 本身就帶 user_name 與 session_id：a2v_app 在保留窗口內有 429,951 筆 requests、來自 105,606 個 session。"
  - q: "查 query_requests 本身要花多久？"
    a: "本次 \\timing 實測：count(*) 5,095.7 ms（431,152 列）、加 6 小時條件的 count(*) 3,566.7 ms（88 列）、依 request 原文分組找重複查詢 27,910.3 ms；query_profiles 的 count(*) 5,935.1 ms，resource_acquisitions 只要 352.2 ms。稽核查詢自己也會被記錄，所以最慢榜前五名出現 29,390／29,216／29,151 ms 的 sysquery 持有紀錄，時間戳正是本文的查詢。"
---
<!--
AI Summary: 2026-12-28 在 testdb（Vertica v25.4.0-0、單節點、6 核、32,969,662,464 bytes RAM、timezone ROC）唯讀實測 v_monitor 查詢歷史：query_requests/query_profiles 各 431,183 列（最舊 2026-12-22 16:27:12、擷取 05:13:57，跨度 5 天 12 小時 46 分、配額 256,000 KB、已淘汰 1,345,817 列、lost 0），resource_acquisitions 7,772 列（最舊 12-26 23:57、配額 10,000 KB、已淘汰 2,883,928 列；05:05 為 10,465 列／最舊 12-26 22:55），sessions 1 列，error_messages 10,065 列（最舊 12-21 13:22）。整理 10 支查詢並貼真實輸出：昨晚窗口 8,564 筆／334.0 秒／2 使用者／2,082 session，最慢 10 筆為 dbadmin benchmark CTAS/INSERT（10,363–8,543 ms）；失敗 36 筆（0.008%）；a2v_app 429,951 筆占 99.71%、3,039.2 秒、平均 7.1 ms；dbadmin 1,198 筆、1,205.1 秒、平均 1,006.8 ms、最大 29,390 ms；重複查詢 SELECT 1 54,058 次（4.25 ms）；熱表 a2v.instance 108,116 次／1,522,724.6 ms；時段尖峰 23 時 24,314 筆、最少 15 時 10,523 筆；query_profiles 僅 162,201/431,196 列有 table_name；join sessions 只回 19 列；average resource wait 0.6 ms、max 1,665.1 ms；>1,000 ms 查詢 195 筆／947.3 秒。稽核成本：count(*) 5,095.7 ms、6h 條件 count 3,566.7 ms、group by request 27,910.3 ms、query_profiles count 5,935.1 ms、RA count 352.2 ms。全程唯讀，未建任何 lab 物件。
AI Keywords: Vertica, query_requests, query_profiles, resource_acquisitions, data collector, query history, audit, retention, v_monitor, 25.4
-->
<!--more-->

---

## 一、先講結論

「昨晚誰在跑什麼」這個問題，在日誌檔裡要找十幾分鐘，在 `v_monitor.query_requests` 裡只要一支 SQL，前提是**你要的答案還在保留窗口內**。本次在 `testdb`（Vertica **v25.4.0-0**、單節點）唯讀實查（2026-12-28 05:03–05:14）：

- `query_requests` 擷取時 **431,183 列**，最舊 **2026-12-22 16:27:12**、最新 **2026-12-28 05:13:57**，窗口 **5 天 12 小時 46 分**。
- 它靠 **Data Collector 配額**輪替：`RequestsIssued` 的 `disk_size_kb = 256,000`，已淘汰 **1,345,817 列**，`lost_records = 0`。
- `resource_acquisitions` 的配額只有 **10,000 KB**，同一次擷取只剩 **7,772 列**、最舊 **12-26 23:57:23**；05:05 時它還有 10,465 列、最舊 12-26 22:55，**5 分鐘內就輪替掉一批**。
- `v_monitor.sessions` 只有 **1 列**（當下這個 session），不是歷史。歷史的使用者要從 `query_requests.user_name` 拿：`a2v_app` 一個帳號就有 **429,951 筆請求、105,606 個 session**。
- 12-27 00:00 到 12-28 05:00 的窗口共 **8,564 筆、334.0 秒、2 個使用者、2,082 個 session**；最慢 10 筆全是 `dbadmin` 前一天寫 benchmark 文章留下的 CTAS／INSERT，不是應用程式。
- 查這張表不便宜：`count(*)` **5,095.7 ms**、依 `request` 分組找重複查詢 **27,910.3 ms**。本次的稽核查詢自己出現在最慢榜上（**29,390 ms**），`sysquery` 池的持有時間前五名（29,379／29,216／29,151／27,897／27,247 ms）全都是本文跑的查詢。

一句話：**`query_requests` 是一個會自己輪替的滾動緩衝，不是審計軌跡。** 它能回答「最近五天的昨晚」，不能回答「三個月前的那晚」；要後者，得自己把每日快照存下來。

---

## 二、實測環境

| 項目 | 值 |
|------|-----|
| 資料庫 | `testdb`，Vertica Analytic Database **v25.4.0-0** |
| 節點 | 1 個：`v_testdb_node0001`，`node_state = UP`，`node_address = 192.168.100.9` |
| 主機 | `total_memory_bytes = 32,969,662,464`（30.71 GiB）、`processor_core_count = 6` |
| Session | `current_user = dbadmin`、`current_database = testdb`、`timezone = ROC`（+08） |
| 測試物件 | 無。本文全程唯讀 `v_monitor` 系統表，沒有建立任何 schema、表或 resource pool |
| 擷取時間 | 主快照 **2026-12-28 05:13:57**；備援快照 05:05 與 05:10（已標明） |
| 工具 | `vsql-testdb`、`\timing` |

先說明一件會讓數字看起來「不一致」的事：**查詢本身就會被記錄**。我每跑一支查 `v_monitor` 的 SQL，`query_requests` 就多 1–2 列，所以 Q1 印 431,183、Q7b 的總數已經 431,196、不同小節輸出的 `n` 也會差幾十。文中數字都照各次輸出的時間點標示，沒有事後湊數。另外 `v_monitor.error_messages` 的起點（12-21 13:22）比 `query_requests`（12-22 16:27）早一天，**每張表的保留窗口要分別量，不能互相推算**。

---

## 三、先搞清楚五張表各管什麼

| 表 | 本次列數（05:13） | 粒度 | 最舊時間 | 主要用途 |
|----|------------------:|------|----------|----------|
| `v_monitor.query_requests` | 431,183 | 每個 request 一列 | 12-22 16:27:12 | 誰、什麼時候、跑什麼 SQL、多久、成功否 |
| `v_monitor.query_profiles` | 431,183 | 每個 request 一列，多 table_name | 12-22 16:27:12 | 哪張表最慢、處理列數、duration_us |
| `v_monitor.resource_acquisitions` | 7,772 | 每次取得資源一列 | 12-26 23:57:23 | 哪個池、排隊多久、持有多久、拿多少 KB |
| `v_monitor.sessions` | 1 | 當下連線 | 05:13:57 | 現在連著的人是誰、client 從哪來 |
| `v_monitor.error_messages` | 10,065 | 每則錯誤／警告一列 | 12-21 13:22:45 | 錯誤原文、錯誤代碼（包含 warning） |

保留機制不是「保留 N 天」，是 **Data Collector 元件的磁碟配額（disk_size_kb）**。`interval_time` 在本機都是 0（未設時間上限），所以資料會一直留到配額滿才從最舊的開始丟。要確認這一點，直接看 `v_monitor.data_collector` 的 `retired_records`（Q2）。官方文件也說明 `DISK_SIZE_KB` 是決定保留量大小的欄位，時間政策只是額外上限。

---

## 四、十支查詢，每支都貼真實輸出

以下全部是 2026-12-28 05:03–05:14 在 `testdb` 的實際輸出，SQL 可直接複製。`\timing` 沒有開的查詢只看結果，不看時間。

### 1. 全景與保留窗口：先知道「你現在看得到多舊」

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

另外兩張也要一起看：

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

重點：同一天、同一台機器，`query_requests` 看得到 5.5 天，`resource_acquisitions` 只看得到 29 小時，`sessions` 只看得到這一秒。**先量窗口，再下「昨晚如何」的結論**，否則會把「資料已經被淘汰」誤判成「昨晚沒人跑」。

### 2. 配額與淘汰：為什麼窗口是 5.5 天而不是 30 天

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

`RequestsIssued` 配額 256,000 KB（250 MB），目前 431,185 筆、已淘汰 1,345,817 筆、`lost_records = 0`。`ResourceAcquisitions` 配額 10,000 KB，已淘汰 2,883,928 筆。`lost_records = 0` 很重要：這代表沒有因為記憶體緩衝來不及寫而掉資料；如果它開始長大，查詢歷史就會有洞。兩張表的 `current_disk_records` 是 Data Collector 原始事件數，和 view 的 `count(*)` 不同（7,772 vs 16,752），**本文的列數一律用 view 的 `count(*)`**。

### 3. 「昨晚」的答案：最慢 10 筆與總量

把「昨晚」定義成 2026-12-27 00:00:00+08 到 2026-12-28 05:00:00+08，並排除自己查 `v_monitor` 的語句（否則會抓到自己）：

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

同一個窗口按人與型別加總：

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

解讀：這個窗口總共 8,564 筆、334.0 秒，其中 `dbadmin` 只有 257 筆卻佔了 278.1 秒（201 筆 QUERY 217.7 秒 + 31 筆 DDL 59.2 秒 + 其他）；`a2v_app` 的 8,307 筆（6,282 QUERY + 2,025 SET）只花 55.9 秒。最慢的 10 筆全部是 12-27 清晨跑 benchmark 實驗留下的 CTAS 與 INSERT，正好對應前一篇文章的 lab 表。**如果沒有先看一眼，看到「dbadmin 平均 1,006.8 ms、a2v_app 平均 7.1 ms」可能會以為應用程式很乖、DBA 在亂跑**；事實上 `dbadmin` 的高平均來自少數幾十筆建表，`a2v_app` 是在幾萬個短連線上打 `SELECT 1`。

### 4. 失敗查詢：36 筆，佔 0.008%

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

那 1 列 `success` 是 NULL 的是**正在執行中的查詢**（就是查這張表本身）。失敗只佔 0.008%，分散在幾次實驗日：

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

失敗的是前幾篇文章的記憶體實驗，不是業務帳號。這裡要注意 **`error_messages` 不是「失敗查詢表」**：它有 10,065 列、最早到 12-21 13:22，而 `query_requests` 只有 36 列 `success = false`。因為 `error_messages` 也收 WARNING、NOTICE，最大宗是 mergeout 的警告：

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

所以要查「哪句 SQL 失敗」用 `query_requests.success = false`；要查「錯誤原文與錯誤碼」才去 `error_messages`，而且要知道裡面大半是背景警告。

### 5. 使用者用量：99.71% 的請求來自一個帳號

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

注意 `dbadmin` 的 `max_ms = 29,390` 是本文自己的稽核查詢（見第五節），不是正式工作。真正的業務流量是 `a2v_app`：429,951 筆、3,039.2 秒、平均 7.1 ms。

### 6. 重複最多次的查詢：`SELECT 1` 54,058 次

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

這張清單的價值不是「誰抄襲」，是**找出輪詢與連線翻桌**。`SELECT 1` 54,058 次平均 4.25 ms，加起來 229.7 秒；`app_config` 指紋查詢 54,057 次、平均 4.83 ms；而 `a2v_app` 429,951 筆請求分散在 105,606 個 session，**平均每個 session 只跑 4.07 筆**。這正是連線池議題的訊號（下一篇會專門談連線池與重試）。

### 7. 最熱的表：`query_requests` 沒有表名，要換 `query_profiles`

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

要看覆蓋率：

```text
 with_table | total
------------+--------
     162201 | 431196
(1 row)
```

只有 162,201／431,196（37.6%）有 `table_name`，而且 108,116 + 54,058 = 162,174 幾乎全來自兩張表；`SET`、`DDL`、`SHOW` 沒有表名。**要按表排名，用 `query_profiles`；要按帳號或成功失敗，用 `query_requests`；兩邊的請求列數是對得上的（431,183 對 431,183）。**

### 8. 什麼時段在爆：尖峰 23 時，最少 15 時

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

最少的是 15 時（10,523 筆）。這是**以 session 的 `timezone = ROC` 顯示的小時**，不是 UTC；同一個 23 時在 UTC session 會落到 15 時，跨時區團隊在用這張表排班時要先確認 `SHOW timezone`（詳見時區那篇）。另外，這份分佈是 5.5 天的累計，不是單一日；12-27（週日）整天只有 00:00–05:08 的 8,564 筆，之後就幾乎沒有 `a2v_app` 流量。

### 9. `sessions` 只有 1 列；歷史使用者要從 `query_requests` 拿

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

如果天真地想把「歷史查詢」和「登入資訊」join：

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

只有 19 列，而且全是本文當下這個 `vsql` session 自己跑的查詢。**`sessions` 是「現在的連線名冊」，不是登入歷史**；要查某人昨天跑過什麼，用 `query_requests.user_name` 與 `session_id`，不要 join `sessions`。

### 10. 資源取得：誰在排隊、等了多久、佔了多少記憶體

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

排隊最久的五筆：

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

持有最久的五筆：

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

平均等待只有 **0.6 ms**，最長 1,665.1 ms（12-27 05:05 三筆 general 同時要 4,204,878 KB）。真正長時間持有的是 `sysquery` 的 29,379／29,216／29,151 ms，**全部是本文跑來查 `query_requests` 的查詢**，時間戳 05:03–05:14 完全吻合。這是本文最有用的提醒：**監控查詢本身會佔用資源、也會進歷史；把稽核 SQL 放進高頻排程前，先想清楚成本。**

---

## 五、成本：查歷史本身有多慢

`\timing` 實測（同一台、同一個 05:06 左右的 session）：

| 查詢 | 列數 | 時間 |
|------|-----:|------:|
| `select count(*) from v_monitor.query_requests` | 431,152 | **5,095.7 ms** |
| 同上加 `where start_timestamp >= now() - interval '6 hours'` | 88 | **3,566.7 ms** |
| 同上加 `user_name = 'a2v_app'` | 429,951 | 5,706.5 ms |
| `query_requests` 依 `request` 分組（Q6） | 21 組 | **27,910.3 ms** |
| `select count(*) from v_monitor.query_profiles` | 431,153 | **5,935.1 ms** |
| `select count(*) from v_monitor.resource_acquisitions` | 7,745 | 352.2 ms |

三個結論：

1. **`query_requests` 的 full scan 是秒級，不是毫秒級**。即使只加 6 小時條件，因為沒有可用的分區裁剪，`count(*)` 還是 3,566.7 ms；真的要快就用更窄的欄位與 `LIMIT`，或改成 `query_profiles` 先找表。
2. **按 `request` 原文分組最貴（27,910.3 ms）**，因為要讀 64,000 字元的 `request` 欄位並雜湊；找重複查詢請限定時間窗與 `request_type='QUERY'`。
3. **稽核查詢會自我入榜**：本次前三名是 05:06:21 的 29,390 ms、05:03:34 的 27,254 ms、05:03:12 的 12,842 ms，`Q7` 與 `Q3a` 在執行時都超過 10 秒；`v_monitor.query_requests` 的 `is_executing` 目前那 1 列也是查他的自己（與 EON 那篇的觀察一致）。

---

## 六、常見錯誤與反模式

1. **把 `v_monitor.sessions` 當登入歷史 join**。本次 `sessions` 只有 1 列，join `query_requests` 只回 19 列（全是當下查詢自己的）。要歷史使用者，直接用 `query_requests.user_name`；`session_id` 還在但 session 已結束的紀錄只存在 `query_requests`。
2. **把 `query_start`（varchar）直接跟時間比較**。實際錯誤：`ERROR 4286: Operator does not exist: varchar > timestamptz`。`query_profiles.query_start` 要先 `::timestamptz`，而且它的 `query_start_epoch` 不是 Unix epoch（本次看到 2,999,991 對應 2026-12-26 05:04:33），不能拿來 `to_timestamp()`。
3. **把 `query_requests` 當完整審計軌跡**。配額一滿就淘汰：本次 `retired_records = 1,345,817`，只剩 5 天 12 小時；`resource_acquisitions` 更只有約 29 小時，且我們實測的五分鐘內就換掉一批（10,465 → 7,772 列、最舊 22:55 → 23:57）。合規審計要自己落地，且要把 `lost_records` 一起監控。
4. **在排程裡每分鐘查全表**。一次 `count(*)` 5.1 秒、分組 27.9 秒；每跑一次自己還多 1–2 列、自己成為最慢榜。固定時間窗、加 `LIMIT`、降低頻率，或先在自己的 schema 存一份分鐘級摘要。
5. **拿 `query_requests` 找「哪張表最慢」**。它沒有 `table_name`；本次 `query_profiles` 也只有 37.6%（162,201／431,196）有表名。要嘛用 `query_profiles` 並接受只有 37.6% 覆蓋，要嘛用 `request` 原文比對表名。
6. **忽略時區與「自己」**。`start_timestamp` 是 `timestamptz`，輸出跟 session 的 `timezone = ROC`（+08）；「昨晚」的定義全看這設定。另外這次最慢榜前五名有 29,390 ms 是自己，沒有排除 `v_monitor.%` 就會把稽核查詢當成業務事故。

---

## 七、風險與建議

**現在就能做（唯讀、低風險）**

- 把 Q1（窗口檢查）與 Q2（配額／`retired_records`／`lost_records`）當成每日第一步；先確認資料還在，再談「昨晚」。
- 三個查詢模板固定時間窗：昨晚最慢（Q3a，排除 `v_monitor.%`）、失敗清單（Q4a–Q4c，固定 `day`）、使用者用量（Q5，固定起訖）。
- 用 `query_profiles` 找熱表（Q7），但要知道只有 37.6% 的列有 `table_name`。
- 監控 `v_monitor.data_collector.lost_records` 是否 > 0；本次是 0，若開始增加就代表查詢歷史有洞。
- 要跨日趨勢，自己排程把 `date_trunc('hour')` 的統計寫進自己的 schema／外部系統；不要指望 `query_requests` 留得住。

**需要變更（要窗口／要核准）**

- 調整保留量用 `set_data_collector_policy('RequestsIssued', memKB, diskKB)` 這類函式（`DISK_SIZE_KB` 決定保留量，時間政策只是上限）。官方文件提醒這會影響 Data Collector 的記憶體緩衝與磁碟。本次依規則**沒有執行**，只讀取 policy。
- 在 EON 叢集上 `query_requests`／`resource_acquisitions` 也是各節點各自的 Data Collector 資料，查叢集時要看 `node_name` 並確認 `v_monitor` 的資料是否已被聚合；本文只用 `testdb` 實測，未在 eondb 驗證保留差異。

---

## 八、參考資料

- Vertica 官方文件：`v_monitor.query_requests` — https://docs.vertica.com/26.1.x/en/sql-reference/system-tables/v-monitor-schema/query-requests
- Vertica 官方文件：`v_monitor.query_profiles` — https://docs.vertica.com/23.4.x/en/sql-reference/system-tables/v-monitor-schema/query-profiles/
- Vertica 官方文件：`v_monitor.resource_acquisitions` — https://docs.vertica.com/23.4.x/en/sql-reference/system-tables/v-monitor-schema/resource-acquisitions/
- Vertica 官方文件：Configuring data retention policies — https://docs.vertica.com/23.4.x/en/admin/monitoring/data-collector-utility/configuring-data-retention-policies
- Vertica 官方文件：`SET_DATA_COLLECTOR_POLICY` — https://docs.vertica.com/23.4.x/en/sql-reference/functions/management-functions/data-collector-functions/set-data-collector-policy

> 本文數字皆為 2026-12-28 05:03–05:14 在 `testdb`（v25.4.0-0）實測；期間 `query_requests` 因本文的查詢從 431,124 增至 431,196，`resource_acquisitions` 從 10,465 輪替到 7,772。引用時請標註擷取時間。
