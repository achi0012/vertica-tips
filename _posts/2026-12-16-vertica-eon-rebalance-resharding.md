---
layout: post
title: "EON 的 rebalance 與 resharding：搬的是 shard，不是資料檔"
date: 2026-12-16 05:00:00 +0800
categories: vertica eon operations
tags: [vertica, eon, rebalance, resharding, shard, node-subscription, scaling, 25.4]
description: "EON 擴充或縮減節點時，Vertica 不搬實體資料檔，而是改 shard 與節點的訂閱關係（REBALANCE_SHARDS），必要時再改 shard 數（RESHARD_DATABASE）。本機 3 節點 EON（v25.4.0-0、K-Safe=0）唯讀實測：default_namespace 有 3 個 segment shard 加 1 個 replica shard、6 筆 ACTIVE 訂閱；1,448 個 storage container、11.99 GB 平均分在三節點（差距 0.06%）；resharding_events 與 rebalance_operations 都是 0 筆，但 rebalance_table_status 已有 201 列，不能只看百分比判讀。"
image: /assets/images/og/vertica-eon-rebalance-resharding-zh.png
faq:
  - q: "EON 擴充節點時會搬動資料檔嗎？"
    a: "不會。EON 擴充或縮減節點改的是 shard 與節點的訂閱關係，不是 communal storage 裡的實體檔案。本機 3 節點叢集有 3 個 segment shard 加 1 個 replica shard、6 筆 ACTIVE 訂閱；1,448 個 storage container、11,987,598,320 bytes 分佈在三個節點為 3,997,363,839 / 3,995,253,707 / 3,994,980,774 bytes，最大差距只有 0.06%。新訂閱者需要時再從 communal storage 把資料抓進自己的 depot（本機各約 0.71% 用量）。"
  - q: "rebalance 和 resharding 差在哪裡？"
    a: "rebalance（REBALANCE_SHARDS）改的是「哪個節點訂閱哪個 shard」，shard 數不變；resharding（RESHARD_DATABASE）改的是 shard 的數量與 hash 邊界。前者常見於加減節點，後者用於調整 segment 數。官方文件說明 RESHARD_DATABASE 只改 default_namespace、需要全域 catalog lock，而且 communal storage 的容器不會立刻重切，要等 TM mergeout 或 DO_TM_TASK('RESHARDMERGEOUT')。本機 resharding_events 0 列，從未 reshard。"
  - q: "rebalance_table_status 有 201 列、其中 189 列 transferred_percent 是 100，代表正在 rebalance 嗎？"
    a: "不是。本機同時間 rebalance_operations 0 列、resharding_events 0 列、v_catalog.elastic_cluster.is_rebalance_running = false、version = 0，而且 201 列的 start_timestamp 與 end_timestamp 全是 NULL。這些列全是 rebalance_method = ELASTIC_CLUSTER、elastic_cluster_version = 0、is_latest = true；只看百分比會把 189 列誤判成進行中，應以 rebalance_operations 的 is_executing 與 is_rebalance_running 為準。"
  - q: "v_monitor.transactions 裡的 rebalance_shards 是擴縮節點的 rebalance 嗎？"
    a: "本機看到的是節點啟動時的內部交易。三次紀錄分別在 2026-12-08、12-12、12-15，都緊接在節點狀態轉為 UP 的時間點；最近兩次各花 62.90 ms 與 132.24 ms。同一時間 resharding_events 仍是 0、rebalance_operations 0、node_subscription_change_phases 也沒有新增列（31 列全在 2026-11-09）。"
  - q: "K-Safe=0 對 rebalance 有什麼風險？"
    a: "本機每個 segment shard 只有一個 primary 訂閱者，3 個節點全都列在 v_monitor.critical_nodes，SYSTEM 的 current_fault_tolerance 與 designed_fault_tolerance 都是 0。文件指出這種 sole subscriber 就是 critical node，失去它會失去 shard coverage，資料庫可能進入唯讀。擴縮節點時若同時有節點故障，沒有第二份訂閱可接手，風險比 K-Safe=1 高。"
  - q: "rebalance 做完後，之前的備份還能還原嗎？"
    a: "官方文件說 REBALANCE_SHARDS 之後，無法再從 rebalancing 之前建立的備份還原物件（完整備份仍可建立，也仍可還原整個資料庫）；建議 rebalance 後重新做一次完整備份。本機 rebalance_operations 0 列、沒有任何備份 snapshot 可驗證，此段為文件整理、未在本機實測。"
---
<!--
AI Summary: 在 3 節點 EON 叢集（v25.4.0-0、K-Safe=0）唯讀實測 rebalance 與 resharding 的實際狀態：namespace default_shard_count=3、v_catalog.shards 4 列（3 個 segment + 1 個 replica）、node_subscriptions 6 筆 ACTIVE（每節點 2 筆）。1,448 個 storage container、11,987,598,320 bytes 在 3 節點的 bytes 差距僅 0.06%，但 container 數是 470/482/496。resharding_events 0 列、rebalance_operations 0 列、elastic_cluster.version 0、is_rebalance_running=false；rebalance_table_status 卻有 201 列（189 列 transferred_percent=100、12 列 0，start/end 全 NULL），是只看百分比會誤判的陷阱。node_subscription_change_phases 31 列全在 2026-11-09，6 筆 CREATE 各 4 階段共 24 列、4 筆 drop subscription + 3 筆 drop object，CREATE 全批次 14.6 ms。啟動時出現 rebalance_shards 交易 62.90/132.24 ms，與 resharding_events 無關。3 個節點都列在 critical_nodes。
AI Keywords: Vertica, EON, rebalance, resharding, REBALANCE_SHARDS, RESHARD_DATABASE, shard, node subscriptions, node_subscription_change_phases, resharding_events, rebalance_operations, rebalance_table_status, elastic_cluster, K-Safe, 25.4
-->
<!--more-->

---

## 一、先講結論

「EON 要擴節點了，是不是要把幾 TB 的資料搬到新節點？要停機多久？」這是最常見的誤解。**EON 擴充或縮減節點，搬的是 shard 與節點的訂閱關係，不是 communal storage 裡的資料檔。** 新節點只要取得 shard 訂閱，查詢時再從 communal storage 把需要的資料抓進自己的 depot 即可；資料檔本身留在 communal，不需要重新切檔、也不必整批複製到新機。

本篇在本機 3 節點 EON 叢集上唯讀實測，結論如下（實測時間 2026-12-16 05:xx Asia/Taipei = 2026-12-15 21:xx UTC）：

