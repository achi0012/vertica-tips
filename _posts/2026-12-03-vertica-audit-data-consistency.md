---
layout: post
title: "Vertica 資料一致性驗證：AUDIT() 量的是大小，不是對錯"
date: 2026-12-03 05:00:00 +0800
categories: vertica operations
tags: [vertica, audit, consistency, checksum, hash, projection, data-integrity]
description: "AUDIT() 回的是「未壓縮資料量」的估計值，不是 checksum。本機把 20 萬筆金額全部 +1.00 之後，它仍回 6,524,010，一位不差；刪掉一列也只少 33 bytes。要證明兩份資料一致，得逐 projection 算 HASH 校驗和：20 萬列 21 ms、500 萬列 98 ms，不一致再用 EXCEPT 在 235 ms 內定位到列。"
image: /assets/images/og/vertica-audit-data-consistency-zh.png
faq:
  - q: "AUDIT() 能抓出資料損壞嗎？"
    a: "不能。AUDIT() 回的是資料量的估計值（未壓縮 raw bytes），與內容無關。本機把 orders 表 20 萬筆金額全部 +1.00 後，AUDIT 仍回 6,524,010，與改動前完全相同；它只在列數或文字寬度改變時才動，例如刪掉一列只少 33 bytes（-0.0005%）。"
  - q: "那要怎麼證明兩份 Vertica 資料完全一樣？"
    a: "逐 projection 算 sum(hash(所有欄位)::numeric) 再比對。本機 20 萬列 21 ms、500 萬列 98 ms；兩份相同資料的 checksum 都是 819,748,089,497,274,568，刪掉一列後差值剛好等於該列的 hash：4,303,276,370,117,765,932。"
  - q: "為什麼 sum(hash(...)) 會報 ERROR 4845？"
    a: "因為 hash() 回傳 64 位元整數，20 萬列的總和就超過 int64 上限。本機在 20 萬列就出現 ERROR 4845: Sum() overflowed，必須寫成 sum(hash(...)::numeric) 才不會溢位。"
  - q: "v_monitor.projection_storage.row_count 可以直接當列數用嗎？"
    a: "不行。它算的是「還沒被 mergeout 清掉的實體列」。本機 DELETE 1,000 列後 count(*) 是 199,000，兩個 projection 的 row_count 仍停在 200,000、delete_vectors 還有 4 筆，要等 purge 與 mergeout 追上才會同步。"
  - q: "25.4 還可以用 /*+projs()*/ 指定 projection 嗎？"
    a: "不行，25.4.0-0 會回 WARNING 3673 Invalid hint identifier 'projs'，大小寫都一樣。要驗單一 projection 就直接查它的名字：SELECT ... FROM article_lab_audit.orders_by_cust，EXPLAIN 會顯示 STORAGE ACCESS for orders_by_cust，證明真的讀了那個 projection。"
---

<!--
AI Summary: 在 v25.4.0-0 單節點 testdb 實測 AUDIT() 的真實語意：它回的是未壓縮資料量估計值（20 萬列 6,524,010、500 萬列 169,908,710，皆 1–2 ms），與內容無關——20 萬筆金額全部 +1.00 後數字完全不變。文章改用逐 projection 的 HASH 校驗和（20 萬列 21 ms、500 萬列 98 ms）做一致性驗證，並以 EXCEPT（235 ms）定位差異列，同時記錄 sum() 溢位、字串串接碰撞、NULL 塌成常數、metadata row_count 落後、projs hint 失效五個實測坑。
AI Keywords: Vertica, AUDIT, 資料一致性, checksum, HASH, projection, EXCEPT, dc_user_audits, delete vectors, 資料損壞
-->
<!--more-->

## 先講結論

如果你的問題是「這張表的資料有沒有壞、和另一份資料一不一致」，**`AUDIT()` 幫不上忙**。它回的是「未壓縮資料量」的估計值，寫進 `dc_user_audits`／`v_catalog.user_audits`，本質上是授權合規用的容量稽核工具，與內容對錯無關。

本機實測的三個數字就把話講完了：

