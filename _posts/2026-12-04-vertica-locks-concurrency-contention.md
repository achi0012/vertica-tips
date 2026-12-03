---
layout: post
title: "Vertica 鎖與並行衝突診斷：誰在擋我的 DDL"
date: 2026-12-04 05:00:00 +0800
categories: vertica performance
tags: [vertica, locking, concurrency, v-monitor, ddl, blocking]
description: "Vertica 的鎖是表級＋交易級：INSERT/COPY 拿 I 鎖可並行，UPDATE/DELETE 拿 X 鎖互斥，DDL 要 O 鎖。本機實測一條沒 commit 的 UPDATE 讓 ALTER TABLE 等了 21 秒，COPY 進行中讓 ALTER 等 12.3 秒，而未 commit 的 INSERT 讓 DELETE 等 11 秒；純 SELECT 卻完全不擋 DDL（0 秒）。等待中的請求在 v_monitor.locks 是 lock_scope='REQUESTED'、grant_timestamp 為 NULL，預設 300 秒後以 ERROR 11692 收場。"
image: /assets/images/og/vertica-locks-concurrency-contention-zh.png
faq:
  - q: "ALTER TABLE 卡住時，怎麼一眼看出是誰在擋？"
    a: "查 v_monitor.locks，等待中的請求有兩個特徵：lock_scope='REQUESTED' 且 grant_timestamp 為 NULL；拿到鎖的那一列則是 lock_scope='TRANSACTION'。把 locks 自己跟自己 join（object_name 相同、一邊 grant 一邊 request），再各自 join v_monitor.sessions 的 transaction_id，就能列出「誰持有 / 誰在等 / 等幾秒」。本機實測那條查詢在衝突現場回一列，waited 欄位顯示 00:00:02.006297。"
  - q: "Vertica 的 DDL 會等多久才放棄？"
    a: "預設 300 秒（get_config_parameter('LockTimeout') = 300）。本機讓一條沒 commit 的 UPDATE 佔住 X 鎖，另一條 ALTER TABLE 實際等了 303 秒才回來，錯誤是 ROLLBACK 11692: Unavailable: [Txn 0xa0000000b608d8] O lock table - timeout error Timed out O locking Table:article_lab_locks.orders2. X held by [user dbadmin (BEGIN)]。"
  - q: "SELECT 會不會擋住 ALTER TABLE？"
    a: "不會。本機在一個開啟的交易裡跑 SELECT count(*) 讀完 20 萬列，v_monitor.locks 是 0 列，另一條 ALTER TABLE 也在 0 秒內完成。Vertica 的讀取不會留下會擋 DDL 的表鎖，所以「有人一直在查這張表所以不能改」這個判斷在 Vertica 通常不成立。"
  - q: "兩個 COPY 或 INSERT 可以同時跑嗎？"
    a: "可以。INSERT 與 COPY 拿的是 I（Insert）鎖，本機用兩個 session 同時對同一張表 INSERT，兩列 I/TRANSACTION 同時是 granted，時間戳只差 7 微秒。但 I 與 X 衝突：一條沒 commit 的 INSERT 會讓另一條 DELETE 等 11.0 秒。"
  - q: "可以用 close_session 殺掉卡住的那個 session 嗎？"
    a: "可以，而且會連帶 rollback 它未提交的交易。本機讓持有者跑了 UPDATE 100 列但不 commit，再對它執行 close_session：等待中的 ALTER 立刻完成，事後查 amount = 999 的列數是 0，證明那 100 列被回滾。代價是那個 session 上的其他工作一併消失，所以要先確認它只是在等、不是在跑批次。"
  - q: "v_monitor.transactions 裡 is_committed = false 的交易，就是有人忘記 commit 嗎？"
    a: "不是。本機查詢當下 21,964 筆交易裡有 12,186 筆是 false，其中 7,273 筆是 Tuple Mover 的內部交易（description 含 Mergeout），連我下的每一條 SELECT 也都被記成 false。這張表是交易歷史而不是現況，要抓現行阻塞還是得看 v_monitor.locks 的 REQUESTED 列。"
---

