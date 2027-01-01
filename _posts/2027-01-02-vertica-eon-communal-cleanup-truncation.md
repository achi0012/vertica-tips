---
layout: post
title: "EON 的 communal 清理與截斷狀態：為什麼 communal_cleanup_records 是 0 筆"
date: 2027-01-02 05:00:00 +0800
categories: vertica eon operations
tags: [vertica, eon, communal, cleanup, truncation, storage, operations]
description: "communal_cleanup_records 記的是 CLEAN_COMMUNAL_STORAGE 偵測到的洩漏 communal 檔，depot_fetch_queue 是暫態的下載佇列；2027-01-02 在 3 節點 eondb（Vertica v25.4.0-0、K-Safe=0）唯讀實查，兩張表都是 0 筆。v_catalog.catalog_truncation_status 有 1 列：current_catalog_version=3755、truncation_catalog_version=0，與官方「兩值相等才叫同步」的定義不同；v_monitor.communal_truncation_status 的 SELECT 多次超過 60 秒未回傳，只能確認系統目錄有 3 個 int 欄位，不能說它是 0 筆。"
image: /assets/images/og/vertica-eon-communal-cleanup-truncation-zh.png
faq:
  - q: "communal_cleanup_records 是 0 筆，代表 communal storage 沒有多餘檔案嗎？"
    a: "不代表。這張表只列 CLEAN_COMMUNAL_STORAGE 這類清理機制偵測到的洩漏檔；2027-01-02 實查 eondb 為 0 筆，只表示目前沒有被記錄的洩漏檔，不代表 S3 上每個物件都被核對過。本機沒有執行 CLEAN_COMMUNAL_STORAGE('false') 掃描，也沒有讀取 bucket 清單。"
  - q: "catalog_truncation_status 的兩個版本不一樣要怎麼看？"
    a: "官方定義是 current_catalog_version 與 truncation_catalog_version 相等才叫同步；本機 eondb 是 3755 與 0，並不相同。catalog_sync_state 三節點顯示 sync_catalog_version=-1、sync_trailing_interval=3756、last_sync_at=2000-01-01（哨兵值），但 check_cluster_health() 仍回 Healthy。本篇未執行 SYNC_CATALOG()，落差原因未確認。"
  - q: "depot_fetch_queue 是 0 筆，就代表 depot 沒有在工作嗎？"
    a: "不是。depot_fetch_queue 只列「目前正在等待下載到 depot」的檔案，是暫態佇列；本機 depot_files 有 1,976 個檔、1,439 個相異 storage_oid，storage_containers 共 11,987,598,320 bytes（11.99 GB），depot_fetches 另有 30 筆 2026-11-09 的歷史紀錄。"
  - q: "communal_truncation_status 到底有幾筆？"
    a: "2027-01-02 在 eondb（v25.4.0-0）多次 SELECT 都未在 60 秒內回傳（含 count(*)），因此拿不到列數，不能說它是 0 筆。EXPLAIN 可正常產生計畫並掃描 communal_truncation_status_p；system_columns 顯示 current_catalog_version、cluster_truncation_version、epoch 三個 int 欄位。"
  - q: "什麼時候要主動處理 communal 清理？"
    a: "25.4 官方文件列出的情境是節點故障、Enterprise→EON 遷移中斷、從備份還原物件，也用於清除 sandbox 產生的資料。流程是先用 CLEAN_COMMUNAL_STORAGE('false') 報告、再以 'true' 排入 reaper，必要時 FLUSH_REAPER_QUEUE() 立即刪除；全程需 superuser 與維護窗口。本機唯讀未執行。"
---

