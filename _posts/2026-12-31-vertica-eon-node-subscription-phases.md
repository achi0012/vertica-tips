---
layout: post
title: "EON 的 node subscription 變更階段：31 筆 phase 紀錄在說什麼"
date: 2026-12-31 05:00:00 +0800
categories: vertica eon operations
tags: [vertica, eon, node-subscription, phases, resizing, operations]
description: "EON 加減節點時，subscription 不是一步改完，而是走過 PENDING → PASSIVE → ACTIVE → REMOVING 的狀態流程，每個階段再拆成 phase 並寫入 v_catalog.node_subscription_change_phases。本機 3 節點 eondb 唯讀實查：該表共 31 筆，全部集中在 2026-11-09 叢集建立當天——6 筆 CREATE 各跑 4 個 phase（共 24 筆，整批 6 筆並行只花 14.618 ms，合計 68,195 bytes 的 shard metadata），另有 4 筆 drop subscription 與 3 筆 drop object。之後四次叢集重啟沒有再新增任何一筆，因為重啟記在 v_monitor.node_states，不是這裡。"
image: /assets/images/og/vertica-eon-node-subscription-phases-zh.png
faq:
  - q: "EON 的 node subscription 變更為什麼不是一步完成？"
    a: "因為一個 subscription 要經過 PENDING → PASSIVE → ACTIVE（移除時再走 REMOVING → 消失）的狀態流程，每個狀態轉換又拆成多個 phase。本機 v_catalog.node_subscription_change_phases 的 31 筆就是 2026-11-09 建立叢集時留下的：6 筆 CREATE SUBSCRIPTION 各 4 個 phase（COLLECT SHARD METADATA、COLLECT SHARD METADATA WITH LOCK、INSTALL SHARD METADATA SMALL、COMMIT）共 24 筆，加上 4 筆 drop subscription 與 3 筆 drop object；v_catalog.catalog_subscription_changes 也剛好 31 筆，記錄 PENDING→PASSIVE→ACTIVE→REMOVING 的狀態轉換。"
  - q: "31 筆 phase 紀錄裡哪個階段最慢？"
    a: "COLLECT SHARD METADATA WITH LOCK 最慢：6 筆介於 6.014–6.033 ms（平均 6.026 ms），其次是 COMMIT 的 4.106–4.281 ms（平均 4.23 ms）、INSTALL SHARD METADATA SMALL 的 2.924–2.941 ms（平均 2.935 ms），COLLECT SHARD METADATA 只要 1.339–1.356 ms（平均 1.35 ms）。6 筆訂閱的 4 個 phase 是並行交錯的，整批從第一個 phase 開始到最後一個 COMMIT 結束共 14.618 ms。"
  - q: "為什麼有 phase 的 start_time 是 2000-01-01？"
    a: "那是 drop object 這類 phase 的哨兵值。本機 3 筆 drop object（subscription_oid = -1、num_objs_affected = 1、end_time 都是 2026-11-09 07:52:09.919–.921）的 start_time 都是 2000-01-01 00:00:00+00，直接算 end_time - start_time 會得到約 847,525,929,921 ms（847 兆毫秒）。計算 phase 耗時時要排除 action = 'drop object'，drop subscription 本身只有 0.016–0.040 ms。"
  - q: "怎麼判斷 EON 的 subscription 變更做完了？"
    a: "四個唯讀檢查一起看：(1) v_catalog.node_subscriptions 沒有 subscription_state <> 'ACTIVE' 的列（本機 6 筆全 ACTIVE）；(2) 每個 segment shard 至少有一個 primary 訂閱者（本機 segment0001–0003 各 1 個、replica 3 個訂閱其中 1 個 primary）；(3) node_subscription_change_phases 沒有 phase_result <> 'SUCCESS'、retried <> 0 或 phase_limit_reached 的列；(4) resharding_events 與 rebalance_operations 都是 0 列、v_catalog.elastic_cluster.is_rebalance_running = false、v_monitor.node_states 最新狀態三個節點都是 UP。"
  - q: "節點重啟會在 phase 表留下紀錄嗎？"
    a: "不會。本機 v_monitor.node_states 有 63 列，三個節點各有 5 次 INITIALIZING / READY / UP（共 5 個啟動週期，最後一次在 2026-12-15 18:41–19:01 UTC），但 node_subscription_change_phases 仍然是 31 筆，且時間全部停在 2026-11-09。重啟看 v_monitor.node_states，subscription 變更才看 phase 表。"
---

