---
layout: post
title: "EON 的 K-Safe=0 風險評估：三節點、四 shard、壞一台會怎樣"
date: 2027-01-01 05:00:00 +0800
categories: vertica eon operations
tags: [vertica, eon, k-safe, fault-tolerance, risk, shards, availability]
description: "K-Safe=0 在 EON 不是「沒有 HA」四個字能講完：它代表每個 segment shard 只有一個 primary 訂閱者。2027-01-01 唯讀實查 3 節點 eondb（Vertica v25.4.0-0）：v_monitor.system 的 designed_fault_tolerance 與 current_fault_tolerance 都是 0，4 個 shard 共 6 筆 ACTIVE 訂閱，segment0001–0003 各只有 1 個 primary、0 個 secondary，3 個節點全部列在 critical_nodes。每個節點各自持有約 33.3% 的列（366,728,134／366,627,162／366,497,243 列）；依官方 25.3 文件，K=0 失去任一個 primary 節點就會進入 read-only 模式，而彈性 K-safety 在 3 節點 K=0 的條件下不會補出新訂閱。"
image: /assets/images/og/vertica-eon-ksafe-risk-zh.png
faq:
  - q: "K-Safe=0 的 EON 叢集壞掉一台節點會怎樣？"
    a: "本機 3 節點 eondb 的 3 個 segment shard 各只有 1 個 primary 訂閱者（v_catalog.node_subscriptions 共 6 筆：3 個 segment 各 1 筆、replica shard 3 筆），任何一台節點故障都會讓它負責的 segment shard 失去唯一訂閱者，影響該節點持有的 366,497,243–366,728,134 列、約 33.3% 的資料。依 Vertica 25.3 官方文件，K=0 資料庫失去 primary 節點會進入 read-only 模式；本機禁止停節點或改設定，故障情境未實測，但 v_monitor.critical_nodes 確實列出全部 3 個節點。"
  - q: "怎麼查 EON 資料庫現在是 K-Safe 幾？"
    a: "查 v_monitor.system 的 designed_fault_tolerance 與 current_fault_tolerance，本機兩者都是 0；同表 node_count=3、node_down_count=0、current_epoch=671、ahm_epoch=670、last_good_epoch=670。連線時也會收到 WARNING 6046。v_catalog.ksafe 這張表並不存在（ERROR 4568），v_catalog.system_status 也查不到。"
  - q: "EON 的 K-Safe=1 會把 communal 資料多存一份嗎？"
    a: "依官方文件，EON 的 K 是冗餘 shard 訂閱數，不是再複製一份 communal 物件。K=1 時每個 shard 有 primary 與 secondary 兩個訂閱者；secondary 保存 shard catalog metadata，不維護自己的 depot，接手時直接讀 communal，因此接手期間效能會受影響。本機 3 個 segment shard 目前 secondary 都是 0；K=1 至少需要 3 個 primary 節點，本機 3 個節點剛好符合。"
  - q: "為什麼有 3 個節點的 eondb 卻是 K-Safe=0？"
    a: "官方文件說 3 個以上 primary 節點會自動設成 K=1，但本機實查 designed_fault_tolerance=0、current_fault_tolerance=0，v_catalog.node_subscriptions 的 segment0001–0003 各只有 1 筆訂閱、critical_nodes 有 3 列。這代表這個叢集的設計值就是 0（何時、如何設定無法從系統表追溯）。判斷 K-Safe 要看 v_monitor.system，不要用節點數推論。"
  - q: "K-Safe=0 的叢集還能做備份嗎？"
    a: "可以，而且更該做。K-Safety 保護的是節點故障時的 shard 覆蓋，備份保護的是誤刪、壞資料與復原點，兩者不能互相替代；官方文件也指出 shard 訂閱變更後可能影響物件層級還原，變更訂閱後應重新備份。本機本次只做唯讀查詢，沒有執行 vbr 備份。"
---

