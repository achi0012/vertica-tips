---
layout: post
title: "Vertica 25.4 → 26.x 升級 SOP：前置檢查、執行順序與回滾條件"
date: 2026-12-01 05:00:00 +0800
categories: vertica operations
tags: [vertica, upgrade, 26.x, operations, rollback, catalog, sop]
description: "升級不是打一條 install_vertica 就結束，而是四個閘門：路徑確認、前置檢查、停機執行、升級後驗證。本文把 25.4 → 26.x 拆成可逐條核對的 SOP，所有能用 SQL 查的檢查項都附上在 v25.4.0-0 實跑過的語句與輸出；升級本身需要維護窗口，因此只做到檢查與文件步驟，沒有在本機執行。"
image: /assets/images/og/vertica-upgrade-26x-sop-zh.png
faq:
  - q: "Vertica 25.4 可以直接升級到 26.2 嗎？"
    a: "可以。官方文件寫明自 12.0.x 起，可從現行版本直接升級到最新版、跳過中繼版本；但整個資料庫必須先停止，升級期間沒有滾動上升這回事。"
  - q: "升級窗口要留多久？"
    a: "官方給的速率是 catalog 記憶體每 20 GB 需 1–2 小時。本機 metadata pool 實測 137,165 KB（0.131 GB），線性外推只要 0.4–0.8 分鐘；但窗口通常由備份、套件安裝與驗證主導，不是 catalog 轉換。"
  - q: "升級前最該先看哪個數字？"
    a: "catalog 記憶體與磁碟餘量。本機 resource_pool_status 的 metadata pool 是 137,165 KB，官方要求約 3 倍記憶體（約 402 MB）；/opt/data 所在檔案系統剩 206,391 MB（22%）。"
  - q: "升級失敗可以降回 25.4 嗎？"
    a: "Vertica 不支援降版。回滾的做法是重裝舊版 RPM，再從升級前的完整備份還原；所以備份與舊版套件必須在動手前就準備好。"
  - q: "EON 資料庫升級有什麼不同？"
    a: "資料在 communal storage，升級不動 communal 的資料檔，但備份不等於只備 catalog：vbr 全備仍會複製 ROS 物件，只有 in-db restore point 是 catalog 層級。本機 eondb 是 3 節點、K-Safe=0、4 個 shard，且目前沒有任何 restore point，升級前應先建立。"
---

<!--
AI Summary: 以 v25.4.0-0 單節點 testdb 實跑 15 項升級前置檢查（版本、K-Safe、授權、catalog 記憶體、磁碟、ROS、delete vectors、失敗載入、UDx、聚合 projection），並整理 25.4 → 26.1/26.2 的官方升級順序、EON 差異與回滾條件；升級本身未執行。
AI Keywords: Vertica 升級, 25.4, 26.1, 26.2, install_vertica, update_vertica, catalog, rollback, EON, SOP
-->
<!--more-->

## 先講結論

升級失敗最常見的原因不是套件裝不起來，而是「裝起來了，但沒人知道該驗什麼、什麼時候該放棄」。把 25.4 → 26.x 拆成四個閘門，每個閘門都有可執行的判準：

1. **路徑閘門**：確認來源版本在支援範圍、目標版本選對（26.1、26.2、LTS 的差別）。
2. **前置閘門**：catalog 記憶體、磁碟、ROS、delete vector、失敗載入、UDx 相容性。
3. **執行閘門**：停機、解安裝加值套件、換 RPM、`update_vertica`、啟動。
4. **回滾閘門**：什麼現象出現時不再往下修，直接重裝舊版並還原。

本文的 SQL 全部在 `v25.4.0-0` 實跑；**升級動作本身沒有執行**，那一段逐字對照官方 26.1 文件，並標明「未執行」。

## 實測環境

| 項目 | 值 |
|---|---|
| 資料庫 | 本機 `testdb`，Vertica Analytic Database **v25.4.0-0** |
| build | `v25.4.0-0-ff72226db9584d058d44cac4c161a7ec5a0505b7` |
| 節點 | 1 節點（`v_testdb_node0001`），K-Safe=0 |
| 規模 | 479 張使用者表、486 筆 projection 列、1,459 個 ROS container、15.07 億列 |
| 授權 | Community Edition，1TB，node_restriction=3，強制大小上限 |
| 作業系統 | Ubuntu 26.04.1 LTS，kernel 7.0.0-42-generic |
| 對照叢集 | EON `eondb`：3 節點、K-Safe=0、4 shards、總資料 11.16 GiB |

