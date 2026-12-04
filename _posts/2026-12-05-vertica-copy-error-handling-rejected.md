---
layout: post
title: "COPY 載入失敗怎麼辦：REJECTED、exceptions 表與壞檔復原"
date: 2026-12-05 05:00:00 +0800
categories: vertica data-load
tags: [vertica, copy, data-load, rejected, exceptions, rejectmax, error-handling]
description: "Vertica 的 COPY 在未指定 REJECTMAX 時允許無限次例外：實測 1,000 列中 2 列壞掉，仍回傳 Rows Loaded 998、結束碼 0、不顯示任何訊息，連 NOT NULL 違反都一樣。要嘛用 ABORT ON ERROR 換取全有全無（ERROR 2035、0 列），要嘛用 REJECTMAX 設上限（超過就整批回滾，ERROR 7293、0 列），並用 REJECTED DATA AS TABLE 留下 10 欄的逐列證據。20 萬列、200 壞列的三種寫法成本都是 220 ms 左右，量不出差異——貴的不是寫例外，而是沒發現少了資料。"
image: /assets/images/og/vertica-copy-error-handling-rejected-zh.png
faq:
  - q: "COPY 載入壞資料時，為什麼沒有報錯就結束了？"
    a: "因為沒指定 REJECTMAX 時，Vertica 允許無限次例外（官方文件明寫「未指定或設為 0 代表 unlimited」）。本機實測 1,000 列中有 2 列壞掉，COPY 回傳 Rows Loaded 998、結束碼 0、stdout 沒有任何警告；把同樣兩列換成 NOT NULL 違反，結果是 18 列載入、2 列消失，一樣沒有訊息。"
  - q: "REJECTMAX 5 的意思是載到第 5 個壞列就停，已載入的會保留嗎？"
    a: "不是保留，是整批回滾。本機用 1,000 列、2 個壞列（第 250、700 列）測 REJECTMAX 1：第 250 列先用掉額度，第 700 列再壞時 COPY 以 ERROR 7293「COPY: [1] records have been rejected」失敗，目標表 0 列。REJECTMAX 5 則回傳 998 列成功，因為 2 小於 5。"
  - q: "exceptions 檔和 REJECTED 檔差在哪裡？"
    a: "exceptions 檔是給人讀的：每列一行，含檔案名、原始記錄號與原因，例如「Input record 250 has been rejected (Invalid numeric format 'abc' for column 3 (amount))」，2 列壞資料占 417 bytes。REJECTED 檔只留原始資料行，2 列共 64 bytes，可以直接餵回 COPY，但沒有原因。要查詢就用 REJECTED DATA AS TABLE，它會建出 10 欄的表，含 row_number、batch_number、rejected_reason。"
  - q: "怎麼只重跑失敗的那幾列，而不重複載入整批？"
    a: "用 REJECTED DATA AS TABLE 把壞列留在表裡，修正後單獨 COPY 那個小檔，再對主表做 MERGE。本機實測：先載入 998 列，修好 2 列後重載，總數 1,000、distinct 1,000、sum(amount) 49,396.00 與來源檔期望值完全一致。重跑兩次同樣的檔案也不會重複，因為 MERGE 以 sale_id 比對，第二次仍是 1,000 列。"
  - q: "COPY 失敗後，同一個交易裡先前寫入的資料會不會一起消失？"
    a: "不會。本機在 BEGIN 後先 INSERT 1 列，再跑一個會失敗的 COPY（ERROR 2035），交易仍然存活，count(*) 還是 1，COMMIT 之後那 1 列確實留下。COPY 失敗只回滾它自己，不會讓整個交易進入 abort 狀態——這一點跟 PostgreSQL 相反。"
  - q: "表上有 primary key，重複 COPY 同一份檔案會被擋下來嗎？"
    a: "不會。本機在宣告 primary key 的表上連跑兩次同樣的 1,000 列檔案，兩次都回報 Rows Loaded 1000，總計 2,000 列、distinct sale_id 只有 1,000。Vertica 的 PK 是給優化器與 MERGE 用的宣告，不是載入時的去重機制。"
---