<!--
AI Summary: 2027-01-01 在 3 節點 EON 叢集 eondb（Vertica v25.4.0-0、K-Safe=0）唯讀實測 K-Safe=0 風險：v_monitor.system 顯示 node_count=3、node_down_count=0、designed_fault_tolerance=0、current_fault_tolerance=0、current_epoch=671；v_catalog.shards 4 列（replica 與 segment0001–0003，hash 邊界 0–1431655738／1431655739–2863311477／2863311478–4294967295）；v_catalog.node_subscriptions 6 列全 ACTIVE，replica 3 筆（1 primary + 2 secondary）、segment0001–0003 各 1 筆 primary、0 筆 secondary；v_monitor.critical_nodes 3 列、critical_subclusters 1 列；v_monitor.storage_containers 1,448 列、總計 1,099,952,582 列／11,987,598,320 bytes（depot 11.16 GiB，約單節點 527.48 GiB 上限的 0.71%），三節點列數 366,828,177／366,627,162／366,497,243（33.35%／33.33%／33.32%）；communal 為 s3://verticadb/eondb；ElasticKSafety=1。依官方 25.3 文件說明 K=0 故障會進 read-only、K=1 需 3 個 primary 節點、secondary 不維護 depot；故障與升 K 均未實測。全程唯讀，未建立任何物件、未修改設定。
AI Keywords: Vertica, EON, K-Safe, K-Safety, fault tolerance, shards, node subscriptions, critical_nodes, read-only mode, eondb, 25.4
-->
<!--more-->

---

## 一、結論先行

K-Safe=0 在 EON 裡不是一句「沒有 HA」就講完的狀態。它是由三件事交織出來的取捨：**每個 segment shard 只有一個 primary 訂閱者**、**所有 primary 節點都是 critical node**、以及**故障時要靠 communal 與事後重啟才能把 shard coverage 補回來**。

2027-01-01 在 3 節點 EON 叢集 `eondb`（Vertica **v25.4.0-0**）唯讀實查：

- `v_monitor.system` 的 `designed_fault_tolerance = 0`、`current_fault_tolerance = 0`，`node_count = 3`、`node_down_count = 0`；官方建議的 K=1 在本機並未生效。
- `v_catalog.shards` 有 **4 個 shard**：`replica`（Replica，`is_replicated = t`）與 `segment0001`–`segment0003`（Segment，`is_replicated = f`），hash 邊界分別是 0–1,431,655,738、1,431,655,739–2,863,311,477、2,863,311,478–4,294,967,295。
- `v_catalog.node_subscriptions` 只有 **6 筆 ACTIVE**：`replica` 有 3 筆（1 primary + 2 secondary），`segment0001`–`segment0003` **各只有 1 筆 primary、0 筆 secondary**。
- 3 個節點是 3 個 segment shard 的唯一 primary：`node1 → segment0001`、`node2 → segment0002`、`node3 → segment0003`。`v_monitor.critical_nodes` 列出全部 **3 個節點**，`critical_subclusters` 列出 `default_subcluster`。
- 每個節點各自持有約三分之一的資料：**470／482／496 個 container**、**366,828,177／366,627,162／366,497,243 列**，列數占比 **33.35%／33.33%／33.32%**；整叢集 **1,448 個 container、1,099,952,582 列、11,987,598,320 bytes（11.16 GiB）**。
- 依官方 25.3 文件，**K=0 的資料庫失去 primary 節點就會進入 read-only 模式**；而 `ElasticKSafety=1` 在本機雖是開啟的，依文件的中止條件，3 節點 K=0 壞一台（剩 2 台）時不會再補出新訂閱。**故障情境本機未模擬**（本叢集禁止停節點、改 K-Safe 或任何設定）。

一句話：**這台 3 節點叢集能跑、資料也確實在 3 個節點上平均分攤，但每一台都是那份 segment shard 的唯一訂閱者；壞一台就少掉約三分之一的 primary 覆蓋，並依文件進入唯讀。**連線時資料庫自己跳出的 `WARNING 6046` 也把話說得很白：

```text
WARNING 6046: The database is currently 0-safe, which could result in catastrophic
data loss in the event of a failure. Do not use k=0 in a production environment.
For test, dev or other non-production environments, K=0 may be acceptable however
Vertica still recommends a minimum value of K=1
```

![eondb K-Safe=0 訂閱分佈：三節點各自是 segment0001–0003 的唯一 primary 訂閱者，列數占比 33.35%／33.33%／33.32%；下方比較 K=0 與 K=1 的文件定義]({{ '/assets/images/eon-ksafe0-subscriptions.svg' | relative_url }}){: loading="lazy" }

---

## 二、實測環境