授權稽核量到的資料庫大小是 **279,826,508,376 bytes（279.8 GB，1TB 上限的 25.45%）**，這是 2026-12-01 00:04 那一輪稽核的 `Total` 列。

![升級四道閘門：路徑、前置檢查、停機執行、驗證，任一驗證失敗則回滾]({{ '/assets/images/upgrade-gates.svg' | relative_url }}){: loading="lazy" }

## 一、路徑閘門：25.4 能升到哪裡

### 可以直達，但要知道「直達」的代價

官方《Upgrading Vertica》開頭寫得很清楚：**自 12.0.x 起，可以從現行版本直接升級到最新版，跳過中繼版本**。所以 25.4 → 26.2 不需要先經過 26.1。

但「不用經過中繼版本」不等於「不用測試」。升級流程要求先停掉整個資料庫：

```text
1. 完整備份
2. admintools 停止資料庫
3. 解安裝加值套件（例如 vertica-R-lang）
4. rpm -Uvh / dpkg -i 新版伺服器套件（單一節點）
5. update_vertica --rpm/--deb（帶原本的 install_opts）
6. 啟動資料庫，啟動程序會自動轉換 catalog
7. 手動啟動沒起來的節點
8. 再做一次備份
```

資料庫是停著的，所以 K-Safe 再多也不會讓升級變成滾動升級。K-Safe 的價值在升級**之前**：如果你在升級前一週掉了一個節點，還能活著等維護窗口；升級當下，全部節點一起停。

### 目標版本怎麼選（2026-12-01 查詢）

| 版本 | 發布日 | 維護到 | 性質 |
|---|---|---|---|
| 25.4 | 2025-10-17 | 2028-10-31 | 現行版本 |
| 26.1 | 2026-01-29 | 2029-02-28 | 引擎更新 |
| 26.2 | 2026-04-28 | 2029-04-30 | 引擎更新，目前最新 |
| 26.3 | 2026-09-09 | 2027-09-09 | **只更新 MCP Server 與 Management Console，不動引擎** |

官方 lifecycle 頁面（2026-10-16 更新）說明新的節奏：`.2` 是 Innovation release（含引擎，支援兩年）、`.4` 是 LTS（含引擎，支援五年）、`.3` 這類單數版只更新周邊元件。查詢當日表上最新只列到 26.3，**26.4 LTS 還沒有官方日期**，不要把「等 26.4」寫進專案計畫。

另外兩個會影響決策的官方變更：

- **26.1 的移除清單第一項是 Community Edition trial RPM、映像與容器**。靠 trial 映像起環境的團隊，升級前要先確認新的取得管道，不要假設舊的 image tag 還會更新。
- 26.1 的文件標題已改用 OpenText Analytics Database，但 SQL 與 `version()` 輸出格式沒變，腳本不用跟著改名。

### 什麼情況建議「先不升」

- **來源版本已不在支援清單**：23.4 的維護已在 2026-10-31 結束。官方對不支援版本的說法是聯絡技術支援，不是硬上；跨過 EOL 版本升級，出事時沒有原廠背書。
- **OS 不在目標版支援矩陣**：本機是 Ubuntu 26.04.1，26.x 的支援清單要另外核對。OS 不相容時，installer 會在平台檢查就停下，這不是資料庫問題，改 SQL 也沒用。
- **UDx 有 `is_valid=false`**：先修好再升。本機就有一個，帶著它升級等於把編譯問題塞進維護窗口。
- **catalog 目錄可用空間不足**：官方要求先比對 catalog 目前用量與同目錄可用空間；若可用空間只剩 catalog 同一個量級，先清磁碟，不要賭。

升級解決的是版本支援與功能缺口，不會順便修好慢查詢。把效能問題留給統計與 projection，不要期待換版。

## 二、前置閘門：11 組檢查，全部實跑

以下每一段都是本次在 `testdb` 真實執行的語句與輸出（輸出只截取必要欄位）。

### 1. 版本與節點一致性