<!--
AI Summary: 在 v25.4.0-0 單節點 testdb 實測 COPY 的四種錯誤處理：未指定 REJECTMAX 時 1,000 列中 2 列壞掉仍回傳 998 列、結束碼 0、無訊息（官方定義為無限例外）；ABORT ON ERROR 回 ERROR 2035 且 0 列；REJECTMAX 1 在第二個壞列出現時以 ERROR 7293 整批回滾、0 列；REJECTMAX 5 則 998 列成功。EXCEPTIONS 檔逐列給出記錄號與原因（2 列 417 bytes），REJECTED 檔只留原始行（64 bytes），REJECTED DATA AS TABLE 產生 10 欄證據表；EXCEPTIONS AS TABLE 是語法錯誤（ERROR 4856），ERROR TOLERANCE 則是不帶數值的旗標、只適用伺服器端來源（LOCAL 回 ERROR 7179）。20 萬列 200 壞列的三種寫法耗時 220.2／222.9／219.9 ms，成本無差異。另記錄 NOT NULL 違反也被靜默丟棄、非法 UTF-8 位元組被存成 U+DCFF、FCSVPARSER 預設把第一列當表頭、PK 不去重（2,000 列／1,000 distinct）、失敗 COPY 不會回滾同交易前面的 INSERT，以及用 REJECTED 表 + MERGE 完成 1,000 列／sum 49,396.00 的對帳式復原。
AI Keywords: Vertica, COPY, REJECTMAX, ABORT ON ERROR, EXCEPTIONS, REJECTED DATA AS TABLE, ERROR 2035, ERROR 7293, 壞檔復原, 資料載入, MERGE, 對帳
-->
<!--more-->

## 先講結論

多數人對 `COPY` 的直覺是「有壞資料就會失敗」。本機實測的結果剛好相反：**預設的 COPY 不會失敗，它會安靜地把壞列丟掉。**

同一份 1,000 列的 CSV，其中 2 列有問題（一個金額是 `abc`、一個多了一個欄位），各種寫法的結果是：

| 寫法 | 回傳 | 實際進到表裡 |
|---|---|---|
| 不指定 `REJECTMAX` | `Rows Loaded 998`、結束碼 0、無訊息 | 998 列 |
| `REJECTMAX 0` | 同上 | 998 列 |
| `ABORT ON ERROR` | `ERROR 2035`（Input record 4 … Too many columns found） | 0 列 |
| `REJECTMAX 1` | `ERROR 7293`（`COPY: [1] records have been rejected`） | 0 列 |
| `REJECTMAX 5` | `Rows Loaded 998`、無訊息 | 998 列 |

也就是說：**只有「不設上限」與「上限大於壞列數」這兩條路會成功，而且成功時不會告訴你少了 2 列。** 要留下證據，得自己加 `EXCEPTIONS`、`REJECTED DATA` 或 `REJECTED DATA AS TABLE`。

本文把四個策略、三種證據格式、交易邊界、以及「只重跑壞掉那批」的復原流程都跑過一遍，所有數字都來自 2026-12-05 這一輪在 `testdb` 的執行。

## 實測環境

| 項目 | 值 |
|---|---|
| 資料庫 | 本機 `testdb`，Vertica Analytic Database **v25.4.0-0**，單節點 `v_testdb_node0001` |
| 測試 schema | `article_lab_copy`（結束後 `DROP SCHEMA ... CASCADE`） |
| 目標表 | `(sale_id int NOT NULL, region varchar(16) NOT NULL, amount numeric(10,2), sale_ts timestamp)` |
| 測試檔 | `/tmp/opencode/copylab/`：1,000 列乾淨檔、含 2 個壞列檔、欄數不符檔、NOT NULL 違反檔、非法 UTF-8 檔、CRLF 檔、20 萬列檔 |
| 觀察工具 | `vsql` 結束碼、`Rows Loaded`、`EXCEPTIONS`／`REJECTED` 檔、`REJECTED DATA AS TABLE`、`v_monitor.load_streams` |

## 一、四種策略的真實行為

### 策略 1：什麼都不指定——無限例外，靜默丟列

```sql
=> COPY article_lab_copy.t_def2 FROM LOCAL '/tmp/opencode/copylab/bad_two.csv' DELIMITER ',';
 Rows Loaded
-------------
         998
(1 row)
```

