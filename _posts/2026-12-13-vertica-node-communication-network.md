---
layout: post
title: "EON 的節點間通訊與網路排查：節點看起來活著，叢集卻在互相等"
date: 2026-12-13 05:00:00 +0800
categories: vertica eon operations
tags: [vertica, eon, network, spread, point-to-point, communal, node-states, troubleshooting, 25.4]
description: "EON 的節點之間有三條路徑：spread 傳控制訊息、5434 傳節點間資料、以及繞道 communal storage。本機 3 節點叢集（v25.4.0-0、K-Safe=0、4 shard）唯讀實測：v_monitor.node_states 是「事件紀錄」不是現況快照（39 筆、沒有 state 欄位），12-08 那次整叢集重啟從 SHUTDOWN 到 INITIALIZING 花了 38.3 秒，三個節點的 SHUTDOWN 落在同一毫秒內。depot_fetches 30 筆全部由 node0002/0003 向 node0001 取檔，2.4 MB 花 3 ms（≈0.8 GB/s），代表走的是本機網路而不是 S3。"
image: /assets/images/og/vertica-node-communication-network-zh.png
faq:
  - q: "節點都 UP，查詢卻卡住，第一步該查哪張表？"
    a: "先查 v_monitor.node_states 的「最新一筆」而不是整張表。本機 3 節點叢集共 39 筆狀態事件、每節點 13 筆（SHUTDOWN 2、DOWN 2、INITIALIZING 3、READY 3、UP 3），若直接 where node_state='DOWN' 會查出 6 筆歷史事件，誤判成現在有節點掛掉。用 row_number() over (partition by node_name order by event_timestamp desc) 取 rn=1，本機三筆都是 UP、時間 2026-12-08 22:31:34 UTC。"
  - q: "為什麼 EON 的節點明明活著，查詢還是會互相等？"
    a: "因為一個查詢的計畫本來就散在三台機器上。本機 EXPLAIN 顯示「All Nodes Vector: node0001 (initiator)、node0002 (executor)、node0003 (executor)」，participating subscriptions 是 replica [<0,1,2>]、segment0001 [<0>]、segment0002 [<1>]、segment0003 [<2>]，計畫裡有兩個 Send/Recv 配對（Net id 1000 做 resegment 廣播、Net id 1001 把結果收回 initiator）。任何一段節點間鏈路變慢，表現出來就是「節點都 UP、查詢不動」。"
  - q: "v_monitor.depot_fetches 可以拿來量網路延遲嗎？"
    a: "本機不行。30 筆紀錄裡 submission_time、wait_time_ms、response_time_ms 全部是 NULL（30/30），只有 fetch_time_ms 有值（1~3 ms）。要判斷走的是哪條路徑，看 source_node 欄位比較實在：本機 30 筆的 source_node 全部是 v_eondb_node0001，destination 是 node0002/0003 的 depot，2,471,634 bytes 花 3 ms，換算約 0.8 GB/s，這是區網速度，不是 S3。"
  - q: "K-Safe=0 的叢集，節點狀態要注意什麼？"
    a: "v_monitor.critical_nodes 會把三個節點全部列出來（本機 3 筆），因為 get_design_ksafe() 回 0：任一節點失效就沒有副本可接手。相對地 v_monitor.node_evictions 本機是 0 筆，代表叢集從未把節點踢出過。看到 critical_nodes 等於節點總數時，任何「重啟一顆看看」的處置都是在冒資料遺失的風險。"
  - q: "節點之間該開哪些埠？"
    a: "官方 25.4 文件列的是 4803/TCP（spread 的 client 連線）、4803 與 4804/UDP（spread daemon 之間）、5433/TCP（client）、5434/TCP（叢集內通訊，預設是 client port +1）。本機從 192.168.100.9 對 10.89.10.11~13 測 4803/5433/5434，9 個組合全部可連；節點本身位在 10.89.10.0/24 的 podman bridge 上，對外是 192.168.100.9 的 1533/2533/3533 埠對映。"