| 項目 | 實查值 |
|---|---|
| 資料庫 | `eondb`（EON），Vertica Analytic Database **v25.4.0-0** |
| 節點 | 3 個：`v_eondb_node0001`–`0003`（10.89.10.11–13），全 `UP`、`PERMANENT`、`is_primary = t`、同在 `default_subcluster` |
| K-Safe | **0**（`designed_fault_tolerance = 0`、`current_fault_tolerance = 0`；連線即 WARNING 6046） |
| Shard | **4 個**：`replica` + `segment0001`–`segment0003`；`default_shard_count = 3` |
| 現有訂閱 | `v_catalog.node_subscriptions` **6 筆**，全部 `ACTIVE` |
| Critical 清單 | `v_monitor.critical_nodes` **3 列**（全部節點）、`critical_subclusters` **1 列**（`default_subcluster`） |
| 本機參數 | `ElasticKSafety = 1` |
| 儲存量 | `v_monitor.storage_containers` **1,448 列**（1,438 個相異 `storage_oid`）、**1,099,952,582 列**、**11,987,598,320 bytes**（11.16 GiB／11.99 GB） |
| 單節點 depot 上限 | `v_catalog.storage_locations`：每節點 `max_size = 566,381,859,840` bytes（527.48 GiB）、`disk_percent = 60%` |
| Communal | `s3://verticadb/eondb`（`location_usage = DATA`、`has_catalog = t`） |
| Epoch | `current_epoch = 671`、`ahm_epoch = 670`、`last_good_epoch = 670`（`v_catalog.epochs` 僅 1 列：epoch 670） |
| Active events | 共 6 筆：3 筆 `Node State Change`（Informational）＋ 3 筆 `Low Disk Space`（Warning，77%）；`event_code = 20`（Cluster Read-only）**0 筆** |
| 測試物件 | **無**；全程唯讀，沒有 `CREATE`／`DROP`／`INSERT`／`COPY`／`REBALANCE_SHARDS`，也未改任何設定 |
| 查詢方式 | `/usr/bin/python3 ~/.hermes/scripts/sched/connect_eondb.py --sql "…"` |
| 時間 | 2027-01-01 05:00–05:35（Asia/Taipei）；資料庫時間欄位為 UTC（`+00`） |

```sql
=> SELECT version();
 Vertica Analytic Database v25.4.0-0

=> SELECT node_name, node_address, node_state, is_primary, node_type, is_readonly
   FROM v_catalog.nodes ORDER BY node_name;
      node_name      | node_address | node_state | is_primary | node_type | is_readonly
---------------------+--------------+------------+------------+-----------+-------------
 v_eondb_node0001    | 10.89.10.11  | UP         | t          | PERMANENT | f
 v_eondb_node0002    | 10.89.10.12  | UP         | t          | PERMANENT | f
 v_eondb_node0003    | 10.89.10.13  | UP         | t          | PERMANENT | f
```

> 本篇所有數字都是 2027-01-01 當下實查。`eondb` 是共用叢集，全程只執行 `SELECT`；沒有任何變更。官方文件對 K-Safety、read-only、subscription 的描述標明「依官方文件」並附版本連結。

---

## 三、核心原理：EON 的 K-Safety 管的是「訂閱」，不是「資料副本」

### 3.1 K 值在 EON 代表什麼

25.3 官方文件（Data integrity and high availability in an Eon Mode database）把 EON 的 K-Safety 定義為 **冗餘的 shard 訂閱數**：`K` 是 primary 節點可以故障、資料庫仍能安全運作的數量；`K=1` 時每個 shard 有兩個訂閱者——一個 primary 負責執行 Tuple Mover 與維護 shard、一個 secondary 保存 shard catalog metadata，在 primary 失敗時接手。

EON 與 Enterprise 在這一點的設計不同：Enterprise 的 K-Safety 是 buddy projection（同一份資料的另一個 projection 副本）；EON 的冗餘則是「多個節點訂閱同一個 shard」，資料本身放在 communal storage，由物件儲存負責持久性。

```sql
-- 官方文件定義（25.3）：
-- K=1：每個 shard 有 primary + secondary 兩個訂閱者。
-- secondary 不維護自己的 depot；接手時直接讀 communal，效能會受影響。
-- K=0：失去 primary 節點 → 資料庫進入 read-only 模式。
-- K=1 至少需要 3 個 primary 節點；K=2 至少需要 5 個 primary 節點。
```

### 3.2 要維持正常運作，要同時滿足兩件事

| 條件 | 定義 | 本機現況 |
|---|---|---|
| Quorum | 超過半數 primary 節點在線（3 節點需 ≥ 2 台） | 3/3 在線，quorum 成立 |
| Shard coverage | 每個 shard 至少有一個 primary 訂閱者在線 | 每個 segment shard 只有 1 個訂閱者；失去它即失去 coverage |