<!--
AI Summary: 在 v25.4.0-0 單節點 testdb 用多 session 實測 Vertica 的鎖行為：INSERT/COPY 取 I 鎖（兩個並行 INSERT 同時 granted）、UPDATE/DELETE 取 X 鎖、DDL 請求 O 鎖；未 commit 的 UPDATE 讓 ALTER 等 21 秒，串流 COPY 讓 ALTER 等 12.3 秒，未 commit 的 INSERT 讓 DELETE 等 11 秒，純 SELECT 則 0 秒不阻擋。等待中的請求是 lock_scope='REQUESTED' 且 grant_timestamp 為 NULL，預設 LockTimeout=300 秒（實測 303 秒後 ERROR 11692）。文章給出 who-blocks-whom 診斷查詢、dump_locktable() 的 waits-for 圖、close_session 解除與 rollback 驗證，並記錄 DDL 無法 rollback、query_requests 看不到等鎖語句、transactions.is_committed 不能當現況用三個坑。
AI Keywords: Vertica, 鎖, lock, v_monitor.locks, LockTimeout, DDL 卡住, blocking, close_session, dump_locktable, 並行, INSERT 鎖, COPY
-->
<!--more-->

## 先講結論

「`ALTER TABLE` 跑不動」在 Vertica 幾乎不是死鎖，而是**有人在同一個物件上開著交易沒結束**。本機把這件事拆成可量測的五個場景：

- 一條 **沒 commit 的 UPDATE** 佔住 X 鎖，另一條 `ALTER TABLE` 等了 **21 秒**，等到 COMMIT 才通過。
- 一段 **串流 COPY**（2,000 列、約 16 秒）拿的是 **I 鎖**，期間 `ALTER TABLE` 等了 **12,312 ms**。
- 一條 **沒 commit 的 INSERT** 讓另一條 `DELETE` 等了 **11,017 ms**——I 與 X 衝突。
- **兩個 INSERT 可以同時持有 I 鎖**，兩列 `I / TRANSACTION` 同時 granted，時間差 7 微秒。
- **純 SELECT 不擋 DDL**：在同一個交易裡讀完 20 萬列，`v_monitor.locks` 是 0 列，`ALTER` 0 秒完成。

判斷只需要看兩欄：`lock_scope` 與 `grant_timestamp`。**等待中的請求是 `REQUESTED`、grant 為 NULL**；已持有的是 `TRANSACTION`。至於「等多久會放棄」，預設是 `LockTimeout = 300` 秒，本機實測 **303 秒**後以 `ROLLBACK 11692` 收場。

文章後半給三樣可以直接搬走的東西：一條 who-blocks-whom 查詢、`dump_locktable()` 產生的 waits-for 圖、以及用 `close_session()` 解除並驗證 rollback 的順序。**本機是單節點 Community Edition，跨節點的分散式鎖行為沒有實測**，文中會標明。

## 實測環境

| 項目 | 值 |
|---|---|
| 資料庫 | 本機 `testdb`，Vertica Analytic Database **v25.4.0-0**，單節點 `v_testdb_node0001` |
| 測試 schema | `article_lab_locks`（結束後 `DROP SCHEMA ... CASCADE`） |
| `orders` | 200,000 列 × 5 欄，壓縮後 1.3 MB |
| `stage` | 2 列起跳的載入目標表，最後 2,002 列 |
| 並行方式 | `vsql-testdb` 開多個獨立 session，以 shell 背景程序控制交易長度 |
| 觀察工具 | `v_monitor.locks`、`v_monitor.sessions`、`v_monitor.lock_usage`、`v_monitor.transactions`、`dump_locktable()` |

> 所有輸出都來自 2026-12-04 這一輪實際執行。時間戳是本機時鐘，數字沒有沿用任何範例。

## 一、鎖的三個維度：物件、模式、scope

### 物件：粒度是「表」，不是「列」

`object_name` 長這樣：`Table:article_lab_locks.orders`。沒有列級鎖、沒有 `SELECT ... FOR UPDATE`。這代表**同一張表上的兩個 UPDATE 一定排隊**，不管你更新的列有沒有交集。

### 模式：I 與 X 是這次最常撞到的兩個

| lock_mode | 誰拿 | 本次實測 |
|---|---|---|
| `I` | INSERT、COPY | 兩個 session 同時 granted；期間 ALTER 等 12,312 ms |
| `X` | UPDATE、DELETE | 持有時 ALTER 等 21 秒；DELETE 在未 commit 的 INSERT 後等 11,017 ms |
| `O` | DDL（ALTER / DROP / TRUNCATE） | 所有等待中的 DDL 請求都是 `O` + `REQUESTED` |
| `S` / `SI` / `T` / `U` / `D` | 官方文件列出的其他模式（序列化讀取、Tuple Mover、drop partition 等） | **本機 lab 沒觀察到**，不宣稱 |

