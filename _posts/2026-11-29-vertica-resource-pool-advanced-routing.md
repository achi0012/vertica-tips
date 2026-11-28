---
layout: post
title: "Vertica 資源池進階：CASCADE 子池、執行時路由與排隊實測"
date: 2026-11-29 05:00:00 +0800
categories: vertica performance
tags: [vertica, resource-pool, cascade, routing-rules, priority, concurrency]
description: "資源池的基礎篇講五個參數，這篇講池與池之間的關係。實測發現：建立 10% 的父池加 4%、3% 兩個子池後，general 少了 17% 而不是 10%——子池的 MEMORYSIZE 會被再扣一次。ALTER USER ... RESOURCE POOL 沒先 GRANT USAGE ON RESOURCE POOL 會回 9662；角色在 25.4 根本不能綁池；ROUTING RULE 也不是用來把查詢導到池的。"
image: /assets/images/og/vertica-resource-pool-advanced-routing-zh.png
faq:
  - q: "CASCADE TO 的子池記憶體是從父池扣，還是從 general 扣？"
    a: "兩邊都扣。本機實測：建立 10% 的 lab_parent、4% 的 lab_etl、3% 的 lab_bi（後兩者 CASCADE TO lab_parent）之後，general 從 25,598,220 KB 掉到 20,737,100 KB，正好少了 17%（10+4+3）。父池自己的 memory_size_kb 仍是完整的 10%，子池沒有從它身上扣。"
  - q: "子池的 MEMORYSIZE 加起來超過父池會報錯嗎？"
    a: "不會。實測在 10% 的父池下建到 14%（4%+3%+2%+5%）仍然成功，沒有錯誤，父池的 memory_size_kb 也沒變。超額的部分只有在真正搶記憶體時才會碰撞，平常看不出來。"
  - q: "ALTER USER ... RESOURCE POOL 為什麼會失敗？"
    a: "因為少了 GRANT USAGE ON RESOURCE POOL。實測直接 ALTER 會回 ERROR 9662: Cannot set resource pool: user lab_etl_user lacks privileges on resource pool lab_etl，HINT 就寫著要先 GRANT USAGE。授予之後才會成功。"
  - q: "改了使用者的資源池，為什麼現有連線還是被舊池的 RUNTIMECAP 砍掉？"
    a: "因為池是在連線建立時綁定的。實測同一條 vsql session 裡，切換使用者池之後再跑一次查詢，仍然回 ERROR 3326: Execution time exceeded run time cap of 00:00:03，必須重連才會生效。"
  - q: "MAXCONCURRENCY 設 1 時，第二條查詢會等還是直接失敗？"
    a: "看 QUEUETIMEOUT。實測 QUEUETIMEOUT 00:00:05 時，第二條查詢在 v_monitor.resource_queues 排隊 5 秒後回 ERROR 3587（Queries Exceeded: Requested = 1, Free = 0）；改成 00:00:30 後同一條查詢等約 6.5 秒就拿到執行權，總耗時 14.91 秒並成功。"
---

<!--
AI Summary: 在 Vertica v25.4.0-0 單節點 testdb 實測進階資源池行為：10% 父池加 4%、3% 子池會讓 general 的 memory_size_kb 從 25,598,220 掉到 20,737,100（少 17%，子池被再扣一次）；子池總和超過父池不會報錯（實測 14% 對 10%）；query budget 等於 memory_size_kb ÷ planned_concurrency；ALTER USER ... RESOURCE POOL 需先 GRANT USAGE ON RESOURCE POOL（否則 ERROR 9662）；角色在 25.4 不能綁池（CREATE/ALTER ROLE ... RESOURCE POOL 均為語法錯誤）；池在連線時綁定，改池後舊 session 仍受舊 RUNTIMECAP 限制（ERROR 3326）；MAXCONCURRENCY=1 搭配 QUEUETIMEOUT 5 秒會產生 ERROR 3587，30 秒則排隊約 6.5 秒後成功；ROUTING RULE 只做連線導向 subcluster／load balance group，單節點 Enterprise 沒有 subcluster 可用。
AI Keywords: Vertica, resource pool, CASCADE TO, query budget, MAXCONCURRENCY, QUEUETIMEOUT, RUNTIMECAP, routing rule, 25.4
-->
<!--more-->

