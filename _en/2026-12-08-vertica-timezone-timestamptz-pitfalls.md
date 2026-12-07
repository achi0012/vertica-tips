---
layout: post_en
title: "Time Zones in Vertica: The Same 05:00 Report Returns 6 Rows From a UTC Session and 10 From Taipei"
date: 2026-12-08 05:00:00 +0800
categories: vertica sql
tags: [vertica, timezone, timestamptz, utc, date-trunc, sql]
description: "Measured on a single-node 25.4.0-0 instance: ten events that all belong to 2026-12-07 in Taipei return 6 rows from a UTC session and 10 from a Taipei session when the report is written with current_date, because a UTC 'day' runs from 08:00 to 08:00 local. Grouping 24 Taipei New Year rows by extract(year) puts 8 of them in 2025 from a UTC session. Also covers the two directions of AT TIME ZONE, the month and week boundaries DATE_TRUNC shifts, the 23- and 25-hour days around DST, the epoch collapse in the repeated hour, and the 22.8 ms (+47.8%) that an explicit conversion adds to a 1,000,000-row GROUP BY."
image: /assets/images/og/vertica-timezone-timestamptz-pitfalls-en.png
faq:
  - q: "What is the difference between TIMESTAMPTZ and TIMESTAMP?"
    a: "TIMESTAMP stores only a wall-clock value with no offset, so the same value prints as 2026-01-01 03:00:00 in ROC, UTC, and America/New_York sessions alike. TIMESTAMPTZ stores an absolute instant, so the same value renders as 2026-01-01 03:00, 2025-12-31 19:00, and 2025-12-31 14:00 in those three sessions. Use TIMESTAMPTZ whenever the value is a moment in time; use TIMESTAMP only when the local wall clock is itself the data."
  - q: "Why does a report run from a UTC session lose a day?"
    a: "Because current_date follows the session time zone. Running the same 'yesterday' report at 05:09 Taipei (21:09 UTC the previous day), the UTC session saw current_date = 2026-12-07 and a window covering 12-06 08:00 to 12-07 08:00 local, returning 6 rows; the Taipei session saw 2026-12-08 and the full local day 12-07, returning 10. The 10 is correct — the missing 4 rows all fall between 00:00 and 08:00."
  - q: "Which direction does AT TIME ZONE convert?"
    a: "It depends on the input type. TIMESTAMPTZ AT TIME ZONE 'X' returns a TIMESTAMP: the wall-clock reading of that instant in X. TIMESTAMP AT TIME ZONE 'X' returns a TIMESTAMPTZ: X's wall-clock reading interpreted as an instant. Applying it once to 2026-01-01 03:00+08 with 'Asia/Taipei' gives 2026-01-01 03:00; applying the same expression twice gives 2025-12-31 19:00+00, so it does not round-trip."
  - q: "What happens when you add interval '1 day' to a TIMESTAMPTZ across DST?"
    a: "The 25.4 documentation says the wall-clock time is preserved, but on 25.4.0-0 the measurement is a flat 24 hours: 2026-03-07 12:00-05 plus interval '1 day' gives 2026-03-08 13:00-04, identical to interval '24 hours' and '1 day 00:00:00'. The documentation's own 2014-04-02 12:00-07 example also returns 13:00-06 under a CST7CDT session, not the 12:00-06 it claims."
  - q: "Can extract(epoch) be wrong because of the session time zone?"
    a: "Yes, but only inside the DST repeated hour. From an America/New_York session, 2026-11-01 05:00Z and 06:00Z — both 01:00 local — return 1793512800 from extract(epoch), collapsing two distinct instants into one value. The same rows from a UTC or Asia/Taipei session return 1793509200 and 1793512800, which are correct."
---

<!--more-->

## The short answer

Time zone bugs almost never raise an error. They hand you a plausible number and let the reconciliation meeting find it. Every claim below was measured on `v25.4.0-0`:

| Scenario | Measured result |
|---|---|
| 10 events on `2026-12-07` (Taipei), "yesterday" report built on `current_date` | UTC session **6 rows**, Taipei session **10 rows** — 10 is correct |
| 24 hourly Taipei New Year rows, `extract(year from ts_tz)` | UTC session **2025 = 8, 2026 = 16** |
| The same 10 events grouped by `ts_tz::date` | UTC session **12-06 = 6, 12-07 = 4** |
| 1,000,000 rows `GROUP BY` date, explicit conversion vs session-local | 47.67 ms vs 70.47 ms (**+22.80 ms, +47.8%**) |
| DST spring-forward and fall-back days | 23 hours and 25 hours (`82,800` / `90,000` seconds) |