<!--
AI Summary: 2026-12-31 在 3 節點 EON 叢集 eondb（Vertica v25.4.0-0、K-Safe=0、4 shards、6 筆 ACTIVE subscriptions）唯讀實測 node subscription 變更階段：v_catalog.node_subscription_change_phases 共 31 筆，全部在 2026-11-09（叢集建立當天）—24 筆 CREATE SUBSCRIPTION（6 筆訂閱 × 4 phase：COLLECT SHARD METADATA 平均 1.35 ms、COLLECT SHARD METADATA WITH LOCK 6.026 ms、INSTALL SHARD METADATA SMALL 2.935 ms、COMMIT 4.23 ms，整批並行 span 14.618 ms，new_content_size 68,195 bytes，retried=0、phase_limit_reached=false、全部 SUCCESS）、4 筆 drop subscription（0.016–0.040 ms）、3 筆 drop object（start_time 為 2000-01-01 哨兵值、subscription_oid=-1）。v_catalog.catalog_subscription_changes 亦 31 筆，catalog version 6→873，狀態轉換 PENDING→PASSIVE→ACTIVE→REMOVING；現況 node_subscriptions 6 筆全 ACTIVE（node1 為 segment0001 與 replica primary，node2 segment0002、node3 segment0003，segment 各 1 個 primary 訂閱者）。v_monitor.node_states 63 列、5 個啟動週期（最後 2026-12-15 19:01:15 UTC 全 UP）未產生任何 phase；resharding_events 0、rebalance_operations 0、elastic_cluster.is_rebalance_running=false、v_catalog.epochs 僅 1 列（epoch 670）。全程唯讀，未做任何變更。
AI Keywords: Vertica, EON, node subscription, node_subscription_change_phases, catalog_subscription_changes, PENDING, PASSIVE, ACTIVE, REMOVING, shard, catalog version, K-Safe, 25.4
-->
<!--more-->

---

## 一、先講結論

在 EON 加一個節點、減一個節點、或做一次 `REBALANCE_SHARDS`，**不會只寫一筆「完成」紀錄**：每個 shard 與節點之間的訂閱要經過狀態轉換，每個狀態轉換再拆成數個 phase，逐筆寫進 `v_catalog.node_subscription_change_phases`，而狀態本身寫在 `v_catalog.catalog_subscription_changes`。

2026-12-31 在外部的 3 節點 EON 叢集 `eondb`（Vertica **v25.4.0-0**、K-Safe=0）唯讀實查的結果：

- `v_catalog.node_subscription_change_phases` 共 **31 筆**，時間全部落在 **2026-11-09**（叢集建立當天），此後再也沒有新增。
- 31 筆拆開是：**24 筆 CREATE SUBSCRIPTION**（6 筆訂閱 × 4 個 phase）＋ **4 筆 drop subscription** ＋ **3 筆 drop object**。
- CREATE 的 4 個 phase 平均耗時：`COLLECT SHARD METADATA` **1.35 ms**、`COLLECT SHARD METADATA WITH LOCK` **6.026 ms**、`INSTALL SHARD METADATA SMALL` **2.935 ms**、`COMMIT` **4.23 ms**。6 筆訂閱是並行交錯的，整批從第一個 phase 到最後一個 `COMMIT` 共 **14.618 ms**，每筆 `new_content_size` 都是 **68,195 bytes**。
- 31 筆的 `phase_result` 全是 `SUCCESS`、`retried` 全是 `0`、`phase_limit_reached` 全是 `false`。這是**健康叢集的初始建置紀錄**，不是失敗紀錄。
- `v_catalog.catalog_subscription_changes` 同樣是 **31 筆**，catalog version 從 **6** 走到 **873**（12 個不同版本），狀態轉換是 `"" → PENDING`（6）、`PENDING → PASSIVE`（6）、`PASSIVE → ACTIVE`（6）、`ACTIVE → ACTIVE`（4）、`ACTIVE → REMOVING`（4）、`REMOVING → ""`（4）、`REMOVING → REMOVING`（1）。
- 目前 `v_catalog.node_subscriptions` 有 **6 筆 ACTIVE**；3 個 segment shard 各只有 **1 個** primary 訂閱者（K-Safe=0），`replica` shard 有 3 筆訂閱、其中 1 筆 primary。
- 叢集之後又啟動了 **4 次**（`v_monitor.node_states` 每節點 5 個 `INITIALIZING→READY→UP` 週期、共 63 列），**沒有**產生任何一筆 phase——重啟狀態記在 `v_monitor.node_states`，不是這張表。
- `v_monitor.resharding_events` **0 列**、`v_monitor.rebalance_operations` **0 列**、`v_catalog.elastic_cluster.is_rebalance_running = false`；這台叢集從建立後就沒有擴縮節點或 reshard 過。

一句話：**這 31 筆是「這個叢集當初是怎麼把 6 筆訂閱裝上去、又拆掉多餘的 3 筆」的施工紀錄，不是最近的活動。**

![EON node subscription 變更：31 筆 phase 與 6 筆訂閱的狀態路徑。上方為 catalog_subscription_changes 的狀態流程與各轉換筆數，下方為 6 筆 CREATE SUBSCRIPTION 的 4 個 phase 平均耗時與整批 14.618 ms 的 span]({{ '/assets/images/eon-subscription-phases.svg' | relative_url }}){: loading="lazy" }

---

## 二、實測環境

