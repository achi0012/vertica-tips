---
layout: post
title: "磁碟剩 22% 的處置順序：PURGE 8.8 毫秒還回 881 KB，mergeout 等了 5 分鐘沒動"
date: 2026-12-12 05:00:00 +0800
categories: vertica operations
tags: [vertica, disk, ros-pushback, space, purge, mergeout, operations]
description: "在 25.4.0-0 單節點、剩 203,516 MB（22%）的環境實測處置順序：DELETE 掉一整個月 99,693 列後 used_bytes 完全不動、只多出 100,402 bytes 的 delete vector；PURGE_TABLE 花 8.8 ms 就把整個容器拿掉、還回 881,942 bytes、容器 4→3；但同一個 PURGE 對只刪 33% 的容器 1.3 ms 就回傳、5 分鐘後 delete vector 還在。另外實測 3.7 秒灌 1,150 個單列 INSERT 建出 1,150 個 ROS 容器，一分鐘內被 mergeout 併回 3 個，本機重現不出 ContainersPerProjectionLimit=1024 的 pushback 錯誤。"
image: /assets/images/og/vertica-disk-pressure-ros-pushback-zh.png
faq:
  - q: "DELETE 掉一整個月份，為什麼磁碟空間完全沒變？"
    a: "因為 DELETE 只寫 delete vector，不動 ROS 容器。實測刪掉 2026-09 的 99,693 列（表內可見列數 400,000→300,307），projection_storage 仍是 ros_count=4、used_bytes=3,538,229，完全沒變，只多出 1 個 delete vector、99,693 列、100,402 bytes，約該容器 881,942 bytes 的 11.4%。"
  - q: "PURGE_TABLE 對整月刪掉的資料要跑多久？"
    a: "8.8 ms。實測容器被 100% 刪除時，PURGE_TABLE('article_lab_diskpressure.events') 直接讓 ros_count 由 4 降到 3、used_bytes 由 3,538,229 降到 2,656,287（少 881,942 bytes，正好是該容器大小）、delete vector 歸零，沒有重寫資料。"
  - q: "為什麼 PURGE 對只刪一部分的容器沒有用？"
    a: "因為 PURGE 只能直接丟掉「全部列都已被刪除」的容器。實測在 2026-11 分區刪掉 33,231 列（delete vector 33,500 bytes，佔容器 3.8%）後跑 PURGE_TABLE，1.3 ms 就回傳、bytes 一點沒少；再下 DO_TM_TASK('mergeout') 也是 1.2 ms 回傳，90 秒與 5 分鐘後 delete vector 仍存在。部分刪除要靠 mergeout 重寫容器，而 mergeout 有自己的排程節奏（本機 MergeOutInterval=300 秒）。"
  - q: "怎麼判斷叢集離 ROS pushback 還有多遠？"
    a: "看 v_monitor.projection_storage.ros_count 對上 ContainersPerProjectionLimit（本機 1024）。實測全庫 1,480 個容器、75.47 GB，容器數最多的是 ADA.LOWIDOC_V6_super 的 267 個，等於門檻的 26.1%；1,480 個容器平均 48.6 MB。容器數與「單位時間新增容器數」要一起看，因為 mergeout 併得掉就不會 pushback。"
---
<!--
AI Summary: 在 Vertica 25.4.0-0 單節點（剩 203,516 MB／22%）實測磁碟壓力處置順序：DELETE 99,693 列不還空間只留 100,402 bytes delete vector、PURGE_TABLE 8.8 ms 還回 881,942 bytes、部分刪除的容器 PURGE 與 mergeout 在 5 分鐘內都不動、1,150 個單列 INSERT 在 3.7 秒內建出 1,150 個 ROS 容器再被 mergeout 併回 3 個（pushback 未重現），並記錄 vsql 預設 AUTOCOMMIT=off 造成「刪了但沒 commit」的假警報。
AI Keywords: vertica, disk space, ros pushback, purge_table, mergeout, delete vector, containers per projection, 25.4
-->
<!--more-->

## 結論先行

磁碟快滿時最貴的成本不是「刪資料」，是**順序錯**。同一張 40 萬列、4 個月份分區的表，在 25.4.0-0 上實測四種動作：