---
<!--
AI Summary: 在本機 3 節點 EON 叢集（v25.4.0-0、K-Safe=0、4 shard、1,487 個 container、11.0 億筆）唯讀實測節點間通訊：v_monitor.node_states 在 25.4 是事件紀錄（39 筆、無 state 欄位），12-08 22:30:55 UTC 三個節點同毫秒 SHUTDOWN、38.3 秒後一起 INITIALIZING→UP；node_subscriptions 6 筆全 ACTIVE、critical_nodes 3 筆（K=0 所以全部關鍵）、node_evictions 0 筆；depot_fetches 30 筆全由 node0002/0003 向 node0001 取檔，2.4 MB/3 ms≈0.8 GB/s；EXPLAIN 顯示 3 節點 fan-out 與兩個 Send/Recv（Net id 1000/1001），5,000,000 筆的 count+sum 實測 34 ms。並實測 4803/5433/5434 共 9 個埠全部可連，整理症狀→表→欄位的排查順序。
AI Keywords: Vertica, EON, 節點通訊, spread, point-to-point, 5434, communal storage, node_states, node_subscriptions, critical_nodes, depot_fetches, 25.4
-->
<!--more-->

---

## 一、先講結論

「節點都活著，叢集卻不能用」是 EON 最難查的一類問題。原因不複雜：**在 EON 裡，一個查詢本來就不只在一台機器上跑。** 計畫會散到多個節點，結果再收回其中一台，這中間有三條不同的路徑，故障表現卻長得幾乎一樣——`select 1` 很快回來，正式查詢卻卡住。

本篇用本機 3 節點 EON 叢集實查，先把三條路徑分清楚，再給一份「症狀 → 查哪張表 → 看哪個欄位」的順序。四個最實用的結論：

| 問題 | 本機實測答案 |
|------|--------------|
| `node_states` 是現況嗎？ | 不是，是**事件紀錄**：39 筆、每節點 13 筆，且沒有 `state` 欄位（查了會報 42703） |
| 怎麼確認「現在」的狀態？ | 取每節點最新一筆：本機三台都是 `UP`，時間 `2026-12-08 22:31:34 UTC` |
| 怎麼知道有幾條跨節點路徑在跑？ | `EXPLAIN` 的 All Nodes Vector + 計畫裡的 `Send`/`Recv`：本機一次聚合查詢有 2 組（Net id 1000、1001） |
| depot 取檔走網路還是走 S3？ | 看 `depot_fetches.source_node`：本機 30 筆全是 `node0001`，2.4 MB/3 ms ≈ **0.8 GB/s**，是區網不是 S3 |

還有一個容易被忽略的前提：本叢集 `get_design_ksafe()` 回 **0**，`v_monitor.critical_nodes` 於是把三個節點全部列為關鍵節點。在這種叢集上，「重啟一顆節點看看」不是排查手段，是資料遺失風險。

![EON 三條路徑：client 經 5433 進入某一節點，節點之間 spread 傳控制、5434 傳資料，depot 與 communal 之間走 S3；數字為本機實測]({{ '/assets/images/eon-node-paths.svg' | relative_url }}){: loading="lazy" }

---

## 二、實測環境

| 項目 | 值 |
|------|-----|
| 資料庫 | `eondb`（EON），3 節點，K-Safe = 0（`get_design_ksafe()` 實查回 0） |
| 版本 | `Vertica Analytic Database v25.4.0-0` |
| shard | 4：`replica` + `segment0001`~`segment0003` |
| 節點位址 | `v_eondb_node0001` 10.89.10.11、`0002` 10.89.10.12、`0003` 10.89.10.13（`node_address` 與 `export_address` 相同） |
| client 入口 | 192.168.100.9 的 1533 / 2533 / 3533（三個埠指向同一叢集，只是連線備援） |
| communal storage | `s3://verticadb/eondb`（`sharing_type = DATA`） |
| depot | `/data/depot/eondb/v_eondb_node000N_depot`，三份 |
| 資料規模 | 1,487 個 container、1,099,952,501 筆（504 / 505 / 478 分佈在三節點） |
| 對照組 | Enterprise `testdb`（同版本、單節點、192.168.100.9） |
| 實測時間 | 2026-12-13 05:00 起（Asia/Taipei） |

