---
layout: post
title: "EON 的 Epoch 與 grooming：為什麼只剩 1 筆 epoch，舊資料去哪了"
date: 2026-12-15 05:00:00 +0800
categories: vertica eon operations
tags: [vertica, eon, epoch, grooming, ahm, checkpoint, restore-point, 25.4]
description: "EON 用 epoch map 管理可見的歷史版本，並用 AHM 推進與 epoch map 修剪清掉不再需要的舊 epoch。本機 3 節點叢集（v25.4.0-0、K-Safe=0）唯讀實測：current_epoch 是 666、AHM 與 LGE 都是 665，v_catalog.epochs 只剩 epoch 665 一列；但 1,436 個 storage container 仍標記著 epoch 10 到 665，11.99 GB 的資料照常查詢。被修剪的是 epoch 編號對時間的對應，不是資料本身。"
image: /assets/images/og/vertica-eon-epoch-grooming-zh.png
faq:
  - q: "v_catalog.epochs 只剩 1 筆，是壞掉了嗎？"
    a: "不是。epoch map 只保留 AHM 到 latest epoch 之間的 closed epochs，v_catalog.epochs 就是把這份地圖列出來。本機 current_epoch = 666、AHM = 665、last_good_epoch = 665，所以只有 epoch 665 這一列；官方文件也寫這張表「may return a varying number of rows depending on current commit activities」。HistoryRetentionTime = 0 讓 AHM 幾乎貼著 latest epoch，只剩一列是預設行為的結果。"
  - q: "被 groom 掉的舊 epoch，資料去哪裡了？"
    a: "資料還在，而且是查得到的最新版本。v_monitor.storage_containers 有 1,436 列、266 個相異 start_epoch（10 到 665），used_bytes 合計 11,987,595,789 bytes。最大的一筆是 mtk.partition_columns_super：三個節點各一個 container，start_epoch = 194，合計 1,007,772,484 列、8,859,731,258 bytes，照常可以查。epoch 被修剪的是「編號對時間」的對應，不是 ROS 裡的列。"
  - q: "AT EPOCH 660 為什麼查不到？"
    a: "實測直接回 ERROR 3183: Epoch number out of range，HINT 寫 Epochs prior to [665] do not exist。因為 AHM 是 665，任何早於 AHM 的 epoch 都不在歷史查詢範圍。用 AT TIME 也一樣：指定 2026-12-14 17:30 UTC 回 ERROR 3185（less than earliest epoch time 20:05:38.066841+00），指定 20:10 UTC 回 ERROR 3185（greater than latest epoch time 20:05:38.066841+00）。"
  - q: "grooming 多久跑一次，成本高嗎？"
    a: "本機 AdvanceAHMInterval = 180 秒，v_monitor.transactions 近 24 小時各有 480 筆 Manage Epoch 與 Manage Epochs: Advance AHM，全部在 node0001 執行，等於每 3 分鐘一輪。Manage Epoch 平均 3.94 ms、最大 19.50 ms；Advance AHM 平均 1.61 ms、最大 8.96 ms。一天 480 輪，合計不到 3 秒的 CPU 時間。"
  - q: "epoch 什麼時候會推進？"
    a: "有寫入提交才會推進。本機 v_monitor.transactions 涵蓋 epoch 468 到 666 共 196 個 epoch、74,333 筆交易，平均每個 epoch 379 筆；188 個大於 1 分鐘的 epoch 間隔平均 2 小時 13 分 29 秒、最長 3 小時 00 分 08 秒。查詢到的 660 到 666 這 7 個 epoch，每個的第一筆交易都是 node0001 的「save consumption license metrics」，epoch 666 的第一筆就緊接在 epoch 665 關閉後 2.8 ms。"
  - q: "這跟 restore point 與備份有什麼關係？"
    a: "restore point 靠的是 communal storage 裡的 catalog 版本與資料檔。本機 v_catalog.catalog_sync_state 顯示 sync_catalog_version = 3,721、earliest_checkpoint_version = 1,734，兩者相差 1,987 個版本，更早的 catalog 版本已經不在 communal。目前 archives、archive_restore_points、all_restore_points、database_snapshots 全是 0 列，所以本機沒有任何 restore point 可測；官方文件建議若最新備份的 epoch 已早於目前 AHM，就該重新做一次完整備份。"
---
<!--
AI Summary: 在 3 節點 EON 叢集（v25.4.0-0、K-Safe=0、4 shard）唯讀實測 epoch 與 grooming：current_epoch 666、AHM 665、last_good_epoch 665，v_catalog.epochs 只有 epoch 665 一列（close time 2026-12-14 20:05:38 UTC）；1,436 個 storage container 仍標記 266 個相異 start_epoch（10–665）、11.99 GB，mtk.partition_columns_super 的 10.08 億列在 epoch 194 寫入仍可查。AT EPOCH 660 回 ERROR 3183、AT TIME 超出 20:05:38 這一點回 ERROR 3185。Manage Epoch 與 Advance AHM 每 3 分鐘執行（480 次/24h，平均 3.94/1.61 ms），HistoryRetentionTime=0、HistoryRetentionEpochs=-1。communal catalog 版本 3,721、最早 checkpoint 1,734；archives/restore points/snapshots 全 0 列。
AI Keywords: Vertica, EON, epoch, epoch map, grooming, AHM, ancient history mark, last good epoch, HistoryRetentionTime, v_catalog.epochs, storage_containers, catalog truncation, restore point, 25.4
-->
<!--more-->