| 問題 | 本機實測答案 |
|------|--------------|
| 有幾個 shard？ | **4 列**：1 個 `Replica` + 3 個 `Segment`（`default_shard_count = 3`） |
| 現在有幾筆訂閱？ | **6 筆 ACTIVE**，每節點 2 筆（1 個 segment + `replica`） |
| 節點之間的資料量平均嗎？ | 以 bytes 計幾乎完全平均：3,997,363,839 / 3,995,253,707 / 3,994,980,774，差距 **0.06%** |
| 有做過 resharding 嗎？ | **沒有**：`v_monitor.resharding_events` **0 列** |
| 有 rebalance 在跑嗎？ | **沒有**：`rebalance_operations` **0 列**、`elastic_cluster.is_rebalance_running = false` |
| 那 `rebalance_table_status` 的 201 列是什麼？ | 全部是 `ELASTIC_CLUSTER` 方法、version 0、`is_latest = true`，start/end 全 NULL；**不能只憑百分比判讀** |
| K-Safe=0 的風險是什麼？ | 3 個節點全部列在 `critical_nodes`，`current_fault_tolerance = 0`；每個 segment 只有一個 primary 訂閱者 |

一句話：**shard 訂閱是 catalog 裡的一份地圖，不是資料搬遷紀錄。** 本機最近一次節點狀態變化在 2026-12-15 18:41–19:01 UTC（台北時間 12-16 02:41–03:01），三個節點都經歷 `INITIALIZING → READY → UP`；同一時間 `v_monitor.transactions` 出現一筆 62.90 ms 的 `rebalance_shards` 啟動交易，但 `resharding_events` 與 `rebalance_operations` 仍都是 0 列。

![EON rebalance 與 resharding 的本機實測：3 節點、4 個 shard、6 筆 ACTIVE 訂閱，1,448 個 container 平均分佈，resharding_events 與 rebalance_operations 都是 0 列]({{ '/assets/images/eon-rebalance-shards.svg' | relative_url }}){: loading="lazy" }

---

## 二、實測環境

| 項目 | 值 |
|------|-----|
| 資料庫 | `eondb`（EON），3 節點，K-Safe = 0 |
| 版本 | `Vertica Analytic Database v25.4.0-0` |
| 節點 | `v_eondb_node0001`~`0003`（10.89.10.11~13），3 節點全 UP，型態 PERMANENT |
| 子叢集 | `default_subcluster`（3 個節點，全部 is_primary） |
| namespace | `default_namespace`（唯一 namespace），`default_shard_count = 3` |
| shard | 4 列：`replica`（Replica）+ `segment0001`~`segment0003`（Segment） |
| communal storage | `s3://verticadb/eondb`（另外 3 個節點各有 `DATA,TEMP` 與 `DEPOT` 路徑，共 7 條 storage location） |
| 資料量 | 1,448 個 storage container、11,987,598,320 bytes、1,099,952,582 列 |
| 實測方式 | `/usr/bin/python3 ~/.hermes/scripts/sched/connect_eondb.py --sql` |
| 目前 epoch | current 671 / AHM 670 / last_good 670 |

**全程唯讀。** 本篇只執行 `SELECT` 與系統表查詢；沒有 `REBALANCE_SHARDS`、沒有 `RESHARD_DATABASE`、沒有 `adminTools db_add_node`／`db_remove_node`、沒有改任何 config parameter、沒有增減節點、沒有 `DO_TM_TASK`、沒有備份或還原。

文中 bytes 皆為查詢回傳原值；GB 以 1,000,000,000 bytes 換算，GiB 以 1,073,741,824 bytes 換算。時間欄位輸出為 UTC（帶 `+00`），換算台北時間加 8 小時。

---

## 三、名詞對齊：三種「平衡」不是同一件事

Vertica 文件與實務對話常把幾件事都叫「rebalance」，但在 EON 它們動的物件完全不同：

| 動作 | 動什麼 | 不動什麼 | 何時發生 | 本機狀態／證據 |
|------|--------|----------|----------|----------------|
| **EON rebalance shards**（`REBALANCE_SHARDS`） | 哪個節點訂閱哪個 shard（catalog 訂閱關係） | shard 數、hash 邊界、communal 資料檔 | 手動呼叫；或移除節點、用 `db_add_subcluster -s` 加子叢集時自動 | `node_subscriptions` 6 筆；`node_subscription_change_phases` 31 列（全在 2026-11-09） |
| **EON resharding**（`RESHARD_DATABASE`） | `default_namespace` 的 shard 數量與 hash 邊界 | 不會立刻重切 communal 容器，之後靠 TM mergeout 對齊 | 手動呼叫（需全域 catalog lock） | `shards` 4 列；`resharding_events` 0 列 |
| **Elastic Cluster rebalance** | 節點上的 local segment／storage container 搬移（啟用 local segments 時） | — | 叢集拓樸變更後，elastic cluster version 遞增時 | `elastic_cluster.version = 0`、`is_local_segment_enabled = false`、`rebalance_operations` 0 列 |
| **Enterprise Mode rebalance**（`REBALANCE_CLUSTER`／`REBALANCE_TABLE`） | 實體 projection 資料的重新分段與搬移 | — | 增減節點後 | 本機是 EON，不適用；之前六月那篇講的是這個 |

文件在〈Eon Mode architecture〉寫得很直接：Enterprise Mode 擴充要重新切分並實體搬資料，可能停機 12、24 甚至 36 小時；EON 擴充時資料**不需要重新分段**，新節點只是訂閱 communal storage 裡既有的 shard，再把資料抓到 depot，資料庫在擴充過程中仍可用，時間是分鐘等級而不是小時。

反過來說，`REBALANCE_SHARDS` 也不是完全免費：官方文件說它的耗時大約隨 catalog 物件數線性成長，而且 session 結束會立刻中止；另外，**rebalance 之後就不能再從之前建立的備份還原個別物件**（完整備份仍可），文件建議 rebalance 後重做一次完整備份。這兩段是文件整理，本機唯讀所以沒有實際執行 rebalance。

---

## 四、實測一：目前的 shard 與訂閱長什麼樣

### 4.1 shard 清單：3 個 segment 加 1 個 replica

```sql
=> SELECT shard_name, shard_type, lower_hash_bound, upper_hash_bound,
          is_replicated, has_objects
   FROM v_catalog.shards ORDER BY shard_name;
```