| 項目 | 實查值 |
|---|---|
| 資料庫 | `eondb`（EON），Vertica Analytic Database **v25.4.0-0** |
| 節點 | 3 個：`v_eondb_node0001`–`0003`（10.89.10.11–13），全為 `PERMANENT`、`is_primary = true` |
| K-Safe | **0**（連線即出現 WARNING 6046；3 個節點都在 `v_monitor.critical_nodes`） |
| Shard | **4 個**：`replica`（Replica）＋ `segment0001`–`segment0003`（Segment） |
| Namespace | `default_namespace`，`default_shard_count = 3` |
| 現有訂閱 | `v_catalog.node_subscriptions` **6 筆**，全部 `ACTIVE` |
| Phase 紀錄 | `v_catalog.node_subscription_change_phases` **31 筆** |
| 狀態變更紀錄 | `v_catalog.catalog_subscription_changes` **31 筆**、catalog version 6–873 |
| 節點狀態紀錄 | `v_monitor.node_states` **63 列**，最後一筆 2026-12-15 19:01:15 UTC（三個節點 `UP`） |
| Epoch | `v_catalog.epochs` 僅 **1 列**：epoch **670**，`epoch_close_time` 2026-12-15 10:05:38 UTC |
| 擴縮／reshard 狀態 | `resharding_events` **0**、`rebalance_operations` **0**、`rebalance_table_status` **201**、`is_rebalance_running = false` |
| 測試物件 | **無**；全程唯讀，沒有建表、沒有改任何設定或訂閱 |
| 查詢方式 | `/usr/bin/python3 ~/.hermes/scripts/sched/connect_eondb.py --sql "…"` |
| 時間 | 2026-12-31 05:00–05:20（Asia/Taipei）；DB 時間欄位為 UTC（`+00`） |

```sql
=> SELECT version();
 Vertica Analytic Database v25.4.0-0

=> SELECT count(*) AS nodes FROM v_catalog.nodes;
 nodes
-------
     3

=> SELECT shard_name, shard_type, is_replicated, has_objects
   FROM v_catalog.shards ORDER BY shard_name;
  shard_name  | shard_type | is_replicated | has_objects
-------------+------------+---------------+-------------
 replica     | Replica    | t             | t
 segment0001 | Segment    | f             | t
 segment0002 | Segment    | f             | t
 segment0003 | Segment    | f             | t
```

> 本篇所有數字都是 2026-12-31 當下實查。這是共用叢集，**只執行 `SELECT`**；沒有 `REBALANCE_SHARDS`、`RESHARD_DATABASE`、`adminTools` 節點加減、`DROP`、`CREATE`、`DO_TM_TASK` 或任何 config 變更。

---

## 三、四張表的分工：不要在一張表裡找全部答案

先看 `system_tables` 的官方描述（實查）：

```sql
=> SELECT table_schema, table_name, table_description
   FROM system_tables
   WHERE table_name IN ('node_subscription_change_phases','node_subscriptions',
                        'catalog_subscription_changes','node_states',
                        'resharding_events','rebalance_operations')
   ORDER BY table_name;
        table_schema        |          table_name           |          table_description
----------------------------+-------------------------------+-------------------------------------
 v_catalog                  | catalog_subscription_changes  | History of shard state changes
 v_monitor                  | node_states                   | Node recovery state change history
 v_catalog                  | node_subscription_change_phases | Phases during subscription change execution
 v_catalog                  | node_subscriptions            | Information on shards nodes are subscribed to
 v_monitor                  | rebalance_operations          | Rebalance operations status.
 v_monitor                  | resharding_events             | Current and historical Resharding activities
```

四張表的用途完全不同：

| 想回答的問題 | 查哪張表 | 本機現況 |
|---|---|---|
| 現在哪個節點訂閱哪個 shard？ | `v_catalog.node_subscriptions` | 6 列，全 `ACTIVE` |
| 訂閱狀態怎麼變的（誰變成 primary）？ | `v_catalog.catalog_subscription_changes` | 31 列，version 6–873 |
| 這次變更走到哪個 phase、花多久？ | `v_catalog.node_subscription_change_phases` | 31 列，全 2026-11-09 |
| 節點是否活著／重啟幾次？ | `v_monitor.node_states` | 63 列，5 個啟動週期 |
| 有沒有 reshard／rebalance？ | `v_monitor.resharding_events`、`rebalance_operations` | 各 0 列 |

**狀態流程**（來自 `catalog_subscription_changes` 的 `old_state` → `new_state` 實際值）：

```
（無）──6──▶ PENDING ──6──▶ PASSIVE ──6──▶ ACTIVE ──4──▶ REMOVING ──4──▶（無）
                                              │                │
                                              └─ ACTIVE→ACTIVE ─┘
                                                 （4 筆，主節點轉換）
                                                 另有 REMOVING→REMOVING 1 筆
```

- `PENDING`：訂閱已建立、還沒收到 shard metadata。
- `PASSIVE`：收到 metadata，但還不是可服務的狀態。
- `ACTIVE`：訂閱生效；`is_primary` / `is_participating_primary` 決定誰讀寫 communal。
- `REMOVING`：正在移除，之後從表中消失。
- 官方文件另指出 `is_resubscribing = t` 只會出現在叢集或節點啟動時建立的 `PENDING` 訂閱；用 `REBALANCE_SHARDS` 建立、後來轉成 `ACTIVE` 的訂閱是 `f`。本機 6 列全是 `ACTIVE`、`is_resubscribing = f`。

