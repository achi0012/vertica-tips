---
layout: post_en
title: "Connection Pooling and Retries in Vertica: Three EON Endpoints, Timeouts, and Failover"
date: 2026-12-29 05:00:00 +0800
categories: vertica operations
tags: [vertica, connection-pool, retry, timeout, vertica_python, failover, eon]
description: "A connection pool is not just a number to turn up. On testdb, MaxClientSessions is 50 per node plus five dbadmin sessions, and the 56th connection returns ERROR 4060 FATAL; with a custom pool at MAXCONCURRENCY 2, four concurrent queries produced two successes and two ERROR 3587 failures after 1.20 seconds. In vertica_python 1.4.0, connection_timeout is a per-socket-operation timeout that also covers reads and writes, so a 5-second setting cut off a 6,530 ms CTAS on the client while the server still finished it. This article uses real outputs to cover pool sizing, cancellation, reconnect-and-retry, and failover across EON's three endpoints."
image: /assets/images/og/vertica-connection-pool-retry-en.png
faq:
  - q: "How large can a Vertica connection pool be before sessions are rejected?"
    a: "Check two ceilings. The server session limit is MaxClientSessions = 50 per node plus five dbadmin sessions; opening 54 connections plus one control connection filled all 55, and the 56th returned ERROR 4060 FATAL (already 55 sessions active, Sqlstate 08004). The second ceiling is resource-pool concurrency: general has PLANNEDCONCURRENCY 4 and query_budget 6,077,975 KB here; a custom pool with MAXCONCURRENCY 2 and QUEUETIMEOUT 1s ran two of four concurrent queries to completion (1,649.9 and 1,677.0 ms) and failed the other two with ERROR 3587 after 1,196.1 ms. Pool size times instance count must fit under both ceilings, with headroom for ad-hoc queries."
  - q: "Is connection_timeout a query timeout?"
    a: "No. vertica_python 1.4.0 sets connection_timeout directly as the socket timeout, covering both TCP establishment and subsequent reads and writes. With connection_timeout=5, a 6,530 ms CTAS raised ConnectionError: timed out on the client at the five-second mark, but the server-side INSERT completed successfully in 6,530 ms and the table held all 200,000 rows. To limit query runtime, use a resource pool RUNTIMECAP, or have the application call conn.cancel() from another thread: here the call took 0.2 ms, the query aborted at 275.4 ms total with Error Code 3322 and SQLSTATE 57014."
  - q: "Does Vertica close idle connections automatically?"
    a: "Do not trust the parameter alone. configuration_parameters on testdb shows DefaultIdleSessionTimeout = 300 secs and every user has idle_session_timeout = default, yet a connection left completely idle was still present when checked at 60, 120, 180, 240, 300, 360, and 420 seconds; after 420 seconds a select 1 still succeeded in 2.7 ms and the connection closed normally. In this local dbadmin/direct-TCP scenario, no automatic close was observed, so the pool must validate or reconnect itself. A manual CLOSE_SESSION does make the next use fail immediately with ConnectionError: Connection closed by Vertica."
  - q: "Can EON's three ports serve as connection-pool failover endpoints?"
    a: "They can spread and accept initial connections, but they are three entry points, not three copies of data. Measured: 1533 lands on v_eondb_node0001, 2533 on node0002, 3533 on node0003; nine connections from 1533 with connection_load_balance=True split 3/3/3. backup_server_node took over from a closed port in 20.6 ms, but took 2,043.5 ms when the primary was an unreachable IP. Both the official docs and the test show failover applies only to initial connection establishment: if a live connection breaks, the driver will not move it automatically, so the application still has to reconnect and retry."
---
<!--more-->

---

## 1. Bottom line first

The most common application incident is not the database going down; it is **a connection pool larger than the server can accept, or a client timeout mistaken for a query limit**. On 2026-12-29 I tested `testdb` (Vertica **v25.4.0-0**, single node) and `eondb` (v25.4.0-0, three nodes, K-Safe=0) with `vertica_python 1.4.0`. The numbers you can take straight into configuration:

- **Connections are cheap**: ten sequential connect → `select 1` → close cycles on testdb took 3.5–14.0 ms each, **5.5 ms** on average. On a warm connection, 200 `select 1` calls had a median of **2.32 ms**, mean 2.69 ms, max 7.00 ms. A pool is about controlling session count and concurrency, not about saving these milliseconds.
- **There is a hard session ceiling**: `MaxClientSessions = 50` per node plus five dbadmin sessions. Opening 54 connections plus the one control connection filled **all 55**; the 56th returned `ERROR 4060 FATAL: New session rejected due to limit, already 55 sessions active`.
- **`connection_timeout` is not a query timeout**: it is a socket timeout and covers reads and writes. With 5 seconds, a **6,530 ms** CTAS raised `ConnectionError: timed out` on the client at second five, while the server INSERT completed in 6,530 ms and the table held all 200,000 rows.
- **Across from the client pool is a server resource pool**: general has `PLANNEDCONCURRENCY` 4 and `query_budget` **6,077,975 KB**. A custom pool with `MEMORYSIZE '256M'`, `MAXCONCURRENCY 2`, and `QUEUETIMEOUT '1 second'` gives each query **124,518 KB**; of four concurrent queries, two succeeded (**1,649.9 / 1,677.0 ms**, each scanning 200,000,000 rows) and two failed with `ERROR 3587` after **1,196.1 ms**, with `Queries Exceeded: Requested = 1, Free = 0 (Limit = 2, Used = 2)`.
- **Cancellation and broken connections are different problems**: `conn.cancel()` returned in **0.2 ms**, the query aborted at **275.4 ms** (`Error Code 3322`, SQLSTATE `57014`, `Execution canceled by operator`), and the same connection stayed usable. A connection killed with `CLOSE_SESSION` is discovered **only on next use** (`Connection closed by Vertica`); reconnecting took **14.2 ms**.
- **EON's three ports are three entries**: 1533 → `v_eondb_node0001`, 2533 → `node0002`, 3533 → `node0003`; nine connections with `connection_load_balance=True` split **3/3/3**. `backup_server_node` took over from a closed port in **20.6 ms**, and from an unreachable IP after **2,043.5 ms**; every connection emits `WARNING 6046` (0-safe).
- **Idle reclamation does not follow the parameter**: testdb's `DefaultIdleSessionTimeout` is 300 seconds and users are `default`, yet an idle connection was still present at 60–420 seconds and answered `select 1` in 2.7 ms after 420 seconds. A manual `CLOSE_SESSION`, by contrast, made the next use fail immediately.

Every section below includes real output and identifies whether the number came from testdb or eondb.

---

## 2. Lab environment

| Item | `testdb` | `eondb` |
|------|----------|---------|
| Version | Vertica Analytic Database **v25.4.0-0** | **v25.4.0-0** |
| Nodes | 1 (`v_testdb_node0001`, 192.168.100.9) | 3 (`v_eondb_node0001`–`0003`; `node_address` 10.89.10.11–.13) |
| Host specs | `total_memory_bytes = 32,969,662,464` (30.71 GiB), `processor_core_count = 6` | 3 nodes, 4 shards (`replica` + `segment0001`–`0003`), **K-Safe = 0** |
| Endpoints | 127.0.0.1:5433 | 192.168.100.9 ports 1533 / 2533 / 3533 (three entries, one database) |
| Client | `/usr/bin/python3` + `vertica_python 1.4.0` | same (`ssl=False`) |
| Lab objects | schema `article_lab_conn` (`lab_big` 200k rows, `lab_sort` 1M rows / 256,000,000 bytes), a custom resource pool (both dropped) | **none**; read-only throughout |
| Time | 2026-12-29 05:01–05:12 (Asia/Taipei) | same window |

On eondb, the `general` pool per node reported `memory_size_kb` 24,288,973 / 24,288,193 / 24,285,999, `query_budget_kb` 3,845,754 / 3,845,630 / 3,845,283, `planned_concurrency` 6, `queue_timeout_in_seconds` 300, and `max_concurrency` empty (AUTO). testdb is a single node, so “50 per node” is the whole database there; on EON it multiplies by node count, but **any one node** still enforces 50 plus five.

---

## 3. Four gates every connection passes through

Separating “cannot connect”, “connected but rejected”, “connected but queued”, and “expired while idle” keeps troubleshooting clean:

| Gate | Server limit | Measured here | What you see when it hits |
|------|--------------|---------------|---------------------------|
| ① TCP / endpoint | address, port, `connection_timeout` | eondb's three ports map one-to-one to nodes; a 2-second timeout moved to backup at 2,043.5 ms | `ConnectionError: Failed to establish a connection to the primary server or any backup address.` |
| ② Session ceiling | `MaxClientSessions` (per node) | 50 plus five dbadmin = **55**; the 56th is rejected | `ERROR 4060 FATAL ... already 55 sessions active` (Sqlstate 08004) |
| ③ Pool concurrency | `MAXCONCURRENCY`, `QUEUETIMEOUT`, `query_budget` | custom pool: 2 concurrent, 1-second queue, 124,518 KB per query; 2 of 4 failed | `ERROR 3587` (Sqlstate 53000, `InsufficientResources`) |
| ④ Idle / disconnect | connection close, network drop, idle policy | manual `CLOSE_SESSION` fails on next use; `DefaultIdleSessionTimeout` says 300 s, see section 7 | `ConnectionError: Connection closed by Vertica` |

![Four gates a connection passes through: three EON ports to three nodes, the 55-session MaxClientSessions ceiling, a custom pool with 2 concurrent slots and a 1-second queue timeout, and a dead connection discovered only on next use]({{ '/assets/images/connpool-four-gates.svg' | relative_url }}){: loading="lazy" }

Every measurement below is really measuring one of these four gates.

---

## 4. Measure connection cost first, then talk pool size

### 4.1 Real connect and warm round-trip times

```python
import time, vertica_python
BASE = dict(host='127.0.0.1', port=5433, user='dbadmin',
            password=PW, database='testdb', tlsmode='disable')
t = time.time()
c = vertica_python.connect(**BASE)
print('connect_ms', round((time.time() - t) * 1000, 2))
```

First connection: **7.95 ms**. Then ten sequential `connect → select 1 → close` cycles:

```text
conn10_ms: [3.6, 3.6, 3.6, 3.9, 6.4, 14.0, 5.7, 6.2, 4.7, 3.5]
conn10_avg: 5.5 min 3.5 max 14.0
```

200 `select 1` calls on one warm connection:

```text
select1_ms min=1.98 median=2.32 avg=2.69 max=7.00
```

**Reading**: opening a connection costs roughly 4–6 ms, the same order as a simple query. The real cost is *how many sit open at once*: each connection occupies a session, a backend process, and memory, and the session ceiling is hard (next section). A pool should be small enough to control concurrency and large enough to avoid reconnecting on every request; bigger is not better.

### 4.2 The big trap: `connection_timeout=5` cut off a 6,530 ms CTAS on the client

The official vertica-python README is explicit: `connection_timeout` is the number of seconds the client waits for a socket operation (establishing the TCP connection or a read/write). The source in `connection.py` literally calls `raw_socket.settimeout(connection_timeout)`. I connected with a 5-second timeout and ran a CTAS that takes about 6.5 seconds:

```python
BASE_TIMEOUT = dict(BASE, connection_timeout=5)
c = vertica_python.connect(**BASE_TIMEOUT)
cur = c.cursor()
cur.execute("""CREATE TABLE IF NOT EXISTS article_lab_conn.lab_big AS
SELECT row_number() OVER () AS id, repeat(md5(request), 4) AS payload
FROM v_monitor.query_requests LIMIT 200000""")
```

Client side:

```text
vertica_python.errors.ConnectionError: timed out
```

Server side:

```text
=> SELECT count(*) FROM article_lab_conn.lab_big;
 count
--------
 200000
(1 row)

   start_timestamp       | request_duration_ms | success | request
-------------------------+---------------------+---------+-----------------------------------------
 2026-12-29 05:02:12.960 |                6530 | t       | INSERT INTO article_lab_conn.lab_big SELECT ...
```

One `ConnectionError: timed out` makes the client believe it failed, while **the server-side INSERT completed in 6,530 ms** (`query_requests.success = t`). That is poisonous for retries: if the application reruns on timeout, a non-idempotent write is applied twice. What to do:

- Leave `connection_timeout` unset (default None), or set it larger than the slowest legitimate query; it governs socket waits, not query runtime.
- Limit query runtime with the pool's `RUNTIMECAP` (ends with `ERROR 3326: Execution time exceeded run time cap`), or time it in the application and call `conn.cancel()` (section 7).
- Only auto-retry **idempotent** reads or replay-safe statements; writes must first confirm commit state (transaction, idempotency key, or `query_requests`).

Also: on non-TLS testdb the default `tlsmode='prefer'` emits a warning per connection: `TLS is not configured on the server. Proceeding with an unencrypted channel.`; `ssl=True` fails outright with `SSLNotSupported: SSL requested but disabled on the server`. The local eondb behaves the same (`ssl_state = None`). Setting `tlsmode='disable'` explicitly on non-TLS environments removes the probe warning.

