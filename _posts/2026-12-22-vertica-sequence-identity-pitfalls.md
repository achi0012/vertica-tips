---
layout: post
title: "Vertica Sequence 與 IDENTITY：叢集上的自動遞增為什麼會跳號"
date: 2026-12-22 05:00:00 +0800
categories: vertica sql
tags: [vertica, sequence, identity, auto-increment, concurrency, cache]
description: "Vertica 的 IDENTITY 與 CREATE SEQUENCE 都採「每個 session 先預約一整段」的快取設計，預設 250,000。本機 testdb（v25.4.0-0 單節點）實測：第一個 session 插入 3 列拿到 1、2、3，換一個 session 插 1 列直接跳到 250,001；三個 session 各插 1 列則是 1、250,001、500,001，而 v_catalog.sequences.current_value 已到 750,000。跳號是設計不是 bug：本文實測 CACHE、ROLLBACK、並行 session、COPY 重跑與 ALTER SEQUENCE，並整理需要連續編號時的替代做法。"
image: /assets/images/og/vertica-sequence-identity-pitfalls-zh.png
faq:
  - q: "Vertica 的 IDENTITY 為什麼會一次跳 250,000 號？"
    a: "因為預設 CACHE 是 250,000，而且以 session 為單位整段預約。實測第一個 session 插入 3 列拿到 id 1、2、3，v_catalog.sequences.current_value 立刻變成 250,000；第二個 session 插 1 列就拿到 250,001，current_value 變成 500,000。只要換 session（叢集上則是換節點）就會換一段，沒用完的號碼不會退回。"
  - q: "ROLLBACK 之後，sequence 的號碼會還原嗎？"
    a: "不會。實測 NO CACHE 的 sequence 在交易內 nextval 得到 102，ROLLBACK 後下一次是 103；IDENTITY 表（CACHE 1）第一列 id 1 回滾後，下一列是 id 2。CHECK 條件違反的失敗語句也消耗了 id 1，下一筆直接從 2 開始。"
  - q: "同一條 SELECT 裡呼叫兩次 nextval 會拿到兩個不同號碼嗎？"
    a: "不會。實測 SELECT nextval('s_dup'), nextval('s_dup') 兩個欄位都回 1，下一條語句才拿到 2；即使寫成 nextval('s_dup') + 0 也一樣回 3、3。要一次取多個號碼必須有資料列來源（例如 FROM 一張表），且不能加 ORDER BY，否則會回 ERROR 9015。"
  - q: "COPY 載入 IDENTITY 表要注意什麼？"
    a: "來源檔案不要含 IDENTITY 欄位。COPY t_copy (id, v) 會直接回 ERROR 2762: Cannot load into IDENTITY column \"id\"；若不寫欄位清單又給兩欄，COPY 會默默回 Rows Loaded 0，REJECTED DATA AS TABLE 裡每列的 rejected_reason 是 Too many columns found。只給非 IDENTITY 欄位的單欄檔案則正常，5 列拿到連續 id。"
  - q: "要連續編號又不跳號，該怎麼做？"
    a: "不要拿 sequence 或 IDENTITY 當發票號、訂單號這類必須連續的業務鍵：它只保證唯一，不保證連續，而且每個新 session 可能先吃掉 249,999 個號碼。需要連續時可在載入後用 ROW_NUMBER() OVER (ORDER BY ...) 事後補號（實測 3 列得到 1、2、3），或用時間戳加雜湊；sequence 只留給不需要連續性的代理鍵。"
---
<!--
AI Summary: 以 2026-12-22 testdb（v25.4.0-0、單節點）的 article_lab_seq 實測 Vertica sequence/IDENTITY 跳號機制。預設 cache 250,000 且以 session 為單位預約：同一 session 插 3 列得 1,2,3，新 session 第 1 列得 250,001（current_value 250,000→500,000）；3 個並行 session 各插 1 列得 1/250,001/500,001（current_value 750,000）。CACHE 100 的 sequence 三 session 交錯得到 1/101/201；ROLLBACK 不還原（102 回滾後 103）；同一 SELECT 兩個 nextval 同值；COPY (id,v) 回 ERROR 2762、無欄位清單含 id 默默 Rows Loaded 0（Too many columns found）；ALTER SEQUENCE RESTART 需 WITH；10,000 列 INSERT 預設 cache 6.111 ms、NO CACHE 19,122.704 ms（約 3,129 倍）。跨節點行為依官方文件標為未實測。
AI Keywords: Vertica, sequence, IDENTITY, AUTO_INCREMENT, CACHE, NEXTVAL, session cache, gap, rollback, COPY, ALTER SEQUENCE, RESTART, ERROR 2444, ERROR 2762, ERROR 9015, ERROR 4698, testdb, 25.4
-->
<!--more-->

