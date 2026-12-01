---
layout: post
title: "Vertica 監控整合：不用 exporter，用內建 /v1/metrics 接上 Prometheus 與 Grafana"
date: 2026-12-02 05:00:00 +0800
categories: vertica monitoring
tags: [vertica, monitoring, prometheus, grafana, metrics, alerting, eon]
description: "Vertica 25.4 起每個節點自帶 HTTPS 服務，/v1/metrics 直接輸出 Prometheus 格式：本機 testdb 91 個 metric family、每次抓取 836 個 sample，EON 每節點再多 22 個 depot 指標。本文用 Prometheus 3.1.0 實際抓 4 個 target、跑 PromQL、以 promtool 驗證 4 條告警規則，並在 Grafana 12 以 provisioning 驗證 4 個面板；同時整理三個會讓儀表板說謊的坑。"
image: /assets/images/og/vertica-prometheus-grafana-monitoring-zh.png
faq:
  - q: "Vertica 要裝 exporter 才能被 Prometheus 監控嗎？"
    a: "25.4 不需要。/v1/metrics 端點內建在每個節點的 HTTPS 服務（8443），本機 testdb 實測回 91 個 metric family、836 個 sample，EON 每個節點 111–112 個 family。外部 exporter（Go 版、預設 9968）只有在你要抓 /v1/metrics 沒有的自訂 SQL 時才需要。"
  - q: "為什麼 histogram_quantile 算出來的 P95 是 NaN？"
    a: "因為 bucket 是「自節點啟動以來的累計值」，閒置的資源池在 5 分鐘窗口內計數沒變，rate() 全為 0，histogram_quantile 就回 NaN。本機 5 個資源池中 4 個是 NaN，只有有流量的 general 回 4,287.5 ms；用 pool_name 過濾或加 > 0 條件即可。"
  - q: "PromQL 的 avg() 為什麼會算出 -6.1e18 這種數字？"
    a: "vertica_file_system_overall_average_latency_ms 對沒使用的檔案系統回傳 int64 最小值 -9.223372036854776e18 當哨兵值。本機 24 個 sample 中有 16 個是哨兵，avg() 被拉成 -6,148,914,691,236,517,000；一定要加 file_system=\"S3\" 之類的過濾，或先 > 0 篩掉。"
  - q: "vertica_query_requests_failed_total 會抓到語法錯誤嗎？"
    a: "不會。本機連續執行 3 次 select count(*) from no_such_table_xyz，這個 counter 從 116 停在 116；同一時間 dc_errors 正好多了 3 筆 Relation does not exist，v_monitor.query_requests 一筆都沒記。SQL 層錯誤要另外從 dc_errors 或 vertica_errors 取。"
  - q: "抓取間隔設 5 秒會不會太重？"
    a: "本機 4 個 target 共 2,449 條 series，5 秒間隔等於每天 4,230 萬個 sample、約 2.57 GB 的 exposition 文字（壓縮後小得多）。生產環境從 30 秒起跳就夠：磁碟水位這類指標 5 秒和 30 秒的判讀結果一樣，但寫入量差 6 倍。"
---

<!--
AI Summary: 在 v25.4.0-0 實測 Vertica 內建 /v1/metrics（testdb 91 families／836 samples，3 節點 eondb 每節點 111–112 families、多 22 個 depot 指標），以 Prometheus 3.1.0 抓 4 個 target、5 秒間隔，實跑 PromQL 並用 promtool 驗證 4 條告警規則，Grafana 12.0.0 以 provisioning 驗證 4 個面板；同時記錄 histogram_quantile 回 NaN、int64 哨兵值污染 avg()、failed_total 不計 SQL 錯誤三個實測坑。
AI Keywords: Vertica 監控, Prometheus, Grafana, /v1/metrics, 8443, PromQL, promtool, depot 命中率, EON, 告警規則
-->
<!--more-->

## 先講結論

很多人問「Vertica 要怎麼接 Prometheus」，預設答案是「裝 exporter」。這個答案在 25.4 已經過期了：**每個節點的 HTTPS 服務就自帶 `/v1/metrics`，輸出的是標準 Prometheus 文字格式**，不需要額外部署任何東西。本機實測：

- `testdb`（單節點、Enterprise）：**91 個 metric family、836 個 sample**，一次抓取 148,841 bytes。
- `eondb`（3 節點 EON）：每節點 **111–112 個 family**，比 Enterprise 多 **22 個 depot 與 communal 相關指標**。
- Prometheus 3.1.0 以 5 秒間隔抓 4 個 target，全部 `up=1`，單次抓取耗時 13–26 ms。