| 動作 | 實測耗時 | 實際回收 | 容器數 |
|---|---|---|---|
| `DELETE` 一整個月（99,693 列） | 18.9 ms | **0 bytes**，另加 100,402 bytes delete vector | 4 → 4 |
| 之後 `DO_TM_TASK('mergeout', …)` | 1.2 ms 回傳 | 90 秒後仍是 0 bytes | 4 → 4 |
| `PURGE_TABLE`（容器已 100% 刪除） | 8.8 ms | **881,942 bytes** | 4 → 3 |
| `PURGE_TABLE`（容器只刪 33,231 列） | 1.3 ms 回傳 | 0 bytes，5 分鐘後 delete vector 還在 | 3 → 3 |

一句話版本：**`DELETE` 只記帳、`PURGE` 才真的丟檔案，而 `PURGE` 只對「整個容器都已經沒有活列」的狀況是即時的**。剩下的一半要靠 `mergeout` 重寫，重寫需要空間——這件事在磁碟剩 22% 的時候特別危險。

這篇寫給半夜被「磁碟快滿」叫起來的人：先盤點、再判斷離 ROS pushback 多遠、然後照順序動手，最後是三個會让你誤判的坑（包含一個交易沒 commit 的假警報）。

## 實測環境

- Vertica **v25.4.0-0**，Community Edition，單節點 `v_testdb_node0001`
- 檔案系統：used 696,723 MB / free 203,516 MB（22%），CATALOG 與 DATA,TEMP 同一個檔案系統
- 測試 schema：`article_lab_diskpressure`（`PARTITION BY date_trunc('month', ts)`，400,000 列 = 4 個月份 × 10 萬列，3,538,229 bytes）
- EON 對照：`eondb` v25.4.0-0，3 節點，K-Safe=0，4 個 shard，**全程唯讀**
- 所有 lab 物件在文末前已 `DROP SCHEMA … CASCADE`，全庫統計數字為當天重查

## 第一步：先盤點，不要先動手

磁碟告警進來時，第一件事不是 `DROP`，而是把「誰佔了什麼」查清楚。以下五條查詢全部唯讀。

### 1. 節點水位

```sql
=> SELECT storage_usage, disk_space_used_mb, disk_space_free_mb, disk_space_free_percent
   FROM v_monitor.disk_storage ORDER BY 1;
 storage_usage | disk_space_used_mb | disk_space_free_mb | disk_space_free_percent
---------------+---------------------+--------------------+-------------------------
 CATALOG       |              696,723 |            203,516 | 22%
 DATA,TEMP     |              696,723 |            203,516 | 22%
```

兩列數字完全相同不是 bug：`v_monitor.disk_storage` 是**檔案系統層級**，本機 CATALOG 與 DATA,TEMP 落在同一個檔案系統，所以兩列必然同值。也因為如此，這張表**不能**用來估 catalog 目錄大小，只能看整體還剩多少。

### 2. ROS 容器總量與平均大小

```sql
=> SELECT count(*) AS containers, sum(used_bytes) AS bytes,
          round(sum(used_bytes)/1024.0^3, 2) AS gib
   FROM v_monitor.storage_containers;
 containers |     bytes     | gib
------------+---------------+-------
      1,480 | 75,465,522,102 | 70.28
```

1,480 個容器平均 **48.6 MB**。容器太小、太多，就是 mergeout 追不上的前兆。

### 3. 誰的容器最多（pushback 風險排序）

```sql
=> SELECT anchor_table_schema AS sch, projection_name, ros_count, row_count, used_bytes
   FROM v_monitor.projection_storage ORDER BY ros_count DESC LIMIT 5;
 sch |       projection_name        | ros_count | row_count | used_bytes
-----+------------------------------+-----------+-----------+------------
 ADA | LOWIDOC_V6_super             |       267 |   920,871 | 137,250,436
 lowi| lowidoc_super                |       131 |   854,597 | 7,222,899,969
 lowi| lowidoc_by_date              |        73 |   854,548 |  10,357,721
 lowi_rap | judicial_super          |        57 | 22,661,209| 44,225,562,112
 lowi| lowi_simulation_action_super |        38 |       226 |      41,933
```

容器數上限是 `ContainersPerProjectionLimit`（本機 1024），所以最危險的那個 projection 現在是 **267 / 1024 = 26.1%**。注意 `lowi.lowidoc_super` 只有 854,597 列卻有 131 個容器——容量不是問題，**寫入模式**才是。