```sql
=> select version();
               version
-------------------------------------
 Vertica Analytic Database v25.4.0-0

=> select node_name, node_state, is_primary, build_info
   from v_catalog.nodes order by node_name;
     node_name     | node_state | is_primary |                     build_info
-------------------+------------+------------+----------------------------------------------------
 v_testdb_node0001 | UP         | t          | v25.4.0-0-ff72226db9584d058d44cac4c161a7ec5a0505b7
```

`v_catalog.nodes` 沒有 `vertica_version` 欄位（查了會回 `ERROR 2624`），版本要從 `build_info` 或 `version()` 拿。多節點環境要看的是 `build_info` 是否只有一種：混版就是升級中斷的殘骸，先修好再談下一次升級。

### 2. K-Safe 與 epoch

```sql
=> select designed_fault_tolerance, current_fault_tolerance,
          node_count, node_down_count, current_epoch, last_good_epoch
   from v_monitor.system;
 designed_fault_tolerance | current_fault_tolerance | node_count | node_down_count | current_epoch | last_good_epoch
--------------------------+-------------------------+------------+-----------------+---------------+-----------------
                        0 |                       0 |          1 |               0 |       2348510 |         2348509
```

單節點社群版只能是 0-safe。正式環境升級前，`node_down_count` 必須是 0，`current_fault_tolerance` 要等於設計值；`current_epoch` 比 `last_good_epoch` 多 1 是正常（目前 epoch 尚未標記為 good）。

### 3. 授權與容量

```sql
=> select licensetype, size, node_restriction, is_size_limit_enforced, end_date
   from v_catalog.licenses;
    licensetype    | size | node_restriction | is_size_limit_enforced | end_date
-------------------+------+------------------+------------------------+-----------
 Community Edition | 1TB  |                3 | t                      | Perpetual

=> select database_size_bytes, license_size_bytes, usage_percent, audit_end_timestamp
   from v_catalog.license_audits where audited_data='Total'
   order by audit_end_timestamp desc limit 1;
 database_size_bytes | license_size_bytes |  usage_percent   |      audit_end_timestamp
---------------------+--------------------+------------------+-------------------------------
        279826508376 |     1099511627776 | 0.25450072678359 | 2026-12-01 00:04:40.527443+08
```

升級不會改變授權，但會改變你什麼時候撞到上限。CE 是 1TB 且 `node_restriction=3`，本機的 EON 叢集剛好 3 節點——再多一個節點就違反授權，不是「升級後再說」。

### 4. catalog 記憶體：決定窗口長度的數字

```sql
=> select node_name, pool_name, memory_size_kb
   from resource_pool_status where pool_name='metadata';
     node_name     | pool_name | memory_size_kb
-------------------+-----------+----------------
 v_testdb_node0001 | metadata  |         137165
```

137,165 KB = **134.0 MB = 0.131 GB**。官方兩個公式都吃這個數字：

- 記憶體需求 ≈ 3 倍 catalog 記憶體 → **約 402 MB**；本機 `free -g` 顯示 available 21 GB，這關輕鬆過。
- 升級時間：每 20 GB 需 1–2 小時 → 線性外推 **0.4–0.8 分鐘**。這是算術推估，不是實測；真正的窗口由備份、套件安裝、驗證決定。

EON 叢集三個節點分別是 127,794 / 126,696 / 122,280 KB（平均 122.6 MB），一樣用同一條 SQL 查，差別是每個節點都要看。

### 5. 磁碟：不要用 `disk_storage` 估 catalog 大小

```sql
=> select node_name, storage_usage, storage_path,
          disk_space_used_mb, disk_space_free_mb, disk_space_free_percent
   from v_monitor.disk_storage order by storage_usage;
     node_name     | storage_usage |                    storage_path                    | used_mb | free_mb | free_pct
-------------------+---------------+----------------------------------------------------+---------+---------+----------
 v_testdb_node0001 | CATALOG       | /opt/data/testdb/v_testdb_node0001_catalog/Catalog |  693848 |  206391 | 22%
 v_testdb_node0001 | DATA,TEMP     | /opt/data/testdb/v_testdb_node0001_data            |  693848 |  206391 | 22%
```

兩列的 used/free **完全相同**，因為這個檢視回報的是檔案系統層級的數字，不是 catalog 目錄大小。要量 catalog 本身，照官方《Checking catalog storage space》用 `du` 與 `df`：

```bash
$ du -s -BG v_testdb_node0001_catalog
$ df -BG v_testdb_node0001_catalog
```