---

## 四、31 筆的組成：一次建置、兩次拆除

### 4.1 先看總覽

```sql
=> SELECT subscription_change_type, action, count(*) AS n,
          round(min(extract(epoch from (end_time-start_time)))*1000,3) AS min_ms,
          round(max(extract(epoch from (end_time-start_time)))*1000,3) AS max_ms
   FROM v_catalog.node_subscription_change_phases
   WHERE action <> 'drop object'
   GROUP BY 1,2 ORDER BY 1, min(start_time);
 subscription_change_type |            action             | n | min_ms | max_ms
--------------------------+-------------------------------+---+--------+--------
 CREATE SUBSCRIPTION      | COLLECT SHARD METADATA        | 6 |  1.339 |  1.356
 CREATE SUBSCRIPTION      | COLLECT SHARD METADATA WITH LOCK | 6 | 6.014 | 6.033
 CREATE SUBSCRIPTION      | INSTALL SHARD METADATA SMALL  | 6 |  2.924 |  2.941
 CREATE SUBSCRIPTION      | COMMIT                        | 6 |  4.106 |  4.281
 DROP SUBSCRIPTION        | drop subscription             | 4 |  0.016 |  0.040
```

加總：6 + 6 + 6 + 6 = 24 筆 CREATE，4 筆 drop subscription，再加 3 筆 drop object = **31 筆**。

### 4.2 CREATE：6 筆訂閱 × 4 個 phase，整批 14.618 ms

24 筆 CREATE 來自 **6 個 subscription_oid**，每個剛好 4 筆，順序固定：

| 順序 | action | 起始偏移（相對第一個 phase） | 平均耗時 | 區間 |
|---|---|---|---|---|
| 1 | `COLLECT SHARD METADATA` | 0.000 ms | 1.35 ms | 1.339–1.356 ms |
| 2 | `COLLECT SHARD METADATA WITH LOCK` | 1.357 ms | 6.026 ms | 6.014–6.033 ms |
| 3 | `INSTALL SHARD METADATA SMALL` | 7.391 ms | 2.935 ms | 2.924–2.941 ms |
| 4 | `COMMIT` | 10.337 ms | 4.23 ms | 4.106–4.281 ms |

整批起訖：`2026-11-09 07:28:09.931041+00` 到 `2026-11-09 07:28:09.945659+00`，**14.618 ms**。6 筆訂閱在每個 phase 的開始時間完全相同（例如 6 筆 `COLLECT SHARD METADATA WITH LOCK` 都在 `.932398` 開始、6 筆 `COMMIT` 都在 `.941378` 開始），代表它們是同一個 session 裡批次處理，不是一筆一筆排隊。

```sql
=> SELECT subscription_oid, subscriber_node_name, shard_name,
          listagg(action, ' -> ') WITHIN GROUP (ORDER BY start_time) AS phases
   FROM v_catalog.node_subscription_change_phases
   WHERE subscription_change_type='CREATE SUBSCRIPTION'
   GROUP BY 1,2,3;
ERROR 3457: Function listagg(varchar, unknown) does not exist, or permission is denied...
```

（`listagg` / `string_agg` 的逗號分隔字串參數在本機要先顯式 cast，本文不加，直接改用下一段的分組查詢。）

```sql
=> SELECT subscription_oid, subscriber_node_name, shard_name, count(*) AS n,
          min(action) AS first_action, max(action) AS last_action
   FROM v_catalog.node_subscription_change_phases
   WHERE subscription_change_type='CREATE SUBSCRIPTION'
   GROUP BY 1,2,3 ORDER BY 1;
    subscription_oid    | subscriber_node_name |  shard_name  | n |         first_action         |     last_action
------------------------+----------------------+--------------+---+------------------------------+---------------------
 45035996273705166      | v_eondb_node0002     | segment0002  | 4 | COLLECT SHARD METADATA       | INSTALL SHARD METADATA SMALL
 45035996273705168      | v_eondb_node0003     | segment0003  | 4 | COLLECT SHARD METADATA       | INSTALL SHARD METADATA SMALL
 45035996273705170      | v_eondb_node0002     | segment0001  | 4 | COLLECT SHARD METADATA       | INSTALL SHARD METADATA SMALL
 45035996273705172      | v_eondb_node0003     | segment0002  | 4 | COLLECT SHARD METADATA       | INSTALL SHARD METADATA SMALL
 45035996273705174      | v_eondb_node0002     | replica      | 4 | COLLECT SHARD METADATA       | INSTALL SHARD METADATA SMALL
 45035996273705176      | v_eondb_node0003     | replica      | 4 | COLLECT SHARD METADATA       | INSTALL SHARD METADATA SMALL
```

（`max(action)` 是字典序，所以 `INSTALL…` 排在 `COMMIT` 後面；要看實際順序請 `ORDER BY start_time`。）

