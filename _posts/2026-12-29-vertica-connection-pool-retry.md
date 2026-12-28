---
layout: post
title: "Vertica 連線池與重試：EON 三入口、逾時與斷線下的正確姿勢"
date: 2026-12-29 05:00:00 +0800
categories: vertica operations
tags: [vertica, connection-pool, retry, timeout, vertica_python, failover, eon]
description: "連線池不是把 pool size 開大就好。本機實測 testdb 每個節點 MaxClientSessions 50（另加 5 個 dbadmin），開到 55 條後第 56 條回 ERROR 4060 FATAL；自建資源池 MAXCONCURRENCY 2 時掛 4 條並發，2 條成功、2 條在 1.20 秒後 ERROR 3587。vertica_python 1.4.0 的 connection_timeout 是每個 socket 操作（含讀寫）的逾時，設 5 秒會讓 6,530 ms 的 CTAS 在客戶端先斷線，但伺服器照樣寫完；本文用實際輸出整理連線池、取消、斷線重連與 EON 三入口 failover 的正確做法。"
image: /assets/images/og/vertica-connection-pool-retry-zh.png
faq:
  - q: "連線池要開多大才不會被 Vertica 拒絕？"
    a: "先算兩層上限。第一層是伺服器工作階段：每個節點 MaxClientSessions = 50，另加 5 個 dbadmin，實測開 54 條加 1 條控制連線共 55 條後，第 56 條回 ERROR 4060 FATAL（already 55 sessions active, Sqlstate 08004）。第二層是資源池併發：本機 general 的 PLANNEDCONCURRENCY 是 4、query_budget 6,077,975 KB；自建池設 MAXCONCURRENCY 2、QUEUETIMEOUT 1s 時，4 條並發只有 2 條成功（1,649.9 與 1,677.0 ms），另 2 條在 1,196.1 ms 後 ERROR 3587。應用池大小乘以實例數要同時低於這兩層，並留給 ad-hoc 查詢一些餘裕。"
  - q: "connection_timeout 是查詢逾時嗎？"
    a: "不是。vertica_python 1.4.0 把 connection_timeout 直接設成 socket 的 timeout，TCP 建立與後續讀寫都算。實測 connection_timeout=5 時，一條 6,530 ms 的 CTAS 在客戶端第 5 秒就拋 ConnectionError: timed out，但伺服器端的 INSERT 仍在 6,530 ms 成功完成，資料表也有 200,000 列。要限制長查詢請用資源池的 RUNTIMECAP，或在應用層用另一條執行緒呼叫 conn.cancel()：本次實測送出耗時 0.2 ms，查詢在 275.4 ms 中止，錯誤碼 3322、SQLSTATE 57014。"
  - q: "Vertica 的閒置連線會自己斷掉嗎？"
    a: "不能只靠參數假設。testdb 的 configuration_parameters 顯示 DefaultIdleSessionTimeout = 300 secs，使用者的 idle_session_timeout 都是 default；但我開一條連線完全不下指令，從另一條連線每 10 秒查 v_monitor.sessions，它在 60、120、180、240、300、360、420 秒都還在，420 秒後送 select 1 仍在 2.7 ms 內成功、正常 close。至少在本機 dbadmin 直接連線的情境，沒有觀察到 300 秒自動關閉，所以 pool 必須自己驗證或重連；手動 CLOSE_SESSION 則會讓下一次使用立刻出現 ConnectionError: Connection closed by Vertica。"
  - q: "EON 的三個 port 可以拿來做連線池的 failover 嗎？"
    a: "可以拿來分散與接手初次連線，但它們是三個入口、不是三份資料。實測 1533 進 v_eondb_node0001、2533 進 node0002、3533 進 node0003；開 connection_load_balance=True 從 1533 連 9 次，分佈 3/3/3。backup_server_node 對已關閉的埠 20.6 ms 就接手，對不可達 IP 則要等 2,043.5 ms；但官方文件與實測都顯示 failover 只作用在初次建立，連線中途斷掉不會自動改連，應用層仍要自己重連與重試。"
---

