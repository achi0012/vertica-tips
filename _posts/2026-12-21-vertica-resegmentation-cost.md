---
layout: post
title: "Vertica Resegmentation 實戰：改 segmentation 要付多少代價"
date: 2026-12-21 05:00:00 +0800
categories: vertica performance
tags: [vertica, resegmentation, segmentation, projection, rebuild, cost]
description: "25.4 沒有 in-place 改 segmentation 的語法：ALTER PROJECTION ... SEGMENTED BY 直接回 ERROR 4856，只能重建。本機 lab 實測 500,000 列走「新 projection + REFRESH」共 594.7 ms、走「新表 + INSERT SELECT」共 367.3 ms；2,000,000 列分別是 1,982.0 ms 與 2,111.8 ms，新投影比舊的大 21.8%～24.6%。兩個必踩的尾巴：沒跑 ANALYZE_STATISTICS，優化器照樣選舊投影（Cost 2K／Rows 500K）；舊投影要先 MAKE_AHM_NOW() 才刪得掉（ERROR 4470，AHM 2736018→2736086）。"
image: /assets/images/og/vertica-resegmentation-cost-zh.png
faq:
  - q: "Vertica 可以用 ALTER PROJECTION 直接改 segmentation 嗎？"
    a: "不行。25.4 的 ALTER PROJECTION 只有 RENAME TO、ON PARTITION RANGE 與 ENABLE／DISABLE 三種動作；下 ALTER PROJECTION article_lab_reseg.events_super SEGMENTED BY hash(id) ALL NODES 會回 ERROR 4856: Syntax error at or near \"SEGMENTED\" at character 49。要改 segmentation 只能建新 projection 再交換，或建新表再改名。"
  - q: "重建 200 萬列的 projection 要多久？"
    a: "本機單節點走 REFRESH 是 1,975.7 ms（方法標記 scratch）；100,000 列 167.9 ms、500,000 列 588.2 ms，換算約 0.6～1.01 百萬列/秒，大致線性。重建期間新舊並存：舊投影 26,311,734 bytes、新投影 32,772,543 bytes（+24.6%）。"
  - q: "重建完為什麼優化器還在用舊投影？"
    a: "因為統計是空的。兩邊 has_statistics 都是 f 時，EXPLAIN 對 ts 範圍查詢選舊的 events_super，Cost 2K、Rows 500K（ROW COUNT ONLY）；跑 ANALYZE_STATISTICS 後兩邊 has_statistics=t，同一條查詢改選新的 events_p2，Cost 263、Rows 5K。新表路徑更嚴重，EXPLAIN 直接標示 (NO STATISTICS)。"
  - q: "舊投影為什麼 DROP 不掉？"
    a: "回 ERROR 4470: Projection cannot be dropped because history after AHM would be lost，DETAIL 顯示 Current AHM epoch = 2736018，HINT 要你呼叫 make_ahm_now()。實測 SELECT MAKE_AHM_NOW() 花 17.8 ms 把 AHM 推到 2736086，之後 DROP PROJECTION 34.1 ms 成功。代價是該時間點以前的 AT EPOCH／AT TIME 歷史查詢會失效。"
  - q: "重建期間查詢和寫入會卡住嗎？"
    a: "不會。2,000,000 列的 REFRESH 實際 2,671.3 ms，期間另一條連線跑 23 次 count(*)：中位數 15.9 ms、最大 261.1 ms；另一輪 1,485.8 ms 的重建期間 18 次單列 INSERT＋COMMIT 全數成功，中位數 15.5 ms、最大 23.4 ms，結束後 4 個投影 is_up_to_date 都是 t。"