其他欄位：`new_content_size` 在這 6 筆 × 4 phase 全部是 **68,195**（bytes，官方定義為該次訂閱變更從來源節點抓取的 catalog 物件總大小）、`num_objs_affected` 全是 **0**（建立時不刪物件）、`source_node_name` 全是 **`v_eondb_node0001`**（metadata 來源）、`retried` 全是 0、`phase_limit_reached` 全是 false、`phase_result` 全是 `SUCCESS`。

### 4.3 DROP：4 筆 drop subscription + 3 筆 drop object

```sql
=> SELECT subscriber_node_name, shard_name, action, subscription_oid,
          round(extract(epoch from (end_time-start_time))*1000,3) AS ms,
          start_time, end_time
   FROM v_catalog.node_subscription_change_phases
   WHERE subscription_change_type='DROP SUBSCRIPTION'
   ORDER BY start_time, subscriber_node_name;
 subscriber_node_name |  shard_name  |      action       | subscription_oid |          ms           |         start_time          |          end_time
----------------------+--------------+-------------------+------------------+-----------------------+-----------------------------+-----------------------------
 v_eondb_node0001     | segment0002  | drop subscription | 45035996273705012 |                 0.017 | 2026-11-09 07:28:09.969146 | 2026-11-09 07:28:09.969163
 v_eondb_node0002     | segment0001  | drop subscription | 45035996273705170 |                 0.040 | 2026-11-09 07:52:09.900962 | 2026-11-09 07:52:09.901002
 v_eondb_node0003     | segment0002  | drop subscription | 45035996273705172 |                 0.019 | 2026-11-09 07:52:09.901032 | 2026-11-09 07:52:09.901051
 v_eondb_node0001     | segment0003  | drop subscription | 45035996273705014 |                 0.016 | 2026-11-09 07:52:09.901066 | 2026-11-09 07:52:09.901082
 v_eondb_node0001     | segment0003  | drop object       |               -1 | 847525929921.176      | 2000-01-01 00:00:00+00      | 2026-11-09 07:52:09.921176
 v_eondb_node0002     | segment0001  | drop object       |               -1 | 847525929919.161      | 2000-01-01 00:00:00+00      | 2026-11-09 07:52:09.919161
 v_eondb_node0003     | segment0002  | drop object       |               -1 | 847525929921.037      | 2000-01-01 00:00:00+00      | 2026-11-09 07:52:09.921037
```

兩個重點：

1. **`drop subscription` 極快**：4 筆都在 0.04 ms 以內，因為它只改 catalog 狀態（`ACTIVE → REMOVING → 消失`）；真正的資料與 depot 清理不是這裡的事。
2. **`drop object` 的 `start_time` 是哨兵值 `2000-01-01 00:00:00+00`**，`subscription_oid = -1`、`num_objs_affected = 1`。這三列存在，但它們的「耗時」不可直接算：`end_time - start_time` 會得到 847,525,929,921 ms（約 26.9 年）。任何平均／最大值計算都要先 `WHERE action <> 'drop object'`。

### 4.4 時間線還原：07:27 到 07:52 發生了什麼

把 `catalog_subscription_changes`（狀態）與 `node_subscription_change_phases`（phase）按時間對齊：

| 時間（UTC，2026-11-09） | 事件 | 證據 |
|---|---|---|
| 07:27:50.535（catalog v6） | node1 的 `segment0002` 進入 `REMOVING`、`segment0003` 出現一筆 `ACTIVE→ACTIVE`；6 筆新訂閱以 `PENDING` 建立（node2：segment0002、segment0001、replica；node3：segment0003、segment0002、replica） | `catalog_subscription_changes` 8 列 |
| 07:28:09.931–09.945（v15–24） | 6 筆訂閱各跑 4 個 phase，共 24 筆；`PENDING → PASSIVE → ACTIVE`；node2 取得 `segment0002` primary、node3 取得 `segment0003` primary（`ACTIVE→ACTIVE` 的 is_primary 轉換） | phases 24 列 + state 12 列 |
| 07:28:09.969 | 移除 node1 的 `segment0002`（`REMOVING → ""`，1 筆 drop subscription） | phases 1 列 + state 1 列（v24） |
| 07:52:09.897–09.923（v871–873） | 移除多餘的 3 筆訂閱：node1/`segment0003`、node2/`segment0001`、node3/`segment0002`（`ACTIVE → REMOVING → ""`，3 筆 drop subscription + 3 筆 drop object） | phases 6 列 + state 6 列 |

收斂後就是現在的 6 筆 `ACTIVE`：

```sql
=> SELECT node_name, shard_name, subscription_state, is_primary, is_participating_primary
   FROM v_catalog.node_subscriptions ORDER BY node_name, shard_name;
      node_name      |  shard_name  | subscription_state | is_primary | is_participating_primary
---------------------+--------------+--------------------+------------+--------------------------
 v_eondb_node0001    | replica      | ACTIVE             | t          | t
 v_eondb_node0001    | segment0001  | ACTIVE             | t          | t
 v_eondb_node0002    | replica      | ACTIVE             | f          | t
 v_eondb_node0002    | segment0002  | ACTIVE             | t          | t
 v_eondb_node0003    | replica      | ACTIVE             | f          | t
 v_eondb_node0003    | segment0003  | ACTIVE             | t          | t
```