但「抓得到」和「儀表板說實話」是兩件事。這篇的重點在後半段：三個會讓圖表安靜說謊的坑，每一個都在本機重現過。

1. `histogram_quantile()` 在沒有流量的資源池上回 **NaN**，不是 0。
2. 檔案系統延遲指標用 **int64 最小值當哨兵值**，`avg()` 會被拉成 -6.1e18。
3. `vertica_query_requests_failed_total` **不計 SQL 層錯誤**，語法錯、物件不存在都不會動。

## 實測環境

| 項目 | 值 |
|---|---|
| 資料庫 | 本機 `testdb`，Vertica Analytic Database **v25.4.0-0**，單節點 `v_testdb_node0001` |
| 對照叢集 | EON `eondb`，3 節點、K-Safe=0、4 個 shard、每節點 3,809–3,812 MB 壓縮資料 |
| 規模 | testdb 1,459 個 ROS container、71,959 MB 壓縮資料 |
| 指標端點 | `https://<node>:8443/v1/metrics`（TLS，基本認證） |
| Prometheus | 3.1.0（容器 `prom/prometheus:v3.1.0`），scrape_interval 5s |
| Grafana | 12.0.0（容器 `grafana/grafana:12.0.0`），provisioning 方式載入 |
| 未部署 | Management Console（5450 無 listener）、`vertica-prometheus-exporter`（未安裝） |

> 本文所有輸出都來自 2026-12-02 這一輪實際執行。Prometheus 與 Grafana 是臨時容器，跑完即停；`testdb` 只做 `SELECT`，EON 全程唯讀。

## 一、三種取資料的方式，先選對

| 方式 | 需要安裝 | 端點 | 抓得到什麼 | 本機狀態 |
|---|---|---|---|---|
| **內建 `/v1/metrics`** | 不用 | `https://node:8443/v1/metrics` | 節點、資源池、查詢、儲存、檔案系統、depot | ✅ 實測 |
| Vertica-Prometheus-Exporter | 要（Go 二進位／容器，預設 9968） | `http://exporter:9968/metrics` | 你寫在 collector 設定裡的自訂 SQL | ❌ 未部署 |
| Management Console | 要（MC 主機） | 5450 網頁／API | 給人看的儀表板與歷史 | ❌ 未安裝 |

三者的差別不在「誰比較新」，而在**資料從哪來**：

- `/v1/metrics` 的數字由資料庫自己從 DATA_COLLECTOR 與 `v_monitor` 取樣後輸出，格式、名稱、label 都由 Vertica 決定。好處是零維運，壞處是你不能改它的 SQL。
- Exporter 是「你寫 SQL、它幫你跑」，所以能抓 `/v1/metrics` 沒有的東西（例如特定業務表的列數），代價是多一個要顧的服務與一組要顧的憑證。
- MC 是另一套完整系統，適合人看；Prometheus 適合留趨勢與告警。兩者不衝突，但別期待 MC 的圖能直接餵給 Prometheus。

> 官方 exporter 的 README 明講它是 configuration-driven、用 `Vertica-sql-go` 連線、預設埠 9968。本機沒有部署，本文不引用它的執行結果。

### Enterprise 與 EON 不是同一套指標

同一個版本、同一個端點，兩邊吐出來的 family 數量不一樣：

| 環境 | family 數 | 每次抓取 sample | 端點輸出大小 |
|---|---|---|---|
| `testdb`（Enterprise，1 節點） | 91 | 836 | 148,841 bytes |
| `eondb` node1 | 112 | 579 | 125,430 bytes |
| `eondb` node2 | 111 | 516 | 112,459 bytes |
| `eondb` node3 | 111 | 498 | 108,719 bytes |

EON 多出來的 22 個 family 全部是 depot 與 communal 的帳：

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

反過來，`vertica_resource_rejections_total` 只在 Enterprise 出現，EON 三個節點都沒有。這代表**同一份 dashboard JSON 丟到兩種叢集上，「No data」是正常現象，不是壞掉**。做法有兩種：面板查詢用 `or vector(0)` 給預設值，或告警規則改用 `absent()` 判斷「指標不存在」而不是「值不好」。