---
<!--
AI Summary: 以 2026-12-21 testdb（v25.4.0-0、單節點）的 article_lab_reseg 實測 Vertica 改 segmentation 的真實成本：ALTER PROJECTION ... SEGMENTED BY 不存在（ERROR 4856），只能重建。500,000 列：新 projection + REFRESH 594.7 ms、新表 + INSERT SELECT 367.3 ms；2,000,000 列：1,982.0 ms 對 2,111.8 ms；容量由 6,569,815 增為 8,001,995 bytes（+21.8%）與 26,311,734 增為 32,772,543 bytes（+24.6%）。沒收統計優化器仍選舊投影（Cost 2K/Rows 500K → 263/5K）；DROP 舊投影需 MAKE_AHM_NOW()（AHM 2736018→2736086，ERROR 4470）；重建期間 23 次查詢中位數 15.9 ms、18 次寫入中位數 15.5 ms。單節點無法量跨節點搬移，標為未實測。
AI Keywords: Vertica, resegmentation, segmentation, projection, REFRESH, ANALYZE_STATISTICS, MAKE_AHM_NOW, ALTER PROJECTION, ERROR 4856, ERROR 4470, ERROR 3128, rebuild cost, testdb, 25.4
-->
<!--more-->

---

## 一、先講結論

「把這張表的 segmentation 從 A 改成 B」在 Vertica 25.4 不是一句 `ALTER`，而是一次**完整重建**：建新 projection（或新表）、把 100% 的列重寫一遍、補統計、改名交換，最後才處理舊的那一份。每一步都有代價，也有各自的地雷。

本篇在 testdb（v25.4.0-0，單節點）自建 `article_lab_reseg`，用 100,000／500,000／2,000,000 三種列數，把兩條路徑從頭走到尾。重點結論（實測日期 2026-12-21，Asia/Taipei）：

| 問題 | 本機實測答案 |
|------|--------------|
| 能用 `ALTER PROJECTION` 改 segmentation 嗎？ | **不能**。`ERROR 4856: Syntax error at or near "SEGMENTED" at character 49` |
| 路徑 A（新 projection + `REFRESH`）500,000 列 | `CREATE PROJECTION` 6.5 ms ＋ `REFRESH` 588.2 ms ＝ 594.7 ms |
| 路徑 B（新表 + `INSERT SELECT`）500,000 列 | 6.4 ＋ 33.1 ＋ 326.6 ＋ 1.2 ms ＝ 367.3 ms |
| 2,000,000 列 | A：1,982.0 ms；B：2,111.8 ms |
| 重建期間多佔多少空間 | 500k：6,569,815 → 8,001,995 bytes（**+21.8%**）；2M：26,311,734 → 32,772,543 bytes（**+24.6%**） |
| 新 projection 建好就會被用嗎？ | **不會**。`is_up_to_date=f`、`used_bytes=0`，要先 `REFRESH`；沒收統計時優化器仍選舊投影 |
| 收完統計差多少？ | 同一條 `ts` 範圍查詢：Cost 2K／Rows 500K → **Cost 263／Rows 5K**，投影由 `events_super` 換成 `events_p2` |
| 舊投影怎麼刪？ | 先 `MAKE_AHM_NOW()`（AHM 2736018 → 2736086，17.8 ms），否則 `ERROR 4470` |
| 重建期間能讀能寫嗎？ | 能。2,671.3 ms 的重建期間 23 次查詢中位數 15.9 ms；另一輪 18 次寫入中位數 15.5 ms |

一句話：**segmentation 是 projection 的屬性，不是表的屬性；改它，等於把資料重寫一次，而且尾巴比你想的長。**

![改 segmentation 的兩條重建路徑：路徑 A 新 projection + REFRESH 共 594.7 ms，路徑 B 新表 + INSERT SELECT 共 367.3 ms（500,000 列實測）]({{ '/assets/images/reseg-two-paths.svg' | relative_url }}){: loading="lazy" }

---

## 二、實測環境

