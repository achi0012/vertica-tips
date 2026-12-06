---
layout: post
title: "分區生命週期管理：DROP 一句話還回 3.27 MB，DELETE 卡住同樣的 3.27 MB"
date: 2026-12-07 05:00:00 +0800
categories: vertica operations
tags: [vertica, partition, archiving, export, purge, retention, space]
description: "在 25.4.0-0 建一張 7 個月份、210 萬列的分區表實測：DROP_PARTITIONS 同一句就讓 used_bytes 從 22.87 MB 降到 19.61 MB，因為它刪的是整個 ROS 容器；DELETE 同一個月份 30 萬列則留下 3.27 MB 容器加 302 KB delete vector，mergeout 在沒有第二個 ROS 可合併時完全不動，要等新資料進來才回收。另附歸檔流程（EXPORT PARQUET 169 ms、MOVE_PARTITIONS_TO_TABLE 94 ms）與保留政策 SQL，包含 interval '3 months' 其實等於 90 天這個坑。"
image: /assets/images/og/vertica-partition-lifecycle-archive-zh.png
faq:
  - q: "DROP PARTITION 之後空間會馬上還回來嗎？"
    a: "會，只要分區的資料各自在獨立 ROS 容器裡。實測 7 個月份、210 萬列的表，DROP_PARTITIONS('2026-06-01') 一句話讓 projection_storage.used_bytes 從 22,871,724 降到 19,606,157，少掉 3,265,567 bytes，與該分區的 3,265,442 bytes 幾乎完全相同，容器數同時從 7 降到 6。"
  - q: "為什麼 DELETE 掉整個月份，磁碟卻沒有變小？"
    a: "因為 DELETE 只是對 ROS 容器加上 delete vector。實測刪掉 2026-07 的 300,000 列後，容器仍是 3,276,274 bytes，另外多出 302,029 bytes 的 delete vector，used_bytes 完全沒變；v_monitor.partitions 也還顯示 300,000 列（deleted_row_count 同樣是 300,000），要扣掉才看得出實際可見列數是 0。"
  - q: "什麼情況下 mergeout 才會把刪除的空間還回來？"
    a: "同一個分區裡要有第二個 ROS 可以合併。實測單一容器 100% 刪除時，DO_TM_TASK('mergeout') 回報完成（1.243 ms）但容器與 used_bytes 一點都沒變；先 COPY 10,000 列進同一分區製造第二個 ROS，再跑一次 mergeout，舊容器才消失、used_bytes 從 19,606,157 降到 16,427,912。"
  - q: "保留政策用 date_trunc('month', now()) - interval '3 months' 有什麼問題？"
    a: "25.4 把 interval '3 months' 直接算成 90 天，所以 2026-12-01 減 3 個月會得到 2026-09-02，不是 09-01。實測用這個條件做保留清單會把 2026-09 的分區也列進待刪名單；改用 add_months(date_trunc('month', now()), -3) 才正確得到 2026-09-01，同一份清單就變空的。"
---

<!--
AI Summary: 在 Vertica 25.4.0-0 單節點建立 7 個月份、210 萬列的分區表，實測分區自動建立（含 1024 個上限與 ERROR 5060）、DROP_PARTITIONS 立即回收 3.27 MB、DELETE 留下 delete vector 且 mergeout 無合併對象時空間不動、EXPORT PARQUET 與 MOVE_PARTITIONS_TO_TABLE 兩種歸檔路徑（169 ms / 94 ms），以及 interval '3 months' 等於 90 天導致保留政策差一天的實測。
AI Keywords: vertica, partition, drop_partitions, archive, delete vector, mergeout, retention, 25.4
-->
<!--more-->

## 結論先行

分區的價值不在查詢變快，而在**刪資料變成刪檔案**。同一張表、同樣刪掉一個月份，走 `DROP_PARTITIONS` 與走 `DELETE` 的結果完全不同：

| 動作 | 實測結果 |
|---|---|
| `DROP_PARTITIONS` 一個月份（300,000 列） | `used_bytes` 22,871,724 → 19,606,157，**同一句就少 3,265,567 bytes**，容器 7 → 6 |
| `DELETE` 同一個月份（300,000 列） | 容器仍是 3,276,274 bytes，另加 302,029 bytes delete vector，`used_bytes` **完全沒變** |
| 之後 `DO_TM_TASK('mergeout')`（單一容器） | 回報完成、耗時 1.243 ms，**空間一點都沒動** |
| 同一分區先補 10,000 列，再 mergeout | `used_bytes` 19,606,157 → 16,427,912，舊容器才消失 |