---

## 一、先講結論

「EON 的 v_catalog.epochs 怎麼只有一筆？」這是筆者在叢集上最常被問到的問題之一。答案不是 catalog 壞了，也不是舊資料被刪了，而是**epoch map 只畫出 AHM 到 latest epoch 之間的版本，而預設的保留政策讓這個區間只剩一格**。

本篇在本機 3 節點 EON 叢集上唯讀實測，結論如下：

| 問題 | 本機實測答案（2026-12-15 05:xx Asia/Taipei） |
|------|--------------------------------------------|
| v_catalog.epochs 有幾列？ | **1 列**：epoch 665，close time `2026-12-14 20:05:38.066841+00` |
| 現在是第幾個 epoch？ | current_epoch = **666**（open），AHM = last_good_epoch = **665** |
| 舊資料被刪了嗎？ | **沒有**。1,436 個 container、266 個相異 start_epoch（10–665）、11.99 GB |
| 還能查歷史嗎？ | 只有 **epoch 665** 查得到；`AT EPOCH 660` 回 ERROR 3183 |
| grooming 在做什麼？ | 每 3 分鐘一輪 `Manage Epoch` + `Advance AHM`，近 24 小時各 **480 次** |
| 為什麼剩一列？ | 因為 `HistoryRetentionTime = 0`，AHM 幾乎等於 latest epoch |

一句話：**被修剪的是 epoch map（編號與時間的對應），不是資料本身。** 10.08 億列的 `mtk.partition_columns_super` 是在 epoch 194 寫入的，epoch 194 早已不在 `v_catalog.epochs`，但今天照樣查得出來。

![EON epoch map 與 grooming 的本機實測：current epoch 666、AHM 與 LGE 665、v_catalog.epochs 只剩 665 一列，資料 container 仍標記 epoch 10 到 665]({{ '/assets/images/eon-epoch-map.svg' | relative_url }}){: loading="lazy" }

---

## 二、實測環境

| 項目 | 值 |
|------|-----|
| 資料庫 | `eondb`（EON），3 節點，K-Safe = 0 |
| 版本 | `Vertica Analytic Database v25.4.0-0` |
| shard | 4：`replica`、`segment0001`~`segment0003` |
| 節點 | `v_eondb_node0001`~`0003`（10.89.10.11~13），3 節點全 UP |
| communal storage | `s3://verticadb/eondb` |
| 資料量 | 1,436 個 storage container、11,987,595,789 bytes、1,099,952,567 列 |
| 實測時間 | 2026-12-15 05:00~05:12 Asia/Taipei = 2026-12-14 21:00~21:12 UTC |
| 實測方式 | `/usr/bin/python3 ~/.hermes/scripts/sched/connect_eondb.py --sql` |

**全程唯讀。** 只執行 `SELECT`、系統函式查詢與 `AT EPOCH`／`AT TIME` 的歷史查詢。沒有 `CREATE`、`DROP`、`ALTER`、沒有 `MAKE_AHM_NOW()`、沒有 `SET_AHM_EPOCH()`、沒有改任何 config、沒有增減節點、沒有備份或還原。

時間欄位一律 UTC（輸出帶 `+00`），換算台北時間加 8 小時。本文的 GB 沿用查詢輸出的 bytes 除以 1,000,000,000（與 `used_bytes` 原值並列），GiB 則為 1,073,741,824 bytes。

---

## 三、Epoch 的五個里程碑與 epoch map

官方文件把 epoch 的生命週期拆成五個里程碑，先把它們和本機數字對齊：

| 里程碑 | 定義（官方文件） | 本機值 |
|--------|------------------|--------|
| Current epoch（CE） | 目前開放、正在寫入的 epoch | 666 |
| Latest epoch（LE） | 最近關閉的 epoch | 665 |
| Checkpoint epoch（CPE） | **Enterprise Mode 專屬**，節點上所有 projection 一致的最新 epoch | EON 不適用（見下） |
| Last good epoch（LGE） | 跨所有節點一致的最小 checkpoint epoch | 665（`SYSTEM`） |
| Ancient history mark（AHM） | 歷史查詢可存取的最古早 epoch，早於它的刪除資料可被 purge | 665 |

文件也說，預設設定下運作正常時，AHM、LGE、CPE 會等於 latest epoch，或比 current epoch 少 1。本機是 `CE 666 / LE 665 / LGE 665 / AHM 665`，完全落在這個形狀裡。