---

## 一、先講結論

資源池的入門文章通常停在「五個參數怎麼設」。真正會讓人踩坑的是池跟池之間的關係，以及「我改了為什麼沒生效」。這篇把本機 testdb 當白老鼠，建了五個池、兩個測試使用者，把下面六件事量出來：

1. **子池的記憶體會被扣兩次。** 建立 10% 的父池，再建 4%、3% 兩個 `CASCADE TO` 子池，`general` 的 `memory_size_kb` 從 25,598,220 掉到 20,737,100，正好是 17%（10+4+3）。父池自己仍顯示完整的 10%，子池並沒有從它身上扣。
2. **超額配置不會報錯。** 在 10% 的父池下把子池加到 14%，`CREATE RESOURCE POOL` 照樣成功，父池的 `memory_size_kb` 一點都沒變。超額只有在真的搶記憶體時才會碰撞。
3. **Query budget 是算出來的，不是設的。** 實測 `query_budget_kb = memory_size_kb ÷ planned_concurrency`：1,143,793 ÷ 6 = 190,632。`general` 另外乘 0.95（25,598,220 × 0.95 ÷ 4 = 6,079,577）。
4. **指定使用者池要先給池的 USAGE。** 直接 `ALTER USER ... RESOURCE POOL` 會回 `ERROR 9662`，HINT 明白寫著要先 `GRANT USAGE ON RESOURCE POOL`。
5. **角色不能綁池。** 25.4.0-0 的 `CREATE ROLE ... RESOURCE POOL` 與 `ALTER ROLE ... RESOURCE POOL` 都是語法錯誤，`v_catalog.roles` 也沒有 `resource_pool` 欄位。要按角色分流，只能一個使用者一個使用者設。
6. **`ROUTING RULE` 不是拿來把查詢導到池的。** 它的語法是 `ROUTE 'CIDR' TO <load balance group>`，管的是連線要落到哪個 subcluster；本機 Enterprise 單節點連 `v_catalog.subclusters` 都是 0 列，所以這一整段只能標「不適用」。

另外兩個會直接影響值班的實測結果：**池是在連線時綁定的**（改池後舊 session 仍受舊池的 `RUNTIMECAP` 限制，回 `ERROR 3326`），以及 **`MAXCONCURRENCY` 排隊失敗給的是 `ERROR 3587` 而不是「等久一點」**。

## 二、實測環境與方法

| 項目 | 值 |
|---|---|
| 版本 | Vertica Analytic Database v25.4.0-0（Community Edition） |
| 節點 | `v_testdb_node0001`，單節點，6 核心 |
| 實體記憶體 | 32,969,703,424 bytes（30.71 GiB） |
| 池的百分比基準 | 28,594,830 KB（27.27 GiB，約實體記憶體的 88.8%） |
| 既有池 | 9 個（`general`、`tm`、`sysquery`、`recovery`、`refresh`、`blobdata`、`dbd`、`jvm`、`metadata`） |
| 測試物件 | `article_lab_rp` schema、10 個自建池（部分中途刪除）、2 個測試使用者 |
| 清理 | 全部 `DROP`，`general` 回到 25,598,220 KB |

「池的百分比基準」這個數字是推出來的：`MEMORYSIZE '10%'` 建出來的池 `memory_size_kb` 是 2,859,483，反推 100% 就是 28,594,830 KB。它不等於實體記憶體，而是 Vertica 認為可分配的總量。