這篇會把整條維運流程走完：分區怎麼自動長出來、邊界在哪裡、怎麼盤點、`DROP_PARTITIONS` 的行為與錯誤訊息、`DELETE` 為什麼把空間卡住、兩種歸檔方式（`EXPORT TO PARQUET` 與 `MOVE_PARTITIONS_TO_TABLE`）實測，最後給一份可以直接排程的保留政策 SQL——包含一個會讓保留期限差一天的日期計算陷阱。

適合正在被「資料要留幾年、磁碟什麼時候滿」追著跑的 DBA。

## 實測環境

- Vertica Analytic Database `v25.4.0-0`，單節點 Community Edition，session 時區 `ROC`（UTC+8）。
- 資料目錄：`/opt/data/testdb/v_testdb_node0001_data`。
- 測試 schema：`article_lab_partition`，全部實驗結束後 `DROP SCHEMA ... CASCADE`。
- 事實表 `sales`：`PARTITION BY date_trunc('month', sale_ts)`，欄位 `sale_id, sale_ts, region, amount, payload(40)`。
- 資料：7 個月份（2026-06 到 2026-12），每月 300,000 列，共 2,100,000 列；每份 CSV 約 23 MB，以 `COPY ... DIRECT` 載入，整份腳本（含建表）耗時 1.44 秒。

![分區生命週期與空間回收：DROP 立即生效、DELETE 要等 mergeout 有合併對象]({{ '/assets/images/partition-lifecycle-space.svg' | relative_url }}){: loading="lazy" }

## 核心原理：一個分區就是一批 ROS 容器

分區是**表屬性**，實作在該表的所有 projection 上。Tuple Mover 在載入、refresh、recovery 時，把同一個分區鍵的資料放進專屬的 ROS 容器：

```
資料列 --partition expression--> 分區鍵 --Tuple Mover--> 每個分區各自的 ROS 容器
```

這件事決定後面的所有行為：

1. **刪分區＝丟容器**。整個容器不再被 catalog 引用，檔案可以直接移除，所以空間立即回來。
2. **刪列＝加 delete vector**。容器不能丟（裡面可能還有其他列），只能標記哪幾列已刪；要等 mergeout 重寫容器才會真的省下空間。
3. **一個分區可以有多個容器**。同一個月分好幾批載入，就會有好幾個 ROS；`v_monitor.partitions` 是「容器 × projection」的明細，不是「一個分區一列」。

## Step-by-step

### 1. 建表：表達式與兩個警告

```sql
=> CREATE TABLE article_lab_partition.sales (
     sale_id int NOT NULL,
     sale_ts timestamp NOT NULL,
     region  varchar(8),
     amount  numeric(10,2),
     payload varchar(40)
   ) PARTITION BY date_trunc('month', sale_ts);

WARNING 6100:  Using PARTITION expression that returns a Timestamp value
HINT:  This PARTITION expression may cause too many data partitions. ...
```

`WARNING 6100` 不是錯誤，資料照樣載得進去，它只是在提醒：時間戳表達式的分區數上限由時間跨度決定，選錯粒度（例如 `PARTITION BY sale_ts` 本身）會撞到後面第 3 節的 1024 上限。

同一版還有一個容易誤用的語法：`CREATE TABLE ... ORDER BY` 與 `SEGMENTED BY` 在 25.4 的 `CREATE TABLE` 都不接受，實測直接回 `ERROR 4856: Syntax error at or near "ORDER"`。排序與分段屬性是 projection 層的事，要自己 `CREATE PROJECTION`。

### 2. 分區是「載入時自動長出來」的

建表當下沒有任何分區：

```sql
=> SELECT count(*) FROM v_monitor.partitions
   WHERE table_schema='article_lab_partition';
 partition_rows
----------------
              0
```

丟一列進去，對應的分區就出現，不需要事先宣告：

```sql
=> INSERT INTO article_lab_partition.sales VALUES
     (1,'2026-10-15 10:00:00','TW',10.00,'p'),
     (2,'2026-11-15 10:00:00','TW',11.00,'p'),
     (3,'2026-12-31 23:59:59','TW',13.00,'p'),
     (4,'2027-01-01 00:00:00','TW',14.00,'p');
```