<!--
AI Summary: 2027-01-02 在 3 節點 EON 叢集 eondb（Vertica v25.4.0-0、K-Safe=0、4 shard）唯讀實查 communal 清理與截斷相關表：v_monitor.communal_cleanup_records 0 列、v_monitor.depot_fetch_queue 0 列、v_monitor.truncated_schemata 0 列、v_catalog.catalog_truncation_status 1 列（3755/0）、v_catalog.catalog_sync_state 三節點皆 sync_catalog_version=-1、sync_trailing_interval=3756、last_sync_at=2000-01-01；v_monitor.communal_truncation_status 的 SELECT 多次超過 60 秒未回傳，無法取得列數（EXPLAIN 可解析，system_columns 有 3 個 int 欄位）。depot_uploads 累計 2,924 筆 COMPLETED、77,005,926,489 bytes，depot_evictions 978 筆（all DROP OBJECT、64,963,631,143 bytes），depot_fetches 30 筆（2026-11-09、fetch_time_ms 0–3）；depot_files 1,976 檔、storage_containers 1,448 列 / 1,438 oids / 11,987,598,320 bytes。check_cluster_health() 回 Healthy，但 Health Watchdog 只擋非 superuser，且 CTV 與 current catalog version 不同。全程唯讀，未執行 CLEAN_COMMUNAL_STORAGE、FLUSH_REAPER_QUEUE 或 SYNC_CATALOG。
AI Keywords: Vertica, EON, communal storage, communal_cleanup_records, communal_truncation_status, catalog_truncation_status, catalog sync, CTV, reaper, CLEAN_COMMUNAL_STORAGE, depot_fetch_queue, eondb, 25.4
-->
<!--more-->

---

## 一、結論先行

如果你在 EON 的健康檢查清單裡看到這四張表，很容易得到一個錯誤結論：「全部 0 筆，所以 communal storage 很乾淨」。2027-01-02 在 `eondb`（3 節點、K-Safe=0、4 個 shard、Vertica **v25.4.0-0**）唯讀實查的結果比較複雜：

- **`v_monitor.communal_cleanup_records` = 0 列**。它記錄的是 `CLEAN_COMMUNAL_STORAGE` 這類清理機制偵測到的「洩漏 communal 檔」，不是目前 bucket 的檔案清單，也不是每次清理都會留下成功紀錄。
- **`v_monitor.depot_fetch_queue` = 0 列**。它只顯示當下正在等待下載到 depot 的檔案，是暫態狀態；0 列不代表沒有 fetch 過，`v_monitor.depot_fetches` 就有 30 筆 2026-11-09 的歷史紀錄。
- **`v_catalog.catalog_truncation_status` = 1 列，`current_catalog_version = 3755`、`truncation_catalog_version = 0`**。官方文件說兩值相等才叫「catalog 已同步到 communal」；本機並不相同。
- 搭配的 **`v_catalog.catalog_sync_state`** 三個節點都是 `sync_catalog_version = -1`、`sync_trailing_interval = 3756`、`last_sync_at = 2000-01-01 00:00:00+00`（明顯是哨兵值）；`check_cluster_health()` 卻仍回 `Cluster State: Healthy.`。
- **`v_monitor.communal_truncation_status` 無法在 60 秒內查完**。`count(*)` 也一樣；三次以上的 SELECT 都以 client timeout 收場，所以**不能說它是 0 筆**——只能說本次沒有取得任何資料列。`system_columns` 確認它有三個 `int` 欄位：`current_catalog_version`、`cluster_truncation_version`、`epoch`。
- 名字很容易騙人的是 **`v_monitor.truncated_schemata`（0 列）**：它記錄的是「還原時 schema 名稱超過 128 字元被截短」的對照，不是 catalog truncation 事件。

一句話：**這四張表各自回答不同問題；0 筆是一種答案，但只有在你確定它記錄的是什麼、何時會寫入，才有資格把 0 筆當成健康訊號。**本機最值得追的其實不是那三個 0，而是 `catalog_truncation_status` 的 3755 與 0，以及無法查詢的 `communal_truncation_status`。

![EON communal 清理與截斷相關表的相對位置：上層為 communal/depot 與 reaper 流程，下層四張表在 2027-01-02 實查為 0 筆、1 筆與查詢超時]({{ '/assets/images/communal-cleanup-lifecycle.svg' | relative_url }}){: loading="lazy" }

---

## 二、實測環境

| 項目 | 實查值 |
|---|---|
| 資料庫 | `eondb`（EON），Vertica Analytic Database **v25.4.0-0** |
| 節點 | 3 個：`v_eondb_node0001`–`0003`（10.89.10.11–13），全 `UP`、`is_primary = t`、`is_readonly = f` |
| K-Safe / Shard | **0**；4 個 shard（`replica` + `segment0001`–`segment0003`），訂閱 6 筆（replica 3、三個 segment 各 1） |
| Epoch | `current_epoch = 671`、`ahm_epoch = 670`、`last_good_epoch = 670`；`v_catalog.epochs` 只有 1 列（epoch 670，close 時間 2026-12-15 10:05:38 UTC） |
| 本地物件 | `v_monitor.storage_containers` 1,448 列（1,438 個相異 `storage_oid`）、`1,099,952,582` 列、`11,987,598,320` bytes（11.99 GB） |
| Depot 上限 | `storage_locations`：每節點 `max_size = 566,381,859,840` bytes（527.48 GiB）、`disk_percent = 60%` |
| Communal | `s3://verticadb/eondb`（`location_usage = DATA`、`has_catalog = t`） |
| 測試物件 | **無**；全程唯讀，未執行 DDL/DML、`CLEAN_COMMUNAL_STORAGE`、`FLUSH_REAPER_QUEUE`、`SYNC_CATALOG` 或任何設定變更 |
| 時間／工具 | 2027-01-02 05:00–05:20（Asia/Taipei）；`/usr/bin/python3 ~/.hermes/scripts/sched/connect_eondb.py --sql "…"` |