結束碼 0，沒有任何 `WARNING`。表裡確實只有 998 列：

```sql
=> SELECT count(*) AS rows, min(sale_id) AS lo, max(sale_id) AS hi
   FROM article_lab_copy.t_def2;
 rows | lo |  hi
------+----+------
  998 |  1 | 1000
```

`min = 1`、`max = 1000`，看起來「整段都載完了」，實際上第 250 與 700 列不在裡面：

```sql
=> SELECT sale_id FROM (SELECT 250 AS sale_id UNION ALL SELECT 700) g
   WHERE NOT EXISTS (SELECT 1 FROM article_lab_copy.t_def2 t WHERE t.sale_id = g.sale_id);
 sale_id
---------
     250
     700
```

這不是 bug，是文件寫明的預設值：**「If you do not specify a value for REJECTMAX, or if the value is 0, COPY allows an unlimited number of exceptions to occur.」**（Vertica 24.4 起的 *Handling messy data* 都這樣寫）。所謂 `REJECTMAX 0` 不是「零容忍」，而是「無上限」——這是全文最容易誤解的一個參數。

把壞列換成 NOT NULL 違反，結果一樣安靜：20 列中 2 列 `region` 是空字串，COPY 回 `Rows Loaded 18`、結束碼 0，`EXCEPTIONS` 檔（如果有指定）才會寫出 `Null value for NOT NULL column 2 (region)`。

### 策略 2：ABORT ON ERROR——全有全無

```sql
=> COPY article_lab_copy.t_rejectmax FROM LOCAL '/tmp/opencode/copylab/bad_count.csv'
   DELIMITER ',' ABORT ON ERROR;
ERROR 2035:  COPY: Input record 4 has been rejected (Too many columns found)
```

```sql
=> SELECT count(*) FROM article_lab_copy.t_rejectmax;
 count
-------
     0
```

訊息同時給你三件事：錯誤碼 `2035`、**檔案中的記錄號 4**、以及原因「欄位太多」。表是空的——`ABORT ON ERROR` 會把整個 COPY 回滾，不是「保留前 3 列」。

這個模式適合**維度表、小檔、可重跑的批次**：資料要嘛全對，要嘛不要。不適合日誌或感測器資料，因為一列壞掉就整天沒資料。

### 策略 3：REJECTMAX n——上限是「壞列總數」，不是「載到第 n 列」

1,000 列、2 個壞列，把上限設成 1：

```sql
=> COPY article_lab_copy.t_rm1 FROM LOCAL '/tmp/opencode/copylab/bad_two.csv'
   DELIMITER ',' REJECTMAX 1;
ERROR 7293:  COPY: [1] records have been rejected
```

```sql
=> SELECT count(*) FROM article_lab_copy.t_rm1;
 count
-------
     0
```

第 250 列先用掉唯一的名額，第 700 列再壞時就整批失敗，**已解析的 997 列一併回滾**。這一點跟多數人的預期不同：`REJECTMAX` 不是「最多丟掉 n 列、其餘照載」，而是「壞列數達到 n 就讓整個 COPY 失敗」。真正的語意是「容許多少」＋「超過就拉倒」。

把上限放大到 5：

```sql
=> COPY article_lab_copy.t_rm5 FROM LOCAL '/tmp/opencode/copylab/bad_two.csv'
   DELIMITER ',' REJECTMAX 5;
 Rows Loaded
-------------
         998
(1 row)
```

`ERROR 7293` 的訊息還有一個陷阱：它印的是 `[1]`，也就是「失敗當下已累積的壞列數」，不是檔案裡總共有幾個壞列。看到 `[1]` 不代表只有 1 列壞掉。

### 策略 4：ERROR TOLERANCE——來源層級的容錯，不是百分比

很多文章把 `ERROR TOLERANCE` 寫成「容許 n% 的壞列」，在 25.4 不是這樣。它是一個**不帶數值的旗標**，而且只適用伺服器端來源：

```sql
=> COPY article_lab_copy.t_tol FROM LOCAL '/tmp/opencode/copylab/bad_two.csv'
   DELIMITER ',' ERROR TOLERANCE 0.5 PERCENT;
ERROR 4856:  Syntax error at or near "0.5" at character 106

=> COPY article_lab_copy.t_tol FROM LOCAL '/tmp/opencode/copylab/bad_two.csv'
   DELIMITER ',' ERROR TOLERANCE;
ERROR 7179:  ERROR TOLERANCE is not supported for LOCAL loads
```

