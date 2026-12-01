---
layout: post_en
title: "Monitoring Vertica Without an Exporter: Built-in /v1/metrics with Prometheus and Grafana"
date: 2026-12-02 05:00:00 +0800
categories: vertica monitoring
tags: [vertica, monitoring, prometheus, grafana, metrics, alerting, eon]
description: "Since 25.4 every Vertica node serves Prometheus-format metrics from its own HTTPS service at /v1/metrics: 91 metric families and 836 samples per scrape on this single-node testdb, plus 22 depot metrics per EON node. This article scrapes four targets with Prometheus 3.1.0, runs real PromQL, validates four alert rules with promtool, and verifies a four-panel Grafana 12 dashboard through the API, while documenting three bugs that make dashboards lie."
image: /assets/images/og/vertica-prometheus-grafana-monitoring-en.png
faq:
  - q: "Do you need an exporter to monitor Vertica with Prometheus?"
    a: "Not on 25.4. The /v1/metrics endpoint is built into each node's HTTPS service on port 8443; the local testdb returned 91 metric families and 836 samples per scrape, and each EON node returned 111-112 families. An external exporter (the Go one, default port 9968) is only needed for custom SQL that /v1/metrics does not expose."
  - q: "Why does histogram_quantile return NaN for query latency?"
    a: "Because the buckets are cumulative counters since node start. An idle resource pool has an unchanged count over the window, so rate() is all zeros and histogram_quantile returns NaN. On this host four of five pools returned NaN while the pool with traffic, general, returned 4,287.5 ms. Filter by pool_name or add a > 0 guard."
  - q: "Why does avg() produce -6.1e18 for file system latency?"
    a: "vertica_file_system_overall_average_latency_ms returns the int64 minimum, -9.223372036854776e18, for file systems that are not in use. Sixteen of the 24 samples here were that sentinel, which dragged avg() to -6,148,914,691,236,517,000. Always filter to a concrete file_system value or drop values below zero."
  - q: "Does vertica_query_requests_failed_total count syntax errors?"
    a: "No. Three consecutive select statements against a missing table left the counter at 116, while dc_errors gained exactly three Relation does not exist rows and v_monitor.query_requests recorded none. SQL-level errors have to come from dc_errors or vertica_errors."
  - q: "Is a five-second scrape interval too aggressive?"
    a: "For four targets and 2,449 series it means 42.3 million samples per day, roughly 2.57 GB of raw exposition text before compression. Start at 30 seconds in production: disk headroom moves over hours, so 5s and 30s tell the same story with a six-fold difference in write volume."
---

## The short version

Ask how to connect Vertica to Prometheus and the default answer is "install an exporter." That answer expired with 25.4: **every node's HTTPS service already serves `/v1/metrics` in standard Prometheus text format**, with nothing extra to deploy. Measured here:

- `testdb` (single node, Enterprise): **91 metric families, 836 samples**, 148,841 bytes per scrape.
- `eondb` (3-node EON): **111-112 families per node**, including **22 depot and communal metrics** that Enterprise does not have.
- Prometheus 3.1.0 scraping four targets every 5 seconds: all `up=1`, each scrape taking 13-26 ms.

But "the scrape works" and "the dashboard tells the truth" are different problems, and the second half of this article is about three ways a chart can lie quietly. All three were reproduced here:

1. `histogram_quantile()` returns **NaN** for a resource pool with no traffic, not zero.
2. File system latency metrics use the **int64 minimum as a sentinel**, so `avg()` collapses to -6.1e18.
3. `vertica_query_requests_failed_total` **does not count SQL-level errors** at all.

## Test environment

| Item | Value |
|---|---|
| Database | Local `testdb`, Vertica Analytic Database **v25.4.0-0**, single node `v_testdb_node0001` |
| Comparison cluster | EON `eondb`, 3 nodes, K-Safe=0, 4 shards, 3,809-3,812 MB compressed data per node |
| Scale | testdb: 1,459 ROS containers, 71,959 MB compressed |
| Metrics endpoint | `https://<node>:8443/v1/metrics` (TLS, basic auth) |
| Prometheus | 3.1.0 (container `prom/prometheus:v3.1.0`), scrape_interval 5s |
| Grafana | 12.0.0 (container `grafana/grafana:12.0.0`), loaded by provisioning |
| Not deployed | Management Console (nothing listening on 5450), `vertica-prometheus-exporter` (not installed) |