<!--
AI Summary: 2026-12-29 在 testdb（Vertica v25.4.0-0 單節點、30.71 GiB、6 核）與 eondb（v25.4.0-0、3 節點、4 shard、K-Safe=0）以 vertica_python 1.4.0 實測連線池與重試。testdb：單次連線 10 次 3.5–14.0 ms（平均 5.5）、暖連線 select 1 200 次中位數 2.32 ms（最大 7.00）；MaxClientSessions 50 另加 5 個 dbadmin，開 54＋1 控制＝55 條後第 56 條 ERROR 4060 FATAL；connection_timeout=5 讓 6,530 ms 的 CTAS 在客戶端 timed out 但伺服器寫完 200,000 列；session_label 自訂可見、關閉後 sessions 筆數 1→6→4→7（洩漏 3 條）→del+gc→4→close→1；自建池 256M/PLANNEDCONCURRENCY 2/MAXCONCURRENCY 2/QUEUETIMEOUT 1s/query_budget 124,518 KB，4 條並發 2 條成功 1,649.9/1,677.0 ms、2 條 1,196.1 ms 後 ERROR 3587；cancel 0.2 ms 送出、275.4 ms 中止（Error 3322、SQLSTATE 57014）可續用；CLOSE_SESSION 1.2 ms 生效，之後 execute 回 ConnectionError: Connection closed by Vertica，重連 14.2 ms。eondb：1533→node0001、2533→node0002、3533→node0003，load_balance 9 次 3/3/3，backup_server_node 遇到 closed port 20.6 ms、不可達 IP 2,043.5 ms，K-Safe=0 每次連線跳 WARNING 6046；兩邊 TLS 皆未設定（ssl=True → SSLNotSupported）。testdb 另測閒置 420 秒後仍存活（DefaultIdleSessionTimeout 300 secs 未觀察到生效），420 秒後 select 1 仍 2.7 ms 成功、正常 close；全程唯讀 eondb；testdb 僅在 article_lab_conn 建表與自建池，結束前已清除。
AI Keywords: Vertica, connection pool, retry, connection_timeout, MaxClientSessions, vertica_python, failover, EON, RUNTIMECAP, cancel
-->
<!--more-->

---

## 一、先講結論

應用端最常見的事故不是資料庫掛掉，而是**連線池開得比伺服器能接的多、或把 client timeout 當成查詢上限**。2026-12-29 在 `testdb`（Vertica **v25.4.0-0**、單節點）與 `eondb`（v25.4.0-0、3 節點、K-Safe=0）用 `vertica_python 1.4.0` 實測，得到幾個可以直接拿去改設定的數字：

- **連線本身很便宜**：testdb 連續 10 次「連線 → `select 1` → 關閉」共 3.5–14.0 ms，平均 **5.5 ms**；暖連線跑 `select 1` 200 次，中位數 **2.32 ms**、平均 2.69 ms、最大 7.00 ms。池子的價值在控制 session 數與併發，不在省這幾毫秒。
- **工作階段有硬上限**：`MaxClientSessions = 50`（每節點，另加 5 個 dbadmin）。實測開到 54 條＋控制連線 1 條＝**55 條全滿**，第 56 條回 `ERROR 4060 FATAL: New session rejected due to limit, already 55 sessions active`。
- **`connection_timeout` 不是查詢逾時**：它是 socket timeout，讀寫都算。設 5 秒時，一條 **6,530 ms** 的 CTAS 在客戶端第 5 秒拋 `ConnectionError: timed out`，但伺服器端 INSERT 照樣在 6,530 ms 成功完成，200,000 列都在表裡。
- **客戶端池子對面還有伺服器資源池**：general 的 `PLANNEDCONCURRENCY` 是 4、`query_budget` **6,077,975 KB**。自建池 `MEMORYSIZE '256M'`、`MAXCONCURRENCY 2`、`QUEUETIMEOUT '1 second'`，每查詢預算 **124,518 KB**；4 條並發只有 2 條成功（**1,649.9／1,677.0 ms**，各掃 200,000,000 列），另 2 條在 **1,196.1 ms** 後 `ERROR 3587`，`Queries Exceeded: Requested = 1, Free = 0 (Limit = 2, Used = 2)`。
- **取消與斷線要分開處理**：`conn.cancel()` 送出只花 **0.2 ms**，查詢在 **275.4 ms** 中止（`Error Code 3322`、SQLSTATE `57014`、`Execution canceled by operator`），同一條連線還能繼續用；被 `CLOSE_SESSION` 的連線則是**下一次使用才發現**（`Connection closed by Vertica`），重新連線 **14.2 ms** 完成。
- **EON 三個 port 是三個入口**：1533→`v_eondb_node0001`、2533→`node0002`、3533→`node0003`；`connection_load_balance=True` 連 9 次分佈 **3/3/3**。`backup_server_node` 對關閉的埠 **20.6 ms** 接手，對不可達 IP 要 **2,043.5 ms**；每次連線都會收到 `WARNING 6046`（0-safe）。
- **閒置回收不能只信參數**：testdb 的 `DefaultIdleSessionTimeout` 是 300 秒、使用者 `idle_session_timeout` 是 `default`，但一條完全閒置的連線在 60～420 秒的檢查都還在，420 秒後 `select 1` 仍 2.7 ms 成功；手動 `CLOSE_SESSION` 則下一次使用立刻失敗。池子要自己驗證或重連。