If you remember one sentence: **TIMESTAMP stores what the clock on the wall said, TIMESTAMPTZ stores which instant it was — and `current_date`, `date_trunc`, `::date`, and `extract(epoch)` all follow the session time zone.**

## Test environment

- Vertica Analytic Database `v25.4.0-0`, single-node Community Edition.
- Default session time zone `ROC` (UTC+8, verbatim from `SHOW timezone`), which prints identically to `Asia/Taipei`.
- Test schema `article_lab_tz`, dropped with `DROP SCHEMA ... CASCADE` at the end and confirmed gone from `v_catalog.schemata`.
- Tables: `events` (3 rows, one event time stored both as `timestamp` and `timestamptz`), `day_events` (10 rows spread across `2026-12-07` Taipei), `year_events` (24 hourly rows on `2026-01-01` Taipei), `ny_hours` / `ny_hours_nov` (50 rows each around the New York DST changes), `big` (1,000,000 `timestamptz` rows, one second apart).

![The same instant as TIMESTAMP and TIMESTAMPTZ in three sessions, plus the measured grouping differences]({{ '/assets/images/timezone-instant-vs-wallclock.svg' | relative_url }}){: loading="lazy" }

## The core idea: three places apply a time zone

A time zone is not a column attribute. It is **three separate conversion points**:

```
literal on write ──①──> storage ──②──> display / cast to text
                          │
                          └──③──> functions (date_trunc / extract / ::date)
```

Each point is independent, and getting any one of them wrong is enough:

| | `TIMESTAMP` | `TIMESTAMPTZ` |
|---|---|---|
| Stored as | exactly the wall clock you supplied | the absolute instant, in UTC (8 bytes) |
| Offset | none | present; applied at display time |
| Same value, different session | identical output | different output |
| Good for | "local time is the data" (a store opens at 09:00) | event time, cross-region reporting, audit |

**① Write.** A `TIMESTAMPTZ` literal with no offset, such as `TIMESTAMPTZ '2026-01-01 03:00:00'`, is interpreted in the session time zone. The same statement produced epoch `1767236400` in a UTC session and `1767207600` in a Taipei session — `28,800` seconds apart. This is how the same ETL job loads different data on the test box and in production.

**② Display.** A `TIMESTAMPTZ` has no inherent appearance; `+08` and `-05` are computed on output.

**③ Functions.** The easiest to miss. `date_trunc('day', ts_tz)`, `ts_tz::date`, `extract(year from ts_tz)`, and `current_date` all resolve against the session time zone.

## Step by step

### 1. One data set, four sessions, four appearances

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

The `ts` column is identical in every session; the `ts_tz` column changes date per row. Row 3 is the one people misread: it was written as `2026-07-01 12:00-04` (noon in New York) and shows as 2 July in Taipei — **both are correct, because they describe the same instant.**

### 2. The two directions of `AT TIME ZONE`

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

The two directions are exact opposites:

| Expression | Returns | Meaning |
|---|---|---|
| `timestamptz AT TIME ZONE 'X'` | `TIMESTAMP` | what the clock in X reads at that instant |
| `timestamp AT TIME ZONE 'X'` | `TIMESTAMPTZ` | X's wall-clock reading, treated as an instant |

So two `AT TIME ZONE 'Asia/Taipei'` calls in one statement can do opposite things depending on the type on the left. And **applying it twice does not get you back**:

```sql
=> SELECT TIMESTAMPTZ '2026-01-01 03:00:00+08' AT TIME ZONE 'Asia/Taipei' AS once,
          (TIMESTAMPTZ '2026-01-01 03:00:00+08' AT TIME ZONE 'Asia/Taipei')
            AT TIME ZONE 'Asia/Taipei' AS twice;

        once         |         twice
---------------------+------------------------
 2026-01-01 03:00:00 | 2025-12-31 19:00:00+00
```

The second call reads "03:00 in Taipei" as a Taipei wall clock again and pushes it another 8 hours. This shows up most often in `WHERE` clauses: `WHERE ts_tz AT TIME ZONE 'UTC' > now() AT TIME ZONE 'UTC'` looks symmetrical and compares two different types.

### 3. Three `DATE_TRUNC` boundaries: month, week, year

**(a) Month.** Same instant, `2026-01-01 03:00+08`:

```sql
-- session UTC
 date_trunc('month', TIMESTAMPTZ '2026-01-01 03:00:00+08') = 2025-12-01 00:00:00+00
-- session Asia/Taipei
 date_trunc('month', TIMESTAMPTZ '2026-01-01 03:00:00+08') = 2026-01-01 00:00:00+08
```