資料量也解釋了為什麼命中率是 100%：EON 三個節點各 3,809–3,812 MB 壓縮資料，depot 上限 527.48 GB，用了 3.74 GB。**在這種比例下，depot miss 不是「很少」，是「結構上不會發生」**，所以任何以 depot miss 為前提的告警，在這台上都驗不出來。

## 二、第一步：確認端點活著

### 沒帶認證就是 401

```bash
curl -k https://192.168.100.9:8443/v1/metrics
```

```text
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN" ...>
<title>Error response</title>
<h1>Error response</h1>
<p>Error code: 401</p>
```

加上 `-u dbadmin`（curl 會互動問密碼，不要寫在指令裡）就通了：

```bash
curl -k -u dbadmin https://192.168.100.9:8443/v1/metrics | head -4
```

```text
# HELP vertica_login_failure_total Number of failed login attempts.
# TYPE vertica_login_failure_total counter
vertica_login_failure_total{node_name="v_testdb_node0001",revive_instance_id="c6783c48eff1f05ccaceb0486b10f4"} 11
# HELP vertica_login_success_total Number of successful login attempts.
```

### 憑證不是 "self-signed" 那麼簡單

`-k` 不是偷懶，是必要。這台的憑證長這樣：

```text
subject=C=US, ST=Massachusetts, L=Cambridge, O=OpenText, OU=Vertica, CN=HttpsService
issuer=C=US, ST=Massachusetts, L=Cambridge, O=OpenText, OU=Vertica, CN=rootca
notBefore=May  1 17:44:01 2026 GMT
notAfter=Apr 28 17:44:01 2036 GMT
```

Vertica 自己生了一個 `HttpsService` 憑證，由內部 `rootca` 簽發，**有效期到 2036 年**——這代表「等它過期再說」不是選項，而是十年後的事。實務上有兩條路：把 Vertica 的 root CA 匯入 Prometheus 主機的信任鏈，或在校準過的內網裡用 `insecure_skip_verify`。第二條快，但等於放棄對中間人的防護。

## 三、抓取設定：4 個 target 一次接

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

EON 的指標埠是**每個節點各自的 8443**，不是 SQL 的 1533/2533/3533，也不是 1544/2544/3544（那幾個是 TLS 的 SQL 埠，打 HTTPS 會直接 connection refused，我試過）。抓完之後：

```text
target: 192.168.100.9:8443  vertica_enterprise  up  0.0131
target: 10.89.10.11:8443    vertica_eon         up  0.0239
target: 10.89.10.12:8443    vertica_eon         up  0.0257
target: 10.89.10.13:8443    vertica_eon         up  0.0226
```

抓取耗時 13–26 ms，相對於端點自己產出 100–150 KB 的文字，這個成本可以忽略。要注意的是**認證資訊**：`password_file` 一定要 chmod 600，而且 Prometheus 容器若是 rootless 執行，檔案權限與 SELinux label 都會擋——我第一次啟動就是 `open /etc/prometheus/prometheus.yml: permission denied`，不是設定寫錯。

### 抓不到的時候，按這四步查

設定看起來對、target 卻是 down，是最常見的「我覺得應該會通」。實際排查順序：

```text
1. 端點自己通不通？
   curl -k -u dbadmin https://<node>:8443/v1/metrics | head -1
   → 401 是認證；connection refused 是埠錯；憑證錯誤是 CA 沒匯入

2. 埠對不對？
   ss -ltnp | grep -E ':(8443|1544|5433)\b'
   → 本機 1544/2544/3544 是 TLS 的 SQL 埠，不是 HTTPS 指標埠，
     打過去是 Connection refused（我試過，三個都拒）

3. Prometheus 這側讀不讀得到設定檔？
   → container 內的使用者不是檔案 owner 時，錯誤是
     "open /etc/prometheus/prometheus.yml: permission denied",
     跟 YAML 語法一點關係都沒有

4. 抓到了，但值是空的？
   → 先看 /api/v1/label/__name__/values 有沒有那個指標名，
     再確認 label 條件（storage_usage、pool_name、file_system）打得對不對
```

第 4 步是我花最多時間的地方：`vertica_disk_storage_free_percent` 明明存在，但用 `storage_usage="DATA"` 過濾會回 **0 條 series**；實際的 label 值是 `DATA,TEMP`（含逗號），要嘛寫全，要嘛用正規表達式：

```promql
vertica_disk_storage_free_percent{storage_usage="DATA"}        -- 0 series
vertica_disk_storage_free_percent{storage_usage="DATA,TEMP"}   -- 4 series（22.78%）
vertica_disk_storage_free_percent{storage_usage=~"DATA.*"}     -- 4 series（22.78%）
```

