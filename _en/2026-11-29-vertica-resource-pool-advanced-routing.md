---
layout: post_en
title: "Advanced Vertica Resource Pools: CASCADE Subpools, Runtime Routing, and Queuing"
date: 2026-11-29 05:00:00 +0800
categories: vertica performance
tags: [vertica, resource-pool, cascade, routing-rules, priority, concurrency]
description: "The introductory material stops at five parameters; this article measures the relationships between pools. Creating a 10% parent plus 4% and 3% CASCADE subpools shrank general by 17%, not 10%, because subpool memory is deducted a second time. ALTER USER ... RESOURCE POOL fails with ERROR 9662 until you GRANT USAGE ON RESOURCE POOL, roles cannot hold pools at all in 25.4, and ROUTING RULE is not the query-routing mechanism people assume."
image: /assets/images/og/vertica-resource-pool-advanced-routing-en.png
faq:
  - q: "Is CASCADE subpool memory deducted from the parent pool or from general?"
    a: "Both. Measured here: after creating a 10% lab_parent plus 4% lab_etl and 3% lab_bi with CASCADE TO lab_parent, general dropped from 25,598,220 KB to 20,737,100 KB, exactly 17%. The parent kept its full 10% memory_size_kb; the children were not subtracted from it."
  - q: "Does Vertica reject subpools whose MEMORYSIZE exceeds the parent?"
    a: "No. Subpools totalling 14% under a 10% parent were created without any error, and the parent memory_size_kb never changed. The overlap only matters when both actually contend for memory at runtime."
  - q: "Why does ALTER USER ... RESOURCE POOL fail?"
    a: "Because GRANT USAGE ON RESOURCE POOL is missing. A bare ALTER returns ERROR 9662: Cannot set resource pool: user lab_etl_user lacks privileges on resource pool lab_etl, and the HINT tells you to grant that USAGE first. The ALTER succeeds only after the grant."
  - q: "Why is an existing session still capped after I change its user's resource pool?"
    a: "Because the pool is bound at connection time. In one vsql session we changed the user's pool and reran the same query; it still returned ERROR 3326: Execution time exceeded run time cap of 00:00:03. You must reconnect for the new pool to apply."
  - q: "With MAXCONCURRENCY 1, does the second query wait or fail immediately?"
    a: "It depends on QUEUETIMEOUT. With 00:00:05 the second query sat in v_monitor.resource_queues for 5.01 seconds and then returned ERROR 3587 (Queries Exceeded: Requested = 1, Free = 0). With 00:00:30 the same query waited about 6.5 seconds, ran, and finished in 14.91 seconds."
---

<!--more-->

## 1. The short version

Most resource-pool guides stop at "here are the five parameters". The damage usually comes from the relationships between pools, and from "I changed it, why is nothing different?". I built five pools and two test users on the local testdb and measured six things:

1. **Subpool memory is deducted twice.** A 10% parent plus 4% and 3% `CASCADE TO` children took `general` from 25,598,220 KB down to 20,737,100 KB — exactly 17% (10+4+3). The parent still reports its full 10%; the children were not carved out of it.
2. **Oversubscription is accepted.** Children totalling 14% under a 10% parent were created without an error, and the parent `memory_size_kb` did not move. The overlap only bites under real contention.
3. **Query budget is computed, not configured.** Measured `query_budget_kb = memory_size_kb ÷ planned_concurrency`: 1,143,793 ÷ 6 = 190,632. `general` also applies a 0.95 factor (25,598,220 × 0.95 ÷ 4 = 6,079,577).
4. **Assigning a pool to a user needs a grant on the pool.** `ALTER USER ... RESOURCE POOL` returns `ERROR 9662`, and the HINT literally says to run `GRANT USAGE ON RESOURCE POOL`.
5. **Roles cannot hold pools.** In 25.4.0-0 both `CREATE ROLE ... RESOURCE POOL` and `ALTER ROLE ... RESOURCE POOL` are syntax errors, and `v_catalog.roles` has no `resource_pool` column. Role-based separation has to go through users.
6. **`ROUTING RULE` is not query routing.** Its grammar is `ROUTE 'CIDR' TO <load balance group>` and it steers connections to subclusters. On this single-node Enterprise database `v_catalog.subclusters` has 0 rows, so the whole feature is not applicable here.