```sql
=> SELECT version();
 Vertica Analytic Database v25.4.0-0

=> SELECT node_name, node_address, node_state, is_primary, is_readonly
   FROM v_catalog.nodes ORDER BY node_name;
      node_name      | node_address | node_state | is_primary | is_readonly
---------------------+--------------+------------+------------+-------------
 v_eondb_node0001    | 10.89.10.11  | UP         | t          | f
 v_eondb_node0002    | 10.89.10.12  | UP         | t          | f
 v_eondb_node0003    | 10.89.10.13  | UP         | t          | f
```

> 本篇所有數字都來自 2027-01-02 的查詢。`eondb` 是共用叢集，全程只做 SELECT；官方行為與設定名稱以 25.4 文件為準，沒有在生產叢集驗證變更動作。

---

## 三、核心原理：四張表在哪個位置

### 3.1 先分清「資料清理」與「catalog 截斷」

EON 有兩條完全不同的路：

1. **資料檔清理**：資料寫入後存在 communal（本機是 `s3://verticadb/eondb`），本機 depot 是快取。物件過期、被刪除或不再使用時，由 reaper 服務刪除 communal 檔案；若清理機制漏掉，才會有 `CLEAN_COMMUNAL_STORAGE` 與 `communal_cleanup_records` 這條補救路徑。
2. **catalog 同步與截斷**：catalog 放在 communal，節點定期把 catalog 同步上去（`CatalogSyncInterval`，本機 5 分鐘）；`catalog_truncation_status` 比較目前版本與最後同步的 CTV（catalog truncation version）。`communal_truncation_status` 則是在「catalog truncation 事件」發生時顯示叢集狀態。

這兩條路的觀測表不能互換，也不能用同一組數字推論。

### 3.2 各表的功能與本機狀態

| 系統表 | 文件定義（25.4） | 欄位 | 本機 2027-01-02 |
|---|---|---|---|
| `v_monitor.communal_cleanup_records` | 列出被 Vertica 視為「洩漏」的 communal 檔；是偵測到應刪除、但正常清理機制漏掉的檔案 | `detection_timestamp`、`location_path`、`file_name`、`size_in_bytes`、`queued_for_delete` | **0 列** |
| `v_monitor.depot_fetch_queue` | 「Files currently in the fetch queue of the Depot」：當下在 fetch 佇列中的檔案 | `node_name`、`sal_storage_id`、`transaction_id`、`source_file_name`、`destination_file_name`、`submission_time`、`arrival_time` | **0 列** |
| `v_catalog.catalog_truncation_status` | communal 上 catalog 有多新；兩版本相等才叫 up to date；CTV 是 crash/shutdown/hibernation 後 revive 會用的版本 | `current_catalog_version`、`truncation_catalog_version` | **1 列：3755 \| 0** |
| `v_monitor.communal_truncation_status` | catalog truncation 事件時叢集狀態；25.4 文件列兩個 VARCHAR 欄位 | 實際 `system_columns`：`current_catalog_version`、`cluster_truncation_version`、`epoch`，皆 `int` | **查詢超時，未取得列數** |
| `v_monitor.truncated_schemata`（名稱陷阱） | 還原時因名稱超過 128 字元而被截短的 schema 原名 | `restore_time`、`session_id`、`user_id`、`user_name`、`transaction_id`、`original_schema_name`、`new_schema_name` | **0 列** |

另外，`v_catalog.archives`、`archive_restore_points`、`archive_restores`、`archive_restored_schemata`、`archive_restored_tables` 全部 0 列；這與 `truncated_schemata` 的 0 列一致，但兩者理由不同：前者代表本機沒有任何封存／還原點，後者只在還原的 schema 名稱超長時才會有列。