---

## 一、先講結論

「自動遞增怎麼會跳號？」是 Vertica 新手最常回報的「bug」之一，但它其實是**快取設計的必然結果**：序號不是一列一列向中樞要，而是每個 session（在叢集上是每個節點）先**整段預約** CACHE 個號碼，沒用完的段落就成為永久缺口。

本篇在 testdb（v25.4.0-0，單節點）自建 `article_lab_seq` schema，把每一種情境都跑過一次。重點（實測日期 2026-12-22，Asia/Taipei）：

| 問題 | 本機實測答案 |
|------|--------------|
| 預設 CACHE 多大？ | **250,000**。IDENTITY 與 `CREATE SEQUENCE` 都一樣，`v_catalog.sequences.session_cache_count` 直接看得到 |
| 同一個 session 插 3 列 | id = **1, 2, 3**；`current_value` 立刻變 **250,000** |
| 換一個新 session 插 1 列 | id = **250,001**；`current_value` 變 **500,000**，但表裡只有 4 列 |
| 3 個 session 各插 1 列 | **1 / 250,001 / 500,001**；`current_value` = 750,000 |
| 3 個 session 共用 `CACHE 100` 的 sequence | 交錯取得 **1 / 101 / 201**，同一 session 下一次是 2 / 102 / 202 |
| `CREATE SEQUENCE ... NOCACHE` | **ERROR 4856**，語法要寫 `NO CACHE`（兩個字） |
| 交易 ROLLBACK | 不還原：102 回滾後下一次是 **103** |
| 同一條 SELECT 兩個 `nextval` | **同值**（1 與 1） |
| `SELECT nextval(...) FROM t ORDER BY ...` | **ERROR 9015**（只能放外層 SELECT list） |
| COPY 重跑同一個檔（IDENTITY 表） | 第一次 id 1–5、第二次 id 6–10，`v` 只有 5 個相異值 = 重複列 |
| COPY 檔含 id 欄位 | `COPY (id,v)` → **ERROR 2762**；不寫欄位清單 → 默默 **Rows Loaded 0** |
| 10,000 列 INSERT：預設 CACHE vs `NO CACHE` | **6.111 ms vs 19,122.704 ms**（約 3,129 倍） |

一句話：**sequence 保證唯一，不保證連續；跳號是設計，不是 bug。** 下面每個數字與錯誤訊息都來自本次實跑。

![三個 session 各插 1 列時，IDENTITY 預設 cache 250,000 如何各自預約一整段並造成 249,999 個缺口]({{ '/assets/images/seq-cache-chunks.svg' | relative_url }}){: loading="lazy" }

---

## 二、實測環境

| 項目 | 值 |
|------|-----|
| 資料庫 | `testdb`，Vertica Analytic Database **v25.4.0-0**，Community Edition |
| 節點 | 單節點 `v_testdb_node0001` |
| 起始 sequence 數 | `v_catalog.sequences` **53 筆**（全是既有 schema 的；唯讀查，未改動） |
| `ClusterSequenceCacheMode` | `get_config_parameter` 實查 **1**（預設） |
| Lab schema | `article_lab_seq`（自建；最多同時 21 個 sequence，含 IDENTITY 自動產生的；結束前 `DROP SCHEMA article_lab_seq CASCADE`，事後再查 schema 0、sequence 回到 53） |
| 第二個 lab | `article_lab_seq2`（只驗 ALTER IDENTITY 底層 sequence，用完即 DROP） |

**能測與不能測先說清楚**：本篇所有「每個 session 預約一段」的實測都在**單節點**完成。官方文件說的是「每個**節點**在每個 session 各自持有 cache，由 initiator 一次向 catalog 申請後分配給所有節點」，本機只有一個節點，**節點之間各自持有 cache、值可能亂序、跨節點的 cache 分配行為未在本機實測**；文中凡屬這類敘述都會標明「依官方文件」。

---

## 三、核心原理：CACHE 是「整段預約」，不是「要用才拿」