至於 **epoch map**，文件定義是「catalog 的一個物件，列出從 AHM 到 latest epoch 的 closed epochs」。`v_catalog.epochs` 就是把這份地圖印出來，所以它的列數不是「歷史上出現過幾個 epoch」，而是「目前還留在這份地圖裡的有幾個」。

CPE 在 EON 要特別說明：官方系統表文件寫 `PROJECTION_CHECKPOINT_EPOCHS` **applies only to Enterprise Mode**。本機查詢：

```sql
=> SELECT count(*) FROM v_catalog.projection_checkpoint_epochs;
 count
-------
     0
```

0 列與文件一致，不是異常。同時 `v_catalog.projections` 裡 `is_up_to_date = 'f'` 的投影數也是 0：

```sql
=> SELECT count(*) FROM v_catalog.projections WHERE is_up_to_date = 'f';
 count
-------
     0
```

所以「AHM 不動是因為有未更新的 projection」這個在 Enterprise 很常見的原因，在本機不成立。

---

## 四、實測一：v_catalog.epochs 只剩 1 列，不是壞掉

先看最核心的三個查詢。

```sql
=> SELECT current_epoch, ahm_epoch, last_good_epoch, refresh_epoch,
          catalog_revision_number, ros_used_bytes, ros_row_count
   FROM system;
```

```
current_epoch | ahm_epoch | last_good_epoch | refresh_epoch | catalog_revision_number | ros_used_bytes | ros_row_count
--------------+-----------+-----------------+---------------+-------------------------+----------------+---------------
          666 |       665 |             665 |            -1 |                    3721 |    11987595789 |    1099952567
```

```sql
=> SELECT epoch_close_time, epoch_number FROM v_catalog.epochs;
```

```
       epoch_close_time        | epoch_number
-------------------------------+--------------
 2026-12-14 20:05:38.066841+00 |          665
```

```sql
=> SELECT get_current_epoch() AS ce, get_last_good_epoch() AS lge, get_ahm_epoch() AS ahm;
```

```
 ce  | lge | ahm
-----+-----+-----
 666 | 666 | 665
```

把三個號碼排在一起：current 666、latest closed 665、AHM 665。epoch map 的範圍是 `[AHM, LE] = [665, 665]`，**就只有一個 closed epoch 放得進去**，所以 `v_catalog.epochs` 一列。這不是資料損毀，是機制正常運作的結果。

`get_ahm_time()` 也給了同一個時間點：

```sql
=> SELECT get_ahm_time();
        get_ahm_time
-----------------------------
 Current AHM Time: 2026-12-14 20:05:38.066841+00
```

有一個小差異值得誠實記下來：**`SYSTEM.last_good_epoch` 是 665，但 `get_last_good_epoch()` 回 666**，同一時間連查兩次都一樣。文件沒有明講這個差 1 的原因（函式文件只說「Returns the last good epoch number」，`SYSTEM` 文件說它存的是 cluster LGE），本篇不替它編解釋。實務上監控請固定用 `SYSTEM` 的欄位，因為它和 `v_catalog.epochs`、`ahm_epoch` 是同一個快照視角。

---

## 五、實測二：舊 epoch 的資料去哪裡了

答案是「還在原地，只是編號對不到時間」。先看 container 的 epoch 標記：

```sql
=> SELECT count(*) AS containers, count(DISTINCT start_epoch) AS epochs,
          min(start_epoch) AS min_e, max(start_epoch) AS max_e,
          sum(used_bytes) AS used_bytes
   FROM v_monitor.storage_containers;
```

```
 containers | epochs | min_e | max_e | used_bytes
------------+--------+-------+-------+------------
       1436 |    266 |    10 |   665 | 11987595789
```

1,436 個 container，帶著 **266 個不同的 `start_epoch`，最舊編號 10、最新 665**。如果把 `start_epoch` 當成時間去 `to_timestamp()`，只會得到 1970-01-01——它是邏輯版本編號，不是 Unix 秒。

誰佔空間：

```sql
=> SELECT start_epoch, count(*) AS containers, sum(used_bytes) AS bytes
   FROM v_monitor.storage_containers GROUP BY 1 ORDER BY bytes DESC LIMIT 3;
```

```
 start_epoch | containers |    bytes
-------------+------------+------------
         194 |          3 | 8859731258
         229 |          3 |  382685908
          19 |          3 |  341623643
```

最大的一筆是 epoch 194 的三個 container，合計 8,859,731,258 bytes（全叢集 11.99 GB 的 73.9%）。拆開看是哪張表：

```sql
=> SELECT node_name, schema_name, projection_name, total_row_count,
          used_bytes, start_epoch, end_epoch
   FROM v_monitor.storage_containers WHERE start_epoch = 194 ORDER BY node_name;
```