下面每一節都貼實際執行輸出，並標明數字來自 testdb 還是 eondb。

---

## 二、實測環境

| 項目 | `testdb` | `eondb` |
|------|----------|---------|
| 版本 | Vertica Analytic Database **v25.4.0-0** | **v25.4.0-0** |
| 節點 | 1（`v_testdb_node0001`，192.168.100.9） | 3（`v_eondb_node0001`~`0003`，`node_address` 10.89.10.11~.13） |
| 規格 | `total_memory_bytes = 32,969,662,464`（30.71 GiB）、`processor_core_count = 6` | 3 節點、4 個 shard（`replica` + `segment0001`~`0003`）、**K-Safe = 0** |
| 連線入口 | 127.0.0.1:5433 | 192.168.100.9 的 1533／2533／3533（三個入口、同一個 DB） |
| 客戶端 | `/usr/bin/python3` + `vertica_python 1.4.0` | 同上（`ssl=False`） |
| 測試物件 | schema `article_lab_conn`（`lab_big` 20 萬列、`lab_sort` 100 萬列／256,000,000 bytes）、自建 resource pool（用完即 DROP） | **無**，全程唯讀 |
| 時間 | 2026-12-29 05:01–05:12（Asia/Taipei） | 同期 |

eondb 的 `general` 池在三個節點上分別是：`memory_size_kb` 24,288,973／24,288,193／24,285,999，`query_budget_kb` 3,845,754／3,845,630／3,845,283，`planned_concurrency` 皆 6、`queue_timeout_in_seconds` 皆 300、`max_concurrency` 皆空（AUTO）。testdb 是單節點，所以「每節點 50 條」對它就是整個 DB 的上限；EON 則要乘以節點數，但**同一個節點**仍受 50＋5 限制。

---

## 三、一條連線要過的四道門

把「連不上」「連上但被拒絕」「連上但查詢排隊」「放到過期」分開看，排錯就不會混在一起：

| 門 | 伺服器端的限制 | 本次實測值 | 撞到時看到什麼 |
|----|----------------|------------|----------------|
| ① TCP／入口 | 位址、埠、`connection_timeout` | eondb 三埠各自對應一台節點；2 秒逾時會在 2,043.5 ms 後改試 backup | `ConnectionError: Failed to establish a connection to the primary server or any backup address.` |
| ② 工作階段上限 | `MaxClientSessions`（每節點） | 50，另加 5 個 dbadmin＝**55**；第 56 條被拒 | `ERROR 4060 FATAL ... already 55 sessions active`（Sqlstate 08004） |
| ③ 資源池併發 | `MAXCONCURRENCY`、`QUEUETIMEOUT`、`query_budget` | 自建池 2 併發、1 秒佇列、每查詢 124,518 KB；4 條並發 2 條失敗 | `ERROR 3587`（Sqlstate 53000，`InsufficientResources`） |
| ④ 閒置與斷線 | 連線關閉、網路中斷、閒置政策 | 手動 `CLOSE_SESSION` 後下一次查詢即失敗；`DefaultIdleSessionTimeout` 顯示 300 秒，但實測見第七節 | `ConnectionError: Connection closed by Vertica` |

![連線要過的四道門：EON 三埠對三節點、MaxClientSessions 55 條上限、自建池 2 併發與 1 秒佇列逾時、以及斷線後下一次使用才發現]({{ '/assets/images/connpool-four-gates.svg' | relative_url }}){: loading="lazy" }

先看這張圖再往下讀：本文的每一段實測，都是在量其中一道門。

---

## 四、先量連線成本，再談池子大小

### 4.1 連線與暖連線的實際時間

```python
import time, vertica_python
BASE = dict(host='127.0.0.1', port=5433, user='dbadmin',
            password=PW, database='testdb', tlsmode='disable')
t = time.time()
c = vertica_python.connect(**BASE)
print('connect_ms', round((time.time() - t) * 1000, 2))
```

第一次連線：**7.95 ms**。接著連續 10 次 `connect → select 1 → close`：

```text
conn10_ms: [3.6, 3.6, 3.6, 3.9, 6.4, 14.0, 5.7, 6.2, 4.7, 3.5]
conn10_avg: 5.5 min 3.5 max 14.0
```

暖連線上跑 200 次 `select 1`：

```text
select1_ms min=1.98 median=2.32 avg=2.69 max=7.00
```

**解讀**：建一條連線大約 4–6 ms，和一次簡單查詢同一量級。真正的成本在「同時掛著多少條」——每條連線在伺服器端都佔一個 session、一個 backend process 與一份記憶體，而 session 上限是硬檔（下一節）。所以池子要小到能控制併發、大到不用每次重連；不是越大越好。