失去 quorum 或失去 primary shard coverage，EON 都會進入 **read-only 模式**：變更 global catalog 的 DDL/DML 會失敗（`ERROR 10428`／`ERROR 10422`），但仍可查詢有 shard coverage 的 subcluster；沒有 coverage 的查詢會回 `ERROR 9099: Cannot find participating nodes to run the query`。

### 3.3 K=0、K=1、K=2 的差別

| 項目 | K=0（本機） | K=1 | K=2 |
|---|---|---|---|
| 最少 primary 節點 | 1 | 3 | 5 |
| 每個 shard 訂閱數 | 1（primary） | 2（primary + secondary） | 3 |
| secondary 的角色 | 無 | 保存 shard metadata；不存 depot | 同左，再多一份 |
| 單一 primary 節點故障 | 依文件進入 read-only | secondary 接手，可繼續運作（接手時直接讀 communal、變慢） | 仍可運作 |
| 本機是否符合 | 3 節點、4 shard、6 筆訂閱 | 節點數符合（3），但 K 值為 0、segment 無 secondary | 節點數不足（僅 3） |

**不要把 K=1 想成 communal 容量要加倍**。依文件，secondary 只維護 shard catalog metadata，不維護獨立 depot；但這不等於「完全沒有成本」——多一份 metadata 要保存，接手期間直接讀 communal 會讓效能下降，還要經過 `MARK_DESIGN_KSAFE` 與 `REBALANCE_SHARDS` 的變更程序。本機無法在唯讀前提下量到這些成本，**未實測**。

### 3.4 怎麼查本機的 K-Safe 值

```sql
=> SELECT node_count, node_down_count, designed_fault_tolerance,
          current_fault_tolerance, current_epoch, ahm_epoch, last_good_epoch,
          ros_row_count, total_used_bytes
   FROM v_monitor.system;
 node_count | node_down_count | designed_fault_tolerance | current_fault_tolerance | current_epoch | ahm_epoch | last_good_epoch | ros_row_count | total_used_bytes
------------+-----------------+--------------------------+-------------------------+---------------+-----------+-----------------+---------------+------------------
          3 |               0 |                        0 |                       0 |           671 |       670 |             670 |   1099952582 |      11987598320
```

`designed_fault_tolerance` 是設計值，`current_fault_tolerance` 是實際狀態；本機兩者都是 0，與 `WARNING 6046`、`critical_nodes` 的 3 列互相吻合。

常見的錯路是先查 `v_catalog.ksafe`：

```sql
=> SELECT * FROM v_catalog.ksafe;
ERROR 4568: Relation "v_catalog.ksafe" does not exist
```

本機 25.4 沒有這張表（`v_catalog.system_status` 也不存在）；K-Safe 要看 `v_monitor.system`，或從 `v_catalog.shards` 與 `v_catalog.node_subscriptions` 推導 shard 覆蓋。

---

## 四、Step-by-step 實測

### 4.1 四個 shard 與 hash 邊界

```sql
=> SELECT shard_name, shard_type, is_replicated, has_objects,
          lower_hash_bound, upper_hash_bound
   FROM v_catalog.shards ORDER BY shard_name;
  shard_name  | shard_type | is_replicated | has_objects | lower_hash_bound | upper_hash_bound
-------------+------------+---------------+-------------+------------------+------------------
 replica     | Replica    | t             | t           |                  |
 segment0001 | Segment    | f             | t           |                0 |       1431655738
 segment0002 | Segment    | f             | t           |       1431655739 |       2863311477
 segment0003 | Segment    | f             | t           |       2863311478 |       4294967295
```

`replica` 是 Replica shard（`is_replicated = t`），放的是所有節點都需要的 replicated 物件；三個 segment shard 是分片資料，`is_replicated = f`。**只有 replica shard 有 replicas，segment shards 沒有**——這點常被 `is_replicated` 欄位誤讀。

### 4.2 六筆訂閱：誰訂閱了什麼

```sql
=> SELECT node_name, shard_name, subscription_state, is_primary,
          is_participating_primary, is_resubscribing
   FROM v_catalog.node_subscriptions ORDER BY node_name, shard_name;
      node_name      |  shard_name  | subscription_state | is_primary | is_participating_primary | is_resubscribing
---------------------+--------------+--------------------+------------+--------------------------+-----------------
 v_eondb_node0001    | replica      | ACTIVE             | t          | t                        | f
 v_eondb_node0001    | segment0001  | ACTIVE             | t          | t                        | f
 v_eondb_node0002    | replica      | ACTIVE             | f          | t                        | f
 v_eondb_node0002    | segment0002  | ACTIVE             | t          | t                        | f
 v_eondb_node0003    | replica      | ACTIVE             | f          | t                        | f
 v_eondb_node0003    | segment0003  | ACTIVE             | t          | t                        | f
```