```
     node_name     | schema_name |     projection_name     | total_row_count | used_bytes | start_epoch | end_epoch
-------------------+-------------+-------------------------+-----------------+------------+-------------+-----------
 v_eondb_node0001  | mtk         | partition_columns_super |       336125677 | 2954595943 |         194 |       194
 v_eondb_node0002  | mtk         | partition_columns_super |       335881586 | 2952943511 |         194 |       194
 v_eondb_node0003  | mtk         | partition_columns_super |       335765221 | 2952191804 |         194 |       194
```

合計 **1,007,772,484 列、8,859,731,258 bytes，全部是 epoch 194 寫入的**。今天 `current_epoch` 已經是 666，相隔 472 個 epoch，這張表照樣被查詢、照樣回傳。這證明 epoch 被 groom 掉的不是「那一版的資料」，而是「那一版在 epoch map 裡的時間座標」。

再看兩個「舊編號還活著」的證據：

```sql
=> SELECT count(*) AS rows_, count(DISTINCT query_start_epoch) AS epochs,
          min(query_start_epoch) AS min_e, max(query_start_epoch) AS max_e
   FROM v_monitor.query_profiles;
```

```
 rows_ | epochs | min_e | max_e
-------+--------+-------+-------
  6969 |    639 |     1 |   666
```

```sql
=> SELECT count(*) AS txns, count(DISTINCT start_epoch) AS epochs,
          min(start_timestamp) AS oldest, max(start_timestamp) AS newest
   FROM v_monitor.transactions;
```

```
 txns  | epochs |              oldest               |              newest
-------+--------+-----------------------------------+-----------------------------------
 74333 |    196 | 2026-11-27 09:50:36.007458+00:00 | 2026-12-14 21:10:13.098115+00:00
```

`query_profiles` 仍有 **639 個不同的 `query_start_epoch`，從 1 到 666**；`transactions` 仍有 **196 個 epoch，從 468 到 666，起點 2026-11-27**。也就是說：

- **epoch map 被修剪**：`v_catalog.epochs` 只有 665。
- **資料與紀錄仍留著編號**：container 標記 10~665、query_profiles 標記 1~666、transactions 標記 468~666。

這三者不矛盾，因為它們各自保留的是「當時寫入的數字」，不是「時間對應表」。epoch 的實際 label 行為會持續存在；只是要拿它做歷史查詢，必須該編號還在 epoch map 裡。

---

## 六、實測三：grooming 什麼時候跑、跑多久

「grooming」在 Vertica 文件裡不是一個指令名稱；本文用它統稱這一組自動清理：**AHM 推進、epoch map 只保留 AHM~LE、被標記刪除的資料由 Tuple Mover 在 AHM 之後 purge，以及 EON 上 communal catalog 的同步與截斷**。這些都是背景程序，不是 DBA 手動跑的。

### 6.1 心跳：每 3 分鐘一次

參數 `AdvanceAHMInterval` 決定「多久檢查一次保留狀態」，本機是 180 秒（預設值）：

```sql
=> SELECT parameter_name, current_value FROM configuration_parameters
   WHERE parameter_name IN ('HistoryRetentionTime','HistoryRetentionEpochs',
                            'AdvanceAHMInterval','EpochMapInterval',
                            'AHMBackupManagement','TruncationVersionLag',
                            'SnapshotRetentionTime','CatalogSyncInterval')
   ORDER BY 1;
```

```
        parameter_name         | current_value
-------------------------------+---------------
 AHMBackupManagement           | 0
 AdvanceAHMInterval            | 180
 CatalogSyncInterval           | 5 minutes
 EpochMapInterval              | 180
 HistoryRetentionEpochs        | -1
 HistoryRetentionTime          | 0
 SnapshotRetentionTime         | 691200
 TruncationVersionLag          | 500
```

`v_monitor.transactions` 裡可以看到它實際在跑的痕跡。近 24 小時：

```sql
=> SELECT split_part(description, '''', 2) AS label, count(*) AS n,
          round(avg(extract(epoch FROM (end_timestamp - start_timestamp)) * 1000), 2) AS avg_ms,
          round(max(extract(epoch FROM (end_timestamp - start_timestamp)) * 1000), 2) AS max_ms
   FROM v_monitor.transactions
   WHERE start_timestamp > now() - interval '1 day'
     AND (description LIKE 'Txn: % ''Manage Epoch'''
          OR description LIKE 'Txn: % ''Manage Epochs: Advance AHM''')
   GROUP BY 1 ORDER BY 2 DESC;
```

```
             label            |  n  | avg_ms | max_ms
------------------------------+-----+--------+--------
 Manage Epoch                 | 480 |   3.94 |  19.50
 Manage Epochs: Advance AHM   | 480 |   1.61 |   8.96
```

**每 24 小時各 480 次，正好是 3 分鐘一輪**；全部在 `v_eondb_node0001` 執行。用同一組條件查近一小時是 40 筆（兩類合計），與 20 輪左右的節奏一致。單次成本是毫秒級：3.94 ms + 1.61 ms，一天合計不到 3 秒的 CPU 時間。這是「grooming 很貴、不能常跑」的反例——它本來就便宜、而且一直在跑。