A New Year's morning event lands in **the previous month** from a UTC session. Monthly revenue reports run that way book the first hours of the month into the previous one.

**(b) Week.** `2026-12-07` is a Monday; an event at 00:30 belongs to "this week" in Taipei and "last week" in UTC:

```sql
-- session UTC
 date_trunc('week', TIMESTAMPTZ '2026-12-07 00:30:00+08') = 2026-11-30 00:00:00+00
-- session Asia/Taipei
 date_trunc('week', TIMESTAMPTZ '2026-12-07 00:30:00+08') = 2026-12-07 00:00:00+08
```

A whole week apart. A weekly "new this week" report drops everything that happened early Monday.

**(c) Year.** 24 hourly rows on `2026-01-01` Taipei:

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

The 8 rows from `00:00` to `07:00` (one third of the day) are still 2025-12-31 in UTC. Year-end close written that way makes the New Year's Eve transactions vanish.

### 4. A real case from this morning: 6 rows vs 10 rows

This is not hypothetical. This article was written at `05:09` Taipei, when `now()` in UTC was `2026-12-07 21:09`. One scheduled report, differing only in the connection's session time zone:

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

All 10 rows belong to local `2026-12-07`; 10 is the right answer. The UTC session reports 6 because it is asking about "UTC 12-06", a window that maps to **12-06 08:00 through 12-07 08:00** local: the first 8 hours belong to 12-06, the last 8 to 12-07. The day is cut in half and both days are wrong.

Eight hours is not a rounding error — it is a third of a working day, and it is the most common "why is yesterday evening missing" complaint a daily revenue report gets.

### 5. The defensive form: don't ask the database what day it is

The fix is not "remember to set the session time zone", it is **making the query carry its own zone**. This version returns the same result even from a UTC session:

```sql
-- session UTC, identical result to the Taipei session
=> SELECT (now() AT TIME ZONE 'Asia/Taipei')::date AS local_today;
 2026-12-08

=> SELECT count(*) FROM article_lab_tz.day_events
   WHERE ts_tz >= (((now() AT TIME ZONE 'Asia/Taipei')::date - 1)::timestamp
                     AT TIME ZONE 'Asia/Taipei')
     AND ts_tz <  (((now() AT TIME ZONE 'Asia/Taipei')::date)::timestamp
                     AT TIME ZONE 'Asia/Taipei');
 10
```

Three rules:

1. **Time columns are always `TIMESTAMPTZ`**, and literals always carry an offset (`'2026-12-07 00:00:00+08'`). Never leave it for the session to guess.
2. **"Which day" is `(ts AT TIME ZONE 'Asia/Taipei')::date`**, never `ts::date`, `current_date`, or `date_trunc('day', ts)`.
3. **Windows are half-open** — `>= start AND < end`, both sides built with `TIMESTAMP ... AT TIME ZONE 'Asia/Taipei'`. Skip `BETWEEN`.

### 6. DST: the 23-hour and 25-hour days

Taiwan has no daylight saving time, so local testing never reveals this; the moment data comes from New York, London, or Sydney, it appears. In 2026 the US East Coast springs forward on 8 March at 02:00 and falls back on 1 November at 02:00.

```sql
-- session America/New_York
-- spring forward: 2026-03-08
 instants | distinct_hours |     first_local     |     last_local
----------+----------------+---------------------+---------------------
       23 |             23 | 2026-03-08 00:00:00 | 2026-03-08 23:00:00

-- fall back: 2026-11-01
       25 |             24 | 2026-11-01 00:00:00 | 2026-11-01 23:00:00
```

Generating hourly instants and casting them with `TIMESTAMP ... AT TIME ZONE 'America/New_York'` gives only 23 distinct hours in spring (02:00 does not exist) and 25 instants in autumn (01:00 happens twice, so `distinct_hours` stays at 24). In seconds:

```sql
 spring_day | fall_day
------------+-----------
82800.000000 | 90000.000000
```

**A time that does not exist is pushed forward.** `TIMESTAMP '2026-03-08 02:30:00' AT TIME ZONE 'America/New_York'` returns `2026-03-08 07:30:00+00`, which is 03:30 EDT. You wrote 02:30; the database gave you 03:30.

**A repeated time resolves to the second occurrence.** `TIMESTAMP '2026-11-01 01:30:00' AT TIME ZONE 'America/New_York'` returns `2026-11-01 06:30:00+00` (EST, -05), not the earlier EDT instant. Any reconstruction of that hour from "local time plus zone name" puts half the rows in the wrong hour.