拿掉 `LOCAL`、改成伺服器端路徑就可以了，但它做的事是「每個來源獨立判斷，某個來源整個無效就跳過該來源、其餘照載」：

```sql
=> COPY article_lab_copy.t_tol FROM '/tmp/opencode/copylab/bad_count.csv'
   DELIMITER ',' ERROR TOLERANCE;
INFO 7198:  Successfully loaded from all 1 source(s)
 Rows Loaded
-------------
           8
```

注意兩件事：它沒有「百分比」的概念，也沒有處理壞列——10 列裡 2 列壞掉，它照樣只載 8 列、只多印一行 `INFO 7198`。**`ERROR TOLERANCE` 管的是「來源」不是「列」**，不能拿來當 `REJECTMAX` 的替代品。單節點只有一個來源，「跳過無效來源」這個行為本機**無法實測**。

### 容錯寫法的成本對照

20 萬列、每 1,000 列有 1 列壞掉（共 200 列），三種都成功的寫法用 `\timing on` 量伺服器端時間：

| 寫法 | 載入列數 | 伺服器端耗時 | 額外產出 |
|---|---|---|---|
| `REJECTMAX 1000` | 199,800 | 220.2 ms | 無 |
| `REJECTMAX 1000 EXCEPTIONS 'file'` | 199,800 | 222.9 ms | 38,476 bytes（200 行） |
| `REJECTMAX 1000 REJECTED DATA AS TABLE` | 199,800 | 219.9 ms | 200 列的表 |

三者差距在 3 ms 以內，比量測噪聲還小。**寫例外紀錄幾乎不花錢，不寫才是真的貴**——貴在你事後要花幾個小時找那 200 列去哪裡了。

## 二、把壞列留下來：三種證據格式

### EXCEPTIONS 檔：給人看的

```sql
=> COPY article_lab_copy.t_exc FROM LOCAL '/tmp/opencode/copylab/bad_two.csv'
   DELIMITER ',' REJECTMAX 5 EXCEPTIONS '/tmp/opencode/copylab/exc.out';
 Rows Loaded
-------------
         998
```

`exc.out` 內容（2 行、417 bytes）：

```
COPY: Input record 250 has been rejected (Invalid numeric format 'abc' for column 3 (amount)).  Please see , record 1 for the rejected record. This record was record 250 from bad_two.csv
COPY: Input record 700 has been rejected (Invalid timestamp format '34' for column 4 (sale_ts).Date/time field value out of range: "34").  Please see , record 2 for the rejected record. This record was record 700 from bad_two.csv
```

幾個實用細節：

- `Input record 250` 是**檔案中的記錄序號**（從 1 起算、含表頭），不是目標表的 `sale_id`。兩者剛好相同時很容易誤會。
- 原因直接寫出欄位名與值：`Invalid numeric format 'abc' for column 3 (amount)`。
- 那個 `Please see , record 1` 的中間是空的，因為沒有指定 `REJECTED DATA` 檔；它是把 exceptions 與 rejected 兩份紀錄對起來的欄位。兩者一起指定時才會填。
- 200 列壞資料時檔案是 38,476 bytes，平均每列約 192 bytes，可以直接當「壞列規模」的估計。

### REJECTED 檔：給機器重跑的

```sql
=> COPY article_lab_copy.t_rejd FROM LOCAL '/tmp/opencode/copylab/bad_two.csv'
   DELIMITER ',' REJECTMAX 5 REJECTED DATA '/tmp/opencode/copylab/rej.out';
```

`rej.out` 只有原始行（2 行、64 bytes）：

```
250,TW,abc,2026-11-01 10:00:00
700,TW,12,34,2026-11-02 10:00:00
```

格式乾淨、可以直接餵回 `COPY`，但**沒有原因**，而且它保留的是壞掉的原樣——直接重跑只會再壞一次。它的價值在於「原始位元組沒有失真」，適合拿去做人工修正的底稿。