`I` 的存在是理解 Vertica 並行的關鍵：**載入之間不互斥**。兩個 `INSERT`、或 `INSERT` 與 `COPY` 可以同時跑，這也是為什麼 Vertica 敢讓多個載入流並行寫同一張表。但 `I` 會擋 `X`——所以「白天載入、晚上刪資料」這種排程一旦重疊，就會出現等了十幾秒的 DELETE。

官方的相容矩陣把這件事寫得很清楚（節錄本次相關的三種）：

| 請求模式 → | I | X | O |
|---|---|---|---|
| **I**（已持有） | I（相容） | X（等） | O（等） |
| **X** | X（等） | X（等） | O（等） |
| **O** | O（等） | O（等） | O（等） |

`O` 是最強的模式，與所有模式都不相容；`I` 只與自己、以及 `D`（drop partition）相容。本機的兩個並行 INSERT、以及 DELETE 等 INSERT，正好各驗證了矩陣的這兩格。

### scope：grant 之前叫 REQUESTED

```sql
=> SELECT object_name, lock_mode, lock_scope, transaction_id,
          request_timestamp, grant_timestamp
   FROM v_monitor.locks;

           object_name           | lock_mode | lock_scope  |  transaction_id   |       request_timestamp       |        grant_timestamp
---------------------------------+-----------+-------------+-------------------+-------------------------------+-------------------------------
 Table:article_lab_locks.orders | X         | TRANSACTION | 45035996285634349 | 2026-12-04 05:04:06.969122+08 | 2026-12-04 05:04:06.969125+08
 Table:article_lab_locks.orders | O         | REQUESTED   | 45035996285634364 | 2026-12-04 05:04:14.00552+08  |
```

兩列、同一個物件、一個持有（X）一個在等（O）。**`locks` 沒有 `is_granted` 欄位**，等待中的判斷式就是 `grant_timestamp IS NULL`。這個設計比欄位名更可靠：grant 與 request 時間可能只差 3 微秒（上表第一列），也可能差到 20 秒。

granted 之後的 scope 幾乎都是 `TRANSACTION`（持有到交易結束）。文件另外列出 `STATEMENT_LOCALPLAN`、`STATEMENT_COMPILE`、`STATEMENT_EXECUTE`、`TRANSACTION_POSTCOMMIT` 四種瞬時 scope，本機在一般 DML 上只看到 `TRANSACTION`。

## 二、五個場景實測

### 場景 A：沒 commit 的 UPDATE，讓 ALTER 等 21 秒

Session A 執行 `BEGIN; UPDATE ... 100 列;`，然後**故意不 commit**；4 秒後 Session B 執行 `ALTER TABLE ... ADD COLUMN`。

```sql
-- Session A
=> BEGIN;
=> UPDATE article_lab_locks.orders SET amount = amount + 0 WHERE order_id <= 100;
 OUTPUT
--------
    100
(1 row)
-- ……這裡停住 25 秒，不送 COMMIT
```

B 的實測牆鐘時間是 **21 秒**，直到 A 送出 `COMMIT` 才回 `ALTER TABLE`。B 在這段期間的狀態就是上面那列 `O / REQUESTED`。

這裡有一個很實務的訊號：**等待列出現在 `locks`，但不會出現在 `v_monitor.query_requests`**。我在 B 卡住時查：

```sql
=> SELECT session_id, statement_id, is_executing, request
   FROM v_monitor.query_requests WHERE is_executing;

             session_id             | statement_id | is_executing |                              request
------------------------------------+--------------+--------------+--------------------------------------------------------------------
 v_testdb_node0001-3431075:0x2498d8 |            1 | t            | select session_id, statement_id, ... where is_executing;
(1 row)
```

只剩我自己那條監控查詢，B 的 `ALTER` 完全不在裡面——因為它連「開始執行」都還沒開始。這直接影響解除手段：`interrupt_statement()` 需要 `(session_id, statement_id)`，而**等鎖的語句拿不到 statement_id**（`v_monitor.sessions.statement_id` 對它是 NULL）。要中止等待者，只能關 session。

