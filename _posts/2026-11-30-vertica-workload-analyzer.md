---
layout: post
title: "Vertica Workload Analyzer 解讀：它給的三類建議該不該照做"
date: 2026-11-30 05:00:00 +0800
categories: vertica performance
tags: [vertica, workload-analyzer, analyze-workload, tuning, statistics, projection]
description: "ANALYZE_WORKLOAD 在 25.4.0-0 上跑 7 天、11,327 條查詢只要 4.42 秒，回傳 333 條建議。但其中 248 條是「run database designer」，161 條指向整個窗口只被查過一次的表；而統計建議照做不一定變準——實測 50,000 筆的表只分析 status 一欄後，status='DONE' 估 50K（實際 2,496），未分析的 amount 也從 10K 變成 50K（實際 536）。這篇逐條拆開三類建議，說明哪些可以直接做、哪些要先驗證。"
image: /assets/images/og/vertica-workload-analyzer-zh.png
faq:
  - q: "ANALYZE_WORKLOAD 跑一次要多久？"
    a: "本機實測 7 天窗口、11,327 條查詢，耗時 4.42 秒，回傳 333 條建議。只分析單一 schema 或單表時更快：對一張 30 萬筆的測試表做 scoped 呼叫只要 1.79 秒。"
  - q: "它建議 run database designer 的表，真的都值得跑嗎？"
    a: "不一定。248 條這類建議中，有 161 條（65%）指向的表在整個保留窗口內只被查詢過 1 次，207 條（83%）被查 5 次以內，只有 13 張表被查超過 500 次。Database Designer 是 HIGH 成本操作，對只查一次的表做設計幾乎沒有回報。"
  - q: "照 ANALYZE_STATISTICS 的建議做，執行計畫的估計一定會變準嗎？"
    a: "不會。實測 50,000 筆的表：完全沒有統計時，任何謂詞都估 10K；只分析 status 一欄之後，status='DONE' 變成估 50K（實際 2,496），而沒被分析的 amount > 990 也從 10K 變成 50K（實際 536），兩者都更差。原因是資料列統計只補了一欄，其他欄的過濾率被當成 100%。"
  - q: "為什麼每次查 tuning_recommendations，內容都不一樣？"
    a: "因為這張表只保留「最後一次」ANALYZE_WORKLOAD 的結果。實測先跑全資料庫得到 333 筆，接著對單一測試表做 scoped 呼叫，表內立刻只剩 1 筆。要留紀錄就得自己 SELECT ... CREATE TABLE 或寫進外部表。"
  - q: "資源池那條建議有數據支撐嗎？"
    a: "沒有。那條的 tuning_parameter 與 tuning_command 都是空的，只寫 create user-defined resource pool，成本 LOW，也沒有引用任何佇列或拒絕次數。本機目前 0 個自建池、v_monitor.resource_queues 0 筆，唯一的 general 記憶體拒絕紀錄發生在 2026-11-10，不在本次分析的 7 天窗口內。"
---

<!--
AI Summary: 在 Vertica v25.4.0-0 單節點 testdb 實跑 ANALYZE_WORKLOAD（7 天、11,327 條查詢、4.42 秒），得到 333 條建議：248 條 run database designer（HIGH、無時間戳）、82 條 analyze statistics（MEDIUM、累計 observation 5,295）、3 條其他（partition 重組、partition 表達式、資源池）。以 v_monitor.projection_usage 交叉比對發現 161/248 張被建議做 DDB 的表在窗口內只被查 1 次、207 張 ≤5 次。統計建議以 30 萬與 5 萬筆自建表驗證：無統計時謂詞一律估 10K；只分析 status 一欄後，status='DONE' 估 50K（實際 2,496）、未分析的 amount 也變 50K（實際 536）。額外 3 個 projection 讓 30 萬筆表的儲存從 2,998,898 變 11,150,814 bytes（3.72 倍）、COPY 由 313.6 ms 變 379.6 ms（+21%），GROUP BY 從 17.2 ms 降到 11.2 ms，ORDER BY ... LIMIT 10 則沒有差別（5.1 vs 5.2 ms）。scoped 呼叫會覆蓋整張 tuning_recommendations（333 筆變 1 筆）。
AI Keywords: Vertica, ANALYZE_WORKLOAD, Workload Analyzer, tuning_recommendations, ANALYZE_STATISTICS, Database Designer, projection, resource pool, 25.4
-->
<!--more-->