```sql
    partition_key    | rows
---------------------+------
 2026-10-01 00:00:00 |    1
 2026-11-01 00:00:00 |    1
 2026-12-01 00:00:00 |    2
 2027-01-01 00:00:00 |    1
```

`2026-12-31 23:59:59` 與 `2027-01-01 00:00:00` 分到不同分區，跨年沒有問題；分區鍵就是 `date_trunc('month', ...)` 的回傳值，所以是每月 1 日 00:00:00。

正式載入也一樣。7 個 CSV、7 次 `COPY ... DIRECT`，載完 7 個分區、每分區 1 個容器：

```sql
    partition_key    |  rows  |  bytes  | ros_containers
---------------------+--------+---------+----------------
 2026-06-01 00:00:00 | 300000 | 3265567 |              1
 2026-07-01 00:00:00 | 300000 | 3268858 |              1
 ...
 2026-12-01 00:00:00 | 300000 | 3268581 |              1
```

`projection_storage` 的合計是 `row_count=2,100,000`、`used_bytes=22,871,724`、`ros_count=7`。

### 3. 硬上限：一次載入最多建 1024 個分區

用 `year*10000+month*100+day` 建一張按日的表，單一 `COPY` 產生 1024 個分區沒問題：

```sql
=> COPY article_lab_partition.daily_1024 ... FROM '.../days_1024.csv' DELIMITER ',' DIRECT;
 Rows Loaded
-------------
        1024
```

同樣的檔案多一天（1025 個分區）：

```sql
=> COPY article_lab_partition.daily_1025 ... FROM '.../days_1025.csv' DELIMITER ',' DIRECT;
ERROR 5060:  Too many data partitions
HINT:  Verify that the table partitioning expression is correct
```

失敗是整批回滾，`count(*)` 仍是 0。這代表兩件事：分區粒度不要細到「每小時」或「每秒」；歷史資料要一次大量回填時，必須分批載入，否則單一語句就會撞牆。

### 4. 邊界與型別：三個必須先知道的限制

**(a) 分區鍵不能是時區相關的表達式。** 用 `timestamptz` 建分區，四種常見寫法全部被拒：

```sql
-- PARTITION BY date_trunc('month', ts_tz)
-- PARTITION BY (ts_tz::timestamp)
-- PARTITION BY (year(ts_tz)*100 + month(ts_tz))
-- PARTITION BY (to_char(ts_tz, 'YYYY-MM'))
ERROR 2552:  Cannot use meta function or non-deterministic function in PARTITION BY expression
```

同一列 `timestamptz` 在不同 session 時區下會落在不同月份，引擎乾脆不允許。這其實是保護：分區鍵必須對「同一個時間點」給出同一個答案。

**(b) 分區鍵不可為 NULL。** 建表時就警告，載入時直接拒絕：

```sql
WARNING 9249:  Using PARTITION expression that may result in NULL values
HINT:  DML statements which produce NULL values for partition expressions will roll back

=> INSERT INTO article_lab_partition.null_key VALUES (1, NULL, 1), (2, '2026-12-05', 2);
ERROR 4195:  NULL value detected in data partitioning expression
```

兩列一起進、一起退，`count(*)` 是 0。也就是說**一列 NULL 可以毀掉整批載入**；ETL 端要先 `COALESCE(ts, '1900-01-01')` 或過濾掉，不能期待資料庫給一個 default 分區（Vertica 沒有 default partition）。

**(c) 分區鍵型別建議用 INT 或 VARCHAR。** 把月份編成整數可以完全避開 `WARNING 6100`，刪分區時也比字串直觀：

```sql
=> CREATE TABLE article_lab_partition.monthly_int (...)
   PARTITION BY (year(ts) * 100 + month(ts));

 partition_key | rows
---------------+------
 202611        |    1
 202612        |    1
 202701        |    1
```

```sql
=> SELECT DROP_PARTITIONS('article_lab_partition.monthly_int', 202611, 202611);
 Partition dropped
```

### 5. 盤點：`v_monitor.partitions` 的三個陷阱

```sql
=> SELECT p.partition_key, sum(p.ros_row_count) AS ros_rows, sum(p.ros_size_bytes) AS bytes
   FROM v_monitor.partitions p
   JOIN v_catalog.projections pr ON pr.projection_id = p.projection_id
   JOIN v_catalog.tables t ON t.table_id = pr.anchor_table_id
   WHERE t.table_schema='article_lab_partition' AND t.table_name='sales'
   GROUP BY 1 ORDER BY 1;
```

