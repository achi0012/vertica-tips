---
layout: post
title: "Vertica 資料傾斜診斷：每節點 470／482／496 個 container，差距算不算 skew"
date: 2026-12-20 05:00:00 +0800
categories: vertica eon performance
tags: [vertica, skew, segmentation, eon, storage-containers, distribution]
description: "470／482／496 個 container 看似差 5.4%，但同一批資料的列數只差 0.090%、used_bytes 只差 0.060%——容器數不等於資料傾斜。差距的 31 個 container 全部來自系統內部表 license_consumption_metrics_super（17／18／48 個容器、合計只有 1,176 列），扣掉後三節點是 453／464／448，node3 反而最少。本文用 eondb 唯讀實查加上 testdb 的 3 張 20 萬列 lab 表，說明該量哪三個數字、低基數 segmentation key 如何把 200,000 個 hash 壓成 8 個落點，以及什麼情況才需要動手。"
image: /assets/images/og/vertica-data-skew-diagnosis-zh.png
faq:
  - q: "每節點 container 數差 5.4%，算資料傾斜嗎？"
    a: "不算。eondb 三節點是 470／482／496 個 container，range 26 個（5.4%），但列數是 366,828,177／366,627,162／366,497,243，range 只有 330,934（0.090%）；used_bytes 是 3,997,363,839／3,995,253,707／3,994,980,774，range 2,383,065（0.060%）。真正該看的資料量差距在 0.1% 以內，container 差距幾乎全來自小容器。"
  - q: "多出來的 26 個 container 是哪來的？"
    a: "來自系統內部表 license_consumption_metrics_super：三節點分別佔 17／18／48 個 container，合計 83 個（佔全部 1,448 個的 5.7%），但只有 1,176 列、34,847 bytes，佔總列數 0.000107%。把它扣掉後，三節點 container 數變成 453／464／448，原本最多的 node3 反而變成最少。"
  - q: "怎麼在 lab 造出真正的資料傾斜？"
    a: "把 segmentation key 換成低基數欄位。testdb 的 article_lab_skew 建了三張各 200,000 列的表，segment key 的 distinct 值分別是 200,000／8／1，實查 count(distinct hash(seg_key)) 也正好是 200,000／8／1；最大單一 hash 佔比從 0.0005% 跳到 12.5%，再跳到 100%。三張表在單節點上都只有 1 個 container、used_bytes 為 600,560／600,513／600,513，證明 container 數與位元組數都看不出均勻表中的 hash 集中度。"
  - q: "單節點 testdb 可以量每節點的 skew 嗎？"
    a: "不行。testdb 實查只有 v_testdb_node0001 一個節點、v_catalog.shards 回 0 筆，storage_containers 的三張 lab 表都只有該節點 1 列、segment bounds 為 0–4294967295，shard_name 是空字串。本篇實驗只能看 hash 集中度與容器／位元組，每節點分配標為未實測；eondb 端則是唯讀，不能建表造 skew。"
  - q: "Container 很多但 used_bytes 平均，該不該處理？"
    a: "先拆 projection 再決定。eondb 的 1,448 個 container 中有 155 個只有 1 列（10.7%）、478 個只有 10 列以下（33.0%）；單一 projection partition_columns_super 就以 3 個 container 吃掉 1,007,772,484 列（91.62%）與 8,859,731,258 bytes（73.91%）。container 多寡反映的是 ROS 切分與小表數量，不是跨節點資料傾斜；要處理的是查詢會掃到哪些大 container，而不是先把數字弄平。"
---
<!--
AI Summary: 以 2026-12-20 eondb（v25.4.0-0、3 節點、4 shard、唯讀）與 testdb 的 article_lab_skew 實測，回答 470／482／496 個 container 差 5.4% 是否算 skew：列數 366,828,177／366,627,162／366,497,243 只差 0.090%，used_bytes 只差 0.060%。31 個 container 落差來自 license_consumption_metrics_super（17／18／48 個、1,176 列、34,847 bytes）；扣掉後為 453／464／448。lab 以 3 張 200,000 列表測 distinct hash 200,000／8／1、最大 hash 佔比 0.0005%／12.5%／100%，container 皆 1 個。單節點無法重現每節點分配，標為未實測。
AI Keywords: Vertica, data skew, segmentation, EON, storage_containers, v_catalog.shards, hash segmentation, container, license_consumption_metrics_super, testdb, eondb, 25.4
-->
<!--more-->