- 20 萬列的 `orders` 表，AUDIT 回 **6,524,010** bytes，耗時 **1.8 ms**。
- 把 **20 萬筆金額全部 +1.00**（每一列的內容都變了），AUDIT 仍回 **6,524,010**，一位不差。
- 刪掉一列，AUDIT 從 6,524,010 變成 **6,523,977**——只少 33 bytes，佔全表 0.0005%。

要真的證明「兩份資料一樣」，能用的是這個組合：

1. **逐 projection 的 HASH 校驗和**：20 萬列 21 ms、500 萬列 98 ms，內容一改就變。
2. **EXCEPT**：checksum 不一致後，200k 對 200k 花 235 ms 直接吐出不同的那一列。
3. **count(\*)**：最便宜的列數檢查（500 萬列 4.9 ms），但只能抓「多了或少了」，抓不到「被改了」。

這篇把三層的實際輸出、成本與六個會讓校驗和騙人的坑一次寫完。**本機以非特權 OS 帳號執行，無法直接破壞 ROS 檔案，所以「單一 projection 損壞」沒有實測**；投影間的不一致改用「兩份應該相同的資料」重現，這也是實務上最常驗證的情境（升級、遷移、備份還原）。

## 實測環境

| 項目 | 值 |
|---|---|
| 資料庫 | 本機 `testdb`，Vertica Analytic Database **v25.4.0-0**，單節點 `v_testdb_node0001` |
| 測試 schema | `article_lab_audit`（結束後 `DROP SCHEMA ... CASCADE`） |
| `orders` | 20 萬列 × 5 欄，**兩個 super projection**：`orders_super`（`ORDER BY order_id`）、`orders_by_cust`（`ORDER BY cust_id, order_id`），皆 `SEGMENTED BY hash(order_id)` |
| `orders_copy` | 同結構、同一份 CSV 載入，用來製造差異 |
| `orders_big` | 500 萬列 × 5 欄，1 個 projection |
| 原始檔 | `orders` 的 CSV 10,203,215 bytes；`orders_big` 271,743,296 bytes |
| 壓縮後 | `orders_super` 2,608,488 bytes、`orders_by_cust` 3,478,274 bytes；`orders_big_super` 66,116,861 bytes |

> 所有輸出都來自 2026-12-03 這一輪實際執行，數字沒有沿用任何先前的文章或系列清單。

## 一、AUDIT() 回的是「大小」，不是「對錯」

### 語法與三種粒度

25.4 的 `audit` 有 6 個重載（`\df audit`），共同結構是「實體 + 粒度 + 誤差容許 + 信心水準」：

```sql
=> SELECT audit('article_lab_audit.orders');
   audit
-----------
   6524010
(1 row)
Time: First fetch (1 row): 1.805 ms.
```

指定 schema、要求逐表回報時，它不會把數字直接印出來，而是叫你去查系統表：

```sql
=> SELECT audit('article_lab_audit','TABLE');
                          audit
-------------------------------------------------------------------------
 See table sizes in v_catalog.user_audits for schema article_lab_audit
(1 row)
```

物件不存在時，錯誤訊息會順便把整份用法印出來，這點比多數 Vertica 函式友善：

```sql
=> SELECT audit('article_lab_audit.no_such_table');
ERROR 4656:  Schema, table, or projection "article_lab_audit.no_such_table" does not exist.
```

### 結果寫進 dc_user_audits

真正的欄位在這裡（節錄）：

```sql
=> SELECT audited_object_name, object_type, size_bytes, used_sampling,
          sample_count, error_tolerance_percent,
          confidence_interval_lower_bound_bytes AS ci_low,
          confidence_interval_upper_bound_bytes  AS ci_high
   FROM dc_user_audits
   WHERE audited_schema_name = 'article_lab_audit'
   ORDER BY audit_start_timestamp;

 audited_object_name | object_type | size_bytes | used_sampling | sample_count | error_tolerance_percent | ci_low  | ci_high
---------------------+-------------+------------+---------------+--------------+-------------------------+---------+---------
 orders              |           4 |    6524010 | f             |            0 |                       5 | 6524010 | 6524010
 orders_by_cust      |           5 |    6524010 | f             |            0 |                       5 | 6524010 | 6524010
```