### 3.3 為什麼會是 0 筆

- **沒被觸發**：`communal_cleanup_records` 只在清理機制偵測到洩漏檔時才有資料；本機沒有執行過 `CLEAN_COMMUNAL_STORAGE` 掃描，也沒有節點故障、遷移中斷或備份還原事件可觸發。
- **暫態表的正常空值**：`depot_fetch_queue` 是「現在正在排隊」的清單，查詢當下沒有 fetch 在途就是 0 列；歷史要看 `depot_fetches`。
- **沒有還原事件**：`archives` 等五張表皆 0 列，沒有 restore point；`truncated_schemata` 自然不會有列（而且即使有還原，也要 schema 名稱超長才會寫入）。
- **文件沒有保證保留期**：25.4 文件對 `communal_cleanup_records` 的列保存多久沒有明說。因此 0 列只能解讀為「這張表目前沒有紀錄」，不能升級成「從來沒有洩漏」或「目前 communal 沒有孤兒檔」。這張表不是審計帳本。

### 3.4 清理路徑與 catalog 截斷的實際機制

文件描述的清理流程是：

```sql
-- 僅為文件語法示意，本篇未執行（需 superuser 且會變更 communal）
SELECT CLEAN_COMMUNAL_STORAGE('false');  -- 掃描並報告多餘檔案，不排入刪除
SELECT CLEAN_COMMUNAL_STORAGE('true');   -- 排入 reaper 佇列，結果寫入 communal_cleanup_records
SELECT FLUSH_REAPER_QUEUE();             -- 立即刪除已標記檔案（可選）
```

- `CLEAN_COMMUNAL_STORAGE` 會掃描所有 communal storage locations；文件列出的適用情境有：**節點故障、Enterprise→EON 遷移中斷、從備份還原物件**；移除 sandbox 時也會用到。權限是 **superuser**。
- `true`（文件標示為預設）把檔案加入 reaper 佇列後立即回傳；reaper 會自動刪除，`FLUSH_REAPER_QUEUE` 則可同步刪除。
- `FileDeletionServiceInterval` 本機實查 **60 seconds**、`DelayForDeletes` **0**（刪除 communal 前先刪 depot，0 表示不再延遲）、`ReaperCleanUpTimeoutAtShutdown` **300 秒**。
- catalog 同步：`CatalogSyncInterval` 本機實查 **5 minutes**；`TruncationVersionLag` **500**（commit version 與 truncation version 的差，超過就觸發 catalog sync；0 停用）。Health Watchdog 文件說它會追蹤這個 lag，必要時擋下**非 superuser** 的 DDL/DML，但本機以 `dbadmin` 查詢，所以我們沒有被擋樣本。

---

## 四、Step-by-step 實測

### 4.1 三張表的列數

```sql
=> SELECT 'communal_cleanup_records' AS source, count(*) AS rows,
          coalesce(sum(size_in_bytes),0) AS bytes
   FROM v_monitor.communal_cleanup_records
   UNION ALL SELECT 'depot_fetch_queue', count(*), 0 FROM v_monitor.depot_fetch_queue
   UNION ALL SELECT 'truncated_schemata', count(*), 0 FROM v_monitor.truncated_schemata
   ORDER BY 1;
         source          | rows | bytes
-------------------------+------+-------
 communal_cleanup_records |    0 |     0
 depot_fetch_queue        |    0 |     0
 truncated_schemata       |    0 |     0

=> SELECT count(*) FROM v_monitor.depot_fetches;
 30
=> SELECT count(*) FROM v_catalog.catalog_truncation_status;
 1
```

相關的封存表全部是 0：

```sql
archives = 0; archive_restore_points = 0; archive_restores = 0;
archive_restored_schemata = 0; archive_restored_tables = 0
```

### 4.2 欄位要查 `system_columns`

`v_catalog.columns` 查這些系統表回 0 列；本次改用 `system_columns`：

```sql
=> SELECT table_schema, table_name, column_name, data_type
   FROM v_catalog.system_columns
   WHERE table_name IN ('communal_cleanup_records','communal_truncation_status',
     'catalog_truncation_status','truncated_schemata','depot_fetch_queue')
   ORDER BY table_schema, table_name, ordinal_position;
```

實際得到的重點：