```
 shard_name  | shard_type | lower_hash_bound | upper_hash_bound | is_replicated | has_objects
-------------+------------+------------------+------------------+---------------+-------------
 replica     | Replica    |                  |                  | t             | t
 segment0001 | Segment    |                0 |       1431655738 | f             | t
 segment0002 | Segment    |       1431655739 |       2863311477 | f             | t
 segment0003 | Segment    |       2863311478 |       4294967295 | f             | t
```

三個 segment 的 hash 範圍剛好把 32-bit 空間切成三等分（0–1,431,655,738、1,431,655,739–2,863,311,477、2,863,311,478–4,294,967,295），與 `default_namespace` 的 `default_shard_count = 3` 對應。`replica` 是額外的一個 `Replica` 型 shard，沒有 hash 邊界，三個節點都訂閱它。

```sql
=> SELECT namespace_name, is_default, default_shard_count FROM v_catalog.namespaces;
```

```
  namespace_name   | is_default | default_shard_count
-------------------+------------+---------------------
 default_namespace | t          |                   3
```

**注意：`default_shard_count = 3`，但 `v_catalog.shards` 有 4 列。** 把 `count(*) FROM v_catalog.shards` 直接當成「segment 數」會多算 1；要嘛加 `WHERE shard_type = 'Segment'`，要嘛心裡記得有這個 replica shard。

### 4.2 訂閱清單：6 筆 ACTIVE，每節點 2 筆

```sql
=> SELECT n.node_name, ns.shard_name, ns.subscription_state,
          ns.is_primary, ns.is_participating_primary, ns.is_resubscribing
   FROM v_catalog.nodes n
   LEFT JOIN v_catalog.node_subscriptions ns ON n.node_name = ns.node_name
   ORDER BY n.node_name, ns.shard_name;
```

```
     node_name     |  shard_name  | subscription_state | is_primary | is_participating_primary | is_resubscribing
-------------------+--------------+--------------------+------------+--------------------------+------------------
 v_eondb_node0001  | replica      | ACTIVE             | t          | t                        | f
 v_eondb_node0001  | segment0001  | ACTIVE             | t          | t                        | f
 v_eondb_node0002  | replica      | ACTIVE             | f          | t                        | f
 v_eondb_node0002  | segment0002  | ACTIVE             | t          | t                        | f
 v_eondb_node0003  | replica      | ACTIVE             | f          | t                        | f
 v_eondb_node0003  | segment0003  | ACTIVE             | t          | t                        | f
```

- **6 筆訂閱全部 `ACTIVE`**，每節點 2 筆：1 個 segment 加 `replica`。
- `is_primary`：`node0001` 在 `replica` 上是 primary，其他兩台在 `replica` 上是 secondary；三個 segment 各由對應節點當 primary。
- `is_resubscribing` 全部 `false`，`subscription_state` 沒有 `PENDING`／`REMOVING` 之類的過渡狀態——目前沒有訂閱變更在進行。
- `v_catalog.vs_node_subscriptions` 的 `type` 欄位也給出同一組事實：`node0001` 兩筆都是 `PRIMARY`，`node0002`、`node0003` 各一筆 `PRIMARY`（自己的 segment）與一筆 `SECONDARY`（`replica`）。

```sql
=> SELECT node_name, shard_name, is_participating, is_collaborating
   FROM v_catalog.session_subscriptions ORDER BY node_name, shard_name;
```

```
     node_name     |  shard_name  | is_participating | is_collaborating
-------------------+--------------+------------------+------------------
 v_eondb_node0001  | replica      | t                | f
 v_eondb_node0001  | segment0001  | t                | f
 v_eondb_node0002  | replica      | t                | f
 v_eondb_node0002  | segment0002  | t                | f
 v_eondb_node0003  | replica      | t                | f
 v_eondb_node0003  | segment0003  | t                | f
```

6 筆訂閱在目前 session 都參與查詢、沒有 collaborating（本機沒有 ECS 拆工）；查詢時三個節點各處理自己訂閱的 segment，另外都看得到 `replica`。

### 4.3 誰是 critical node：三個都是

因為 K-Safe = 0，每個 segment shard 只有一個訂閱者。`v_catalog.shards` 有 3 個 segment，而 `v_monitor.critical_nodes` 回傳 3 列：

```sql
=> SELECT node_name FROM v_monitor.critical_nodes ORDER BY node_name;
```

```
      node_name
---------------------
 v_eondb_node0001
 v_eondb_node0002
 v_eondb_node0003
```

```sql
=> SELECT node_count, current_fault_tolerance, designed_fault_tolerance,
          current_epoch, ahm_epoch, last_good_epoch, ros_used_bytes
   FROM system;
```

```
 node_count | current_fault_tolerance | designed_fault_tolerance | current_epoch | ahm_epoch | last_good_epoch |  ros_used_bytes
------------+-------------------------+--------------------------+---------------+-----------+-----------------+------------------
          3 |                       0 |                        0 |           671 |       670 |             670 |     11987598320
```

`current_fault_tolerance = 0`、`designed_fault_tolerance = 0`，三個節點全部是 critical node。文件對 critical node 的定義是：節點是某個 shard 的唯一訂閱者（sole subscriber），失去它就會失去該 shard 的 coverage，資料庫可能進入唯讀模式以維護資料一致性。**在這種組態下談 rebalance，風險比 K-Safe=1 高很多**：加節點前後若剛好有節點故障，沒有第二份訂閱可以接手。`v_monitor.node_evictions` 本機也是 0 列。

---

## 五、實測二：订阅異動紀錄（node_subscription_change_phases）

EON 沒有保留一份「shard 被搬到哪」的資料檔紀錄；它保留的是 **訂閱關係變更的階段紀錄**。本機 `v_catalog.node_subscription_change_phases` 有 31 列，全部發生在 DB 建立當天 2026-11-09。

### 5.1 31 列的組成：24 列 CREATE + 7 列 DROP

```sql
=> SELECT subscription_change_type, action, phase_result,
          count(*) AS n, min(end_time) AS first_end, max(end_time) AS last_end
   FROM v_catalog.node_subscription_change_phases
   GROUP BY 1, 2, 3 ORDER BY 4 DESC;
```

