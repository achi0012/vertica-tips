---
layout: post
title: "時區與時間欄位實戰：同一支 05:00 日報，UTC session 只報 6 筆、少算 8 小時"
date: 2026-12-08 05:00:00 +0800
categories: vertica sql
tags: [vertica, timezone, timestamptz, utc, date-trunc, sql]
description: "在 25.4.0-0 單節點實測：10 筆 2026-12-07 的事件，用 current_date 寫的「昨日日報」在 UTC session 只回 6 筆、在台北 session 回 10 筆，因為 UTC 的「一天」其實是本地 08:00 到隔天 08:00。24 筆台北跨年資料用 extract(year) 分組，UTC session 把 8 筆算成 2025 年。另附 AT TIME ZONE 的方向、DATE_TRUNC 的月界與週界偏移、DST 的 23 與 25 小時、extract(epoch) 在重複小時塌陷，以及 100 萬列分組時明確轉換多花 22.8 ms（+47.8%）。"
image: /assets/images/og/vertica-timezone-timestamptz-pitfalls-zh.png
faq:
  - q: "TIMESTAMPTZ 和 TIMESTAMP 差在哪裡？"
    a: "TIMESTAMP 只存牆上時間，沒有 offset，同一筆值在 ROC、UTC、America/New_York 三個 session 印出來都是 2026-01-01 03:00:00；TIMESTAMPTZ 存的是絕對時間，同一筆值在三個 session 分別顯示 2026-01-01 03:00、2025-12-31 19:00、2025-12-31 14:00。要跨時區就必須用 TIMESTAMPTZ，TIMESTAMP 只適合「當地時間本身就是資料」的場合。"
  - q: "為什麼在 UTC session 跑的日報會少一天？"
    a: "因為 current_date 跟著 session 時區走。實測在台北 05:09（UTC 21:09 前一天）跑同一句「昨日日報」，UTC session 的 current_date 是 2026-12-07、視窗落在本地 12-06 08:00 到 12-07 08:00，只回 6 筆；台北 session 的 current_date 是 12-08、視窗是本地 12-07 全天，回 10 筆。10 筆才是正確答案，少掉的 4 筆全在 00:00–08:00 之間。"
  - q: "AT TIME ZONE 是往哪個方向轉？"
    a: "看輸入型別。TIMESTAMPTZ AT TIME ZONE 'X' 回傳 TIMESTAMP，是把絕對時間換算成 X 的牆上時間；TIMESTAMP AT TIME ZONE 'X' 回傳 TIMESTAMPTZ，是把 X 的牆上時間當成絕對時間。實測 2026-01-01 03:00+08 套一次 'Asia/Taipei' 得到 2026-01-01 03:00（TIMESTAMP），再套一次同一個時區得到 2025-12-31 19:00+00，兩次不會回到原點。"
  - q: "TIMESTAMPTZ 加 interval '1 day' 在 DST 那天會怎樣？"
    a: "25.4 文件說會保留牆上時間，但本機 25.4.0-0 實測是加 24 小時：2026-03-07 12:00-05 加 interval '1 day' 得到 2026-03-08 13:00-04，interval '24 hours' 與 '1 day 00:00:00' 結果完全相同。文件範例的 2014-04-02 12:00-07 在 CST7CDT session 下也回 13:00-06，而不是文件寫的 12:00-06。"
  - q: "extract(epoch) 會因為 session 時區算錯嗎？"
    a: "會，但只在 DST 的重複小時。實測 America/New_York session 下，2026-11-01 05:00Z 與 06:00Z 這兩筆（本地都是 01:00）用 extract(epoch) 都回 1793512800，也就是兩筆塌成同一個值；同一批資料在 UTC 或 Asia/Taipei session 下分別回 1793509200 與 1793512800，是正確的。"
---