```sql
=> SELECT version();
 Vertica Analytic Database v25.4.0-0
=> SELECT host_name, processor_core_count, total_memory_bytes FROM v_monitor.host_resources;
 192.168.100.9 | 6 | 32969703424
=> SELECT pool_name, memory_size_kb FROM v_monitor.resource_pool_status WHERE pool_name='general';
 general | 25598220
```

## 三、父池與子池：記憶體到底從哪裡扣

### 3.1 建三個池，看 general 的反應

```sql
=> CREATE RESOURCE POOL lab_parent MEMORYSIZE '10%';
=> CREATE RESOURCE POOL lab_etl    MEMORYSIZE '4%' CASCADE TO lab_parent;
=> CREATE RESOURCE POOL lab_bi     MEMORYSIZE '3%' CASCADE TO lab_parent;
```

建完之後四個池的狀態：

```
 pool_name  | memory_size_kb | memory_size_actual_kb | max_memory_size_kb | query_budget_kb | planned_concurrency
------------+----------------+-----------------------+--------------------+-----------------+---------------------
 general    |       20737100 |              20737100 |           20737100 |         4925061 |                   4
 lab_bi     |         857844 |                857844 |           21594944 |          142974 |                   6
 lab_etl    |        1143793 |               1143793 |           21880893 |          190632 |                   6
 lab_parent |        2859483 |               2859483 |           23596583 |          476580 |                   6
```

三個數字值得停下來看：

![CASCADE 子池與 general 記憶體：宣告 10% 的父池加 4%、3% 子池，general 實際少了 17%]({{ '/assets/images/rp-cascade-memory.svg' | relative_url }}){: loading="lazy" }

- `general` 從 **25,598,220** 變成 **20,737,100**，少了 4,861,120 KB，正好是基準的 **17%**，也就是 10% + 4% + 3%。子池的 7% 被再扣了一次。
- `lab_parent` 仍然是完整的 **2,859,483 KB**（10%）。子池沒有從父池的 `memory_size_kb` 裡扣掉。
- 三個新池的 `planned_concurrency` 都是 **6**，等於 `nproc`；`general` 是 4（既有設定）。

也就是說，從 catalog 看到的結構是「父池 10%，裡面有 4% 與 3% 兩塊」，但從 `general` 的角度看，這 17% 全部被拿走了。這不是 bug，是「保證額度」的算法：每個池的 `MEMORYSIZE` 都是獨立的保留量，父池的 10% 是父池自己的，子池另外再保留。實務上的結論很簡單：**規劃池的時候，`general` 會減少的量是「父池 + 所有子池」的總和，不是只有父池。**

原本以為只有父池 10% 會被扣掉、`general` 該剩下 79.5%，量出來是 72.5%，差了 7 個百分點——正好是兩個子池。

### 3.2 超額配置：不報錯，但也不要當成沒問題

```sql
=> CREATE RESOURCE POOL lab_adhoc MEMORYSIZE '5%' CASCADE TO lab_parent;
CREATE RESOURCE POOL
```

此時四個子池合計 14%，父池只有 10%。指令成功，父池 `memory_size_kb` 仍是 2,859,483，`general` 再掉 5% 到 18,735,463。Vertica 不會在 DDL 階段擋這件事，因為子池同時用滿的機率不高；但這代表「書面上加起來不超過父池」並不是安全保證，真正遇到同時滿載時，只能靠 `PRIORITY` 與執行期搶奪來決定誰先拿到記憶體。

反過來說，如果你的子池總和本來就超過父池，那 `CASCADE TO` 的意義只剩「血緣標記」，沒有限額作用。要限額就得靠 `MAXMEMORYSIZE` 或 `MAXQUERYMEMORYSIZE`。

### 3.3 父池沒有 MEMORYSIZE 會怎樣

```sql
=> CREATE RESOURCE POOL lab_parent2 MAXMEMORYSIZE '8%';
=> CREATE RESOURCE POOL lab_child2 MEMORYSIZE '2%' CASCADE TO lab_parent2;

 pool_name  | memory_size_kb | memory_size_actual_kb | max_memory_size_kb | query_budget_kb
------------+----------------+-----------------------+--------------------+-----------------
 lab_child2 |         571896 |                571896 |           20737100 |           95316
 lab_parent2|              0 |                     0 |            2287586 |          362201
```