### 4. Delete vector 佔比

```sql
=> SELECT count(*) AS dv_files, sum(deleted_row_count) AS dv_rows, sum(used_bytes) AS dv_bytes
   FROM v_monitor.delete_vectors;
 dv_files | dv_rows | dv_bytes
----------+---------+----------
      153 | 291,648 |   682,801
```

全庫 75.47 GB 的 ROS 裡，delete vector 只佔 682,801 bytes（**0.0009%**），對應 0.027% 的列。這個數字很重要：如果你看到「磁碟快滿」而 DV 佔比是這個量級，那**問題不在刪除，在資料量本身**，`PURGE` 跑一百次也救不回來。單表最嚴重的是 `lowi_rap.judicial_super`：111 個 DV 檔、143,151 列、370,602 bytes，對 44.2 GB 的容器同樣是 0.0008%。

### 5. 決定門檻的參數

```sql
=> SELECT parameter_name, current_value FROM configuration_parameters
   WHERE parameter_name IN ('ContainersPerProjectionLimit','MergeOutInterval',
         'MaxMrgOutROSSizeMB','MaxDVROSPerContainer','SmallROSSize') ORDER BY 1;
        parameter_name        | current_value
------------------------------+---------------
 ContainersPerProjectionLimit | 1024
 MaxDVROSPerContainer         | 10
 MaxMrgOutROSSizeMB           | -1
 MergeOutInterval             | 300
 SmallROSSize                 | 0
```

`MaxMrgOutROSSizeMB = -1` 表示 mergeout 對合併後的容器大小不設限，`SmallROSSize = 0` 表示不特別處理小 ROS——這兩個值讓本機的 mergeout 很積極，也直接影響下面 pushback 實測的結果。

## ROS pushback：門檻在 1,024，實測追不到

### 成因

每個 projection 在每個節點上的 ROS 容器數有上限（`ContainersPerProjectionLimit`，預設 1,024）。寫入時如果合併速度跟不上新增速度，容器數一路往上，撞到上限就叫 **ROS pushback**：新的寫入被推回，`COPY`／`INSERT` 開始失敗或變慢，同時因為要掃的容器變多，查詢也會退化。

典型成因有三個，都跟「小批量、高頻」有關：每次都只寫幾百列的串流載入、每個檔案單獨一次 `COPY`、以及大量單列 `INSERT` 的交易模式。

### 實測：3.7 秒建 1,150 個容器，然後被 mergeout 吃掉

在 lab schema 建一張兩欄小表，用 1,150 次單列 `INSERT`（每次一個交易）猛灌：

```sql
-- burst3.sql：\set AUTOCOMMIT on，接著 1,150 次
INSERT INTO article_lab_diskpressure.rosburst VALUES (1, repeat('y',100));
...
```

結果（`time` 量測，`vsql -f`）：

```
real    0m3.730s
 ros_containers | bytes
----------------+-------
          1,150 |  2,973
 rows_in_table  | 1,150
```

3.7 秒建立 1,150 個 ROS 容器，**當下沒有出現任何錯誤**，`v_monitor.storage_containers` 對這張表就是 1,150 列——已經超過 1,024 的門檻。但一分鐘後再查同一個語句：

```sql
=> SELECT ros_count, row_count, used_bytes
   FROM v_monitor.projection_storage WHERE anchor_table_name = 'rosburst';
 ros_count | row_count | used_bytes
-----------+-----------+------------
         3 |     1,150 |      2,973
```

1,150 個容器被 mergeout 併成 3 個、合計 2,973 bytes。**所以這台機器上重現不出 pushback 錯誤訊息**：單節點寫入 310 個容器/秒，mergeout 的併吞速度還是比較快。這一點照實寫出來——本文沒有觀察到 pushback 的錯誤碼，只有觀察到「容器數衝過門檻後被迅速合併」。

讀者要自己判斷的是**速率比**，不是絕對數字：

- 容器新增速率 = 單位時間的寫入語句數（每個成功提交的小批量寫入 ≈ 1 個容器）
- mergeout 消化速率 ≈ 決定於 `MergeOutInterval`（本機 300 秒）與 `MaxMrgOutROSSizeMB`
- 兩者交叉點之前，容器數會單調上升；`ros_count` 連續三天往上、每次檢查都更高，就是 pushback 的前兆