| 項目 | 值 |
|------|-----|
| 資料庫 | `testdb`，Vertica Analytic Database **v25.4.0-0**，Community Edition |
| 節點 | 單節點 `v_testdb_node0001`（`node_state = UP`、`is_primary = t`） |
| Shard | `v_catalog.shards` 實查 **0 筆**（單節點沒有 shard 概念） |
| 儲存 | `v_monitor.disk_storage`（`DATA,TEMP`）起點：used 700,620 MB／free 199,619 MB |
| Lab schema | `article_lab_reseg`（自建；3 張表、最多 9 個 projection、合計 163,572,933 bytes；結束前 `DROP SCHEMA article_lab_reseg CASCADE`） |
| 測試資料 | `events`（500,000 列）、`events_s`（100,000 列）、`events_big`（2,000,000 列），欄位相同：`id, user_id, event_type, amount, payload varchar(120), ts` |

先把單節點的**能力邊界**講清楚：兩個投影的 `segment_range` 都是 `implicit range: v_testdb_node0001[100.0%]`、`verified_fault_tolerance = 0`。也就是說，這裡的 `SEGMENTED BY hash(user_id) ALL NODES` 只改了 catalog 裡的「定義」，所有列照樣落在同一個節點、同一個 segment。**跨節點的資料搬移量、網路成本、buddy projection 重建，本篇沒有實測**，後面會逐段標明。

---

## 三、核心原理：segmentation 綁在 projection 上

### 3.1 寫在哪裡、誰能改

segmentation 寫在 `CREATE PROJECTION` 的 `SEGMENTED BY` 子句（官方文件：hash 分段是大型投影的預設做法）。建表時沒指定，Vertica 就用所有欄位 hash：

```
=> SELECT projection_name, segment_expression FROM v_catalog.projections
   WHERE projection_schema = 'article_lab_reseg';
 projection_name |                                segment_expression
-----------------+-----------------------------------------------------------------------------------------------
 events_super    | hash(events.id, events.user_id, events.event_type, events.amount, events.ts, events.payload)
```

而 `ALTER PROJECTION` 在 25.4 只有三種動作：`RENAME TO new-name`、`ON PARTITION RANGE BETWEEN ...`、`ENABLE | DISABLE`。沒有 segmentation 的分支。實測直接撞牆：

```
=> ALTER PROJECTION article_lab_reseg.events_super SEGMENTED BY hash(id) ALL NODES;
ERROR 4856:  Syntax error at or near "SEGMENTED" at character 49
LINE 1: ALTER PROJECTION article_lab_reseg.events_super SEGMENTED BY...
                                                        ^
```

所以「resegmentation」在 25.4 的落地方式只有兩種，官方文件在 *Rebuilding tables* 一章描述的也是第二種。

### 3.2 兩條路徑

| | 路徑 A：重建 projection | 路徑 B：重建整張表 |
|---|---|---|
| 做法 | `CREATE PROJECTION`（新分段）→ `REFRESH` → 改名交換 → `DROP PROJECTION` 舊的 | `CREATE TABLE` 新表 → `CREATE PROJECTION` → `INSERT SELECT` → `ALTER TABLE ... RENAME` → `DROP TABLE ... CASCADE` |
| 表的 OID／GRANT／外鍵／檢視相依 | **不變**（還是同一張表） | **全部要重接**（換成新表的 OID） |
| 統計 | 跟著 projection 走，但新 projection 一開始沒有 | 新表完全沒有，EXPLAIN 會標 `(NO STATISTICS)` |
| 舊資料刪除 | `DROP PROJECTION`，會撞 AHM（見 4.4） | `DROP TABLE ... CASCADE`，撞相依性（見 4.5） |
| 適合 | 只要換分段／排序，表上的東西不想動 | 要順便改欄位型別、編碼、壓縮，或表已經很亂 |

### 3.3 五項隱形成本