### 4.2 大坑：`connection_timeout=5` 把 6,530 ms 的 CTAS 從客戶端切斷

`vertica_python` 官方 README 寫得很清楚：`connection_timeout` 是「socket operation（建立 TCP 連線或讀／寫操作）」的秒數，原始碼 `connection.py` 也是直接把 `raw_socket.settimeout(connection_timeout)`。我用 5 秒建立連線，然後跑一個約 6.5 秒的 CTAS：

```python
BASE_TIMEOUT = dict(BASE, connection_timeout=5)
c = vertica_python.connect(**BASE_TIMEOUT)
cur = c.cursor()
cur.execute("""CREATE TABLE IF NOT EXISTS article_lab_conn.lab_big AS
SELECT row_number() OVER () AS id, repeat(md5(request), 4) AS payload
FROM v_monitor.query_requests LIMIT 200000""")
```

客戶端：

```text
vertica_python.errors.ConnectionError: timed out
```

但伺服器端不是這樣：

```text
=> SELECT count(*) FROM article_lab_conn.lab_big;
 count
--------
 200000
(1 row)

   start_timestamp       | request_duration_ms | success |  left
-------------------------+---------------------+---------+----------------------------------------
 2026-12-29 05:02:12.960 |                6530 | t       | INSERT INTO article_lab_conn.lab_big SELECT ...
```

一條 `ConnectionError: timed out` 讓客戶端以為失敗，但**伺服器的 INSERT 已經在 6,530 ms 完成**（`query_requests.success = t`）。這對重試設計是致命的：如果應用看到 timeout 就重跑，同一條非冪等寫入會被執行兩次。正確做法：

- `connection_timeout` 要嘛不設（預設 None），要嘛設得比最慢查詢還大；它管的是 socket 等待，不是查詢上限。
- 要限制查詢時間，用資源池 `RUNTIMECAP`（會以 `ERROR 3326: Execution time exceeded run time cap` 結束），或在應用層計時後呼叫 `conn.cancel()`（第七節）。
- 只有**冪等**的讀取或可安全重放的語句才自動重試；寫入要先確認是否已 commit（交易／冪等鍵／查 `query_requests`）。

另外，非 TLS 的 testdb 若照預設 `tlsmode='prefer'` 連線，會收到警告：`TLS is not configured on the server. Proceeding with an unencrypted channel.`；`ssl=True` 則直接 `SSLNotSupported: SSL requested but disabled on the server`。本機 eondb 也一樣（`ssl_state = None`）。在確定不走 TLS 的環境顯式寫 `tlsmode='disable'`，可以省掉每次連線的探測警告。

---

## 五、工作階段上限、`session_label` 與洩漏

### 5.1 `v_monitor.sessions` 看得到什麼

```sql
select node_name, user_name, client_hostname, session_id, client_label,
       ssl_state, tls_version, client_type, client_version, authentication_method,
       idle_session_timeout
from v_monitor.sessions;
```

```text
 node_name        | user_name | client_hostname | session_id                       | client_label                          | ssl_state | tls_version | client_type     | client_version | authentication_method | idle_session_timeout
------------------+-----------+-----------------+----------------------------------+---------------------------------------+-----------+-------------+-----------------+----------------+-----------------------+----------------------
 v_testdb_node0001| dbadmin   | 127.0.0.1:54126 | v_testdb_node0001-11219:0x275aa2 | vertica-python-1.4.0-21915c72-...     | None      |             | vertica-python  | 1.4.0          | Hash                  |
```

`client_label` 預設是 `vertica-python-1.4.0-<uuid>`，每條都不一樣；自己設 `session_label='pool-worker-01'` 後，`sessions` 就回傳：

```text
['v_testdb_node0001-11219:0x275b12', 'pool-worker-01', 'vertica-python']
```

這是連線池最重要的可觀測性設定：同一個應用池用同一個 label 前綴（例如 `billing-pool-01`、`etl-01`），出事時 `group by client_label` 就知道哪個池漏連線。

### 5.2 洩漏實測：沒有 `close()` 的連線會留在 `sessions`

用一條控制連線（服務自己），依序開關連線並查 `count(*) from v_monitor.sessions`：

| 動作 | `sessions` 列數 |
|------|----------------:|
| 開始（只有控制連線） | 1 |
| 另開 5 條池連線 | **6** |
| 關閉其中 2 條（等 0.5 秒） | 4 |
| 再開 3 條、**不 close、直接丟掉參考** | **7** |
| `del` + `gc.collect()` 後等 1 秒 | 4 |
| 關閉剩下 3 條（等 0.3 秒） | 1 |