### 場景 B：COPY 進行中，ALTER 等 12.3 秒

用 Python 慢慢把 2,000 列餵進 `COPY ... FROM STDIN`（每列間隔 8 ms，總長約 16 秒），第 4 秒時送出 `ALTER TABLE`：

```sql
=> SELECT object_name, lock_mode, lock_scope, transaction_id, grant_timestamp
   FROM v_monitor.locks;

          object_name          | lock_mode | lock_scope  |  transaction_id   |        grant_timestamp
-------------------------------+-----------+-------------+-------------------+-------------------------------
 Table:article_lab_locks.stage | I         | TRANSACTION | 45035996285634652 | 2026-12-04 05:09:58.716599+08
```

3 秒後再查，多了一列 `O / REQUESTED`，`current_statement` 是那條 `ALTER TABLE`。ALTER 的總等待是 **12,312 ms**——剛好等 COPY 把最後一列收完。

這解釋了「為什麼凌晨的批次載入會卡住 DDL」：不是載入慢，而是**載入期間整張表都是 I 鎖，DDL 得排隊**。

順帶一個小坑：如果 COPY 一列都沒載入（我拿 `/dev/null` 試），它連交易都不開：

```sql
=> COPY article_lab_locks.stage FROM LOCAL '/dev/null' DELIMITER ',';
 Rows Loaded
-------------
           0
INFO 2372:  Cannot commit; no transaction in progress
```

沒有交易就沒有鎖，`v_monitor.locks` 是 0 列。用「有沒有鎖」來判斷「COPY 是否還在跑」時，要記得這條邊界。

### 場景 C：未 commit 的 INSERT 讓 DELETE 等 11 秒

```sql
-- Session A
=> BEGIN;
=> INSERT INTO article_lab_locks.stage VALUES (9100,'holder');
-- 不 commit，停 14 秒

-- Session B（3 秒後）
=> DELETE FROM article_lab_locks.stage WHERE id = 9101;
```

B 期間的 `locks`：

```
 Table:article_lab_locks.stage | I  | TRANSACTION | 2026-12-04 05:11:08.825627+08 | 2026-12-04 05:11:08.825629+08
 Table:article_lab_locks.stage | X  | REQUESTED   | 2026-12-04 05:11:14.840826+08 |
```

DELETE 等了 **11,017 ms**。注意它請求的是 `X`，不是 `I`——**讀寫不對稱**：INSERT 之間相容，但任何 UPDATE / DELETE 都要等所有 I 鎖放掉。

### 場景 C-2：三條語句排成一列，不是死鎖

如果同時有兩條 DDL 在等，`locks` 會出現一個持有者加多個 `REQUESTED`：

```
 Table:article_lab_locks.orders | X | TRANSACTION | 45035996285634417 | 2026-12-04 05:05:35.266683+08
 Table:article_lab_locks.orders | O | REQUESTED   | 45035996285634421 | (NULL)
 Table:article_lab_locks.orders | O | REQUESTED   | 45035996285634424 | (NULL)
```

對應的 `current_statement` 分別是 `ADD COLUMN pad_e` 與 `ADD COLUMN pad_f`，請求時間差 3 秒。兩條 ALTER 最後**依序成功**（都回 `ALTER TABLE`），因為 `O` 與 `O` 不相容，官方文件寫的原則是「無法升級成共同模式時，請求排隊、依序授予」。

這件事的實務意義：**Vertica 的鎖等待是佇列，不是迴圈**。只要持有者會結束，等待者就會依序通過；真正該擔心的是持有者永遠不結束（應用程式 crash 但連線沒斷），那才會撐到 300 秒 timeout。死鎖在單一物件上不會發生——多物件交叉等待才會，那需要兩張表互鎖，本機沒有造出來，不在這篇的實測範圍。

### 場景 D：兩個 INSERT 可以同時持有 I 鎖

同一張表、兩個 session、各自 `BEGIN; INSERT;` 停 8 秒：

```
 Table:article_lab_locks.stage | I | TRANSACTION | 45035996285634700 | 2026-12-04 05:10:52.02072+08
 Table:article_lab_locks.stage | I | TRANSACTION | 45035996285634701 | 2026-12-04 05:10:52.020727+08
```