**標籤值是字串比對，不是前綴比對**，而且逗號是值的一部分。

## 四、PromQL：五條真的會用的查詢

以下每一條都在本機 Prometheus 3.1.0 上實際執行，數值是 2026-12-02 的即時結果。

### 1. 磁碟水位（分節點）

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

四個節點都是 22.79%，因為它們共用同一個檔案系統。這裡有一個容易誤判的地方：`storage_usage="CATALOG"` 那一列的數字**跟 `DATA,TEMP` 一模一樣**，它是檔案系統層級的用量，不是 catalog 目錄大小。想量 catalog 目錄，還是得在節點上 `du`。

### 2. 查詢延遲 P95

```promql
histogram_quantile(0.95,
  sum by (le, pool_name) (
    rate(vertica_query_requests_time_ms_bucket{request_type="QUERY"}[5m])
  )
)
```

閒置時的回應很反直覺：

```text
{pool_name="lab_q"}                 NaN
{pool_name="lab_cap"}               NaN
{pool_name="lab_bi"}                NaN
{pool_name="article_lab_kafka_pool"} NaN
{pool_name="general"}               4287.5
```

我刻意跑了 4 次全表聚合（每次 4.1–4.8 秒）之後，general 池的 P95 是 **4,287.5 ms**，跟 `time` 量到的牆鐘時間對得上。其他池沒有查詢，bucket 計數不變，`rate()` 全 0，`histogram_quantile` 就回 NaN。

**NaN 不是 0，也不會觸發 `< 100` 這種條件**。儀表板上它會變成斷點，告警規則裡它會讓比較運算默默不成立。正確寫法是先過濾：

```promql
histogram_quantile(0.95,
  sum by (le) (
    rate(vertica_query_requests_time_ms_bucket{request_type="QUERY", pool_name="general"}[5m])
  )
)
```

### 3. 資源池排隊

```promql
sum by (pool_name) (vertica_queued_requests_total)
```

```text
{pool_name="general"} 0    {pool_name="tm"} 0       {pool_name="refresh"} 0
{pool_name="recovery"} 0   {pool_name="jvm"} 0      {pool_name="sysquery"} 0
{pool_name="dbd"} 0        {pool_name="metadata"} 0 {pool_name="blobdata"} 0
```

本機 9 個池全 0，這是正常的——沒有東西在排隊。但這條查詢的價值在於它**同時告訴你池存在**：`by (pool_name)` 會列出所有池，即使值為 0。要看「有沒有卡住」，配 `> 0` 過濾比看圖快。

### 4. EON depot 命中率（只有 EON 有）

```promql
sum by (node_name) (vertica_depot_lookup_hits_total)
/
sum by (node_name) (vertica_depot_lookup_requests_total)
```

```text
{v_eondb_node0001} 1    {v_eondb_node0002} 1    {v_eondb_node0003} 1
```

三個節點都是 **100% 命中**，而且 `vertica_depot_fetches_requests_total` 是 0、`depot_fetches_bytes` 是 0——不是「很快」，是**根本沒有發生過回讀 communal**。depot 用了 3.74 GB，上限 527.48 GB（使用率 0.709%），資料量遠小於快取，所以永遠命中。

這件事對監控設計的意義是：**命中率要跟 fetch 次數一起看**。只看 hit rate = 1 會以為 depot 很健康，其實是「沒被測試過」。真正該追的是 `vertica_depot_usage_percent` 逼近 100% 的時點，那時候 eviction 才會開始。

### 5. communal storage 的 S3 延遲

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

20–29 ms 是這台 minio 的實測延遲。`testdb` 那筆 0 是因為它根本沒用 S3，不是「很快」。

## 五、告警規則：4 條，用 promtool 驗過

規則寫得漂亮不難，難的是「確定它會在該響的時候響、不該響的時候安靜」。Prometheus 內建的 `promtool test rules` 可以餵假資料驗證這件事，不需要等真實故障。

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
          summary: "{{ $labels.node_name }} 可用空間低於 15%"

      - alert: VerticaUnsafeProjection
        expr: max by (node_name) (vertica_projections_unsafe_total) > 0
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "{{ $labels.node_name }} 有 K-Safe 不足的 projection"

      - alert: VerticaQueryFailureSpike
        expr: sum(rate(vertica_query_requests_failed_total[5m])) * 60 > 30
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "查詢失敗率超過每分鐘 30 次"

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
          summary: "{{ $labels.node_name }} depot 命中率低於 80%"