本機以一般帳號執行 `du` 的實際結果是：

```text
du: cannot read directory '/opt/data/testdb/v_testdb_node0001_catalog': Permission denied
```

必須用 dbadmin 或 root。`df -h /opt/data` 則是：880G 總容量、633G 已用、**202G 可用（76%）**，與 SQL 的 206,391 MB / 22% 對得上。

### 5.5 參數快照：`configuration_parameters` 不是全部

```sql
=> select parameter_name, current_value, default_value
   from configuration_parameters
   where parameter_name in ('ProfileExecution','MaxClientSessions','EnableDepot',
                            'MoveOutInterval','UseDepotForReads') order by 1;
   parameter_name   | current_value | default_value
--------------------+---------------+---------------
 MaxClientSessions  | 50            | 50
 UseDepotForReads   | 1             | 1

=> select get_config_parameter('MoveOutInterval') as moveout;
 moveout
---------
     300
```

`MoveOutInterval` 不在檢視裡，函式卻回 300；`ProfileExecution` 與 `EnableDepot` 用函式查都回 `ERROR 5202: Unknown configuration parameter`。升級前做參數 baseline 時兩個來源都要跑，否則會誤判某個參數「不見了」，或在升級後找不回原值。

### 6. ROS pushback

```sql
=> select node_name, projection_schema, projection_name, ros_count, used_bytes
   from v_monitor.projection_storage order by ros_count desc limit 5;
     node_name     | projection_schema |       projection_name        | ros_count | used_bytes
-------------------+-------------------+------------------------------+-----------+------------
 v_testdb_node0001 | ADA               | LOWIDOC_V6_super             |       267 |  137250436
 v_testdb_node0001 | lowi              | lowidoc_super                |       123 | 7224309568
 v_testdb_node0001 | lowi_rap          | judicial_super               |        57 | 44225562112
 v_testdb_node0001 | lowi              | lowi_simulation_action_super |        38 |      41933
 v_testdb_node0001 | lowi              | lowi_simulation_agent_super  |        31 |      35239

=> select max(ros_count) as max_ros,
          sum(case when ros_count >= 100 then 1 else 0 end) as ge100,
          count(*) as projection_rows
   from v_monitor.projection_storage;
 max_ros | ge100 | projection_rows
---------+-------+-----------------
     267 |     2 |             486
```

`v_catalog.projections` 沒有 `ros_count` 欄位（實測 `ERROR 2624`），要看 `v_monitor.projection_storage`。本機 2 筆 projection 的 ROS container 超過 100，最高 267；這個數字不會擋升級，但它代表 mergeout 有落後，升級後 restart 會一次補上，前幾小時的查詢會比較慢，窗口要留給它。

### 7. Delete vectors 與失敗載入

```sql
=> select count(*) as dv_containers, sum(deleted_row_count) as deleted_rows,
          sum(used_bytes) as dv_bytes
   from v_monitor.delete_vectors;
 dv_containers | deleted_rows | dv_bytes
---------------+--------------+----------
           154 |       291677 |   682899

=> select schema_name, table_name, load_start, accepted_row_count, rejected_row_count
   from v_monitor.load_streams where rejected_row_count > 0
   order by load_start desc limit 5;
 schema_name | table_name | load_start | accepted_row_count | rejected_row_count
-------------+------------+------------+--------------------+--------------------
(0 rows)
```

29 萬筆 delete vector、667 KB，佔比很小，可以在升級前 `PURGE` 清掉，也可以帶著走。`load_streams` 目前 0 筆，所以查不到 rejected>0 的列；空的查詢結果本身就是結論：沒有殘留的失敗載入要處理，但這條 SQL 一定要留進 SOP，因為它同時是「升級前有沒有人還在載資料」的證據。

### 8. UDx 相容性：升級前最容易漏的一關

```sql
=> select count(*) as libraries, sum(case when is_valid then 0 else 1 end) as invalid
   from v_monitor.user_libraries;
 libraries | invalid
-----------+---------
        32 |       1

=> select lib_sdk_version, count(*) as n
   from v_monitor.user_libraries group by 1 order by 2 desc;
 lib_sdk_version | n
-----------------+----
 25.2.0          | 17
                 | 14
 10.0.1          |  1
```