**全程唯讀。** 只跑 `SELECT`、`EXPLAIN`，加上主機端的 `ss` 與 `nc`；沒有 `CREATE`/`DROP`/`ALTER`，沒有 `STOP_NODE`、`START_NODE`、`REBALANCE_SHARDS`，沒有改任何 config parameter。

時間欄位說明：EON 這邊的 `now()` 與所有 `timestamptz` 都是 UTC（輸出帶 `+00`），本文除特別標註外都用 UTC；換算台北時間請 +8 小時。

---

## 三、三條路徑：spread、5434、communal

EON 節點之間不是只有一條線。把官方文件與本機實查對起來，實際上有三條：

| 路徑 | 用途 | 官方埠（25.4） | 本機實查 |
|------|------|----------------|----------|
| spread | 叢集控制訊息：節點加入/離開、state 變更、DDL 廣播 | 4803 TCP（client 連線）、4803/4804 UDP（daemon 之間） | 三節點的 TCP 4803 都可連；本機 `node_states` 三個節點 SHUTDOWN 落在**同一毫秒**，就是這條路徑的行為特徵 |
| point-to-point | 節點之間的資料搬移：計畫中的 `Send`/`Recv`、depot 之間的檔案取用 | 5434 TCP（= client port +1） | 三節點的 5434 都可連；`depot_fetches` 的 `source_node` 欄位直接指出對造節點 |
| communal storage | 持久層：depot 沒有的檔案回 S3 拿，depot 髒了往 S3 推 | 由 S3 endpoint 決定，不屬於叢集內埠 | `s3://verticadb/eondb`；`depot_fetches` 的 `destination_file` 是節點上的 depot 路徑 |

三條路徑的失敗症狀幾乎一樣，差別在「谁受影響」：

- **spread 有問題**：所有節點一起受影響，常見是節點狀態亂跳、`node_states` 短時間內出現大量事件、DDL 卡在廣播階段。
- **5434 有問題**：單一查詢卡住、其他查詢正常，`EXPLAIN` 看起來沒問題（計畫是好的，是搬不動）。
- **communal 有問題**：第一次讀某個 projection 很慢、第二次變快（depot 有了），`depot_fetches` 會增加。

這個分類不是文件上的說法，是下面四段實測推出來的。

---

## 四、實測一：`node_states` 是事件紀錄，不是現況

第一個坑是欄位。照直覺寫 `where state = 'DOWN'`，25.4 會直接報錯：

```
=> SELECT node_name, state FROM v_monitor.node_states;
ERROR 2624:  Column "state" does not exist
```

正確欄位只有四個：`event_timestamp`、`node_id`、`node_name`、`node_state`。而且它是**歷史事件表**，每節點 13 筆：

```
=> SELECT node_name, node_state, count(*) AS events
   FROM v_monitor.node_states GROUP BY 1,2 ORDER BY 1,2;

  node_name        | node_state   | events
-------------------+--------------+--------
 v_eondb_node0001  | DOWN         |      2
 v_eondb_node0001  | INITIALIZING |      3
 v_eondb_node0001  | READY        |      3
 v_eondb_node0001  | SHUTDOWN     |      2
 v_eondb_node0001  | UP           |      3
 ...（node0002、node0003 同型，共 39 筆）
```

所以「現在」的狀態要自己取最新一筆：

```sql
SELECT node_name, node_state, event_timestamp
FROM (
  SELECT node_name, node_state, event_timestamp,
         row_number() OVER (PARTITION BY node_name ORDER BY event_timestamp DESC) AS rn
  FROM v_monitor.node_states
) x
WHERE rn = 1
ORDER BY node_name;
```