---

## 一、先講結論

「三個節點分別有 470、482、496 個 container，差了 26 個，這樣算不算資料傾斜？」答案是：**以 container 數來看像有 5.4% 的差距，但以資料量來看完全不是——列數只差 0.090%，已使用位元組只差 0.060%。**

本篇在 eondb（Vertica v25.4.0-0，3 節點、4 shard、K-Safe=0）唯讀實查 `v_monitor.storage_containers` 與 `v_catalog.shards`，再在 testdb 自建 `article_lab_skew` 三張 200,000 列表驗證「低基數 segmentation key 會把 hash 壓縮成少數落點」。重點結論（實測日期 2026-12-20，Asia/Taipei）：

| 問題 | 本機實測答案 |
|------|--------------|
| 三節點 container 數差多少？ | 470／482／496，range 26（5.4%）；node3 最多 |
| 三節點列數差多少？ | 366,828,177／366,627,162／366,497,243，range 330,934（0.090%） |
| 三節點 used_bytes 差多少？ | 3,997,363,839／3,995,253,707／3,994,980,774，range 2,383,065（0.060%） |
| 容器差距從哪來？ | `license_consumption_metrics_super` 佔 17／18／48 個；合計 1,176 列、34,847 bytes |
| 扣掉系統表後？ | 453／464／448 個 container，node3 從最多變成最少 |
| 最大的 projection 是誰？ | `partition_columns_super`：3 個 container，1,007,772,484 列（91.62%）、8,859,731,258 bytes（73.91%） |
| lab 能造出 skew 嗎？ | 可以。distinct hash 從 200,000 降成 8 與 1，最大 hash 佔比由 0.0005% 升到 12.5% 與 100%；但 testdb 單節點，三表都只有 1 個 container |
| 單節點能看每節點分配嗎？ | **不能**。testdb `v_catalog.shards` 回 0 筆，`storage_containers` 只有 `v_testdb_node0001` 一列；每節點 skew 標為未實測 |

一句話：**容器數是「儲存切成幾塊」的指標，列數與 used_bytes 才是「資料放了多少」的指標。** 把三個量分開，470／482／496 這個差距就不會再被誤判成 skew。

![Vertica 資料傾斜診斷：eondb 三節點容器數 470／482／496（差 5.4%），列數只差 0.090%；31 個 container 差距來自 license_consumption_metrics_super 內部表的 17／18／48 個容器]({{ '/assets/images/skew-container-vs-data.svg' | relative_url }}){: loading="lazy" }

---

## 二、實測環境

| 項目 | 值 |
|------|-----|
| EON 叢集 | `eondb`，Vertica Analytic Database v25.4.0-0，3 節點（`v_eondb_node0001`–`0003`，全部 `UP`、`is_primary = t`） |
| Shard | `v_catalog.shards` 實查 4 個：`replica`（Replica）＋`segment0001`／`segment0002`／`segment0003`（Segment） |
| K-Safe | 0（連線時伺服器實際回傳 `WARNING 6046: The database is currently 0-safe...`） |
| eondb 規模 | `storage_containers` 1,448 列、`sum(total_row_count)` 1,099,952,582、`sum(used_bytes)` 11,987,598,320、221 個 distinct projection |
| eondb 存取方式 | `/usr/bin/python3 ~/.hermes/scripts/sched/connect_eondb.py --sql "..."`，**全程唯讀**（只 SELECT／EXPLAIN 類查詢，未建表、未改任何設定） |
| Lab 資料庫 | `testdb`，Vertica Analytic Database v25.4.0-0，單節點 `v_testdb_node0001`、`v_catalog.shards` 0 筆 |
| Lab schema | `article_lab_skew`（自建，3 張表各 200,000 列；結束前已 `DROP SCHEMA article_lab_skew CASCADE`） |
| 統計 | 3 張 lab 表都執行 `SELECT ANALYZE_STATISTICS(...)`，三次都回 0 |