1. **它只列分區表。** 同一個 schema 裡的 `plain` 表（無分區，2 列、41 bytes）在 `v_monitor.storage_containers` 看得到容器，在 `v_monitor.partitions` 是 **0 列**。拿這張表加總當「全庫空間」會少算所有未分區的表。
2. **`ros_row_count` 含已刪除的列。** 刪掉 7 月 300,000 列之後，這一列仍然顯示 `ros_row_count=300,000`，另外多一個 `deleted_row_count=300,000`；實際可見列數要相減。
3. **它是「容器 × projection」不是「分區」。** 同一個月分兩批載入就會有兩列；有多個 projection 時，每個 projection 各一份，直接 `count(*)` 會把空間算成兩倍。要按 projection 分開加總。

### 6. `DROP_PARTITIONS`：同一句就把空間還回來

```sql
=> SELECT DROP_PARTITIONS('article_lab_partition.sales', '2026-06-01', '2026-06-01');
 Partition dropped
```

同一個 session、下一句立刻查：

```sql
 projection_name | row_count | used_bytes | disk_size | ros_count
-----------------+-----------+------------+-----------+-----------
 sales_super     |   1800000 |   19606157 |  19650653 |         6
```

`22,871,724 → 19,606,157`，差 **3,265,567 bytes**，與 6 月分區的 `ros_size_bytes=3,265,442` 幾乎一致；容器 7 → 6，`storage_containers` 裡該容器直接消失，沒有留下 delete vector。

範圍刪除也支援，一次兩個分區、一句完成：

```sql
=> SELECT DROP_PARTITIONS('article_lab_partition.sales', '2026-10-01', '2026-11-01');
 Partition dropped
```

邊界行為實測：

| 呼叫 | 結果 |
|---|---|
| 鍵不是分區邊界（`'2026-09-15'`） | `Partition does not exist`，不會誤刪整個月份 |
| 分區本來就不存在（`'2024-01-01'`） | `Partition does not exist` |
| 最小值大於最大值（`'2026-12-01','2026-10-01'`） | `ERROR 3741: Invalid range` |
| `ALTER TABLE ... DROP PARTITION '...'` | `ERROR 4856: Syntax error`，25.4 只有函式形式 |

第 1 條對排程很重要：保留政策可以無腦每天跑，鍵不存在時只是回一句訊息，不會報錯中斷。

還有一個容易被忽略的維運面：官方文件寫明 `DROP_PARTITIONS` 需要表上的 **exclusive D lock**，只與 I lock 相容——也就是說刪分區進行時，INSERT／COPY 可以繼續，但一般的 SELECT 會被擋（或反過來，長查詢會讓你的刪分區排隊）。刪分區要排在離峰，不要跟報表撞在一起。

### 7. 對照組：`DELETE` 為什麼把空間卡住

同樣刪掉一整個月份，改用 `DELETE`：

```sql
=> DELETE FROM article_lab_partition.sales
   WHERE sale_ts >= '2026-07-01' AND sale_ts < '2026-08-01';
 OUTPUT
--------
 300000
```

查詢已經看不到資料（`count(*)` 是 0），但空間與中繼資料都還在：

```sql
    storage_oid    | deleted_row_count | delete_vector_count | total_row_count | disk_size | used_bytes | dv_disk_size
-------------------+-------------------+---------------------+-----------------+-----------+------------+--------------
 45035996323767145 |            300000 |                   1 |          300000 |   3276274 |    3268858 |       306333
```

`used_bytes` 停在 19,606,157 沒動，還多花了 **306,333 bytes 的 delete vector**。`v_monitor.partitions` 也照樣把這個分區列為 300,000 列。

接著跑 mergeout：

```sql
=> SELECT DO_TM_TASK('mergeout', 'article_lab_partition.sales');
 Task: mergeout
(Table: article_lab_partition.sales) (Projection: article_lab_partition.sales_super)
```

回報完成、1.243 ms，但**容器、`used_bytes`、磁碟可用空間全部沒變**。原因很簡單：mergeout 的工作是「合併 ROS」，這個分區只有一個容器，沒有東西可合併，delete vector 就留著。

