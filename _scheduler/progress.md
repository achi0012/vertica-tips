# 文章產線進度

> 自動產生，請勿手改。來源：`_scheduler/vertica-series.json`、`_scheduler/vertica-eon-series.json`、`_scheduler/vertica-series-3.json`、`_scheduler/vertica-series-4.json`、`_scheduler/vertica-series-5.json`。
> 更新時間：2027-01-02 05:13（Asia/Taipei）· 產生指令：`/usr/bin/python3 tools/build_progress.py`

排程：每天 05:00 產下一篇（中英文各一），完成後 commit + push；週日 20:00 另檢查官方公告。

**總進度：53/53**，剩 0 篇。

全部完成。


## vertica-tips-8-articles（8/8）

| # | 中文標題 | English | 日期 | 狀態 |
|---|---|---|---|---|
| 1 | [Vertica 25.4 VectorOps 實戰：用 ARRAY 做向量相似度搜尋](https://achi0012.github.io/vertica-tips/2026/11/vertica-vectorops-array-similarity-search/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/11/vertica-vectorops-array-similarity-search/) | 2026-11-05 | ✅ |
| 2 | [Vertica 統計資訊管理：ANALYZE_STATISTICS 與查詢計畫為什麼選錯](https://achi0012.github.io/vertica-tips/2026/11/vertica-statistics-query-plan/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/11/vertica-statistics-query-plan/) | 2026-11-06 | ✅ |
| 3 | [Vertica 投影設計實戰：Segmentation、Sort Order、Encoding 與 ROS Pushback](https://achi0012.github.io/vertica-tips/2026/11/vertica-projection-design-best-practice/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/11/vertica-projection-design-best-practice/) | 2026-11-07 | ✅ |
| 4 | [Vertica 分區表設計與 Partition Pruning 實戰](https://achi0012.github.io/vertica-tips/2026/11/vertica-partition-design-pruning/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/11/vertica-partition-design-pruning/) | 2026-11-08 | ✅ |
| 5 | [Vertica 時序分析實戰：TIMESERIES 插值、補洞與事件視窗](https://achi0012.github.io/vertica-tips/2026/11/vertica-timeseries-analysis/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/11/vertica-timeseries-analysis/) | 2026-11-09 | ✅ |
| 6 | [Vertica 空間分析實戰：Geospatial 函數與空間索引](https://achi0012.github.io/vertica-tips/2026/11/vertica-geospatial-analysis/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/11/vertica-geospatial-analysis/) | 2026-11-10 | ✅ |
| 7 | [Vertica 複雜型別實戰：ARRAY、SET、ROW 與 JSON 半結構化資料](https://achi0012.github.io/vertica-tips/2026/11/vertica-complex-data-types/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/11/vertica-complex-data-types/) | 2026-11-11 | ✅ |
| 8 | [Vertica vbr 備份還原實戰：Enterprise 模式完整備份演練、還原程序與 EON 差異](https://achi0012.github.io/vertica-tips/2026/11/vertica-vbr-backup-restore/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/11/vertica-vbr-backup-restore/) | 2026-11-12 | ✅ |

## vertica-eon-10-articles（10/10）

環境：`eondb` · 3 nodes · K-Safe=0 · v25.4.0-0 · **唯讀，不動叢集**

| # | 中文標題 | English | 日期 | 狀態 |
|---|---|---|---|---|
| 1 | [EON 架構總覽：7 個 storage location 與 4 個 shard，看懂 communal storage、depot 與 segment](https://achi0012.github.io/vertica-tips/2026/11/vertica-eon-architecture-communal-depot-shard/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/11/vertica-eon-architecture-communal-depot-shard/) | 2026-11-13 | ✅ |
| 2 | [EON 的 shard 與 segmentation：為什麼資料分佈不是看 projection 的 segmentation](https://achi0012.github.io/vertica-tips/2026/11/vertica-eon-shards-segmentation/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/11/vertica-eon-shards-segmentation/) | 2026-11-14 | ✅ |
| 3 | [EON 三節點的資源池與記憶體實況：27 筆 resource pool 狀態怎麼讀](https://achi0012.github.io/vertica-tips/2026/11/vertica-eon-resource-pools-memory/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/11/vertica-eon-resource-pools-memory/) | 2026-11-15 | ✅ |
| 4 | [EON 的 ROS 與 storage container：1,424 個 container 與十億筆資料的實際分佈](https://achi0012.github.io/vertica-tips/2026/11/vertica-eon-ros-storage-containers/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/11/vertica-eon-ros-storage-containers/) | 2026-11-16 | ✅ |
| 5 | [EON 日常巡檢 12 支 SQL：shard 覆蓋、depot 命中率、communal 延遲一次看完](https://achi0012.github.io/vertica-tips/2026/11/vertica-eon-monitoring-sql/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/11/vertica-eon-monitoring-sql/) | 2026-11-17 | ✅ |
| 6 | [十億筆資料在 EON 上的查詢解剖：shard pruning 與 depot 命中如何決定 EXPLAIN 與實際時間](https://achi0012.github.io/vertica-tips/2026/11/vertica-eon-billion-row-query-anatomy/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/11/vertica-eon-billion-row-query-anatomy/) | 2026-11-18 | ✅ |
| 7 | [Enterprise 轉 EON 遷移檢查表：14 個上線前必須重新檢視的設定](https://achi0012.github.io/vertica-tips/2026/11/vertica-eon-migration-checklist/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/11/vertica-eon-migration-checklist/) | 2026-11-19 | ✅ |
| 8 | [EON 的連線入口與 load balancing：三個 port 到底是不是三份資料](https://achi0012.github.io/vertica-tips/2026/11/vertica-eon-connection-load-balancing/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/11/vertica-eon-connection-load-balancing/) | 2026-11-20 | ✅ |
| 9 | [EON 資料分佈的盲點：1,424 個 container、219 個 projection，卻只有 6 個有 partition 紀錄](https://achi0012.github.io/vertica-tips/2026/11/vertica-eon-container-partition-audit/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/11/vertica-eon-container-partition-audit/) | 2026-11-21 | ✅ |
| 10 | [EON 的 Tuple Mover 行為：什麼時候搬、搬到哪裡、跟 Enterprise 差在哪](https://achi0012.github.io/vertica-tips/2026/11/vertica-eon-tuple-mover/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/11/vertica-eon-tuple-mover/) | 2026-11-22 | ✅ |

## vertica-series-3（10/10）

| # | 中文標題 | English | 日期 | 狀態 |
|---|---|---|---|---|
| 1 | [Vertica 權限與角色實戰：GRANT、角色繼承、schema 層級與稽核](https://achi0012.github.io/vertica-tips/2026/11/vertica-roles-privileges-grant/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/11/vertica-roles-privileges-grant/) | 2026-11-23 | ✅ |
| 2 | [Vertica 查詢剖析實戰：從 EXPLAIN 到 PROFILE，逐節點找出慢在哪](https://achi0012.github.io/vertica-tips/2026/11/vertica-query-profiling-deep-dive/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/11/vertica-query-profiling-deep-dive/) | 2026-11-24 | ✅ |
| 3 | [Vertica × Kafka 整合：vkafka、scheduler 與微批次載入的實際行為](https://achi0012.github.io/vertica-tips/2026/11/vertica-kafka-integration-scheduler/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/11/vertica-kafka-integration-scheduler/) | 2026-11-25 | ✅ |
| 4 | [Vertica Python UDx 實戰：Scalar、Transform 與 Aggregate 三種函數](https://achi0012.github.io/vertica-tips/2026/11/vertica-python-udx-development/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/11/vertica-python-udx-development/) | 2026-11-26 | ✅ |
| 5 | [EON 的備份策略：vbr 備的是 catalog，資料在 communal storage](https://achi0012.github.io/vertica-tips/2026/11/vertica-eon-vbr-backup-communal/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/11/vertica-eon-vbr-backup-communal/) | 2026-11-27 | ✅ |
| 6 | [Vertica 安全連線與認證：TLS、LDAP、Kerberos 怎麼選、怎麼組合](https://achi0012.github.io/vertica-tips/2026/11/vertica-tls-ldap-kerberos-auth/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/11/vertica-tls-ldap-kerberos-auth/) | 2026-11-28 | ✅ |
| 7 | [Vertica 資源池進階：cascade、execution-time routing 與優先級排程](https://achi0012.github.io/vertica-tips/2026/11/vertica-resource-pool-advanced-routing/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/11/vertica-resource-pool-advanced-routing/) | 2026-11-29 | ✅ |
| 8 | [Vertica Workload Analyzer 解讀：它給的三類建議該不該照做](https://achi0012.github.io/vertica-tips/2026/11/vertica-workload-analyzer/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/11/vertica-workload-analyzer/) | 2026-11-30 | ✅ |
| 9 | [Vertica 25.4 → 26.x 升級 SOP：前置檢查、執行順序與回滾條件](https://achi0012.github.io/vertica-tips/2026/11/vertica-upgrade-26x-sop/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/11/vertica-upgrade-26x-sop/) | 2026-12-01 | ✅ |
| 10 | [Vertica 監控整合：Prometheus exporter 與 Grafana 儀表板設計](https://achi0012.github.io/vertica-tips/2026/12/vertica-prometheus-grafana-monitoring/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/12/vertica-prometheus-grafana-monitoring/) | 2026-12-02 | ✅ |

## vertica-series-4（12/12）

| # | 中文標題 | English | 日期 | 狀態 |
|---|---|---|---|---|
| 1 | [Vertica 資料一致性驗證：AUDIT() 量的是大小，不是對錯](https://achi0012.github.io/vertica-tips/2026/12/vertica-audit-data-consistency/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/12/vertica-audit-data-consistency/) | 2026-12-03 | ✅ |
| 2 | [Vertica 鎖與並行衝突診斷：誰在擋我的 DDL](https://achi0012.github.io/vertica-tips/2026/12/vertica-locks-concurrency-contention/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/12/vertica-locks-concurrency-contention/) | 2026-12-04 | ✅ |
| 3 | [COPY 載入失敗怎麼辦：REJECTED、exceptions 表與壞檔復原](https://achi0012.github.io/vertica-tips/2026/12/vertica-copy-error-handling-rejected/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/12/vertica-copy-error-handling-rejected/) | 2026-12-05 | ✅ |
| 4 | [Live Aggregate 與 Pre-join Projection：讓 GROUP BY 愈跑愈快](https://achi0012.github.io/vertica-tips/2026/12/vertica-live-aggregate-prejoin-projection/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/12/vertica-live-aggregate-prejoin-projection/) | 2026-12-06 | ✅ |
| 5 | [分區生命週期管理：自動新增、歸檔到下線的完整流程](https://achi0012.github.io/vertica-tips/2026/12/vertica-partition-lifecycle-archive/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/12/vertica-partition-lifecycle-archive/) | 2026-12-07 | ✅ |
| 6 | [時區與時間欄位實戰：TIMESTAMPTZ、AT TIME ZONE 與 UTC 邊界](https://achi0012.github.io/vertica-tips/2026/12/vertica-timezone-timestamptz-pitfalls/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/12/vertica-timezone-timestamptz-pitfalls/) | 2026-12-08 | ✅ |
| 7 | [Python UDx 進階：用 UDL 把外部資料源接進 Vertica](https://achi0012.github.io/vertica-tips/2026/12/vertica-python-udl-source-sink/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/12/vertica-python-udl-source-sink/) | 2026-12-10 | ✅ |
| 8 | [磁碟快滿了怎麼辦：ROS pushback、水位判讀與空間回收順序](https://achi0012.github.io/vertica-tips/2026/12/vertica-disk-pressure-ros-pushback/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/12/vertica-disk-pressure-ros-pushback/) | 2026-12-12 | ✅ |
| 9 | [EON 的節點間通訊與網路排查：節點看起來活著，叢集卻在互相等](https://achi0012.github.io/vertica-tips/2026/12/vertica-node-communication-network/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/12/vertica-node-communication-network/) | 2026-12-13 | ✅ |
| 10 | [EON 的 depot 深度解析：1,951 個檔案、693 次 eviction 背後在做什麼](https://achi0012.github.io/vertica-tips/2026/12/vertica-eon-depot-eviction-hit-rate/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/12/vertica-eon-depot-eviction-hit-rate/) | 2026-12-14 | ✅ |
| 11 | [EON 的 Epoch 與 grooming：為什麼只剩 1 筆 epoch，舊資料去哪了](https://achi0012.github.io/vertica-tips/2026/12/vertica-eon-epoch-grooming/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/12/vertica-eon-epoch-grooming/) | 2026-12-15 | ✅ |
| 12 | [EON 的 rebalance 與 resharding：搬的是 shard，不是資料檔](https://achi0012.github.io/vertica-tips/2026/12/vertica-eon-rebalance-resharding/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/12/vertica-eon-rebalance-resharding/) | 2026-12-16 | ✅ |

## vertica-series-5（13/13）

| # | 中文標題 | English | 日期 | 狀態 |
|---|---|---|---|---|
| 1 | [Vertica Join 策略解讀：什麼時候廣播、什麼時候分段、EXPLAIN 上哪裡看](https://achi0012.github.io/vertica-tips/2026/12/vertica-join-strategies-explain/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/12/vertica-join-strategies-explain/) | 2026-12-19 | ✅ |
| 2 | [Vertica 資料傾斜診斷：每節點 470／482／496 個 container，差距算不算 skew](https://achi0012.github.io/vertica-tips/2026/12/vertica-data-skew-diagnosis/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/12/vertica-data-skew-diagnosis/) | 2026-12-20 | ✅ |
| 3 | [Vertica Resegmentation 實戰：改 segmentation 要付多少代價](https://achi0012.github.io/vertica-tips/2026/12/vertica-resegmentation-cost/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/12/vertica-resegmentation-cost/) | 2026-12-21 | ✅ |
| 4 | [Vertica Sequence 與 IDENTITY：叢集上的自動遞增為什麼會跳號](https://achi0012.github.io/vertica-tips/2026/12/vertica-sequence-identity-pitfalls/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/12/vertica-sequence-identity-pitfalls/) | 2026-12-22 | ✅ |
| 5 | [Vertica Optimizer 開關與 Hint 實戰：把查詢計畫調成你要的樣子](https://achi0012.github.io/vertica-tips/2026/12/vertica-optimizer-hints-toggles/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/12/vertica-optimizer-hints-toggles/) | 2026-12-23 | ✅ |
| 6 | [Vertica 查詢記憶體超限：work area、maxquerymemorysize 與錯誤訊息怎麼讀](https://achi0012.github.io/vertica-tips/2026/12/vertica-query-memory-limits/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/12/vertica-query-memory-limits/) | 2026-12-24 | ✅ |
| 7 | [Vertica 效能基準怎麼量才可信：warmup、中位數、冷熱 cache 與五個陷阱](https://achi0012.github.io/vertica-tips/2026/12/vertica-benchmark-methodology/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/12/vertica-benchmark-methodology/) | 2026-12-27 | ✅ |
| 8 | [Vertica 查詢歷史稽核：query_requests 42.7 萬列裡找「昨晚誰在跑什麼」](https://achi0012.github.io/vertica-tips/2026/12/vertica-query-history-audit/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/12/vertica-query-history-audit/) | 2026-12-28 | ✅ |
| 9 | [Vertica 連線池與重試：EON 三入口、逾時與斷線下的正確姿勢](https://achi0012.github.io/vertica-tips/2026/12/vertica-connection-pool-retry/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/12/vertica-connection-pool-retry/) | 2026-12-29 | ✅ |
| 10 | [Vertica 資料磁碟加密（at-rest）與金鑰管理：能開到什麼程度](https://achi0012.github.io/vertica-tips/2026/12/vertica-disk-encryption-at-rest/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/12/vertica-disk-encryption-at-rest/) | 2026-12-30 | ✅ |
| 11 | [EON 的 node subscription 變更階段：31 筆 phase 紀錄在說什麼](https://achi0012.github.io/vertica-tips/2026/12/vertica-eon-node-subscription-phases/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/12/vertica-eon-node-subscription-phases/) | 2026-12-31 | ✅ |
| 12 | [EON 的 K-Safe=0 風險評估：三節點、四 shard、壞一台會怎樣](https://achi0012.github.io/vertica-tips/2026/12/vertica-eon-ksafe-risk/) | [EN](https://achi0012.github.io/vertica-tips/en/2026/12/vertica-eon-ksafe-risk/) | 2027-01-01 | ✅ |
| 13 | [EON 的 communal 清理與截斷狀態：為什麼 communal_cleanup_records 是 0 筆](https://achi0012.github.io/vertica-tips/2027/01/vertica-eon-communal-cleanup-truncation/) | [EN](https://achi0012.github.io/vertica-tips/en/2027/01/vertica-eon-communal-cleanup-truncation/) | 2027-01-02 | ✅ |