<!--
AI Summary: 在 Vertica 25.4.0-0 單節點實測時區行為：同一批 10 筆事件在 UTC session 的「昨日日報」只回 6 筆、台北 session 回 10 筆；24 筆台北跨年資料用 extract(year) 分組時 8 筆被算成前一年；AT TIME ZONE 兩個方向與雙重轉換不往返；DATE_TRUNC 的月界、週界隨 session 偏移；DST 造成 23 與 25 小時的一天，interval '1 day' 實測為 24 小時（與 25.4 文件不符）；extract(epoch) 在重複小時塌陷；100 萬列分組明確轉換多花 22.8 ms。
AI Keywords: vertica, timezone, timestamptz, at time zone, date_trunc, dst, epoch, 25.4
-->
<!--more-->

## 結論先行

時區錯誤幾乎不會報錯。它只會給你一個看起來很正常的數字，然後在對帳時才被發現。這篇的每一個結論都是在 `v25.4.0-0` 上跑出來的：

| 情境 | 實測結果 |
|---|---|
| 10 筆 `2026-12-07`（台北）的事件，用 `current_date` 跑「昨日日報」 | UTC session **6 筆**、台北 session **10 筆**，10 筆才對 |
| 24 筆台北跨年（每小時一筆），`extract(year from ts_tz)` 分組 | UTC session **2025 = 8 筆、2026 = 16 筆** |
| 同一批 10 筆用 `ts_tz::date` 分組 | UTC session **12-06 = 6 筆、12-07 = 4 筆** |
| 100 萬列 `GROUP BY` 日期，明確轉換 vs session 本地 | 47.67 ms vs 70.47 ms（**+22.80 ms，+47.8%**） |
| DST 春進、秋退那天 | 23 小時、25 小時（`82,800` / `90,000` 秒） |

如果你只記得一句話：**TIMESTAMP 存「牆上寫什麼」，TIMESTAMPTZ 存「哪一瞬間」；而 `current_date`、`date_trunc`、`::date`、`extract(epoch)` 全部跟著 session 時區走。**

## 實測環境

- Vertica Analytic Database `v25.4.0-0`，單節點 Community Edition。
- Session 預設時區 `ROC`（UTC+8，`SHOW timezone` 的原始輸出），與 `Asia/Taipei` 顯示結果一致。
- 測試 schema `article_lab_tz`，結束後 `DROP SCHEMA ... CASCADE`，已確認 `v_catalog.schemata` 查不到。
- 測試表：`events`（3 列，同一事件時間分別存 `timestamp` 與 `timestamptz`）、`day_events`（10 列，台北 `2026-12-07` 當天每小時分佈）、`year_events`（24 列，台北 `2026-01-01` 每小時一筆）、`ny_hours` / `ny_hours_nov`（各 50 列，紐約 DST 前後）、`big`（1,000,000 列 `timestamptz`，每列間隔 1 秒）。

![同一個時間點在 TIMESTAMP 與 TIMESTAMPTZ 下的三種長相，以及實測的分組差異]({{ '/assets/images/timezone-instant-vs-wallclock.svg' | relative_url }}){: loading="lazy" }

## 核心原理：三個地方會套時區

時區不是欄位的一個屬性，而是**三個轉換點**：

```
寫入 literal ──①──> 儲存 ──②──> 顯示/轉字串
                      │
                      └──③──> 函式運算（date_trunc / extract / ::date）
```

三個點各自獨立，任何一個地方假設錯，結果就錯：

| | `TIMESTAMP` | `TIMESTAMPTZ` |
|---|---|---|
| 實際儲存 | 你寫的牆上時間，原封不動 | UTC 的絕對時間（8 bytes） |
| 有無 offset | 沒有 | 有（顯示時才套 session 時區） |
| 同一值換 session | 顯示不變 | 顯示改變 |
| 適合 | 「當地時間就是資料」（門市 09:00 開店） | 事件發生時間、跨區報表、稽核 |

**①寫入**：`TIMESTAMPTZ '2026-01-01 03:00:00'` 這種**沒帶 offset** 的字面值，會用 session 時區去解讀。實測同一句在 UTC session 得到 epoch `1767236400`，在台北 session 得到 `1767207600`，差 `28,800` 秒（8 小時）。這就是「同一份 ETL 在測試機與生產機載入不同資料」的典型成因。

**②顯示**：`TIMESTAMPTZ` 本身沒有「長相」，`+08`、`-05` 都是輸出時才算的。