```
  node_name        | node_state |        event_timestamp
-------------------+------------+-------------------------------
 v_eondb_node0001  | UP         | 2026-12-08 22:31:34.845158+00
 v_eondb_node0002  | UP         | 2026-12-08 22:31:34.845065+00
 v_eondb_node0003  | UP         | 2026-12-08 22:31:34.845338+00
```

三台都是 `UP`，但如果你把整張表撈出來數 `DOWN`，會數到 **6 筆**，然後誤報「有節點掛掉」。這是這張表最常見的誤判。

---

## 五、實測二：一次整叢集重啟的時間軸

`node_states` 的價值在於它留下了完整的時間軸。本機最近一次重啟是 2026-12-08（台北時間 12-09 早上 6:30），三節點合計 15 筆事件：

```
  node_name        | node_state   |        event_timestamp
-------------------+--------------+-------------------------------
 v_eondb_node0001  | SHUTDOWN     | 2026-12-08 22:30:55.563458+00
 v_eondb_node0002  | SHUTDOWN     | 2026-12-08 22:30:55.563500+00
 v_eondb_node0003  | SHUTDOWN     | 2026-12-08 22:30:55.563502+00
 v_eondb_node0002  | DOWN         | 2026-12-08 22:30:56.246040+00
 v_eondb_node0001  | DOWN         | 2026-12-08 22:30:56.530329+00
 v_eondb_node0003  | DOWN         | 2026-12-08 22:30:56.543720+00
 v_eondb_node0002  | INITIALIZING | 2026-12-08 22:31:34.810382+00
 v_eondb_node0003  | INITIALIZING | 2026-12-08 22:31:34.821911+00
 v_eondb_node0001  | INITIALIZING | 2026-12-08 22:31:34.837975+00
 v_eondb_node0003  | READY        | 2026-12-08 22:31:34.844514+00
 v_eondb_node0002  | READY        | 2026-12-08 22:31:34.844519+00
 v_eondb_node0001  | READY        | 2026-12-08 22:31:34.844687+00
 v_eondb_node0002  | UP           | 2026-12-08 22:31:34.845065+00
 v_eondb_node0001  | UP           | 2026-12-08 22:31:34.845158+00
 v_eondb_node0003  | UP           | 2026-12-08 22:31:34.845338+00
```

三個數字值得記住：

1. **SHUTDOWN 三個節點相差 44 微秒**（.563458 / .563500 / .563502）。這種同步程度只會出現在「叢集層級的停止指令」，不會是三個獨立故障。
2. **DOWN 到 INITIALIZING 之間空了 38.3 秒**（22:30:56.246 → 22:31:34.810）。這段是作業系統層重啟服務的時間，在 Vertica 的監控表裡看不到任何東西——這也是為什麼「重啟後查不到原因」。
3. **READY 到 UP 只花 0.4 毫秒**（.844519 → .845065）。`READY` 代表節點已能接受連線但尚未加入叢集廣播，`UP` 才是真的可查詢。

所以「節點看起來活著」有三種不同的意思：`READY`（服務起來了）、`UP`（加入叢集了）、以及「能查到資料」（訂閱狀態 `ACTIVE`）。三者要分開確認。

---

## 六、實測三：訂閱、關鍵節點、eviction

狀態表說節點 UP，接下來要確認「資料歸屬」有沒有問題。三張表一起看：

```
=> SELECT s.shard_name, s.shard_type, ns.node_name, ns.is_primary, ns.subscription_state
   FROM v_catalog.shards s
   JOIN v_catalog.node_subscriptions ns ON ns.shard_name = s.shard_name
   ORDER BY 1,3;

  shard_name  | shard_type |     node_name     | is_primary | subscription_state
--------------+------------+-------------------+------------+--------------------
 replica      | Replica    | v_eondb_node0001  | True       | ACTIVE
 replica      | Replica    | v_eondb_node0002  | False      | ACTIVE
 replica      | Replica    | v_eondb_node0003  | False      | ACTIVE
 segment0001  | Segment    | v_eondb_node0001  | True       | ACTIVE
 segment0002  | Segment    | v_eondb_node0002  | True       | ACTIVE
 segment0003  | Segment    | v_eondb_node0003  | True       | ACTIVE
```