```
 subscription_change_type |              action              | phase_result | n |            first_end            |            last_end
--------------------------+----------------------------------+--------------+---+---------------------------------+---------------------------------
 CREATE SUBSCRIPTION      | COLLECT SHARD METADATA           | SUCCESS      | 6 | 2026-11-09 07:28:09.932380+00   | 2026-11-09 07:28:09.932397+00
 CREATE SUBSCRIPTION      | COLLECT SHARD METADATA WITH LOCK | SUCCESS      | 6 | 2026-11-09 07:28:09.938412+00   | 2026-11-09 07:28:09.938431+00
 CREATE SUBSCRIPTION      | COMMIT                           | SUCCESS      | 6 | 2026-11-09 07:28:09.945484+00   | 2026-11-09 07:28:09.945659+00
 CREATE SUBSCRIPTION      | INSTALL SHARD METADATA SMALL     | SUCCESS      | 6 | 2026-11-09 07:28:09.941356+00   | 2026-11-09 07:28:09.941373+00
 DROP SUBSCRIPTION        | drop subscription                | SUCCESS      | 4 | 2026-11-09 07:28:09.969163+00   | 2026-11-09 07:52:09.901082+00
 DROP SUBSCRIPTION        | drop object                      | SUCCESS      | 3 | 2026-11-09 07:52:09.919161+00   | 2026-11-09 07:52:09.921176+00
```

幾個可量化的細節：

- **6 筆 CREATE SUBSCRIPTION，每筆 4 個階段**（COLLECT SHARD METADATA → COLLECT SHARD METADATA WITH LOCK → INSTALL SHARD METADATA SMALL → COMMIT），共 24 列，全部 `SUCCESS`。
- 整批 6 筆 CREATE 從第一個階段開始（`07:28:09.931041`）到最後一個 COMMIT 結束（`07:28:09.945659`）只花 **14.6 毫秒**；每個階段 `new_content_size` 都是 **68,195 bytes**，`num_objs_affected = 0`。
- 7 列 DROP 中，**4 筆是 `drop subscription`、3 筆是 `drop object`**；全部 `SUCCESS`。

### 5.2 哪些訂閱被建立、哪些被移除

```sql
=> SELECT subscriber_node_name, shard_name, count(*) AS phases, min(start_time) AS started
   FROM v_catalog.node_subscription_change_phases
   WHERE subscription_change_type = 'CREATE SUBSCRIPTION'
   GROUP BY 1, 2 ORDER BY 1, 2;
```

```
 subscriber_node_name |  shard_name  | phases |            started
----------------------+--------------+--------+--------------------------------
 v_eondb_node0002     | replica      |      4 | 2026-11-09 07:28:09.931041+00
 v_eondb_node0002     | segment0001  |      4 | 2026-11-09 07:28:09.931041+00
 v_eondb_node0002     | segment0002  |      4 | 2026-11-09 07:28:09.931041+00
 v_eondb_node0003     | replica      |      4 | 2026-11-09 07:28:09.931041+00
 v_eondb_node0003     | segment0002  |      4 | 2026-11-09 07:28:09.931041+00
 v_eondb_node0003     | segment0003  |      4 | 2026-11-09 07:28:09.931041+00
```

```sql
=> SELECT subscriber_node_name, shard_name, action, start_time, end_time
   FROM v_catalog.node_subscription_change_phases
   WHERE subscription_change_type = 'DROP SUBSCRIPTION'
   ORDER BY start_time, end_time;
```

```
 subscriber_node_name |  shard_name  |       action        |            start_time            |             end_time
----------------------+--------------+---------------------+----------------------------------+----------------------------------
 v_eondb_node0002     | segment0001  | drop object         | 2000-01-01 00:00:00+00           | 2026-11-09 07:52:09.919161+00
 v_eondb_node0003     | segment0002  | drop object         | 2000-01-01 00:00:00+00           | 2026-11-09 07:52:09.921037+00
 v_eondb_node0001     | segment0003  | drop object         | 2000-01-01 00:00:00+00           | 2026-11-09 07:52:09.921176+00
 v_eondb_node0001     | segment0002  | drop subscription   | 2026-11-09 07:28:09.969146+00    | 2026-11-09 07:28:09.969163+00
 v_eondb_node0002     | segment0001  | drop subscription   | 2026-11-09 07:52:09.900962+00    | 2026-11-09 07:52:09.901002+00
 v_eondb_node0003     | segment0002  | drop subscription   | 2026-11-09 07:52:09.901032+00    | 2026-11-09 07:52:09.901051+00
 v_eondb_node0001     | segment0003  | drop subscription   | 2026-11-09 07:52:09.901066+00    | 2026-11-09 07:52:09.901082+00
```

（3 筆 `drop object` 的 `start_time` 在系統表裡是 `2000-01-01 00:00:00+00`，這是實查原值；`end_time` 才是實際完成時間。）

把 CREATE 與 DROP 對起來看：先建立了 6 筆訂閱，之後移除 4 筆（`node0001/segment0002`、`node0002/segment0001`、`node0003/segment0002`、`node0001/segment0003`），最後留下目前看到的 6 筆 ACTIVE：

- `node0001`：`replica`、`segment0001`
- `node0002`：`replica`、`segment0002`
- `node0003`：`replica`、`segment0003`

這 31 列全部是 **catalog 中繼資料的訂閱變更**，不是資料檔複製。整個變更集中在 2026-11-09 07:28:09 到 07:52:09（約 24 分鐘），之後到今天快一個月，`node_subscription_change_phases` 沒有任何新列。

### 5.3 訂閱狀態演進：catalog_subscription_changes

同一件事在 `v_catalog.catalog_subscription_changes` 以狀態轉換記錄下來，共 31 列：

```sql
=> SELECT old_state, new_state, count(*) AS n
   FROM v_catalog.catalog_subscription_changes
   GROUP BY 1, 2 ORDER BY 3 DESC, 1, 2;
```

```
 old_state | new_state | n
-----------+-----------+---
           | PENDING   | 6
 PENDING   | PASSIVE   | 6
 PASSIVE   | ACTIVE    | 6
 ACTIVE    | ACTIVE    | 4
 ACTIVE    | REMOVING  | 4
 REMOVING  |           | 4
 REMOVING  | REMOVING  | 1
```

狀態路徑是 `（無）→ PENDING → PASSIVE → ACTIVE` 與 `ACTIVE /（無）→ REMOVING →（移除）`。這也解釋了為什麼只看 `node_subscriptions` 只會看到最後的 ACTIVE —— 中間的 PENDING、PASSIVE、REMOVING 都在這兩張歷史表裡。

---

## 六、實測三：三個「0 列」與一個「201 列」的閱讀陷阱

### 6.1 沒有 resharding，也沒有 rebalance 操作紀錄