兩列都 granted，時間差 **7 微秒**。這是設計，不是 bug：載入並行是 Vertica 的賣點之一。反過來說，**「有鎖」不等於「有問題」**，看到 `I` 鎖不用緊張，看到 `REQUESTED` 才要。

### 場景 E：純 SELECT 不擋 DDL（0 秒）

這是最容易誤判的一條。我在一個開啟的交易裡跑 `SELECT count(*)` 讀完 20 萬列，停在交易裡 20 秒，然後從另一個 session 送出 `ALTER TABLE`：

```sql
=> SELECT object_name, lock_mode, lock_scope, transaction_id, grant_timestamp
   FROM v_monitor.locks;
 object_name | lock_mode | lock_scope | transaction_id | grant_timestamp
-------------+-----------+------------+----------------+-----------------
(0 rows)
```

`locks` 空；`ALTER TABLE` **0 秒**完成。

所以「報表在跑，所以不能改表」在 Vertica 通常不成立。真正會擋 DDL 的是**寫入**（I 或 X），不是讀取。官方文件寫得更精確：`S` 鎖只用在 SERIALIZABLE 隔離層級的 SELECT，而「READ COMMITTED 模式下的 SELECT 不需要 S 表鎖」——本機 session 預設就是 READ COMMITTED，所以查詢根本沒進鎖表。這也是為什麼在 Vertica 上做線上 schema 變更比在 OLTP 資料庫容易得多。

### 五個場景的成本對照

| 持有者 | 等待者 | 等待時間 | 判讀 |
|---|---|---|---|
| `UPDATE`（未 commit） | `ALTER TABLE` | 21 秒（到 COMMIT） | X vs O |
| `COPY ... FROM STDIN`（2,000 列串流） | `ALTER TABLE` | 12,312 ms | I vs O |
| `INSERT`（未 commit） | `DELETE` | 11,017 ms | I vs X |
| `INSERT` × 2（並行） | 彼此 | 0（同時 granted） | I vs I 相容 |
| `SELECT`（交易開啟中） | `ALTER TABLE` | 0 秒 | 讀取不進鎖表 |
| `BEGIN` 後閒置 | `ALTER TABLE` | 303 秒後 ERROR 11692 | 撐到 LockTimeout |

最後一列是下面第五節的實測。整張表只有一個結論：**等待時間的長度等於持有者交易的生命週期**，與你執行的語句本身多快無關。

## 三、診斷：一條查詢回答「誰擋誰」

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

三個 join 的重點：

1. `locks` 自連——同一個 `object_name` 上，一邊 grant、一邊 request。
2. `locks.transaction_id` 對得上 `sessions.transaction_id`，所以能拿到 `session_id`、`user_name`、`current_statement`。
3. `now() - request_timestamp` 直接給你等多久，不必自己心算時間戳。

`held_by` 那張 session 的 `current_statement` 常常是空的——因為它正在「等 client 送下一句」。**空白就是線索**：代表這是一個開著交易不動的 session，通常就是應用程式忘了 commit。

### dump_locktable()：把等待畫成圖

```sql
=> SELECT dump_locktable();
```

回傳的是 Graphviz DOT 文字（本次節錄）：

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

同一份內容會回兩張圖（單節點視角與 combined 視角），第二張只是標題不同。把這段 DOT 貼進 Graphviz 就是現成的 waits-for 圖；`Null` 那條就是等待中的邊。**圖上的交易描述直接寫著 `BEGIN`**——那個「只 BEGIN 不做事」的 session 就是兇手。

![waits-for 圖：Session A 的未提交 UPDATE 持有 X 鎖，Session B 的 ALTER TABLE 請求 O 鎖並等待 21 秒]({{ '/assets/images/locks-waits-for-graph.svg' | relative_url }}){: loading="lazy" }

### lock_usage：事後追「誰最常等」

`v_monitor.locks` 是**當下**，`v_monitor.lock_usage` 是**每個 session 的累計**：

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

上面那兩列 43.9 秒與 39.0 秒，就是我反覆測試時被鎖住的 ALTER。整台機器歷史上總共只記錄了 **31 次**等待（`sum(wait_count)`），最大 43.96 秒——單節點開發機沒有什麼鎖競爭，這反而是好事：代表下面的現象都是我自己造的，不是環境雜訊。

`max_hold_time` 幾乎都是毫秒級，只有 `wait_time` 是秒級，這個對比很能說明問題：**鎖本身不貴，貴的是有人拿著不放。**