32 個 library 裡有 **1 個 `is_valid=false`**（`VerticaExt`），這種東西不會自己好，升級只會讓它更難查。17 個標記 `25.2.0` 的是原廠隨附；14 個 SDK 欄位空白的是自建或 Python library（`VectorOpsLib`、`VerticaExtPy_*` 等），必須在測試環境重新載入驗證。Java 的 `vsecure` 是 10.0.1 的 jar，升級後要確認 JVM 與 SDK 版本仍匹配。

官方《Before you upgrade》明確要求先盤點第三方的 C++/Java UDx，編譯過的 library 可能需要用新版 SDK 重編。這條 SQL 就是盤點：

```sql
=> select lib_name, lib_sdk_version, lib_build_tag, is_valid
   from v_monitor.user_libraries order by is_valid, lib_name;
```

### 9. 聚合 projection：26.1 的必做事項是否適用

26.1 的《After you upgrade》有一條**必做**：用舊版建立、帶 GROUP BY 分區的 pre-aggregate projection（LAP、TopK）必須重建。先確認自己有沒有：

```sql
=> select count(*) as agg_projections,
          sum(case when partition_range_min is not null
                    or partition_range_max is not null then 1 else 0 end) as partitioned_agg
   from v_catalog.projections where is_aggregate_projection;
 agg_projections | partitioned_agg
-----------------+----------------
               0 |
```

本機是 0，所以這條對我們是 no-op；正式環境若數字不是 0，就要把重建排進升級後的同一晚，不能留到隔天。

### 10. EON 的額外檢查（唯讀）

```sql
=> select location_label, node_name, location_usage, location_path, sharing_type, disk_percent
   from v_catalog.storage_locations order by location_usage, node_name;
 location_label  |     node_name     | location_usage |              location_path               | sharing_type | disk_percent
-----------------+-------------------+----------------+------------------------------------------+--------------+--------------
                 |                   | DATA           | s3://verticadb/eondb                     | COMMUNAL     |
                 | v_eondb_node0001  | DATA,TEMP      | /data/eondb/v_eondb_node0001_data        | NONE         |
                 | v_eondb_node0002  | DATA,TEMP      | /data/eondb/v_eondb_node0002_data        | NONE         |
                 | v_eondb_node0003  | DATA,TEMP      | /data/eondb/v_eondb_node0003_data        | NONE         |
 auto-data-depot | v_eondb_node0001  | DEPOT          | /data/depot/eondb/v_eondb_node0001_depot | NONE         | 60%
 auto-data-depot | v_eondb_node0002  | DEPOT          | /data/depot/eondb/v_eondb_node0002_depot | NONE         | 60%
 auto-data-depot | v_eondb_node0003  | DEPOT          | /data/depot/eondb/v_eondb_node0003_depot | NONE         | 60%
```

另外四個查詢的實查結果：

| 查詢 | 結果 |
|---|---|
| `select node_name, node_state from v_catalog.nodes` | `v_eondb_node0001/0002/0003` 全部 `UP` |
| `select count(*) from v_catalog.shards` | 4 |
| `select count(*) from v_monitor.database_snapshots` | 0 |
| `select count(*) from v_monitor.archives` | 0 |
| `select count(*) from v_monitor.archive_restore_points` | 0 |

**沒有任何 restore point**。升級前該做的事很明確：先建一個。指令屬於變更，本次沒有執行：

```sql
CREATE ARCHIVE upgrade_2026q4;
SAVE RESTORE POINT TO ARCHIVE upgrade_2026q4;
```

## 三、執行閘門：官方順序與兩個實測到的坑

以下步驟逐字對照 26.1《Upgrade Vertica》，**本次沒有執行**（需要維護窗口與 root）。

```bash
# 1. 完整備份（Enterprise：vbr；EON：vbr 全備仍會複製 ROS 物件，只有 in-db restore point 只碰 catalog）
# 2. 停資料庫
admintools -t stop_db -d testdb

# 3. 解安裝加值套件，否則伺服器套件會裝不起來
rpm -e vertica-R-lang

# 4. 在單一節點換套件
rpm -Uvh /home/dbadmin/vertica-26.2.x.RHEL8.x86_64.rpm
# 或 dpkg -i vertica_26.2.x_amd64.deb

# 5. 同一個節點執行，套件會推到全叢集
/opt/vertica/sbin/update_vertica --rpm /home/dbadmin/vertica-26.2.x.RHEL8.x86_64.rpm --dba-user dbadmin

# 6. 啟動，catalog 轉換在這一步
admintools -t start_db -d testdb
```