兩個細節值得記：

- **`object_type` 在本機是數字**：表是 `4`、projection 是 `5`。`v_catalog.user_audits` 是同一份資料的公開檢視，本機兩邊都是 10 列。
- **`used_sampling = f`、`sample_count = 0`、上下界等於估計值**：這幾張表小到沒有觸發抽樣，回的是精確值。把 `error tolerance` 從 5 改成 0.01（單位是百分比，也就是 0.01%）結果一模一樣，因為根本沒抽樣。

### 成本：500 萬列 1.3 ms

```sql
=> SELECT audit('article_lab_audit.orders_big');
   audit
------------
  169908710
(1 row)
Time: First fetch (1 row): 1.326 ms.
```

500 萬列、66 MB 壓縮資料，1.3 ms 回應——這個速度不可能掃過資料，它是從 catalog 與 storage 的中繼資料推算的。換算下來 33.98 bytes/列（20 萬列那張是 32.62），與 CSV 的 51–54 bytes/列相比，符合官方說的「以文字格式估算、不含分隔符」。

也因為是估計值，**不要拿 AUDIT 的數字去對 `projection_storage.used_bytes`**：6,524,010（raw）對 2,608,488（壓縮後）是 2.50 倍，對 `orders_by_cust` 的 3,478,274 則是 1.88 倍。同一份資料、不同 projection，壓縮率不一樣，AUDIT 只有一個數字。

### 全庫 audit('') 不要隨手跑

這一點我踩到了：對 71 GB 的 `testdb` 直接下 `SELECT audit('');`，**180 秒沒有回應，`dc_user_audits` 也沒有新增任何一列**，最後只能把 session 關掉。

```sql
=> SELECT audit('');
[Command timed out after 180s]
```

官方文件寫得很清楚：資料庫層級的稽核會對所有物件抽樣，`error tolerance` 設 0 更是「把全部資料 dump 成 raw 格式」的重運算。要量全庫請排離峰、並且先用 schema 粒度分批。

順帶一提，官方的 `admintools -t license_audit` 內部執行的就是這幾句：`select audit('')`、`select audit_flex('')`、`select * from v_catalog.license_audits`、`select * from v_catalog.user_audits`。也就是說，`dc_user_audits` 從頭到尾都是「合規申報」的帳本；把它當成資料健康檢查，會直接誤解它的用途。

## 二、三個實測，證明它抓不到損壞

### 1. 同一張表的兩個 projection，AUDIT 回同一個數字

```sql
=> SELECT audit('article_lab_audit.orders');           -- 6,524,010
=> SELECT audit('article_lab_audit.orders_by_cust');   -- 6,524,010
```

官方文件明講「出現在多個 projection 的資料只算一次」，所以 AUDIT 從結構上就不可能拿來比對 projection 之間是否一致。

### 2. 刪掉一列，只少 33 bytes

```sql
=> DELETE FROM article_lab_audit.orders_copy WHERE order_id = 12345;
=> SELECT audit('article_lab_audit.orders');        -- 6,524,010
=> SELECT audit('article_lab_audit.orders_copy');   -- 6,523,977
```

33 bytes 是「這一列的文字寬度」，不是「這一列不見了」的訊號。20 萬列裡少 1 列，等於 0.0005% 的變化，任何以百分比告警的監控都不會叫。官方文件把估算方式寫得很清楚：多數型別「以匯出成文字後的長度計算」，時間欄位算 19 bytes、數值每個位數與小數點各算 1 byte。所以 AUDIT 只對「列數 × 平均文字寬度」敏感，對「這 33 bytes 的內容是什麼」完全無感。

### 3. 20 萬筆金額全部 +1.00，數字完全不動

這是決定性的一組：

```sql
=> UPDATE article_lab_audit.orders_copy SET amount = amount + 1.00;
=> SELECT audit('article_lab_audit.orders');        -- 6,524,010
=> SELECT audit('article_lab_audit.orders_copy');   -- 6,524,010
```

20 萬列的 `amount` 全部被改掉，AUDIT 一位不差。只改一列 `+0.01` 時是 6,524,009（少 1 byte），改動幅度小到與雜訊無異。

