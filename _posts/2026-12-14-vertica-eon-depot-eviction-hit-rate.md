---
layout: post
title: "EON 的 depot 深度解析：1,947 個檔案、978 次 eviction 背後在做什麼"
date: 2026-12-14 05:00:00 +0800
categories: vertica eon performance
tags: [vertica, eon, depot, eviction, pin-policy, maxdepotsizepercent, cache, 25.4]
description: "depot 是 EON 節點上的本機快取，它的大小與淘汰策略決定查詢要不要回頭讀 communal storage。本機 3 節點叢集（v25.4.0-0、K-Safe=0、4 shard）唯讀實測：每節點上限 527.48 GiB（60%）、實際只用了 3.74 GiB（0.709%），1,947 個 depot 檔案完整覆蓋 1,409 個 ROS container。978 次 eviction 的 reason 全部是 DROP OBJECT，64.96 GiB 累計被淘汰的檔案裡有 174 個從來沒被讀過——這個叢集的 eviction 不是容量壓力造成的。"
image: /assets/images/og/vertica-eon-depot-eviction-hit-rate-zh.png
faq:
  - q: "EON depot 的命中率到底該怎麼算？"
    a: "用每節點 HTTPS 服務的 /v1/metrics，拿 vertica_depot_lookup_hits_total ÷ vertica_depot_lookup_requests_total。本機實測 node0002 是 410/410、node0001 是 520/520，node0003 是 0/0（沒有查詢落在它上面），換算都是 100%。這個計數器是「節點啟動以來」，本機 12-12 22:25 重啟，所以要跟 fetch requests（0）一起看才有意義。用 v_monitor.depot_files 的 number_of_accesses 算會錯，因為它只記 depot 內檔案的累計讀取、重啟後從 0 起算。"
  - q: "depot 只用了 0.709%，為什麼還有 978 次 eviction？"
    a: "因為那些 eviction 不是被容量擠掉的。978 筆的 reason 全部是 DROP OBJECT，時間從 2026-11-09 07:31 到 12-12 22:25，累計淘汰 64.96 GiB（是目前 depot 11.22 GiB 的 5.4 倍）。單檔最大 14,876,718,208 bytes（13.86 GiB）發生在 11-09 15:51，三個節點同時各一筆，number_hits 都是 0——那是測試表被 drop 時把 depot 裡的檔案一起清掉，不是快取塞滿。"
  - q: "v_monitor.depot_files 的 number_of_accesses 可以當讀取次數嗎？"
    a: "可以，但它只算「這份 depot 檔案被讀幾次」，而且起算點是節點啟動。本機在 12-12 22:25 重填 depot 後 1,947 個檔案全部是 0；我跑完兩條查詢（count(*) 與 sum(sales_dollar_amount)）後，online_sales_fact_super 對應的 54 個檔案列合計從 0 變成 63，同時間每節點 lookup 計數器各 +21。要算跨節點、跨時間的命中率，用它會漏掉 fetch 與 communal 直接讀取。"
  - q: "depot 上限 527.48 GiB 是怎麼決定的，可以直接調到 80% 嗎？"
    a: "本機 storage_locations 對三個 DEPOT 路徑都顯示 max_size = 566,381,859,840 bytes（527.48 GiB）、disk_percent = 60%，也就是建立 storage location 時的預設值。全域上限是參數 MaxDepotSizePercent = 80（另有 UseDepotForReads = 1、UseDepotForWrites = 1、DepotOperationsForQuery = ALL）。要調整得用 Eon 的 meta-function ALTER_LOCATION_SIZE('depot','','75%')，但官方文件明講調小會增加 eviction 與回 communal 讀取的次數；本機全程唯讀，沒有實際調整。"
  - q: "depot_fetches 只有 30 筆，代表這個叢集從來沒有 miss 過嗎？"
    a: "不能這樣解讀。30 筆全部集中在 2026-11-09（建庫與初次載入那天），目的地是 node0002/0003、source_node 全部是 node0001，檔案 33 bytes 到 2,471,634 bytes，fetch_time_ms 只有 0~3 ms。之後 depot 完整覆蓋所有 container（1,409 個 oid 全中），所以 12-12 重啟後 fetch requests 一直是 0。沒有 miss 是因為資料量（11.99 GB）遠小於 depot 上限（527.48 GiB），不是因為快取策略特別聰明。"