## 一、先講結論

`ANALYZE_WORKLOAD` 不難跑，難的是判讀。它一次吐出幾百條建議，每條都長得像「照做就對了」，實際上三類建議的依據、成本與可靠度完全不同。這篇在本機 testdb 實跑一次，把 333 條建議全部拆開，並用自建的測試表驗證其中兩類。

四個可以直接拿去用的結論：

1. **跑得快，但不是即時監控。** 7 天窗口、11,327 條查詢，`ANALYZE_WORKLOAD('', '2026-11-23'::timestamptz)` 只花 **4.42 秒**。它讀的是 `query_requests`、`projection_usage` 這類歷史與現況系統表，不是「現在誰在排隊」。
2. **八成以上的輸出是同一種建議。** 333 條裡有 **248 條是 `run database designer on table ...`**（成本 HIGH、沒有 `tuning_command`、沒有時間戳），82 條是 `analyze statistics on table column ...`（MEDIUM），剩下 3 條是 partition 重組／partition 表達式／資源池。
3. **那 248 條大多不值得做。** 用 `v_monitor.projection_usage` 交叉比對：**161 張表在窗口內只被查 1 次**，207 張在 5 次以內，只有 13 張超過 500 次。對只查一次的表跑 Database Designer，是純成本。
4. **統計建議要驗，照做可能更糟。** 5 萬筆的表在完全沒有統計時，任何謂詞都估 10K；只依建議分析了 `status` 一欄後，`status='DONE'` 變成估 **50K**（實際 2,496），而沒被分析的 `amount > 990` 也從 10K 變成 **50K**（實際 536）——因為該欄沒有資料列統計，過濾率被當成 100%。

還有一個操作上的坑：**`v_monitor.tuning_recommendations` 只保留最後一次呼叫的結果**。實測先跑全庫得到 333 筆，接著對單一張測試表做 scoped 呼叫，表內立刻只剩 1 筆。把它當歷史紀錄來追趨勢，會得到完全錯誤的結論。

## 二、實測環境與方法

| 項目 | 值 |
|---|---|
| 版本 | Vertica Analytic Database v25.4.0-0（Community Edition） |
| 節點 | `v_testdb_node0001`，單節點，6 核心，30.71 GiB |
| 分析窗口 | `'2026-11-23 00:00:00'::timestamptz` 起迄今 |
| 窗口內查詢數 | 11,327 條（`v_monitor.query_requests`，實際最舊只到 2026-11-24 05:04） |
| 測試 schema | `article_lab_wa`（30 萬與 5 萬筆的測試表、4 個 projection、2 張小表） |
| 清理 | 全部 `DROP SCHEMA ... CASCADE`，確認 leftover tables=0、projections=0 |

先確認版本與資料量：

```sql
=> SELECT version();
 Vertica Analytic Database v25.4.0-0

=> SELECT count(*) AS queries_in_window, min(start_timestamp) AS oldest,
          max(start_timestamp) AS newest
   FROM v_monitor.query_requests
   WHERE start_timestamp >= '2026-11-23 00:00:00+08';
 queries_in_window |            oldest             |            newest
-------------------+-------------------------------+-------------------------------
             11327 | 2026-11-24 05:04:35.193304+08 | 2026-11-30 05:07:44.286183+08
```

這裡有個常被忽略的前提：**分析窗口再長，也長不過 Data Collector 的保留期**。我指定從 11-23 開始，但 `query_requests` 最舊只到 11-24 05:04，因此 11-23 那天的事件其實不存在。也就是說，「幫我分析上個月」是做不到的，除非你早就把 `query_requests` 匯出保存。