Two operational findings matter for on-call: **the pool is bound at connection time** (a changed pool does not affect an existing session, which keeps hitting the old `RUNTIMECAP` with `ERROR 3326`), and **`MAXCONCURRENCY` overflow produces `ERROR 3587`, not a longer wait**.

## 2. Environment and method

| Item | Value |
|---|---|
| Version | Vertica Analytic Database v25.4.0-0 (Community Edition) |
| Node | `v_testdb_node0001`, single node, 6 cores |
| Physical memory | 32,969,703,424 bytes (30.71 GiB) |
| Pool percentage basis | 28,594,830 KB (27.27 GiB, about 88.8% of physical) |
| Pre-existing pools | 9 (`general`, `tm`, `sysquery`, `recovery`, `refresh`, `blobdata`, `dbd`, `jvm`, `metadata`) |
| Test objects | `article_lab_rp` schema, 10 pools (some dropped mid-experiment), 2 users |
| Cleanup | All dropped; `general` back at 25,598,220 KB |

The percentage basis is derived, not documented: a pool created with `MEMORYSIZE '10%'` reports 2,859,483 KB, so 100% is 28,594,830 KB. That is not physical RAM; it is what Vertica considers allocatable.

```sql
=> SELECT version();
 Vertica Analytic Database v25.4.0-0
=> SELECT host_name, processor_core_count, total_memory_bytes FROM v_monitor.host_resources;
 192.168.100.9 | 6 | 32969703424
=> SELECT pool_name, memory_size_kb FROM v_monitor.resource_pool_status WHERE pool_name='general';
 general | 25598220
```

## 3. Parent and child pools: where the memory actually comes from

### 3.1 Three pools, one shrinking general

```sql
=> CREATE RESOURCE POOL lab_parent MEMORYSIZE '10%';
=> CREATE RESOURCE POOL lab_etl    MEMORYSIZE '4%' CASCADE TO lab_parent;
=> CREATE RESOURCE POOL lab_bi     MEMORYSIZE '3%' CASCADE TO lab_parent;
```

The resulting state:

```
 pool_name  | memory_size_kb | memory_size_actual_kb | max_memory_size_kb | query_budget_kb | planned_concurrency
------------+----------------+-----------------------+--------------------+-----------------+---------------------
 general    |       20737100 |              20737100 |           20737100 |         4925061 |                   4
 lab_bi     |         857844 |                857844 |           21594944 |          142974 |                   6
 lab_etl    |        1143793 |               1143793 |           21880893 |          190632 |                   6
 lab_parent |        2859483 |               2859483 |           23596583 |          476580 |                   6
```

Three numbers deserve attention:

![CASCADE subpools and general memory: a 10% parent plus 4% and 3% children reduces general by 17%, not 10%]({{ '/assets/images/rp-cascade-memory.svg' | relative_url }}){: loading="lazy" }

- `general` went from **25,598,220** to **20,737,100**, a 4,861,120 KB drop equal to **17%** of the basis: 10% + 4% + 3%. The subpools' 7% was deducted a second time.
- `lab_parent` is still the full **2,859,483 KB** (10%). The children were not subtracted from the parent's `memory_size_kb`.
- All three new pools report `planned_concurrency = 6`, which is `nproc`; `general` is at 4 from its existing configuration.

Structurally the catalog says "a 10% parent containing a 4% and a 3% block", but from `general`'s point of view all 17% is gone. This is not a bug; it is how guaranteed reservations are accounted. Every pool's `MEMORYSIZE` is its own reservation, and the parent's 10% belongs to the parent. The practical rule: **when planning, assume `general` loses parent plus all children, not just the parent.**

I expected `general` to land at 79.5%; it measured 72.5%, and the 7-point gap is exactly the two subpools.

### 3.2 Oversubscription: accepted, but not free

```sql
=> CREATE RESOURCE POOL lab_adhoc MEMORYSIZE '5%' CASCADE TO lab_parent;
CREATE RESOURCE POOL
```

The four children now total 14% under a 10% parent. The statement succeeded, the parent still reports 2,859,483 KB, and `general` dropped another 5% to 18,735,463 KB. DDL does not block this because the children rarely peak together — but it means "the numbers add up" is not a safety property. Under simultaneous load, only `PRIORITY` and runtime acquisition decide who wins.

Conversely, if your subpools exceed the parent by design, `CASCADE TO` is only a lineage marker; it enforces nothing. Limits come from `MAXMEMORYSIZE` and `MAXQUERYMEMORYSIZE`.