### 3.1 IDENTITY 與命名 sequence 的差別

兩者底層是同一套 sequence，但包裝不同（對照官方 *Sequence types compared*，並以本機實測補充）：

| 能力 | 命名 sequence（`CREATE SEQUENCE`） | IDENTITY 欄位 |
|------|-----------------------------------|---------------|
| 獨立物件 | 是 | 否，只屬於一張表 |
| 自動名字 | 自己指定 | `<table>_<column>_seq`（實測表 `t_id` → `t_id_id_seq`；表 `t` → `t_id_seq`） |
| 跨表共用 | 可 | 不可 |
| 預設 cache | 250,000 | 250,000 |
| 用於 `DEFAULT` 表達式 | 可以（`DEFAULT nextval('seq')` 實測有效） | 不適用 |
| INSERT 時指定值 | 可以 | 不行：`ERROR 2444: Cannot insert into or update IDENTITY/AUTO_INCREMENT column "id"` |
| 語法 | `CREATE SEQUENCE ... [START n] [INCREMENT BY n] [CACHE n \| NO CACHE] [CYCLE]` | `IDENTITY [(start, increment[, cache-size])]`，也可寫 `IDENTITY(100)` = cache 100 |
| 參數調整 | `ALTER SEQUENCE ... CACHE / INCREMENT / RESTART WITH` | 底層 sequence 可 `ALTER SEQUENCE`；`ALTER TABLE ... ALTER COLUMN ... RESTART` 回 `ERROR 4856`；`DROP SEQUENCE` 回 `ROLLBACK 4698` |
| CYCLE | 有 | 無（`allow_cycle = f`） |

### 3.2 「每個 session 一段」怎麼發生

官方文件（*Sequence caching*／*Distributing sequences*）的流程是：session 開始時，initiator 節點先向 catalog 申請 cache，再把各節點的區段分配下去；**預設每節點每 session 預留 250,000 個值**。節點之間各自用自己的 cache，所以：

* 所有值保證唯一，但**可能亂序**（`v_catalog.sequences.output_ordered = f`）。
* 節點 2 若一個 cache 都沒用完，剩下的號碼就是永久缺口。
* 語句在 `nextval` 之後失敗、session 斷線、或 initiator 提前配發新 cache，都會讓已預約的值遺失。

在單節點上，上述行為等價於「**每個 session 各自預約一段**」。本次實測完全符合：每次換一個新 session，`current_value` 就往前推 250,000（見 4.2、4.3）。

### 3.3 先學會看 `v_catalog.sequences`

```sql
=> SELECT sequence_schema, sequence_name, identity_table_name, session_cache_count,
         current_value, increment_by, allow_cycle, output_ordered
   FROM v_catalog.sequences
   WHERE sequence_schema = 'article_lab_seq' ORDER BY sequence_name;
 sequence_schema | sequence_name | identity_table_name | session_cache_count | current_value | increment_by | allow_cycle | output_ordered
-----------------+---------------+---------------------+---------------------+---------------+--------------+-------------+----------------
 article_lab_seq | t_id_id_seq   | t_id                |              250000 |        250000 |            1 | f           | f
```

三個欄位最常被誤讀：

* `session_cache_count`：每個節點/session 預約幾個（不是目前剩多少）。
* `current_value`：**已被預約區段的結尾**，不等於 `max(id)`。例如 t_id 表只有 4 列、`max(id)=250,001`，`current_value` 已是 500,000。
* `identity_table_name` 非空表示這是某張 IDENTITY 欄位自動產生的 sequence。

---

## 四、Step-by-step 實測

### 4.1 IDENTITY 基本行為與三種寫法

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

三種參數寫法（實測建表後查 `v_catalog.sequences`）：

```sql
CREATE TABLE article_lab_seq.t_id10   (id IDENTITY(100,10), v varchar(10));   -- start 100, 每列 +10
CREATE TABLE article_lab_seq.t_small  (id IDENTITY(1,1,10), v varchar(10));   -- cache 10
CREATE TABLE article_lab_seq.t_small2 (id IDENTITY(100),    v varchar(10));   -- cache 100（start 預設 1）
```

* `t_id10` 插入 3 列得到 **100, 110, 120**；`increment_by = 10`，`current_value = 2,500,090`（100 + 249,999×10，整段 250,000 個已預約）。
* `t_small` / `t_small2` 的 `session_cache_count` 分別是 **10** 與 **100**。