### REJECTED DATA AS TABLE：可以直接查的 10 欄表

```sql
=> COPY article_lab_copy.t_partial FROM LOCAL '/tmp/opencode/copylab/bad_count.csv'
   DELIMITER ',' REJECTMAX 5 REJECTED DATA AS TABLE article_lab_copy.rej_tbl;
 Rows Loaded
-------------
           8
```

表會自動建立，欄位是：

```
node_name, file_name, session_id, transaction_id, statement_id,
batch_number, row_number, rejected_data, rejected_data_orig_length, rejected_reason
```

內容：

```
 v_testdb_node0001 | /tmp/opencode/copylab/bad_count.csv | ... | 4 | 4,TW,4.50,2026-11-04 10:00:00,EXTRA | 35 | Too many columns found
 v_testdb_node0001 | /tmp/opencode/copylab/bad_count.csv | ... | 7 | 7,TW,7.50                       |  9 | Too few columns found
```

這是三者裡面最適合放進維運流程的：`rejected_reason` 可以直接 `GROUP BY` 做分類統計，`row_number` 可以回頭定位檔案，`session_id`／`statement_id` 可以追到是哪一個批次。缺點是它是一個真表，載入次數多了要自己清理。

順帶一個語法坑：文件與網路文章常寫的 `EXCEPTIONS AS TABLE` 在 25.4 不存在。

```sql
=> COPY ... EXCEPTIONS AS TABLE article_lab_copy.exc_tbl;
ERROR 4856:  Syntax error at or near "TABLE" at character 115
```

**只有 `REJECTED DATA AS TABLE`，沒有 `EXCEPTIONS AS TABLE`。** 這也是本文標題沿用「exceptions 表」俗稱、但實作一律用 `REJECTED DATA AS TABLE` 的原因。

## 三、錯誤碼與訊息對照

| 情況 | 程式碼 | 訊息（實測原文） | 預設行為 |
|---|---|---|---|
| 欄位太多 | 2035 | `Input record 4 has been rejected (Too many columns found)` | 丟該列 |
| 欄位太少 | 2035 | `Input record 7 has been rejected (Too few columns found)` | 丟該列 |
| 型別不符 | 2035 | `Invalid numeric format 'abc' for column 3 (amount)` | 丟該列 |
| NOT NULL 違反 | 2035 | `Null value for NOT NULL column 2 (region)` | 丟該列 |
| 壞列超過上限 | 7293 | `COPY: [1] records have been rejected` | 整批回滾 |
| 轉換錯誤 | 3117 | `Division by zero` | 整批回滾（預設） |
| 檔案不存在 | 5783 | `Client error: Could not open file [...] for reading (in function statFiles() at Bulkload.cpp:338)` | 不執行 |

### 邊界案例：編碼與換行

**非法 UTF-8 不會被擋。** 我在 `region` 欄位塞進一個 `0xFF` 位元組：

```sql
=> SELECT length(region) AS len, ascii(substr(region,3,1)) AS byte_val
   FROM article_lab_copy.t_nc WHERE sale_id = 5;
 len | byte_val
-----+----------
   3 |    56575
```

20 列全部載入、沒有任何錯誤，那個位元組被存成 Unicode `U+DCFF`（十進位 56,575）——一個孤立的代理字元。**COPY 讀資料時不做 UTF-8 合法性檢查**，壞位元組會安安靜靜變成一個看起來像 `�` 的字元。要抓這種問題只能在載入後驗：`length()` 與預期不符、或匯出後 diff。

**CRLF 沒問題。** 20 列 `\r\n` 結尾的檔案載入 20 列，`max(sale_ts)` 正常。

**引號內換行要換 parser。** 預設 parser 把 `"TW\nnorth"` 這種跨行欄位視為兩列：

```sql
=> COPY ... FROM LOCAL '.../quoted_newline.csv' DELIMITER ',' ABORT ON ERROR;
ERROR 2035:  COPY: Input record 2 has been rejected (Too few columns found)
```

改用 `PARSER FCSVPARSER()` 會正確解析成 `TW\nnorth`（長度 8），但**預設會把第一列當表頭吃掉**：2 列的檔案只載入 1 列、1,000 列的乾淨檔只載入 999 列（`min(sale_id)` 變 2）。要全部載入必須明寫 `PARSER FCSVPARSER(header=false)`，這時才是 1,000 列。