1. **重寫 100% 的列**：沒有增量這種事，`REFRESH` 的方法欄位直接寫 `scratch`（重算一份新的）。
2. **期間新舊並存**：空間約 1.22～1.25 倍（實測見第五節）。
3. **統計不會自己長出來**：路徑 A 的新 projection、路徑 B 的新表，都要再跑一次 `ANALYZE_STATISTICS`。
4. **舊的那份不能馬上刪**：AHM 會擋 `DROP PROJECTION`，`DROP TABLE` 則會因為投影相依要 `CASCADE`。
5. **叢集上還有 buddy**：官方文件說明 K-Safe > 0 時每個分段都要有 buddy projection；重建時 buddy 也要一起重建（本機單節點、K-Safe = 0，**未實測**）。

---

## 四、Step-by-step 實測

### 4.1 基準：500,000 列的表

```
=> CREATE TABLE article_lab_reseg.events (
     id int NOT NULL, user_id int NOT NULL, event_type int NOT NULL,
     amount numeric(12,2) NOT NULL, payload varchar(120) NOT NULL, ts timestamp NOT NULL);
CREATE TABLE
=> INSERT INTO article_lab_reseg.events SELECT ...;   -- 500,000 列
 OUTPUT
--------
 500000
```

自動建立的 `events_super`：`hash(6 個欄位)`、1 個 ROS、500,000 列、`used_bytes = 6,569,815`、`has_statistics = f`。

### 4.2 路徑 A：`CREATE PROJECTION` 不搬資料

```
=> CREATE PROJECTION article_lab_reseg.events_p2 AS
   SELECT id, user_id, event_type, amount, payload, ts
   FROM article_lab_reseg.events
   ORDER BY ts, id
   SEGMENTED BY hash(user_id) ALL NODES;
WARNING 4468:  Projection <article_lab_reseg.events_p2> is not available for query processing.
               Execute the select start_refresh() function to copy data into this projection.
CREATE PROJECTION
Time: First fetch (0 rows): 6.455 ms
```

建完當下：`is_up_to_date = f`、`used_bytes = 0`、`row_count = 0`。**定義好了，資料沒搬。** 補資料有兩個入口：

```
=> SELECT REFRESH('article_lab_reseg.events');
 Refresh completed with the following outcomes:
Projection Name: [Anchor Table] [Status] [Refresh Method] [Error Count] [Duration (sec)]
"article_lab_reseg"."events_p2": [events] [refreshed] [scratch] [0] [0]
Time: First fetch (1 row): 588.228 ms
```

* `REFRESH('表')` 是同步的，只處理 `is_up_to_date = f` 的投影，實際花 **588.2 ms**（輸出裡的 `Duration (sec)` 是整數秒，會顯示 0，量時間要看 wall clock）。
* `SELECT start_refresh()` 是背景非同步：回 `Starting refresh background process.`（1.1 ms），呼叫完馬上查還是 `f`，幾秒後才變 `t`。
* 建完後 `used_bytes` 從 0 變成 **8,001,995**（500,000 列），舊的 `events_super` 仍是 6,569,815 —— 兩份並存。

### 4.3 沒收統計，優化器不會換邊

這一節是整個流程最容易被漏掉的地方。新投影建好、資料也進去了，EXPLAIN 卻還是選舊的：

```
=> EXPLAIN SELECT id, user_id, amount FROM article_lab_reseg.events
   WHERE ts >= '2026-01-01 12:00:00' AND ts < '2026-01-01 12:10:00';
 Access Path:
 +-STORAGE ACCESS for events [Cost: 2K, Rows: 500K (ROW COUNT ONLY)] (PATH ID: 1)
 |  Projection: article_lab_reseg.events_super
 |  Materialize: events.id, events.user_id, events.amount
```

兩個投影的 `has_statistics` 都是 `f`，優化器無從判斷 `ORDER BY ts, id` 的好處，只能退回「整張掃」的估計。跑一次統計：

```
=> SELECT ANALYZE_STATISTICS('article_lab_reseg.events');
 ANALYZE_STATISTICS
--------------------
                  0
=> SELECT projection_name, has_statistics FROM v_catalog.projections WHERE projection_schema='article_lab_reseg';
 events_super | t
 events_p2    | t
=> EXPLAIN SELECT id, user_id, amount FROM article_lab_reseg.events
   WHERE ts >= '2026-01-01 12:00:00' AND ts < '2026-01-01 12:10:00';
 Access Path:
 +-STORAGE ACCESS for events [Cost: 263, Rows: 5K] (PATH ID: 1)
 |  Projection: article_lab_reseg.events_p2
```