---
<!--
AI Summary: 在本機 3 節點 EON 叢集（v25.4.0-0、K-Safe=0、4 shard）唯讀實測 depot：每節點上限 527.48 GiB（disk_percent 60%、MaxDepotSizePercent 80）、實際 3.74 GiB（0.709%）；1,947 個 depot 檔案（1,938 ROS_BUNDLE + 9 DFS）合計 11.22 GiB，覆蓋全部 1,409 個 ROS container，其中 partition_columns_super 一個投影就佔 73.9%；978 次 eviction 全部 reason = DROP OBJECT、累計 60.50 GiB、單檔最大 13.86 GiB、808 檔小於 1 MB、174 檔從未被讀；上傳 2,895 次 71.72 GiB、近 7 日只剩 153 檔 217 KiB；fetch 30 次全在 11-09。命中率用 /v1/metrics 的 lookup hits/requests（本機 410/410、520/520、0/0）算，10 億列的 count(*) 404 ms、真正掃 8.30 GiB 是 5.12 s。
AI Keywords: Vertica, EON, depot, eviction, DROP OBJECT, MaxDepotSizePercent, ALTER_LOCATION_SIZE, depot_files, depot_uploads, depot_fetches, 25.4
-->
<!--more-->

---

## 一、先講結論

EON 的 depot 是本機快取，這件事大家都知道；但「快取多大、什麼時候被清、命中率怎麼算」在實務上幾乎都算錯。本篇在本機 3 節點 EON 叢集上把六張監控表與 `/v1/metrics` 全部對過一次，結論有五個：

| 問題 | 本機實測答案（2026-12-14） |
|------|---------------------------|
| depot 有多大？ | 每節點上限 **527.48 GiB**（`disk_percent` 60%），實際用 **3.74 GiB／0.709%** |
| 裡面放什麼？ | **1,947 個檔案、11.22 GiB**，是 **1,409 個 ROS container** 的完整複本 |
| 會不會 miss？ | 不會。1,409 個 container 全部有 depot 檔案，重啟後 `fetch requests` 一直是 **0** |
| 978 次 eviction 是被容量擠掉的嗎？ | **不是**。reason 全部是 `DROP OBJECT`，累計 60.50 GiB |
| 命中率怎麼算？ | `lookup_hits_total ÷ lookup_requests_total`，本機 **410/410、520/520、0/0**，都是 100% |

最反直覺的一點是第三與第四列的組合：**depot 只用了容量的 0.709%，卻有 978 次 eviction、淘汰掉 60.50 GiB。** 兩個數字不矛盾——它們記的是不同的事：`current_usage_bytes` 是「現在還留著的」，`depot_evictions` 是「歷史上被移走的」。把後者加總當成「depot 不夠大」，就會去調 `ALTER_LOCATION_SIZE`，然後在一個完全沒有容量壓力的叢集上製造真正的容量壓力。

![EON depot 的三層：節點 ROS、depot 快取、communal S3，以及本機實測的檔案數、使用率與 eviction 理由]({{ '/assets/images/eon-depot-layers.svg' | relative_url }}){: loading="lazy" }

---

## 二、實測環境

| 項目 | 值 |
|------|-----|
| 資料庫 | `eondb`（EON），3 節點，K-Safe = 0 |
| 版本 | `Vertica Analytic Database v25.4.0-0` |
| shard | 4：`replica`、`segment0001`~`segment0003` |
| 節點 | `v_eondb_node0001`~`0003`，10.89.10.11~13，狀態全 `UP` |
| communal storage | `s3://verticadb/eondb`（`storage_locations.location_usage = DATA`） |
| depot 路徑 | `/data/depot/eondb/v_eondb_node000N_depot`，label `auto-data-depot` |
| 資料量 | 1,419 個 container 列（1,409 個相異 `storage_oid`）、`projection_storage` 434 個投影 |
| 節點重啟 | 2026-12-12 22:25:50 UTC（1,924 個檔案 `source = DEPOT FILL AT STARTUP`） |
| 實測時間 | 2026-12-14 05:00 起（Asia/Taipei）＝ 2026-12-13 21:0x UTC |

**全程唯讀。** 只跑 `SELECT`、`EXPLAIN`，加上每節點 8443 的 `/v1/metrics` 抓取。沒有 `CREATE`/`DROP`/`ALTER`、沒有 `ALTER_LOCATION_SIZE`、沒有改任何 config parameter、沒有碰 pin policy。

時間欄位一律 UTC（輸出帶 `+00`），換算台北時間 +8 小時。本篇所有 GiB 都是 1,073,741,824 bytes。

---

## 三、depot 在 EON 裡的位置

先確認它到底有幾個、在哪裡：

```
=> SELECT node_name, location_label, location_usage, max_size, disk_percent
   FROM storage_locations WHERE location_usage = 'DEPOT' ORDER BY node_name;
```