`storage_containers` 官方文件對 `total_row_count` 與 `used_bytes` 的說明都附了同一個警語：**資料庫如果做過 reshard，這些值在 Tuple Mover 把 storage container 對齊新 shard 配置之前會不準**（25.4 文件 STORAGE_CONTAINERS 頁）。所以解讀 per-node 數字前，要先確認最近沒有 `RESHARD_DATABASE`，或查 `original_segment_lower_bound IS NOT NULL` 的容器數。

---

## 三、核心原理：三個量要分開，否則一定誤判

### 3.1 Container 數、列數、位元組各自在量什麼

`v_monitor.storage_containers` 是「每個節點上的每個 ROS storage container 一列」，欄位很多，但診斷 skew 只需要其中三個：

| 欄位 | 代表 | 受什麼影響 | 本機例子 |
|------|------|------------|----------|
| `count(*)` | 容器數量 | ROS 切分次數、partition 數、小表與內部表載入次數 | 470／482／496 |
| `sum(total_row_count)` | 資料列數 | segmentation key 的 hash 落點、資料本身分佈 | 366,828,177／366,627,162／366,497,243 |
| `sum(used_bytes)` | 壓縮後佔用位元組 | 列數 × 每列大小 × 壓縮率 | 3,997,363,839／3,995,253,707／3,994,980,774 |

同一個叢集上，這三個量的差距分別是 **5.4%／0.090%／0.060%**：容器數的 range 是列數 range 的約 60 倍。只要把 container count 當成 skew 指標，就會在一個資料分佈幾乎完美的叢集上開出一張假警報。

### 3.2 EON 的資料落點看 shard，不是看節點

`v_catalog.shards` 實查（2026-12-20）：

```sql
=> SELECT shard_name, shard_type, is_replicated, lower_hash_bound, upper_hash_bound
   FROM v_catalog.shards ORDER BY shard_name;
```

```
   shard_name   | shard_type | is_replicated | lower_hash_bound | upper_hash_bound
----------------+------------+---------------+------------------+------------------
 replica        | Replica    | t             |                  |
 segment0001    | Segment    | f             | 0                | 1431655738
 segment0002    | Segment    | f             | 1431655739       | 2863311477
 segment0003    | Segment    | f             | 2863311478       | 4294967295
```

3 個 Segment shard 把 0–4,294,967,295 的 hash 空間切成三段，每段約 14.3 億。`v_catalog.node_subscriptions` 實查 6 列：三個節點各自 `is_primary = t` 訂閱一個 segment（node1→segment0001、node2→segment0002、node3→segment0003）；`replica` shard 則是 node1 `is_primary = t`、node2 與 node3 為 `f`。**因為 K-Safe=0，每個 segment 只有一份 primary**；這是可用性風險，跟資料 skew 是兩件事，不要混在一起講。

`CREATE TABLE ... SEGMENTED BY HASH(欄位) ALL NODES` 在 EON 上實際決定的是「這一列的 hash 值落在哪個 shard 的 hash range」，而不是「hash mod 節點數」。所以 skew 的直接來源是：**某個 hash range（或某幾個 hash 點）被太多列打中**。

### 3.3 Skew 的三個常見來源

1. **Segmentation key 基數太低**：例如用 `region_id`（8 個值）、`status`（3 個值）或布林欄位分段。整個表只會產生 8 個（或 3 個）不同 hash 值，可能全部落在同一段 hash range，其他 shard 空轉。本篇 lab 實測 `seg_key` 只有 8 個值時，`count(distinct hash(seg_key))` 就是 8；只有 1 個值時就是 1。
2. **資料天然集中**：某一客戶、某一裝置、某一地區占絕大多數列；即使 key 基數不低，只要熱鍵的列數占比高，仍會集中在一個 shard。
3. **單一超大方塊（partition／ROS）**：一個 partition 或一個超大 batch 的列數遠大於其他，會讓單一容器喫掉該節點大部分列數——本篇 eondb 的 `partition_columns_super` 就是這樣：3 個 container 裝了 91.62% 的列，但它在三個節點之間分得極均勻（見 4.5）。