IDENTITY 欄位不能自己指定值：

```sql
=> INSERT INTO article_lab_seq.t_id (id, v) VALUES (999, 'explicit');
ERROR 2444:  Cannot insert into or update IDENTITY/AUTO_INCREMENT column "id"
```

命名 sequence 的兩個語法地雷（都是實測撞到的）：

```sql
=> CREATE SEQUENCE article_lab_seq.s_nocache NOCACHE;
ERROR 4856:  Syntax error at or near "NOCACHE" at character 43
=> CREATE SEQUENCE article_lab_seq.s_nc2 NO CACHE;      -- 這樣才對，session_cache_count = 1
CREATE SEQUENCE
```

### 4.2 預設 cache 250,000：換一個 session 就跳 250,000

第一個 session：

```sql
=> CREATE TABLE article_lab_seq.t_id (id IDENTITY, v varchar(20));
=> INSERT INTO article_lab_seq.t_id (v) VALUES ('a'),('b'),('c');   -- id = 1, 2, 3
=> SELECT sequence_name, session_cache_count, current_value
   FROM v_catalog.sequences WHERE sequence_schema='article_lab_seq' AND identity_table_name='t_id';
 sequence_name | session_cache_count | current_value
---------------+---------------------+---------------
 t_id_id_seq   |              250000 |        250000
```

第二個 session（另一條 vsql 連線）只插 1 列：

```sql
=> INSERT INTO article_lab_seq.t_id (v) VALUES ('d');       -- id = 250001
=> SELECT id, v FROM article_lab_seq.t_id ORDER BY id;
   id   | v
--------+---
      1 | a
      2 | b
      3 | c
 250001 | d
 current_value → 500000
```

表裡只有 4 列，`max(id)` 是 250,001，但 `current_value` 已經是 500,000：第二個 session 一次把 250,001–500,000 整段預約走，只用了第一號。**249,997 個號碼（4–250,000）就此永遠不會出現。**

### 4.3 並行 session：三個連線交錯取號

**命名 sequence，`CACHE 100`**（三個連線輪流呼叫 `nextval`）：

```
round 1 session A -> 1
round 1 session B -> 101
round 1 session C -> 201
round 2 session A -> 2
round 2 session B -> 102
round 2 session C -> 202
catalog: s_conc | session_cache_count=100 | current_value=300
```

每個 session 拿到自己的 100 個區段（A: 1–100、B: 101–200、C: 201–300），第二輪還在各自區段內，所以是 2、102、202。**並行不等於連續**：同一時刻拿到的號碼可能相差 100。

**IDENTITY（預設 cache），三個連線各插 1 列**（`article_lab_seq.t_conc2`，autocommit）：

```
session A id=1
session B id=250001
session C id=500001
summary: count=3, min=1, max=500001
catalog: t_conc2_id_seq | session_cache_count=250000 | current_value=750000
第二輪（同三個連線各再插 1 列）：A=2、B=250002、C=500002
```

**同一個 session 連續插入不會跳**（A 從 1 到 2），只有**換 session（或叢集上換節點）**才會換區段。這正是叢集上「同一條 INSERT SELECT 某些列拿到 1、某些拿到 250,001」的機制；單節點無法重現多節點同時寫入，**跨節點的交錯與 `ClusterSequenceCacheMode = 0` 的行為未在本機實測**（官方文件：每個節點各自持有 cache）。

### 4.4 ROLLBACK、失敗語句與斷線：號碼照樣消耗

**命名 sequence**（`NO CACHE`）：

```sql
BEGIN;
SELECT nextval('article_lab_seq.s_nc2') AS in_txn;   -- 102
ROLLBACK;
SELECT nextval('article_lab_seq.s_nc2') AS after_rollback;  -- 103
```

**IDENTITY 表（CACHE 1）**：

```
BEGIN;
INSERT INTO article_lab_seq.t_rb2 (v) VALUES ('rolled');   -- id 1
ROLLBACK;
SELECT count(*) FROM article_lab_seq.t_rb2;                 -- 0
INSERT INTO article_lab_seq.t_rb2 (v) VALUES ('kept');      -- id 2
```

預設 cache 的表也一樣：`t_rb` 的 rb1 取得 id 1 後 ROLLBACK，列沒了（count=0），下一列 rb2 是 **id 2**（不是 1）。