Cost 從 2K 掉到 **263**，Rows 從 500K 變 **5K**，投影換成 `events_p2`。反過來，`WHERE user_id = 42` 這條收完統計仍然選 `events_super`（Cost 3K／Rows 3K）——單節點沒有「只掃一個 segment」的好處，分段鍵在這裡不會讓它勝出；這也再次說明本機量不到分段的真正效益。

### 4.4 改名交換，與 AHM 擋 DROP

新投影要叫回 `events_super` 這個名字，得先讓位。直接改會撞名：

```
=> ALTER PROJECTION article_lab_reseg.events_p2 RENAME TO events_super;
ROLLBACK 4564:  Relation "events_super" already exists
```

正確順序是兩步，都只是中繼資料操作：

```
=> ALTER PROJECTION article_lab_reseg.events_super RENAME TO events_old;   -- 7.883 ms
=> ALTER PROJECTION article_lab_reseg.events_p2    RENAME TO events_super; -- 2.979 ms
```

改名後 `is_super_projection`、`has_statistics` 都跟著投影走（兩邊仍是 `t`），EXPLAIN 也確認開始用新投影。接著刪舊的，卻被擋：

```
=> DROP PROJECTION article_lab_reseg.events_old;
ROLLBACK 4470:  Projection cannot be dropped because history after AHM would be lost
DETAIL:  Current AHM epoch = 2736018
HINT:  Use make_ahm_now() to move the AHM epoch to the present.
```

原因是舊投影仍持有 AHM 之後的歷史版本，刪掉就等於丟掉 `AT EPOCH`／`AT TIME` 查得到的資料。照 HINT 做：

```
=> SELECT MAKE_AHM_NOW();
           MAKE_AHM_NOW
----------------------------------
 AHM set (New AHM Epoch: 2736086)
Time: 17.807 ms
=> DROP PROJECTION article_lab_reseg.events_old;
DROP PROJECTION
Time: 34.083 ms
```

`used_bytes` 只剩新投影的 8,001,995。**注意 `MAKE_AHM_NOW()` 是全域動作**：它把整個資料庫的 AHM 推到當下，不只是這張表；該時間點以前的歷史查詢全部失效，所以這一步應該放在維護窗口、而不是隨手執行。

### 4.5 路徑 B：新表 + `INSERT SELECT`

同樣 500,000 列，換一條路：

```
=> CREATE TABLE article_lab_reseg.events_b ( ... 同欄位定義 ... );          -- 6.354 ms
=> CREATE PROJECTION article_lab_reseg.events_b_super AS SELECT ... 
   FROM article_lab_reseg.events_b ORDER BY ts, id SEGMENTED BY hash(user_id) ALL NODES;  -- 33.099 ms
=> INSERT INTO article_lab_reseg.events_b SELECT * FROM article_lab_reseg.events;       -- 326.578 ms
 OUTPUT: 500000
=> COMMIT;                                                                    -- 1.209 ms
```

合計 **367.3 ms**，比路徑 A 的 594.7 ms 快。新表投影 `used_bytes = 7,998,715`。接著換名字：

```
=> ALTER TABLE article_lab_reseg.events   RENAME TO events_a;   -- 5.882 ms
=> ALTER TABLE article_lab_reseg.events_b RENAME TO events;     -- 4.295 ms
=> SELECT projection_name, anchor_table_name FROM v_catalog.projections WHERE projection_schema='article_lab_reseg';
 events_a_super | events_a
 events_super   | events
```

改名時**投影會跟著表一起改名**（`events_b_super` → `events_super`）。但統計沒跟著來：