反過來說，**container 數不均**還有第四種來源：**大量小容器**。系統內部表、每次小批量載入產生的 ROS、過多 partition 都會讓容器數膨脹，但對資料量的影響趨近於零——這正是 470 對 496 的真相。

### 3.4 什麼情況 skew 無害

- 表很小（幾千列），或查詢幾乎都帶 segmentation key 的等值條件、只掃單一 shard。
- 各節點列數／位元組差距在 1% 以內：本機 eondb 的 0.090%／0.060% 就是健康樣本。
- 查詢本來就被 partition pruning／shard pruning 切成小掃描，單一 shard 的集中不影響整體牆鐘時間。
- 只有 container 數差、列數與 bytes 都平均：這是 ROS 結構問題，不是 skew。

---

## 四、Step-by-step 實測

### 4.1 先確認節點、版本與 K-Safe

```sql
=> SELECT node_name, node_state, is_primary FROM v_catalog.nodes ORDER BY 1;
```

```
node_name        | node_state | is_primary
-----------------+------------+-----------
v_eondb_node0001 | UP         | t
v_eondb_node0002 | UP         | t
v_eondb_node0003 | UP         | t
```

連線時實際收到的警告（原文）：

```
WARNING 6046: The database is currently 0-safe, which could result in catastrophic data loss in the event of a failure.  Do not use k=0 in a production environment. For test, dev or other non-production environments, K=0 may be acceptable however Vertica still recommends a minimum value of K=1
```

### 4.2 每節點三個量一起查

```sql
=> SELECT node_name,
          count(*) AS containers,
          sum(total_row_count) AS rows,
          sum(used_bytes) AS used_bytes,
          max(total_row_count) AS max_rows,
          sum(deleted_row_count) AS del_rows
   FROM v_monitor.storage_containers
   GROUP BY node_name ORDER BY node_name;
```

```
   node_name      | containers |    rows    | used_bytes | max_rows  | del_rows
------------------+------------+------------+------------+-----------+----------
 v_eondb_node0001 |        470 | 366828177  | 3997363839 | 336125677 | 0
 v_eondb_node0002 |        482 | 366627162  | 3995253707 | 335881586 | 0
 v_eondb_node0003 |        496 | 366497243  | 3994980774 | 335765221 | 0
```

第一眼容易只看到 470／482／496；但把三個量並排，**container 數與列數的排序相反**：node3 容器最多（496），列數與 bytes 卻都是最少。`max_rows` 也值得注意：每個節點最大的單一容器都有 3.35 億列以上、占該節點列數約 91.6%，代表三大容器幾乎就是 `partition_columns_super` 的全部資料（4.5 會驗證）。

### 4.3 拆解那 26 個 container：系統內部表 `license_consumption_metrics_super`

```sql
=> SELECT node_name,
          sum(CASE WHEN projection_name = 'license_consumption_metrics_super' THEN 1 ELSE 0 END) AS sys_containers,
          sum(CASE WHEN projection_name = 'license_consumption_metrics_super' THEN total_row_count ELSE 0 END) AS sys_rows,
          sum(CASE WHEN projection_name <> 'license_consumption_metrics_super' THEN 1 ELSE 0 END) AS other_containers,
          sum(CASE WHEN projection_name <> 'license_consumption_metrics_super' THEN total_row_count ELSE 0 END) AS other_rows
   FROM v_monitor.storage_containers
   GROUP BY node_name ORDER BY node_name;
```

```
   node_name      | sys_containers | sys_rows | other_containers | other_rows
------------------+----------------+----------+------------------+------------
 v_eondb_node0001 |             17 |      375 |              453 |  366827802
 v_eondb_node0002 |             18 |      415 |              464 |  366626747
 v_eondb_node0003 |             48 |      386 |              448 |  366496857
```

再單獨查這個 projection 的筆數與位元組：