父池只給上限、不給保留量時，它自己是 **0**，子池那 2% 直接從 `general` 扣（`general` 又少了 571,896 KB）。這種寫法只看得到「上限」，看不到「保留」，適合「這個池不准超過 8%，但平常可以為 0」的情境；不適合當子池的父層。

### 3.4 子池只寫 CASCADE TO、不寫 MEMORYSIZE

```sql
=> CREATE RESOURCE POOL lab_child3 CASCADE TO lab_parent;

 pool_name  | memory_size_kb | max_memory_size_kb | query_budget_kb
------------+----------------+--------------------+-----------------
 lab_child3 |              0 |           20165204 |         3192824
```

保留量 0、可借到 20,165,204 KB（當時 `general` 的量），但 `query_budget_kb` 卻是 3,192,824——等於「借用上限 × 0.95 ÷ 6」。這是一個很容易誤判的地方：池的 `memory_size_kb` 是 0，不代表它的單一查詢只能拿一點點記憶體。

## 四、Query budget 與 concurrency 的算術

`query_budget_kb` 是每一條查詢在這個池裡可以「先拿走」的記憶體。實測的關係是：

| 池 | memory_size_kb | planned_concurrency | query_budget_kb | 關係 |
|---|---:|---:|---:|---|
| `lab_etl` | 1,143,793 | 6 | 190,632 | = 1,143,793 ÷ 6 |
| `lab_bi` | 857,844 | 6 | 142,974 | = 857,844 ÷ 6 |
| `lab_parent` | 2,859,483 | 6 | 476,580 | = 2,859,483 ÷ 6 |
| `general` | 25,598,220 | 4 | 6,079,577 | = 25,598,220 × 0.95 ÷ 4 |

自行建立的池是「除」；`general` 多一個 0.95 的係數。`PLANNEDCONCURRENCY AUTO` 在這台 6 核機器上解析成 6，所以 4% 的池每條查詢只有 186 MB 左右的預算——`MAXQUERYMEMORYSIZE` 沒設的時候，這就是第一道門檻。

這也解釋了為什麼「池明明有 1 GB，查詢卻說記憶體不足」：1 GB 是池的總量，單一查詢的起跑預算是 190 MB，超過就得排隊等其他人放掉，或向外借。

## 五、執行時路由：`ROUTING RULE` 不是你想的那個東西

這一節是這篇最重要的修正。很多文章（包括我自己的規劃筆記）會說「用 ROUTING RULE 依 user 或 role 把查詢導到指定池」。在本機 25.4.0-0 實測，這句話不成立。

### 5.1 先看語法

```sql
=> CREATE ROUTING RULE lab_rule_x ROUTE TO lab_pool_x ON (user = 'nobody');
ERROR 4856:  Syntax error at or near "to" at character 38
```

`ROUTE` 後面接的不是池名。正確的形式是位址區間：

```sql
=> CREATE ROUTING RULE internal_clients ROUTE '192.168.1.0/24' TO group_1;
```

目的地是 load balance group（或 subcluster），不是 resource pool。`v_catalog.routing_rules` 的欄位也只有三個：`name`、`source_address`、`destination_name`。

### 5.2 本機根本沒有 subcluster 可以導

```sql
=> SELECT count(*) FROM v_catalog.subclusters;
 0
=> CREATE LOAD BALANCE GROUP lab_lb WITH SUBCLUSTER default_subcluster FILTER '127.0.0.1/32';
ROLLBACK 9095:  Subcluster "default_subcluster" does not exist
=> CREATE ROUTING RULE lab_route ROUTE '127.0.0.1/32' TO lab_lb2;
ROLLBACK 8852:  Load Balance Group "lab_lb2" does not exist
```