```
     node_name     |  location_label  | location_usage |   max_size    | disk_percent
-------------------+------------------+----------------+---------------+--------------
 v_eondb_node0001  | auto-data-depot  | DEPOT          | 566381859840  | 60%
 v_eondb_node0002  | auto-data-depot  | DEPOT          | 566381859840  | 60%
 v_eondb_node0003  | auto-data-depot  | DEPOT          | 566381859840  | 60%
```

三筆，每節點一個（官方文件：一個節點只能有一個 `DEPOT` location），`max_size` 都是 566,381,859,840 bytes = **527.48 GiB**。

三個容易搞混的「大小」要分開：

| 名稱 | 從哪來 | 本機值 | 意義 |
|------|--------|--------|------|
| `storage_locations.max_size` | 建立 location 時的 `LIMIT`，預設 60% | 527.48 GiB | 這個 depot **實際可佔用**的上限 |
| `MaxDepotSizePercent` | 叢集參數，預設 80 | 80 | 任何 depot 都**不得超過**的上限（所以 60% 的 location 不會被擋） |
| `v_monitor.disk_storage` | 檔案系統層級 | used 696,837 MB／free 203,402 MB／22% | **不是** depot 用量，三節點回同一組值 |

`disk_storage` 那列最容易誤用：本機三個節點、`CATALOG` 與 `DATA,TEMP`、`DEPOT` 總共 9 條路徑全部回同一組 used/free。它是掛載點的事實，不是 depot 的事實。真的要 depot 用量就看 `v_monitor.depot_sizes`。

還有一個參數名要更正。網路上常寫「調 `DiskSizePercent`」，在 25.4 直接查會失敗：

```
=> SELECT get_config_parameter('DiskSizePercent');
ERROR 5202:  Unknown configuration parameter
```

25.4 的 depot 相關參數只有這些（`configuration_parameters` 實查）：

```
        parameter_name         | current_value | default_value
-------------------------------+---------------+---------------
 BackgroundDepotWarming        | 1             | 1
 DepotOperationsForQuery       | ALL           | ALL
 EnableDepotWarmingFromPeers   | 0             | 0
 MaxDepotSizePercent           | 80            | 80
 PreFetchPinnedObjectsToDepotAtStartup | 0     | 0
 UseDepotForReads              | 1             | 1
 UseDepotForWrites             | 1             | 1
```

`DepotOperationsForQuery = ALL` 的意思是「讀與寫都可以走 depot」，`BackgroundDepotWarming = 1` 讓節點重啟後在背景把常用資料抓回來（但 `EnableDepotWarmingFromPeers = 0`，不向鄰居借）。本機 1,924 個檔案是 `DEPOT FILL AT STARTUP`，就是這個機制的結果。

---

## 四、實測一：三個節點各自用了多少

```
=> SELECT node_name, location_label, max_size_bytes, current_usage_bytes,
          round(current_usage_bytes * 100.0 / max_size_bytes, 3) AS pct
   FROM v_monitor.depot_sizes ORDER BY node_name;
```

```
     node_name     |  location_label  | max_size_bytes | current_usage_bytes |  pct
-------------------+------------------+----------------+---------------------+-------
 v_eondb_node0001  | auto-data-depot  |   566381859840 |          4017431556 | 0.709
 v_eondb_node0002  | auto-data-depot  |   566381859840 |          4015340911 | 0.709
 v_eondb_node0003  | auto-data-depot  |   566381859840 |          4015060015 | 0.709
```

三節點分別 4,017,431,556／4,015,340,911／4,015,060,015 bytes，換算都是 **3.74 GiB**，相差不到 2.4 MB（0.06%）。這個「幾乎一樣」不是巧合：`replica` shard 在三個節點各有一份，加上 segmentation 後每個節點剛好負責 1/3 的資料，所以 depot 自然對稱。反過來說，**如果三個節點差很多，就是 segmentation 不均或某個 shard 的訂閱跑掉了**，這是 `depot_sizes` 最實用的用法。

`/v1/metrics` 的講法一致：

```
vertica_depot_size_bytes{node_name="v_eondb_node0001",...} 4017431556
vertica_depot_max_size_bytes{node_name="v_eondb_node0001",...} 566381859840
vertica_depot_usage_percent{node_name="v_eondb_node0001",...} 0.7093150118075646
```

（`node0002` 是 0.7089458889333626、`node0003` 是 0.7088962941246448——小數點後六位的差異來自 used bytes 的尾數，不是不同的上限。）