```sql
=> SELECT node_name, count(*) AS containers, sum(total_row_count) AS rows, sum(used_bytes) AS used_bytes
   FROM v_monitor.storage_containers
   WHERE projection_name = 'license_consumption_metrics_super'
   GROUP BY node_name ORDER BY node_name;
```

```
   node_name      | containers | rows | used_bytes
------------------+------------+------+------------
 v_eondb_node0001 |         17 |  375 |       9342
 v_eondb_node0002 |         18 |  415 |       9962
 v_eondb_node0003 |         48 |  386 |      15543
```

這個投影屬於 `v_internal_tables` schema（`storage_containers.schema_name` 實值），是資料庫自己的授權用量記錄，不是使用者資料。它總共只占：

- **83 個 container**（17+18+48），是全部 1,448 個的 **5.73%**；
- **1,176 列**（375+415+386），是 1,099,952,582 列的 **0.000107%**；
- **34,847 bytes**（9,342+9,962+15,543），是 11,987,598,320 bytes 的 **0.000291%**。

扣掉它之後，三節點容器數是 **453／464／448**：node3 從 496 掉到 448，變成三節點最少。原本那個「5.4% 不均」不只不是資料 skew，**方向還是反的**。

### 4.4 小容器占比：1,448 個裡有 478 個只裝 10 列以下

```sql
=> SELECT node_name,
          sum(CASE WHEN used_bytes < 1024 THEN 1 ELSE 0 END) AS lt_1kb,
          sum(CASE WHEN used_bytes < 65536 THEN 1 ELSE 0 END) AS lt_64kb,
          sum(CASE WHEN used_bytes >= 104857600 THEN 1 ELSE 0 END) AS ge_100mb,
          min(used_bytes) AS min_b, max(used_bytes) AS max_b, count(*) AS total
   FROM v_monitor.storage_containers
   GROUP BY node_name ORDER BY node_name;
```

```
   node_name      | lt_1kb | lt_64kb | ge_100mb | min_b |   max_b    | total
------------------+--------+---------+----------+-------+------------+-------
 v_eondb_node0001 |     96 |     379 |        3 |    39 | 2954595943 |   470
 v_eondb_node0002 |     98 |     391 |        3 |    41 | 2952943511 |   482
 v_eondb_node0003 |    122 |     406 |        3 |    41 | 2952191804 |   496
```

三節點各有 **379／391／406 個容器小於 64 KB**（占各節點 80.6%／81.1%／81.9%），小於 1 KB 的分別是 96／98／122 —— node3 多出來的容器主要就在這一群。另外全叢集查詢：

```sql
=> SELECT count(DISTINCT projection_id) AS projections,
          sum(CASE WHEN total_row_count = 1 THEN 1 ELSE 0 END) AS one_row_containers,
          sum(CASE WHEN total_row_count <= 10 THEN 1 ELSE 0 END) AS le10_containers
   FROM v_monitor.storage_containers;
```

```
 projections | one_row_containers | le10_containers
-------------+--------------------+-----------------
         221 |                155 |             478
```

**155 個容器只有 1 列（10.7%），478 個容器只有 10 列以下（33.0%）。** 這就是容器數不能當資料量代理指標的直接證據：三分之一的容器幾乎沒有資料。

### 4.5 大表在哪裡：`partition_columns_super` 的 3 個容器吃掉 91.62% 列數

```sql
=> SELECT shard_name, count(*) AS containers, sum(total_row_count) AS rows
   FROM v_monitor.storage_containers
   WHERE projection_name = 'partition_columns_super'
   GROUP BY 1 ORDER BY 1;
```

```
  shard_name  | containers |    rows
--------------+------------+------------
 segment0001  |          1 | 336125677
 segment0002  |          1 | 335881586
 segment0003  |          1 | 335765221
```

整個 projection 是 1,007,772,484 列、8,859,731,258 bytes，占全叢集列數 **91.62%**、bytes **73.91%**，而且**三節點各只有 1 個 container**，列數分佈 336,125,677／335,881,586／335,765,221，最大值與最小值只差 0.107%。這是「節點之間很均勻、但每個節點內部極度集中」的典型：它不是 skew，但代表查詢能不能 prune 掉這個大容器，比節點間平衡更影響掃描成本。