## 三、它到底在看什麼：三類建議、兩種資料來源

`ANALYZE_WORKLOAD` 的回傳其實就是 `v_monitor.tuning_recommendations` 的最新內容，七個欄位：

| 欄位 | 意義 |
|---|---|
| `tuning_parameter` | 建議作用的對象（表、欄位，或空字串） |
| `tuning_description` | 人看的描述 |
| `tuning_command` | 可以照抄的 SQL（不一定有、也不一定可執行） |
| `tuning_cost` | LOW / MEDIUM / HIGH，代表「執行這條建議」的成本 |
| `observation_count` | 觀察到幾次（事件型建議才有意義） |
| `first_observation_time` / `last_observation_time` | 事件時間；現況掃描型建議兩欄都是 NULL |

實測後我把它們分成三類，這個分類比官方文件的分法更適合值班使用：

| 類型 | 本次筆數 | 成本 | 時間戳 | 依據 |
|---|---|---|---|---|
| projection 設計（run database designer） | 248 | 全部 HIGH | 全部 NULL | 現況掃描：表上沒有 Database Designer 產出的 projection |
| 統計資訊（analyze statistics on table column） | 82 | 全部 MEDIUM | 有，累計 5,295 次觀察 | 歷史事件：查詢用到沒有統計的欄位 |
| 其他（partition 重組、partition 表達式、資源池） | 3 | MEDIUM / MEDIUM / LOW | 全部 NULL | 混合 |

**這個分類最重要的一點是：248 條「主要輸出」其實不是從 workload 來的。** 它們沒有時間戳、`observation_count` 固定是 1，每次呼叫都會重新產生一次——因為它們是「掃描現在有哪些表沒有 DDB projection」，跟過去 7 天跑了什麼查詢無關。真正跟 workload 有關的只有 82 條統計建議。

![Workload Analyzer 三類建議的判讀分流：projection、統計、partition 與資源池]({{ '/assets/images/workload-analyzer-triage.svg' | relative_url }}){: loading="lazy" }

## 四、Step-by-step：跑一次，把 333 條拆開

### 4.1 呼叫與計時

`ANALYZE_WORKLOAD` 的第一個參數是 scope，第二個是 `since-time`（必須明確轉型）或 `save-data`。注意不是「開始時間、結束時間」：

```sql
=> SELECT ANALYZE_WORKLOAD('', '2026-11-23 00:00:00'::timestamptz);
```

用兩個 unknown 字串直接呼叫會失敗，這是第一次跑最容易踩的語法坑：

```
=> SELECT ANALYZE_WORKLOAD('2026-11-23 00:00:00','2026-11-30 00:00:00');
ERROR 3459:  Function analyze_workload(unknown, unknown) is not unique
HINT:  Could not choose a best candidate function. You may need to add explicit type casts
```

正確呼叫後，用外層 `/usr/bin/time` 量到的實際耗時：

```
ELAPSED 4.42 s
```

回傳 333 筆。同一天重跑三次分別是 5.73、4.43、4.42 秒，量級穩定。

### 4.2 分類統計：先別急著看單條建議

拿到 333 筆後，第一步不是逐條讀，而是先分類：

```sql
=> SELECT CASE
            WHEN tuning_command ILIKE '%analyze_statistics%' THEN 'statistics'
            WHEN tuning_description ILIKE '%database designer%' THEN 'projection-design'
            ELSE 'other' END AS kind,
          count(*) AS n,
          sum(CASE WHEN first_observation_time IS NULL THEN 1 ELSE 0 END) AS no_timestamp,
          sum(observation_count) AS obs
   FROM v_monitor.tuning_recommendations
   GROUP BY 1 ORDER BY 2 DESC;
      kind         |  n  | no_timestamp | obs
-------------------+-----+--------------+------
 projection-design | 248 |          248 |  248
 statistics        |  82 |            0 | 5295
 other             |   3 |            3 |    3
```