官方對 `update_vertica` 有兩個硬要求：

1. **必須沿用上次安裝的選項**。選項在 `/opt/vertica/config/admintools.conf` 的 `install_opts` 行；漏掉任何一個，安裝程式會用預設值重新設定叢集。
2. **不要給 `--hosts`**。升級腳本會自己找叢集成員。

### 坑一：一般帳號連 `--help` 都跑不動

本次實測，以一般帳號執行 `/opt/vertica/sbin/install_vertica --help`，還沒看到說明就先噴：

```text
PermissionError: [Errno 13] Permission denied: '/opt/vertica/config/cryptfile_pass_valt.dat'
```

改用 `sudo -u dbadmin` 再跑，得到的是：

```text
Vertica installation and update operations must be run as root.
Hint: Try again with su or sudo
```

所以升級帳號是 **root**，不是 dbadmin；dbadmin 只是套件的擁有者與資料庫管理者。演練時先確認 sudo 權限與 `S0311`（root 不在 sudoers）不會出現。

### 坑二：把「直達」當成「可以跳過演練」

官方建議 EON 用 sandbox 子叢集預演：把某個 secondary subcluster 拉進 sandbox、在 sandbox 內升級、確認沒問題後降回、移除 sandbox，再升主叢集。Enterprise 沒有 sandbox 這種東西，等價做法是把備份還原到一台規格相近的主機，在那裡跑一次升級與 smoke test。

### 備份大小與窗口：兩個量級不要混

本機 testdb 的授權稽核量到 **279.8 GB**，這是含所有資料的邏輯大小；Enterprise 全備的備份空間與時間要用這個量級估，不是用 catalog 的 0.131 GB。EON 的 `eondb` 目前總資料 11.16 GiB，但 vbr 全備仍會複製 ROS 物件（不是「只備 catalog」，見本系列 EON 備份一篇的實測）；真正只碰 catalog 的是 in-db restore point。把這兩個數字分清楚，才不會把 EON 備份估成幾分鐘，也不會用 0.131 GB 去說「升級很快」。

本機的 vbr 是 `vbr.py` 的 symlink，`vbr --version` 會回 `option --version not recognized`；版本要用套件版本或 `--help` 確認，不要憑檔名猜。

## 四、升級後驗證清單

依官方《After you upgrade》與本次可查的系統表，順序如下：

| # | 檢查 | 語句／動作 | 通過條件 |
|---|---|---|---|
| 1 | 版本一致 | `select version(); select build_info from v_catalog.nodes group by 1;` | 只有一種 build，且是目標版本 |
| 2 | 節點狀態 | `select node_name, node_state from v_catalog.nodes;` | 全部 UP |
| 3 | K-Safe 回復 | `select current_fault_tolerance, node_down_count from v_monitor.system;` | 等於設計值、down=0 |
| 4 | catalog 記憶體 | `select memory_size_kb from resource_pool_status where pool_name='metadata';` | 不大於升級前；若更大，重啟該節點讓 catalog 重構 |
| 5 | 授權 | `select database_size_bytes, usage_percent from v_catalog.license_audits where audited_data='Total' order by audit_end_timestamp desc limit 1;` | 未超過 1TB |
| 6 | projection | `select count(*) from v_catalog.projections where is_up_to_date = false;` | 0（或已知且正在重建） |
| 7 | 查詢 smoke test | 對 3–5 條代表性查詢跑 `EXPLAIN` 與實際執行 | 計畫形狀沒有意外變化 |
| 8 | 套件 | `select * from v_monitor.user_libraries where is_valid = false;` | 沒有新增 invalid |
| 9 | 聚合 projection | 若有 partitioned pre-aggregate，執行重建 | 重建完成 |
| 10 | 加值套件 | `admintools --force-reinstall`（僅在提示套件安裝失敗時） | 套件全部回來 |

還有一個常被忘記的：**streaming scheduler 要單獨升**。26.1 文件把《Upgrading the streaming data scheduler utility》放在升級後工作，vkafka 的 scheduler 不會跟著 RPM 一起換版本。

## 五、回滾閘門：什麼時候停止搶救