**失敗語句**（CHECK 條件）：

```sql
=> CREATE TABLE article_lab_seq.t_fail2 (id IDENTITY(1,1,1), v varchar(5) CHECK (v <> 'bad'));
=> INSERT INTO article_lab_seq.t_fail2 (v) VALUES ('bad');
ERROR 7230:  Check constraint 'article_lab_seq.t_fail2.C_CHECK' (t_fail2.v <> 'bad') violation: 'v=bad'
=> INSERT INTO article_lab_seq.t_fail2 (v) VALUES ('good');
 id |  v
----+-----
  2 | good
```

失敗的語句拿走了 **id 1**。有趣的是**型別檢查比取號早**：另一張 `t_fail`（`varchar(5)`，cache 1）插入 `'0123456789'` 先回 `ERROR 8682: String of 10 octets is too long for type Varchar(5)`，之後插入 `'ok'` 拿到的是 **id 1**——號碼沒被消耗。也就是說「失敗必定吃號」不是絕對，取決於錯誤發生在 `nextval` 之前還是之後。

**未提交就結束的 session 也照樣佔段**：本次 4.3 的第一輪並行測試中，三個連線的 INSERT 沒有 commit（`vertica_python` 預設 autocommit=False），資料列全數消失，但 `t_conc` 的 `current_value` 已到 750,000；之後重跑的三個 session 第一個 id 就是 **750,001 / 1,000,001 / 1,250,001**。這對應官方文件列的「disconnect：cache 中未使用的值遺失」。

### 4.5 兩個 SQL 語意細節：同一 SELECT 與 ORDER BY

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

**同一個 SELECT 清單裡重複呼叫 `nextval`，拿到的是同一個值**（`s_dup` 是 `CACHE 1`，與 cache 無關）。要有「每列一個號」必須有資料列來源：

```sql
=> SELECT nextval('article_lab_seq.s_plain') AS n FROM article_lab_seq.t_rows;   -- t_rows 5 列；sequence 前一個 session 已取過 1
 n
---
 2
 3
 4
 5
 6
```

但加上 `ORDER BY` 就炸：

```sql
=> SELECT nextval('article_lab_seq.s_plain') AS n FROM article_lab_seq.t_rows ORDER BY 1;
ERROR 9015:  Sequence manipulation functions allowed only in outer SELECT list
```

`currval` 也值得知道：同一 session 沒呼叫過 `nextval` 就查，回 `ERROR 4700: Sequence ... has not been accessed in the session`；呼叫過之後 `currval` 回該 session 最後一次的值（實測 nextval 51 → currval 51）。

**CYCLE** 則是把缺口換成重號：

```sql
=> CREATE SEQUENCE article_lab_seq.s_cycle START 1 INCREMENT 1 MAXVALUE 3 CYCLE;
=> 連續 nextval 五次 → 1, 2, 3, 1, 2      -- allow_cycle = t
```

### 4.6 COPY：欄位對應、重跑與靜默 0 列

```sql
=> CREATE TABLE article_lab_seq.t_copy (id IDENTITY, v varchar(10));
=> COPY article_lab_seq.t_copy (v) FROM LOCAL '/tmp/opencode/seq_v.csv' DELIMITER ',';
 Rows Loaded: 5          -- id = 1..5
=> COPY article_lab_seq.t_copy (v) FROM LOCAL '/tmp/opencode/seq_v.csv' DELIMITER ',';
 Rows Loaded: 5          -- id = 6..10（同一個 session，延續同一區段）
=> SELECT count(*), count(DISTINCT v) FROM article_lab_seq.t_copy;
 count | count
-------+-------
    10 |     5
```

**重跑 COPY 不會「重號」，但會「重列」**：第二次拿到的是新 id（6–10），業務欄位 `v` 重複。接著換一個新 session 再 COPY 同一個檔，會拿到 **250,001–250,005**（此時總數 15、min 1、max 250,005、`current_value` 500,000）。

三個實測錯誤／陷阱：