### 3.3 A parent with only MAXMEMORYSIZE

```sql
=> CREATE RESOURCE POOL lab_parent2 MAXMEMORYSIZE '8%';
=> CREATE RESOURCE POOL lab_child2 MEMORYSIZE '2%' CASCADE TO lab_parent2;

 pool_name   | memory_size_kb | memory_size_actual_kb | max_memory_size_kb | query_budget_kb
-------------+----------------+-----------------------+--------------------+-----------------
 lab_child2  |         571896 |                571896 |           20737100 |           95316
 lab_parent2 |              0 |                     0 |            2287586 |          362201
```

A parent with only a cap reports **0** reservation, and the child's 2% came out of `general` again (another 571,896 KB). That shape expresses "this pool may use up to 8% but reserves nothing"; it is a poor parent for subpools.

### 3.4 A child with CASCADE TO and no MEMORYSIZE

```sql
=> CREATE RESOURCE POOL lab_child3 CASCADE TO lab_parent;

 pool_name  | memory_size_kb | max_memory_size_kb | query_budget_kb
------------+----------------+--------------------+-----------------
 lab_child3 |              0 |           20165204 |         3192824
```

Zero reservation, but it can borrow up to 20,165,204 KB (the `general` figure at the time), and its `query_budget_kb` is 3,192,824 — "borrowable ceiling × 0.95 ÷ 6". Easy to misread: a pool with `memory_size_kb = 0` does not mean each of its queries gets almost nothing.

## 4. The arithmetic of query budget and concurrency

`query_budget_kb` is the memory a single query may take up front inside the pool.

| Pool | memory_size_kb | planned_concurrency | query_budget_kb | Relationship |
|---|---:|---:|---:|---|
| `lab_etl` | 1,143,793 | 6 | 190,632 | = 1,143,793 ÷ 6 |
| `lab_bi` | 857,844 | 6 | 142,974 | = 857,844 ÷ 6 |
| `lab_parent` | 2,859,483 | 6 | 476,580 | = 2,859,483 ÷ 6 |
| `general` | 25,598,220 | 4 | 6,079,577 | = 25,598,220 × 0.95 ÷ 4 |

User-created pools divide; `general` carries an extra 0.95 factor. `PLANNEDCONCURRENCY AUTO` resolved to 6 on this 6-core host, so a 4% pool gives each query roughly 186 MB before it has to wait or borrow. That is the first wall you hit when `MAXQUERYMEMORYSIZE` is unset.

It also explains "the pool has 1 GB, why is the query out of memory?": 1 GB is the pool, 190 MB is the per-query starting budget.

## 5. Runtime routing: ROUTING RULE is not what you think

This is the correction that matters most. Plenty of write-ups — including my own planning notes — claim you route queries to a pool by user or role with routing rules. Measured on 25.4.0-0, that is false.

### 5.1 The grammar

```sql
=> CREATE ROUTING RULE lab_rule_x ROUTE TO lab_pool_x ON (user = 'nobody');
ERROR 4856:  Syntax error at or near "to" at character 38
```

`ROUTE` is not followed by a pool name. The correct form takes an address range:

```sql
=> CREATE ROUTING RULE internal_clients ROUTE '192.168.1.0/24' TO group_1;
```

The destination is a load balance group (or a subcluster), never a resource pool. `v_catalog.routing_rules` has exactly three columns: `name`, `source_address`, `destination_name`.

### 5.2 This host has no subcluster to route to

```sql
=> SELECT count(*) FROM v_catalog.subclusters;
 0
=> CREATE LOAD BALANCE GROUP lab_lb WITH SUBCLUSTER default_subcluster FILTER '127.0.0.1/32';
ROLLBACK 9095:  Subcluster "default_subcluster" does not exist
=> CREATE ROUTING RULE lab_route ROUTE '127.0.0.1/32' TO lab_lb2;
ROLLBACK 8852:  Load Balance Group "lab_lb2" does not exist
```

A single-node Enterprise database has no subclusters, so connection-level routing is **not applicable** here rather than misconfigured. The same statements have a target on eondb (3-node EON), which does have `default_subcluster`. 25.4 also rejects `GRANT USAGE ON ROUTING RULE` (syntax error); per the 26.x documentation that belongs to workload routing.

### 5.3 What actually routes a query to a pool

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

Both test users ran the same query, and `v_monitor.resource_acquisitions` recorded them against different pools:

```sql
=> SELECT pool_name, count(*) FROM v_monitor.resource_acquisitions
   WHERE pool_name LIKE 'lab%' GROUP BY 1;
 lab_bi  | 1
 lab_etl | 1
```

### 5.4 Roles cannot hold pools

```sql
=> CREATE ROLE lab_bi_role RESOURCE POOL lab_bi;
ERROR 4856:  Syntax error at or near "RESOURCE" at character 25
=> ALTER ROLE lab_bi_role RESOURCE POOL lab_bi;
ERROR 4856:  Syntax error at or near "RESOURCE" at character 24
```

`v_catalog.roles` has no `resource_pool` column either. In 25.4 the only path is role → user → user's pool; the role itself is not a routing unit.

### 5.5 The pool is bound at connection time

The easiest one to misjudge. Inside one vsql session I ran the same query twice, and between the two runs changed the user from `lab_cap` (3-second `RUNTIMECAP`) to `lab_bi` (no cap) from another connection:

```
=== Q1 before pool change
ERROR 3326:  Execution time exceeded run time cap of 00:00:03
=== Q2 after pool change
ERROR 3326:  Execution time exceeded run time cap of 00:00:03
real 0m16.030s
```

`ALTER USER` succeeded and the catalog changed, yet the second query in the existing session was still killed at 3 seconds. **Reconnect after changing a pool** — including application connection pools — or you will conclude the change did nothing.

## 6. Queuing: MAXCONCURRENCY and QUEUETIMEOUT

Test pool `lab_q`: `MEMORYSIZE '4%'`, `MAXCONCURRENCY 1`, `EXECUTIONPARALLELISM 1`. The workload is a fixed 500-million-row cross-join aggregate that takes 8.5 seconds uncapped.

### 6.1 QUEUETIMEOUT 5 seconds: it fails

Two queries launched 2 seconds apart; the second sat in `v_monitor.resource_queues` for 5 seconds:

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

Three details: `position_in_queue` stayed at 1 (it was the only waiter); `memory_requested_kb` was **190,632**, exactly the pool's `query_budget_kb`; and the error is "insufficient resources", with `Limit = 1, Used = 1` restating `MAXCONCURRENCY`.

### 6.2 QUEUETIMEOUT 30 seconds: it gets in

Same setup, only `QUEUETIMEOUT '00:00:30'`:

```
A wall=8.45s
B wall=14.91s
```

The second query waited about 6.5 seconds (8.45 minus the 2-second launch gap), then ran and returned 500,000,000. **`QUEUETIMEOUT` is how long you may wait, not how long you may run.**

### 6.3 MAXCONCURRENCY 2: no queue at all

```
A wall=8.53s
B wall=8.44s
```

Both ran concurrently with no measurable slowdown (6 cores, `EXECUTIONPARALLELISM 1`, no CPU contention). Treat `MAXCONCURRENCY` as back-end protection, not a throughput dial: raising it lets more queries hold memory at once, which is not the same as finishing sooner.

### 6.4 RUNTIMECAP: killed at 3 seconds

```sql
=> CREATE RESOURCE POOL lab_cap MEMORYSIZE '2%' RUNTIMECAP '00:00:03' RUNTIMEPRIORITY LOW;
```

| Pool | Setting | Same query |
|---|---|---|
| `lab_cap` | `RUNTIMECAP 00:00:03` | `ERROR 3326: Execution time exceeded run time cap of 00:00:03`, wall 4.01 s |
| `lab_etl` | no cap | succeeds, wall 8.52 s |

`RUNTIMECAP` is a guardrail, not an optimization: it fails the query outright. Appropriate for an adhoc pool, wrong for ETL.

One observation I did not chase down: on the capped pool, `v_monitor.resource_pool_status.queue_timeout_in_seconds` read **300** while `v_catalog.resource_pools.queuetimeout` remained `00:05`. Use the catalog value and the actual error message when reasoning about queue limits.

## 7. PRIORITY and RUNTIMEPRIORITY are different knobs

`PRIORITY` weighs pools against each other for memory allocation; `RUNTIMEPRIORITY` (HIGH/MEDIUM/LOW with `RUNTIMEPRIORITYTHRESHOLD`) ranks running queries for CPU.

Pre-existing pools on this host:

```
 name    | priority | runtimepriority | maxconcurrency
---------+----------+-----------------+---------------
 sysquery|      110 | HIGH            | (null)
 recovery|      107 | MEDIUM          | 5
 tm      |      105 | MEDIUM          | 7
 refresh |      -10 | MEDIUM          | (null)
 general |        0 | MEDIUM          | (null)
```

`sysquery` at 110 and `tm` at 105, ordinary pools at 0, `refresh` at -10: these are not decorative. `sysquery` always gets answers because it outranks everything.

`PRIORITY` shows up in the queue: after setting `lab_q` to `PRIORITY 50`, the queued statement's `priority` column became 50.

```
 pool_name | position_in_queue | priority | memory_requested_kb
-----------+-------------------+----------+---------------------
 lab_q     |                 1 |       50 |              190632
```

I did not run a two-pool memory-contention experiment — that means deliberately exhausting memory on a shared box, and the risk is not symmetric with the insight. So this section establishes the field semantics and that the setting takes effect; **how much priority actually buys you under heavy contention is untested here**.

## 8. Common mistakes and anti-patterns

1. **Assuming subpools live inside the parent, so `general` only loses 10%.** It lost 17% (10+4+3). Add parent plus all children when planning.
2. **`ALTER USER ... RESOURCE POOL` without `GRANT USAGE ON RESOURCE POOL`.** You get `ERROR 9662` inside a ROLLBACK, and it is easy to miss the HINT that tells you exactly what to grant.
3. **Changing a pool and not reconnecting.** The second query in the same session is still killed by the old `RUNTIMECAP` (`ERROR 3326`). Restart the application connection pool too.
4. **Treating `ROUTING RULE` as query routing.** It is `ROUTE 'CIDR' TO group`, steering connections, not statements; single-node Enterprise has no subcluster at all (`ERROR 9095`).
5. **Raising `MAXCONCURRENCY` to go faster.** Two concurrent runs took 8.53 s and 8.44 s, same as one at 8.45 s. If concurrency is not the bottleneck, you only increase memory pressure.
6. **Reading `QUEUETIMEOUT` as an execution limit.** It bounds waiting. To bound runtime you need `RUNTIMECAP`, and that fails the query rather than truncating it.
7. **Typo that looks like success.** `ALTER POOL lab_q ...` is a syntax error (`ERROR 4856`), and `vsql` with several `-c` flags prints only the last statement's output, so an earlier error scrolls past unnoticed.

## 9. Risks and recommendations

**Safe now (read-only / low risk)**

- Compare declared `MEMORYSIZE` against what `general` actually has left in `v_monitor.resource_pool_status`; the gap is the double-deducted subpool memory.
- Use `v_monitor.resource_queues` to see who is waiting, at which position, and for how much memory. If `memory_requested_kb` matches `query_budget_kb`, the query is budget-blocked, not size-blocked.
- Check `v_catalog.users.resource_pool` for every application account. `general` is the default, so an unset account is silently in `general`.

**Needs a change window / approval**

- Creating or altering a pool immediately changes how much memory `general` can use. Add one pool at a time and re-read `resource_pool_status` before adding the next.
- Changing a user's pool requires reconnection. Long-lived clients (JDBC pools, poolers) must be restarted, or the change applies only to new connections.
- Trial `RUNTIMECAP` and `MAXCONCURRENCY` on a low-risk adhoc pool first, and count `ERROR 3326` / `ERROR 3587` for a week before promoting them to ETL pools.

**Cleanup**: every test pool, user, and schema from this article was dropped; `general` is back at 25,598,220 KB and `v_catalog.resource_pools` is back to 9 rows.

## References

- Vertica 25.4 documentation: [CREATE RESOURCE POOL](https://docs.vertica.com/25.4.x/en/sql-reference/sql-statements/database/create-resource-pool/)
- Vertica 25.4 documentation: [ALTER RESOURCE POOL](https://docs.vertica.com/25.4.x/en/sql-reference/sql-statements/database/alter-resource-pool/)
- Vertica 25.4 documentation: [CREATE ROUTING RULE](https://docs.vertica.com/25.4.x/en/sql-reference/sql-statements/database/create-routing-rule/)
- Vertica 25.4 documentation: [Managing workload](https://docs.vertica.com/25.4.x/en/admin/managing-workload/workload-management/)
- Earlier in this series: [Vertica resource pool best practices]({{ '/2026/06/vertica-resource-pool-best-practice/' | relative_url }}) (the five core parameters)