---

## 5. Session ceiling, `session_label`, and leaks

### 5.1 What `v_monitor.sessions` shows

```sql
select node_name, user_name, client_hostname, session_id, client_label,
       ssl_state, tls_version, client_type, client_version, authentication_method,
       idle_session_timeout
from v_monitor.sessions;
```

```text
 node_name        | user_name | client_hostname | session_id                       | client_label                      | ssl_state | tls_version | client_type     | client_version | authentication_method | idle_session_timeout
------------------+-----------+-----------------+----------------------------------+-----------------------------------+-----------+-------------+-----------------+----------------+-----------------------+----------------------
 v_testdb_node0001| dbadmin   | 127.0.0.1:54126 | v_testdb_node0001-11219:0x275aa2 | vertica-python-1.4.0-21915c72-... | None      |             | vertica-python  | 1.4.0          | Hash                  |
```

The default `client_label` is `vertica-python-1.4.0-<uuid>`, unique per connection. After setting `session_label='pool-worker-01'`, `sessions` returned:

```text
['v_testdb_node0001-11219:0x275b12', 'pool-worker-01', 'vertica-python']
```

This is the single most useful observability setting for a pool: give each application pool a label prefix (`billing-pool-01`, `etl-01`) and `group by client_label` immediately shows which pool is leaking.

### 5.2 Leak test: connections without `close()` stay in `sessions`

With one control connection (for the monitoring itself), I opened and closed connections while counting `v_monitor.sessions`:

| Action | `sessions` rows |
|--------|----------------:|
| Start (control only) | 1 |
| Open 5 pooled connections | **6** |
| Close 2 (wait 0.5 s) | 4 |
| Open 3 more, **drop references without close** | **7** |
| After `del` + `gc.collect()` and 1 s | 4 |
| Close the remaining 3 (wait 0.3 s) | 1 |

Python's GC may eventually close the socket (`del` took 3 of 7 back to 4), but **timing is uncontrollable**, and any surviving reference (exception traceback, closure, the pool object itself) keeps the session alive. In production, leaked connections accumulate until the 50 (+5) ceiling. A per-label inventory query:

```sql
select coalesce(client_label, '(null)') as label, user_name, client_type,
       count(*) as sessions, min(login_timestamp) as oldest
from v_monitor.sessions
group by 1,2,3 order by 4 desc, 1;
```

```text
                    label                    | user_name |   client_type   | sessions |            oldest
---------------------------------------------+-----------+-----------------+----------+-------------------------------
 pool-worker-01                              | dbadmin   | vertica-python  |        1 | 2026-12-29 05:11:02.672255+08
 pool-worker-02                              | dbadmin   | vertica-python  |        1 | 2026-12-29 05:11:02.675042+08
 vertica-python-1.4.0-6c718ef0-...           | dbadmin   | vertica-python  |        1 | 2026-12-29 05:11:02.670777+08
 vertica-python-1.4.0-91003844-...           | dbadmin   | vertica-python  |        1 | 2026-12-29 05:04:54.507127+08
 vertica-python-1.4.0-91003845-...           | dbadmin   | vertica-python  |        1 | 2026-12-29 05:04:54.513561+08
```

### 5.3 Hitting the ceiling: `ERROR 4060`

`MaxClientSessions` is 50 in `configuration_parameters`, described as “Maximum number of client sessions per node; in addition five dbadmin sessions are allowed”. Starting from one control connection as dbadmin, I opened new connections until one failed:

```text
before: [['dbadmin', 1]]
opened: 54 error: (55, 'ConnectionError', 'Severity: FATAL, Message: New session rejected due to limit, already 55 sessions active, Sqlstate: 08004, Routine: checkMyClientSessionLimit, ... Error Code: 4060')
sessions_now: [55]
sessions_after_close: [1]
```

That is 50 general slots plus five dbadmin slots: the **56th** connection (the 55th *new* attempt, with one control connection already open) was rejected. It is `FATAL`, error code **4060**, Sqlstate **08004** — not a connection timeout. On seeing it, the application should stop retrying and shrink the pool. The sizing formula: `app pool size × instances + other tools + 5 ≤ 50`. If each Pod holds 10 pooled connections, five replicas on one node already use all 50; the sixth replica or any ad-hoc client starts getting rejected.