用 shard 角度彙總更清楚：

```sql
=> SELECT shard_name, count(*) AS subscriptions,
          sum(CASE WHEN is_primary THEN 1 ELSE 0 END) AS primary_subs,
          sum(CASE WHEN NOT is_primary THEN 1 ELSE 0 END) AS secondary_subs
   FROM v_catalog.node_subscriptions GROUP BY 1 ORDER BY 1;
  shard_name  | subscriptions | primary_subs | secondary_subs
--------------+---------------+--------------+----------------
 replica      |             3 |            1 |              2
 segment0001  |             1 |            1 |              0
 segment0002  |             1 |            1 |              0
 segment0003  |             1 |            1 |              0
```

這就是 K-Safe=0 最具體的樣貌：**三個 segment shard 的 `secondary_subs` 都是 0**。`replica` 之所以有 3 筆，是因為它是 replicated shard、三個節點都訂閱它，不代表 segment 資料有備份。

### 4.3 三個節點全部是 critical node

```sql
=> SELECT node_name FROM v_monitor.critical_nodes ORDER BY node_name;
      node_name
---------------------
 v_eondb_node0001
 v_eondb_node0002
 v_eondb_node0003

=> SELECT subcluster_name FROM v_monitor.critical_subclusters;
  subcluster_name
------------------
 default_subcluster
```

`system_tables` 的官方說明把 `critical_nodes` 寫成「Nodes whose failure will result in cluster shutdown」、`critical_subclusters` 是「Subclusters whose failure will result in cluster shutdown」。但在 25.3 的 EON 文件裡，對應行為是「進入 read-only 模式」，不是關機；`critical_nodes` 的說明文字較像 Enterprise 的語意。實務上請以 EON 文件為準，本篇也**沒有模擬故障**，無法用實驗裁決措辭差異。

### 4.4 每個節點持有多少？用 container 與列數對帳

```sql
=> SELECT node_name, count(*) AS containers,
          sum(total_row_count) AS rows, sum(used_bytes) AS bytes
   FROM v_monitor.storage_containers GROUP BY 1 ORDER BY 1;
      node_name      | containers |    rows    |    bytes
---------------------+------------+------------+-------------
 v_eondb_node0001    |        470 |  366828177 |  3997363839
 v_eondb_node0002    |        482 |  366627162 |  3995253707
 v_eondb_node0003    |        496 |  366497243 |  3994980774
```

拆到 shard 與節點：

```sql
=> SELECT shard_name, node_name, count(*) AS containers,
          sum(total_row_count) AS rows, sum(used_bytes) AS bytes
   FROM v_monitor.storage_containers GROUP BY 1,2 ORDER BY 1,2;
  shard_name  |      node_name      | containers |    rows    |   bytes
--------------+---------------------+------------+------------+------------
 replica      | v_eondb_node0001    |          5 |     100043 |    2779178
 replica      | v_eondb_node0002    |          5 |     100043 |    2779178
 replica      | v_eondb_node0003    |          5 |     100043 |    2779178
 segment0001  | v_eondb_node0001    |        465 |  366728134 | 3994584661
 segment0002  | v_eondb_node0002    |        477 |  366527119 | 3992474529
 segment0003  | v_eondb_node0003    |        491 |  366397200 | 3992201596
```

重點：

- **每個 segment shard 的資料只在一個節點的 `storage_containers` 上出現**（segment0001 只在 node1、segment0002 只在 node2、segment0003 只在 node3）。這就是 `secondary_subs = 0` 在儲存層的對應事實。
- 每個節點的列數占比是 **33.35%／33.33%／33.32%**（差 0.03 個百分點）；container 數 470／482／496 的差距主要來自小 container 的數量差異，不等於資料傾斜（同樣的 470／482／496 在 skew 篇已拆解過）。
- 合計 1,448 個 container、1,099,952,582 列、11,987,598,320 bytes（11.16 GiB）。

### 4.5 儲存位置與 depot 餘裕