多節點環境還要除以節點數：同樣 1,150 個容器分到 12 個節點，每個節點不到 100 個，壓力完全不同。**這也是為什麼「別人的部落格說 1,024 會炸」在本機不成立**——要看你自己的容器分佈。

## 第二步：DELETE 不會還你空間

```sql
=> BEGIN;
=> DELETE FROM article_lab_diskpressure.events
   WHERE ts >= '2026-09-01' AND ts < '2026-10-01';
 OUTPUT
--------
 99,693
Time: First fetch (1 row): 18.900 ms.
=> COMMIT;

=> SELECT count(*) FROM article_lab_diskpressure.events;
 300,307

=> SELECT ros_count, row_count, used_bytes FROM v_monitor.projection_storage
   WHERE anchor_table_schema = 'article_lab_diskpressure';
 ros_count | row_count | used_bytes
-----------+-----------+------------
         4 |   400,000 |   3,538,229     -- 一點都沒變

=> SELECT count(*) AS dv_files, sum(deleted_row_count) AS dv_rows, sum(used_bytes) AS dv_bytes
   FROM v_monitor.delete_vectors WHERE schema_name = 'article_lab_diskpressure';
 dv_files | dv_rows | dv_bytes
----------+---------+----------
        1 |  99,693 |   100,402
```

三件事同時成立：可見列數少了 99,693、`used_bytes` 一個 byte 都沒少、多了一個 100,402 bytes 的 delete vector（約該容器 881,942 bytes 的 **11.4%**）。delete vector 的成本大約 **1 byte/列**，很小，但它是「還沒還的空間」的帳單。

`row_count` 還顯示 400,000 也是正常的：`projection_storage` 的列數統計在 DELETE 之後不會即時更新，要看 `v_monitor.partitions.deleted_row_count` 或直接 `count(*)`。

## 第三步：PURGE 才真的回收，但只對全刪的容器即時

```sql
=> SELECT PURGE_TABLE('article_lab_diskpressure.events');
Time: First fetch (1 row): 8.803 ms.

=> SELECT ros_count, row_count, used_bytes FROM v_monitor.projection_storage
   WHERE anchor_table_schema = 'article_lab_diskpressure';
 ros_count | row_count | used_bytes
-----------+-----------+------------
         3 |   300,307 |   2,656,287

=> SELECT count(*) AS dv_files FROM v_monitor.delete_vectors
   WHERE schema_name = 'article_lab_diskpressure';
 dv_files
----------
        0
```

**8.8 ms**，容器 4 → 3，`used_bytes` 3,538,229 → 2,656,287，少掉的 881,942 bytes 正好等於那個分區容器的大小。這是 metadata 操作：容器 100% 沒有活列，直接丟掉，不用重寫、不需要額外暫存空間。磁碟快滿時，這是唯一「零成本」的回收方式。

換成部分刪除就完全不同。刪掉 2026-11 的前 10 天（33,231 列）：

```sql
=> DELETE FROM article_lab_diskpressure.events
   WHERE ts >= '2026-11-01' AND ts < '2026-11-11';
 OUTPUT: 33,231          -- 28.0 ms
=> SELECT count(*) AS dv_files, sum(deleted_row_count) AS dv_rows, sum(used_bytes) AS dv_bytes
   FROM v_monitor.delete_vectors WHERE schema_name = 'article_lab_diskpressure';
 dv_files | dv_rows | dv_bytes
----------+---------+----------
        1 |  33,231 |    33,500     -- 3.8% of 881,940

=> SELECT PURGE_TABLE('article_lab_diskpressure.events');
Time: First fetch (1 row): 1.313 ms.      -- 回傳了，但什麼都沒做
```

輪詢 90 秒，delete vector 一直是 1 個 / 33,231 列 / 33,500 bytes；再補一次 `DO_TM_TASK('mergeout','article_lab_diskpressure.events')`（1.2 ms 回傳），又等 90 秒，還是沒動。五分鐘後重查：