| table_name | 欄位（schema） |
|---|---|
| `communal_cleanup_records` | `detection_timestamp` timestamptz、`location_path` varchar(8192)、`file_name` varchar(8192)、`size_in_bytes` int、`queued_for_delete` boolean |
| `communal_truncation_status` | `current_catalog_version` int、`cluster_truncation_version` int、`epoch` int |
| `catalog_truncation_status` | `current_catalog_version` int、`truncation_catalog_version` int |
| `truncated_schemata` | `restore_time` timestamptz、`session_id` varchar(128)、`user_id` int、`user_name` varchar(128)、`transaction_id` int、`original_schema_name` varchar(128)、`new_schema_name` varchar(128) |
| `depot_fetch_queue` | `node_name` varchar(128)、`sal_storage_id` varchar(48)、`transaction_id` int、`source_file_name` varchar(128)、`destination_file_name` varchar(128)、`submission_time` timestamptz、`arrival_time` timestamptz |

注意：25.4 官方文件把 `communal_truncation_status` 的前兩欄寫成 VARCHAR，但本機 `system_columns` 實查三個欄位都是 int（且多一個 `epoch`）。這類系統表以本機 catalog 回報為準。

### 4.3 catalog 同步狀態是本篇最奇怪的數字

```sql
=> SELECT current_catalog_version, truncation_catalog_version,
          current_catalog_version - truncation_catalog_version AS lag
   FROM v_catalog.catalog_truncation_status;
 current_catalog_version | truncation_catalog_version | lag
-------------------------+----------------------------+------
                    3755 |                          0 | 3755

=> SELECT node_name, sync_catalog_version, earliest_checkpoint_version,
          sync_trailing_interval, last_sync_at
   FROM v_catalog.catalog_sync_state ORDER BY node_name;
      node_name      | sync_catalog_version | earliest_checkpoint_version | sync_trailing_interval |      last_sync_at
---------------------+----------------------+-----------------------------+------------------------+------------------------
 v_eondb_node0001    |                   -1 |                           4 |                   3756 | 2000-01-01 00:00:00+00
 v_eondb_node0002    |                   -1 |                          15 |                   3756 | 2000-01-01 00:00:00+00
 v_eondb_node0003    |                   -1 |                          15 |                   3756 | 2000-01-01 00:00:00+00

=> SELECT check_cluster_health();
 Cluster State: Healthy.

=> SELECT count(*) FROM v_monitor.health_watchdog_blocked_transactions;
 0
```

怎麼讀這些數字：

- 依 `CATALOG_TRUNCATION_STATUS` 文件，兩版本**相等**才叫「catalog on communal storage 是最新的」；本機 `3755 ≠ 0`。CTV 是叢集在 crash、shutdown 或 hibernation 後 revive 時使用的版本。
- `CATALOG_SYNC_STATE` 文件說它顯示每個節點最後同步的版本與時間；本機 `sync_catalog_version = -1`、`last_sync_at` 是 2000-01-01 00:00:00+00 的哨兵值，`sync_trailing_interval = 3756`。
- 相關參數都是預設：`CatalogSyncInterval = 5 minutes`、`TruncationVersionLag = 500`、`HistoryRetentionEpochs = -1`、`EpochMapInterval = 180`。`v_catalog.epochs` 只有 1 列（epoch 670，2026-12-15 10:05:38 UTC），節點最後一次 UP 也是 2026-12-15 19:01:15 UTC。
- 但是 `check_cluster_health()` 回 Healthy，`health_watchdog_blocked_transactions` 0 列。文件又說 Health Watchdog 只擋**非 superuser** 的命令；本次連線是 `dbadmin`（superuser），所以「沒被擋」不能當成健康證明。
- **本篇沒有執行 `SYNC_CATALOG()`，所以無法判斷這個落差是測試叢集的寫入歷程造成、是顯示語意不同、還是真的尚未同步。**可以確定的是：如果明天就要把這個叢集關掉再 revive，依文件 CTV 是 revive 的依據，值班人員不應該忽略 3755/0 這個結果。

### 4.4 `communal_truncation_status` 不是 0 筆，而是查不出來

先確認物件存在、欄位在 catalog 裡：

```sql
=> EXPLAIN SELECT * FROM v_monitor.communal_truncation_status;
-- 計畫（節錄）：
-- StorageUnionStep: communal_truncation_status_p
--   Unc: Integer(8) / Unc: Integer(8)
-- ScanStep: communal_truncation_status_p
--   current_catalog_version / cluster_truncation_version
```

實際 SELECT 的結果：