結論很直接：**AUDIT 量的是「這份資料印出來會多大」，不是「這份資料對不對」**。它適合三件事——授權容量申報、壓縮率與成長趨勢、以及「這張表突然大了 3 倍」這種容量異常；不適合任何一種正確性驗證。

## 三、真正的一致性驗證：逐 projection 的 HASH 校驗和

做法只有一句話：對同一組欄位算 `sum(hash(...))`，兩邊比對。

### 先解決「怎麼指定 projection」

多數人第一個想到的是 `/*+projs('...')*/` hint，**在 25.4.0-0 已經失效**：

```sql
=> SELECT /*+projs('article_lab_audit.orders_by_cust')*/ count(*)
   FROM article_lab_audit.orders;
WARNING 3673:  Invalid hint identifier 'projs'
```

大小寫、加不加引號都一樣，EXPLAIN 顯示它照樣選 `orders_super`。要驗單一 projection，直接查 projection 的名字，優化器會綁定到它：

```sql
=> EXPLAIN SELECT count(*), sum(hash(order_id, cust_id, order_ts, amount, note)::numeric)
   FROM article_lab_audit.orders_by_cust;
...
 | +---> STORAGE ACCESS for orders_by_cust [Cost: 3K, Rows: 10K (NO STATISTICS)] (PATH ID: 2)
 | |      Projection: article_lab_audit.orders_by_cust
```

這件事順便回答了另一個常見誤解：**projection 是可以直接查的**，而且查的就是它，不會被改寫回錨定的表。

### 基準：兩個 projection 的 checksum 相同

```sql
=> SELECT 'orders_super' AS proj, count(*) AS rows,
          sum(hash(order_id, cust_id, order_ts, amount, note)::numeric) AS checksum
   FROM article_lab_audit.orders_super
   UNION ALL
   SELECT 'orders_by_cust', count(*),
          sum(hash(order_id, cust_id, order_ts, amount, note)::numeric)
   FROM article_lab_audit.orders_by_cust;

      proj      |  rows  |      checksum
----------------+--------+---------------------
 orders_super   | 200000 | 819748089497274568
 orders_by_cust | 200000 | 819748089497274568
```

同一份資料、不同排序與分段，checksum 相同；整段查詢 60 ms（單一 projection 21 ms）。這就是「兩個 projection 內容一致」的實證，而且不需要任何特權。

值得注意的是：checksum 用的是聚合，與 projection 的排序鍵、分段方式、編碼都無關，所以兩個 `ORDER BY` 完全不同的 projection 會得到同一個 819,748,089,497,274,568。這是它的優點（只比內容），也是它的限制（不會告訴你哪一個 projection 比較快，那是 `EXPLAIN` 的工作）。

### 單列被改：count 一樣、AUDIT 一樣、checksum 不同

```sql
=> UPDATE article_lab_audit.orders_copy SET amount = amount + 0.01 WHERE order_id = 777;

=> SELECT 'source' AS t, count(*), sum(hash(order_id, cust_id, order_ts, amount, note)::numeric)
   FROM article_lab_audit.orders
   UNION ALL
   SELECT 'copy_one_row_changed', count(*), sum(hash(order_id, cust_id, order_ts, amount, note)::numeric)
   FROM article_lab_audit.orders_copy;

          t           |  rows  |      checksum
----------------------+--------+----------------------
 source               | 200000 |  819748089497274568
 copy_one_row_changed | 200000 | 3252627271192465970
```

- `count(*)`：200,000 對 200,000，**一樣**。
- `AUDIT()`：6,524,010 對 6,524,009，**差 1 byte**，等於沒訊號。
- `checksum`：819,748,089,497,274,568 對 3,252,627,271,192,465,970，**完全不同**。

連差值都對得上——這就是校驗和比 count 強的地方，也是它比 AUDIT 唯一有用的地方：

```sql
 delta                |  expected_delta
----------------------+---------------------
 -2432879181695191402 | 2432879181695191402
```

（符號相反是因為我用「來源 − 複本」算，`expected_delta` 是「新列 − 舊列」。絕對值 2,432,879,181,695,191,402 完全相同。）