```sql
-- (1) 想自己給 id
=> COPY article_lab_seq.t_copy (id, v) FROM LOCAL '/tmp/opencode/seq_data.csv' DELIMITER ',';
ERROR 2762:  COPY: Cannot load into IDENTITY column "id"

-- (2) 不寫欄位清單，檔案卻含 id 欄位
=> COPY article_lab_seq.t_copy FROM LOCAL '/tmp/opencode/seq_data.csv' DELIMITER ',';
 Rows Loaded: 0        -- 沒有任何錯誤訊息！
=> ... REJECTED DATA AS TABLE article_lab_seq.copy_rej;
 rejected_data | rejected_reason
---------------+-------------------
 1,a           | Too many columns found
 2,b           | Too many columns found

-- (3) 不寫欄位清單，檔案只有一欄 → 正常，id 自動產生（5 列 → 250,001..250,005）
```

`(2)` 最危險：批次檔含 id 欄位時 COPY 回傳成功、`Rows Loaded 0`，但沒有錯誤。**IDENTITY 表的來源檔只能放非 IDENTITY 欄位**，或在 COPY 明確列出欄位。

### 4.7 ALTER SEQUENCE：可以調，但要知道自己在調什麼

```sql
=> ALTER SEQUENCE article_lab_seq.s_nc2 RESTART;
ERROR 4856:  Syntax error at or near ";" at character 45        -- 少了 WITH
=> ALTER SEQUENCE article_lab_seq.s_nc2 RESTART WITH 50;        -- 之後 nextval = 50
=> ALTER SEQUENCE article_lab_seq.s_nc2 RESTART WITH 100;       -- 同一 session 立刻 nextval = 100
-- 新 session 第一次 nextval = 101
```

`CACHE` 與 `INCREMENT` 也可改（`s_cache100` 原本在 200 之後）：

```sql
=> ALTER SEQUENCE article_lab_seq.s_cache100 CACHE 10;
=> ALTER SEQUENCE article_lab_seq.s_cache100 INCREMENT BY 5;
=> SELECT nextval('article_lab_seq.s_cache100');   -- 205
=> SELECT nextval('article_lab_seq.s_cache100');   -- 210
-- catalog current_value 之後變 250（10 個 × 5 的區段）
```

IDENTITY 的底層 sequence 也能 `ALTER`（實測 `article_lab_seq2` 的 `t_id_seq`）：

```sql
-- 表 article_lab_seq2.t (id IDENTITY, v int)，先插一列（id=1）
=> ALTER SEQUENCE article_lab_seq2.t_id_seq CACHE 5;
ALTER SEQUENCE
=> SELECT sequence_name, session_cache_count, current_value FROM v_catalog.sequences WHERE sequence_schema='article_lab_seq2';
 sequence_name | session_cache_count | current_value
---------------+---------------------+---------------
 t_id_seq      |                   5 |        250000

-- 欄位層沒有 RESTART 語法：
=> ALTER TABLE article_lab_seq2.t ALTER COLUMN id RESTART WITH 1000;
ERROR 4856:  Syntax error at or near "RESTART" at character 48
=> DROP SEQUENCE article_lab_seq2.t_id_seq;
ROLLBACK 4698:  Sequence "t_id_seq" has been created by an IDENTITY/AUTO_INCREMENT column and cannot be dropped
```

改小 cache 對新 session 立即生效：把 `t_id_seq` 改成 `CACHE 5` 後，新 session 插入 7 列用了 250,011–250,017，跨了兩個 5 號區段（250,011–250,015、250,016–250,020）。前面 250,001–250,010 其實是同一個測試裡一條**沒有 commit** 的 7 列 INSERT 燒掉的：資料列因連線結束而回滾（`count(*)` 只剩 1），號碼卻沒有回來——這再次印證 4.4 的規則。

### 4.8 `NO CACHE` 的代價：慢 3,129 倍

同一批 2,000／10,000 列、只差 `CACHE` 的 INSERT SELECT：

| 列數 | 預設 cache 250,000 | `NO CACHE` | 倍數 |
|------|--------------------|------------|------|
| 2,000 | 136.552 ms | 3,207.435 ms | 約 23.5 倍 |
| 10,000 | 6.111 ms | 19,122.704 ms | 約 3,129 倍 |

（10,000 列那一輪，預設 cache 的 session 已在前一輪取得區段，不需再鎖 catalog；`NO CACHE` 每列都要向 catalog 取號。2,000 列那輪的預設 cache 第一次含區段申請，仍只要 136 ms。）

官方文件也警告：cache 設太小，節點會頻繁要求新區段，**取號時要鎖 catalog，其他 INSERT 會被擋**。`NO CACHE` 的數字就是這個成本的上限示範。