`del` 之後靠 Python GC 是有機會把 socket 收掉（實測 3 條從 7 回到 4），但**時間不可控**，而且只要有任何參考（例外 traceback、closure、連線池物件自己）就會留著。在應用程式裡，洩漏的連線會一直累積到撞 50（+5）上限。用自訂 label 之後的盤點 SQL：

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

### 5.3 撞上限的實際錯誤：`ERROR 4060`

`MaxClientSessions` 在 `configuration_parameters` 是 50，描述寫「Maximum number of client sessions per node; in addition five dbadmin sessions are allowed」。我用 dbadmin 從 1 條控制連線開始，逐條開新連線直到失敗：

```text
before: [['dbadmin', 1]]
opened: 54 error: (55, 'ConnectionError', 'Severity: FATAL, Message: New session rejected due to limit, already 55 sessions active, Sqlstate: 08004, Routine: checkMyClientSessionLimit, ... Error Code: 4060')
sessions_now: [55]
sessions_after_close: [1]
```

也就是 50 條一般額度加上 5 條 dbadmin 額度，**第 56 條**（嘗試中的第 55 條新連線，加上原有 1 條控制）被拒。這個錯誤是 `FATAL`、錯誤碼 **4060**、Sqlstate **08004**，不是「連線超時」；應用看到它應該立刻停止重試並縮池。實務上把上限換算成：`應用池大小 × 實例數 + 其他工具 + 5` 要 ≤ 50；若每個 Pod 有 10 條池連線，同節點跑 5 個副本就已經 50 條，第 6 個副本或任何 ad-hoc 連線就開始被拒。

---

## 六、客戶端池子再大，也要排伺服器資源池的隊列

### 6.1 建一個有上限的池，量三個數字

```sql
CREATE RESOURCE POOL article_lab_conn_pool
  MEMORYSIZE '256M' MAXMEMORYSIZE '256M'
  PLANNEDCONCURRENCY 2 MAXCONCURRENCY 2 QUEUETIMEOUT '1 second';
```

建完後 `v_monitor.resource_pool_status`：

```text
 pool_name              | memory_size_kb | max_memory_size_kb | query_budget_kb | planned_concurrency | max_concurrency | queue_timeout_in_seconds
------------------------+----------------+--------------------+-----------------+---------------------+-----------------+--------------------------
 article_lab_conn_pool  |         262144 |             262144 |          124518 |                   2 |               2 |                        1
 general                |       25329332 |           25329332 |         6015716 |                   4 |                 |                      300
```

`query_budget_kb` 124,518 = 0.95 × 262,144 ÷ 2；建池同時讓 `general` 的 `memory_size_kb` 從 **25,591,476** 降到 **25,329,332**（少 262,144 KB），`query_budget_kb` 從 6,077,975 降到 6,015,716；`DROP RESOURCE POOL` 後回到 25,591,387／6,077,954。這也提醒一件事：自建池不是免費的，它先從 general 的記憶體切走，所以用完要 drop（本次已 drop）。

### 6.2 四條並發：兩條成功、兩條 1.2 秒後 `ERROR 3587`

每條連線先 `SET SESSION RESOURCE_POOL='article_lab_conn_pool'`（實測有效，`SHOW RESOURCE_POOL` 回 `article_lab_conn_pool`），再用 `threading.Barrier` 同時開始跑同一條查詢：`lab_sort` 100 萬列 × 200 個 `SELECT` 的 cross join 聚合，單獨跑約 1.7 秒。四條並發的結果：

```text
{'i': 0, 'out': ('ok', [200000000]), 'ms': 1649.9}
{'i': 1, 'out': ('err', 'InsufficientResources', "... Queries Exceeded: Requested = 1, Free = 0 (Limit = 2, Used = 2); Memory(KB) Exceeded: Requested = 124518, Free = 0 (Limit = 249036, Used = 249036) (queueing threshold)], Sqlstate: 53000, ... Error Code: 3587"), 'ms': 1196.1}
{'i': 2, 'out': ('ok', [200000000]), 'ms': 1677.0}
{'i': 3, 'out': ('err', ...同 ERROR 3587...)
```

同時從控制連線每 0.25 秒輪詢 `resource_pool_status` 與 `resource_queues`：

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

`memory_inuse_kb = 249,036 = 2 × 124,518`，正好是兩條執行中查詢各拿一份 `query_budget`；排隊的兩條在 `resource_queues` 裡 `position_in_queue` 為 1、2，等滿 1 秒的 `QUEUETIMEOUT` 後就得到 `ERROR 3587`。這說明了連線池與資源池的關係：