同樣的手法換成「少一列」：差值 **4,303,276,370,117,765,932** 恰好等於 `order_id = 12345` 那一列的 `hash(...)`。單列差異的情境下，checksum 的差值本身就是一組指紋。

## 四、成本對照

同一天、同一台機器、同一批資料量出來的實測值：

| 檢查 | 20 萬列 | 500 萬列 | 讀什麼 | 能回答什麼 |
|---|---|---|---|---|
| `AUDIT()` | 1.8 ms | 1.3 ms | catalog／storage 中繼資料 | 資料量（容量、成長） |
| `projection_storage.row_count` | 26–32 ms | — | 中繼資料，**落後 mergeout** | 實體列數，不能當即時真相 |
| `count(*)` | 2.9 ms | 4.9 ms | 只讀列數 | 多了或少了 |
| `count(欄位)` | — | 7.2 ms | 需讀該欄 | 同上，且排除 NULL |
| `sum(hash(...)::numeric)` | 21 ms | 98 ms | 全部欄位 | 內容是否相同 |
| `EXCEPT` | 235 ms | — | 兩邊全部欄位 | 哪幾列不同 |

兩個實務結論：

- **校驗和很便宜**。500 萬列 98 ms，等於每百萬列約 20 ms；就算是 10 億列的表，全表 checksum 也是 20 秒等級，比 `COPY` 一次或跑一次 backup 便宜太多。
- **不要每次全表跑**。加上時間範圍只驗最新分區，本機 `orders_big` 的 1 月分區 250,670 列只要 **16.3 ms**（約全表的 5%）。這也是多數團隊實際的做法：歷史分區驗過就凍結，每天只驗昨天那一段。

## 五、驗一次不難，難的是每天驗

一致性檢查真正的成本不在單次查詢，而在「有沒有人每天看」。本機數字換算下來：每百萬列約 20 ms，10 億列的表全表 checksum 約 20 秒。這個量級可以每天跑，但先想清楚三件事：

- **驗什麼**：只驗「還會變」的分區。已封存的歷史分區驗過一次就標記 frozen，之後只驗新增的那一段。
- **跟什麼比**：checksum 沒有絕對的正確值，一定要有第二份可比對象——升級前的快照表、備份還原出來的表、來源系統匯出的抽樣檔。單獨一個 checksum 數字的意義是零。
- **錯了怎麼辦**：先確認哪一邊是對的，再決定重載分區或重建 projection。順序顛倒，你會用錯的資料蓋掉對的資料，最後兩邊都不對。

| 時機 | 該不該驗 | 理由 |
|---|---|---|
| 剛 COPY 完 | 不必 | 只有一份資料，沒有可比對象；該驗的是列的數量與 reject 檔 |
| 版本升級前後 | 必驗 | 升級會重建 projection，先存 baseline 才有得比 |
| 遷移／備份還原後 | 必驗 | 跨環境最容易出現編碼、時區、NULL 的靜默差異 |
| 大批 UPDATE／DELETE 後 | 建議 | delete vector 與 mergeout 會讓 metadata 與實際列數不同步 |
| 節點故障恢復後 | 必驗 | 要確認補回的資料與其他節點一致 |

這張表比函式本身重要。多數「資料壞掉」的災難不是缺工具，而是缺一個在正確時間點留下的 baseline 可以比。

## 六、不一致時怎麼追

順序不要顛倒，否則會在最貴的步驟上來回：

1. **先比 count**。抓不到「被改」，但 5 ms 就能排除「整批沒載進去」。
2. **再比 checksum**。不同才繼續，這一步決定「有沒有問題」。
3. **用 EXCEPT 定位**。本機 200k 對 200k 花 235 ms，直接吐出缺少的那一列：

```sql
=> SELECT order_id, cust_id, order_ts, amount, note
   FROM article_lab_audit.orders
   EXCEPT
   SELECT order_id, cust_id, order_ts, amount, note
   FROM article_lab_audit.orders_copy
   ORDER BY order_id LIMIT 10;

 order_id | cust_id |      order_ts       | amount |     note
----------+---------+---------------------+--------+-------------
    12345 |      56 | 2026-04-22 10:45:00 | 568.65 | order-012345
```