Enterprise 單節點沒有 subcluster 的概念，所以連線層級的路由規則在這台是 **不適用**，不是「設錯」。同樣的指令在 eondb（3 節點 EON）就有 `default_subcluster` 可以用。25.4 也不接受 `GRANT USAGE ON ROUTING RULE`（語法錯誤），那是 26.x 的 workload routing 才有的東西。

### 5.3 真正把查詢導到池的是「使用者的池」

```sql
=> ALTER USER lab_etl_user RESOURCE POOL lab_etl;
ROLLBACK 9662:  Cannot set resource pool: user lab_etl_user lacks privileges on resource pool lab_etl
HINT:  Use: GRANT USAGE ON RESOURCE POOL lab_etl to lab_etl_user

=> GRANT USAGE ON RESOURCE POOL lab_etl TO lab_etl_user;
=> ALTER USER lab_etl_user RESOURCE POOL lab_etl;
ALTER USER
=> SELECT user_name, resource_pool FROM v_catalog.users WHERE user_name LIKE 'lab%';
 lab_etl_user | lab_etl
 lab_bi_user  | lab_bi
```

兩個測試使用者各自跑同一條查詢，`v_monitor.resource_acquisitions` 就分別記在 `lab_etl` 與 `lab_bi`：

```sql
=> SELECT pool_name, count(*) FROM v_monitor.resource_acquisitions
   WHERE pool_name LIKE 'lab%' GROUP BY 1;
 lab_bi  | 1
 lab_etl | 1
```

### 5.4 角色不能綁池

```sql
=> CREATE ROLE lab_bi_role RESOURCE POOL lab_bi;
ERROR 4856:  Syntax error at or near "RESOURCE" at character 25
=> ALTER ROLE lab_bi_role RESOURCE POOL lab_bi;
ERROR 4856:  Syntax error at or near "RESOURCE" at character 24
```

`v_catalog.roles` 也沒有 `resource_pool` 欄位。所以「用角色分流到不同池」在 25.4 只能用「角色 → 使用者 → 使用者綁池」的方式間接做，角色本身不是路由單位。

### 5.5 池是連線時綁定的

最容易被誤判的一條。我在同一條 vsql session 裡跑兩次同一條查詢，中間（從另一個連線）把使用者從 `lab_cap`（`RUNTIMECAP 3 秒`）改到 `lab_bi`（無 cap）：

```
=== Q1 before pool change
ERROR 3326:  Execution time exceeded run time cap of 00:00:03
=== Q2 after pool change
ERROR 3326:  Execution time exceeded run time cap of 00:00:03
real 0m16.030s
```

`ALTER USER` 成功、catalog 也改了，但既有 session 第二次查詢仍然被 3 秒砍掉。**改池要重連**，連線池（pgbouncer、JDBC pool）也要一起重啟，否則你會看到「已經改了但沒生效」。

## 六、排隊：MAXCONCURRENCY 與 QUEUETIMEOUT

測試池：`lab_q`，`MEMORYSIZE '4%'`、`MAXCONCURRENCY 1`、`EXECUTIONPARALLELISM 1`，查詢是一條固定 5 億列的 cross join 聚合（無 cap 時 8.5 秒）。

### 6.1 QUEUETIMEOUT 5 秒：直接失敗

兩條查詢間隔 2 秒送出，第二條在 `v_monitor.resource_queues` 排了 5 秒：

```
 pool_name | position_in_queue | priority | memory_requested_kb | statement_id
-----------+-------------------+----------+---------------------+--------------
 lab_q     |                 1 |        0 |              190632 |            1
...
ERROR 3587:  Insufficient resources to execute plan on pool lab_q
  [Timedout waiting for resource request: Request exceeds limits:
   Queries Exceeded: Requested = 1, Free = 0 (Limit = 1, Used = 1) (queueing threshold)]
B wall=5.01s
```