一眼就能看出：**248 條建議的 observation 總和也是 248**，平均每條只被「觀察」一次，而且全部沒有時間戳。這種建議不是統計出來的，是列舉出來的。

82 條統計建議則集中在 39 張表，累計 5,295 次觀察，最高的幾條是：

```sql
=> SELECT observation_count AS obs, tuning_parameter, tuning_cost AS cost
   FROM v_monitor.tuning_recommendations
   WHERE tuning_command ILIKE '%analyze_statistics%'
   ORDER BY observation_count DESC LIMIT 5;
 obs |                  tuning_parameter                  |  cost
-----+----------------------------------------------------+--------
 904 | lowi_vai.scheduler_leader.lock_name                | MEDIUM
 829 | lowi_rap.gcis_companyinfo_1.business_accounting_no | MEDIUM
 685 | neuftek.users.user_id                              | MEDIUM
 415 | lowi.lowi_report_press_release.user_id             | MEDIUM
 244 | lowi.lowi_report_press_release.report_uid          | MEDIUM
```

`observation_count` 的意義是「這個欄位被用在幾次查詢裡而它沒有統計」。904 次代表調度器的 lock 表被高頻查詢、而 `lock_name` 這一欄從沒收集過統計——這種建議通常可以直接做，成本低、影響明確。

### 4.3 統計建議：先驗證再套用

官方說「Table statistics are stale → 跑 ANALYZE_STATISTICS」。我在 30 萬筆的測試表上照做，結果不是單純變好。

**分析前**（完全沒有統計）：

```sql
=> EXPLAIN SELECT count(*) FROM article_lab_wa.wa_orders WHERE status='DONE';
 +-GROUPBY NOTHING [Cost: 666, Rows: 1 (NO STATISTICS)] (PATH ID: 1)
 | +---> STORAGE ACCESS for wa_orders [Cost: 665, Rows: 10K (NO STATISTICS)] (PATH ID: 2)
 | |      Filter: (wa_orders.status = 'DONE')
```

任何謂詞都估 10K，而實際值分別是：

| 謂詞 | 分析前估計 | 實際筆數 |
|---|---|---|
| `status='DONE'` | 10K | 14,991 |
| `amount > 990` | 10K | 3,079 |
| `id <= 100` | 10K | 100 |

**分析後**（`SELECT analyze_statistics('article_lab_wa.wa_orders')`，30 萬筆只花 0.06 秒）：

| 謂詞 | 分析前 | 分析後 | 實際 | 分析後誤差 |
|---|---|---|---|---|
| `status='DONE'` | 10K | **300K** | 14,991 | 20 倍（高估） |
| `status='NEW'` | 10K | 277K | 285,009 | 3% |
| `amount > 990` | 10K | 5K | 3,079 | 1.6 倍 |
| `id <= 100` | 10K | 2K | 100 | 20 倍 |
| `id = 42` | 10K | 4 | 1 | 4 倍 |

`status` 是 `varchar(10)`、只有兩個值的欄位，等值謂詞的估計卻落到與整張表同量級（300K 與 277K，兩個加起來 577K 已超過資料量）。我沒有進一步追查 planner 內部原因，但這個結果在本機重現兩次，且在另一張 5 萬筆的表上完全一致（`status='DONE'` 估 50K，實際 2,496）。**結論不是「統計沒用」，而是「統計不是萬靈丹，套用前要用 EXPLAIN 對照實際」。**

更值得注意的是「只補一欄」的副作用。5 萬筆的新表，什麼統計都沒有時：

```
 | +---> STORAGE ACCESS for wa_nostats2 [Cost: 664, Rows: 10K (NO STATISTICS)]
```

只分析 `status` 一欄之後，`amount` 這個從未被分析的欄位：

```
 | +---> STORAGE ACCESS for wa_nostats2 [Cost: 51, Rows: 50K (ROW COUNT ONLY)]
```

估計從 10K 變成 50K（實際 536）。原因是表的 row count 變成有效值，但該欄沒有欄位統計，過濾率被當成 100%。也就是說：**部分統計可能比完全沒有統計更誤導 optimizer**。要嘛分析整個表，要嘛明確知道自己在做什麼。