```sql
=> SELECT ros_count, used_bytes FROM v_monitor.projection_storage
   WHERE anchor_table_name = 'events';
 ros_count | used_bytes
-----------+------------
         3 |   2,656,287
=> SELECT partition_key, ros_row_count, deleted_row_count, ros_size_bytes
   FROM v_monitor.partitions WHERE table_schema='article_lab_diskpressure' ORDER BY 1;
    partition_key    | ros_row_count | deleted_row_count | ros_size_bytes
---------------------+---------------+-------------------+----------------
 2026-10-01 00:00:00 |       100,307 |                 0 |        887,277
 2026-11-01 00:00:00 |        99,693 |            33,231 |        881,940
 2026-12-01 00:00:00 |       100,307 |                 0 |        887,070
```

結論要講清楚：**部分刪除的回收是非同步的，而且不是「下指令就會馬上發生」**。`PURGE`／`mergeout` 會排進 tuple mover 的工作佇列，實際重寫發生在 mergeout 週期（本機 `MergeOutInterval` = 300 秒），而且要重寫整個容器——在磁碟快滿時，這一步需要暫存空間，反而可能失敗。

另外，我實測時下了一次**全庫**的 `DO_TM_TASK('mergeout')`（不帶 target），180 秒還沒回來，最後只能 `close_session` 取消那個 session。全庫 1,480 個容器、75 GB 的規模下，全庫 mergeout 不是「順手跑一下」的東西。

## 常見錯誤與反模式

### 1. 以為 DELETE 會還空間

實測 DELETE 99,693 列後 `used_bytes` 一個 byte 沒少。空間要還，得靠 `DROP_PARTITIONS`、`PURGE`（全刪容器）、或等 mergeout 重寫。三者成本差三個數量級。

### 2. 刪了，但沒 commit——半夜最容易中的假警報

本機 `vsql` 的預設是 **AUTOCOMMIT = off**：

```
$ printf '\\set\n' | vsql-testdb -f -
AUTOCOMMIT = 'off'
```

於是這件事會發生：

```sql
=> DELETE FROM article_lab_diskpressure.events WHERE ts < '2026-10-01';
 OUTPUT: 99,693              -- 看起來成功
=> SELECT count(*) FROM article_lab_diskpressure.events;
 300,307                     -- 同一條連線裡也看得到效果
-- 連線結束（沒有 COMMIT）
=> -- 新連線
=> SELECT count(*) FROM article_lab_diskpressure.events;
 400,000                     -- 全部回來了，delete vector 也不見了
```

我第一次跑這個實驗就是這樣被騙的：報表上「已刪除 99,693 列」，重連後資料完好如初、空間當然也沒回收。看到的 100,402 bytes delete vector 也跟著消失。

正確做法只有兩個：明確 `BEGIN; … COMMIT;`，或在腳本開頭 `\set AUTOCOMMIT on`。**驗證清理是否真的生效，一定要用「新的連線」重新查**，不能只看同一條 session 的結果。

### 3. 用 `disk_space_free_mb` 判讀小額回收

PURGE 還回 881,942 bytes 的前後，free MB 的實測值是 203,534 → 203,531 → 203,516，**反而變少**。同一台機器上有別的寫入在跑，MB 級的儀表解析度看不到 sub-MB 的變化。要看 `projection_storage.used_bytes` 與 `v_monitor.storage_containers` 的列數，不要看檔案系統。

### 4. 磁碟快滿時先跑 mergeout

mergeout 要重寫容器，需要「新容器 + 舊容器」同時存在，也就是**額外一份空間**。在剩 22% 的機器上先跑全庫 mergeout，很可能把水位推到寫入失敗，然後連 DROP 都做不了。順序應該是：先 `DROP_PARTITIONS` 或 `PURGE`（metadata 操作，不佔額外空間），把水位拉回來，再處理需要重寫的部分。

### 5. 把 catalog 大小算進來

`v_monitor.disk_storage` 的 `CATALOG` 與 `DATA,TEMP` 兩列同值（本機均 696,723 MB used / 203,516 MB free），因為它報的是檔案系統。要估 catalog 目錄得在各節點 `du -s -BG`，一般帳號會 `Permission denied`（`/opt/data/<db>` 屬 dbadmin）。

## 風險與建議

**現在就能做（唯讀／低風險）**