**這個叢集的 depot 有 99.3% 是空的。** 527.48 GiB 的上限對 11.99 GiB 的資料量而言，是 44 倍餘裕。後面所有「eviction 很多」的現象，都必須放在這個前提下讀。

---

## 五、實測二：1,947 個檔案是什麼

`v_monitor.depot_files` 是 depot 的逐檔帳本。先看結構：

```
=> SELECT storage_type, is_pinned, is_anti_pinned, count(*) AS files,
          sum(file_size_bytes) AS bytes, sum(number_of_accesses) AS accesses
   FROM v_monitor.depot_files GROUP BY 1,2,3 ORDER BY 4 DESC;
```

```
 storage_type | is_pinned | is_anti_pinned | files |    bytes    | accesses
--------------+-----------+----------------+-------+-------------+----------
 ROS_BUNDLE   | False     | False          |  1938 | 12047831828 |        0
 DFS          | False     | False          |     9 |         654 |        0
```

1,947 個檔案、合計 **12,048,431,828 bytes（11.22 GiB）**，分佈是 636／650／661（每節點）。拆開看：

```
=> SELECT node_name, count(*) AS files, sum(file_size_bytes) AS bytes
   FROM v_monitor.depot_files GROUP BY 1 ORDER BY 1;
```

```
     node_name     | files |   bytes
-------------------+-------+------------
 v_eondb_node0001  |   636 | 4017431556
 v_eondb_node0002  |   650 | 4015340911
 v_eondb_node0003  |   661 | 4015060015
```

檔案數不一樣（636 vs 661）但 bytes 幾乎一樣，原因是 ROS bundle 的切法：小 container 會被併進同一個 bundle，大 container 自己一個。檔案大小的分佈非常偏斜：

| 檔案大小區間 | 檔案數 | 備註 |
|--------------|--------|------|
| < 17.6 MB | 1,902 | 佔 97.7% 的檔案，但只佔約 1/3 的 bytes |
| 22.5–36.8 MB | 12 | |
| 43.1–43.3 MB | 3 | |
| 75.6–78.2 MB | 3 | |
| 110–565 MB | 27 | 最大單檔 565,309,281 bytes（539 MiB） |

**1,947 個檔案不是 1,947 個 container。** 用 `storage_oid` 去重：

```
=> SELECT count(*) AS rows_, count(DISTINCT storage_oid) AS oids FROM v_monitor.depot_files;
```

```
 rows_ | oids
-------+------
  1947 | 1410
```

1,410 個相異 `storage_oid`，其中 **1,409 個在 `storage_containers` 裡找得到**（左接查詢的 unmatched 只有 9 筆，全部是那 9 個 654 bytes 的 DFS 檔）。`storage_containers` 本身是 1,419 列 / 1,409 個相異 oid（有 5 個 oid 重複出現，`replica` shard 的關係）。

換句話說：**目前叢集裡的每一個 ROS container，在 depot 裡都有一份。** 這就是後面「不會 miss」的結構性原因，不是運氣。

誰在佔空間：

```
=> SELECT c.projection_name, c.schema_name, count(*) AS files,
          sum(f.file_size_bytes) AS depot_bytes
   FROM v_monitor.depot_files f
   JOIN v_monitor.storage_containers c
     ON f.storage_oid = c.storage_oid AND f.node_name = c.node_name
   GROUP BY 1,2 ORDER BY 4 DESC LIMIT 5;
```

```
      projection_name       | schema_name | files | depot_bytes
----------------------------+-------------+-------+-------------
 partition_columns_super    | mtk         |    36 |  8906442218
 vsmart_test_super          | public      |    12 |   382764868
 GCIS_Companyinfo_CmpB_super| ADA         |    18 |   342564203
 projection_usage_super     | mtk         |    36 |   252059286
 judicial_202604_super      | public      |     6 |   233427019
```

`mtk.partition_columns` 一張表就佔 **8.30 GiB、73.9%** 的 depot（10 億列，3 個 ROS）。這意味著「depot 夠不夠」這個問題在真實環境裡通常不是均勻分佈的：一張大表就能吃掉整台機器的快取，其餘幾百張小表擠在剩下的 26% 裡。

`is_pinned` 全部是 `False`，`v_monitor.depot_pin_policies` 回 0 列——這個叢集沒有用 pin／anti-pin 策略，完全靠 LRU 與容量。

---

## 六、實測三：978 次 eviction 的真相

先看總量與理由：

```
=> SELECT reason, count(*) AS n, sum(file_size_bytes) AS bytes, sum(number_hits) AS hits
   FROM v_monitor.depot_evictions GROUP BY 1 ORDER BY 2 DESC;
```