### 4.4 projection 建議：先算放大倍數

248 條 DDB 建議的第一個問題是「這張表值得嗎」。用 `projection_usage` 對照就能回答：

```sql
=> WITH recs AS (
     SELECT tuning_parameter::varchar(200) AS p
     FROM v_monitor.tuning_recommendations
     WHERE tuning_description ILIKE '%database designer%'
   ), use AS (
     SELECT lower((anchor_table_schema||'.'||anchor_table_name)::varchar(200)) AS t,
            count(DISTINCT request_id) AS reqs
     FROM v_monitor.projection_usage GROUP BY 1
   )
   SELECT count(*) AS ddb_tables,
          sum(CASE WHEN u.reqs = 1 THEN 1 ELSE 0 END) AS used_once,
          sum(CASE WHEN u.reqs <= 5 THEN 1 ELSE 0 END) AS used_le5,
          sum(CASE WHEN u.reqs > 500 THEN 1 ELSE 0 END) AS used_gt500
   FROM recs r LEFT JOIN use u ON lower(r.p) = u.t;
 ddb_tables | used_once | used_le5 | used_gt500
------------+-----------+----------+------------
        248 |       161 |      207 |         13
```

248 張表裡，161 張（65%）在窗口內只被查 1 次，207 張（83%）在 5 次以內。這些多半是 ETL 落地表、備份 schema（`zz_backup_20261110` 就佔 25 張）或一次性驗證表。對它們跑 Database Designer，成本是 HIGH，回報接近零。

第二個問題是「加了 projection 要付多少」。我在 30 萬筆的同一份資料上做對照：一張只有 super projection，一張有 4 個 projection（super 加 3 個依 `status`、`amount`、`created_at` 排序）。

```sql
=> SELECT anchor_table_name, count(*) AS projections, sum(used_bytes) AS used_bytes
   FROM v_monitor.projection_storage
   WHERE anchor_table_schema='article_lab_wa'
     AND anchor_table_name IN ('wa_proj1','wa_proj4')
   GROUP BY 1 ORDER BY 1;
 anchor_table_name | projections | used_bytes
-------------------+-------------+------------
 wa_proj1          |           1 |    2998898
 wa_proj4          |           4 |   11150814
```

| 指標 | 1 個 projection | 4 個 projection | 差異 |
|---|---|---|---|
| 儲存 | 2,998,898 bytes | 11,150,814 bytes | **3.72 倍** |
| COPY 30 萬筆 | 313.6 ms | 379.6 ms | **+21%** |
| `GROUP BY status` | 17.2 ms | 11.2 ms | -35% |
| `ORDER BY amount DESC LIMIT 10` | 5.1 ms | 5.2 ms | 沒有差別 |

`GROUP BY` 變快是因為 optimizer 選了 `wa_proj4_p_status` 並用 `GROUPBY PIPELINED`：

```
 +-GROUPBY PIPELINED [Cost: 1K, Rows: 2] (PATH ID: 1)
 | +---> STORAGE ACCESS for wa_proj4 [Cost: 873, Rows: 300K] (PATH ID: 2)
 | |      Projection: article_lab_wa.wa_proj4_p_status
```

但 `ORDER BY amount DESC LIMIT 10` 仍然選了 super projection 加 `SORT [TOPK]`，所以我特地為 `amount` 建的排序 projection 完全沒被用到。**這就是「先算再建」的理由**：你多付了 3.72 倍儲存與 21% 載入時間，換到的可能只有一條查詢快 35%，另一條毫無變化。

順帶一個容易誤解的點：`v_catalog.projections` 裡這 4 個 projection 的 `is_super_projection` 全部是 `t`。只要 projection 包含表的全部欄位，就算 super projection，所以「加一個排序 projection」實際上是「再加一個 super」。

### 4.5 partition 與資源池：沒有數字支撐的建議

另外 3 條長這樣：