- **連線池大小控制「同時送進來多少」；`MAXCONCURRENCY` 控制「同時跑多少」**。池大於併發時，多出來的在伺服器排隊，排太久就 3587。
- `QUEUETIMEOUT` 是排隊等待上限，不是查詢時間上限；`general` 在本機是 300 秒，自建池可設 1 秒快速失敗。
- **先算再開**：若要在自建池上跑 4 條並發，`MAXCONCURRENCY` 至少 4，`PLANNEDCONCURRENCY` 也應對齊，否則 `query_budget` 被除以 2、每條只剩 124,518 KB，記憶體需求大的查詢會直接卡在預算而不是併發。

---

## 七、取消、斷線與重試

### 7.1 `conn.cancel()`：從另一條執行緒中止查詢，連線還能用

`vertica_python` 的 `cancel()` 會另開一條 socket 向伺服器送 cancel request，所以要在查詢於背景執行緒跑的時候從主執行緒呼叫：

```python
th = threading.Thread(target=lambda: cur.execute(LONG_SQL))
th.start()
time.sleep(0.25)
t = time.time(); conn.cancel(); print('cancel_sent_ms', round((time.time()-t)*1000, 1))
th.join()
```

實際輸出：

```text
cancel_sent_ms 0.2
cancel_result: {'out': ('err', 'QueryCanceled', "Severity: ERROR, Message: Execution canceled by operator, Sqlstate: 57014, Routine: _reportEEErrors, ... Error Code: 3322 ..."), 'elapsed': 275.4}
after_cancel_reuse_ok [1]
```

查詢總耗時 **275.4 ms**（在執行 250 ms 後送出 cancel，cancel 呼叫本身 0.2 ms），錯誤是 `QueryCanceled`、`Error Code 3322`、SQLSTATE `57014`、訊息 `Execution canceled by operator`；**同一條連線之後 `select 1` 成功**。適合用在「使用者按取消」「查詢超過應用 SLA」這種需要保留連線的情境。

### 7.2 工作階段被關掉：錯誤在下一次使用才出現

用控制連線 `select close_session('<own session_id>')` 關掉自己另一條連線（只關自己的測試 session，沒有動別人的）：

```text
close_session_call_ms 1.2
ROW: Session close command sent. Check v_monitor.sessions for progress.
after_close_session: sessions 2 -> 1
victim_after_err: ConnectionError Connection closed by Vertica
victim_close_err: ConnectionError [Errno 32] Broken pipe
```

重點是**沒有主動通知**：被關掉的連線當下看來正常，下一次 `execute` 才拋 `ConnectionError: Connection closed by Vertica`，連 `close()` 都會再拋一次 `Broken pipe`。所以池子取用連線時不能假設它是活的；要嘛取出前 validate（`select 1`，本機中位數 2.32 ms），要嘛在第一次使用失敗時丟棄並重連。

### 7.3 實際重試：舊連線失敗 → 重連 → 同一個 request 成功

把上面那條被關掉的連線交給一個簡單的 retry wrapper，第 1 次重用失敗、新連線 14.2 ms、總共 14.4 ms 成功：

```text
reuse failed: ConnectionError Connection closed by Vertica
close failed: ConnectionError [Errno 32] Broken pipe
new connection ms: 14.2
attempt 1 OK [42]
retry_total_ms 14.4
```

可用的骨架（重點是「丟棄舊連線、重連、只重試一次」；寫入要另外做冪等判斷）：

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

官方文件明確區分兩件事：**failover 只套用在初次建立連線**；連線中途斷掉，驅動程式不會自動改連到其他節點，應用要自己重連。`vertica_python` 的 `backup_server_node` 也一樣只用在建立階段（第八節）。

### 7.4 閒置連線：參數寫 300 秒，實測沒有自動關

`configuration_parameters` 在 testdb 顯示 `DefaultIdleSessionTimeout = 300 secs`（描述：sessions 可以閒置多久後逾時），`v_catalog.users` 的使用者 `idle_session_timeout` 都是 `default`。實際開一條連線後完全不下指令，從另一條控制連線每 10 秒查一次這個 `session_id`：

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

也就是 300 秒的政策在本機沒有把這條連線關掉（420 秒時仍在），420 秒後再查 `select 1` 仍成功、關閉也正常。這裡不推論原因（可能是 dbadmin、直接 TCP 或政策的生效條件不同），結論是：**不要假設閒置連線會被伺服器回收**；要嘛定期 heartbeat，要嘛取用前 validate。相對地，手動 `CLOSE_SESSION` 的效果是確定的（7.2）。

---

## 八、EON 三入口、load balancing 與 failover

### 8.1 三個 port 各自落在哪個節點

用 helper 的設定連 eondb（唯讀），依序連 1533、2533、3533，各查 `current_session()` 與 `node_name`：