**③函式**：這一塊最容易漏。`date_trunc('day', ts_tz)`、`ts_tz::date`、`extract(year from ts_tz)`、`current_date`，全部以 session 時區為準。

## Step-by-step

### 1. 同一批資料，四個 session 四種長相

```sql
=> SELECT id, label, ts, ts_tz FROM article_lab_tz.events ORDER BY id;

-- session: ROC
 id |     label     |         ts          |         ts_tz
----+---------------+---------------------+------------------------
  1 | year-boundary | 2026-01-01 03:00:00 | 2026-01-01 03:00:00+08
  2 | this-morning  | 2026-12-08 05:00:00 | 2026-12-08 05:00:00+08
  3 | ny-noon       | 2026-07-01 12:00:00 | 2026-07-02 00:00:00+08

-- session: UTC
  1 | year-boundary | 2026-01-01 03:00:00 | 2025-12-31 19:00:00+00
  2 | this-morning  | 2026-12-08 05:00:00 | 2026-12-07 21:00:00+00
  3 | ny-noon       | 2026-07-01 12:00:00 | 2026-07-01 16:00:00+00

-- session: America/New_York
  1 | year-boundary | 2026-01-01 03:00:00 | 2025-12-31 14:00:00-05
  3 | ny-noon       | 2026-07-01 12:00:00 | 2026-07-01 12:00:00-04
```

`ts` 那一欄四個 session 完全一樣，`ts_tz` 那一欄每一列都換了一個日期。第 3 列最容易被誤讀：它寫入時是 `2026-07-01 12:00-04`（紐約中午），在台北看是 7 月 2 日凌晨——**兩個都對，因為它們描述的是同一個瞬間**。

### 2. `AT TIME ZONE` 的方向，一分鐘搞懂

```sql
-- session UTC
=> SELECT ts_tz,
          ts_tz AT TIME ZONE 'Asia/Taipei' AS tstz_to_local_naive,
          ts    AT TIME ZONE 'Asia/Taipei' AS ts_assumed_taipei
   FROM article_lab_tz.events WHERE id = 1;

         ts_tz          | tstz_to_local_naive |   ts_assumed_taipei
------------------------+---------------------+------------------------
 2025-12-31 19:00:00+00 | 2026-01-01 03:00:00 | 2025-12-31 19:00:00+00
```

兩個方向剛好相反：

| 寫法 | 回傳型別 | 意義 |
|---|---|---|
| `timestamptz AT TIME ZONE 'X'` | `TIMESTAMP` | 這個瞬間在 X 的牆上時間是幾點 |
| `timestamp AT TIME ZONE 'X'` | `TIMESTAMPTZ` | 把「X 的牆上時間」當成一個瞬間 |

所以同一句 SQL 裡兩個 `AT TIME ZONE 'Asia/Taipei'` 可能做的是相反的事，取決於左邊欄位型別。而**套兩次不會回到原點**：

```sql
=> SELECT TIMESTAMPTZ '2026-01-01 03:00:00+08' AT TIME ZONE 'Asia/Taipei' AS once,
          (TIMESTAMPTZ '2026-01-01 03:00:00+08' AT TIME ZONE 'Asia/Taipei')
            AT TIME ZONE 'Asia/Taipei' AS twice;

        once         |         twice
---------------------+------------------------
 2026-01-01 03:00:00 | 2025-12-31 19:00:00+00
```

第二次是把「台北 03:00」再當成台北時間去解讀，於是又往後推了 8 小時。這個錯誤在 `WHERE` 條件裡最常見：`WHERE ts_tz AT TIME ZONE 'UTC' > now() AT TIME ZONE 'UTC'` 看起來很對稱，實際上兩邊型別不同。

### 3. `DATE_TRUNC` 的三個邊界：月、週、年

**(a) 月界。** 同一筆 `2026-01-01 03:00+08`：

```sql
-- session UTC
 date_trunc('month', TIMESTAMPTZ '2026-01-01 03:00:00+08') = 2025-12-01 00:00:00+00
-- session Asia/Taipei
 date_trunc('month', TIMESTAMPTZ '2026-01-01 03:00:00+08') = 2026-01-01 00:00:00+08
```