```
    reason    |  n  |    bytes    | hits
--------------+-----+-------------+------
 DROP OBJECT  | 978 | 64963631143 |  804
```

**只有一種理由：`DROP OBJECT`。** 978 次、合計 64,963,631,143 bytes（**60.50 GiB**），是目前 depot（11.22 GiB）的 **5.4 倍**。如果只看 bytes 加總，很容易得到「depot 一直在爆」的結論；實際上每一次都是某個物件被 drop 時，順手把它的快取檔案清掉。

時間與節點分佈：

```
=> SELECT node_name, count(*) AS n, sum(file_size_bytes) AS bytes
   FROM v_monitor.depot_evictions GROUP BY 1 ORDER BY 1;
```

```
     node_name     |  n  |   bytes
-------------------+-----+------------
 v_eondb_node0001  | 329 | 21463164679
 v_eondb_node0002  | 344 | 21812217543
 v_eondb_node0003  | 305 | 21688248921
```

```
=> SELECT count(*) AS days, round(avg(n),1) AS avg_per_day, min(n) AS min_per_day, max(n) AS max_per_day
   FROM (SELECT start_time::date d, count(*) n FROM v_monitor.depot_evictions GROUP BY 1) x;
```

```
 days | avg_per_day | min_per_day | max_per_day
------+-------------+-------------+-------------
   17 |        57.5 |          32 |         226
```

17 個有紀錄的日子、每天至少 32 次，而且次數幾乎都是 32 的整數倍：**9 天剛好 32 次、4 天 64 次**，其餘 4 天是 41／74／93／226。這種形狀不像容量壓力（容量壓力會集中在某幾天爆量），而像**排程性的測試：每天建表、載入、drop**。最忙的 11-09 有 226 次，那天正是建庫與初次大量載入。

大小與命中：

| 指標 | 實測值 |
|------|--------|
| 最小被淘汰檔案 | 34 bytes |
| 最大被淘汰檔案 | 14,876,718,208 bytes（13.86 GiB） |
| 平均 | 66,424,981 bytes（63 MiB） |
| 小於 1 MB 的 | 808 筆（82.6%） |
| 從未被讀過（`number_hits = 0`） | 174 筆 |
| 被讀過至少一次 | 804 筆，且 `max(number_hits) = 1` |

兩個細節值得記下來：

1. **13.86 GiB 那個檔案。** 11-09 14:53 三個節點各上傳一個 14.8 GB 級的 container，15:51 三個節點同時 evict，`number_hits = 0`。這是一個「載入 → 上傳 communal → 還沒人查就被 drop」的完整生命週期，也說明**上傳與 eviction 是成對發生的**，不是 depot 自己膨脹。
2. **`number_hits` 最大只有 1。** 804 個「被讀過」的檔案每個都只被讀一次。這張表的 `number_hits` 與 `depot_files.number_of_accesses` 是兩套不同的計數（一個在檔案被移走時定格，一個是現在的累計），不要互相對帳。

還有一個欄位要會看：`source_node` 不存在於這張表，但 `session_id`、`user_name`、`statement_id` 有。本機 978 筆的 `user_name` 只有 `dbadmin`（733 筆）與 `NULL`（245 筆）兩種、`statement_id` 只有 `-1`（490 筆）與 `1`（488 筆），沒有任何一般使用者連線的痕跡，再一次指向「程式化的 DDL／載入流程」，而不是查詢把快取擠掉。

---

## 七、實測四：上傳與取檔的比例

depot 的兩個方向要分開看。**上傳**（depot → communal，寫入路徑）：

```
=> SELECT status, count(*) AS n, sum(file_size_bytes) AS bytes
   FROM v_monitor.depot_uploads GROUP BY 1;
```

```
   status   |  n  |    bytes
------------+-----+-------------
 COMPLETED  | 2895 | 77005888501
```

2,895 次、全部成功、合計 **71.72 GiB**。分到三節點是 965／979／951，非常平均。但**近 7 日只剩 153 次、222,681 bytes（217 KiB）**：

```
=> SELECT submit_time::date AS d, count(*) AS n, sum(file_size_bytes) AS bytes
   FROM v_monitor.depot_uploads WHERE submit_time > now() - interval '7 days'
   GROUP BY 1 ORDER BY 1;
```

```
     d      | n  | bytes
------------+----+-------
 2026-12-06 |  2 |  2623
 2026-12-07 | 20 | 31393
 2026-12-08 | 22 | 34021
 2026-12-09 | 22 | 28795
 2026-12-10 | 19 | 24886
 2026-12-11 | 22 | 28807
 2026-12-12 | 27 | 47236
 2026-12-13 | 19 | 24920
```