### 6.2 Epoch 什麼時候推進

Epoch 不是在每個交易都 +1，而是**有寫入提交才關閉舊 epoch、開新 epoch**。從 `transactions` 看本機節奏：

```sql
=> SELECT min(n) AS min_txn, round(avg(n),1) AS avg_txn, max(n) AS max_txn,
          count(*) AS epochs
   FROM (SELECT start_epoch, count(*) AS n FROM v_monitor.transactions GROUP BY 1) x;
```

```
 min_txn | avg_txn | max_txn | epochs
---------+---------+---------+--------
       3 |   379.0 |    6802 |    196
```

196 個 epoch 分掉 74,333 筆交易，平均 **每 379 筆交易共用一個 epoch**。再看 epoch 邊界：

```sql
=> SELECT min(gap) AS min_gap, avg(gap) AS avg_gap, max(gap) AS max_gap
   FROM (SELECT start_ts - lag(start_ts) OVER (ORDER BY start_ts) AS gap
         FROM (SELECT start_epoch, min(start_timestamp) AS start_ts
               FROM v_monitor.transactions GROUP BY 1) x) y
   WHERE gap > interval '1 minute';
```

```
       min_gap        |          avg_gap           |       max_gap
----------------------+----------------------------+---------------------
 0:19:46.927964        | 2:13:29.051231             | 3:00:08.890289
```

（`min_gap` 為 19 分 46 秒、`max_gap` 為 3 小時 00 分 08 秒；這裡只統計大於 1 分鐘的間隔，排除節點重啟前後連續產生的極短間隔。）

為什麼邊界長這樣？看每個 epoch 的第一筆交易：

```sql
=> SELECT start_epoch, start_timestamp, node_name, description
   FROM (SELECT *, row_number() OVER (PARTITION BY start_epoch ORDER BY start_timestamp) AS rn
         FROM v_monitor.transactions WHERE start_epoch >= 660) x
   WHERE rn = 1 ORDER BY start_epoch;
```

```
 start_epoch |          start_timestamp          |     node_name     |                    description
-------------+-----------------------------------+-------------------+---------------------------------------------------
         660 | 2026-12-14 03:25:38.077832+00:00 | v_eondb_node0001  | Txn: a000000001ca38 'save consumption license metrics'
         661 | 2026-12-14 06:05:38.074079+00:00 | v_eondb_node0001  | Txn: a000000001cb75 'save consumption license metrics'
         662 | 2026-12-14 08:45:38.075570+00:00 | v_eondb_node0001  | Txn: a000000001ccb2 'save consumption license metrics'
         663 | 2026-12-14 11:45:38.080118+00:00 | v_eondb_node0001  | Txn: a000000001ce17 'save consumption license metrics'
         664 | 2026-12-14 14:25:38.076018+00:00 | v_eondb_node0001  | Txn: a000000001cf56 'save consumption license metrics'
         665 | 2026-12-14 17:25:38.066155+00:00 | v_eondb_node0001  | Txn: a000000001d0ba 'save consumption license metrics'
         666 | 2026-12-14 20:05:38.069636+00:00 | v_eondb_node0001  | Txn: a000000001d1f4 'save consumption license metrics'
```

查詢涵蓋的 **epoch 660 到 666 這 7 個新 epoch，每個 epoch 的第一筆交易都是 node0001 的「save consumption license metrics」**，也就是說完這段時間內沒有其他寫入在改變 epoch 邊界，邊界就落在這個週期性交易的提交上。epoch 665 的 close time 是 `20:05:38.066841`，epoch 666 第一筆交易是 `20:05:38.069636`，中間只差 **2.8 毫秒**。

到查詢當下（21:08 UTC），epoch 666 已開了 1 小時 2 分 37 秒。這也解釋了為什麼「今天的 epoch 數」不等於「今天的交易數」：**666 是 epoch 編號，不是 commit 次數。**

---

## 七、實測四：歷史查詢視窗只剩一個點

`AT EPOCH` 與 `AT TIME` 的錯誤訊息，是最直接的「舊 epoch 去哪了」證據：

```sql
=> AT EPOCH 660 SELECT count(*) FROM online_sales.online_sales_fact;
ERROR 3183:  Epoch number out of range
HINT:  Epochs prior to [665] do not exist. Epochs [666] and later have not yet closed
```

```sql
=> AT EPOCH 665 SELECT count(*) FROM online_sales.online_sales_fact;
 count
---------
 5000000
```

```sql
=> AT EPOCH LATEST SELECT count(*) FROM online_sales.online_sales_fact;
 count
---------
 5000000
```

`AT TIME` 的兩個方向都試了：

```sql
=> AT TIME '2026-12-14 17:30:00+00' SELECT count(*) FROM online_sales.online_sales_fact;
ERROR 3185:  Epoch time out of range
DETAIL:  Specified time is less than earliest epoch time: 2026-12-14 20:05:38.066841+00

=> AT TIME '2026-12-14 20:10:00+00' SELECT count(*) FROM online_sales.online_sales_fact;
ERROR 3185:  Epoch time out of range
DETAIL:  Specified time is greater than latest epoch time: 2026-12-14 20:05:38.066841+00
```