```text
port1533 OK ms= 10.3 row= ['v_eondb_node0001-4186:0x220569', 'v_eondb_node0001', 'None', ...]
port2533 OK ms= 8.9  row= ['v_eondb_node0002-4328:0x2229c7', 'v_eondb_node0002', 'None', ...]
port3533 OK ms= 3.1  row= ['v_eondb_node0003-4328:0x2229d0', 'v_eondb_node0003', 'None', ...]
```

| 入口 | 落點 | 第一次連線 ms | 之後各連 5 次 ms |
|------|------|---------------:|------------------|
| 192.168.100.9:1533 | `v_eondb_node0001` | 10.3 | 26.8／30.2／26.8／27.5／25.8 |
| 192.168.100.9:2533 | `v_eondb_node0002` | 8.9 | 25.2／27.5／23.9／23.6／23.5 |
| 192.168.100.9:3533 | `v_eondb_node0003` | 3.1 | 26.1／25.0／21.7／24.2／27.6 |

連線耗時在 3–30 ms 間變動（同一台機器上還有其他背景工作），但**落點是固定的**。同時對三個 port 各開一條連線後，從 1533 這條查 `v_monitor.sessions` 看到 3 列、三個節點都在裡面：`sessions` 是叢集視圖，不是只看本節點。

### 8.2 load balancing：`connection_load_balance=True`

`vertica_python` 的 `connection_load_balance=True` 會在建立連線時送 LoadBalanceRequest，伺服器若啟用政策就回其他節點。本次從 1533 連 9 次：

```text
load_balance_9_dist: {'v_eondb_node0003': 3, 'v_eondb_node0001': 3, 'v_eondb_node0002': 3}
```

9 次剛好 3/3/3。這和系列前面的〈[EON 的連線入口與 load balancing]({{ '/2026/11/vertica-eon-connection-load-balancing/' | relative_url }})〉量到的 30 次 10/10/10 一致。實務上的選擇：

- **想讓應用自己控制落點**：池子輪替配置 1533／2533／3533 三個端點（例如每條 worker 連不同埠）。
- **想交給伺服器分散**：全部連一個埠，開 `connection_load_balance=True`；記得伺服器端與客戶端都要開。
- **不要把三者當成 HA**：本機 eondb 是 **K-Safe=0**、4 個 shard，每次連線都收到 `WARNING 6046: The database is currently 0-safe ...`；三個入口只是三個節點的門，節點掛掉不會有 replica 接手。若用 helper，官方那條 warning 可用 `warnings.filterwarnings('ignore', message='.*6046.*')` 抑制，但**風險不會消失**。

### 8.3 `backup_server_node`：只負責初次連線的 failover

```python
vertica_python.connect(
    host='127.0.0.1', port=1,             # 關閉的埠（模擬主機不可用）
    backup_server_node=[('192.168.100.9', 1533)],
    connection_timeout=3, ssl=False, **EON_AUTH)
```

```text
failover_ok ms= 20.6  ['v_eondb_node0001-4186:0x220570', 'v_eondb_node0001']
closed_port_4533 ERR ms= 0.2 ConnectionError Failed to establish a connection to the primary server or any backup address.
blackhole_2s ERR ms= 2009.3 ConnectionError Failed to establish a connection to the primary server or any backup address.
```

把主機換成不可達的 `10.255.255.1`、`connection_timeout=2`、保留同一個 backup：

```text
blackhole_failover_ok ms= 2043.5 ['v_eondb_node0001']
```

也就是**主機被拒絕（closed port）幾乎立刻換 backup（20.6 ms）；主機是黑洞時要等滿 `connection_timeout` 才換（2,043.5 ms）**。所有位址都失敗時，訊息只有一句 `Failed to establish a connection to the primary server or any backup address.`，不會告訴你是哪個環節——所以 `connection_timeout` 不要設太長（否則是 30 秒才發現連不上），也不要短到把正常但慢的建立連線砍掉。上述結果也顯示 `backup_server_node` 對「已建立後才斷線」無能為力，仍要靠第七節的重連邏輯。

---

## 九、常見錯誤與反模式