6 筆、全部 `ACTIVE`、`is_resubscribing` 全是 `False`。這個組合的意思是：**沒有進行中的 resharding、沒有節點在補訂閱**。如果這裡看到 `is_resubscribing = True`，就算 `node_states` 三台都 UP，查詢也會慢——因為資料正在節點之間移動。

接著看「誰不能死」：

```
=> SELECT * FROM v_monitor.critical_nodes;
       node_id       |     node_name
---------------------+-------------------
 45035996273704992   | v_eondb_node0001
 45035996273705162   | v_eondb_node0003
 45035996273705158   | v_eondb_node0002
```

三筆，等於節點總數。因為 `get_design_ksafe()` 回 0——沒有副本，任何一台都能讓資料庫失去可用性。這一點會直接改變排查策略：在 K=0 的叢集上，所有「先重啟再說」的動作都要先問「資料還在不在」。

再看 eviction：

```
=> SELECT * FROM v_monitor.node_evictions;
（0 筆）
```

`node_evictions` 記錄的是「叢集把某個節點踢出去」的事件，本機從建庫至今 0 筆。也就是說，先前那些 `SHUTDOWN`/`DOWN` 都是**正常停止**（三段式：SHUTDOWN → DOWN → 重啟），不是節點失聯被驅逐。這兩者的處置完全不同：正常停止可以照計畫重啟，被 eviction 的節點回來後還要確認訂閱有沒有補齊。

---

## 七、實測四：depot 取檔走的是哪條路

`v_monitor.depot_fetches` 是最容易被誤用的表。先看它到底記了什麼：

```
=> SELECT node_name, count(*) AS fetches, min(fetch_time_ms) AS min_ms,
          max(fetch_time_ms) AS max_ms,
          sum(CASE WHEN submission_time IS NULL THEN 1 ELSE 0 END) AS null_submit,
          sum(CASE WHEN wait_time_ms   IS NULL THEN 1 ELSE 0 END) AS null_wait
   FROM v_monitor.depot_fetches GROUP BY 1 ORDER BY 1;

     node_name     | fetches | min_ms | max_ms | null_submit | null_wait
-------------------+---------+--------+--------+-------------+-----------
 v_eondb_node0002  |      15 |      0 |      3 |          15 |        15
 v_eondb_node0003  |      15 |      0 |      3 |          15 |        15
```

30 筆，全部集中在 node0002 與 node0003，`submission_time` 與 `wait_time_ms` **30/30 全是 NULL**——所以「用這張表量等待時間」在本機做不到。能用的是 `source_node`：

```
=> SELECT node_name, source_node, file_size_bytes, fetch_time_ms, reason
   FROM v_monitor.depot_fetches ORDER BY fetch_time_ms DESC LIMIT 3;

     node_name     |    source_node    | file_size_bytes | fetch_time_ms | reason
-------------------+-------------------+-----------------+---------------+--------
 v_eondb_node0002  | v_eondb_node0001  |         2471634 |             3 |
 v_eondb_node0002  | v_eondb_node0001  |          311364 |             3 |
 v_eondb_node0003  | v_eondb_node0001  |         2471634 |             2 |
```

三筆的 `source_node` 都是 `v_eondb_node0001`，`destination_file` 是 `node0002/0003` 自己的 depot 路徑。也就是說：**這兩台是向 node0001 的 depot 拿檔案，不是回頭讀 S3。**

速度可以驗算：2,471,634 bytes ÷ 3 ms ≈ 0.82 GB/s（同一檔案在 node0003 是 2 ms，≈1.24 GB/s）。S3 不可能有這個數字，這是 10.89.10.0/24 這條 bridge 的速度。（`fetch_time_ms` 是整數毫秒，只能當量級判斷，不要拿去算 SLA。）