三個細節：`position_in_queue` 一直是 1（池裡只有它在等）；`memory_requested_kb` 是 **190,632**，正好等於 `query_budget_kb`；錯誤不是「超時」而是「資源不足」，訊息裡的 `Limit = 1, Used = 1` 就是 `MAXCONCURRENCY`。

### 6.2 QUEUETIMEOUT 30 秒：等到就進去

同一組設定只把 `QUEUETIMEOUT` 改成 `00:00:30`：

```
A wall=8.45s
B wall=14.91s
```

第二條等了約 6.5 秒（8.45 − 2 秒間隔）就拿到執行權，總耗時 14.91 秒，成功回 500,000,000。這一組對照很實用：**`QUEUETIMEOUT` 不是「最多跑多久」，是「最多等多久」**；它決定的是排隊失敗還是排隊成功。

### 6.3 MAXCONCURRENCY 2：根本不排隊

```
A wall=8.53s
B wall=8.44s
```

兩條同時跑，時間幾乎沒變（這台 6 核、`EXECUTIONPARALLELISM 1`，沒有 CPU 爭用）。所以 `MAXCONCURRENCY` 要當成「保護後端的手段」而不是「提升吞吐的手段」：放寬它會讓更多查詢同時吃記憶體，不一定更快。

### 6.4 RUNTIMECAP：3 秒一到就砍

```sql
=> CREATE RESOURCE POOL lab_cap MEMORYSIZE '2%' RUNTIMECAP '00:00:03' RUNTIMEPRIORITY LOW;
```

| 池 | 設定 | 同一條查詢的結果 |
|---|---|---|
| `lab_cap` | `RUNTIMECAP 00:00:03` | `ERROR 3326: Execution time exceeded run time cap of 00:00:03`，wall 4.01 秒 |
| `lab_etl` | 無 cap | 成功，wall 8.52 秒 |

`RUNTIMECAP` 是「護欄」，不是「優化」：它會讓查詢直接失敗，適合 adhoc 池防止有人拉一整天的報表，不適合放在 ETL 池。

附帶一個觀察：設了 `RUNTIMECAP` 的池，`v_monitor.resource_pool_status.queue_timeout_in_seconds` 讀到 **300**，但 `v_catalog.resource_pools.queuetimeout` 仍是 `00:05`。這一項我沒有再往下追，實務上判斷排隊上限請以 catalog 與實際錯誤訊息為準。

## 七、PRIORITY 與 RUNTIMEPRIORITY：兩個不同的旋鈕

`PRIORITY` 是池與池之間「誰先拿到記憶體」的權重，`RUNTIMEPRIORITY`（HIGH/MEDIUM/LOW，搭配 `RUNTIMEPRIORITYTHRESHOLD`）是查詢跑起來之後「誰先拿到 CPU」的等級。

本機既有池的設定：

```
 name    | priority | runtimepriority | maxconcurrency
---------+----------+-----------------+---------------
 sysquery|      110 | HIGH            | (null)
 recovery|      107 | MEDIUM          | 5
 tm      |      105 | MEDIUM          | 7
 refresh |      -10 | MEDIUM          | (null)
 general |        0 | MEDIUM          | (null)
```

`sysquery` 110、`tm` 105，一般池 0，`refresh` 甚至是 -10——內建池的優先級不是裝飾，`sysquery` 之所以永遠問得到東西，是因為它排在所有人前面。

`PRIORITY` 會反映在排隊紀錄上：把 `lab_q` 的 `PRIORITY` 改成 50 之後，同一條排隊查詢在 `resource_queues` 的 `priority` 欄位就變成 50：

```
 pool_name | position_in_queue | priority | memory_requested_kb
-----------+-------------------+----------+---------------------
 lab_q     |                 1 |       50 |              190632
```

我沒有做「兩個池同時搶記憶體、看誰贏」的實驗——那需要在共用機器上把記憶體刻意吃滿，風險不對等。所以這一節的結論只到「欄位語意與設定會生效」，**優先級在高爭用下的實際效果，本篇未實測**。