### 別用 transactions.is_committed 找「忘記 commit 的人」

這是最容易踩的坑。`v_monitor.transactions` 有一欄 `is_committed`，看起來天生就是要抓「開了交易沒結束」：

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

21,964 筆裡有 12,186 筆是 false，其中 7,273 筆是 Tuple Mover 的內部交易（`description` 含 `Mergeout`）。更麻煩的是：**我下的每一條唯讀 SELECT 也被記成 false**——上面這條查詢自己也會變成其中一筆，所以你重跑一次，數字一定跟我不一樣。這張表是交易歷史，不是現況快照，`is_committed = false` 只代表「這筆交易沒有以 COMMIT 結束」，包含 rollback、包含內部交易、包含你剛剛那條查詢。

同一張表也解釋了上一節的錯誤訊息為什麼寫 SERIALIZABLE：本機 14,653 筆交易的 isolation 是 SERIALIZABLE（DDL 與內部作業），7,311 筆是 READ COMMITTED（一般 DML session）。

要抓現行阻塞，還是回到 `v_monitor.locks` 的 `REQUESTED` 列。

## 四、等鎖 vs 其他「卡住」：怎麼分

| 現象 | `locks` 有 REQUESTED 列 | `query_requests.is_executing` 有它 | 判斷 |
|---|---|---|---|
| 等表鎖 | 有 | 沒有 | 本文主場景 |
| 正在執行但很慢 | 沒有 | 有 | 去看 `execution_engine_profiles`、資源池 |
| 連線卡在 client 端 | 沒有 | 沒有 | `sessions.current_statement` 空白、交易開著 |
| 等資源池排隊 | 沒有 | 有 | **未實測**（本機沒有製造排隊） |

前兩列是我實測的結果；第四列我沒有在 testdb 上造出資源池排隊（需要改資源池設定），所以標「未實測」，不寫成結論。可以確定的是：**有 REQUESTED 列就一定是等鎖**，沒有則要往別的方向查。

## 五、解除：先看、再等、最後才關 session

### 步驟 1：確認持有者是不是「只是開著交易」

```sql
=> SELECT s.session_id, s.user_name, s.transaction_start,
          now() - s.transaction_start AS open_for,
          left(s.current_statement, 60) AS stmt
   FROM v_monitor.sessions s
   WHERE s.transaction_id IN (
     SELECT transaction_id FROM v_monitor.locks WHERE grant_timestamp IS NOT NULL
   );
```

`current_statement` 空白、`open_for` 好幾分鐘 → 幾乎可以確定是應用程式忘了 commit。**最快的解不是殺它，是叫應用程式 commit。**

### 步驟 2：等。預設 300 秒，實測 303 秒

我讓持有者撐 340 秒、等待者用預設值，結果：

```
B end: 05:18:01 wall=303s
ROLLBACK 11692:  Unavailable: [Txn 0xa0000000b608d8] O lock table - timeout error
Timed out O locking Table:article_lab_locks.orders2. X held by [user dbadmin (BEGIN)].
Your current transaction isolation level is SERIALIZABLE
```

三個資訊都在裡面：**等的是 O 鎖、物件是 orders2、持有者是 dbadmin 且交易描述是 `BEGIN`**。最後那句 `isolation level is SERIALIZABLE` 也值得記：DDL 交易在 `v_monitor.transactions` 裡記成 SERIALIZABLE，一般 DML session 則是 READ COMMITTED，所以 DDL 的衝突判定比 DML 嚴格。

`LockTimeout` 是資料庫層參數（`get_config_parameter('LockTimeout')` = 300），**不能用 `SET LockTimeout = 8` 在 session 裡改**——25.4 回 `ERROR 5286: Unsupported SET option LockTimeout`。

### 步驟 3：真的要解除，用 close_session

```sql
=> SELECT close_session('v_testdb_node0001-3431075:0x24994b');
                               closed
--------------------------------------------------------------------
 Session close command sent. Check v_monitor.sessions for progress.
```

實測結果：等待中的 `ALTER TABLE` **立刻**完成（0 秒），`v_monitor.locks` 回到 0 列。持有者那邊呢？我在它裡面先 `UPDATE ... SET amount = 999 WHERE order_id <= 100`，關掉之後查：

```sql
=> SELECT count(*) FROM article_lab_locks.orders WHERE amount = 999;
 count
-------
     0
```