3 個 segment shard 各有一個 primary 訂閱者，這就是 K-Safe=0 的實際樣貌；`replica` shard 有 3 筆訂閱（node1 為 primary，node2、node3 的 `is_primary = f`）。

---

## 五、欄位解讀：五個容易看錯的地方

### 5.1 `node_name` 是「執行 phase 的節點」，不是被訂閱的節點

```sql
=> SELECT node_name, count(*) AS n FROM v_catalog.node_subscription_change_phases GROUP BY 1 ORDER BY 1;
      node_name      |  n
---------------------+-----
 v_eondb_node0001    | 29
 v_eondb_node0002    |  1
 v_eondb_node0003    |  1
```

`node_name` 29 筆都在 node1（由 dbadmin 在 node1 的 session 發起），但實際被訂閱的節點要看 **`subscriber_node_name`**（node2、node3）。拿 `node_name` 分組會以為「node1 被訂閱了 29 次」。那 2 筆例外（node2、node3 各 1）是 `drop object`，由被移除的那個節點自己執行。

同理，`source_node_name` 是「從哪個節點抓 catalog metadata」，本機 CREATE 的 24 筆全是 `v_eondb_node0001`。

### 5.2 `min_time` / `max_time` 不是 phase 的起迄

`min_time`、`max_time` 與 `start_time`、`end_time` 是不同欄位：本機 31 筆的 `min_time` 全部不等於 `start_time`（31/31），`max_time` 也有 26 筆不等於 `end_time`。要算 phase 耗時，一律用 `end_time - start_time`；要判斷這次變更整體時間範圍，才看 `min_time` / `max_time`。

### 5.3 phase 表沒有 `catalog_version`，狀態表才有

`catalog_subscription_changes` 有 `catalog_version`（本機 6 → 873，12 個不同值），`node_subscription_change_phases` 沒有。要把兩邊對起來，只能用 `session_id` / `transaction_id` / `shard_name` / `subscriber_node_name` 與時間。

### 5.4 `v_catalog.columns` 查不到系統表的欄位

```sql
=> SELECT count(*) FROM v_catalog.columns WHERE table_schema='v_catalog';
 0
=> SELECT count(*) FROM v_catalog.columns WHERE table_schema='v_monitor';
 0
```

`v_catalog.columns` 只涵蓋使用者 schema，對系統表回 0 列。要欄位名稱與說明，查 `system_tables` 取得描述，或 `SELECT * … LIMIT 1` 直接看 cursor 的欄位清單（本機 23 個欄位：`node_name`、`subscription_change_type`、`session_id`、`transaction_id`、`user_id`、`user_name`、`subscription_oid`、`subscriber_node_oid`、`subscriber_node_name`、`shard_oid`、`shard_name`、`min_time`、`max_time`、`source_node_oid`、`source_node_name`、`num_objs_affected`、`action`、`new_content_size`、`phase_limit_reached`、`start_time`、`end_time`、`retried`、`phase_result`）。

### 5.5 這張表沒有保存期限設定，只有事件發生的紀錄

本機 31 筆全部在 2026-11-09，沒有因為「太舊」被輪替掉；`query_requests` 那種時段輪替不適用於它。所以「只有 31 筆」代表「只發生過 31 個 phase」，不是「紀錄被清掉了」。

---

## 六、怎麼判斷做完了、卡住先查哪裡

### 6.1 健康檢查四連發（本機全部回空／符合）

```sql
-- 1) 有沒有非 ACTIVE 的訂閱（本機 0 列）
SELECT node_name, shard_name, subscription_state, is_primary, is_resubscribing
FROM v_catalog.node_subscriptions
WHERE subscription_state <> 'ACTIVE';

-- 2) 有沒有失敗、重試、達上限的 phase（本機 0 列）
SELECT node_name, subscription_change_type, subscriber_node_name, shard_name,
       action, start_time, end_time, phase_result, retried, phase_limit_reached
FROM v_catalog.node_subscription_change_phases
WHERE phase_result <> 'SUCCESS' OR retried <> 0 OR phase_limit_reached;

-- 3) 每個 shard 有幾個 ACTIVE / primary 訂閱（本機 4 列）
SELECT shard_name,
       sum(CASE WHEN subscription_state='ACTIVE' THEN 1 ELSE 0 END) AS active_subs,
       sum(CASE WHEN is_primary THEN 1 ELSE 0 END) AS primary_subs
FROM v_catalog.node_subscriptions
GROUP BY 1 ORDER BY 1;
```

實查結果：

```sql
  shard_name  | active_subs | primary_subs
--------------+-------------+--------------
 replica      |           3 |            1
 segment0001  |           1 |            1
 segment0002  |           1 |            1
 segment0003  |           1 |            1
```