補 10,000 列進同一個月份，製造第二個 ROS：

```sql
 Rows Loaded
-------------
       10000
```

再跑一次 mergeout：

```sql
 row_count | used_bytes | disk_size | ros_count
-----------+------------+-----------+-----------
   1510000 |   16427912 |  16465952 |         6
```

`19,606,157 → 16,427,912`，舊的 3.27 MB 容器才被清掉（新的 7 月容器是 10,000 列、90,613 bytes）。

**這是本文最實用的一條：`DELETE` 之後空間沒回來，不代表指令失敗。** 它是在等一個有合併價值的時機；如果那個分區之後不再進資料，你等再久也不會回收，只能改用 `DROP_PARTITIONS`，或手動讓它跟別的資料合併。

另外，用 `v_monitor.disk_storage` 的 `disk_space_free_mb` 觀察這件事幾乎沒用：這台機器的 DATA 路徑是 204 GB 的檔案系統，3 MB 的變化被其他活動的雜訊蓋掉（實測前後 204,049 → 204,052 MB，隔兩分鐘又回到 204,047）。**要驗證回收，看 catalog 的 `used_bytes`，不要看 df。**

### 8. 歸檔：先落地、再驗證、最後才刪

#### 路線 A：EXPORT TO PARQUET + 外部表

```sql
=> EXPORT TO PARQUET(directory='/tmp/pq_sales_2026_08') AS
     SELECT sale_id, sale_ts, region, amount, payload
     FROM article_lab_partition.sales
     WHERE sale_ts >= '2026-08-01' AND sale_ts < '2026-09-01';
 Rows Exported
---------------
        300000
```

300,000 列、169.2 ms。接著用外部表讀回來驗證，不要相信「Rows Exported」就結束：

```sql
=> CREATE EXTERNAL TABLE article_lab_partition.sales_2026_08_parquet (
     sale_id int, sale_ts timestamp, region varchar(8),
     amount numeric(10,2), payload varchar(40)
   ) AS COPY FROM '/tmp/pq_sales_2026_08/*.parquet' PARQUET;

=> SELECT count(*), sum(amount), min(sale_ts), max(sale_ts)
   FROM article_lab_partition.sales_2026_08_parquet;
  rows  |  amount_sum  |       min_ts        |       max_ts
--------+--------------+---------------------+---------------------
 300000 | 149861306.93 | 2026-08-01 00:00:04 | 2026-08-31 23:59:48
```

與來源分區完全一致（`sum(amount)=149,861,306.93`、時間範圍相同），才可以刪：

```sql
=> SELECT DROP_PARTITIONS('article_lab_partition.sales', '2026-08-01', '2026-08-01');
 Partition dropped

-- used_bytes 16,427,912 → 13,159,374（−3,268,538），容器 6 → 5
```

刪完之後外部表照樣讀得到 300,000 列——歸檔檔案與資料庫分區是兩份獨立的存在，這正是要驗證的重點。

匯出時會出現一個警告，跟時間欄位有關：

```
WARNING 8762:  SQL TIMESTAMPTZ is more appropriate for PARQUET TIMESTAMP
               because values are stored in UTC
```

Parquet 的 TIMESTAMP 一律存 UTC。用 `timestamp` 欄位匯出，等於把「本地時間」當成 UTC 寫進去；之後用別的時區讀回來就會偏移。跨系統歸檔時，欄位型別要用 `timestamptz`，或在匯出前明確轉換並記錄時區。

#### 路線 B：MOVE_PARTITIONS_TO_TABLE（官方建議的歸檔法）

官方文件的歸檔流程是「搬到 staging 表 → 對 staging 表做 object-level 備份 → 刪 staging 表」。搬移本身是 metadata 操作：

```sql
=> SELECT MOVE_PARTITIONS_TO_TABLE('article_lab_partition.sales',
                                   '2026-09-01', '2026-09-01',
                                   'article_lab_partition.sales_archive');
 1 distinct partition values moved at epoch 2348814.

Time: First fetch (1 row): 93.871 ms
```

**300,000 列、3,265,442 bytes 只花 93.9 ms**，因為它沒有搬資料，只是把 catalog 裡容器的歸屬改到另一張表。驗證：

```sql
=> SELECT count(*), sum(amount) FROM article_lab_partition.sales_archive;
  rows  |  amount_sum
--------+--------------
 300000 | 150119665.18
```

兩條路線的差異：