一個有趣的細節：`AT TIME` 的錯誤訊息比對的是「earliest epoch time / latest epoch time」，本機這兩個值都落在 epoch 665 的 close time `20:05:38.066841` 上。因為 AHM = LE = 665，所以**可查的時間區間就只有這一點**。往前一分鐘、往後一分鐘都 ERROR 3185。

為什麼這麼窄？看兩個保留參數：

- `HistoryRetentionTime = 0`：文件定義是「刪除資料保留多久（秒）」，0 代表**只在節點故障時保留歷史**，正常運行時 AHM 幾乎貼著 current epoch。這是預設值。
- `HistoryRetentionEpochs = -1`：代表不靠 epoch 數來修剪 epoch map。

官方文件寫得很清楚：若同時指定兩個參數，`HistoryRetentionTime` 優先；而「設定為 0 時，AHM 會比 current epoch 少 1」。本機實測就是 `AHM 665 / current 666`。所以不是誰把歷史吃掉了，是**預設政策本來就只保留一個 closed epoch 的歷史**。

---

## 八、EON 專屬：communal catalog 的截斷與 restore point

EON 比 Enterprise 多一層它是 communal storage 裡的 catalog 版本。本機 `v_catalog.catalog_sync_state`：

```sql
=> SELECT node_name, sync_catalog_version, earliest_checkpoint_version,
          sync_trailing_interval, last_sync_at
   FROM v_catalog.catalog_sync_state ORDER BY node_name;
```

```
     node_name     | sync_catalog_version | earliest_checkpoint_version | sync_trailing_interval |           last_sync_at
-------------------+----------------------+-----------------------------+------------------------+----------------------------------
 v_eondb_node0001  |                 3721 |                        1734 |                      0 | 2026-12-14 20:10:51.039097+00:00
 v_eondb_node0002  |                 3721 |                        1734 |                      0 | 2026-12-14 20:10:48.038874+00:00
 v_eondb_node0003  |                 3721 |                        1734 |                      0 | 2026-12-14 20:10:48.038653+00:00
```

- 三個節點的 `sync_catalog_version` 都是 **3,721**，`sync_trailing_interval = 0`，代表目前沒有落後。
- `earliest_checkpoint_version` 是 **1,734**，也就是 communal storage 目前最早保留的 catalog checkpoint。從 1,734 到 3,721 相差 **1,987 個版本**，比這更早的 catalog 版本已經不在 communal。
- 同步狀態：

```sql
=> SELECT current_catalog_version, truncation_catalog_version FROM v_catalog.catalog_truncation_status;
 current_catalog_version | truncation_catalog_version
-------------------------+----------------------------
                    3721 |                       3721

=> SELECT current_catalog_version, cluster_truncation_version FROM v_monitor.communal_truncation_status;
 current_catalog_version | cluster_truncation_version
-------------------------+---------------------------
                    3721 |                       3721
```

兩邊都是 3,721/3,721，表示 catalog 已經同步到 communal、沒有 truncation lag。`CatalogSyncInterval` 是 5 minutes，`TruncationVersionLag` 是 500（Health Watchdog 用它判斷 truncation lag）。`last_sync_at` 停在 20:10 UTC，比查詢時間早約一小時——這期間沒有新的 catalog 版本（`catalog_revision_number` 仍是 3,721），所以沒有新的同步要記，不代表同步服務停擺。

至於 restore point 與備份的關係，本機**沒有任何物件可以實測**：

```sql
=> SELECT count(*) FROM v_monitor.archives;
 0
=> SELECT count(*) FROM v_monitor.archive_restore_points;
 0
=> SELECT count(*) FROM v_catalog.all_restore_points;
 0
=> SELECT count(*) FROM v_monitor.database_snapshots;
 0
```

`archives`、`archive_restore_points`、`all_restore_points`、`database_snapshots` 全部 0 列。依官方文件整理（本機未實測）：

- in-db restore point 是 copy-free 的備份，存的是當時的 catalog 狀態與物件參照；建立前要先 `CREATE ARCHIVE`，每個 archive 用 `LIMIT` 控制保留份數，滿了會刪最舊的。
- restore point 存在 in-database，如果 communal storage 損毀就一起消失；文件建議要外部保存就用 `vbr`。
- `.vbr` 備份那端，官方文件明列「若最新備份的 epoch 已早於目前的 ancient history mark」就該重新做完整備份。本機 `HistoryRetentionTime = 0` 讓 AHM 貼著當前 epoch，**如果備份完成後隔了幾個 epoch 才想靠它，備份 epoch 很容易已經落在 AHM 之前**。