```sql
-- 4) 最近 10 分鐘有沒有 phase 在跑（本機 0）
SELECT count(*) AS phases_last_10min
FROM v_catalog.node_subscription_change_phases
WHERE end_time > now() - interval '10 minutes';
```

以及確認沒有其他變更在跑：

```sql
=> SELECT count(*) FROM v_monitor.resharding_events;         -- 0
=> SELECT count(*) FROM v_monitor.rebalance_operations;      -- 0
=> SELECT is_rebalance_running FROM v_catalog.elastic_cluster; -- f
=> SELECT epoch_number, epoch_close_time FROM v_catalog.epochs ORDER BY epoch_number DESC;
 epoch_number |       epoch_close_time
--------------+-------------------------------
          670 | 2026-12-15 10:05:38.078547+00
```

`v_catalog.epochs` 在本機只有 1 列（epoch 670），不是完整歷史，請不要拿它當「epoch 有沒有動」的時間序列；要看節點何時重啟，用 `v_monitor.node_states`。

### 6.2 卡住時先查哪一拍

1. **先看節點活著沒**：`v_monitor.node_states` 每節點最新一列。本機三個節點最後都停在 `UP`（2026-12-15 19:01:15 UTC）。節點不在 UP，subscription 當然不會前進。
2. **看訂閱狀態停在哪**：`node_subscriptions.subscription_state` 長時間停在 `PENDING` 或 `PASSIVE`，表示 metadata 還沒裝好或還沒轉 ACTIVE；`is_resubscribing = t` 的 `PENDING` 是啟動時留下的，先確認節點是否 READY/UP。
3. **看 phase 卡在哪一個 action**：查該 `session_id` / `transaction_id` 的最新 phase，以及 `phase_result`、`retried`、`phase_limit_reached`。本機沒有失敗樣本（全部 SUCCESS），所以「失敗長什麼樣」只能依官方欄位語意說明，**未在本機實測**。
4. **看是不是 reshard 而不是訂閱**：`resharding_events`（0 列）與 `rebalance_operations`（0 列）分開查；`rebalance_table_status` 本機有 201 列，但先前實測已知那些列 `start/end` 全 NULL、不能只憑 `transferred_percent` 判讀。
5. **看 epoch**：`v_catalog.epochs` 提供目前 epoch 與關閉時間；本機只有 1 列（670）。

### 6.3 「做完了」的判準

- `node_subscriptions` 沒有非 `ACTIVE` 的列，且每個 segment shard 至少 1 個 primary 訂閱者（K-Safe=1 應為 2 個）。
- `node_subscription_change_phases` 最新一批 phase 的 `phase_result` 全是 `SUCCESS`、沒有 `retried`、沒有 `phase_limit_reached`，且不再有新列出現。
- `resharding_events` 沒有進行中的 reshard、`rebalance_operations` 沒有 `is_executing` 的列、`elastic_cluster.is_rebalance_running = false`。
- `v_monitor.node_states` 三個節點最新狀態都是 `UP`。

---

## 七、與 K-Safe=0、重啟、resharding 的關係

- **K-Safe=0 時，每條 segment 只有 1 個 primary 訂閱者**（本機 segment0001–0003 各 1 個），3 個節點全在 `v_monitor.critical_nodes`。也就是說，只要建立或搬移訂閱的過程中失敗，該 shard 就沒有第二個訂閱者可以接手；這是為什麼「phase 有沒有 SUCCESS、subscription 是不是 ACTIVE」在 K=0 的叢集上特別重要。官方文件對 K=1 的描述是每個 shard 有 primary 與 secondary 兩個訂閱者、secondary 持有 catalog metadata 以便接手；本機沒有 K=1 叢集，這部分**未實測**。
- **節點重啟不會留下 phase**：`v_monitor.node_states` 每節點 5 個 `INITIALIZING→READY→UP` 週期、3 次 `SHUTDOWN→DOWN`，合計 63 列；`node_subscription_change_phases` 仍是 31 筆。重啟的最後一次在 2026-12-15 18:41–19:01 UTC（台北時間 12-16 02:41–03:01），三個節點的 `INITIALIZING` 時間不同（node1 18:41:04、node3 18:50:19、node2 19:01:14），但都在 19:01:15 前進入 `UP`。
- **resharding 不在這張表**：`v_monitor.resharding_events` 0 列、`rebalance_operations` 0 列。本機的 31 筆全是**訂閱層級**的安裝／拆除，不是 shard 數量或 hash 邊界的變更。`default_shard_count = 3`、`v_catalog.shards` 4 列（1 replica + 3 segment，hash 邊界 0–1431655738 / 1431655739–2863311477 / 2863311478–4294967295）從建立至今沒變。
- **`EnableBatchSubscriptions = 1`**：本機 `configuration_parameters` 實查值。6 筆訂閱能在同一個 session、14.618 ms 內交錯跑完 4 個 phase，與批次處理的行為一致；本機沒有關掉它做對照，所以「關掉會變慢多少」**未實測**。