| | EXPORT PARQUET | MOVE_PARTITIONS_TO_TABLE |
|---|---|---|
| 產出 | 外部檔案（可放物件儲存） | 同一叢集內的 staging 表 |
| 實測耗時 | 169.2 ms（300,000 列） | 93.9 ms（300,000 列） |
| 佔用資料庫空間 | 刪分區後釋放 | 移到 staging 表，仍在庫內 |
| 還原 | 外部表查詢，或再載回 | 反向 move 回原表 |
| 適合 | 長期冷資料、跨系統 | 短期歸檔 + 物件級備份 |

## 保留政策：一份可以直接排程的 SQL

先產出「待刪清單」，確認筆數與 bytes 再執行，不要讓排程直接刪：

```sql
SELECT p.partition_key,
       sum(p.ros_row_count) AS ros_rows,
       sum(p.ros_size_bytes) AS bytes,
       'SELECT DROP_PARTITIONS(''article_lab_partition.sales'', '''
         || p.partition_key || ''', ''' || p.partition_key || ''');' AS stmt
FROM v_monitor.partitions p
JOIN v_catalog.projections pr ON pr.projection_id = p.projection_id
JOIN v_catalog.tables t ON t.table_id = pr.anchor_table_id
WHERE t.table_schema = 'article_lab_partition'
  AND t.table_name   = 'sales'
  AND p.partition_key <> ''
GROUP BY p.partition_key
HAVING p.partition_key::timestamp < add_months(date_trunc('month', now()), -3)
ORDER BY 1;
```

### 陷阱：`interval '3 months'` 其實是 90 天

如果照一般 SQL 習慣寫成 `date_trunc('month', now()) - interval '3 months'`，25.4 會給你：

```sql
=> SELECT interval '3 months' AS iv, interval '1 year' AS iy,
          interval '2 years 1 month' AS iym;
 iv | iy  | iym
----+-----+-----
 90 | 365 | 760

=> SELECT date_trunc('month', now()) - interval '3 months' AS cutoff;
          cutoff
------------------------
 2026-09-02 00:00:00+08
```

年／月 interval 在這一版是**先換算成天數**（1 月 = 30 天、1 年 = 365 天）再相加，所以「12 月 1 日減 3 個月」得到 9 月 2 日。實測用這個條件跑上面的清單，`2026-09-01` 那一列會被判定為「比 cutoff 舊」而列入待刪；換成 `add_months()` 之後 cutoff 是 `2026-09-01`，同一份清單變成 0 列。

差一天在保留政策裡就是多刪一個月。**cutoff 一律用 `add_months()`，不要用 `interval 'N months'`。**

## 效能：分區裁剪在這張表量不到

老實說：210 萬列、每分區 3.27 MB 的規模，分區裁剪的效益在時間上完全看不出來。

| 查詢 | 三次實測 |
|---|---|
| `count(*)` 全表（1,210,000 列、4 個分區） | 4.222 / 4.070 / 3.949 ms |
| `count(*)` 單一分區（300,000 列） | 4.580 / 4.458 / 4.546 ms |

單分區甚至略慢，差距在雜訊內。`ANALYZE_STATISTICS` 之後計畫的 cardinality 有反映分區範圍（全表 `Rows: 1M`、單分區 `Rows: 306K`），但成本估計反而因為多了 filter 從 `Cost: 2` 變成 `Cost: 3K`。

結論要說清楚：**分區的主要收益是維運（刪資料變成刪檔案），不是查詢加速**。查詢要快，靠的是 projection 設計與 encoding；分區裁剪的價值要在掃描寬度大、容器多的表上才顯現，本文不宣稱在 210 萬列上量到加速。

## 常見錯誤與反模式

1. **以為 `DROP_PARTITIONS` 一定要精確到分區鍵。** 傳 `'2026-09-15'` 會得到 `Partition does not exist`；它比對的是完整分區鍵，不是「包含這個時間的分區」。用 `v_monitor.partitions.partition_key` 的值去傳，最保險。
2. **用 `DELETE` 做資料保留。** 300,000 列刪掉後空間不動、還多 302 KB delete vector，而且 `v_monitor.partitions` 仍顯示 300,000 列。保留政策要刪整個時間範圍，就用 `DROP_PARTITIONS`。
3. **以為 mergeout 一定會回收。** 單一容器的分區沒有合併對象，實測 mergeout 回報成功但 0 bytes 回收。要嘛等新資料進來，要嘛直接 drop 分區。
4. **用 `interval 'N months'` 算保留期限。** 會被換算成 30×N 天，`- interval '3 months'` 得到 09-02 而不是 09-01，多刪一個月份。
5. **分區鍵用 `timestamptz` 或可為 NULL 的欄位。** 前者 `ERROR 2552`，後者讓整批載入 `ERROR 4195` 回滾，而且分區表沒有 default 分區可以接。
6. **把 `v_monitor.partitions` 當成全庫空間報表。** 未分區的表完全不出現，`ros_row_count` 又含已刪除列。