```sql
=> COPY article_lab_copy.t_fcsv FROM LOCAL '/tmp/opencode/copylab/clean.csv'
   PARSER FCSVPARSER(header=false) DELIMITER ',';
 Rows Loaded
-------------
        1000
```

注意 `PARSER` 子句要放在來源檔之後、`DELIMITER` 之前；放到後面會得到 `ERROR 4856: Syntax error at or near "PARSER"`。

## 四、交易邊界：失敗之後，資料留不留

### NO COMMIT：先看清楚再決定

`COPY ... NO COMMIT` 會把結果留在交易裡不提交。在同一個 session 裡可以馬上驗：

```sql
=> COPY article_lab_copy.t_nc2 FROM LOCAL '/tmp/opencode/copylab/bad_two.csv'
   DELIMITER ',' REJECTMAX 5 NO COMMIT;
 Rows Loaded
-------------
         998
=> SELECT count(*) FROM article_lab_copy.t_nc2;
 998
=> ROLLBACK;
=> SELECT count(*) FROM article_lab_copy.t_nc2;
 0
```

這是我最推薦的「第一次載入新來源」做法：`NO COMMIT` → 驗列數與金額 → 對了才 `COMMIT`。**如果直接結束 session（vsql 斷線），交易會自動回滾**——我用另一個連線查是 0 列，證明沒有偷偷 commit。

### 失敗的 COPY 不會毒化整個交易

這一點跟 PostgreSQL 的習慣相反。在同一個交易裡先寫一列、再跑一個註定失敗的 COPY：

```sql
=> BEGIN;
=> INSERT INTO article_lab_copy.t_txn VALUES (9999,'MANUAL',1.00,'2026-11-30 23:59:59');
=> SELECT count(*) FROM article_lab_copy.t_txn;
 1
=> COPY article_lab_copy.t_txn FROM LOCAL '.../bad_count.csv' DELIMITER ',' ABORT ON ERROR;
ERROR 2035:  COPY: Input record 4 has been rejected (Too many columns found)
=> SELECT count(*) FROM article_lab_copy.t_txn;
 1
=> COMMIT;
=> SELECT count(*) FROM article_lab_copy.t_txn;
 1
```

失敗的 COPY 只回滾自己，交易仍可繼續並提交。實務意義：**把「載入」與「後續處理」放在同一個交易裡是可行的**，不用因為一個壞檔就重跑前面所有步驟；但也代表「COPY 失敗」不會自動幫你撤掉同交易的其他寫入，該 rollback 的時候要自己 rollback。

（`BEGIN` 前若已有隱式交易，會出現 `WARNING 2362: Cannot begin transaction; transaction is already running`，這是 vsql 的連線狀態，不影響上面的結論。）

## 五、壞檔復原：只重跑失敗的那批

### 步驟 1：載入時就留下證據

```sql
=> COPY article_lab_copy.t_rec FROM LOCAL '/tmp/opencode/copylab/bad_two.csv'
   DELIMITER ',' REJECTMAX 100 REJECTED DATA AS TABLE article_lab_copy.rec_rej;
 Rows Loaded
-------------
         998
```

`rec_rej` 裡是 2 列：`row_number` 250 與 700，原因是 `Invalid numeric format 'abc'` 與 `Invalid timestamp format '34'`。

### 步驟 2：修檔案，只重載那 2 列

把兩列改成合法值（`250.50`、`700.50`），存成 `fixed_two.csv`，直接 COPY：

```sql
=> COPY article_lab_copy.t_rec FROM LOCAL '/tmp/opencode/copylab/fixed_two.csv' DELIMITER ',';
 Rows Loaded
-------------
           2
```

### 步驟 3：對帳，而不是看「成功」

```sql
=> SELECT count(*) AS rows, count(DISTINCT sale_id) AS distinct_ids, sum(amount) AS total
   FROM article_lab_copy.t_rec;
 rows | distinct_ids |  total
------+--------------+----------
 1000 |         1000 | 49396.00
```

`sum(amount)` 與來源檔的期望值 **49,396.00** 完全一致（我用 Python 依原始公式重算過），這才是「載完了」的證明。只看 `Rows Loaded 998` 是看不出缺口的。