| 嘗試 | 查詢 | client timeout | 結果 |
|---|---|---|---|
| 1 | `select count(*) from v_monitor.communal_truncation_status` | 8 秒（預設） | 未回傳，client 端 timeout（wall 8.24 秒） |
| 2 | `select * from v_monitor.communal_truncation_status limit 3` | 8 秒 | 未回傳 |
| 3 | `select count(*) from v_monitor.communal_truncation_status`（另一入口 3533） | 8 秒 | 未回傳 |
| 4 | `select current_catalog_version, cluster_truncation_version from v_monitor.communal_truncation_status` | 60 秒 | 未回傳 |

因此本節的正確寫法是：**欄位查得到、EXPLAIN 有計畫、但 SELECT 在本機 25.4.0-0 沒有回傳任何資料列，無法判定列數。**先前驗證筆記寫「查無資料，需再次確認」，再次確認的結論就是「不是 0 筆，是查不出來」。

還有一個運維上要注意的副作用：client timeout 後，這些語句仍以 active statement 留在 `v_monitor.sessions`；嘗試送 `CLOSE_SESSION`／`INTERRUPT_STATEMENT` 後，截稿前仍可看到它們。**在共用叢集上不要用短 timeout 反覆重試這張表**；正式環境要查，先安排維護窗口，並考慮在可控 session 生命週期下執行。本次沒有重啟叢集，也沒有再製造更多查詢。

### 4.5 depot 與上傳帳本：有資料的表才看得出生命週期

| 表 | 本機實查 |
|---|---|
| `v_monitor.depot_files` | 1,976 個檔、1,439 個相異 `storage_oid`、3 個節點 |
| `v_monitor.storage_containers` | 1,448 列、1,438 個相異 oid、1,099,952,582 列、11,987,598,320 bytes |
| `v_monitor.depot_uploads` | 2,924 筆全部 `COMPLETED`，合計 77,005,926,489 bytes；時間 2026-11-09 07:31:24 → 2026-12-15 10:05:38 UTC；**近 7 日 0 筆** |
| `v_monitor.depot_evictions` | 978 筆全部 `DROP OBJECT`，合計 64,963,631,143 bytes；時間 2026-11-09 07:31:24 → 2026-12-12 22:25:51 UTC |
| `v_monitor.depot_fetches` | 30 筆，全在 2026-11-09 07:31:24–13:50:00；`fetch_time_ms` 0–3 ms；`wait_time_ms`、`response_time_ms` 等欄位為 NULL |

```sql
=> SELECT status, count(*) AS n, sum(file_size_bytes) AS bytes,
          min(start_time) AS first_ts, max(start_time) AS last_ts
   FROM v_monitor.depot_uploads GROUP BY 1;
   status  |  n   |     bytes     |            first_ts            |            last_ts
-----------+------+---------------+--------------------------------+-------------------------------
 COMPLETED | 2924 | 77005926489   | 2026-11-09 07:31:24.154172+00  | 2026-12-15 10:05:38.046023+00

=> SELECT count(*) AS n, coalesce(sum(file_size_bytes),0) AS bytes
   FROM v_monitor.depot_uploads WHERE start_time > now() - interval '7 day';
 0 | 0
```

這三張有資料的表把 depot 的角色講得很清楚：`depot_uploads` 是「把檔案從 depot 上傳到 communal」的歷史帳本，`depot_evictions` 是「被清出 depot」的歷史帳本，`depot_fetches` 是「從 communal 拉回 depot」的歷史；`depot_fetch_queue` 只有這條路的**當下佇列**。

---

## 五、成本與容量分析：communal 的帳不能只看 DB

### 5.1 三個大小要分開

| 項目 | 本機數據 | 怎麼解讀 |
|---|---|---|
| 目前 local depot 物件 | `storage_containers` 合計 **11,987,598,320 bytes（11.99 GB）** | 三個節點的 depot 實際持有；每節點約 4.0 GB |
| 三個 depot 的容量上限 | 每節點 `566,381,859,840` bytes（527.48 GiB），三節點合計 **1,699,145,579,520 bytes** | 目前佔用 **0.71%**，depot 空間非常寬裕 |
| communal 上的歷史寫入 | `depot_uploads` 累計 **77,005,926,489 bytes（77.0 GB）** | 是「有上傳過的檔案」累計，**不是目前 bucket 用量**；而且 2026-12-15 後就沒有新上傳 |
| communal 目前總用量 | **未量測** | DB 內沒有這個數字；需要在物件儲存端查 bucket（本次沒有讀取 bucket 清單） |
| 可回收洩漏容量 | `communal_cleanup_records` 為 0 列 → 記錄到的可回收 bytes = 0 | 只代表沒有紀錄，不代表 bucket 沒多餘檔案 |