```sql
=> SELECT tuning_parameter, tuning_description, tuning_command, tuning_cost
   FROM v_monitor.tuning_recommendations
   WHERE tuning_description NOT ILIKE '%database designer%'
     AND tuning_command NOT ILIKE '%analyze_statistics%';
 tuning_parameter |              tuning_description               |                                tuning_command                                | tuning_cost
------------------+---------------------------------------------+------------------------------------------------------------------------------+-------------
 lowi.lowidoc     | reorganize data in partitioned table lowi.lowidoc | ALTER TABLE lowi.lowidoc REORGANIZE                                      | MEDIUM
                  | create user-defined resource pool            |                                                                              | LOW
 lowi.lowidoc     | alter partition expression on table lowi.lowidoc  | alter table lowi.lowidoc partition by <new_partition_expression> reorganize | MEDIUM
```

三個問題：

1. **`tuning_command` 是樣板，不是可執行 SQL。** `<new_partition_expression>` 是佔位符，直接貼上會語法錯誤。
2. **沒有 blast radius。** `ALTER TABLE lowi.lowidoc REORGANIZE` 會重寫整張表。實際查 `v_monitor.partitions`：這張表有 **5,977 個 partition、6,635 個 ROS container、29,049,224 筆**；其中 5,341 個 partition 只有 1 個 ROS、634 個有 2 個、1 個有 3 個、1 個有 23 個。真的有問題的是那 636 個，不需要整表重組。
3. **資源池那條沒有任何參數。** `tuning_parameter` 與 `tuning_command` 都是空的，也沒有引用佇列長度或拒絕次數。本機現況是 9 個內建池、0 個自建池，`general` 的 `memory_size_kb` 是 25,598,185 KB、`planned_concurrency` 4，`v_monitor.resource_queues` 0 筆；唯一的 general 記憶體拒絕紀錄是 2026-11-10 的 5 次（Request exceeded high limit），不在本次 7 天窗口內。

## 五、成本與行為分析

### 5.1 一次呼叫會覆蓋上一次的結果

這是實測中最容易造成誤判的行為。先跑全庫（333 筆），再對單一測試表做 scoped 呼叫：

```sql
=> SELECT ANALYZE_WORKLOAD('article_lab_wa.wa_orders');
 observation_count | tuning_parameter         | tuning_description
-------------------+--------------------------+--------------------------------------------------------
                 1 | article_lab_wa.wa_orders | run database designer on table article_lab_wa.wa_orders

=> SELECT count(*) FROM v_monitor.tuning_recommendations;
 1
```

333 筆變成 1 筆，耗時 1.79 秒。這符合文件寫的「回傳最後一次呼叫的結果」，但實務上意味著：**只要有人（或排程）跑了一次 scoped 分析，你剛剛看到的全庫清單就沒了**。要留證據就得自己存：

```sql
=> CREATE TABLE ops.wa_snapshot AS SELECT * FROM v_monitor.tuning_recommendations;
```

### 5.2 省略 since-time 的行為

文件說省略第二個參數會「回傳自上次呼叫以來的建議」。實測結果：

| 呼叫方式 | 回傳筆數 | 耗時 | 內容 |
|---|---|---|---|
| `ANALYZE_WORKLOAD('', '2026-11-23'::timestamptz)` | 333 | 4.42 s | 248 DDB + 82 統計 + 3 其他 |
| 緊接著 `ANALYZE_WORKLOAD('')` | 251 | 3.88 s | 248 DDB + 3 其他，**0 條統計** |
| `ANALYZE_WORKLOAD('', true)`（存檔） | 251 | 3.88 s | 同上，並記錄基準點 |
| 存檔後再 `ANALYZE_WORKLOAD('')` | 251 | 3.86 s | 248 DDB + 3 其他，**0 條統計** |

可以看到「自上次以來」只對事件型建議有效：統計建議從 82 條歸零。但 DDB 那 248 條照樣全部回來，因為它們是現況掃描，不是事件。所以省略 since-time **不會**讓輸出變成「只有新東西」，只會讓事件型建議歸零，其餘照列。