### 4.9 真的需要連續編號時

**做法 A：載入後用 `ROW_NUMBER()` 事後補號**

```sql
=> CREATE TABLE article_lab_seq.raw_events (ts timestamp, payload varchar(20));
=> INSERT ... 3 列：('2026-12-22 01:00:00','x'),('2026-12-22 01:00:01','y'),('2026-12-22 01:00:02','z')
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

**做法 B：跨表共用一個命名 sequence**（只保證唯一，仍會跳號）

```
ta 1,2,3 ； tb 4,5,6   （兩表共用 s_shared CACHE 10，同一 session）
```

其他常見選擇：時間戳（毫秒/微秒）加雜湊或 Snowflake 格式、或用 UUID；共同點是**序號不再由資料庫序列的實體值承諾連續**，而是在寫入完成後依排序另外產生欄位。

---

## 五、成本分析

**缺口大小**：每個新 session（單節點）最多讓 `current_value` 前進 `C`，實際只用了 `k` 個就留下 `C − k` 個缺口號碼。預設 `C=250,000`：

| 情境 | 實際寫入列數 | 號碼消耗（current_value） | 缺口 |
|------|--------------|----------------------------|------|
| 同一 session 插 3 列 | 3 | 250,000 | 249,997 |
| 第二個 session 插 1 列 | 1 | 500,000 | 249,999 |
| 三個 session 各插 1 列 | 3 | 750,000 | 749,997 |
| `IDENTITY(1,1,10)` 插 25 列後新 session 插 1 列 | 26 | 40 | 新 session 那位是 31，26–30 共 5 個 |

**價格與速度的取捨**：cache 越大，取號越快、缺口越大；越小，越常鎖 catalog。本次 10,000 列的量測是 `250,000` 比 `NO CACHE` 快約 3,129 倍；把 `IDENTITY` 的 cache 改成 5 後，新 session 一次只會保留 5 個號碼（本次新 session 插入 7 列跨了 250,011–250,015 與 250,016–250,020 兩段，最後在 `max(id)=250,017` 之後留下 3 個未用）。**沒有通用的最佳 cache**：批量載入（COPY/INSERT SELECT）適合大 cache，單列 OLTP 式寫入可以考慮小一點，代價是中樞取號次數變多。

**叢集上的乘數（依官方文件，未實測）**：每個 session 中每個節點各持有 C 個值，因此一個 3 節點叢集、10 個並行 session 的極端情境可能一次消耗 3 × 10 × 250,000 = 7,500,000 個號碼；`v_catalog.sequences.current_value` 會反映已配發區段，不是已使用列數。要估算「1 億列要多少號」時，別忘了把 session 數與節點數乘進去。

**解讀 `current_value` 的正確姿勢**：它是「已被配發的上界」，`max(id)` 是「實際用掉的上界」；兩者差距是保留區。要看有沒有缺口，請看 `max(id)` 與實際列數（以及業務鍵），不要拿 `current_value` 當「下一號」——它只是下一段新 session 的起點的前一號。

---

## 六、常見錯誤與反模式

| 現象 | 真正原因 | 處理 |
|------|----------|------|
| 換個連線重插，id 從 250,001 開始 | 預設 cache 250,000，每個 session 預約一段 | 正常設計；要小缺口就在 CREATE 時指定 cache（`IDENTITY(1,1,100)`／`CACHE n`） |
| `CREATE SEQUENCE ... NOCACHE` → ERROR 4856 | 正確關鍵字是 `NO CACHE` | 兩個字分開寫 |
| `ALTER SEQUENCE ... RESTART;` → ERROR 4856 | 少了 `WITH` | `RESTART WITH n` |
| `ERROR 2444: Cannot insert into or update IDENTITY/AUTO_INCREMENT column` | 不能寫入 IDENTITY 欄位 | 移除該欄位；需要指定值就改用 `DEFAULT nextval()` 的普通欄位 |
| `COPY ... (id,v)` → ERROR 2762 | COPY 不能載入 IDENTITY 欄 | 只列非 IDENTITY 欄位，檔案也不要含它 |
| COPY 回 `Rows Loaded 0` 卻沒有錯誤 | 檔案欄數比目標多（含 id），被逐列拒絕且預設不 abort | 用 `REJECTED DATA AS TABLE` 看 `Too many columns found`；修正檔案或欄位清單 |
| 同一 SELECT 兩個 `nextval` 同值 | optimizer 把重複呼叫合併 | 要一次取多號用資料列來源（`SELECT nextval(...) FROM ...`），不要擺兩個 |
| `SELECT nextval(...) FROM t ORDER BY ...` → ERROR 9015 | sequence 函式只能出現在外層 SELECT list | 先 `nextval` 到暫存或改寫查詢 |
| `currval` → ERROR 4700 | 本 session 還沒呼叫過 `nextval` | 先 `nextval` 再 `currval` |
| 以為 `current_value` = `max(id)` | `current_value` 是已配發區段上界 | 比對 `max(id)`、`count(*)`；缺口是預約制的正常現象 |
| 用 sequence 當發票號／連續單號 | 只保證唯一、不保證連續 | 改用 `ROW_NUMBER()` 事後補號、時間戳+雜湊或 UUID |
| `DROP SEQUENCE` IDENTITY 的 sequence → ROLLBACK 4698 | 由 IDENTITY 欄位建立，不能單獨刪 | 要拿掉請改表結構；不要嘗試刪底層 sequence |
| 以為 cache 只是「快取」，可以隨時清掉重算 | cache 是**已配發**的號碼 | 想重置只能 `RESTART WITH`（會與既有值重號，需窗口） |

---

## 七、風險與建議

**現在就能做（唯讀／低風險）**

* 查 `v_catalog.sequences`：`session_cache_count`、`current_value`、`identity_table_name`、`allow_cycle`，先知道哪些表是預設 250,000。
* 用 `max(id)`、`count(*)`、`count(DISTINCT business_key)` 對帳；不要用 `current_value` 判缺號。
* 應用層把「號碼」與「業務鍵」分開：需要連續的單據編號自己用 `ROW_NUMBER()` 或應用端序號產生器。
* 巡檢：`SELECT sequence_schema, sequence_name, identity_table_name, session_cache_count, current_value FROM v_catalog.sequences ORDER BY current_value DESC LIMIT 10;`（本機起始 53 筆，最高者 `short_url_log` 6,000,000）。

**需要變更（要窗口／要核准）**

* 新建表時就選 cache：批量載入用預設較快；高頻單列寫入可考慮 `IDENTITY(1,1,1000)` 之類的較小值，但先量測。
* `ALTER SEQUENCE ... CACHE / INCREMENT BY`：改的是之後新 session 的配發，對已配發區段不會回收；改前確認沒有依賴「連續」的程式。
* `ALTER SEQUENCE ... RESTART WITH`：只影響後續取號，**已被使用的號碼可能重複**；務必在窗口執行並確認下游沒有唯一鍵衝突。
* `CYCLE`：只在有界代碼（如 loop 用的 1–N）使用，並接受重號；不要用在主鍵。
* 叢集：`ClusterSequenceCacheMode = 1` 是官方建議預設（改 0 會讓各節點同時搶 catalog 鎖）；本機無法驗證多節點行為，擴容前先確認各節點的配發量與 session 數。

---

## 八、參考資料

* [CREATE SEQUENCE（Vertica 25.4）](https://docs.vertica.com/25.4.x/en/sql-reference/statements/create-statements/create-sequence/)
* [ALTER SEQUENCE（Vertica 25.4）](https://docs.vertica.com/25.4.x/en/sql-reference/statements/alter-statements/alter-sequence/)
* [IDENTITY sequences（Vertica 25.4）](https://docs.vertica.com/25.4.x/en/admin/working-with-native-tables/sequences/identity-sequences/)
* [Named sequences（Vertica 25.4）](https://docs.vertica.com/25.4.x/en/admin/working-with-native-tables/sequences/named-sequences/)
* [Sequence caching（Vertica 25.4）](https://docs.vertica.com/25.4.x/en/admin/working-with-native-tables/sequences/sequence-caching/)
* [Sequence types compared（Vertica 25.4）](https://docs.vertica.com/25.4.x/en/admin/working-with-native-tables/sequences/sequence-types-compared/)
* [NEXTVAL（Vertica 25.4）](https://docs.vertica.com/25.4.x/en/sql-reference/functions/data-type-specific-functions/sequence-functions/nextval/)
* [Column-constraint：IDENTITY 參數（Vertica 25.4）](https://docs.vertica.com/25.4.x/en/sql-reference/statements/create-statements/create-table/column-constraint/)