### 5.2 為什麼 0 列不能當 bucket 用量證明

- `communal_cleanup_records.size_in_bytes` 只在偵測到洩漏時才有值；要得到「可回收容量」必須先跑 `CLEAN_COMMUNAL_STORAGE('false')` 掃描，或由維運在 bucket 端對帳。
- 文件提醒：`queued_for_delete = true` 的檔案可能還沒被刪；下次再呼叫 `CLEAN_COMMUNAL_STORAGE` 會把仍未刪的檔案再回報一次。所以如果真的出現資料，不能直接 `sum(size_in_bytes)` 當不重複容量，至少要用 `location_path + file_name` 去重，或只看最新 `detection_timestamp`。
- `v_monitor.disk_storage` 是檔案系統層級（本機各節點 CATALOG/DATA 路徑共用同樣的 used/free），不能拿來估 communal bucket 或 depot 用量；先前站上其他文章已實測過同一現象。

---

## 六、常見錯誤與反模式

1. **把 0 列當成「communal 沒有多餘檔案」**：`communal_cleanup_records` 是「偵測到洩漏」的結果，不是 bucket 清單；本機沒有掃描就沒有資料。要證明乾淨，得跑 dry-run 或在 bucket 端對帳。
2. **把 `depot_uploads` 的累計 bytes 當成目前 communal 用量**：本機累計 77.0 GB，但近 7 日上傳是 0，local depot 現在只有 11.99 GB；三個數字是三種不同觀察面。
3. **把 `communal_truncation_status` 當成「查無資料」**：本次多次查詢都卡到 client timeout；「沒有回傳」與「回傳 0 列」是兩件事，不能寫成 0 筆。
4. **用名稱猜 `truncated_schemata` 的用途**：它是 restore 時 schema 名稱超過 128 字元被截短的對照，不是 catalog truncation；同樣地，`communal_truncation_status` 是 truncation 事件狀態，不是洩漏檔清單，兩者別混。
5. **認為 `catalog_truncation_status` 一定相等**：官方 25.4 文件明說兩版本相等才算 up to date；本機實查是 3755 與 0。把它當成「有 1 列就正常」會漏掉這個訊號。
6. **查系統表欄位卻查 `v_catalog.columns`／`v_catalog.tables`**：本次 `v_catalog.columns` 查這些系統表回 0 列，要查 `v_catalog.system_columns`；系統表清單在 `system_tables`，不是在 `v_catalog.tables`。
7. **在忙時段直接 `SELECT * FROM v_monitor.communal_truncation_status`**：本機連 `count(*)` 都不回，client timeout 後 statement 還留在 sessions；養成先 EXPLAIN、設定可控的 client timeout／查詢窗口的習慣。
8. **沒有區分 health 是對誰說的**：Health Watchdog 文件說只擋非 superuser；用 dbadmin 看到 Healthy、blocked 0，不代表一般使用者沒被擋。

---

## 七、風險與建議

### 現在就能做（唯讀／低風險）

- **把三張表放進每日巡檢**（以下 SQL 已實測可跑）：

```sql
SELECT 'communal_cleanup_records' AS source, count(*) AS rows,
       coalesce(sum(size_in_bytes),0) AS bytes
FROM v_monitor.communal_cleanup_records
UNION ALL SELECT 'depot_fetch_queue', count(*), 0 FROM v_monitor.depot_fetch_queue
UNION ALL SELECT 'truncated_schemata', count(*), 0 FROM v_monitor.truncated_schemata
ORDER BY 1;

SELECT current_catalog_version, truncation_catalog_version,
       current_catalog_version - truncation_catalog_version AS lag
FROM v_catalog.catalog_truncation_status;

SELECT node_name, sync_catalog_version, earliest_checkpoint_version,
       sync_trailing_interval, last_sync_at
FROM v_catalog.catalog_sync_state ORDER BY node_name;
```