1. 把上面五條盤點 SQL 做成每日快照，特別留 `ros_count` 與 `dv_bytes` 的歷史，才有「趨勢」可判斷。
2. 告警線設在門檻的 50%（512 個容器），而不是等 1,024。
3. 確認 `disk_space_free_percent` 的來源是 `v_monitor.disk_storage` 還是外部監控——兩者常常不同步。
4. 檢查是否有人用「每檔一次 COPY」在載小檔；改成批次或 `COPY … SOURCE` 串流，容器數會立刻降下來（本機 burst 測試就是反例示範）。

**需要變更（要窗口、要核准）**

1. `DROP_PARTITIONS`：最快、最安全，但只適用「整個分區都不要了」。本系列分區那篇實測 7 個月份的表，一句話回收 3,265,567 bytes、容器 7 → 6。
2. `PURGE_TABLE`：適合「容器已 100% 刪除」的收尾；部分刪除不要期待即時效果。
3. 調整 `MergeOutInterval` 或 `MaxMrgOutROSSizeMB`：會改變全庫 tuple mover 行為，要先在測試環境量 I/O。
4. 加磁碟／搬 storage location：最後手段，EON 上還要考慮 depot 與 communal 的分開計算。

## EON 的差異（唯讀實測）

`eondb`（3 節點、K-Safe=0、4 shards）同一天的實查：

```sql
=> SELECT s.node_name, count(*) AS containers, sum(s.used_bytes) AS bytes
   FROM v_monitor.storage_containers s GROUP BY 1 ORDER BY 1;
 v_eondb_node0001 | 495 | 3,997,367,922
 v_eondb_node0002 | 497 | 3,995,255,975
 v_eondb_node0003 | 471 | 3,994,975,354
```

1,463 個容器、11.16 GiB、平均 751,555 列/容器——容器比 Enterprise 那台「胖」得多（Enterprise 平均 48.6 MB，EON 平均約 8 MB），因為 EON 的 ROS 是 depot 上的快取物件，會隨 query 需求上傳／淘汰。

```sql
=> SELECT node_name, max_size_bytes, used_bytes FROM v_monitor.depot_sizes;  -- 單節點
 v_eondb_node0001 | 566,381,859,840 | 4,017,476,164
```

depot 上限 527.48 GB、實際 3.74 GB，使用率 **0.709%**；`MaxDepotSizePercent` = 80、`DepotOperationsForQuery` = ALL、`UseDepotForReads/Writes` = 1。`v_monitor.disk_storage` 在 EON 是 9 列（CATALOG / DATA,TEMP / DEPOT × 3 節點），**全部回同一組 used/free**（696,655 MB used / 203,584 MB free / 22%），同樣是檔案系統層級，不能拿來估 depot 大小。

三個 EON 才有的判斷點：

- **刪 ROS 不等於省 communal**：EON 的資料本體在 communal storage，節點上少掉的是 depot 快取。真正把 communal 物件清掉要等 purge 後的 retention／grooming，磁碟告警看 local 那顆只解決一半。
- **depot 有自己的水位**：`MaxDepotSizePercent` = 80 是 depot 相對 DATA 的比率；depot 滿了會 eviction（本叢集 1,991 個 depot 檔案、885 筆 eviction、2,846 筆 upload、30 筆 fetch），不會直接讓寫入失敗，但查詢會回頭讀 communal，延遲跟著上升。
- **不要用 `DO_TM_TASK` 當萬用解**：EON 的 tuple mover 由 shard／subscription 決定工作分配，`v_monitor.tuple_mover_operations` 才是看得到執行者的地方；Enterprise 沒有這張表，兩邊的觀察方式不能互抄。

## 參考資料

- Vertica 25.4 SQL Reference — PURGE：<https://docs.vertica.com/25.4.x/en/sql-reference/statements/purge/>
- Vertica 25.4 SQL Reference — DO_TM_TASK：<https://docs.vertica.com/25.4.x/en/sql-reference/statements/do-tm-task/>
- Vertica 25.4 Administrator's Guide — Managing storage：<https://docs.vertica.com/25.4.x/en/administrator-guide/managing-storage/>
- Vertica 25.4 Administrator's Guide — Managing data storage：<https://docs.vertica.com/25.4.x/en/administrator-guide/managing-data-storage/>
- Vertica 25.4 Administrator's Guide — Mergeout：<https://docs.vertica.com/25.4.x/en/administrator-guide/tuning/mergeout/>