還有一個時序細節：這 30 筆全部發生在 2026-11-09，也就是建庫、初次載入那天（最早 07:31、最晚 13:50），之後就再也沒有新的 fetch。資料量相對於 depot 太小，讀什麼都命中本機快取。**所以本機無法重現「depot miss 拖慢查詢」**，這一篇不會假裝量到。

---

## 八、實測五：查詢在哪裡跨網路

前面都是「叢集覺得自己怎樣」，這一節是「查詢實際怎麼跑」。用一張 500 萬筆的表：

```
=> EXPLAIN SELECT count(*) AS n, sum(net_dollar_amount) AS revenue
   FROM online_sales.online_sales_fact;

 Access Path:
 +-GROUPBY HASH (SORT OUTPUT) ... (PATH ID: 2)
 |  Execute on: All Nodes
 | +---> STORAGE ACCESS for online_sales_fact [Cost: 3K, Rows: 5M] (PATH ID: 3)
 | |      Projection: default_namespace.online_sales.online_sales_fact_super
 | |      Execute on: All Nodes

 All Nodes Vector:
   node[0]=v_eondb_node0001 (initiator) Up
   node[1]=v_eondb_node0002 (executor)  Up
   node[2]=v_eondb_node0003 (executor)  Up

 Participating subscriptions:
   replica: [<0, 1, 2>]
   segment0001: [<0>]
   segment0002: [<1>]
   segment0003: [<2>]
```

計畫裡有兩個 `Send`/`Recv` 配對，這是重點：

- **Net id 1000**：`Send to: node0001, node0002, node0003` + `Resegment` —— 每個節點把自己掃到的部分結果依 group key 重散佈到所有節點。
- **Net id 1001**：`Send to: node0001` —— 各節點把最終結果收回 initiator。

實跑這一條：

```
=> SELECT count(*) AS n, sum(net_dollar_amount) AS revenue FROM online_sales.online_sales_fact;
    n     |    revenue
----------+----------------
 5000000  | 1408490351.0

（v_monitor.query_requests）node_name = v_eondb_node0001，request_duration_ms = 34，success = True
```

500 萬筆、34 ms。而同一張表做 `sale_date_key / 10000` 的 group by（1,461 組）是 **400 ms**——多出來的全是 resegment 與排序的成本。

三個節點都真的參與了。`v_monitor.execution_engine_profiles` 對同一個 statement 統計：

```
     node_name     | counters
-------------------+----------
 v_eondb_node0001  |     3291
 v_eondb_node0002  |     3298
 v_eondb_node0003  |     3298
```

（`counters` 是該節點上這個 statement 的 profile 列數。）要老實說一句：這些 counter 在本機大多是記憶體類（`reserved rid memory` 最大 25,165,824 bytes），`bytes sent`/`bytes received` 在這個 statement 上全是 0，所以**拿不到逐跳的網路位元組數**。能確定的是「三台都跑了」，不是「哪一段慢」。

這也解釋了為什麼「節點 UP 但查詢卡住」難查：`node_states` 只反映叢集 membership，查詢卡在 `Send`/`Recv` 上時，membership 完全正常。

---

## 九、網路層實測：埠與位址

資料庫自己說沒問題，就往下一層看。本機的節點跑在 podman 的 `10.89.10.0/24` bridge 上（主機端 `10.89.10.1`），對外再由 `192.168.100.9` 的埠對映進來。

主機端在聽的埠：

```
$ ss -ltnp | grep -E "4803|5433|5434|1533|2533|3533"
LISTEN 0 128    0.0.0.0:5433   0.0.0.0:*
LISTEN 0 256    0.0.0.0:5434   0.0.0.0:*
LISTEN 0 4096   0.0.0.0:1533   0.0.0.0:*
LISTEN 0 4096   0.0.0.0:2533   0.0.0.0:*
LISTEN 0 4096   0.0.0.0:3533   0.0.0.0:*
LISTEN 0 25  192.168.100.9:4803 0.0.0.0:*
```