```sql
=> SELECT count(*) FROM v_monitor.resharding_events;
 0
=> SELECT count(*) FROM v_monitor.rebalance_operations;
 0
=> SELECT version, is_enabled, is_local_segment_enabled,
          is_rebalance_running, scaling_factor, maximum_skew_percent
   FROM v_catalog.elastic_cluster;
```

```
 version | is_enabled | is_local_segment_enabled | is_rebalance_running | scaling_factor | maximum_skew_percent
---------+------------+--------------------------+----------------------+----------------+----------------------
       0 | t          | f                        | f                    |              4 |                   15
```

- `v_monitor.resharding_events` **0 列**：這張表監控歷史與進行中的 resharding（欄位有 `old_shard_name`、`old_shard_lower_bound`、`old_shard_upper_bound`、`catalog_size`、`running_status`），0 列表示這個 DB 建立以來沒有執行過 `RESHARD_DATABASE`。文件提到節點上只會記 `RESHARDED`／`RUNNING`，`START`／`COMPLETE` 只記在 initiator；本機連這些都沒有。
- `v_monitor.rebalance_operations` **0 列**：這張表記歷史與進行中的 rebalance 操作（`operation_name`、`operation_status`、`is_executing`、`operation_start_timestamp` 等），0 列表示沒有可追蹤的 rebalance 操作。
- `v_catalog.elastic_cluster`：`version = 0`、`is_rebalance_running = false`、`is_local_segment_enabled = false`。文件說明 `scaling_factor` 與 `maximum_skew_percent` **只在啟用 local segments 時有意義**；本機 `is_local_segment_enabled = false`，所以這兩個值（4 與 15）不能拿來當這台叢集的 skew 門檻或容量指標。`version` 欄位文件定義是「每次叢集拓樸變更遞增」，停在 0 也符合「沒有節點增減」的現況。

### 6.2 但 `rebalance_table_status` 有 201 列

```sql
=> SELECT count(*) AS rows_, count(DISTINCT table_id) AS tables,
          sum(to_separate_bytes) AS to_sep, sum(separated_bytes) AS sep,
          sum(to_transfer_bytes) AS to_xfer, sum(transferred_bytes) AS xfer
   FROM v_monitor.rebalance_table_status;
```

```
 rows_ | tables |   to_sep   | sep | to_xfer | xfer
-------+--------+------------+-----+---------+------
   201 |    201 | 7984676125 |   0 |     192 |    0
```

```sql
=> SELECT rebalance_method, is_latest, elastic_cluster_version, count(*) AS n
   FROM v_monitor.rebalance_table_status
   GROUP BY 1, 2, 3;
```

```
 rebalance_method | is_latest | elastic_cluster_version | n
------------------+-----------+-------------------------+-----
 ELASTIC_CLUSTER  | t         |                       0 | 201
```

```sql
=> SELECT separated_percent, transferred_percent, count(*) AS n
   FROM v_monitor.rebalance_table_status
   GROUP BY 1, 2 ORDER BY 3 DESC;
```

```
 separated_percent | transferred_percent | n
-------------------+---------------------+-----
              0.00 |              100.00 | 189
              0.00 |                0.00 |  12
```

201 列的 `start_timestamp` 與 `end_timestamp` 全部是 NULL，`separated_bytes`／`transferred_bytes` 都是 0；`to_separate_bytes` 加總 7,984,676,125 bytes，`to_transfer_bytes` 合計只有 **192 bytes**（分布在 12 張表，最大是 `mtk.partition_columns` 的 162 bytes）。佔 `to_separate_bytes` 最多的是三張表：

```sql
=> SELECT table_schema, table_name, to_separate_bytes, to_transfer_bytes
   FROM v_monitor.rebalance_table_status
   ORDER BY to_separate_bytes DESC LIMIT 3;
```

```
 table_schema |      table_name       | to_separate_bytes | to_transfer_bytes
--------------+-----------------------+-------------------+-------------------
 mtk          | partition_columns     |        5905135315 |               162
 public       | vsmart_test           |         256079872 |                 6
 ADA          | GCIS_Companyinfo_CmpB |         227754033 |                 6
```

`v_monitor.rebalance_projection_status` 也一樣：206 列、206 個 projection，`to_separate_bytes` 合計同樣是 7,984,676,125、`to_transfer_bytes` 192、`separated_bytes`／`transferred_bytes` 0，全部 `ELASTIC_CLUSTER`、version 0、`is_latest = true`。

**這就是本篇最重要的閱讀陷阱：** Vertica 舊版 KB 曾給出「`separated_percent + transferred_percent = 200` 才是 REBALANCED、介於 0 和 200 之間是 REBALANCING」的判斷式。如果把它套到本機這 201 列，189 列會被判成「REBALANCING」——但同時 `rebalance_operations` 是 0 列、`resharding_events` 0 列、`is_rebalance_running = false`、`start_timestamp` 全是 NULL。**百分比欄位本身不能證明有 rebalance 正在跑**；判斷是否進行中，要看 `rebalance_operations.is_executing`、`v_catalog.elastic_cluster.is_rebalance_running`，以及有沒有實際的 start/end 時間。至於這 201 列的 `to_separate_bytes` 為何在本機是 7.98 GB（約現有 11.99 GB ROS 的 66.6%）、而 `transferred_percent` 是 100 但 `transferred_bytes` 是 0，文件沒有針對這種「非執行中」狀態的列給出逐欄解釋；本篇只照實記錄查到的值，不替它編原因，也不建議拿它當待辦清單或容量估算。

### 6.3 啟動時的 `rebalance_shards` 交易不是擴縮 rebalance

`v_monitor.transactions` 裡確實有 `rebalance_shards` 字樣，但看時間點就知道它不是節點擴縮：

```sql
=> SELECT description, start_timestamp, end_timestamp,
          round(extract(epoch FROM (end_timestamp - start_timestamp)) * 1000, 2) AS ms
   FROM v_monitor.transactions
   WHERE description ILIKE '%rebalance_shards%'
      OR description ILIKE '%Remove out-of-date sharded storage catalog%'
   ORDER BY start_timestamp DESC;
```