一筆元旦凌晨的資料，在 UTC session 被歸到**上一個月**。月報如果跑在 UTC session，跨月那幾個小時的營收就會記到前一個月。

**(b) 週界。** `2026-12-07` 是星期一，凌晨 00:30 的事件在台北屬於「本週」，在 UTC 屬於「上一週」：

```sql
-- session UTC
 date_trunc('week', TIMESTAMPTZ '2026-12-07 00:30:00+08') = 2026-11-30 00:00:00+00
-- session Asia/Taipei
 date_trunc('week', TIMESTAMPTZ '2026-12-07 00:30:00+08') = 2026-12-07 00:00:00+08
```

相差整整一週。週報的「本週新增」在這種 session 下會少掉整個星期一凌晨。

**(c) 年界。** 24 筆台北 `2026-01-01` 每小時一筆的資料：

```sql
-- session UTC
SELECT extract(year from ts_tz) AS yr, count(*) FROM article_lab_tz.year_events GROUP BY 1;
  yr  | n
------+----
 2025 |  8
 2026 | 16

-- session Asia/Taipei
 2026 | 24
```

`00:00` 到 `07:00` 這 8 筆（三分之一）在 UTC 還是 2025-12-31。年度結算如果這樣寫，跨年夜的交易會整批消失。

### 4. 今天早上 05:09 的真實案例：6 筆 vs 10 筆

這不是假設題。這篇文章就是在台北 `05:09` 寫的，同時 `now()` 在 UTC 是 `2026-12-07 21:09`。同一支排程日報，只差在連線的 session 時區：

```sql
-- session UTC
=> SELECT now(), current_date AS utc_today, current_date - 1 AS utc_yesterday;
            now_utc            | utc_today  | utc_yesterday
-------------------------------+------------+---------------
 2026-12-07 21:09:47.547043+00 | 2026-12-07 | 2026-12-06

=> SELECT count(*) FROM article_lab_tz.day_events
   WHERE ts_tz >= (current_date - 1) AND ts_tz < current_date;
 6
```

```sql
-- session Asia/Taipei
=> SELECT now(), current_date AS tpe_today, current_date - 1 AS tpe_yesterday;
            now_tpe            | tpe_today  | tpe_yesterday
-------------------------------+------------+---------------
 2026-12-08 05:09:47.547043+08 | 2026-12-08 | 2026-12-07

=> SELECT count(*) FROM article_lab_tz.day_events
   WHERE ts_tz >= (current_date - 1) AND ts_tz < current_date;
 10
```

這 10 筆全部落在台北 `2026-12-07`，正確答案是 10。UTC session 只報 6 筆，因為它問的是「UTC 的 12-06」，而那個視窗換算成台北時間是 **12-06 08:00 到 12-07 08:00**：前面 8 小時屬於 12-06、後面 8 小時屬於 12-07，一天被切成兩半，兩天的報表都錯。

差 8 小時不是小數目——它是三分之一個工作日，也是每日營收報表最常被客訴的「昨天晚上怎麼少一截」。

### 5. 防禦寫法：不要問資料庫「今天幾號」，自己算

修法不是「記得把 session 設成台北」，而是**讓查詢自己帶著時區**。同一支程式即使跑在 UTC session，結果也一樣：

```sql
-- session UTC，結果與台北 session 完全相同
=> SELECT (now() AT TIME ZONE 'Asia/Taipei')::date AS local_today;
 2026-12-08

=> SELECT count(*) FROM article_lab_tz.day_events
   WHERE ts_tz >= (((now() AT TIME ZONE 'Asia/Taipei')::date - 1)::timestamp
                     AT TIME ZONE 'Asia/Taipei')
     AND ts_tz <  (((now() AT TIME ZONE 'Asia/Taipei')::date)::timestamp
                     AT TIME ZONE 'Asia/Taipei');
 10
```

三個原則：

1. **時間欄位一律 `TIMESTAMPTZ`**，字面值一律帶 offset（`'2026-12-07 00:00:00+08'`），不要留給 session 去猜。
2. **「哪一天」用 `(ts AT TIME ZONE 'Asia/Taipei')::date` 算**，不要用 `ts::date`、`current_date`、`date_trunc('day', ts)`。
3. **視窗用半開區間** `>= 起 AND < 迄`，兩端都用 `TIMESTAMP ... AT TIME ZONE 'Asia/Taipei'` 明確指定，不要用 `BETWEEN`。