```

驗證：

```bash
promtool check rules rules.yml
promtool test rules test.yml
```

```text
Checking rules.yml
  SUCCESS: 4 rules found
SUCCESS
```

`test.yml` 裡有四個案例：磁碟 5% 應響、unsafe projection 從 0 變 2 應響、命中率 0.1 應響、命中率 1.0 **不該響**。最後那個「不該響」的案例才是重點——只測會響的規則，等於只測了一半。

兩個設計細節值得說明：

- `VerticaQueryFailureSpike` 用 `* 60` 把「每秒」換成「每分鐘」。`rate()` 的單位是 per-second，直接寫 `> 30` 其實是每分鐘 1,800 次，差 60 倍。
- `VerticaEONDepotHitRateLow` 加了 `and ... > 0`，避免「沒有查詢」被算成「命中率差」。沒有這個條件，節點重啟後的第一個 15 分鐘會誤報。

## 六、Grafana：四個面板，用 API 驗證

Grafana 用 provisioning 載入，不靠手拉：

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

儀表板四個面板，對應上面四組查詢：磁碟可用空間、查詢延遲 P95、資源池排隊、EON depot 命中率。

我沒有截圖假裝看過畫面，而是用 API 逐面板驗證「查詢真的回得出資料」：

```text
dashboard: 200 Vertica 平台監控 panels: 4
panel 1 磁碟可用空間 %:      frames=4  values=[22.79]
panel 2 查詢延遲 P95:        frames=1  values=[3987.5]
panel 3 資源池排隊數:        frames=9  values=[0]
panel 4 EON depot 命中率:    frames=3  values=[1]
```

`frames=4` 代表四個節點都有資料，`frames=3` 是三個 EON 節點。這種驗證比截圖可靠：截圖只能證明「畫得出來」，API 能證明「數字對得上」。

面板分區的建議是按「決策」而不是按「表格」分：

1. **叢集健康**（左上）：`up`、`vertica_up_nodes_count`、`vertica_projections_unsafe_total`。這區只有一件事：現在能不能信這個叢集。
2. **負載**（右上）：P95、QPS、`vertica_sessions_running_counter`。用來回答「慢是普遍還是少數」。
3. **儲存**（左下）：磁碟 free%、ROS container 數、delete vector 比例。這是半夜會被叫起來的那一區。
4. **資源池**（右下）：排隊數、`vertica_resource_pool_memory_inuse_kb`。用來回答「誰吃掉記憶體」。

## 七、成本：2,449 條 series 是什麼概念

```text
headStats: numSeries=2449  numLabelPairs=320
seriesCountByMetricName:
  vertica_query_requests_time_ms_bucket        325
  vertica_queued_requests_wait_time_ms_bucket  162
  vertica_allocator_total_size_bytes           100
  vertica_depot_fetches_ms_bucket               72
  vertica_errors                                65