> Every output below comes from a real run on 2026-12-02. Prometheus and Grafana were throwaway containers, stopped afterwards; `testdb` received only `SELECT` statements and the EON cluster was read-only throughout.

## 1. Three ways to get the data, pick deliberately

| Approach | Install required | Endpoint | What it exposes | Local state |
|---|---|---|---|---|
| **Built-in `/v1/metrics`** | None | `https://node:8443/v1/metrics` | Node, pool, query, storage, file system, depot | Tested |
| Vertica-Prometheus-Exporter | Yes (Go binary or container, default 9968) | `http://exporter:9968/metrics` | Whatever SQL you put in its collector config | Not deployed |
| Management Console | Yes (an MC host) | 5450 web UI / API | Dashboards and history for humans | Not installed |

The difference is not which one is newer, it is **where the numbers come from**:

- `/v1/metrics` is produced by the database itself, sampled from DATA_COLLECTOR and `v_monitor`. Zero maintenance, but you cannot change its SQL.
- The exporter is "you write SQL, it runs it," so it can reach things `/v1/metrics` does not expose (a specific business table's row count, for instance), at the cost of another service to run and another set of credentials to rotate.
- MC is a separate system built for human eyes; Prometheus is built for trends and alerts. They coexist, but do not expect MC's charts to feed Prometheus.

> The official exporter's README states it is configuration-driven, connects with `Vertica-sql-go`, and defaults to port 9968. It is not deployed here, so no exporter output is quoted in this article.

### Enterprise and EON do not expose the same metrics

Same version, same endpoint, different family counts:

| Environment | Families | Samples per scrape | Endpoint payload |
|---|---|---|---|
| `testdb` (Enterprise, 1 node) | 91 | 836 | 148,841 bytes |
| `eondb` node1 | 112 | 579 | 125,430 bytes |
| `eondb` node2 | 111 | 516 | 112,459 bytes |
| `eondb` node3 | 111 | 498 | 108,719 bytes |

The 22 extra EON families are all depot and communal accounting:

```text
vertica_depot_size_bytes / max_size_bytes / usage_percent
vertica_depot_lookup_hits_total / lookup_requests_total
vertica_depot_fetches_requests_total / fetches_bytes / fetches_ms
vertica_depot_fetches_failures_total / fetch_queue_size
vertica_depot_evictions_total / evictions_bytes
vertica_depot_uploads_requests_total / uploads_bytes / uploads_ms
vertica_depot_uploads_failures_total / uploads_queued_counter
vertica_depot_uploads_in_progress_counter / uploads_in_progress_bytes
```

Conversely, `vertica_resource_rejections_total` appears only on Enterprise; none of the three EON nodes had it. This means **the same dashboard JSON shows "No data" on one cluster type and that is expected, not broken**. Two ways out: give panels a default with `or vector(0)`, or write alerts with `absent()` so "metric missing" is a distinct case from "metric bad."

The data volume also explains the 100% hit rate later: each EON node holds 3,809-3,812 MB compressed against a 527.48 GB depot cap, of which 3.74 GB is used. **At that ratio a depot miss is not rare, it is structurally impossible**, so any alert premised on depot misses cannot be validated on this host.

## 2. First step: prove the endpoint answers

### No credentials means 401

```bash
curl -k https://192.168.100.9:8443/v1/metrics
```

```text
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN" ...>
<title>Error response</title>
<h1>Error response</h1>
<p>Error code: 401</p>
```

Add `-u dbadmin` (curl prompts for the password; do not put it on the command line) and it works:

```bash
curl -k -u dbadmin https://192.168.100.9:8443/v1/metrics | head -4
```

```text
# HELP vertica_login_failure_total Number of failed login attempts.
# TYPE vertica_login_failure_total counter
vertica_login_failure_total{node_name="v_testdb_node0001",revive_instance_id="c6783c48eff1f05ccaceb0486b10f4"} 11
# HELP vertica_login_success_total Number of successful login attempts.
```

### The certificate is not simply "self-signed"

`-k` is not laziness here, it is required. The certificate on this host:

```text
subject=C=US, ST=Massachusetts, L=Cambridge, O=OpenText, OU=Vertica, CN=HttpsService
issuer=C=US, ST=Massachusetts, L=Cambridge, O=OpenText, OU=Vertica, CN=rootca
notBefore=May  1 17:44:01 2026 GMT
notAfter=Apr 28 17:44:01 2036 GMT
```

Vertica generated an `HttpsService` certificate signed by its internal `rootca`, **valid until 2036**. "We'll deal with expiry later" is therefore a ten-year plan. There are two real options: import Vertica's root CA into the Prometheus host's trust store, or use `insecure_skip_verify` on a network you control. The second is faster and gives up man-in-the-middle protection.

## 3. Scrape configuration for four targets

```yaml
global:
  scrape_interval: 5s

scrape_configs:
  - job_name: vertica_enterprise
    scheme: https
    metrics_path: /v1/metrics
    basic_auth:
      username: dbadmin
      password_file: /etc/prometheus/vertica-testdb.pw
    tls_config:
      insecure_skip_verify: true
    static_configs:
      - targets: ['192.168.100.9:8443']
        labels:
          env: enterprise

  - job_name: vertica_eon
    scheme: https
    metrics_path: /v1/metrics
    basic_auth:
      username: dbadmin
      password_file: /etc/prometheus/vertica-eondb.pw
    tls_config:
      insecure_skip_verify: true
    static_configs:
      - targets: ['10.89.10.11:8443', '10.89.10.12:8443', '10.89.10.13:8443']
        labels:
          env: eon
```

The EON metrics port is **each node's own 8443**, not the SQL ports 1533/2533/3533, and not 1544/2544/3544 — those are the TLS SQL ports and return connection refused for HTTPS. I tried all three. After scraping:

```text
target: 192.168.100.9:8443  vertica_enterprise  up  0.0131
target: 10.89.10.11:8443    vertica_eon         up  0.0239
target: 10.89.10.12:8443    vertica_eon         up  0.0257
target: 10.89.10.13:8443    vertica_eon         up  0.0226
```

13-26 ms per scrape against 100-150 KB of generated text is negligible. The fragile part is **credential handling**: `password_file` must be chmod 600, and a rootless Prometheus container will be blocked by file ownership and SELinux labels as well. My first attempt failed with `open /etc/prometheus/prometheus.yml: permission denied` — nothing to do with YAML.

### When the target is down, check these four things in order

A configuration that looks right with a target that is down is the most common "it should work." The actual sequence:

```text
1. Does the endpoint answer at all?
   curl -k -u dbadmin https://<node>:8443/v1/metrics | head -1
   -> 401 is auth; connection refused is the wrong port; certificate errors are a missing CA

2. Is the port right?
   ss -ltnp | grep -E ':(8443|1544|5433)\b'
   -> on this host 1544/2544/3544 are TLS SQL ports, not the HTTPS metrics port,
      and all three refused (tested)

3. Can Prometheus read its own config?
   -> when the container user is not the file owner the error is
     "open /etc/prometheus/prometheus.yml: permission denied",
     which has nothing to do with YAML syntax

4. Scraping, but values are empty?
   -> check /api/v1/label/__name__/values for the metric first,
      then re-check label selectors (storage_usage, pool_name, file_system)
```

Step 4 cost me the most time. `vertica_disk_storage_free_percent` exists, but filtering with `storage_usage="DATA"` returns **zero series**; the actual value is `DATA,TEMP`, with the comma:

```promql
vertica_disk_storage_free_percent{storage_usage="DATA"}        -- 0 series
vertica_disk_storage_free_percent{storage_usage="DATA,TEMP"}   -- 4 series (22.78%)
vertica_disk_storage_free_percent{storage_usage=~"DATA.*"}     -- 4 series (22.78%)
```

**Label selectors are exact string matches, not prefix matches**, and the comma is part of the value.

## 4. PromQL: five queries you will actually use

Each of these ran against the local Prometheus 3.1.0; values are the live results from 2026-12-02.

### 1. Disk headroom per node

```promql
min by (env, node_name) (
  vertica_disk_storage_free_percent{storage_usage="DATA,TEMP"}
)
```

```text
{env="eon", node_name="v_eondb_node0001"}        22.79
{env="eon", node_name="v_eondb_node0002"}        22.79
{env="eon", node_name="v_eondb_node0003"}        22.79
{env="enterprise", node_name="v_testdb_node0001"} 22.79
```

All four read 22.79% because they share one file system. One trap: the `storage_usage="CATALOG"` series shows **exactly the same number as `DATA,TEMP`**. It is file system usage with a different label, not catalog directory size. To size the catalog you still need `du` on the node.

### 2. Query latency P95

```promql
histogram_quantile(0.95,
  sum by (le, pool_name) (
    rate(vertica_query_requests_time_ms_bucket{request_type="QUERY"}[5m])
  )
)
```

The idle response is counter-intuitive:

```text
{pool_name="lab_q"}                  NaN
{pool_name="lab_cap"}                NaN
{pool_name="lab_bi"}                 NaN
{pool_name="article_lab_kafka_pool"} NaN
{pool_name="general"}                4287.5
```

After deliberately running four full-table aggregates (4.1-4.8 s each), the general pool P95 came back at **4,287.5 ms**, matching wall clock from `time`. Every other pool had no queries, so its buckets never moved, `rate()` is all zeros, and `histogram_quantile` returns NaN.

**NaN is not zero and does not satisfy `< 100`.** On a panel it renders as a gap; in an alert rule the comparison silently never fires. The correct form filters first:

```promql
histogram_quantile(0.95,
  sum by (le) (
    rate(vertica_query_requests_time_ms_bucket{request_type="QUERY", pool_name="general"}[5m])
  )
)
```

### 3. Pool queuing

```promql
sum by (pool_name) (vertica_queued_requests_total)
```

```text
{pool_name="general"} 0    {pool_name="tm"} 0       {pool_name="refresh"} 0
{pool_name="recovery"} 0   {pool_name="jvm"} 0      {pool_name="sysquery"} 0
{pool_name="dbd"} 0        {pool_name="metadata"} 0 {pool_name="blobdata"} 0
```

All nine pools read zero, which is correct — nothing is queued. The value of this query is that it **also enumerates the pools**: `by (pool_name)` lists them even at zero. For "is anything stuck," filtering with `> 0` beats staring at a chart.

### 4. EON depot hit rate (EON only)

```promql
sum by (node_name) (vertica_depot_lookup_hits_total)
/
sum by (node_name) (vertica_depot_lookup_requests_total)
```

```text
{v_eondb_node0001} 1    {v_eondb_node0002} 1    {v_eondb_node0003} 1
```

All three nodes are at **100%**, and `vertica_depot_fetches_requests_total` is 0 while `depot_fetches_bytes` is 0 — this is not "fast," it is **no read-back from communal has ever happened**. The depot holds 3.74 GB against a 527.48 GB cap (0.709% used); the data is far smaller than the cache, so every lookup hits.

The monitoring lesson is that **hit rate must be read together with fetch count**. A hit rate of 1 looks healthy while actually meaning "never exercised." The number to watch is `vertica_depot_usage_percent` approaching 100%, which is when eviction starts.

### 5. Communal storage S3 latency

```promql
max by (node_name, file_system) (
  vertica_file_system_overall_average_latency_ms{file_system="S3"}
)
```

```text
{file_system="S3", node_name="v_eondb_node0001"} 20
{file_system="S3", node_name="v_eondb_node0002"} 29
{file_system="S3", node_name="v_eondb_node0003"} 29
{file_system="S3", node_name="v_testdb_node0001"} 0
```

20-29 ms is this minio instance's measured latency. The zero on `testdb` means S3 is unused there, not that it is fast.

## 5. Alert rules: four of them, checked with promtool

Writing a rule is easy. Knowing it fires when it should and stays quiet when it should not is the hard part, and `promtool test rules` verifies exactly that with synthetic series, no waiting for a real incident.

```yaml
groups:
  - name: vertica-platform
    interval: 30s
    rules:
      - alert: VerticaDiskFreeLow
        expr: |
          min by (node_name) (
            vertica_disk_storage_free_percent{storage_usage="DATA,TEMP"}
          ) < 15
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "{{ $labels.node_name }} free space below 15%"

      - alert: VerticaUnsafeProjection
        expr: max by (node_name) (vertica_projections_unsafe_total) > 0
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "{{ $labels.node_name }} has projections below K-Safety"

      - alert: VerticaQueryFailureSpike
        expr: sum(rate(vertica_query_requests_failed_total[5m])) * 60 > 30
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Query failures above 30 per minute"

      - alert: VerticaEONDepotHitRateLow
        expr: |
          (
            sum by (node_name) (rate(vertica_depot_lookup_hits_total[15m]))
            /
            sum by (node_name) (rate(vertica_depot_lookup_requests_total[15m]))
          ) < 0.8
          and
          sum by (node_name) (rate(vertica_depot_lookup_requests_total[15m])) > 0
        for: 15m
        labels:
          severity: warning
        annotations:
          summary: "{{ $labels.node_name }} depot hit rate below 80%"
```

Validation:

```bash
promtool check rules rules.yml
promtool test rules test.yml
```

```text
Checking rules.yml
  SUCCESS: 4 rules found
SUCCESS
```

`test.yml` holds four cases: disk at 5% must fire, an unsafe projection going 0 to 2 must fire, a 0.1 hit rate must fire, and a 1.0 hit rate **must not fire**. That last case is the important one — testing only the firing path tests half the rule.

Two design details are worth spelling out:

- `VerticaQueryFailureSpike` multiplies by 60 to convert per-second to per-minute. `rate()` is per-second, so `> 30` without the multiplication actually means 1,800 per minute, off by a factor of 60.
- `VerticaEONDepotHitRateLow` adds `and ... > 0` so "no queries" is not scored as "bad hit rate." Without it, the first 15 minutes after a node restart produce a false alarm.

## 6. Grafana: four panels, verified through the API

Grafana is loaded by provisioning rather than hand-clicking:

```yaml
# /etc/grafana/provisioning/datasources/prom.yml
apiVersion: 1
datasources:
  - name: Prometheus
    uid: prom-main
    type: prometheus
    url: http://127.0.0.1:9090
    isDefault: true
    jsonData:
      timeInterval: 5s
```

```yaml
# /etc/grafana/provisioning/dashboards/provider.yml
apiVersion: 1
providers:
  - name: vertica
    folder: Vertica
    type: file
    options:
      path: /etc/grafana/dashboards
```

The dashboard has four panels matching the four queries above: disk headroom, query P95, pool queuing, and EON depot hit rate.

I did not take a screenshot and pretend to have looked at it. Instead I verified panel by panel that the queries actually return data:

```text
dashboard: 200 Vertica platform monitoring panels: 4
panel 1 disk free %:     frames=4  values=[22.79]
panel 2 query P95:       frames=1  values=[3987.5]
panel 3 pool queue:      frames=9  values=[0]
panel 4 EON depot hit:   frames=3  values=[1]
```

`frames=4` means all four nodes returned series; `frames=3` is the three EON nodes. This is stronger than a screenshot: a screenshot proves it renders, an API call proves the numbers line up.

Panel layout should follow decisions, not tables:

1. **Cluster health** (top left): `up`, `vertica_up_nodes_count`, `vertica_projections_unsafe_total`. One question: can I trust this cluster right now?
2. **Load** (top right): P95, QPS, `vertica_sessions_running_counter`. Answers "is it slow everywhere or for a few."
3. **Storage** (bottom left): disk free %, ROS container count, delete vector ratio. This is the 3 a.m. page.
4. **Resource pools** (bottom right): queued requests, `vertica_resource_pool_memory_inuse_kb`. Answers "who ate the memory."

## 7. Cost: what 2,449 series means

```text
headStats: numSeries=2449  numLabelPairs=320
seriesCountByMetricName:
  vertica_query_requests_time_ms_bucket        325
  vertica_queued_requests_wait_time_ms_bucket  162
  vertica_allocator_total_size_bytes           100
  vertica_depot_fetches_ms_bucket               72
  vertica_errors                                65
```

The biggest cardinality contributor is not nodes or pools, it is **histogram buckets**: one metric produces 325 series because every `le` boundary is its own series. That is also why `histogram_quantile` phrasing matters — `sum by (le, pool_name)` keeps the pool dimension, `sum by (le)` merges it, and the series counts differ by an order of magnitude.

Four targets at 5 seconds: `2,449 x 17,280 = 42,318,720`, or **42.3 million samples per day**. One scrape of `testdb` is 148,841 bytes of exposition, which works out to roughly 2.57 GB of raw text per day before compression. Compressed it is far smaller, but 5 seconds remains the most expensive of the usual defaults.

Production advice: **start at 30 seconds**. Disk headroom moving from 22% to 15% is an hours-long event; 5s and 30s tell the same story with a six-fold difference in write volume. What genuinely needs seconds is an incident in progress, and that is better served by `up` plus short-window `rate()` than by pulling every metric at 5s.

## 8. Common mistakes and anti-patterns

### 1. Assuming `failed_total` covers all failures

I ran three statements against a table that does not exist:

```sql
select count(*) from no_such_table_xyz;
-- ERROR 4566:  Relation "no_such_table_xyz" does not exist
```

The result:

```text
vertica_query_requests_failed_total  116  ->  116   (unchanged)
v_monitor.query_requests             0 new rows
dc_errors                            3 rows "Relation ... does not exist"
```

**This counter tracks resource-pool request failures (memory rejected, for example), not SQL errors.** To monitor syntax errors or missing objects you need `dc_errors`, or `vertica_errors{error_level=...}`. And `vertica_errors`' `error_code` is an internal code (the local top four are 16779814, 16932996, 67264837, 64), not SQL error 4566 — filtering on 4566 returns an empty set, which I confirmed.

### 2. Using `avg()` on file system latency

```promql
avg(vertica_file_system_overall_average_latency_ms)
```

```text
{} => -6148914691236517000
```

Because 16 of the 24 samples are `-9.223372036854776e18` (the int64 minimum), meaning "this file system is unused." `max()` survives by luck (29 beats the sentinel); `avg()` is destroyed. Nothing errors, the panel just tells your manager that latency is negative.

**Rule: any metric with a `file_system` dimension gets filtered to a concrete value or to `> 0` first.**

### 3. Treating the `disk_storage` CATALOG row as catalog size

In this environment `vertica_disk_storage_used_mb{storage_usage="CATALOG"}` and `{storage_usage="DATA,TEMP"}` are **exactly the same 694,084 MB**, with the same 206,155 MB free. It is file system usage wearing two labels. Using it to compute "how much is the catalog" yields a number that happens to equal total disk usage.

### 4. Computing P95 without filtering the pool

See the NaN case above. There is a subtler variant: `sum by (le)` adds buckets from different pools together, so the P95 is a blended one. If general has 40,000 requests and a lab pool has 10, the blend looks normal while hiding the long-tail pool entirely.

### 5. Forgetting that counters reset

`depot_uploads_requests_total` reads 130-145 per EON node, and `depot_uploads_bytes` is only 0.00018 GB. That is not "very little upload," it is **counters restarting at zero after a node restart** (these nodes started on 11-17). `sum()` over history understates; `rate()` is correct but spikes at the reset, which is exactly why alert rules need `for:`.

## 9. Risk and recommendations

### Do now (read-only, low risk)

1. Hit `/v1/metrics` on every node once, confirm the 401/200 difference, and measure the payload.
2. Use `count by (__name__)` to inventory what you care about — Enterprise here has no `depot_*`, only EON does, and `vertica_resource_rejections_total` appears only on Enterprise.
3. Ship three alerts first: disk, unsafe projection, P95. None requires a database change.
4. Write the "must not fire" cases into `promtool test rules`.

### Requires change (window and approval)

1. **Certificates**: import Vertica's root CA into the Prometheus host and drop `insecure_skip_verify`. This is the one item that costs nothing to skip and everything to skip.
2. **Interval and retention**: 5s to 30s cuts writes six-fold; moving retention from the default 15 days to 90 days needs a fresh disk estimate.
3. **Deploying the exporter**: only if you need custom SQL that `/v1/metrics` does not expose. It adds a service, a credential, and a failure point.
4. **EON depot tuning**: `DiskSizePercent`, pin policies, and similar `ALTER` statements need their own window; none were executed here.

## References

- Vertica docs: HTTPS service and endpoints (`/v1/metrics`) <https://docs.vertica.com/latest/en/admin/managing-db/https-service/>
- Vertica docs: Prometheus metrics reference <https://docs.vertica.com/latest/en/admin/managing-db/https-service/prometheus-metrics/>
- Vertica official exporter (Go, default 9968) <https://github.com/vertica/Vertica-Prometheus-Exporter>
- Prometheus configuration reference <https://prometheus.io/docs/prometheus/latest/configuration/configuration/>
- Grafana provisioning docs <https://grafana.com/docs/grafana/latest/administration/provisioning/>