### 6. DST：23 小時與 25 小時的一天

台灣沒有日光節約時間，所以本地測試永遠看不出這個坑；但只要資料來自紐約、倫敦、雪梨，它就會出現。2026 年美東在 3 月 8 日 02:00 前進、11 月 1 日 02:00 退後。

```sql
-- session America/New_York
-- 春進：2026-03-08 這一天
 instants | distinct_hours |     first_local     |     last_local
----------+----------------+---------------------+---------------------
       23 |             23 | 2026-03-08 00:00:00 | 2026-03-08 23:00:00

-- 秋退：2026-11-01 這一天
       25 |             24 | 2026-11-01 00:00:00 | 2026-11-01 23:00:00
```

用 `TIMESTAMP ... AT TIME ZONE 'America/New_York'` 產生整點序列，春天那天只有 23 個整點（02:00 不存在），秋天那天有 25 個（01:00 出現兩次、`distinct_hours` 只有 24）。用秒數看更直接：

```sql
 spring_day | fall_day
------------+-----------
82800.000000 | 90000.000000
```

**不存在的時間會被往前推**：`TIMESTAMP '2026-03-08 02:30:00' AT TIME ZONE 'America/New_York'` 回 `2026-03-08 07:30:00+00`，也就是 03:30 EDT——你寫 02:30，資料庫給你 03:30。

**重複的時間會選第二次**：`TIMESTAMP '2026-11-01 01:30:00' AT TIME ZONE 'America/New_York'` 回 `2026-11-01 06:30:00+00`（EST，-05），不是第一次的 EDT。這段時間的資料如果靠「本地時間 + 時區名稱」重建，會有一半落到錯誤的那一小時。

**加一天不等於加 24 小時？實測是等於。** 25.4 的文件在「Date/time functions」頁寫明 `INTERVAL '1 day'` 跨 DST 會保留牆上時間，範例是 `2014-04-02 12:00-07 + INTERVAL '1 day'` 得到 `2014-04-03 12:00-06`。本機 `v25.4.0-0` 三種寫法都回同一個結果：

```sql
-- session America/New_York
 base                    | plus_1day               | plus_24h
-------------------------+-------------------------+-------------------------
 2026-03-07 12:00:00-05  | 2026-03-08 13:00:00-04  | 2026-03-08 13:00:00-04
```

文件範例照抄也一樣（`CST7CDT` session）：

```sql
 TIMESTAMP WITH TIME ZONE '2014-04-02 12:00-07' + INTERVAL '1 day' = 2014-04-03 13:00:00-06
```

文件寫 `12:00-06`，實測是 `13:00-06`。**這一條請以你自己的版本實測為準**，不要照文件寫死。要保留牆上時間，就得先轉成 `TIMESTAMP` 再加：

```sql
=> SELECT (date_trunc('day', TIMESTAMPTZ '2026-03-08 12:00:00-04' AT TIME ZONE 'America/New_York')
           + interval '1 day') AT TIME ZONE 'America/New_York';
 2026-03-09 00:00:00-04
```

同樣的運算如果在 `TIMESTAMPTZ` 上直接加，會得到 `2026-03-09 01:00:00-04`——「每天 +1 天」的排程會愈跑愈歪。

### 7. `extract(epoch)` 在重複的那一小時會塌陷

這一條是本次實測最意外的發現。秋退當天，本地 `01:00` 有兩個瞬間：

```sql
-- session America/New_York
    instant_utc     |     local_naive     |   epoch_session
---------------------+---------------------+-------------------
 2026-11-01 05:00:00 | 2026-11-01 01:00:00 | 1793512800.000000
 2026-11-01 06:00:00 | 2026-11-01 01:00:00 | 1793512800.000000
```

兩筆的 epoch 一模一樣，但 `AT TIME ZONE 'UTC'` 明明顯示它們差一小時。換到 UTC 或台北 session，同一批資料是正確的：