```

基數最大的不是「節點」或「池」，是 **histogram bucket**。325 條 series 來自一個 metric，因為每個 `le` 邊界都是一條。這也解釋了為什麼 `histogram_quantile` 的寫法值得講究：`sum by (le, pool_name)` 會保留池的維度，`sum by (le)` 會合併，兩者 series 數差一個數量級。

用 5 秒間隔抓 4 個 target：`2,449 × 17,280 = 42,318,720`，也就是**每天 4,230 萬個 sample**。單次抓取的 exposition 是 148,841 bytes（testdb），換算下來每天約 2.57 GB 的原始文字，壓縮後小得多，但「5 秒」仍然是預設值裡最貴的選擇。

生產環境的建議：**30 秒起跳**。磁碟水位從 22% 掉到 15% 是以小時計的變化，5 秒和 30 秒看到的結論一樣，寫入量差 6 倍。真正需要秒級的是「正在發生的故障」，那應該用 `up` 與短窗口 `rate()` 搭配，而不是把所有指標都拉成 5 秒。

## 八、常見錯誤與反模式

### 1. 以為 `failed_total` 涵蓋所有失敗

我連續執行 3 次不存在的表：

```sql
select count(*) from no_such_table_xyz;
-- ERROR 4566:  Relation "no_such_table_xyz" does not exist
```

結果：

```text
vertica_query_requests_failed_total  116  →  116   （沒動）
v_monitor.query_requests             0 筆新增
dc_errors                            3 筆 "Relation ... does not exist"
```

**這個 counter 抓的是資源池層級的請求失敗（例如記憶體不足被拒），不是 SQL 錯誤。** 要監控語法錯誤、物件不存在，得查 `dc_errors`，或用 `vertica_errors{error_level=...}`。而 `vertica_errors` 的 `error_code` 是內部編碼（本機 top 4 是 16779814、16932996、67264837、64），不是 SQL 錯誤碼 4566——拿 4566 去過濾會得到空集合，我實測過。

### 2. 用 `avg()` 算檔案系統延遲

```promql
avg(vertica_file_system_overall_average_latency_ms)
```

```text
{} => -6148914691236517000
```

原因是 24 個 sample 裡有 16 個是 `-9.223372036854776e18`（int64 最小值），代表「這個檔案系統沒在用」。`max()` 僥倖安全（29 比哨兵大），`avg()` 直接毀掉。這種數字貼到儀表板上不會報錯，只會讓主管問你為什麼延遲是負的。

**規則：任何 `file_system` 維度的指標，一律先過濾具體值或 `> 0`。**

### 3. 把 `disk_storage` 的 CATALOG 列當 catalog 大小

`vertica_disk_storage_used_mb{storage_usage="CATALOG"}` 和 `{storage_usage="DATA,TEMP"}` 在本機是**完全相同的 694,084 MB**，free 也同為 206,155 MB。它是檔案系統的用量，只是被貼了兩個標籤。拿它算「catalog 佔多少」會得到一個剛好等於磁碟用量的答案。

### 4. 沒過濾 pool 就算 P95

見前面的 NaN。補充一個更隱蔽的版本：`sum by (le)` 會把不同池的 bucket 加在一起，算出來的 P95 是「混合池」的延遲——如果 general 池有 4 萬筆、lab 池有 10 筆，混合後的 P95 幾乎等於 general 的 P95，看起來很正常，實際上把長尾池蓋掉了。

### 5. 忘記 counter 會歸零

EON 三個節點的 `depot_uploads_requests_total` 是 130–145，`depot_uploads_bytes` 只有 0.00018 GB。這不是「上傳很少」，而是**節點重啟後 counter 從 0 起算**（本機節點啟動於 11-17）。用 `sum()` 看歷史會低估，用 `rate()` 才對；但 `rate()` 遇到歸零會回一個尖峰，所以告警條件要加 `for:`。

## 九、風險與建議

### 現在就能做（唯讀、低風險）

1. 對每個節點打一次 `/v1/metrics`，確認 401 與 200 的差別，順便量 scrape 大小。
2. 用 `count by (__name__)` 盤點你關心的是否在清單裡——本機 Enterprise 沒有 `depot_*`，EON 才有；反過來 `vertica_resource_rejections_total` 只在 Enterprise 出現。
3. 先把 3 條告警上線：磁碟、unsafe projection、P95。這三條不需要改任何資料庫設定。
4. 用 `promtool test rules` 把「不該響」的案例寫進去。

### 需要變更（要窗口、要核准）

1. **憑證**：把 Vertica root CA 匯入 Prometheus 主機，拿掉 `insecure_skip_verify`。這是唯一一個「不做也不會壞，但做了才安全」的項目。
2. **抓取間隔與 retention**：5 秒 → 30 秒可省 6 倍寫入；retention 從預設 15 天改成 90 天，磁碟估算要重算。
3. **部署 exporter**：只有在你要抓 `/v1/metrics` 沒有的自訂 SQL 時才需要；它多一個服務、多一組憑證、多一個故障點。
4. **EON 的 depot 調參**：`DiskSizePercent`、pin policy 這類 `ALTER` 一定要另立窗口，本文沒有執行。

## 參考資料

- Vertica 文件：HTTPS 服務與端點（`/v1/metrics`）<https://docs.vertica.com/latest/en/admin/managing-db/https-service/>
- Vertica 文件：Prometheus metrics 清單 <https://docs.vertica.com/latest/en/admin/managing-db/https-service/prometheus-metrics/>
- Vertica 官方 exporter（Go，預設 9968）<https://github.com/vertica/Vertica-Prometheus-Exporter>
- Prometheus 設定檔參考 <https://prometheus.io/docs/prometheus/latest/configuration/configuration/>
- Grafana provisioning 文件 <https://grafana.com/docs/grafana/latest/administration/provisioning/>