```
                       description                        |         start_timestamp         |          end_timestamp          |    ms
----------------------------------------------------------+---------------------------------+---------------------------------+----------
 Txn: a000000001db1d 'rebalance_shards'                   | 2026-12-15 19:01:15.132299+00   | 2026-12-15 19:01:15.195203+00   |   62.90
 Txn: a000000001db1b 'Remove out-of-date sharded storage catalog' | 2026-12-15 19:01:15.132241+00 | 2026-12-15 19:01:15.151828+00 | 19.59
 Txn: a000000001b385 'rebalance_shards'                   | 2026-12-12 22:25:50.938888+00   | 2026-12-12 22:25:51.071125+00   |  132.24
 Txn: a000000001b388 'Remove out-of-date sharded storage catalog' | 2026-12-12 22:25:50.938538+00 | 2026-12-12 22:25:50.947926+00 | 9.39
 Txn: a0000000017db2 'Remove out-of-date sharded storage catalog' | 2026-12-08 22:31:34.852047+00 |                                |
 Txn: a0000000017db1 'rebalance_shards'                   | 2026-12-08 22:31:34.852033+00   |                                |
```

對照節點狀態歷史，這三次都緊接在節點啟動之後：

```sql
=> SELECT node_name, node_state, event_timestamp
   FROM (SELECT *, row_number() OVER (PARTITION BY node_name ORDER BY event_timestamp DESC) AS rn
         FROM v_monitor.node_states) x
   WHERE rn <= 3 ORDER BY node_name, event_timestamp;
```

```
     node_name     |   node_state   |          event_timestamp
-------------------+----------------+---------------------------------
 v_eondb_node0001  | INITIALIZING   | 2026-12-15 18:41:04.956004+00
 v_eondb_node0001  | READY          | 2026-12-15 19:01:15.119310+00
 v_eondb_node0001  | UP             | 2026-12-15 19:01:15.121547+00
 v_eondb_node0002  | INITIALIZING   | 2026-12-15 19:01:14.449091+00
 v_eondb_node0002  | READY          | 2026-12-15 19:01:15.120501+00
 v_eondb_node0002  | UP             | 2026-12-15 19:01:15.120649+00
 v_eondb_node0003  | INITIALIZING   | 2026-12-15 18:50:19.898967+00
 v_eondb_node0003  | READY          | 2026-12-15 19:01:15.119137+00
 v_eondb_node0003  | UP             | 2026-12-15 19:01:15.123533+00
```

`v_monitor.node_states` 共 63 列，三個節點各 21 列（DOWN 3、SHUTDOWN 3、INITIALIZING 5、READY 5、UP 5）；最近一次全部回到 UP 是 2026-12-15 19:01:15 UTC（台北 12-16 03:01）。`node0001` 的 `rebalance_shards` 交易開始於 `19:01:15.132299`，也就是 `node0003` 變 UP（`19:01:15.123533`）之後 8.8 ms。這段期間 `node_subscription_change_phases` 沒有新增任何列、`resharding_events` 仍 0 列、`rebalance_operations` 仍 0 列。

**結論：** 啟動時的 `rebalance_shards` 是節點加入叢集時的內部對齊交易，耗時是毫秒級（本機 62.90 ms 與 132.24 ms），與文件描述的節點擴縮 `REBALANCE_SHARDS`、或 `RESHARD_DATABASE` 不是同一種可觀測事件。看到這個交易字串不要直接當成「昨天晚上有人對叢集做了 rebalance」。

---

## 七、實測四：資料分佈、容器數與 depot

### 7.1 三個節點的 bytes 幾乎一樣，容器數不一樣

```sql
=> SELECT node_name, count(*) AS containers, count(DISTINCT projection_id) AS projs,
          sum(used_bytes) AS bytes, sum(total_row_count) AS rows_
   FROM v_monitor.storage_containers GROUP BY 1 ORDER BY 1;
```

```
     node_name     | containers | projs |    bytes    |    rows_
-------------------+------------+-------+-------------+-------------
 v_eondb_node0001  |        470 |   188 |  3997363839 | 366828177
 v_eondb_node0002  |        482 |   193 |  3995253707 | 366627162
 v_eondb_node0003  |        496 |   185 |  3994980774 | 366497243
```

- 三個節點的 **bytes** 分別是 3,997,363,839 / 3,995,253,707 / 3,994,980,774，合計 11,987,598,320；最大與最小差 2,383,065 bytes，只有 **0.06%**，換算各節點佔比是 33.35% / 33.33% / 33.33%。
- **container 數**卻是 470 / 482 / 496，差距 5.24%。如果拿 `count(*)` 當平衡指標，會誤以為 node0003 比 node0001 多背了 5% 的資料；以 bytes 看其實只差 0.06%。
- `v_monitor.projection_storage` 每個節點都是 **434 列**（每節點 716 / 723 / 745 個 ROS），bytes 與上表一致；`SYSTEM.ros_used_bytes` 也是 11,987,598,320。

為什麼會這樣？shard 的切分是 **hash 範圍三等分**，不是「容器數三等分」。不同 projection 的 ROS 大小差很多（最大的 `mtk.partition_columns_super` 一個節點就佔 2.95 GB，三個節點合計 8.86 GB，佔全叢集 73.9%），所以容器數可以差 5%，bytes 仍然幾乎相等。**看 EON 平衡一律看 bytes，不要看 container 數。**

### 7.2 Depot 用量：三節點都只用了 0.71%

```sql
=> SELECT node_name, max_size_bytes, current_usage_bytes
   FROM v_monitor.depot_sizes ORDER BY node_name;
```

```
     node_name     | max_size_bytes  | current_usage_bytes
-------------------+-----------------+---------------------
 v_eondb_node0001  | 566381859840    |          4017444681
 v_eondb_node0002  | 566381859840    |          4015351373
 v_eondb_node0003  | 566381859840    |          4015074416
```

每個節點的 depot 上限都是 566,381,859,840 bytes（約 527.48 GiB），目前用量是 4,017,444,681 / 4,015,351,373 / 4,015,074,416 bytes，各約 **0.71%**；三節點合計 12,047,870,470 bytes，比 `storage_containers` 的 11,987,598,320 bytes 多 60,272,150 bytes。本篇只照實並列兩個來源的數字，不推測差異來源。**depot 不是 shard 的永久儲存，只是本機快取**；rebalance 改變訂閱後，新訂閱者不會去「接收」舊節點的 depot 檔案，而是依需要從 communal storage 重新抓取、填自己的 depot。這也解釋了為什麼 EON 擴節點可以分鐘級完成：真正的工作是改訂閱與暖機，不是把 11.99 GB 從一台複製到另一台。

---

## 八、成本分析：這次量到什麼、哪些只能看文件