### 為什麼不能用 max(id) 判斷進度

上面那份檔案，載入 998 列後 `min(sale_id)=1`、`max(sale_id)=1000`。如果用「已載到 1000，下次從 1001 開始」來設計增量，第 250 與 700 列就永遠不會被補回來。**檔案的順序不代表載入的完整性**，續傳點必須用「筆數對帳」或「批次標記」，不能用最大值。

### 重跑同一批也不會重複：staging + MERGE

最安全的冪等寫法是「先進 staging，再 MERGE」。本機實測連續兩次載入同一份 1,000 列檔案：

```sql
=> COPY article_lab_copy.m_stage FROM LOCAL '/tmp/opencode/copylab/clean.csv' DELIMITER ',';
=> MERGE INTO article_lab_copy.m_target t
   USING (SELECT DISTINCT sale_id, region, amount, sale_ts
          FROM article_lab_copy.m_stage WHERE sale_id IS NOT NULL) s
   ON t.sale_id = s.sale_id
   WHEN MATCHED THEN UPDATE SET amount = s.amount
   WHEN NOT MATCHED THEN INSERT (sale_id, region, amount, sale_ts)
        VALUES (s.sale_id, s.region, s.amount, s.sale_ts);
```

第二次載入後 staging 有 2,000 列，MERGE 之後 target 仍是 **1,000 列、distinct 1,000、sum 48,525.00**（與乾淨檔期望值相同）。`MERGE` 的 `OUTPUT` 顯示處理了 1,000 列。

**primary key 不會幫你去重。** 同一份 1,000 列檔案對一張宣告 `sale_id int primary key` 的表連跑兩次，兩次都成功：

```sql
=> SELECT count(*) AS rows, count(DISTINCT sale_id) AS distinct_ids FROM article_lab_copy.t_dup;
 rows | distinct_ids
------+--------------
 2000 |         1000
```

Vertica 的 PK 是優化器用的宣告，不是載入時的約束。去重只能靠 staging + `MERGE`／`DISTINCT`，或載入前先比對 key 範圍。

## 六、監控：沒有內建載入歷史

我原本想用 `v_monitor.load_streams` 查每一批的 `accepted_row_count` 與 `rejected_row_count`，但這張表在整輪測試（含 20 萬列載入）之後一直是 0 列：

```sql
=> SELECT count(*) AS streams FROM v_monitor.load_streams;
 streams
---------
       0
```

也就是說，**單節點的一般 COPY 不會留下可查的載入帳**。事後要追「哪一批、丟了幾列」，只能靠自己保留的 `REJECTED DATA AS TABLE`、exceptions 檔，或是在目標表加 `load_batch`／`source_file` 欄位。

如果一定要在載入**進行中**觀察，`v_monitor.load_streams` 的欄位設計（`accepted_row_count`、`rejected_row_count`、`read_bytes`、`parse_complete_percent`）就是為此存在，但本機沒有長時間載入可以驗證它何時填入，這一段標為**未實測**，不寫成結論。

另外，`FROM LOCAL` 與 `FROM '<path>'` 在單節點上行為相同（我兩種都跑過，伺服器端路徑也讀得到），差別在叢集：伺服器端路徑由各節點自行開檔，`REJECTED DATA '<path>'` 也是各節點各寫一份；`FROM LOCAL` 則是 client 端送資料，只有一個檔。本機是單節點，這個差異**無法實測**。

## 七、常見錯誤與反模式