每天 19~27 個小檔案、20~47 KB。這是穩態：叢集沒有大量寫入，depot 也沒有在洗資料。**71.72 GiB 的累計上傳幾乎全部來自 11-09 那幾天**，把它當「每月上傳量」去估 S3 流量會高估十倍以上。

**取檔**（communal/peer → depot，讀取路徑）只有 30 筆：

```
=> SELECT node_name, source_node, count(*) AS n, min(fetch_time_ms) AS min_ms,
          max(fetch_time_ms) AS max_ms, min(file_size_bytes) AS min_b, max(file_size_bytes) AS max_b
   FROM v_monitor.depot_fetches GROUP BY 1,2 ORDER BY 1;
```

```
     node_name     |    source_node    | n  | min_ms | max_ms | min_b |  max_b
-------------------+-------------------+----+--------+--------+-------+---------
 v_eondb_node0002  | v_eondb_node0001  | 15 |      0 |      3 |    33 | 2471634
 v_eondb_node0003  | v_eondb_node0001  | 15 |      0 |      3 |    33 | 2471634
```

全部發生在 2026-11-09（07:31、10:53、13:48 三批），`is_successful` 30/30 為真，`source_node` 全是 `node0001`——**是向鄰居節點拿，不是回 S3**。之後就再也沒有新的 fetch，包含我這次跑的 10 億列掃描。

`depot_fetches` 的 `submission_time`、`wait_time_ms`、`response_time_ms` 在本機 30 筆全是 NULL，只有 `fetch_time_ms` 有值（0~3 ms）。所以這張表能回答「有沒有 miss、從哪裡補」，不能回答「miss 讓我多等了幾秒」。

---

## 八、實測五：命中率怎麼算才有意義

這是本篇最重要的一節，因為「命中率」在本機可以用三種算法算出三個不同的答案。

### 算法 A：`number_of_accesses`（會誤導）

```
=> SELECT count(*) AS files, sum(number_of_accesses) AS accesses
   FROM v_monitor.depot_files;
```

```
 files | accesses
-------+----------
  1947 |        0
```

1,947 個檔案全部 0 次存取。如果就此下結論「depot 完全沒被用到」，會是錯的——因為節點 12-12 22:25 才重啟並重填 depot，這之前沒有任何查詢讀過資料。我接著跑兩條查詢：

```
=> SELECT count(*) FROM online_sales.online_sales_fact;             -- 5,000,000 列，12 ms
=> SELECT sum(sales_dollar_amount) FROM online_sales.online_sales_fact;  -- 75 ms
```

再查同一段：

```
=> SELECT count(*) AS files, sum(f.number_of_accesses) AS accesses
   FROM v_monitor.depot_files f
   JOIN v_monitor.storage_containers c
     ON f.storage_oid = c.storage_oid AND f.node_name = c.node_name
   WHERE c.projection_name = 'online_sales_fact_super';
```

```
 files | accesses
-------+----------
    54 |       63
```

54 個檔案列、存取次數從 0 變成 **63**。所以這個欄位是活的，但它的語意是「**自節點啟動以來，這份 depot 檔案被讀幾次**」，不是命中率，也不能跨重啟比較。

### 算法 B：`depot_fetches`（只能算 miss 次數）

30 筆、全部在 11-09。重啟後是 0。這能證明「沒有 miss」，但算不出分母（總共讀了幾次），所以算不出比率。

### 算法 C：`/v1/metrics`（唯一能算比率的）

每節點 8443 的 HTTPS 服務有兩條 counter：

```
$ curl -sk -u dbadmin:*** https://10.89.10.12:8443/v1/metrics | grep lookup
vertica_depot_lookup_hits_total{node_name="v_eondb_node0002",...} 410
vertica_depot_lookup_requests_total{node_name="v_eondb_node0002",...} 410
```

三節點的實測：

| 節點 | lookup hits | lookup requests | 比率 |
|------|-------------|-----------------|------|
| node0001 | 520 | 520 | 100% |
| node0002 | 410 | 410 | 100% |
| node0003 | 0 | 0 | 無查詢 |

再跑一次上面那兩條查詢，三節點的 hits 與 requests **各 +21**（node0001 520→541、node0002 410→431、node0003 0→21），`fetches_requests_total` 仍然是 0。也就是說：**每次查詢在每個節點上產生 21 次 lookup，全部命中。**