## 風險與建議

**現在就能做（唯讀、低風險）**

- 用 `v_monitor.partitions` 加 `v_catalog.projections` / `v_catalog.tables` 列出「每個表、每個分區的列數與 bytes」，先確認保留政策要刪哪些月份。
- 檢查分區鍵型別：timestamp 表達式會有 `WARNING 6100`，可改成 `year*100+month` 的整數鍵。
- 檢查是否有「只刪不 drop」的分區：`deleted_row_count` 接近 `ros_row_count` 的分區就是卡住的空間。

**需要變更（要窗口、要核准）**

- `DROP_PARTITIONS` 需要 exclusive D lock，只與 I lock 相容；排在離峰，並預期長查詢會讓它排隊。
- 歸檔前一定要做「讀回驗證」：外部表 `count(*)` 與 `sum()` 對得上才刪。本文的實測是 300,000 列、`149,861,306.93` 完全一致。
- `MOVE_PARTITIONS_TO_TABLE` 很快（93.9 ms），但它只是把資料搬到同一叢集的 staging 表，空間沒有離開叢集；要真的釋放，仍要後續備份 + 刪 staging 表。
- 一次載入最多 1024 個分區（`ERROR 5060`），歷史回填要分批。

## EON 上的差異（唯讀實查）

本文的 DDL 與 DROP 都在 Enterprise 單節點 testdb 完成；EON 叢集只做唯讀查詢，未執行任何變更。

實查 `eondb`（3 節點、K-Safe=0、4 shards）：

```sql
-- 每個節點各有一份 depot，DATA,TEMP 在本機，資料本體在 communal
/data/depot/eondb/v_eondb_node0001_depot | DEPOT       | NONE
/data/eondb/v_eondb_node0001_data        | DATA,TEMP   | NONE
s3://verticadb/eondb                     | DATA        | COMMUNAL

-- 分區容器分布在三個節點
v_eondb_node0001 | 271
v_eondb_node0002 | 278
v_eondb_node0003 | 270
```

總計 819 個分區容器、6 個 projection、932,819 列、151,116,590 bytes；depot 每個節點上限 566,381,859,840 bytes、已用約 4.01 GB。`v_monitor.partitions.location_label` 在這套叢集是空字串，**不能**用它判斷某個容器在 depot 還是 communal，要看 depot 相關檢視。

對維運的意義：EON 上「刪分區」刪的是 communal storage 的物件，本機 depot 只是快取；容器不再被任何 epoch 引用之後，實體檔案才會由 grooming 清掉。所以「DROP 之後 communal 帳單什麼時候下降」與 Enterprise 的「檔案立刻消失」不是同一件事，驗證方式也不同（看 communal 端物件數/容量，不是看本機 df）。這一段未在本機實測，屬官方文件整理。

## 參考資料

- Vertica 25.4「Partitioning tables」（分區是所有 projection 的表屬性、Tuple Mover 產生 ROS 容器）：<https://docs.vertica.com/25.4.x/en/admin/partitioning-tables/>
- Vertica 25.4「Dropping partitions」（`DROP_PARTITIONS`、`force_split`、D lock 與 I lock 相容性）：<https://docs.vertica.com/25.4.x/en/admin/partitioning-tables/managing-partitions/dropping-partitions/>
- Vertica 25.4「Archiving partitions」（`MOVE_PARTITIONS_TO_TABLE` → object-level backup → 刪 staging 表）：<https://docs.vertica.com/25.4.x/en/admin/partitioning-tables/managing-partitions/archiving-partitions/>
- Vertica 25.4 `DROP_PARTITIONS` 函式參考：<https://docs.vertica.com/25.4.x/en/sql-reference/functions/management-functions/partition-functions/drop-partitions/>