`5433`/`5434`/`4803` 是 Enterprise `testdb`（直接跑在主機上，綁 192.168.100.9）；`1533`/`2533`/`3533` 是 EON 的三個入口。**注意 EON 的 spread 4803 沒有出現在主機上**——它在容器內，走的是 bridge。

從主機測三節點的三個埠：

```
$ for h in 10.89.10.11 10.89.10.12 10.89.10.13; do
    for p in 4803 5433 5434; do nc -z -w2 $h $p && echo "$h:$p open"; done
  done
10.89.10.11:4803 open   10.89.10.11:5433 open   10.89.10.11:5434 open
10.89.10.12:4803 open   10.89.10.12:5433 open   10.89.10.12:5434 open
10.89.10.13:4803 open   10.89.10.13:5433 open   10.89.10.13:5434 open
```

9 個組合全通。這一輪只測 TCP：spread 的 daemon-to-daemon 是 UDP 4803/4804，`nc -z` 測不到，要用官方文件的 `nc -l 4804` 方式兩端對測。

還有兩個位址欄位要看：

```
=> SELECT node_name, node_address, export_address FROM v_catalog.nodes;

  node_name        | node_address | export_address
-------------------+--------------+----------------
 v_eondb_node0001  | 10.89.10.11  | 10.89.10.11
 v_eondb_node0002  | 10.89.10.12  | 10.89.10.12
 v_eondb_node0003  | 10.89.10.13  | 10.89.10.13
```

**節點只知道自己的 bridge 位址**，不知道 192.168.100.9。如果 client 設定檔裡寫的是 `export_address`，從外部一定連不上；反過來，如果節點之間的 5434 被防火牆擋住，從 client 端測 1533 永遠是通的——因為那是兩條不同的路徑。這就是「連得上、查不動」的典型成因。

我的 session 落在哪台也可以查：

```
=> SELECT node_name, client_hostname, client_type FROM v_monitor.sessions;

     node_name     |   client_hostname   |   client_type
-------------------+---------------------+----------------
 v_eondb_node0001  | 192.168.100.9:58552 | vertica-python
```

連 1533 進來，落在 node0001。換一個入口埠，就可能落在別的節點——這也是為什麼「同一條 SQL 有時快有時慢」：initiator 不同，跨節點的距離就不同。

---

## 十、症狀 → 查哪張表 → 看哪個欄位

把上面的順序固定下來，變成可執行的清單：

| 症狀 | 先查 | 看什麼 | 本機基準值 |
|------|------|--------|-----------|
| 不確定節點是否真的 UP | `v_monitor.node_states`（取每節點最新一筆） | `node_state`、`event_timestamp` | 3 筆全 `UP`，2026-12-08 22:31:34 UTC |
| 有節點在重啟中 | 同上 | 是否停在 `READY` 沒進 `UP` | READY→UP 只差 0.4 ms，停住就是異常 |
| 查詢慢但節點都 UP | `EXPLAIN` 的 All Nodes Vector | initiator / executor 清單 | node0001 initiator，其餘 executor |
| 跨節點搬資料卡住 | `v_monitor.execution_engine_profiles` | 是否三台都有 profile | 3,291 / 3,298 / 3,298 |
| 懷疑 depot 一直回 S3 | `v_monitor.depot_fetches` | `source_node`、`fetch_time_ms` | 30 筆、source 全是 node0001、1~3 ms |
| 懷疑 resharding 沒做完 | `v_catalog.node_subscriptions` | `is_resubscribing`、`subscription_state` | 6 筆全 `ACTIVE`、`False` |
| 想確認「還剩幾台可以死」 | `v_monitor.critical_nodes` + `get_design_ksafe()` | 筆數 | 3 筆、K=0 |
| 節點是不是被踢掉的 | `v_monitor.node_evictions` | 有無紀錄 | 0 筆（都是正常停止） |
| 連線打不進去 | `v_catalog.nodes` 的兩個位址欄位 + `nc` | `node_address` vs client 設定 | 10.89.10.x vs 192.168.100.9 |