這裡有一個必須講清楚的限制：這些 counter 是**節點啟動以來**的累計值（本機 12-12 22:25 起），節點一重啟就歸零；`v_monitor.depot_evictions` 之類的表則保留了更長的歷史（本機可回溯到 11-09）。把兩邊的數字放在同一張投影片上比較，就會得到「eviction 978 次、命中率 100%」這種看似矛盾的組合——其實只是**觀測窗口不同**。

要放進 dashboard 的話，正確寫法是對 counter 取 `increase()` 或 `rate()`，而且分母要用 `lookup_requests_total`，不是檔案數：

```promql
sum by (node_name) (rate(vertica_depot_lookup_hits_total[5m]))
  /
sum by (node_name) (rate(vertica_depot_lookup_requests_total[5m]))
```

分母為 0 時（沒有查詢落在那個節點）會得到 NaN 而不是 0——本機 node0003 就是這個情況，圖上應該顯示 No data，不是 0%。

---

## 九、成本分析：命中的時候有多快

三個層次的讀取成本，本機實測：

| 動作 | 資料量 | 耗時 |
|------|--------|------|
| `count(*)` 500 萬列 | 171 MB / 1 個 container 級 | 12 ms |
| `sum(sales_dollar_amount)` 500 萬列 | 同上 | 75 ms |
| `count(*)` 10.08 億列 | 8.30 GiB / 3 個 ROS | 404 ms |
| `count(*) + sum(char_length(column_name))` 10.08 億列 | 真的掃 8.30 GiB | 5,120~5,174 ms |

`count(*)` 與真掃的差距不是快取，是計畫形狀：

```
=> EXPLAIN SELECT count(*) FROM mtk.partition_columns;
 +---> STORAGE ACCESS for partition_columns [Cost: 1, Rows: 1B (1 RLE) (ROW COUNT ONLY)]
 | |      Projection: default_namespace.mtk.partition_columns_super
 | |      Execute on: All Nodes
```

沒有 `Materialize`——`count(*)` 只讀 ROS 的列數中繼資料。加上 `sum(char_length(column_name))` 後計畫變成：

```
 +---> STORAGE ACCESS for partition_columns [Cost: 2M, Rows: 1B (ROW COUNT ONLY)]
 | |      Projection: default_namespace.mtk.partition_columns_super
 | |      Materialize: partition_columns.column_name
```

多一行 `Materialize`，時間從 404 ms 變 5.17 秒。**5.17 秒掃 8.30 GiB，三節點合計約 1.6 GiB/s**（換算值，不是量到的頻寬）。而這 5.17 秒裡 `depot_fetches` 一筆都沒增加——全部由本機 depot 服務。

第二次跑同一條查詢是 5,120 ms，幾乎沒有變快，因為第一次就已經全部命中，沒有「第二次才變快」的暖機空間。這點跟直覺相反：**在 depot 完整覆蓋的叢集上，重複查詢的加速來自 projection 與 encoding，不是來自快取暖機。**

寫入端的成本要看放大倍率：

| 指標 | 值 |
|------|-----|
| 目前 depot 內資料 | 11.22 GiB |
| 累計上傳 communal | 71.72 GiB（6.4 倍） |
| 累計被 eviction 移走 | 60.50 GiB（5.4 倍） |
| 目前 ROS container | 11.16 GiB |

一次 LOAD 會產生三份成本：depot 內的檔案、上傳 communal 的 bytes、以及 drop 時的 eviction 紀錄。容量規劃要看 `storage_containers`（現存），流量規劃才看 `depot_uploads`（歷史）。用 71.72 GiB 去估「現在 depot 有多大」會高估 6 倍。

---

## 十、常見錯誤與反模式

**1. 用 `depot_evictions` 的 bytes 加總判斷 depot 不夠大**

本機加總 60.50 GiB，是現存 depot 的 5.4 倍。但 978 筆的 reason 全部是 `DROP OBJECT`、`number_hits` 最大 1、每天次數是 32 或 64 的整倍數節奏。這是 DDL 的副作用，不是容量壓力。真正的容量訊號是 `current_usage_bytes / max_size_bytes` 接近 1，本機是 **0.709%**。

**2. 用 `number_of_accesses` 算命中率**

1,947 個檔案全部 0，但那只代表「重啟後還沒有人讀」。實際跑兩條查詢就會變成 63。這個欄位不能跨重啟、不能當分母。

**3. 拿 `v_monitor.disk_storage` 當 depot 用量**

本機 9 條路徑（CATALOG、DATA,TEMP、DEPOT × 3 節點）全部回同一組 used/free（696,837 / 203,402 MB）。它是檔案系統層級，`storage_usage = 'DEPOT'` 那列不會告訴你 depot 佔了多少。