```
 Access Path:
 +-STORAGE ACCESS for events [Cost: 2K, Rows: 10K (NO STATISTICS)] (PATH ID: 1)
 |  Projection: article_lab_reseg.events_super
```

最後刪舊表，還會遇到相依性：

```
=> DROP TABLE article_lab_reseg.events_a;
ROLLBACK 3128:  DROP failed due to dependencies
DETAIL:  Cannot drop Table events_a because other objects depend on it
HINT:  Use DROP ... CASCADE to drop the dependent objects too
=> DROP TABLE article_lab_reseg.events_a CASCADE;   -- 48.478 ms
```

### 4.6 資料量 vs 重建時間

三張表、同一條 `REFRESH` 路徑：

| 列數 | `REFRESH` 時間 | 舊投影 bytes | 新投影 bytes | 容量變化 |
|------|----------------|--------------|--------------|----------|
| 100,000 | 167.9 ms | 1,312,147 | 1,402,016 | +6.8% |
| 500,000 | 588.2 ms | 6,569,815 | 8,001,995 | +21.8% |
| 2,000,000 | 1,975.7 ms | 26,311,734 | 32,772,543 | +24.6% |

路徑 B 在 2,000,000 列：`CREATE TABLE` 4.7 ms ＋ `CREATE PROJECTION` 40.0 ms ＋ `INSERT SELECT` 2,011.3 ms ＋ `COMMIT` 55.8 ms ＝ **2,111.8 ms**，比路徑 A 的 1,982.0 ms 慢一點；兩條路在 500k 以下反而是 B 快（367.3 對 594.7 ms），大資料時趨於一致，吞吐約 **0.6～1.01 百萬列/秒**。

新投影比舊投影大 21.8%～24.6%，不是異常：舊的排序鍵是 SELECT 清單順序（`id, user_id, event_type, amount, payload, ts`），新的換成 `ts, id`，壓縮率跟著不同。**重建前要把「新的一份可能比舊的大兩成」算進容量**，不要等重建完才當成故障查。

### 4.7 重建期間，查詢與寫入照常

用兩條連線同時跑，實測 2,000,000 列的 `events_big`：

| 情境 | 重建實際時間 | 另一條連線 | 次數 | 中位數 | 最大 |
|------|--------------|------------|------|--------|------|
| 重建 `events_big_p3` 時連續 `SELECT count(*)` | 2,671.3 ms | 每次間隔 0.1 s | 23 | 15.9 ms | 261.1 ms |
| 重建 `events_big_p4` 時連續單列 `INSERT`＋`COMMIT` | 1,485.8 ms | 每次間隔 0.1 s | 18 | 15.5 ms | 23.4 ms |

寫入全部成功，結束後 `count(*)` 是 2,000,018，而且四個投影（`events_big_super`／`p2`／`p3`／`p4`）的 `is_up_to_date` 都是 `t`——**INSERT 會同時寫進該表所有投影**，所以重建完成後新投影不會因為後續寫入又落後。查詢沒有被鎖住，但最大值 261.1 ms 是平時的十幾倍，表示重建仍會搶 CPU／IO，**建議挑低峰**。

---

## 五、成本分析

**時間**：以 2,000,000 列 1.98 s 計，吞吐約 1.01 百萬列/秒（單節點）。線性外推：1 億列約 99 秒、10 億列約 16.5 分鐘。這是**外推**，只含本機 CPU／IO，不含跨節點網路、buddy 重建與磁碟寫入放大。

**空間**：重建期間新舊並存，需要約 1.22～1.25 倍的原容量。本例 2,000,000 列：舊 26,311,734 bytes、新 32,772,543 bytes、合計 59,084,277 bytes。真正的門檻是「磁碟 free ≥ 新投影大小」，而不是百分比。

**對帳要看對地方**：整個流程跑完，`v_monitor.disk_storage` 的 used 只從 700,620 MB 變成 700,668 MB（+48 MB），6.5 MB、32.8 MB 的變化全被檔案系統粒度吃掉。要驗證重建花了多少空間，看 `v_monitor.projection_storage.used_bytes`。