---

## 6. However big the client pool is, it still queues at the server resource pool

### 6.1 Create a capped pool and read three numbers

```sql
CREATE RESOURCE POOL article_lab_conn_pool
  MEMORYSIZE '256M' MAXMEMORYSIZE '256M'
  PLANNEDCONCURRENCY 2 MAXCONCURRENCY 2 QUEUETIMEOUT '1 second';
```

`v_monitor.resource_pool_status` afterwards:

```text
 pool_name              | memory_size_kb | max_memory_size_kb | query_budget_kb | planned_concurrency | max_concurrency | queue_timeout_in_seconds
------------------------+----------------+--------------------+-----------------+---------------------+-----------------+--------------------------
 article_lab_conn_pool  |         262144 |             262144 |          124518 |                   2 |               2 |                        1
 general                |       25329332 |           25329332 |         6015716 |                   4 |                 |                      300
```

`query_budget_kb` 124,518 = 0.95 × 262,144 ÷ 2. Creating the pool also reduced `general.memory_size_kb` from **25,591,476** to **25,329,332** (down 262,144 KB) and its `query_budget_kb` from 6,077,975 to 6,015,716; after `DROP RESOURCE POOL` those returned to 25,591,387 / 6,077,954. A custom pool is not free: it carves memory out of general first, so drop it when done (done here).

### 6.2 Four concurrent queries: two succeed, two hit `ERROR 3587` after 1.2 s

Each connection first runs `SET SESSION RESOURCE_POOL='article_lab_conn_pool'` (works; `SHOW RESOURCE_POOL` returns `article_lab_conn_pool`), then a `threading.Barrier` releases four threads to run the same query: a cross-join aggregate of the 1M-row `lab_sort` against 200 `SELECT`s, about 1.7 seconds alone. Four concurrent results:

```text
{'i': 0, 'out': ('ok', [200000000]), 'ms': 1649.9}
{'i': 1, 'out': ('err', 'InsufficientResources', "... Queries Exceeded: Requested = 1, Free = 0 (Limit = 2, Used = 2); Memory(KB) Exceeded: Requested = 124518, Free = 0 (Limit = 249036, Used = 249036) (queueing threshold)], Sqlstate: 53000, ... Error Code: 3587"), 'ms': 1196.1}
{'i': 2, 'out': ('ok', [200000000]), 'ms': 1677.0}
{'i': 3, 'out': ('err', ...same ERROR 3587...)
```

Polling `resource_pool_status` and `resource_queues` from the control connection every 0.25 s:

```text
t=0.04  running_query_count=0, memory_inuse_kb=0,       queued=0
t=0.30  running_query_count=2, memory_inuse_kb=249036,  queued=2, max position_in_queue=2, max memory_requested_kb=124518
t=0.58  running_query_count=2, memory_inuse_kb=249036,  queued=2
t=0.85  running_query_count=2, memory_inuse_kb=249036,  queued=2
t=1.12  running_query_count=2, memory_inuse_kb=249036,  queued=2
t=1.40  running_query_count=2, memory_inuse_kb=249036,  queued=0
t=1.66  running_query_count=2, memory_inuse_kb=249036,  queued=0
t=1.94  running_query_count=2, memory_inuse_kb=249036,  queued=0
```

`memory_inuse_kb = 249,036 = 2 × 124,518`, exactly one `query_budget` per running query. The two queued requests appeared in `resource_queues` with `position_in_queue` 1 and 2 and got `ERROR 3587` after the one-second `QUEUETIMEOUT`. What this means for pool design:

- **The client pool controls how many arrive at once; `MAXCONCURRENCY` controls how many run at once.** Anything beyond concurrency queues on the server, and long queues end in 3587.
- `QUEUETIMEOUT` is a queue-wait limit, not a query-runtime limit; general is 300 s here, a custom pool can fail fast at 1 s.
- **Do the arithmetic first**: to run four concurrent queries on a custom pool, `MAXCONCURRENCY` needs to be at least 4 and `PLANNEDCONCURRENCY` should match; otherwise `query_budget` is halved to 124,518 KB per query and memory-hungry queries stall on budget, not concurrency.

---

## 7. Cancellation, disconnects, and retries

### 7.1 `conn.cancel()`: abort from another thread, keep the connection

`vertica_python`'s `cancel()` opens a separate socket and sends a cancel request, so it must run from another thread while the query runs in the background:

```python
th = threading.Thread(target=lambda: cur.execute(LONG_SQL))
th.start()
time.sleep(0.25)
t = time.time(); conn.cancel(); print('cancel_sent_ms', round((time.time()-t)*1000, 1))
th.join()
```

Actual output:

```text
cancel_sent_ms 0.2
cancel_result: {'out': ('err', 'QueryCanceled', "Severity: ERROR, Message: Execution canceled by operator, Sqlstate: 57014, Routine: _reportEEErrors, ... Error Code: 3322 ..."), 'elapsed': 275.4}
after_cancel_reuse_ok [1]
```

Total query elapsed time was **275.4 ms** (cancel sent after 250 ms; the cancel call itself took 0.2 ms). The error is `QueryCanceled`, `Error Code 3322`, SQLSTATE `57014`, message `Execution canceled by operator`, and **the same connection answered `select 1` afterwards**. Use it when a user hits cancel or an application SLA expires and you want to keep the connection.

### 7.2 A killed session: the error appears on next use

Using the control connection to run `select close_session('<own session_id>')` against another connection of mine (only my own test session; no one else's):

```text
close_session_call_ms 1.2
ROW: Session close command sent. Check v_monitor.sessions for progress.
after_close_session: sessions 2 -> 1
victim_after_err: ConnectionError Connection closed by Vertica
victim_close_err: ConnectionError [Errno 32] Broken pipe
```

The key point is **there is no proactive notification**: the connection looks fine until the next `execute`, which raises `ConnectionError: Connection closed by Vertica`; even `close()` then raises `Broken pipe`. So a pool must not assume a checked-out connection is alive: validate on checkout (`select 1`, median 2.32 ms here) or discard and reconnect on the first use failure.

### 7.3 Retry in practice: old connection fails → reconnect → same request succeeds

Handing that killed connection to a small retry wrapper produced: first reuse failed, a new connection took 14.2 ms, and the whole call succeeded in 14.4 ms:

```text
reuse failed: ConnectionError Connection closed by Vertica
close failed: ConnectionError [Errno 32] Broken pipe
new connection ms: 14.2
attempt 1 OK [42]
retry_total_ms 14.4
```

A usable skeleton (discard old connection, reconnect, retry a bounded number of times; writes need an idempotency check first):

```python
def run_with_retry(conn, sql, attempts=3):
    for i in range(1, attempts + 1):
        try:
            if conn is None:
                conn = vertica_python.connect(**BASE)
            cur = conn.cursor(); cur.execute(sql)
            return cur.fetchone(), conn
        except vertica_python.errors.ConnectionError:
            if conn is not None:
                try: conn.close()
                except Exception: pass
                conn = None
            if i == attempts:
                raise
            time.sleep(0.2)
```

The official docs make the split clear: **failover applies only to initial connection establishment**. If a live connection breaks, the driver does not automatically move to another node; the application must reconnect. `vertica_python`'s `backup_server_node` behaves the same way (section 8).

### 7.4 Idle connections: parameter says 300 s, but nothing closed in the test

`configuration_parameters` on testdb shows `DefaultIdleSessionTimeout = 300 secs` (description: how long sessions can stay idle before timing out), and every user's `idle_session_timeout` is `default`. I opened a connection and sent no commands at all, checking its `session_id` from a control connection every 10 seconds:

```text
('session', 'v_testdb_node0001-11219:0x275c53')
('t0', '05:04:54')
('alive_at_s', 60.0)
('alive_at_s', 120.1)
('alive_at_s', 180.1)
('alive_at_s', 240.1)
('alive_at_s', 300.2)
('alive_at_s', 360.2)
('alive_at_s', 420.2)
('last_checked_s', 420.2)
('victim_reuse_ok', [1], 2.7)
('victim_close', 'ok')
```

The 300-second policy did not close this connection on this machine (still present at 420 s), and a `select 1` after 420 s succeeded and closed cleanly. I will not speculate on why (dbadmin, direct TCP, or policy activation conditions may differ); the conclusion is: **do not assume the server reclaims idle connections**. Either heartbeat or validate before use. A manual `CLOSE_SESSION` is deterministic (7.2).

---

## 8. EON's three endpoints, load balancing, and failover

### 8.1 Which node each port lands on

Using the helper's settings against eondb (read-only), connecting in turn to 1533, 2533, 3533 and checking `current_session()` and `node_name`:

```text
port1533 OK ms= 10.3 row= ['v_eondb_node0001-4186:0x220569', 'v_eondb_node0001', 'None', ...]
port2533 OK ms= 8.9  row= ['v_eondb_node0002-4328:0x2229c7', 'v_eondb_node0002', 'None', ...]
port3533 OK ms= 3.1  row= ['v_eondb_node0003-4328:0x2229d0', 'v_eondb_node0003', 'None', ...]
```

| Endpoint | Lands on | First connect ms | Next five connects ms |
|----------|----------|-----------------:|-----------------------|
| 192.168.100.9:1533 | `v_eondb_node0001` | 10.3 | 26.8 / 30.2 / 26.8 / 27.5 / 25.8 |
| 192.168.100.9:2533 | `v_eondb_node0002` | 8.9 | 25.2 / 27.5 / 23.9 / 23.6 / 23.5 |
| 192.168.100.9:3533 | `v_eondb_node0003` | 3.1 | 26.1 / 25.0 / 21.7 / 24.2 / 27.6 |

Connect time varied from 3–30 ms (other background work on the same host), but **the landing node is fixed**. With three simultaneous connections, one per port, querying `v_monitor.sessions` from the 1533 connection showed three rows spanning all three nodes: `sessions` is a cluster-wide view, not per-node only.

### 8.2 Load balancing: `connection_load_balance=True`

With `vertica_python`'s `connection_load_balance=True`, the client sends a LoadBalanceRequest at connect time; if the server has a policy enabled it answers with another node. Nine connections to 1533 produced:

```text
load_balance_9_dist: {'v_eondb_node0003': 3, 'v_eondb_node0001': 3, 'v_eondb_node0002': 3}
```

Exactly 3/3/3, consistent with the earlier [EON connection endpoints and load balancing]({{ '/en/2026/11/vertica-eon-connection-load-balancing/' | relative_url }}) article's 30 connections at 10/10/10. Practical choices:

- **Want the application to choose the landing node**: rotate the pool across 1533 / 2533 / 3533 (e.g. each worker uses a different port).
- **Want the server to spread it**: connect everything to one port with `connection_load_balance=True`; both server and client must enable it.
- **Do not treat the three as HA**: this eondb is **K-Safe=0**, 4 shards, and every connection receives `WARNING 6046: The database is currently 0-safe ...`. Three entries are three node doors; if a node dies there is no replica to take over. With the helper, the notice can be suppressed via `warnings.filterwarnings('ignore', message='.*6046.*')`, but **the risk does not disappear**.

### 8.3 `backup_server_node`: failover for initial connection establishment only

```python
vertica_python.connect(
    host='127.0.0.1', port=1,             # closed port (simulated unavailable primary)
    backup_server_node=[('192.168.100.9', 1533)],
    connection_timeout=3, ssl=False, **EON_AUTH)
```

```text
failover_ok ms= 20.6  ['v_eondb_node0001-4186:0x220570', 'v_eondb_node0001']
closed_port_4533 ERR ms= 0.2 ConnectionError Failed to establish a connection to the primary server or any backup address.
blackhole_2s ERR ms= 2009.3 ConnectionError Failed to establish a connection to the primary server or any backup address.
```

Changing the primary to the unreachable `10.255.255.1`, with `connection_timeout=2` and the same backup:

```text
blackhole_failover_ok ms= 2043.5 ['v_eondb_node0001']
```

So **a refused primary fails over almost instantly (20.6 ms); a black-holed primary waits the full `connection_timeout` first (2,043.5 ms)**. When all addresses fail, the only message is `Failed to establish a connection to the primary server or any backup address.`; it does not say which leg failed. Keep `connection_timeout` short enough not to wait 30 s, but long enough not to cut off a slow-but-valid connect. These results also confirm `backup_server_node` does nothing for a connection that breaks after establishment; that still needs section 7's reconnect logic.

---

## 9. Common mistakes and anti-patterns

1. **Treating `connection_timeout` as a query timeout.** A 5-second setting made a 6,530 ms CTAS raise `timed out` on the client while the server wrote 200,000 rows; an automatic retry would write twice. Use `RUNTIMECAP` or `cancel()` for runtime limits.
2. **Sizing the pool without `MaxClientSessions`.** This node allows 50 plus five dbadmin; the 56th connection returns `ERROR 4060 FATAL`. In multi-replica deployments, count `pool_size × replicas`.
3. **Assuming the pool handles disconnects.** After `CLOSE_SESSION`, the error only appears on next `execute` (`Connection closed by Vertica`), and `close()` raises `Broken pipe`. Validate or discard and reconnect; never return a dead connection to the pool.
4. **Not setting `session_label`.** The default label is `vertica-python-1.4.0-<uuid>`, so dozens of leaked connections all look unique and unidentifiable in `v_monitor.sessions`; a prefix like `pool-worker-01` lets you inventory per pool.
5. **Treating EON's three ports as replicas or HA.** They are three node entries (1533 → node1, 2533 → node2, 3533 → node3); this cluster is **K-Safe=0** with 4 shards and prints `WARNING 6046` on every connection. Redundancy comes from retries and backups, not from these ports.
6. **Ignoring how `query_budget` divides by concurrency.** A 256 MB pool with `PLANNEDCONCURRENCY 2` gives each query 124,518 KB; pushing four concurrent queries into a `MAXCONCURRENCY 2` pool fails two of them with `ERROR 3587` after 1.2 s. Plan concurrency and memory together.

---

## 10. Risks and recommendations

**Safe now (read-only, low risk)**

- Inventory `v_monitor.sessions` grouped by `client_label`; give each application pool, ETL job, and BI tool a distinct label prefix, and look for long-lived unclosed sessions.
- Put `MaxClientSessions` (50 per node, +5 for dbadmin) and `MAXCONCURRENCY` into the capacity formula: `pool size × replicas × nodes`, keeping headroom. Shrink the pool before adding hardware.
- Validate cheaply on checkout (`select 1`, median 2.32 ms here), or discard and reconnect on first `ConnectionError` (measured reconnect 14.2 ms); auto-retry only idempotent queries.
- Set `tlsmode='disable'` explicitly on non-TLS environments to skip the prefer-probe warning; on EON you may filter `WARNING 6046` if needed, but keep the K-Safe=0 risk in view.
- For long queries, use an application timer that calls `conn.cancel()` (0.2 ms to send, aborted at 275.4 ms total here) instead of `connection_timeout`.

**Needs change control (window / approval)**

- Changing `MaxClientSessions` (currently 50) or the idle policy (`DefaultIdleSessionTimeout` currently 300 secs; section 7.4 did not observe closures at 300 s, so validate over a longer window before relying on it).
- Resource-pool `MAXCONCURRENCY`, `PLANNEDCONCURRENCY`, `QUEUETIMEOUT`, `RUNTIMECAP`, and memory allocation. Only my own `article_lab_conn_pool` was created and dropped; `general` was not modified.
- TLS: neither testdb nor eondb is configured (`ssl=True` → `SSLNotSupported`); enabling it requires server certificates/TLS mode and matching client `ssl`/`tlsmode`. Not changed here.

---

## 11. References

- vertica-python 1.4.0 README (`connection_timeout`, `backup_server_node`, `connection_load_balance` definitions) — https://github.com/vertica/vertica-python/blob/1.4.0/README.md
- Vertica 25.4 documentation: Connection load balancing — https://docs.vertica.com/25.4.x/en/admin/managing-client-connections/connection-load-balancing/classic-connection-load-balancing/enabling-and-disabling-classic-connection-load-balancing/
- Vertica 25.4 documentation: Connection failover (driver behavior, including “only at initial connection”) — https://docs.rocketsoftware.com/r/vertica_25.4/en-us/connecting-to/client-libraries/accessing/java/creating-and-configuring-connection/jdbc-connection-failover.html
- Vertica 25.4 documentation: `v_catalog.resource_pools` — https://docs.rocketsoftware.com/bundle/vertica_25.4/page/sql-reference/system-tables/v-catalog-schema/resource-pools.html
- Vertica 25.4 documentation: `ALTER RESOURCE POOL` (`MAXCONCURRENCY` default AUTO) — https://docs.rocketsoftware.com/bundle/vertica_25.4/page/sql-reference/statements/alter-statements/alter-resource-pool.html

> All numbers above were measured on 2026-12-29 05:01–05:12 on testdb (v25.4.0-0, single node) and eondb (v25.4.0-0, 3 nodes, K-Safe=0). eondb was read-only throughout; testdb's `article_lab_conn` schema and custom resource pool were dropped after testing. Every EON connection produced `WARNING 6046` (0-safe).