```sql
=> SELECT node_name, location_label, location_path, location_usage,
          has_catalog, max_size, disk_percent
   FROM v_catalog.storage_locations ORDER BY location_usage, node_name;
      node_name      |   location_label   |              location_path               | location_usage | has_catalog |   max_size   | disk_percent
---------------------+--------------------+------------------------------------------+----------------+-------------+--------------+--------------
                     |                    | s3://verticadb/eondb                     | DATA           | t           |            0 |
 v_eondb_node0001    |                    | /data/eondb/v_eondb_node0001_data        | DATA,TEMP      | f           |            0 |
 v_eondb_node0002    |                    | /data/eondb/v_eondb_node0002_data        | DATA,TEMP      | f           |            0 |
 v_eondb_node0003    |                    | /data/eondb/v_eondb_node0003_data        | DATA,TEMP      | f           |            0 |
 v_eondb_node0001    | auto-data-depot    | /data/depot/eondb/v_eondb_node0001_depot | DEPOT          | f           | 566381859840 | 60%
 v_eondb_node0002    | auto-data-depot    | /data/depot/eondb/v_eondb_node0002_depot | DEPOT          | f           | 566381859840 | 60%
 v_eondb_node0003    | auto-data-depot    | /data/depot/eondb/v_eondb_node0003_depot | DEPOT          | f           | 566381859840 | 60%
```

- communal 是物件儲存 `s3://verticadb/eondb`（`has_catalog = t`），資料的持久性由這個物件儲存負責；**K-Safety 不是 communal 的備份機制**。
- 每個節點的 depot 上限是 566,381,859,840 bytes（527.48 GiB，60%），目前每節點用掉約 3.72 GiB（11.99 GB 的三分之一），約為該上限的 **0.71%**。depot 空間不是開啟 K=1 的主要障礙；但這只是 depot，不代表 metadata 與作業成本為零。
- `ElasticKSafety = 1` 是開啟的，但依 25.3 文件，彈性 K-safety 只在「在線 primary 節點數 > N ÷ 2 + K + 1」時才新增訂閱。本機 N=3、K=0，門檻是 > 2.5；壞一台剩 2 台時 2 不 > 2.5，**不會補出新訂閱**。而且新訂閱需要時間取得 shard metadata，不能當成即時救援。此為文件條件推論，**未實測**。

---

## 五、壞一台會怎樣？（依官方文件，本機未模擬）

### 5.1 單一節點故障的影響矩陣

| 故障節點 | 失去唯一 primary 的 segment shard | 受影響列數 | 占全庫列數 | 影響 bytes |
|---|---|---:|---:|---:|
| `v_eondb_node0001` | `segment0001`（465 containers） | 366,728,134 | 33.35% | 3,994,584,661 |
| `v_eondb_node0002` | `segment0002`（477 containers） | 366,527,119 | 33.33% | 3,992,474,529 |
| `v_eondb_node0003` | `segment0003`（491 containers） | 366,397,200 | 33.32% | 3,992,201,596 |

（每個節點另外還有 5 個 replica container、100,043 列，佔比很小，不改變結論。）

依 25.3 官方文件，流程是：

1. 3 節點剩 2 節點，quorum 仍成立（2 > 1.5）。
2. 但故障節點是它負責的 segment shard 的唯一 primary 訂閱者，**primary shard coverage 立即消失**。
3. 依文件「in a K=0 database, the loss of a primary node will result in the database going into read-only mode」→ 資料庫進入 **read-only**。
4. read-only 下，變更 global catalog 的 DDL/DML 會失敗：`CREATE TABLE` 會收到 `ERROR 10428: Transaction commit aborted since the database is currently in read-only mode`，`COPY` 會收到 `ERROR 10422: Running DML statements is not possible in read-only mode`（文件範例）。
5. 查詢方面，有 shard coverage 的 subcluster 仍可查；沒有 coverage 的查詢會回 `ERROR 9099: Cannot find participating nodes to run the query`（文件範例）。本機只有一個 `default_subcluster`，節點故障後沒有第二個 subcluster 可以接手。
6. 復原方式依文件是重啟故障節點；節點重新加入後，仍可運作的節點會重啟以重新訂閱 shard，期間連線會中斷。

### 5.2 什麼情況會更糟

- **同時壞兩台**：3 節點剩 1 台，連 quorum 都不成立（1 不 > 1.5），必定 read-only，且大部分查詢無法完成。
- **三台全壞**：叢集不可用；需全部重啟。
- **沒有 elastic 救援**：如 4.5 所述，3 節點 K=0 壞一台不符合文件的彈性 K-safety 新增訂閱條件；即使條件符合，取得 shard metadata 也需要時間。
- **WARNING 6046 的「catastrophic data loss」**：這是 Vertica 對 K=0 的正式警告。資料本體在 communal，但 shard 的訂閱與 metadata 沒有冗餘；故障期間無法寫入，recovery 期間也有額外風險。不要把「communal 有資料」誤解成「K=0 沒有資料風險」。