**Does adding a day mean adding 24 hours? Here, yes.** The 25.4 "Date/time functions" page states that `INTERVAL '1 day'` preserves the wall clock across DST and shows `2014-04-02 12:00-07 + INTERVAL '1 day'` producing `2014-04-03 12:00-06`. On this `v25.4.0-0` all three spellings agree with each other:

```sql
-- session America/New_York
 base                    | plus_1day               | plus_24h
-------------------------+-------------------------+-------------------------
 2026-03-07 12:00:00-05  | 2026-03-08 13:00:00-04  | 2026-03-08 13:00:00-04
```

The documentation example itself, run under a `CST7CDT` session, also returns the shifted value:

```sql
 TIMESTAMP WITH TIME ZONE '2014-04-02 12:00-07' + INTERVAL '1 day' = 2014-04-03 13:00:00-06
```

The page says `12:00-06`; the engine returned `13:00-06`. **Measure this on your own build rather than trusting the example.** To preserve the wall clock, convert to `TIMESTAMP` first:

```sql
=> SELECT (date_trunc('day', TIMESTAMPTZ '2026-03-08 12:00:00-04' AT TIME ZONE 'America/New_York')
           + interval '1 day') AT TIME ZONE 'America/New_York';
 2026-03-09 00:00:00-04
```

The same arithmetic on the `TIMESTAMPTZ` directly returns `2026-03-09 01:00:00-04`, so a "add one day" loop drifts a little further every year.

### 7. `extract(epoch)` collapses the repeated hour

This was the surprise of the session. On fall-back day, local `01:00` happens twice:

```sql
-- session America/New_York
    instant_utc     |     local_naive     |   epoch_session
---------------------+---------------------+-------------------
 2026-11-01 05:00:00 | 2026-11-01 01:00:00 | 1793512800.000000
 2026-11-01 06:00:00 | 2026-11-01 01:00:00 | 1793512800.000000
```

Both epochs are identical, even though `AT TIME ZONE 'UTC'` clearly shows them an hour apart. From a UTC or Taipei session the same rows are correct:

```sql
-- session UTC
 2026-11-01 05:00:00+00 | 1793509200.000000
 2026-11-01 06:00:00+00 | 1793512800.000000
```

In other words, `extract(epoch from timestamptz)` converts to the session's local time and then treats that as UTC to compute the epoch, so the repeated hour cannot be distinguished and both rows land on the second occurrence (`1793512800`, i.e. `06:00Z`). `date_part('epoch', ...)` behaves the same way (both rows returned `1793512800`).

Practical advice: **take epochs in a UTC session, or convert first** — but note that `extract(epoch from timestamp)` treats a naive value as session-local, so that path is only safe in UTC. The robust design keeps storage and computation in UTC and converts exactly once, at the display layer.

### 8. Two small traps worth knowing

**(a) There is no `pg_typeof`.** You cannot confirm a column type with it:

```sql
=> SELECT pg_typeof(1);
ERROR 3457:  Function pg_typeof(int) does not exist, or permission is denied for pg_typeof(int)
```

Use `\d <table>`; in `events`, `ts` is `timestamp` and `ts_tz` is `timestamptz`, and both report 8 bytes. **Same size, different semantics** — which is exactly why this is hard to spot.

**(b) `configuration_parameters` has no timezone row.** `SELECT ... WHERE parameter_name ILIKE '%zone%'` returns 0 rows, and `get_config_parameter('TimeZone')` fails with `ERROR 5202`. Read `SHOW timezone`, or `SHOW ALL`, which lists an actual value such as `timezone | America/New_York`.

One genuinely useful switch: **a fixed-offset session time zone**, with no DST rules.

```sql
=> SET TIME ZONE INTERVAL '8 hours' HOUR TO MINUTE;
=> SHOW timezone;
 timezone | +08:00
```

For a country with a single offset all year, that is more robust than `Asia/Taipei` against tzdata updates; the trade-off is that it also will not honour any historical rule change.

## Performance: 22.8 ms more for an explicit conversion on 1M rows

Same 1,000,000-row `timestamptz` table, two formulations, four runs each (`\timing`, UTC session):

| Formulation | Four runs | Mean |
|---|---|---|
| `GROUP BY ts_tz::date` (follows the session) | 47.590 / 47.422 / 48.029 / 47.620 ms | **47.67 ms** |
| `GROUP BY (ts_tz AT TIME ZONE 'Asia/Taipei')::date` | 70.295 / 70.613 / 70.613 / 70.349 ms | **70.47 ms** |

That is `22.80 ms` more, `+47.8%` — and note the grouping changes from 13 buckets to 12, because the day boundaries move, so the percentage is not the whole story.