**4. 查 `DiskSizePercent` 這個參數**

```
ERROR 5202:  Unknown configuration parameter
```

25.4 沒有這個參數。上限由 `storage_locations.max_size`（建立時的 `LIMIT`，預設 60%）與 `MaxDepotSizePercent`（80）兩層決定。

**5. 以為「有 eviction 就代表 pin policy 沒設好」**

本機 `depot_pin_policies` 是 0 列、`is_pinned` 全 False，而 eviction 全部來自 DROP OBJECT。pin policy 影響的是「容量不足時先淘汰誰」，不是「物件被 drop 時要不要清檔案」。把這兩件事混在一起，會去設 pin policy 而完全沒有效果。

**6. 用 `v_catalog.columns` 查 `v_monitor` 檢視的欄位**

本機對 `v_monitor.depot_files`、`depot_sizes` 這類檢視查 `v_catalog.columns` 回 **0 列**（找不到欄位定義）。要確認欄位就 `SELECT * ... LIMIT 1` 看標頭，或直接猜錯一次讓錯誤訊息告訴你。

---

## 十一、風險與建議

**現在就能做（唯讀、低風險）**

- 每天記一筆 `depot_sizes` 的 `current_usage_bytes / max_size_bytes`。三節點差異 >5% 就是 segmentation 或 shard 訂閱有問題，這比看總量有用。
- 用 `/v1/metrics` 的 `lookup_hits_total / lookup_requests_total` 算命中率，並標註「節點啟動以來」。分母為 0 的節點要顯示 No data。
- 分開監控 `depot_uploads`（寫入流量）與 `depot_evictions.reason`（淘汰原因）。`reason` 出現 `DROP OBJECT` 以外的值時才是容量問題。
- 定期對帳「depot 檔案覆蓋率」：`count(distinct storage_oid)` 在 `depot_files` 與 `storage_containers` 應該一致。本機 1,410 vs 1,409（差的那 1 個是 DFS 檔），這種級別的差異是正常的。

**需要變更（要窗口、要核准）**

- 調 depot 大小：`SELECT ALTER_LOCATION_SIZE('depot','','75%')`。本機目前 60%，往上調會擠壓同一檔案系統的 `DATA,TEMP`；官方文件也提醒調小會增加 eviction 與回 communal 的讀取。
- 設 pin policy：`SET_DEPOT_PIN_POLICY_TABLE/PROJECTION/PARTITION`。本機 `depot_pin_policies` 0 列，代表從來沒用過；要驗證效果需要製造容量壓力，不在唯讀範圍。
- 關掉 `BackgroundDepotWarming` 或 `UseDepotForReads`：影響全叢集讀取行為，屬於變更事件。

**明確未實測的部分**

1. **depot miss 的延遲代價。** 本機 1,409 個 container 全部在 depot 內，沒有辦法在不寫入資料的前提下製造 miss；`depot_fetches` 的 30 筆又是 11-09 的鄰居節點取檔（0~3 ms），不能代表從 S3 取檔的成本。這篇不給「miss 會慢幾秒」的數字。
2. **`ALTER_LOCATION_SIZE` 與 pin policy 的實際效果。** 全程唯讀，沒有調整任何設定，所有關於調整後果的描述都來自官方文件（25.4）。
3. **`eviction` 由容量觸發的樣子。** 本機 978 筆全是 `DROP OBJECT`，沒有樣本可以對照「容量不足時 reason 長什麼樣」。

---

## 十二、參考資料

- Vertica 25.4 Documentation — Managing depot caching（pin／anti-pin policy、`MaxDepotSizePercent`）：<https://docs.vertica.com/25.4.x/en/eon/depot-management/managing-depot-caching/>
- Vertica 25.4 Documentation — `ALTER_LOCATION_SIZE`（depot 上限 80%、百分比寫法）：<https://docs.vertica.com/25.4.x/en/sql-reference/functions/management-functions/eon-functions/alter-location-size/>
- Vertica 25.4 Documentation — `DEPOT_SIZES`：<https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-monitor-schema/depot-sizes/>
- Vertica 25.4 Documentation — `DEPOT_FILES`：<https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-monitor-schema/depot-files/>
- Vertica 25.4 Documentation — `DEPOT_EVICTIONS`：<https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-monitor-schema/depot-evictions/>
- Vertica 25.4 Documentation — `DEPOT_UPLOADS`：<https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-monitor-schema/depot-uploads/>
- Vertica 25.4 Documentation — `DEPOT_PIN_POLICIES`：<https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-monitor-schema/depot-pin-policies/>