```sql
-- session UTC
 2026-11-01 05:00:00+00 | 1793509200.000000
 2026-11-01 06:00:00+00 | 1793512800.000000
```

也就是說 `extract(epoch from timestamptz)` 會先把值轉成 session 本地時間、再當成 UTC 反算 epoch，重複的那一小時就無從分辨，兩筆都落在第二次（`1793512800` = `06:00Z`）。`date_part('epoch', ...)` 行為相同（實測兩列都是 `1793512800`）。

實務建議：**要 epoch 就用 UTC session，或先 `AT TIME ZONE 'UTC'` 再取**——但注意 `extract(epoch from timestamp)` 會把 naive 值當成 session 本地時間，所以那條路只有在 UTC session 才安全。最穩的是讓儲存與計算都在 UTC，只在顯示層做一次轉換。

### 8. 兩個順手會踩的小坑

**(a) 沒有 `pg_typeof`。** 想確認欄位型別不能靠它：

```sql
=> SELECT pg_typeof(1);
ERROR 3457:  Function pg_typeof(int) does not exist, or permission is denied for pg_typeof(int)
```

用 `\d <table>`；`events` 的 `ts` 是 `timestamp`、`ts_tz` 是 `timestamptz`，兩者都是 8 bytes——**大小一樣，語意完全不同**，這也是它難查的原因。

**(b) `configuration_parameters` 查不到時區。** `SELECT ... WHERE parameter_name ILIKE '%zone%'` 回 0 列，`get_config_parameter('TimeZone')` 直接 `ERROR 5202`。時區要看 `SHOW timezone` 或 `SHOW ALL`（後者會列出 `timezone | America/New_York` 這樣的實際值）。

順帶一個有用的開關：**固定偏移的 session 時區**，不套 DST 規則。

```sql
=> SET TIME ZONE INTERVAL '8 hours' HOUR TO MINUTE;
=> SHOW timezone;
 timezone | +08:00
```

對台灣這種全年單一偏移的環境，這比 `Asia/Taipei` 更不容易受 tzdata 更新影響；代價是它也不會幫你處理任何歷史規則變更。

## 效能：100 萬列分組，明確轉換多花 22.8 ms

同一張 1,000,000 列的 `timestamptz` 表，兩種寫法各跑四次（`\timing`，UTC session）：

| 寫法 | 四次實測 | 平均 |
|---|---|---|
| `GROUP BY ts_tz::date`（跟 session 走） | 47.590 / 47.422 / 48.029 / 47.620 ms | **47.67 ms** |
| `GROUP BY (ts_tz AT TIME ZONE 'Asia/Taipei')::date` | 70.295 / 70.613 / 70.613 / 70.349 ms | **70.47 ms** |

多 `22.80 ms`，`+47.8%`。這個成本是**每一列都要做一次時區轉換**，而且分組鍵從 13 組變成 12 組（跨日邊界不同），所以不能只看百分比。

計畫形狀沒有變——轉換是 scan 之後的 scalar：

```
+-GROUPBY HASH (LOCAL RESEGMENT GROUPS) [Cost: 630, Rows: 10K (NO STATISTICS)]
|  Group By: ("timezone"('Asia/Taipei', big.ts_tz))::date
| +---> STORAGE ACCESS for big [Cost: 604, Rows: 10K (NO STATISTICS)]
| |      Projection: article_lab_tz.big_super
```

值得注意的是 `"timezone"('Asia/Taipei', big.ts_tz)` 變成一個函式呼叫，**最佳化器無法把它下推成 scan 條件**。所以：

- 如果查詢要經常用「台北日」篩選或分組，**在 ETL 落地時就多存一個 `local_date`（`DATE`）欄位**，並讓它成為 projection 的排序或分區鍵；查詢端就只是一個 `DATE` 比較。
- 如果只是偶爾的人工查詢，多 48% 也無所謂，直接寫明確轉換，換取正確性。
- 不要在 `WHERE` 裡對欄位做轉換再過濾（`WHERE (ts_tz AT TIME ZONE 'Asia/Taipei')::date = '2026-12-07'`），那等於放棄所有 prune；改成半開區間。