The plan shape does not change; the conversion is a scalar above the scan:

```
+-GROUPBY HASH (LOCAL RESEGMENT GROUPS) [Cost: 630, Rows: 10K (NO STATISTICS)]
|  Group By: ("timezone"('Asia/Taipei', big.ts_tz))::date
| +---> STORAGE ACCESS for big [Cost: 604, Rows: 10K (NO STATISTICS)]
| |      Projection: article_lab_tz.big_super
```

What matters is that `"timezone"('Asia/Taipei', big.ts_tz)` becomes a function call the optimiser **cannot push down into the scan**. Consequences:

- If queries routinely filter or group by "Taipei day", **materialise a `local_date` (`DATE`) column during ETL** and make it part of the projection's sort order or partition key. The query then compares dates.
- For occasional ad-hoc queries, paying 48% for correctness is fine — write the explicit conversion.
- Never convert a column and then filter on it (`WHERE (ts_tz AT TIME ZONE 'Asia/Taipei')::date = '2026-12-07'`); that gives up every pruning opportunity. Use a half-open range instead.

## Common mistakes and anti-patterns

1. **Treating `current_date` / `now()::date` as "today".** It follows the session. At 05:09 Taipei, a UTC session's `current_date` was `2026-12-07`, so the report returned 6 rows instead of 10.
2. **`TIMESTAMPTZ` literals without an offset.** `TIMESTAMPTZ '2026-01-01 03:00:00'` differed by `28,800` seconds between two sessions. Always write `+08`, or convert explicitly.
3. **Reversing `AT TIME ZONE`, or applying it twice.** Once gives `2026-01-01 03:00`; twice gives `2025-12-31 19:00+00`. When the two sides of a `WHERE` have different types, nothing will warn you.
4. **Aggregating with `ts::date`.** The 10 events split 6 + 4 from a UTC session; `(ts AT TIME ZONE 'Asia/Taipei')::date` returns 10 in both sessions.
5. **Assuming `interval '1 day'` preserves the wall clock.** The 25.4 documentation says so, but the measurement is +24 hours: `12:00-05` becomes `13:00-04`. Convert to `TIMESTAMP` for calendar arithmetic across DST.
6. **Using `extract(epoch)` as a deduplication key.** The repeated fall-back hour gives two distinct instants the same epoch (`1793512800`), and deduplication silently drops one.
7. **Using `timestamptz` as a partition key.** Both `PARTITION BY date_trunc('month', ts_tz)` and `PARTITION BY (ts_tz::timestamp)` fail with `ERROR 2552: Cannot use meta function or non-deterministic function in PARTITION BY expression`. The key must produce the same value for the same instant forever, so time partitioning uses a `TIMESTAMP` column or an integer key.

## Risks and recommendations

**Safe to do now (read-only)**

- Inventory the time columns: `SELECT table_schema, table_name, column_name, data_type FROM v_catalog.columns WHERE data_type ILIKE '%timestamp%'`, then review every plain `timestamp` column to decide whether it is really an event time.
- Find queries that use a local day boundary: search for `::date`, `current_date`, and `date_trunc('day'`, and confirm each one carries an explicit zone.
- Reconcile: run `count(*)` for the same period with `ts::date` and with `(ts AT TIME ZONE 'Asia/Taipei')::date`. Any difference is data crossing a day boundary.

**Requires change control**

- Converting a `TIMESTAMP` column to `TIMESTAMPTZ` is a catalog change that touches projections and queries; validate on a copy, then schedule `ALTER TABLE ... ALTER COLUMN ... SET DATA TYPE timestamptz`.
- Adding a `local_date DATE` column and rebuilding projections around it is a design change; estimate storage and rebuild time first (rebuild cost was not measured here).
- Changing the database or user default `TimeZone` affects every existing connection and application. This article only measured session-level `SET TIME ZONE`; `ALTER DATABASE` was **not** tested and should be validated separately.

## References

- Vertica 25.4 "TIMESTAMP AT TIME ZONE" (both directions, and the `TIMESTAMP` vs `TIMESTAMPTZ` distinction): <https://docs.vertica.com/25.4.x/en/sql-reference/data-types/datetime-data-types/timestamp-time-zone/>
- Vertica 25.4 "Date/time functions" (DST notes; section 6 above shows its `INTERVAL '1 day'` example does not match 25.4.0-0): <https://docs.vertica.com/25.4.x/en/sql-reference/functions/data-type-specific-functions/datetime-functions/>
- Vertica 25.4 "Partitioning tables" (partition keys must be deterministic expressions): <https://docs.vertica.com/25.4.x/en/admin/partitioning-tables/>