**叢集上未實測的部分**：跨節點重新分佈要搬的是全部資料（本例壓縮後 32.77 MB），走內網；K-Safe > 0 還要 buddy，等於同一份資料寫兩次以上。單節點量到的 1 百萬列/秒只能當**下限**，不是叢集預估值。

---

## 六、常見錯誤與反模式

| 現象 | 真正原因 | 處理 |
|------|----------|------|
| `ERROR 4856: Syntax error at or near "SEGMENTED"` | `ALTER PROJECTION` 沒有 segmentation 分支 | 走 3.2 的兩條路徑 |
| `WARNING 4468 ... not available for query processing`、`is_up_to_date = f` | `CREATE PROJECTION` 只建定義，不搬資料 | `REFRESH('表')`（同步）或 `start_refresh()`（背景） |
| 重建完 EXPLAIN 還是舊投影 | 統計是空的（`has_statistics = f`） | `ANALYZE_STATISTICS('schema.table')` |
| `ROLLBACK 4564: Relation "events_super" already exists` | 改名目標還在 | 先把舊的改名讓位，再改新的 |
| `ROLLBACK 4470: ... history after AHM would be lost` | 舊投影還有 AHM 之後的歷史 | `MAKE_AHM_NOW()`（全域動作，要窗口） |
| `ROLLBACK 3128: DROP failed due to dependencies` | 換名後投影仍掛在舊表上 | `DROP TABLE ... CASCADE` |
| 重建後容量多兩成 | 排序鍵改了，壓縮率不同 | 事前把空間算進去；不要當故障查 |

反模式：把 `REFRESH` 輸出裡的 `Duration (sec)` 當毫秒用（它是整數秒）；用 `disk_storage` 證明重建佔了多少空間；在業務高峰直接跑 `MAKE_AHM_NOW()`；以為改完 `segment_expression` 查詢就會馬上有感——單節點沒有 segment pruning，效益要在多節點才看得到。

---

## 七、風險與建議

**現在就能做（唯讀／低風險）**

* 查 `v_catalog.projections` 的 `segment_expression`、`is_up_to_date`、`has_statistics`，先知道現況。
* 先建新 projection、`REFRESH`，再用 `EXPLAIN` 與 `projection_storage.used_bytes` 對照，舊的完全不動——這一段可以隨時回滾（把新投影 DROP 即可）。
* 量清楚實際重建時間與容量，再決定窗口長度。

**需要變更（要窗口／要核准）**

* `MAKE_AHM_NOW()`：全域、會讓歷史查詢失效，必須公告。
* `DROP PROJECTION`／`DROP TABLE ... CASCADE`：確認新投影已收統計、EXPLAIN 已改選、應用查詢正常之後再做。
* 叢集上的 resegmentation：先確認 K-Safe 與 buddy 數量、估算網路搬移量，離峰執行並準備回滾（改名交換前舊投影都還在，把名字換回去就是回滾）。

---

## 八、參考資料

* [ALTER PROJECTION（Vertica 25.4）](https://docs.vertica.com/25.4.x/en/sql-reference/statements/alter-statements/alter-projection)
* [CREATE PROJECTION（Vertica 25.4）](https://docs.vertica.com/25.4.x/en/sql-reference/statements/create-statements/create-projection)
* [Creating projections（Vertica 25.4）](https://docs.vertica.com/25.4.x/en/admin/projections/creating-projections)
* [Rebuilding tables（Vertica 25.4）](https://docs.vertica.com/25.4.x/en/admin/working-with-native-tables/rebuilding-tables)
* [REFRESH（Vertica 25.4）](https://docs.vertica.com/25.4.x/en/sql-reference/functions/management-functions/refresh/)
* [MAKE_AHM_NOW（Vertica 25.4）](https://docs.vertica.com/25.4.x/en/sql-reference/functions/management-functions/epoch-functions/make-ahm-now/)