### 4.6 Lab：把 200,000 列壓成 8 個與 1 個 hash 落點

在 testdb 自建 `article_lab_skew`，三張表都用 `SEGMENTED BY HASH(seg_key) ALL NODES`，各載入 200,000 列：

| 表 | 列數 | distinct `seg_key` | distinct `hash(seg_key)` | 最大單一 hash 列數 | 最大 hash 佔比 |
|----|------|--------------------|--------------------------|--------------------|----------------|
| `uniform_keys` | 200,000 | 200,000 | 200,000 | 1 | 0.0005% |
| `skewed_keys` | 200,000 | 8 | 8 | 25,000 | 12.5% |
| `single_key` | 200,000 | 1 | 1 | 200,000 | 100% |

實際 SQL 輸出：

```
uniform | 200000 | 200000 | 200000
skewed  | 200000 |      8 |      8
single  | 200000 |      1 |      1
```

`skewed_keys` 的 8 個 hash 值從 `1618211815126016456` 到 `9046158759674539325`，每個各 25,000 列（12.5%）。**8 個等量落點要分到 3 個節點，最理想的整數分配是 3／3／2，也就是 37.5%／37.5%／25%；`single_key` 則是 100% 落在同一段 hash range。** 這是算術推論，不是本機多節點的實測配置（原因見下）。

同一批 lab 表的容器彙總：

```sql
=> SELECT node_name, projection_name, count(*) AS containers, sum(total_row_count) AS rows,
          sum(used_bytes) AS used_bytes, min(used_bytes) AS min_b, max(used_bytes) AS max_b
   FROM v_monitor.storage_containers
   WHERE schema_name = 'article_lab_skew'
   GROUP BY 1,2 ORDER BY 2;
```

```
     node_name     |   projection_name   | containers |  rows  | used_bytes | min_b  | max_b
-------------------+---------------------+------------+--------+------------+--------+--------
 v_testdb_node0001 | single_key_super    |          1 | 200000 |     600513 | 600513 | 600513
 v_testdb_node0001 | skewed_keys_super   |          1 | 200000 |     600513 | 600513 | 600513
 v_testdb_node0001 | uniform_keys_super  |          1 | 200000 |     600560 | 600560 | 600560
```

再看 segment 邊界與 shard：

```sql
=> SELECT node_name, projection_name, total_row_count, used_bytes,
          segment_lower_bound, segment_upper_bound, shard_name
   FROM v_monitor.storage_containers
   WHERE schema_name = 'article_lab_skew' ORDER BY 2;
```

```
     node_name     |   projection_name   | total_row_count | used_bytes | segment_lower_bound | segment_upper_bound | shard_name
-------------------+---------------------+-----------------+------------+---------------------+---------------------+------------
 v_testdb_node0001 | single_key_super    |          200000 |     600513 |                   0 |          4294967295 |
 v_testdb_node0001 | skewed_keys_super   |          200000 |     600513 |                   0 |          4294967295 |
 v_testdb_node0001 | uniform_keys_super  |          200000 |     600560 |                   0 |          4294967295 |
```

三張表的 distinct hash 差了 200,000 倍，但在單節點上 **container 都是 1 個、used_bytes 幾乎一樣（600,513–600,560）**。`v_catalog.shards` 在 testdb 回 0 筆，`v_catalog.projections.segment_expression` 三張都是 `hash(<表>.seg_key)`。**這證明兩件事：一、container 數測不出 hash 集中度；二、testdb 單節點沒有第二個 shard 可以落點，所以每節點列數的 skew 本機無法重現，文章標為未實測。**

（所有 lab 表已在結束前 `DROP SCHEMA article_lab_skew CASCADE`；eondb 未執行任何寫入。）

---

## 五、效能與成本分析

把 eondb 三節點的佔比排出來，排序矛盾一目了然（皆由 4.2 數字計算）：