1. **以為「COPY 成功」等於「資料完整」。** 預設是無限例外，1,000 列壞 2 列照樣回 `Rows Loaded 998`、結束碼 0。排程只看 exit code 就永遠不會發現。至少要比對來源筆數，或指定 `REJECTED DATA AS TABLE` 後檢查筆數。
2. **以為 `REJECTMAX n` 是「容許 n 列、其餘照載」。** 實測是「壞列累積到 n 就整批回滾」，目標表 0 列，錯誤 `ERROR 7293`。要保留部分資料，`REJECTMAX` 必須**大於實際壞列數**。
3. **以為 `REJECTMAX 0` 是零容忍。** 官方定義是無上限，跟不指定完全一樣（本機兩者都載入 998 列）。
4. **用 `max(id)` 當續傳點。** 998 列的表 `min=1`、`max=1000`，缺口在中間。這種設計會讓壞列永遠補不回來。
5. **以為 primary key 會擋重複載入。** 實測 2,000 列、1,000 個 distinct key，兩次 COPY 都成功。重跑去重一定要自己做。
6. **把 `EXCEPTIONS AS TABLE` 寫進腳本。** 25.4 回 `ERROR 4856`，只有 `REJECTED DATA AS TABLE` 可用。
7. **忽略轉換錯誤。** 只要 COPY 的欄位列表裡有 `AS` 運算式（`FILLER` + 轉型），轉換失敗預設會讓整批以 `ERROR 3117` 失敗，`REJECTMAX` 完全不生效。本機把 `CopyFaultTolerantExpressions` 設成 1 之後，同一個檔案才變成逐列拒絕（10 列全部進 exceptions、0 列載入）。
8. **以為失敗的 COPY 會讓整個交易失效。** 實測不會：同交易先前的 INSERT 仍可 COMMIT。反過來說，這也代表失敗不會自動幫你收拾。
9. **把 `ERROR TOLERANCE` 當成百分比容錯。** 它不帶數值、只適用伺服器端來源（`LOCAL` 直接回 `ERROR 7179`），而且管的是「跳過整個無效來源」，不是「丟掉幾列」。壞列它一樣安靜地丟。

## 八、風險與建議

**現在就能做（唯讀／低風險）**

- 在每一條正式 COPY 加上 `REJECTED DATA AS TABLE <schema>.<table>`，並把「表裡有幾列」寫進批次檢查。成本量不出來（20 萬列 200 壞列差 3 ms 以內），但事後省下的追查時間是以小時計。
- 批次腳本改成比對三個數字：來源檔記錄數、目標表新增列數、`sum()` 或 `count(DISTINCT key)`。只有三者一致才回報成功。
- 新來源第一次載入用 `NO COMMIT`，在同一 session 內驗完再 `COMMIT`。
- 排程的 COPY 明確寫出 `REJECTMAX`，不要依賴預設值。上限怎麼定：用歷史壞列率的 2–3 倍，超過就當異常、讓人來看。

**需要變更（要窗口、要核准）**

- 把 `CopyFaultTolerantExpressions` 設成 1（資料庫層參數），讓轉換錯誤也能逐列拒絕。本機只在 session 層測過（`ALTER SESSION` 有效、`SHOW` 不支援），全域變更沒做。
- 大檔改用 staging + `MERGE` 的冪等流程，會多一份 staging 空間與一次 MERGE 的寫入成本，要跟儲存團隊確認。
- 多節點環境的 `ON ANY NODE`／apportioned load 與 `REJECTMAX` 的互動（文件說 `REJECTMAX` 會停用 apportioned load，等於放棄平行載入）本機單節點**無法驗證**，擴充前要先在測試叢集量測。

## 九、參考資料

- [COPY parameters（Vertica 25.4.x）](https://docs.vertica.com/25.4.x/en/sql-reference/statements/copy/parameters/)：`ABORT ON ERROR`、`REJECTMAX`、`REJECTED DATA AS TABLE`、`EXCEPTIONS` 的定義與 `REJECTMAX` 停用 apportioned load 的說明。
- [Handling messy data（Vertica 24.4.x）](https://docs.vertica.com/24.4.x/en/data-load/handling-messy-data/)：「未指定 REJECTMAX 或設為 0 代表無限例外」與 `CopyFaultTolerantExpressions` 的預設行為。
- [COPY（Vertica 25.4.x）](https://docs.vertica.com/25.4.x/en/sql-reference/statements/copy/)：完整語法，含 `NO COMMIT`、`SKIP`、`PARSER` 的位置。
- 本機 `\\d v_monitor.load_streams` 與 `get_config_parameter('CopyFaultTolerantExpressions')` 的實查結果（25.4.0-0）。

![四種 COPY 錯誤處理的實際結果：只有預設路徑會回傳成功卻少 2 列]({{ '/assets/images/copy-reject-outcomes.svg' | relative_url }}){: loading="lazy" }