| 項目 | 本機量到／查到 | 備註 |
|------|----------------|------|
| shard 數 | 4（3 Segment + 1 Replica） | `default_shard_count = 3` 只算 segment |
| 目前訂閱 | 6 筆 ACTIVE，每節點 2 筆 | `is_resubscribing = false` |
| 訂閱變更歷史 | 31 列，全部 2026-11-09 | 6 CREATE×4 階段 + 4 drop subscription + 3 drop object |
| CREATE 全批階段耗時 | 14.6 ms（07:28:09.931041→07:28:09.945659） | 每階段處理 68,195 bytes catalog 內容 |
| 啟動 `rebalance_shards` 交易 | 62.90 ms（12-15）、132.24 ms（12-12） | 緊接節點 UP；不是 `resharding_events` |
| `resharding_events` | 0 列 | 從未 `RESHARD_DATABASE` |
| `rebalance_operations` | 0 列 | 無進行中／歷史操作 |
| `elastic_cluster.version` | 0 | 無拓樸變更紀錄 |
| `storage_containers` | 1,448 列、11,987,598,320 bytes | 三節點 bytes 差 0.06% |
| 三節點 depot 用量 | 4.017 / 4.015 / 4.015 GB，各 0.71% | 上限 566.38 GB |

**本機沒有實測的部分**（唯讀限制以下）：

- `REBALANCE_SHARDS` 的實際耗時與對查詢的影響——本機沒有節點增減，也沒有執行，只有 2026-11-09 建庫時的訂閱建立階段可以佐證 catalog 操作的毫秒級成本。文件說它的時間大約與 catalog 物件數成正比，且 session 中斷會中止操作。
- `RESHARD_DATABASE` 的實際執行、rollback 行為、以及對 `RESHARDMERGEOUT` 的影響——本機 `resharding_events` 0 列，沒有可觀察的執行。文件說它需要全域 catalog lock（GCLX）、不影響多數查詢但可能影響資料載入與 DDL，且不會立刻改變 communal storage 的容器，之後由 TM 的 reflex mergeout 對齊；可用 `DO_TM_TASK('RESHARDMERGEOUT')` 立即觸發。
- 加減節點時 `adminTools db_add_node`／`db_remove_node` 的實際行為——本機 SOP 禁止增減節點。文件說移除節點會自動 rebalance shards；用 `db_add_subcluster -s` 加新子叢集也會自動；但**把節點加到既有子叢集後，新節點還沒有訂閱，要自己呼叫 `REBALANCE_SHARDS`**（或帶子叢集名）。
- rebalance 後舊備份無法還原個別物件——文件說明，未在本機重現。
- K-Safe=1 以上的 shard 訂閱排列（本機是 K-Safe=0，只有單一 primary 訂閱者）。

---

## 九、常見錯誤與反模式

**1. 以為 EON 加節點要搬資料檔、要停機數小時**

Enterprise Mode 的 rebalance 是把 projection 資料重新分段、實體搬遷；EON 是新增節點訂閱既有 shard，再從 communal storage 暖 depot。文件明說 EON 擴充時資料不需要重新分段、資料庫保持可用。本機 1,448 個 container、11.99 GB 在三個節點之間是 33.35/33.33/33.33%，並不是靠「搬檔」得到這個結果——資料本來就按 shard 的 hash 邊界寫在 communal。

**2. 把 `rebalance_table_status` 的百分比當成目前進度**

本機 201 列中 189 列 `transferred_percent = 100.00`、`separated_percent = 0.00`，但 `transferred_bytes` 全是 0，且 `rebalance_operations` 0 列、`is_rebalance_running = false`、`start_timestamp` 全是 NULL。舊 KB 的「0 < separated+transferred < 200 → REBALANCING」公式會把這 189 列全判成進行中。判斷是否正在跑，優先看 `v_monitor.rebalance_operations WHERE is_executing = true`、`SELECT is_rebalance_running FROM v_catalog.elastic_cluster`，以及 `resharding_events` 有沒有新列；`rebalance_table_status` 的 TO_* 欄位只適合在確認有操作進行時參考，且文件說它們只對當前 `elastic_cluster_version` 有效。

**3. 把啟動時的 `rebalance_shards` 交易誤認成有人擴縮節點**

本機 `v_monitor.transactions` 的三筆 `rebalance_shards` 全部緊接在節點啟動（2026-12-08、12-12、12-15），最近兩筆只花 62.90 ms 與 132.24 ms；同時 `v_catalog.elastic_cluster.version` 停在 0、`resharding_events` 0 列、`node_subscription_change_phases` 沒有新列。真正的擴縮 rebalance 會改變訂閱關係（`node_subscription_change_phases` 會出現新列、`elastic_cluster.version` 會遞增），不會只是一筆毫秒級交易。

**4. 用 `default_shard_count` 直接當 shard 總數**

本機 `v_catalog.namespaces.default_shard_count = 3`，但 `v_catalog.shards` 有 4 列（多一個 `Replica` 型 shard）。查 shard 數要加 `WHERE shard_type = 'Segment'`，不然會把 replica shard 算進去；反過來，只看 segment 數又會漏掉 replica shard 也有自己的訂閱（3 個節點都訂閱 replica）。

**5. 拿 container 數判斷資料平衡**

本機 container 數 470 / 482 / 496，看起來 node0003 多背 5.24%；bytes 卻是 3,997,363,839 / 3,995,253,707 / 3,994,980,774，只差 0.06%。container 大小受 projection 與 partition 影響，差異很大，平衡要看 `sum(used_bytes)`。

**6. 在 K-Safe=0 的叢集上做擴縮，卻假設有備援**

本機 `critical_nodes` 有 3 列（三個節點全列），`current_fault_tolerance = 0`。文件說只有一個訂閱者的 shard，其 primary 節點就是 critical node；失去它會失去 shard coverage，資料庫可能進入唯讀。K-Safe=0 時任何節點掉都可能讓叢集失去 coverage，擴縮前必須先確認節點健康與備份。

**7. 以為 `RESHARD_DATABASE` 完， communal 的容器馬上變新的**

文件明確說 `RESHARD_DATABASE` 不會立即改變 communal storage 的 storage container；新 shard 仍然指向既有容器，查詢時多一層過濾，之後靠 TM 的 reflex mergeout 對齊，也可以用 `DO_TM_TASK('RESHARDMERGEOUT')` 立即觸發。本機沒有實測這一步（`resharding_events` 0 列），這段是文件整理。

**8. 把 `elastic_cluster.scaling_factor`／`maximum_skew_percent` 當成這台叢集的設定目標**

本機 `is_local_segment_enabled = false`，文件說這兩個欄位只在啟用 local segments 時有意義；把它們當成「本機 skew 門檻 15%」或「scaling factor 4」來調參，會調錯對象。