4. **縮小範圍**。把分區條件加上去，一次只驗一個月，重複 1–3 步，把問題釘到單一 partition。

如果 EXCEPT 回傳幾十萬列，通常不是「壞掉」而是「本來就不該拿來比」：來源與目的被過濾條件、時區轉換或 `NULL` 處理過。先確認兩邊定義的是同一組列，再談一致性。

## 七、六個會讓校驗和騙人的坑

### 1. `sum(hash(...))` 會溢位

`hash()` 回傳 64 位元整數，20 萬列的總和就爆了：

```sql
=> SELECT count(*), sum(hash(order_id, cust_id, order_ts, amount, note))
   FROM article_lab_audit.orders;
ERROR 4845:  Sum() overflowed
HINT:  Try sum_float() instead
```

一定要 `::numeric`。官方的 HINT 建議 `sum_float()`，但浮點數會失去精確比對的意義，不要用。

### 2. 用 `||` 串接欄位會碰撞

```sql
=> SELECT hash('ab'||'c') AS c1, hash('a'||'bc') AS c2,
          hash('ab','c')  AS m1, hash('a','bc')  AS m2;

        c1         |        c2         |         m1          |         m2
-------------------+-------------------+---------------------+---------------------
 1193732203864995963 | 1193732203864995963 | 3133126018805683080 | 1240203155909359659
```

`c1 = c2`：`('ab','c')` 與 `('a','bc')` 在串接後是同一個字串，checksum 當然一樣。改用多參數 `hash(a, b, ...)`，它會把參數邊界算進去。

### 3. 串接遇到 NULL，整列塌成同一個常數

```sql
=> SELECT hash('a'||NULL) AS concat_null, hash(NULL) AS null_alone;

   concat_null     |   null_alone
-------------------+---------------------
 1782799874601786468 | 1782799874601786468
```

`NULL` 參與串接的結果是 `NULL`，`hash(NULL)` 又是一個固定值——所有含 `NULL` 的列都會貢獻同一個常數，等於在校驗和裡「糊成一片」。多參數版本沒這個問題（`hash('a', NULL)` = 8,539,909,132,412,836,689），因為位置與 NULL 都進入了雜湊。

### 4. metadata 的 `row_count` 落後於 DELETE

```sql
=> DELETE FROM article_lab_audit.orders WHERE order_id <= 1000;
=> SELECT count(*) FROM article_lab_audit.orders;              -- 199000
=> SELECT projection_name, row_count FROM v_monitor.projection_storage
   WHERE projection_schema='article_lab_audit' AND anchor_table_name='orders';

 projection_name | row_count
-----------------+-----------
 orders_by_cust  |    200000
 orders_super    |    200000
```

`row_count` 算的是「還沒被 mergeout 清掉的實體列」。等了 45 秒、手動送出 `DO_TM_TASK('mergeout', ...)` 再等 5 秒，兩個 projection 仍是 200,000，`delete_vectors` 仍有 4 筆。**要即時真相就用 `count(*)`，不要用 metadata。**

### 5. 你以為在比 projection，其實在比同一份資料

`/*+projs()*/` 失效（WARNING 3673）只是其中一種。更常見的是查了兩次「同一張表」，兩次都被優化器導到同一個 projection，於是得到「完全一致」的假安心。解法只有一個：**直接查 projection 名稱，並用 EXPLAIN 確認 `STORAGE ACCESS` 指到你要的那一個**。

### 6. 只比 count 就宣布一致

本機那一列被改的實驗就是反例：`count(*)` 兩邊都是 200,000，AUDIT 只差 1 byte，只有 checksum 從 819,748,089,497,274,568 變成 3,252,627,271,192,465,970。**count 相同只證明「列數一樣」，不證明「資料一樣」**。反過來，count 不同時 checksum 一定不同，所以 count 適合當第一道便宜的篩子，不適合當結論。

## 八、排程化：每天驗最新分區

把「昨天的分區」算成一個數字存起來，歷史就變成可回溯的軌跡。示意（未在本機建立排程，僅列出可執行的 SQL 形狀）：