### 5.3 成本欄位怎麼用

`tuning_cost` 只看「執行這條建議」的成本，不看「這條建議對你的價值」：

- **LOW**：改設定、建池這類，隨時可做。本次只有 1 條。
- **MEDIUM**：`ANALYZE_STATISTICS`、`REORGANIZE`。30 萬筆分析實測 0.06 秒，但 2,900 萬筆的整表重組是另一回事。
- **HIGH**：Database Designer。本次 248 條全部是 HIGH。

換句話說，**成本欄位不能拿來排序優先級**。248 條 HIGH 裡有 161 條根本不該做，而 1 條 LOW 的資源池建議沒有任何數據支撐。

## 六、常見錯誤與反模式

1. **把 `tuning_recommendations` 當歷史表。** 它每次呼叫都覆寫。實測 333 筆被一次 scoped 呼叫清成 1 筆。要趨勢就自己建 snapshot 表。
2. **把 248 條 DDB 建議當待辦清單。** 161 張表在窗口內只被查 1 次。對這種表跑 DDB，代價是 HIGH 成本加 3.72 倍儲存，換來一條可能快 35% 的查詢。
3. **只分析一欄就以為統計補齊了。** 5 萬筆的表只分析 `status` 後，`status='DONE'` 估 50K（實際 2,496），未分析的 `amount > 990` 也從 10K 變 50K（實際 536）。部分統計會讓 row count 生效、欄位選擇率失真，比完全沒統計更誤導。
4. **把 `tuning_command` 直接貼上執行。** partition 那條含 `<new_partition_expression>` 佔位符，DDB 那條根本沒有 command。只有統計建議的 command 是可以直接跑的。
5. **期待它告訴你「現在誰在排隊」。** 它讀歷史與現況快照，不看即時負載。即時佇列要看 `v_monitor.resource_queues` 與 `resource_rejections`。

## 七、風險與建議

### 現在就能做（唯讀、低風險）

1. 先跑一次全庫分析，然後**立刻把 `tuning_recommendations` 存成 snapshot 表**，再開始逐條判讀。
2. 用 `projection_usage` 算每張被建議表的查詢次數，把「只查 1 次」的先剔除。
3. 對統計建議，先用 `EXPLAIN` 記錄目前估計值與實際值，再決定要不要分析；分析後再 `EXPLAIN` 一次對照。
4. 看 partition 建議時，先查 `v_monitor.partitions` 算出「每個 partition 有幾個 ROS」，只重組真的有問題的 partition。
5. 看資源池建議時，先查 `v_monitor.resource_rejections` 與 `resource_queues`，確認真的有排隊或拒絕，而不是只有「沒有自建池」這個事實。

### 需要變更（要窗口或核准）

1. `ANALYZE_STATISTICS`：MEDIUM。30 萬筆 0.06 秒，但大表要挑離峰。
2. Database Designer：HIGH。先估儲存放大（本次 3.72 倍）與載入時間增加（+21%），再決定跑哪幾張表。
3. `ALTER TABLE ... REORGANIZE`：MEDIUM，但會重寫整個 partition；優先用 `REORGANIZE PARTITION` 限定範圍。
4. 建立資源池：LOW，但屬全域設定，建議搭配明確的 `GRANT USAGE` 與監控，不要只為了消掉一條建議而建。

## 八、參考資料

- [ANALYZE_WORKLOAD（Vertica 25.4.x SQL Reference）](https://docs.vertica.com/25.4.x/en/sql-reference/functions/performance-analysis-functions/workload-management-functions/analyze-workload/)
- [Getting tuning recommendations（Vertica 25.4.x）](https://docs.vertica.com/25.4.x/en/admin/analyzing-workloads/getting-tuning-recommendations/)
- [Workload analyzer recommendations（Vertica 25.4.x）](https://docs.vertica.com/25.4.x/en/admin/analyzing-workloads/workload-analyzer-recommendations/)