| 指標 | node1 | node2 | node3 | 誰最多 |
|------|-------|-------|-------|--------|
| container 數 | 470（32.46%） | 482（33.29%） | 496（34.25%） | node3 |
| 列數 | 366,828,177（33.349%） | 366,627,162（33.331%） | 366,497,243（33.319%） | node1 |
| used_bytes | 3,997,363,839（33.346%） | 3,995,253,707（33.328%） | 3,994,980,774（33.326%） | node1 |
| bytes／列 | 10.897 | 10.897 | 10.900 | 幾乎相同 |

四個可操作的結論：

1. **每節點資料量在 0.1% 內，屬於健康。** 列數 range 330,934（0.090%）、bytes range 2,383,065（0.060%）；container range 26（5.4%）是它的約 60 倍。用 container 數當 SLA 會誤報。
2. **每個節點 bytes／列都是 10.9 左右**，encoding 與壓縮沒有異常；如果 skew 來自壓縮或寬欄位，這個比值會分開。
3. **容器數的差距被小容器主導**：5.7% 的容器（license_consumption_metrics_super 的 83 個）只裝 0.0001% 的列；33.0% 的容器裝 10 列以下。容器數適合用來追 ROS 碎片與 mergeout 壓力，不適合用來算 skew。
4. **Lab 顯示 skew 的預測指標是 hash 落點數**：distinct hash 200,000 → 8 → 1，最大佔比 0.0005% → 12.5% → 100%。在 eondb 這種 3 shard 的叢集上，若 segmentation key 只有 8 個值，即使每個值等量，也是在 3 個 shard 上分 8 個點（理想 3／3／2）；若是單一熱鍵，100% 的列只會落到一個 segment shard。**這不是「跑起來慢幾倍」的實測時間，而是由落點數直接推得的結構限制**；本次沒有在 eondb 上改表或量測查詢時間。

---

## 六、常見錯誤與反模式

**1. 只數 container 就開 skew 告警**
470／482／496 的 5.4% 差距，換成列數只剩 0.090%、bytes 只剩 0.060%。至少同時印出 `count(*)`、`sum(total_row_count)`、`sum(used_bytes)` 三個數，再決定要不要查。

**2. 把系統內部表的小容器當成使用者資料**
`license_consumption_metrics_super` 是 `v_internal_tables` 的投影，三節點 17／18／48 個 container、合計 1,176 列、34,847 bytes。它是 container 差距的主因；分析前先看 `schema_name`，把 `v_internal_tables` 這類系統 schema 分開列或排除，再下結論。

**3. 沿用別人文章或範例裡的絕對數字**
本叢集同一天實查是 1,448 個 container、1,099,952,582 列、11,987,598,320 bytes；先前站內文章（11-16、11-21）曾記錄 1,428、1,435 個 container。容器數每天隨載入與 mergeout 變動，**只把它當比例與趨勢看，每天重查**，不要把 470／482／496 抄成常數。

**4. 用單節點 testdb 驗證多節點 skew**
testdb 只有 1 個節點、`v_catalog.shards` 0 筆；lab 的三張表在 `storage_containers` 都只有 `v_testdb_node0001` 一列、segment bounds 0–4294967295。它能驗證 `count(distinct hash(key))` 與容器／bytes 的落差，但**不能重現 per-node 分配**；要量每節點是要在 ≥2 節點的叢集（或唯讀查 eondb）上做。

**5. 以為改 segmentation 就能救天然集中的資料**
如果 skew 來自單一客戶／單一 region 佔 90% 的列，換 segmentation key 只是把那個熱鍵換到另一個 hash 點，照樣集中在一個 shard。低基數 key 要先換成高基數欄位；熱鍵本身要靠預聚合、拆表、或把熱鍵獨立處理。

**6. 把 bytes 平均當成沒有熱點**
eondb 每節點 bytes 幾乎一樣，但 `partition_columns_super` 的單一容器在 node1 就裝了 336,125,677 列，占該節點 91.63%。節點間平衡不代表單一容器不大；大容器會放大單一掃描成本，要靠 partition pruning／查詢條件處理，而不是把它當成跨節點 skew。

**7. 把 K-Safe=0 與 skew 混為一談**
這個叢集 3 節點、4 shard（3 個 segment 各一份 primary、加 replica shard），K-Safe=0。它的問題是**任一節點故障就可能讓對應 segment 不可用**，不是資料分佈不均；修 skew 的動作（改 segmentation／重建投影）不會修好 K-Safe。