Vertica **不支援降版**。官方寫的是：升級失敗時，重新安裝前一版，再從備份還原。所以「回滾」其實是「重裝 + 還原」，時間成本遠高於升級本身，這也是為什麼備份必須在停機前完成並驗證可讀。

### 出現這些現象就回滾，不要再試

- 啟動超過預估窗口 2 倍仍未完成 catalog 轉換，且 `vsql` 完全連不上。
- 啟動後 `v_catalog.nodes` 出現兩種 `build_info`，重跑 `update_vertica` 仍無法收斂。
- 核心業務查詢出現計畫形狀大幅退化（例如原本走 projection 的查詢變成整表掃描），且 `EXPLAIN` 顯示是版本行為差異而非統計問題。
- 授權稽核直接超過上限，資料庫進入唯讀或拒絕寫入。

### 回滾前必須先做的事

1. 確認**升級前的完整備份**存在且可讀（`vbr --task listbackup`）。
2. 舊版 RPM/DEB 已下載到本機，且 dbadmin 可讀。
3. 授權與 grants 備份已匯出（官方《Backing up and restoring grants》）。
4. 決定回滾的決策人與時間點，寫進工單——不要在壓力下臨時決定。

## 六、常見錯誤與反模式

1. **用 `disk_storage` 估 catalog 大小**。本機兩列 CATALOG 與 DATA,TEMP 的 used/free 完全相同（693,848 / 206,391 MB），拿它算「catalog 佔多少」一定錯。
2. **用一般帳號跑升級工具**。`install_vertica --help` 都會先炸 `PermissionError`，正式升級更不可能過。
3. **漏掉 UDx 盤點**。本機 32 個 library 有 1 個 `is_valid=false`、14 個 SDK 欄位空白；升級後才發現，等於在維護窗口裡debug。
4. **以為 K-Safe=1 可以不停機**。文件要求先停整個資料庫，K-Safe 不會讓 RPM 更換變成滾動升級。
5. **忘記解安裝 R 語言包**。官方明講：沒解安裝加值套件，伺服器套件會安裝失敗。
6. **漏帶 `install_opts`**。`update_vertica` 會用預設值重設叢集，這種傷害通常比升級失敗更難救。

## 七、風險與建議

### 現在就能做（唯讀、低風險）

- 把第二節的 11 組 SQL 存成 `precheck.sql`，每週跑一次，留下 baseline。
- 特別盯三個數字：metadata pool 記憶體、`projection_storage.ros_count` 最大值、`user_libraries.is_valid`。
- 用 `df -BG` 確認 catalog 與 data 目錄所屬檔案系統的可用空間；本機是 202G（76% used）。
- 確認目標版本的支援矩陣與 OS：本機是 Ubuntu 26.04.1，升級前要對 26.x 的支援清單，不能假設「25.4 能跑，26.x 就能跑」。

### 需要變更（要窗口、要核准）

- 建 EON restore point（`CREATE ARCHIVE` + `SAVE RESTORE POINT`）。
- 在 sandbox subcluster 或還原主機上做一次完整升級演練。
- 正式窗口：停機 → 換套件 → 啟動 → 驗證 → 再備份。以本機 catalog 0.131 GB 推估，catalog 轉換只佔 0.4–0.8 分鐘，其餘時間留給備份與驗證。
- 升級後 Selinux/防火牆、MC、vkafka scheduler、JDBC/ODBC driver 都要一起對版本。

## 參考資料

- Upgrade Vertica（26.1）：https://docs.vertica.com/26.1.x/en/setup/upgrading/upgrade/
- Before you upgrade（26.1）：https://docs.vertica.com/26.1.x/en/setup/upgrading/before-you-upgrade/
- After you upgrade（26.1）：https://docs.vertica.com/26.1.x/en/setup/upgrading/after-you-upgrade/
- Checking catalog storage space（26.1）：https://docs.vertica.com/26.1.x/en/setup/upgrading/before-you-upgrade/checking-catalog-storage-space/
- Upgrading Vertica 總覽（26.2）：https://docs.vertica.com/26.2.x/en/setup/upgrading/
- Vertica Product Lifecycle：https://docs.rocketsoftware.com/bundle/vertica_plc/page/product-lifecycle.html
- Deprecated and removed functionality（26.1）：https://docs.vertica.com/26.1.x/en/new-features/deprecated-and-removed-functionality/