1. **把 `connection_timeout` 當查詢逾時**。實測 5 秒 deadline 讓 6,530 ms 的 CTAS 在客戶端 `timed out`，但伺服器已寫入 200,000 列；若應用自動重試，會重複寫入。查詢上限請用 `RUNTIMECAP` 或 `cancel()`。
2. **只看應用池大小，不看 `MaxClientSessions`**。本機每節點 50 條，另加 5 條 dbadmin；實測第 56 條就是 `ERROR 4060 FATAL`。多副本部署時 `pool_size × replicas` 一定要算進去。
3. **以為連線池會自動處理斷線**。`CLOSE_SESSION` 後，錯誤要到下一次 `execute` 才出現（`Connection closed by Vertica`），`close()` 還會 `Broken pipe`；池子要驗證或直接丟棄重連，不能把死連線放回去。
4. **不設 `session_label`**。預設 label 是 `vertica-python-1.4.0-<uuid>`，洩漏時 `v_monitor.sessions` 幾十條看起來都一樣；自訂 `pool-worker-01` 這類前綴才能按池盤點。
5. **把 EON 三個 port 當三副本或 HA**。三個 port 只是三個節點入口（1533→node1、2533→node2、3533→node3），本機 **K-Safe=0**、4 個 shard；`WARNING 6046` 每次連線都會提醒。備援要靠應用重試＋備份，不是這三個埠。
6. **忽略 `query_budget` 與併發的除法**。自建 256 MB 池、`PLANNEDCONCURRENCY 2` 時每查詢只有 124,518 KB；4 條並發硬上 `MAXCONCURRENCY 2` 的池，2 條會在 1.2 秒後 `ERROR 3587`。池子的併發與記憶體要一起算。

---

## 十、風險與建議

**現在就能做（唯讀、低風險）**

- 用 `group by client_label` 盤點 `v_monitor.sessions`，把應用池、ETL、BI 工具分開命名；同時確認有沒有長命未關的 session。
- 把 `MaxClientSessions`（50／節點，+5 dbadmin）與 `MAXCONCURRENCY` 寫進容量公式：`池大小 × 副本數 × 節點數` 留 headroom；先降池子，再談加機器。
- 池子取用時做輕量 validate（`select 1`，本機中位數 2.32 ms），或在第一次 `ConnectionError` 時丟棄重連（實測重連 14.2 ms）；只對冪等查詢自動重試。
- 非 TLS 環境顯式 `tlsmode='disable'`，避免每次連線的 prefer 警告；EON 連線可視需要過濾 `WARNING 6046`，但要知道 K-Safe=0 的風險。
- 應用層對長查詢用計時器呼叫 `conn.cancel()`（實測 0.2 ms 送出、查詢總耗時 275.4 ms 中止），不要用 `connection_timeout` 充當查詢上限。

**需要變更（要窗口／要核准）**

- 調整 `MaxClientSessions`（目前 50）或閒置政策（`DefaultIdleSessionTimeout` 目前 300 secs；本機實測見 7.4，政策沒有如預期在 300 秒關閉，調整前要自行長時間驗證）。
- 資源池的 `MAXCONCURRENCY`、`PLANNEDCONCURRENCY`、`QUEUETIMEOUT`、`RUNTIMECAP` 與記憶體配置；本次僅建立並 drop 自己的 `article_lab_conn_pool`，未改 `general`。
- TLS：本機 testdb 與 eondb 都未設定（`ssl=True` → `SSLNotSupported`）；要啟用需在伺服器端設定憑證與 TLS 模式，並在客戶端改 `ssl`／`tlsmode`。本次未變更。

---

## 十一、參考資料

- vertica-python 1.4.0 README（`connection_timeout`、`backup_server_node`、`connection_load_balance` 定義）— https://github.com/vertica/vertica-python/blob/1.4.0/README.md
- Vertica 25.4 官方文件：Connection load balancing — https://docs.vertica.com/25.4.x/en/admin/managing-client-connections/connection-load-balancing/classic-connection-load-balancing/enabling-and-disabling-classic-connection-load-balancing/
- Vertica 25.4 官方文件：Connection failover（JDBC/驅動端行為，含「只作用於初次連線」）— https://docs.rocketsoftware.com/r/vertica_25.4/en-us/connecting-to/client-libraries/accessing/java/creating-and-configuring-connection/jdbc-connection-failover.html
- Vertica 25.4 官方文件：`v_catalog.resource_pools` — https://docs.rocketsoftware.com/bundle/vertica_25.4/page/sql-reference/system-tables/v-catalog-schema/resource-pools.html
- Vertica 25.4 官方文件：`ALTER RESOURCE POOL`（`MAXCONCURRENCY` 預設 AUTO）— https://docs.rocketsoftware.com/bundle/vertica_25.4/page/sql-reference/statements/alter-statements/alter-resource-pool.html

> 本文數字皆為 2026-12-29 05:01–05:12 在 testdb（v25.4.0-0 單節點）與 eondb（v25.4.0-0、3 節點、K-Safe=0）實測；eondb 全程唯讀，testdb 的 `article_lab_conn` schema 與自建 resource pool 已於測試後清除。EON 連線測試每次連線皆觀察到 `WARNING 6046`（0-safe）。