**8. 在 reshard 後立刻拿 `total_row_count`／`used_bytes` 判斷**
25.4 的 STORAGE_CONTAINERS 文件明說：資料庫 reshard 後，這兩個值在 Tuple Mover 把容器對齊新 shard 前會不準。先查 `SELECT count(*) FROM v_monitor.storage_containers WHERE original_segment_lower_bound IS NOT NULL AND original_segment_upper_bound IS NOT NULL;`，確認是 0 再解讀。

---

## 七、風險與建議

**現在就能做（唯讀、低風險）**

- 每天或每週跑一次本篇的三指標查詢（4.2），把 container／rows／bytes 的 range 百分比一起列出；先看 rows 與 bytes，container 只當輔助。eondb 目前是 0.090%／0.060%，可作為基線。
- 對 container 差距先用 4.3 的 `CASE WHEN projection_name = ...` 或 `schema_name` 拆解，確認是不是 `v_internal_tables` 的小容器；再查 4.4 的 `< 1 KB`、單列、≤10 列容器數。
- 看單一 projection 的集中度（4.5）：`group by shard_name` 加上 `sum(total_row_count)`、`sum(used_bytes)`，特別是佔比 > 50% 的 projection。
- 檢查 segmentation key 的基數：在 lab 或小樣本上算 `count(distinct hash(seg_key))` 與最大 hash 佔比；若 distinct hash 接近 distinct key 且佔比 < 1%，跨節點才有機會均勻。不要在線上大表直接跑全表 `count(distinct hash(...))`，用抽樣或先看 projection 定義。
- 把 `partition_columns_super` 這種「3 個容器 91.62% 列」的 projection 列為查詢優化優先項：確認查詢有帶 partition 條件、EXPLAIN 有 pruning，而不是先急著調 skew。

**需要變更（要窗口、要核准）**

- **換 segmentation key 或改 segmentation 表達式**：需要重建 projection，會牽涉資料量、重建時間與磁碟暫存空間（下一篇 resegmentation 會專門實測）。先在本機 lab 驗證新 key 的 hash 分佈，再排窗口。
- **處理天然熱鍵**：考慮預先聚合（live aggregate projection 或彙總表）、把熱鍵拆表、或改由應用層分片；這不是單純 DDL，需要資料模型討論。
- **把 K-Safe 從 0 提到 1**：需要足夠節點／容量與重新平衡，屬於可用性變更，與 skew 分開提變更單。
- **對正式叢集執行 `RESHARD_DATABASE` 或搬 shard**：會讓 `storage_containers` 的列數／bytes 欄位在一段時間內不準；變更前後都要記錄基準，並確認 Tuple Mover 已對齊再解讀。

**明確未在本機實測**

1. testdb 單節點無法重現「每節點列數／bytes 因 segmentation key 而傾斜」；`v_catalog.shards` 0 筆、lab 表只有一個節點一列 container（4.6 已貼實際輸出）。
2. eondb 為唯讀，未建表、未載入、未執行 `REBALANCE_SHARDS`、未改 K-Safe；所有 skew 造景只在 testdb lab 做。
3. 8 個 hash 點在 3 個 shard 的實際落點分配未量測；文中 3／3／2（37.5%／37.5%／25%）是由 8 個等量點做整數分配得到的算術結果，不是叢集配置輸出。
4. 本篇沒有量測 skew 對查詢時間的影響（沒有在 eondb 上跑 timed query），因此沒有「傾斜幾倍」的牆鐘數字；只報告容器、列數、bytes 的實查值與 hash 落點集中度。

---

## 八、參考資料

- Vertica 25.4 Documentation — STORAGE_CONTAINERS：<https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-monitor-schema/storage-containers/>
- Vertica 25.4 Documentation — SHARDS：<https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-catalog-schema/shards/>
- Vertica 25.4 Documentation — Hash segmentation clause：<https://docs.vertica.com/25.4.x/en/sql-reference/statements/create-statements/create-projection/hash-segmentation-clause/>