### 5.3 監控時看哪裡

目前（健康狀態）的實查結果：

- `v_catalog.nodes.is_readonly`：3 個節點全 `f`。
- `v_monitor.active_events` 中 `event_code = 20`（Cluster Read-only）：**0 筆**；目前 6 筆事件是 3 筆 `Node State Change`（Informational）與 3 筆 `Low Disk Space`（Warning，77%）。
- `v_monitor.system.node_down_count = 0`。
- `v_monitor.node_states` 最新狀態：3 個節點都是 `UP`（最後一次 2026-12-15 19:01:15 UTC）。

故障時依文件會看到 `is_readonly = t`、`event_code = 20` 的 active event，以及 `node_down_count > 0`；這些都是事後可查的訊號，但**本機沒有故障樣本可驗證**。

### 5.4 K=0 真正的風險邊界

把三件事分開看：**communal 的資料持久性**由 `s3://verticadb/eondb` 負責，壞一台節點不會讓已提交的 ROS 資料從 communal 消失；**shard 的可用性與 metadata 冗餘**由訂閱決定，K=0 時 segment shard 只有一份訂閱與該節點服務的 metadata，失去它就會失去 primary coverage；**備份與還原點**保護的是誤刪、邏輯錯誤與回到過去某個時間點，與 K-Safe 無關。因此 K=0 的核心風險是「單節點故障立即造成約 33.3% 的資料失去 primary 覆蓋（依文件進入 read-only）與額外的復原程序」，不是「communal 中的資料自動消失」；但 WARNING 6046 的 catastrophic data loss 用語提醒：metadata 沒有冗餘時，故障期間與復原期間的風險明顯高於 K=1。若資料可以重建（測試、匯入來源還在），這個風險可用重跑載入吸收；若資料是唯一副本，就不該只靠 K=0 運作。這也是為什麼本文把「節點故障後可以重啟」與「資料不會消失」分開寫：前者靠 K-Safe 與訂閱，後者靠 communal 與備份，兩者要各自驗證；值班文件若只寫「K=0 仍可讀寫」，會讓值班人員低估故障時的衝擊。

---

## 六、常見錯誤與反模式

1. **用節點數推論 K-Safe**：官方說 3 個以上 primary 節點會自動 K=1，但本機 3 個節點、`designed_fault_tolerance = 0`、`current_fault_tolerance = 0`，segment shard 各 0 個 secondary。**唯一可信的是 `v_monitor.system` 的欄位**，不是節點數。
2. **查 `v_catalog.ksafe`**：本機 25.4 回 `ERROR 4568: Relation "v_catalog.ksafe" does not exist`；`v_catalog.system_status` 也不存在。請查 `v_monitor.system`，或自己從 `node_subscriptions` 算每個 shard 的 primary / secondary 數。
3. **看到 `v_catalog.shards.is_replicated = t` 就以為全部都有 replicas**：那是 `replica` shard；三個 segment shard 的 `is_replicated` 都是 `f`，而且各只有 1 個 primary 訂閱者。
4. **把 `replica` 的 3 筆訂閱當成「每個 shard 都有 3 個訂閱者」**：彙總要看 shard 別；`segment0001`–`segment0003` 各只有 1 筆 ACTIVE。`replica` 有 3 筆是因為它是 replicated shard。
5. **以為 K=1 要 double communal 或 depot 容量**：依文件，EON 的 K 是 shard 訂閱冗餘；secondary 只保存 shard catalog metadata、不維護 depot，接手時直接讀 communal。容量帳要分開算：communal 持久性在物件儲存、depot 是本機快取、K-Safety 是訂閱冗餘。
6. **把「ElasticKSafety = 1」當成自動救援**：依 25.3 文件的中止條件，N=3、K=0 剩 2 台在線時不會新增訂閱；且新訂閱要取得 metadata 才能接手，不是瞬時。
7. **把 `critical_nodes` 的描述「cluster shutdown」直接套到 EON**：EON 25.3 文件說的是 read-only；本機沒有故障實測，不要用系統表說明文字去爭論語意，以官方 EON 章節為準。
8. **把 container 數 470／482／496 當資料傾斜**：真正的資料分布看列數／bytes，本機是 33.35%／33.33%／33.32%；container 數差異在前一篇 skew 診斷已拆開（小 container 與系統表貢獻）。

---

## 七、風險與建議