---

## 八、常見錯誤與反模式

1. **用 `node_name` 找「哪個節點被訂閱」**：`node_name` 是執行 phase 的節點（本機 29/1/1），被訂閱的是 `subscriber_node_name`。要查現況請用 `node_subscriptions.node_name`，那張表的 `node_name` 才是訂閱者。
2. **把 `min_time` / `max_time` 當 phase 起迄**：本機 31 筆的 `min_time` 全部不同於 `start_time`。算 phase 耗時用 `end_time - start_time`。
3. **直接 `avg(end_time - start_time)`，被 `drop object` 的 2000-01-01 哨兵值污染**：3 筆會貢獻 847,525,929,921 ms，把平均值拉成天文數字。先排除 `action = 'drop object'`。
4. **以為節點重啟會產生 phase 列**：本機重啟 4 次、`node_states` 63 列，phase 表仍是 31 筆。重啟狀態與 subscription 變更是兩件事。
5. **以為 resharding 會出現在 phase 表**：resharding 走 `v_monitor.resharding_events`（本機 0 列）；phase 表只記 subscription 的建立／移除。
6. **用 `v_catalog.columns` 查系統表欄位**：本機對 `v_catalog` 與 `v_monitor` 都回 0 列。查 `system_tables` 說明或用 `SELECT * … LIMIT 1`。
7. **看到 31 筆全部 SUCCESS 就以為「最近很健康」**：這 31 筆全是 2026-11-09 建置時的紀錄；之後沒有任何變更，也就沒有東西可以失敗。
8. **把 `rebalance_table_status` 的 201 列當成進行中的工作**：本機 201 列、`start/end` 全 NULL、`is_latest = true`；進行中的判讀要看 `rebalance_operations.is_executing` 與 `elastic_cluster.is_rebalance_running`（皆為 false）。

---

## 九、風險與建議

### 現在就能做（唯讀／低風險）

- 把第六節的 4 支檢查 SQL 存成日常巡檢清單：非 `ACTIVE` 訂閱、非 `SUCCESS`/重試的 phase、每個 shard 的 primary 訂閱數、最近 phase 筆數。
- 在擴縮節點前先跑一次，存下 `node_subscriptions`、`shards`、`catalog_subscription_changes` 的筆數與 latest `catalog_version` 當基線；變更完成後對照新增了哪些 phase 與狀態轉換。
- 確認你的監控看的是正確的表：訂閱完成與否看 `node_subscriptions` + `node_subscription_change_phases`；節點健康看 `node_states`；reshard 看 `resharding_events`。
- 在報表或 Runbook 寫清楚：`drop object` 的 `start_time` 是 2000-01-01 哨兵值、`node_name` 是執行節點。

### 需要變更（要窗口／要核准，本機未實測）

- **擴縮節點或 `REBALANCE_SHARDS`**：會真正產生新的 phase 與狀態轉換列，本機禁止執行，所以「一次真實的節點擴充會產生幾筆 phase、花多久」**未在本機實測**；依官方文件與既有欄位，流程會是建立 `PENDING` 訂閱 → phase 群（收集／安裝 metadata、COMMIT）→ `ACTIVE`，移除時 `REMOVING` → 消失。
- **把 K-Safe 從 0 升到 1**：需要第二個訂閱者覆蓋每個 shard，會改變 `node_subscriptions` 與 `critical_nodes`，本機禁止變更；請在測試叢集先做，並確認 communal 容量與 depot 空間。
- **大規模 reshard**：屬 `RESHARD_DATABASE` 範圍，會寫入 `resharding_events`，與本篇的 subscription phase 不同；本機 0 列、未實測。
- **觀察失敗與重試**：本機沒有失敗樣本（`retried=0`、`phase_limit_reached=false`、全部 `SUCCESS`），失敗時的欄位值與告警門檻**未實測**，請勿把本篇的「全部 SUCCESS」當成失敗情境的參考。

---

## 十、參考資料

- Vertica 官方文件：`NODE_SUBSCRIPTION_CHANGE_PHASES`（25.1 版，欄位定義與範例）  
  https://docs.vertica.com/25.1.x/en/sql-reference/system-tables/v-catalog-schema/node-subscription-change-phases/
- Vertica 官方文件：`NODE_SUBSCRIPTIONS`（25.3 版，`is_resubscribing`、`is_participating_primary` 說明）  
  https://docs.vertica.com/25.3.x/en/sql-reference/system-tables/v-catalog-schema/node-subscriptions/
- Vertica 官方文件：`CATALOG_SUBSCRIPTION_CHANGES`（25.2 版，狀態與 catalog version）  
  https://docs.vertica.com/25.2.x/en/sql-reference/system-tables/v-catalog-schema/catalog-subscription-changes/
- Vertica 官方文件：Data integrity and high availability in an Eon Mode database（K-Safety、elastic K-safety、primary/secondary subscriber，23.3 版）  
  https://docs.vertica.com/23.3.x/en/architecture/eon-concepts/data-integrity-and-high-availability-an-eon-database