## 八、常見錯誤與反模式

1. **以為子池在父池裡面，所以 general 只少 10%。** 實測少 17%（10+4+3）。規劃時把「父池 + 所有子池」加起來算，不然你會在某天發現 general 只剩七成。
2. **`ALTER USER ... RESOURCE POOL` 忘了先 `GRANT USAGE ON RESOURCE POOL`。** 回 `ERROR 9662`，而且是在 ROLLBACK 裡，容易只看見「失敗」沒看見 HINT。
3. **改了池沒重連，然後說「設定沒生效」。** 同一條 session 的第二條查詢仍被舊 `RUNTIMECAP` 砍（`ERROR 3326`）。應用端的連線池要一起換。
4. **把 `ROUTING RULE` 當成 query routing。** 它是 `ROUTE 'CIDR' TO group`，導的是連線，不是查詢；單節點 Enterprise 連 subcluster 都沒有（`ERROR 9095`）。
5. **`MAXCONCURRENCY` 調大想加速。** 兩條同時跑的實測是 8.53 / 8.44 秒，跟一條跑 8.45 秒一樣；瓶頸不在併發度時，放寬只會讓記憶體壓力變大。
6. **`QUEUETIMEOUT` 當成執行上限。** 它只管等多久；要砍執行時間得用 `RUNTIMECAP`，而且砍了就是失敗，不會「跑一部分」。
7. **打錯指令還以為成功。** `ALTER POOL lab_q ...` 是語法錯誤（`ERROR 4856`）；`vsql` 多個 `-c` 只印最後一個，前一句的錯誤很容易被後一句的輸出蓋掉。

## 九、風險與建議

**現在就能做（唯讀／低風險）**

- 用 `v_monitor.resource_pool_status` 核對「宣告的 MEMORYSIZE」與「general 實際剩下多少」，差距就是被子池重複扣掉的部分。
- 用 `v_monitor.resource_queues` 看現在有誰在排隊、排第幾、要求多少記憶體；`memory_requested_kb` 與 `query_budget_kb` 對得上，就代表它卡在預算而不是卡在总量。
- 用 `v_catalog.users.resource_pool` 核對每個應用帳號到底落在哪個池；`general` 是預設值，沒特別設就是它。

**需要變更（要窗口／要核准）**

- 建池與改池都會即時改變 `general` 的可用記憶體，對線上查詢是直接影響。建議一次只加一個池，加完看 `general` 與 `resource_pool_status` 再進行下一個。
- 改使用者的池務必安排重連；對長連線的應用（JDBC pool、連線池中介）要一起重啟，否則新設定只對新連線生效。
- `RUNTIMECAP` 與 `MAXCONCURRENCY` 先用低風險的 adhoc 池試，觀察一週的 `ERROR 3326` / `ERROR 3587` 數量再決定要不要推到 ETL 池。

**清理**：本篇所有測試池、測試使用者、schema 都已刪除，`general` 回到 25,598,220 KB，`v_catalog.resource_pools` 回到 9 個。

## 參考資料

- Vertica 25.4 文件：[CREATE RESOURCE POOL](https://docs.vertica.com/25.4.x/en/sql-reference/sql-statements/database/create-resource-pool/)
- Vertica 25.4 文件：[ALTER RESOURCE POOL](https://docs.vertica.com/25.4.x/en/sql-reference/sql-statements/database/alter-resource-pool/)
- Vertica 25.4 文件：[CREATE ROUTING RULE](https://docs.vertica.com/25.4.x/en/sql-reference/sql-statements/database/create-routing-rule/)
- Vertica 25.4 文件：[Resource pool architecture](https://docs.vertica.com/25.4.x/en/admin/managing-workload/workload-management/)
- 本系列：[Vertica 資源池管理最佳實踐]({{ '/2026/06/vertica-resource-pool-best-practice/' | relative_url }})（基礎篇：五個核心參數）