### 現在就能做（唯讀／低風險）

- **把 K-Safe 查詢放進巡檢**：`v_monitor.system` 的 `designed_fault_tolerance`、`current_fault_tolerance`、`node_down_count`；`v_catalog.node_subscriptions` 每個 shard 的 primary / secondary 數；`v_monitor.critical_nodes` 列數。也可以直接確認 `v_catalog.nodes.is_readonly` 全為 `f`、`active_events` 沒有 `event_code = 20`。
- **為「壞一台」寫好 Runbook**：本機的影響矩陣是「故障節點 → 它唯一的 segment shard → 約 33.3% 列 → read-only → 重啟節點」。先把這個對應表寫進值班文件，故障時不用現場猜。
- **明確定位 K=0 的適用邊界**：官方建議生產資料庫至少 K=1，K=0 適合測試、開發或可重建的資料。這台 `eondb` 是 3 節點共用測試叢集，K=0 可以接受；若承載任何不能被重建的資料，就該規畫升級。
- **備份與 K-Safety 分開治理**：K=0 不影響備份，備份也不取代 K=1。依文件，shard 訂閱變更可能影響物件層級還原，變更前後都要有一次完整備份與 restore point 記錄。本機本次沒有執行備份。
- **注意本機 active events 的磁碟警告**：三節點各有 `Low Disk Space`（77%）Warning，與 K-Safe 無關，但開啟 K=1 或做 rebalance 前應先確認 OS 磁碟空間。

### 需要變更（要窗口／要核准，本機未實測）

- **升 K-Safe 到 1**：依 25.3 文件流程是 superuser 執行 `SELECT MARK_DESIGN_KSAFE(1);`，再執行 `REBALANCE_SHARDS()` 讓訂閱設定生效（`MARK_DESIGN_KSAFE` 單獨呼叫不會立刻改訂閱）。本機有 3 個 primary 節點，符合 K=1 的最低節點數；`replica` 已有 3 筆訂閱，需要補的是 3 個 segment shard 的 secondary 訂閱。
- 變更前後的檢查表：`v_monitor.system.designed_fault_tolerance / current_fault_tolerance` 應由 0 變 1；每個 shard 至少 2 個訂閱者（目前 segment 各 0 個 secondary）；`critical_nodes` 不應再是全部 3 台（實際列數需變更後確認）；`v_catalog.node_subscriptions` 與 `v_monitor.node_states` 沒有非 ACTIVE 或 DOWN。**以上皆為文件導向，本機禁止執行，未實測。**
- 變更代價與注意事項：需要維護窗口（`REBALANCE_SHARDS` 會建立新訂閱並寫入 phase 紀錄，耗時依資料量與網路而定）；secondary 接手時直接讀 communal 可能讓查詢變慢；變更後執行一次新備份，避免物件層級還原受舊訂閱配置影響。
- **K=2 不在本機選項內**：需要至少 5 個 primary 節點，目前僅 3 個；要 K=2 得先加節點與 rebalance，屬於更大的變更。
- **故障演練**：本叢集禁止停節點，無法實測 read-only 行為、`ERROR 10422`／`10428`／`9099` 與 elastic K-safety 門檻；若要演練，應在可丟棄的測試叢集做，並先備份。

---

## 八、參考資料

- Vertica 25.3 官方文件：Data integrity and high availability in an Eon Mode database（K-Safety、quorum、shard coverage、elastic K-safety、read-only 模式、critical nodes）  
  https://docs.vertica.com/25.3.x/en/architecture/eon-concepts/data-integrity-and-high-availability-an-eon-db
- Vertica 25.3 官方文件：MARK_DESIGN_KSAFE（K 值設定，EON 需配合 REBALANCE_SHARDS）  
  https://docs.vertica.com/25.3.x/en/sql-reference/functions/management-functions/catalog-functions/mark-design-ksafe/
- Vertica 25.3 官方文件：REBALANCE_SHARDS  
  https://docs.vertica.com/25.3.x/en/sql-reference/functions/management-functions/eon-functions/rebalance-shards/
- Vertica 25.3 官方文件：CRITICAL_NODES 系統表  
  https://docs.vertica.com/25.3.x/en/sql-reference/system-tables/v-monitor-schema/critical-nodes/
- Vertica 25.3 官方文件：Designing for K-safety（K=1 需 3+ 節點、K=2 需 5+ 節點）  
  https://docs.vertica.com/25.3.x/en/admin/configuring-db/creating-db-design/creating-custom-designs/planning-your-design/designing-k-safety/