## 常見錯誤與反模式

1. **用 `current_date` / `now()::date` 當「今天」。** 它跟著 session 走。實測台北 05:09 時，UTC session 的 `current_date` 是 `2026-12-07`，日報因此只回 6 筆（正確 10 筆）。
2. **`TIMESTAMPTZ` 字面值不帶 offset。** `TIMESTAMPTZ '2026-01-01 03:00:00'` 在兩個 session 差 `28,800` 秒。寫入端一定要帶 `+08` 或明確 `AT TIME ZONE`。
3. **`AT TIME ZONE` 方向搞反、或套兩次。** 一次得到 `2026-01-01 03:00`，兩次得到 `2025-12-31 19:00+00`。`WHERE` 兩邊型別不同時，編譯器不會救你。
4. **用 `ts::date` 做日彙總。** 10 筆事件在 UTC session 被拆成 6 + 4；正確寫法是 `(ts AT TIME ZONE 'Asia/Taipei')::date`，兩個 session 都回 10 筆。
5. **以為 `interval '1 day'` 會保留牆上時間。** 25.4 文件這樣寫，但本機實測是 +24 小時：`12:00-05` → `13:00-04`。跨 DST 的日曆運算要先轉 `TIMESTAMP`。
6. **用 `extract(epoch)` 做去重鍵。** 秋退的重複小時會讓兩個不同瞬間拿到同一個 epoch（`1793512800`），去重會誤刪一筆。
7. **想用 `timestamptz` 當分區鍵。** `PARTITION BY date_trunc('month', ts_tz)` 與 `PARTITION BY (ts_tz::timestamp)` 都是 `ERROR 2552: Cannot use meta function or non-deterministic function in PARTITION BY expression`。分區鍵必須是對同一瞬間永遠同值的表達式，所以時間分區要用 `TIMESTAMP` 欄位或整數鍵。

## 風險與建議

**現在就能做（唯讀、低風險）**

- 盤點時間欄位型別：`SELECT table_schema, table_name, column_name, data_type FROM v_catalog.columns WHERE data_type ILIKE '%timestamp%'`，把 `timestamp`（無時區）的欄位列出來，逐欄確認它是不是「事件時間」。
- 找出用本地時間當日界的查詢：搜尋 `::date`、`current_date`、`date_trunc('day'` 這幾個字串，確認每一個都帶了明確時區。
- 對帳：同一段時間用 `ts::date` 與 `(ts AT TIME ZONE 'Asia/Taipei')::date` 各下一次 `count(*)`，數字不同就是有跨日邊界的資料被算錯。

**需要變更（要窗口、要核准）**

- 把 `TIMESTAMP` 欄位改成 `TIMESTAMPTZ` 是 catalog 變更，會影響既有 projection 與查詢；先在新表驗證，再走 `ALTER TABLE ... ALTER COLUMN ... SET DATA TYPE timestamptz` 的維護窗口。
- 在 ETL 增加 `local_date DATE` 欄位並調整 projection 排序／分區鍵，屬於設計變更，要先估算儲存與 rebuild 時間（本文未實測 rebuild 成本）。
- 調整資料庫或使用者的預設 `TimeZone` 會影響所有既有連線與應用程式；本文只驗證了 session 層級的 `SET TIME ZONE`，**沒有**測試 `ALTER DATABASE`，請在測試環境另行驗證。

## 參考資料

- Vertica 25.4「TIMESTAMP AT TIME ZONE」（兩個方向的定義、`TIMESTAMP` 與 `TIMESTAMPTZ` 的差異）：<https://docs.vertica.com/25.4.x/en/sql-reference/data-types/datetime-data-types/timestamp-time-zone/>
- Vertica 25.4「Date/time functions」（DST 說明；本文第 6 節指出其 `INTERVAL '1 day'` 範例與 25.4.0-0 實測不符）：<https://docs.vertica.com/25.4.x/en/sql-reference/functions/data-type-specific-functions/datetime-functions/>
- Vertica 25.4「Partitioning tables」（分區鍵必須是 deterministic 表達式）：<https://docs.vertica.com/25.4.x/en/admin/partitioning-tables/>