- **告警門檻建議**：
  - `communal_cleanup_records` 出現列，特別是 `queued_for_delete = f` 或累計 bytes 持續變大 → 人工檢視 `location_path`、`file_name`、`detection_timestamp`，必要時安排清理。
  - `depot_fetch_queue` 連續多次巡檢都 > 0 → 檢查 depot 是否太滿、或蒸發／載入負載是否異常（本機目前 0）。
  - `catalog_truncation_status` 兩版本不相等，或 `sync_catalog_state.last_sync_at` 停在 2000-01-01 哨兵值 → 這正是本機現在的狀態；不要因為 `check_cluster_health()` Healthy 就忽略，應排入檢查（特別是計畫性 shutdown 前）。
  - `truncated_schemata` 有列 → 只在還原時出現，可核對 schema 名稱是否被改；本機 0。
- **維護前先看 CTV，不要看節點數**：依文件，CTV 決定了 crash/shutdown/hibernation 後 revive 使用的 catalog 版本；正式關機或搬遷前，至少記錄 `catalog_truncation_status` 與 `catalog_sync_state` 的值。
- **不要對共用叢集反覆查 `communal_truncation_status`**：本機實測會卡住並留下 session；查詢前先約窗口。

### 需要變更（要窗口／要核准，本機未實測）

- **洩漏檔清理流程（superuser）**：先用 `SELECT CLEAN_COMMUNAL_STORAGE('false');` 只報告，確認 `Total leaked files` 與 `Total size` 後，再以 `'true'` 排入 reaper，查 `communal_cleanup_records` 的 `queued_for_delete`；需要立即刪除時 `SELECT FLUSH_REAPER_QUEUE();`。本機唯讀沒有執行。
- **把 catalog 同步補上**：若確認 CTV 落差不是預期狀態，可依 25.4 文件執行 `SELECT SYNC_CATALOG();`（它會把 catalog 同步到 communal）；執行前先與團隊確認這是維護動作，不是在唯讀巡檢裡做。本機未執行，3755/0 的原因仍未確認。
- **移除 sandbox 後的清理**：文件流程是先移除 active sandbox、刪除 communal 上 `metadata/<sandbox>` 路徑，再 `CLEAN_COMMUNAL_STORAGE`；本機沒有 sandbox，未實測。
- **調整清理參數**：`FileDeletionServiceInterval`（本機 60 秒）、`DelayForDeletes`（0）、`ReaperCleanUpTimeoutAtShutdown`（300 秒）都在預設值；只有在容量或 shutdown 時間有明確需求時才改，且要空窗與回滾計畫。
- **真正驗證 truncation 事件**：需要在可丟棄叢集上做 crash/revive 或還原演練，才能看到 `communal_truncation_status` 有資料時的樣子；本機不允許變更，因此這張表的查詢行為（為什麼 SELECT 卡住）沒有進一步根因，只記錄現象。

---

## 八、參考資料

- Vertica 25.4 Documentation — COMMUNAL_CLEANUP_RECORDS  
  https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-monitor-schema/communal-cleanup-records/
- Vertica 25.4 Documentation — COMMUNAL_TRUNCATION_STATUS  
  https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-monitor-schema/communal-truncation-status/
- Vertica 25.4 Documentation — CATALOG_TRUNCATION_STATUS  
  https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-catalog-schema/catalog-truncation-status/
- Vertica 25.4 Documentation — CATALOG_SYNC_STATE  
  https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-catalog-schema/catalog-sync-state/
- Vertica 25.4 Documentation — TRUNCATED_SCHEMATA  
  https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-monitor-schema/truncated-schemata/
- Vertica 25.4 Documentation — CLEAN_COMMUNAL_STORAGE  
  https://docs.vertica.com/25.4.x/en/sql-reference/functions/management-functions/eon-functions/clean-communal-storage/
- Vertica 25.4 Documentation — Synchronizing metadata（CatalogSyncInterval、SYNC_CATALOG、CATALOG_SYNC_STATE 與 CATALOG_TRUNCATION_STATUS）  
  https://docs.vertica.com/25.4.x/en/eon/synchronizing-metadata
- Vertica 25.4 Documentation — Health Watchdog（Truncation Version Lag、WatchdogTimeoutInterval、只擋非 superuser）  
  https://docs.vertica.com/25.4.x/en/admin/monitoring/health-watchdog/
- Vertica 25.4 Documentation — Eon Mode parameters（DelayForDeletes、FileDeletionServiceInterval、ReaperCleanUpTimeoutAtShutdown、CatalogSyncInterval）  
  https://docs.vertica.com/25.4.x/en/sql-reference/config-parameters/eon-parameters