`SnapshotRetentionTime = 691200` 秒（8 天）是 `v_monitor.database_snapshots` 這類 database snapshot 的保留參數；本機 0 列，沒有 snapshot 可驗證。把它和 restore point 的 archive `LIMIT` 混為一談會調錯參數。

> **未在本機實測的部分**：`CREATE ARCHIVE`、`SAVE RESTORE POINT`、`REMOVE RESTORE POINT`、任何 revive、`MAKE_AHM_NOW()`、`SET_AHM_EPOCH()`、修改 `HistoryRetentionTime`／`HistoryRetentionEpochs`、建立 database snapshot。以上全部屬變更操作，本篇依 SOP 只做唯讀查詢；相關敘述標示為文件整理。

---

## 九、成本分析：grooming 幾乎不用錢，代價在「歷史視窗」

把本機量到的成本放在一起：

| 項目 | 實測值 | 說明 |
|------|--------|------|
| Manage Epoch | 480 次/24h，平均 3.94 ms，最大 19.50 ms | 全部 node0001 |
| Manage Epochs: Advance AHM | 480 次/24h，平均 1.61 ms，最大 8.96 ms | 與 Manage Epoch 成對出現 |
| 合計 | 約 5.55 ms/輪 × 480 輪 = 2.66 秒/日 | 毫秒級、背景執行 |
| `v_catalog.epochs` | 1 列 | 不是掃表，是 epoch map 的投影 |
| communal catalog | 目前 3,721、最早 1,734 | 保留 1,987 個版本的差距 |
| `v_monitor.transactions` | 74,333 筆、196 個 epoch、跨度約 17.4 天 | 這張表的歷史比 epoch map 長得多 |

「grooming 很便宜」不代表可以忽略它，因為**它決定的不是成本，是你能往回看多遠**：

- 本機歷史查詢視窗是 **1 個 epoch**（約 3 分鐘前的版本，落在 20:05:38 這一點）。
- 想要「昨天此時的資料」？至少要讓 AHM 退到 24 小時前，也就是 `ALTER DATABASE DEFAULT SET HistoryRetentionTime = 86400`（需核准，且會保留更多刪除資料、增加 purge 前的磁碟佔用）。
- 想要「上週的 restore point」？除了 archive `LIMIT`，還要確認 communal storage 還保著那個 catalog 版本；本機最早的 checkpoint 版本是 1,734，比它更早的版本已經截斷。

換句話說，**epoch map 的大小是 O(1) 的，不是會爆的資源；被壓縮的是你的回溯能力。** 這次實測 `HistoryRetentionTime = 0` 下，`v_catalog.epochs` 永遠只會有 1 列左右——這是設計，不是故障。

---

## 十、常見錯誤與反模式

**1. 看到 `v_catalog.epochs` 只有一列就以為 catalog 壞了**

本機 1 列是 `AHM = LE = 665` 的正確結果；文件明講這張表列數會隨 commit 活動變動。要判斷健康，看的是 `SYSTEM` 的 `current_epoch / ahm_epoch / last_good_epoch` 三個關係（本機 666/665/665），不是看 `epochs` 有幾列。

**2. 把 `storage_containers.start_epoch` 當時間戳**

它是邏輯 epoch 編號（本機 10~665），拿去 `to_timestamp()` 會得到 1970-01-01。要轉時間得查 `v_catalog.epochs` 的 `epoch_close_time`，而太舊的編號早就不在表裡。

**3. 把 `HistoryRetentionEpochs = -1` 當成「保留最多歷史」**

`-1` 只是「不用 epoch 數修剪 epoch map」；真正決定 AHM 的是 `HistoryRetentionTime = 0`（預設），所以 AHM 仍貼著 current epoch。兩個都 -1 才是停用 purge 政策、保留所有歷史資料；只設 epochs = -1 不等於拓寬歷史視窗。

**4. 把 EON 的 `projection_checkpoint_epochs` 0 列當成壞掉**

官方文件寫這張表只適用 Enterprise Mode；本機 EON 0 列是預期。EON 要看的是 CPE 以外的那幾個里程碑與 `v_monitor.system`。

**5. 用 meta-function 跟資料表一起查**

```sql
=> SELECT s.current_epoch, get_current_epoch() FROM system s;
ERROR 6809:  Inappropriate usage of meta-function ("get_current_epoch")
```

`get_current_epoch()`、`get_ahm_epoch()` 這類只能在最外層 SELECT 單獨呼叫，不能混在 `FROM system` 的查詢裡；要一起看就分成兩段，或直接讀 `SYSTEM` 的欄位。

**6. 以為 restore point 存了就永久可還原**

本機沒有任何 archive/restore point（全 0 列）；就算有，restore point 依賴 communal storage 的 catalog 版本，而本機最早的 checkpoint 版本已經只到 1,734（目前 3,721）。把「有存 restore point」當成「任何時候都能回到那時」，在 catalog 版本被截斷後會失望。

---

## 十一、風險與建議

**現在就能做（唯讀、低風險）**