**100 列全部回滾**。這是 close_session 的語意：結束 session 等於替它做 rollback，不是 commit。所以它適合用在「應用程式當掉、交易卡死」的情境，不適合用在「它其實正在跑重要批次」的情境——後者你要等或請對方 commit。

## 六、常見錯誤與反模式

1. **第一步就重啟節點。** 重啟會把所有未提交交易回滾、讓所有 session 斷線，恢復時間以分鐘計；而 90% 的情況只是一條 `BEGIN` 掛在那裡。上面三個步驟都是唯讀查詢，成本是毫秒級。
2. **以為 `BEGIN; ALTER TABLE ...; ROLLBACK;` 可以還原。** 不行。本機實測：`BEGIN` → `ALTER TABLE ADD COLUMN rollback_me` → `ROLLBACK` 之後，`v_catalog.columns` 裡那一欄**還在**（count = 1）。DDL 會隱式提交，`ROLLBACK` 只對後面的 DML 有效。
3. **用 `SELECT count(*)` 判斷有沒有鎖。** `locks` 空不代表沒事：可能是等資源池、可能是 client 端卡住、也可能只是跑得慢。要判斷等鎖，看的是 `REQUESTED` 列。
4. **以為長查詢會擋 DDL。** 實測 0 秒。這個誤判會讓你白白避開可維護時段。
5. **對等待中的語句下 `interrupt_statement`。** 等鎖的語句沒有 `statement_id`（`sessions.statement_id` 是 NULL、`query_requests` 裡也沒有），你會拿到空值並組成語法錯誤。要中止等待者只能 `close_session`。
6. **用 `v_monitor.transactions.is_committed` 當「現在有沒有卡住」的儀表板。** 本機 21,957 筆裡 12,181 筆是 false，還會隨著每一條 SELECT 增加。這個數字放上監控只會製造誤報。

## 七、風險與建議

**現在就能做（唯讀、低風險）**

- 把「誰擋誰」那條查詢包成運維腳本，卡住時第一時間跑它，而不是先看 CPU。
- 監控 `v_monitor.locks` 的 `REQUESTED` 列數與 `now() - request_timestamp`，超過 30 秒就告警。本機歷史最大值 43.96 秒，正常環境應該接近 0。
- 巡檢 `v_monitor.lock_usage` 的 `max_wait_time`，找出長期在等的物件與 session，回頭修應用程式的交易邊界。

告警查詢可以長這樣，回傳 0 就是健康：

```sql
=> SELECT count(*) AS stuck_waits
   FROM v_monitor.locks
   WHERE grant_timestamp IS NULL
     AND now() - request_timestamp > interval '30 seconds';
```

為什麼門檻是 30 秒而不是 0：正常情況下 DDL 撞到短命的 I 鎖（例如一次 2,000 列的 COPY）也會等個幾秒，那是健康的排隊；超過 30 秒才代表「持有者不是在做短交易，而是忘了結束」。本機這次量到的 21 秒、12.3 秒、11.0 秒三個案例，都在 30 秒門檻下方——它們是我刻意造出來的，真實環境的批次載入常常超過。

**需要變更（要窗口、要核准）**

- 調整 `LockTimeout`（`ALTER DATABASE ... SET PARAMETER`）——本機沒做，屬於全庫參數。
- 用 `close_session` 解除阻塞——會 rollback 對方未提交的交易，要先確認那個 session 沒有在跑批次。
- 把 DDL 與載入排程錯開。這是最有效的「解法」，而且不需要任何權限。

## 八、參考資料

- [Lock modes（Vertica 26.1 官方文件）](https://docs.vertica.com/26.1.x/en/admin/db-locks/lock-modes/)：U/T/S/I/IV/SI/X/D/O 九種模式的定義、相容矩陣與鎖強度。
- [LOCKS（Vertica 25.2 系統表文件）](https://docs.vertica.com/25.2.x/en/sql-reference/system-tables/v-monitor-schema/locks/)：`lock_scope` 的五種取值與 `REQUESTED` 語意。
- [DB locks](https://docs.vertica.com/26.1.x/en/admin/db-locks/)：物件鎖與系統鎖的分類。
- 本機 `\df interrupt_statement`、`\df close_session`、`\df dump_locktable` 的函式簽章（25.4.0-0 實查）。