---

## 十、風險與建議

**現在就能做（唯讀、低風險）**

- 先看 shard 與訂閱：
  ```sql
  SELECT shard_name, shard_type, lower_hash_bound, upper_hash_bound
  FROM v_catalog.shards ORDER BY shard_name;

  SELECT node_name, count(*) AS subs,
         sum(CASE WHEN is_primary THEN 1 ELSE 0 END) AS primary_subs
  FROM v_catalog.node_subscriptions GROUP BY 1 ORDER BY 1;

  SELECT node_name, shard_name, subscription_state, is_primary, is_resubscribing
  FROM v_catalog.node_subscriptions ORDER BY 1, 2;
  ```
- 檢查有沒有訂閱變更正在進行：`SELECT * FROM v_catalog.node_subscriptions WHERE subscription_state <> 'ACTIVE' OR is_resubscribing;`（本機 0 列）。
- 檢查是否真的在 rebalance／reshard：
  ```sql
  SELECT is_rebalance_running, version, is_local_segment_enabled
  FROM v_catalog.elastic_cluster;
  SELECT count(*) FROM v_monitor.rebalance_operations WHERE is_executing;
  SELECT count(*) FROM v_monitor.resharding_events;
  ```
- 檢查 K-Safe 與 critical node：
  ```sql
  SELECT current_fault_tolerance, designed_fault_tolerance FROM system;
  SELECT node_name FROM v_monitor.critical_nodes ORDER BY 1;
  ```
- 檢查資料平衡用 bytes，不要用容器數：
  ```sql
  SELECT node_name, count(*) AS containers, sum(used_bytes) AS bytes
  FROM v_monitor.storage_containers GROUP BY 1 ORDER BY 1;
  ```
- 要追歷史訂閱變更，看 `v_catalog.node_subscription_change_phases`（哪一筆訂閱、哪個 shard、哪個階段、成功或失敗）與 `v_catalog.catalog_subscription_changes`（狀態演進）；本機全部集中在 2026-11-09。

**需要變更（要窗口、要核准）**

- `SELECT REBALANCE_SHARDS();` 或 `SELECT REBALANCE_SHARDS('subcluster');`：重新分配 shard 訂閱，耗時隨 catalog 物件數成長，session 結束即中止；rebalance 後舊備份不能再還原個別物件，**做完要重新做完整備份**。
- `SELECT RESHARD_DATABASE(n);`：改 `default_namespace` 的 shard 數與邊界，需全域 catalog lock，期間可能影響載入與 DDL；完成後容器不會立即重切，必要時用 `DO_TM_TASK('RESHARDMERGEOUT')`。
- `adminTools db_add_node`／`db_remove_node`／`db_add_subcluster`：會改動叢集拓樸與節點，可能觸發自動 rebalance shards；本機禁止執行。
- `ENABLE_ELASTIC_CLUSTER()`、`ENABLE_LOCAL_SEGMENTS()`、`SET_SCALING_FACTOR()`：會改變 elastic cluster 行為與 `elastic_cluster.version`，本機未啟用 local segments，不在本次驗證範圍。
- 調整任何 rebalance／mergeout 相關參數（本機可見 `EnableBackgroundReshardMergeout = 1`、`EnableBatchSubscriptions = 1`、`RebalanceDataMode = 0`）都需要變更窗口與影響評估。

**明確未在本機實測的部分**

1. `REBALANCE_SHARDS` 的實際執行時間、鎖行為與查詢影響。
2. `RESHARD_DATABASE` 的實際執行、rollback 條件、以及 `RESHARDMERGEOUT` 的效果。
3. 節點加減（`adminTools db_add_node`／`db_remove_node`／`db_add_subcluster`）與其自動 rebalance。
4. rebalance 之後舊備份無法還原個別物件的實際錯誤訊息。
5. K-Safe ≥ 1 時每個 shard 多個訂閱者的配置（本機 K-Safe=0）。
6. 大量節點（例如 6、12 節點）或 ECS  collaborating 的配置；本機只有 3 節點、6 筆訂閱、`is_collaborating` 全為 false。

---

## 十一、參考資料

- Vertica 25.4 Documentation — Eon Mode architecture：<https://docs.vertica.com/25.4.x/en/architecture/eon-concepts/eon-architecture>
- Vertica 25.4 Documentation — Adding and removing nodes from subclusters：<https://docs.vertica.com/25.4.x/en/eon/managing-subclusters/adding-and-removing-nodes-from-subclusters>
- Vertica 25.4 Documentation — Reshard the default namespace：<https://docs.vertica.com/25.4.x/en/eon/scaling-your-eon-db/change-number-of-shards-db>
- Vertica 25.4 Documentation — RESHARD_DATABASE：<https://docs.vertica.com/25.4.x/en/sql-reference/functions/management-functions/eon-functions/reshard-db>
- Vertica 25.4 Documentation — REBALANCE_SHARDS：<https://docs.vertica.com/25.4.x/en/sql-reference/functions/management-functions/eon-functions/rebalance-shards>
- Vertica 25.4 Documentation — SHARDS system table：<https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-catalog-schema/shards/>
- Vertica 25.4 Documentation — NODE_SUBSCRIPTIONS：<https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-catalog-schema/node-subscriptions/>
- Vertica 25.4 Documentation — NODE_SUBSCRIPTION_CHANGE_PHASES：<https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-catalog-schema/node-subscription-change-phases/>
- Vertica 25.4 Documentation — ELASTIC_CLUSTER：<https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-catalog-schema/elastic-cluster/>
- Vertica 25.4 Documentation — REBALANCE_TABLE_STATUS：<https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-monitor-schema/rebalance-table-status/>
- Vertica 25.4 Documentation — REBALANCE_PROJECTION_STATUS：<https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-monitor-schema/rebalance-projection-status/>
- Vertica 25.4 Documentation — REBALANCE_OPERATIONS：<https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-monitor-schema/rebalance-operations>
- Vertica 25.4 Documentation — RESHARDING_EVENTS：<https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-monitor-schema/resharding-events/>
- Vertica 25.4 Documentation — Monitoring elastic cluster rebalancing：<https://docs.vertica.com/25.4.x/en/admin/monitoring/monitoring-elastic-cluster-rebalancing/>
- Vertica 25.4 Documentation — Local data segmentation：<https://docs.vertica.com/25.4.x/en/admin/managing-db/managing-nodes/elastic-cluster/local-data-segmentation/>