- 固定監控三個數字：`SELECT current_epoch, ahm_epoch, last_good_epoch FROM system;`。健康的預設組態是 current 比另外兩個多 1，且 AHM = LGE。
- 看 epoch 進度有沒有停：`SELECT max(start_timestamp) FROM v_monitor.transactions WHERE description ILIKE '%Manage Epoch%';` 本機每 3 分鐘一筆；若超過 10 分鐘沒有新紀錄，再查節點狀態與 `AdvanceAHMInterval`。
- 檢查 communal 是否同步：`v_catalog.catalog_truncation_status` 兩欄相等、`v_catalog.catalog_sync_state` 的 `sync_trailing_interval = 0`。
- 檢查 AHM 是否被東西卡住：`v_catalog.projections WHERE is_up_to_date = 'f'`（本機 0 列）、`AHMBackupManagement`（本機 0）。
- 歷史查詢先用 `AT EPOCH` 試邊界，不要直接假設 `AT TIME` 可以往前推很多；本機的答案是只能夠到最近一個 closed epoch。

**需要變更（要窗口、要核准）**

- `ALTER DATABASE DEFAULT SET HistoryRetentionTime = 86400;`：把歷史視窗拉到一天，代價是刪除資料在 purge 前會多佔磁碟，且 `v_catalog.epochs` 會變成逐 commit 成長（不再是 1 列）。官方的替代做法是用 `HistoryRetentionEpochs = N` 限定保留幾個 epoch，但兩者同時設定時 Time 優先。
- `MAKE_AHM_NOW()` / `SET_AHM_EPOCH()` / `SET_AHM_TIME()`：會人為推進 AHM，讓舊 epoch 立即不可查、刪除資料可被 purge；若節點有問題可能導致必須從頭恢復。本文沒有執行。
- 建立 archive 與 restore point（`CREATE ARCHIVE ... LIMIT N`、`SAVE RESTORE POINT TO ARCHIVE`）：要先有 archive、要規劃保留份數，本篇沒有執行。
- `CatalogSyncInterval`、`TruncationVersionLag` 等參數：影響全叢集同步與 Health Watchdog 行為，不在唯讀驗證範圍。

**明確未實測的部分**

1. 任何會改變 epoch／AHM／catalog 的操作（`MAKE_AHM_NOW`、`SET_AHM_EPOCH`、`ALTER DATABASE ... HistoryRetention*`、`CREATE ARCHIVE`、`SAVE/RESTORE FROM ARCHIVE`、`REMOVE RESTORE POINT`、`vbr` 備份還原）。
2. restore point 的實際還原流程與「catalog 版本被截斷後復原會失敗」的錯誤訊息——本機沒有 restore point，沒有資料可重現。
3. database snapshot 與 `SnapshotRetentionTime = 691200` 的實際過期行為——`v_monitor.database_snapshots` 0 列。
4. 上一次備份的 epoch 是否早於 AHM 的實際案例——本機 `v_monitor.database_backups` 0 列。
5. 單一 epoch 在大量並發寫入下的推進速度與 catalog 版本成長率——本機在觀測窗內沒有大量寫入，`catalog_sync_state.last_sync_at` 停在 `20:10:51 UTC`、版本停在 3,721。

---

## 十二、參考資料

- Vertica 25.4 Documentation — Epochs：<https://docs.vertica.com/25.4.x/en/admin/failure-recovery/epochs>
- Vertica 25.4 Documentation — Epoch life cycle：<https://docs.vertica.com/25.4.x/en/admin/failure-recovery/epochs/epoch-life-cycle>
- Vertica 25.4 Documentation — Managing epochs：<https://docs.vertica.com/25.4.x/en/admin/failure-recovery/epochs/managing-epochs>
- Vertica 25.4 Documentation — Configuring epochs：<https://docs.vertica.com/25.4.x/en/admin/failure-recovery/epochs/configuring-epochs>
- Vertica 25.4 Documentation — Epoch management parameters：<https://docs.vertica.com/25.4.x/en/sql-reference/config-parameters/epoch-management-parameters/>
- Vertica 25.4 Documentation — EPOCHS system table：<https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-catalog-schema/epochs/>
- Vertica 25.4 Documentation — PROJECTION_CHECKPOINT_EPOCHS：<https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-catalog-schema/projection-checkpoint-epochs/>
- Vertica 25.4 Documentation — Synchronizing metadata（EON）：<https://docs.vertica.com/25.4.x/en/eon/synchronizing-metadata>
- Vertica 25.4 Documentation — CATALOG_SYNC_STATE：<https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-catalog-schema/catalog-sync-state/>
- Vertica 25.4 Documentation — Save restore points（EON）：<https://docs.vertica.com/25.4.x/en/eon/revive-eon-db/in-db-restore-points/create-restore-points/>
- Vertica 25.4 Documentation — Setting a purge policy：<https://docs.vertica.com/25.4.x/en/admin/working-with-native-tables/removing-table-data/purging-deleted-data/setting-purge-policy/>