順序上的原則：**先確認 membership（node_states）→ 再確認資料歸屬（subscriptions）→ 再確認計畫是否跨節點（EXPLAIN）→ 最後才看埠與位址。** 反過來做（先 ping、先重啟）通常會把時間浪費在沒問題的層。

---

## 十一、常見錯誤與反模式

**1. 把 `node_states` 當現況查**

```
ERROR 2624: Column "state" does not exist
```

就算欄位猜對，`where node_state = 'DOWN'` 也會把歷史的 6 筆撈出來。這張表沒有「當前」的概念，一定要用 `row_number()` 取最新。

**2. 把「節點 UP」等同「叢集健康」**

本機三台都 UP，但 `critical_nodes` 也是三筆、K=0。UP 只代表 membership 正常，不代表有副本、不代表 depot 有資料、不代表查詢跑得動。

**3. 用 `ping` 判斷節點間通訊**

ICMP 通不代表 5434 通。本機的三條路徑是三種不同的埠與方向，`ping` 只驗了 IP 層。要驗就驗 4803/5433/5434，而且要從**節點對節點**驗，不是從 client 驗。

**4. 拿 `depot_fetches` 的 `wait_time_ms` 算延遲**

本機 30 筆全是 NULL。這個欄位在別的版本/設定下可能有值，但在本機它什麼都沒有——照抄網路文章會得到一張空表，然後誤判成「沒有延遲」。

**5. 先重啟再說**

K=0 的叢集上，重啟不是「排除法」，是「把僅存的一份資料離線」。本機的 38.3 秒停機視窗裡，資料庫是完全不可用的；在生產環境，這個視窗要當成變更事件處理，而不是排查手段。

---

## 十二、風險與建議

**現在就能做（唯讀、低風險）**

- 把「取每節點最新狀態」寫成固定查詢，放進日常檢查，而不是每次手寫。
- 監控 `node_subscriptions.is_resubscribing`：出現 `True` 就表示有資料在搬，這時候的慢是正常的。
- 監控 `critical_nodes` 筆數：等於節點總數時，任何維護都要有資料遺失的心理準備。
- 在主機端保留 `ss -ltnp` 與 `nc` 的基準輸出（本篇那 9 個 open），故障時可以立刻比對「哪個埠消失了」。

**需要變更（要窗口、要核准）**

- 調整 spread 走獨立控制網路（`install_vertica --control-network`）：這是安裝期參數，事後改要重建。
- 提高 K-Safe：需要先有足夠節點與空間，且會改變 resharding 行為。
- 對 depot 調大或改 pin policy：會擠壓 DATA/TEMP，必須先算磁碟水位。

**明確未實測的部分**：本機沒有辦法製造「節點 UP 但 5434 不通」的狀態（那需要動防火牆或 stop 服務，都超出唯讀範圍），所以上面關於「單一查詢卡住、其他正常」的描述是從計畫形狀與三條路徑的分工推出來的，不是現場重現。同樣地，spread 的 UDP 4803/4804 沒有實測，只驗了 TCP。

---

## 十三、參考資料

- Vertica 25.4 Documentation — Reserved ports：<https://docs.rocketsoftware.com/r/vertica_25.4/en-us/ensure-ports-are-available.html>
- Vertica 25.4 Documentation — Configure the network（`--control-network`、point-to-point）：<https://docs.rocketsoftware.com/bundle/vertica_25.4/page/setup/set-up-on-premises/before-you-install/configure-network/index.html>
- Vertica 25.4 Documentation — Large cluster 與 Spread 的 120 節點上限：<https://docs.rocketsoftware.com/r/vertica_25.4/en-us/admin/managing-db/managing-nodes/large-cluster/index.html>