```sql
CREATE TABLE IF NOT EXISTS article_lab_audit.checksum_history (
  check_date date,
  table_name varchar(128),
  partition_lo timestamp,
  row_count int,
  checksum numeric(38,0),
  checked_at timestamptz DEFAULT now()
);

INSERT INTO article_lab_audit.checksum_history
  (check_date, table_name, partition_lo, row_count, checksum)
SELECT current_date, 'orders_big', '2026-01-01',
       count(*), sum(hash(order_id, cust_id, order_ts, amount, note)::numeric)
FROM article_lab_audit.orders_big
WHERE order_ts >= '2026-01-01' AND order_ts < '2026-02-01';
```

三個原則：

- **只驗會變的分區**。歷史分區驗過一次就標記凍結，之後只驗新增的那一段。
- **同時存 count 與 checksum**。只有 checksum 看不出「是少了還是改了」，兩個一起存，事後判讀快很多。
- **保留原始檔的 checksum**。CSV 落地時算一次 `md5sum`，入庫後算一次 SQL checksum，兩邊都留，才能分辨「檔案本身就錯」與「載入過程出錯」。

## 八、風險與建議

**現在就能做（唯讀、低風險）**

- 對懷疑的表跑 `count(*)` 與 `sum(hash(...)::numeric)`：只讀，成本 20 萬列 21 ms。
- 用 `EXCEPT` 比對兩份資料：記得先加 `LIMIT`，避免一次吐出百萬列。
- 用 `AUDIT()` 做容量趨勢，寫進 `user_audits` 當歷史；**不要**拿它當正確性告警。

**需要窗口或核准**

- 在大表上跑全表 checksum（10 億列約 20 秒等級的掃描）——離峰執行，並確認 resource pool 不會擠壓線上查詢。
- 建立 `checksum_history` 之類的長期表，需要 schema 與保留政策。
- 任何「修復」動作（重建 projection、重新載入分區）都要先確認**哪一邊才是對的**；一致性檢查只告訴你不同，不會告訴你誰錯。

**一句話總結**：`AUDIT()` 回答「這份資料多大」，`count(*)` 回答「幾列」，`hash` 校驗和回答「一不一樣」，`EXCEPT` 回答「哪裡不一樣」。把這四件事分清楚，才不會在半夜盯著一個沒變的數字，以為資料沒事。

## 九、本篇未實測的部分

照實寫清楚，避免讀者把推論當成測過：

- **單一 projection 損壞**：本機以非特權 OS 帳號執行，`/opt/data/testdb` 屬 `dbadmin`，無法直接改寫 ROS 檔；Vertica 也不接受帶 `WHERE` 的投影（`ERROR 5600: Invalid predicate in projection-select`），所以做不出「同一張表、兩個 projection、列數不同」的合法狀態。這一項以兩份獨立資料重現，並在文中標明。
- **全庫 `audit('')`**：180 秒未完成，沒有取得數字，只記錄「沒有新增任何稽核列」。
- **抽樣行為**：本機 20 萬與 500 萬列兩張表都是 `used_sampling = f`，沒有觀察到抽樣與誤差區間，因此 `error tolerance` 的效果只用文件說明，沒有實測數據。
- **多節點**：單節點環境驗不到「跨節點 checksum 是否一致」，那一半要靠 EON 或 Enterprise 多節點叢集。

## 參考資料

- [AUDIT（Vertica 25.4.x SQL Reference）](https://docs.vertica.com/25.4.x/en/sql-reference/functions/management-functions/license-functions/audit/)
- [Auditing database size（25.4.x）](https://docs.vertica.com/25.4.x/en/admin/managing-licenses/auditing-db-size/)
- [USER_AUDITS 系統表（25.4.x）](https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-catalog-schema/user-audits/)
- [HASH 函式（25.4.x）](https://docs.vertica.com/25.4.x/en/sql-reference/functions/mathematical-functions/hash/)

![一致性驗證四層：AUDIT 只量大小、count(*) 只看列數、HASH 校驗和抓得到內容差異、EXCEPT 定位到列]({{ '/assets/images/audit-consistency-layers.svg' | relative_url }}){: loading="lazy" }
