---
layout: post
title: "Vertica 資料磁碟加密（at-rest）與金鑰管理：能開到什麼程度"
date: 2026-12-30 05:00:00 +0800
categories: vertica security
tags: [vertica, encryption, at-rest, security, key-management, compliance]
description: "Vertica 25.4 沒有內建的資料落地加密開關：testdb 的 563 個組態參數裡找不到，5 個 TLS configuration 全 DISABLE、EncryptSpreadComm 為空、cryptographic_keys 與 certificates 都是 0 筆，資料目錄所在 /dev/sda2 直接掛 ext4、/etc/crypttab 只有表頭。本文用實查輸出說明 Vertica 真正提供的加密位置（TLS、Spread、S3 SSE、vbr 備份、Voltage SecureData），以及未啟用時該補的 OS 磁碟加密、金鑰管理與合規對照。"
image: /assets/images/og/vertica-disk-encryption-at-rest-zh.png
faq:
  - q: "Vertica 有內建的資料磁碟加密（at-rest）開關嗎？"
    a: "在 25.4.0-0 的本機 testdb 上沒有。v_monitor.configuration_parameters 共 563 個參數，含 encrypt / tls / s3sse 字樣的只有 14 個，全部屬於 TLS、Spread 或 S3，沒有任何一個是「開啟資料檔加密」。5 個 TLS configuration 都是 DISABLE、EncryptSpreadComm 為空，v_catalog.cryptographic_keys 0 筆、certificates 0 筆；資料目錄 /opt/data/testdb/v_testdb_node0001_data 位在直接掛載的 ext4 /dev/sda2，/etc/crypttab 只有表頭。"
  - q: "那 Vertica 到底加密了哪些東西？"
    a: "傳輸層：client-server 的 server TLS、節點間 data_channel TLS 與 Spread 控制通道可加密（本機皆未啟用）；物件儲存：EON communal 或外部表可用 S3 SSE-S3 / SSE-KMS / SSE-C（本機 S3ServerSideEncryption 等參數皆空）；備份：vbr 寫 S3 時可設 cloud_storage_encrypt_at_rest=sse；欄位層：需 Voltage SecureData 或自建 UDF，本機 9 個 Voltage 與 28 個 AES 函式存在但呼叫失敗。"
  - q: "v_catalog.cryptographic_keys 是資料加密的金鑰表嗎？"
    a: "不是。它是 CREATE KEY 建立的私鑰，供 CREATE CERTIFICATE 與 TLS configuration 使用（例如 server、data_channel、https），不是拿來加密 ROS 資料檔的資料金鑰。本機該表 0 筆，只是因為沒有建立任何 TLS 金鑰；就算有 100 筆，也不代表資料落地被加密。"
  - q: "沒開磁碟加密時，合規查核前最少要補什麼？"
    a: "先把資料目錄、catalog、temp 與備份放進 OS / VM / 陣列層的加密磁碟（如 LUKS、雲端 volume 加密），確認 /dev/mapper 或雲端設定真的生效；EON 的 S3 communal 改用 SSE-KMS 並限制 kms:Decrypt 權限；備份目的地改成加密物件儲存或加密 volume；最後用一支唯讀 SQL 檢查 TLSMODE、EncryptSpreadComm、S3ServerSideEncryption 與 certificates 數量，留下稽核輸出與金鑰輪替紀錄。"
---

<!--
AI Summary: 2026-12-30 在 testdb（Vertica v25.4.0-0、單節點、30.71 GiB、6 核、70.28 GiB 投影資料）以唯讀查詢實測 at-rest 加密狀態：563 個組態參數中 14 個與加密/TLS/S3 有關，沒有任何內建資料檔加密開關；5 個 TLS configuration（LDAPAuth、LDAPLink、data_channel、https、server）全為 DISABLE，EncryptSpreadComm 為空，cryptographic_keys / certificates / vs_secret_manager_certificates 皆 0 筆；資料目錄 /opt/data/testdb/v_testdb_node0001_data（DATA,TEMP）與 catalog 位於 /dev/sda2 直掛 ext4，/etc/crypttab 只有註解表頭，v_monitor.disk_storage 顯示已用 704,296 MB、剩 195,943 MB（21%）。實測 public schema 有 28 個 encrypt_/decrypt_ AES 函式與 9 個 VoltageSecure 函式，但呼叫回 ERROR 2929（UDx side process broken pipe）與 ERROR 2858（Could not find function definition），未建立任何測試物件、未改任何設定。另以 select 'marker_literal_20261230' 驗證成功查詢的文字會原樣進 v_monitor.query_requests（總筆數 431,776），說明金鑰不應寫在 SQL 字面。官方文件面向：S3 SSE-S3/SSE-KMS/SSE-C、vbr CloudStorage 備份加密、TLS/Spread、Voltage SecureData；本機啟用步驟全部標為文件導向、未實測。
AI Keywords: Vertica, encryption at rest, disk encryption, LUKS, TLS, EncryptSpreadComm, S3 SSE, cryptographic_keys, Voltage SecureData, key management, compliance
-->
<!--more-->

---

## 一、先講結論

「Vertica 有沒有資料落地加密？」這個問題要拆成兩半：**傳輸中有，落地資料檔沒有內建開關。**

2026-12-30 在 `testdb`（Vertica **v25.4.0-0**、單節點）用唯讀查詢實查，得到可直接拿去做合規說明的結果：

- **沒有內建的 at-rest 加密參數。** `v_monitor.configuration_parameters` 共 **563** 個參數，名稱含 `encrypt`、`tls`、`s3sse` 的只有 **14** 個，全部屬於 TLS、Spread 或 S3；沒有任何一個能「開啟資料檔加密」。
- **網路層目前全關。** `SECURITY_CONFIG_CHECK('NETWORK')` 回報 Spread 未加密、data channel TLS 為 DISABLE、client-server TLS 為 DISABLE。5 個 TLS configuration（`LDAPAuth`、`LDAPLink`、`data_channel`、`https`、`server`）的 `mode` 全部是 **DISABLE**。
- **金鑰與憑證表是空的。** `v_catalog.cryptographic_keys` **0** 筆、`v_catalog.certificates` **0** 筆、`v_catalog.vs_secret_manager_certificates` **0** 筆。`cryptographic_keys` 是 `CREATE KEY` 給 TLS 憑證用的私鑰，**不是**資料加密金鑰。
- **OS 磁碟也沒加密。** 資料目錄 `/opt/data/testdb/v_testdb_node0001_data` 位於 `/dev/sda2` 直掛的 **ext4**，`lsblk` 看不到 `crypt` 裝置，`/etc/crypttab` 只有一行註解表頭。`v_monitor.disk_storage` 顯示該路徑已用 **704,296 MB**、剩 **195,943 MB（21%）**。
- **Off-node 選項確實存在，但本機沒設。** S3 相關參數 `S3ServerSideEncryption`、`S3SseCustomerAlgorithm`、`S3SseCustomerKey`、`S3SseKmsKeyId` 都是空字串；EON communal 與 vbr 備份的加密要靠這些參數或儲存層設定，本文只能做文件整理，**未實測**。
- **欄位層函式存在但不能用。** `public` schema 有 **28** 個 `encrypt_*` / `decrypt_*` AES 函式與 **9** 個 `VoltageSecure*` 函式，但實際呼叫分別得到 `ERROR 2929` 與 `ERROR 2858`；本機沒有接入 SecureData Appliance，這一節標為**未實測**。

> 本文沒有嘗試開啟任何加密設定，也沒有重啟資料庫。凡是「怎麼開」的段落都是**文件導向**；貼出來的查詢輸出則都是 2026-12-30 當下實查結果。

---

## 二、實測環境

| 項目 | 實查值 |
|---|---|
| 資料庫 | `testdb`，Vertica Analytic Database **v25.4.0-0** |
| 節點 | 1 個：`v_testdb_node0001`（`node_address` 192.168.100.9） |
| 主機資源 | `total_memory_bytes = 32,969,662,464`（**30.71 GiB**）、`processor_core_count = 6` |
| 資料量 | `v_monitor.projection_storage` 合計 **75,462,849,411 bytes（70.28 GiB）** |
| 儲存路徑 | `v_catalog.storage_locations`：`/opt/data/testdb/v_testdb_node0001_data`（DATA,TEMP）；catalog 路徑 `/opt/data/testdb/v_testdb_node0001_catalog/Catalog` |
| 檔案系統 | `/dev/sda2`，ext4，總量 880G、已用 644G（78%）、可用 192G |
| 查詢歷史 | `v_monitor.query_requests` **431,776** 列 |
| 測試物件 | **無**（全程唯讀；沒有建立 schema 或表） |
| 時間 | 2026-12-30 05:00–05:10（Asia/Taipei） |

```sql
=> SELECT version() AS v;
                                  v
----------------------------------------------------------------------
 Vertica Analytic Database v25.4.0-0
(1 row)
```

---

## 三、加密發生在哪一層：四層覆蓋圖

先把「誰加密了什麼」畫清楚，才不會把 TLS 當成 at-rest、或把金鑰表當成磁碟加密：

![Vertica 25.4 at-rest 加密四層覆蓋與 testdb 實查狀態：傳輸層 TLS 全 DISABLE、節點磁碟 ext4 無 LUKS、遠端 S3 參數為空、欄位層函式存在但呼叫失敗]({{ '/assets/images/encryption-at-rest-layers.svg' | relative_url }}){: loading="lazy" }

| 層 | Vertica 內建機制 | 本機狀態 | 是否保護 ROS 資料檔 |
|---|---|---|---|
| 傳輸層 client ↔ node | `server` TLS configuration、TLS authentication | DISABLE | ❌ 只保護網路 |
| 傳輸層 node ↔ node | Spread 控制通道（`EncryptSpreadComm`）、`data_channel` TLS | Spread 空、TLS DISABLE | ❌ 只保護網路 |
| 節點磁碟 | **沒有**；要靠 OS / RAID / VM 磁碟加密 | ext4 直掛、無 LUKS | ⚠️ 需外部補 |
| 遠端物件儲存 | S3 SSE-S3 / SSE-KMS / SSE-C（EON communal、外部表） | 參數皆空（本機非 EON） | ⚠️ 僅 EON/S3 路徑 |
| 備份 | vbr + S3 server-side encryption | 未設定、未實測 | ⚠️ 僅 S3 備份 |
| 欄位層 | Voltage SecureData、自建 UDF | 函式存在但呼叫失敗 | ⚠️ 需外部 SDA |

**重點**：前兩層是 in-transit，第四、五、六列是特定路徑的加密，**本機節點上的資料檔本身沒有任何一層在保護**。若 VM 或磁碟被整顆複製走，有權限掛載 `v_testdb_node0001_data` 的人（或 root）就能讀到資料檔案。

---

## 四、五個唯讀查詢：本機目前狀態

### 4.1 563 個參數裡，跟加密有關的只有 14 個

```sql
=> SELECT count(*) AS total_params FROM v_monitor.configuration_parameters;
 total_params
--------------
          563
(1 row)

=> SELECT parameter_name, current_value
   FROM v_monitor.configuration_parameters
   WHERE parameter_name ~* 'encrypt|tls|s3sse'
   ORDER BY 1;
     parameter_name       | current_value
--------------------------+---------------
 EncryptSpreadComm        |
 HttpsTLSConfig           | https
 ImportExportTLSMode      | prefer
 InternodeTLSConfig       | data_channel
 LDAPAuthTLSConfig        | LDAPAuth
 LDAPLinkTLSConfig        | LDAPLink
 MinTLSVersion            | 2
 S3ServerSideEncryption   |
 S3SseCustomerAlgorithm   |
 S3SseCustomerKey         |
 S3SseKmsKeyId            |
 ServerTLSConfig          | server
 TLSCipherSuites          |
 TLSRenegotiationLimit    | 0
(14 rows)
```

這 14 列不是「加密開關」，而是「選用哪個 TLS configuration」與 S3 SSE 參數。沒有任何列叫 `EncryptData`、`DataAtRestEncryption` 或 `DiskEncryption`。`S3ServerSideEncryption` 與 `EncryptSpreadComm` 是本機唯一能透過參數影響加密行為的兩個，而它們目前都是空字串（等於未啟用）。

### 4.2 `SECURITY_CONFIG_CHECK` 只檢查網路層，而且全部未過

```sql
=> SELECT SECURITY_CONFIG_CHECK('NETWORK');
SECURITY_CONFIG_CHECK
------------------------------------------------------------------------------------------------
 Spread security details:
* EncryptSpreadComm = []
Spread encryption is disabled
It is NOT safe to set/change other security config parameters while spread is not encrypted!
Please set EncryptSpreadComm to enable spread encryption first

Data Channel security details:
 TLS Configuration 'data_channel' TLSMODE is DISABLE
TLS on the data channel is disabled
Please set EncryptSpreadComm and configure TLS Configuration 'data_channel' to enable TLS on the data channel

Client-Server network security details:
* TLS Configuration 'server' TLSMODE is DISABLE
* TLS Configuration 'server' has a certificate unset
Client-Server TLS is disabled
To enable Client-Server TLS set a certificate on TLS Configuration 'server' and/or set the tlsmode to 'ENABLE' or higher
(1 row)
```

注意兩件事：第一，這個函式**只回報 NETWORK**（官方文件也寫目前只支援 `NETWORK`），所以「SECURITY_CONFIG_CHECK 全綠」不代表資料落地有加密。第二，它明確講「Spread 還沒加密前不要改其他安全參數」；官方建議順序是先 `EncryptSpreadComm`、重啟，再設 `data_channel` TLS，最後才處理 client-server。

### 4.3 五個 TLS configuration 全 DISABLE，金鑰與憑證 0 筆

```sql
=> SELECT name, mode, certificate, ca_certificates
   FROM v_catalog.vs_tls_configurations ORDER BY name;
    name      |  mode   | certificate | ca_certificates
--------------+---------+-------------+-----------------
 LDAPAuth     | DISABLE |           0 | []
 LDAPLink     | DISABLE |           0 | []
 data_channel | DISABLE |           0 | []
 https        | DISABLE |           0 | []
 server       | DISABLE |           0 | []
(5 rows)

=> SELECT (SELECT count(*) FROM v_catalog.cryptographic_keys)        AS keys,
          (SELECT count(*) FROM v_catalog.certificates)              AS certs,
          (SELECT count(*) FROM v_catalog.vs_secret_manager_certificates) AS sm_certs,
          (SELECT count(*) FROM v_catalog.vs_tls_configurations)     AS tls_configs;
 keys | certs | sm_certs | tls_configs
------+-------+----------+-------------
    0 |     0 |        0 |           5
(1 row)
```

`certificate` 欄位是 OID，不是憑證名稱；`0` 等於沒指定，`mode` 的 `DISABLE` 等於不啟用 TLS。`cryptographic_keys` 的欄位包含 `oid, name, owner, type, length, has_password, key, secret_manager_oid, secret_name, secret_manager_config`——這張表是 `CREATE KEY` 的私鑰儲存處，供 TLS 憑證與 `CREATE CERTIFICATE` 使用，**不是**資料檔加密的金鑰。本機沒有 TLS，所以它是空的。

### 4.4 資料路徑與 OS 磁碟：ext4 直掛，沒有 LUKS

```sql
=> SELECT node_name, location_label, location_path, location_usage, sharing_type
   FROM v_catalog.storage_locations ORDER BY node_name, location_id;
     node_name      | location_label |              location_path               | location_usage | sharing_type
--------------------+----------------+------------------------------------------+----------------+--------------
 v_testdb_node0001  |                | /opt/data/testdb/v_testdb_node0001_data  | DATA,TEMP      | NONE
(1 row)
```

```bash
$ findmnt -no SOURCE,FSTYPE,OPTIONS /opt/data/testdb/v_testdb_node0001_data
/dev/sda2 / ext4 rw,relatime 0 0

$ lsblk -o NAME,TYPE,FSTYPE,SIZE,MOUNTPOINT | tail -4
sda    disk          894.3G
├─sda1 part              1M
└─sda2 part ext4     894.3G /

$ cat /etc/crypttab
# <target name>	<source device>		<key file>	<options>
```

`/opt/data/testdb` 不是獨立掛載點，它跟根目錄一起在 `/dev/sda2`；`sda2` 的檔案系統型別直接是 `ext4`，不是 `crypt` / `dm-crypt`。`/etc/crypttab` 只有一行表頭，表示開機沒有解鎖任何 LUKS 卷。容器內以 `dmsetup ls` 查詢 device-mapper 被權限擋下（`Permission denied`），但 `lsblk` 與 `findmnt` 已足以確認這台主機的資料路徑沒有走 device-mapper 加密。

另外，`v_testdb_node0001_data` 權限是 `drwx------ dbadmin dbadmin`——這擋得住一般 Linux 使用者，但擋不住 root、可以 `sudo` 的 DBA、或能把整顆虛擬磁碟複製走的人。**檔案權限不是加密。**

### 4.5 磁碟用量與投影資料量

```sql
=> SELECT node_name, storage_path, storage_usage,
          disk_space_used_mb, disk_space_free_mb, disk_space_free_percent
   FROM v_monitor.disk_storage ORDER BY node_name, storage_usage;
     node_name      |                    storage_path                    | storage_usage | disk_space_used_mb | disk_space_free_mb | disk_space_free_percent
--------------------+----------------------------------------------------+---------------+--------------------+--------------------+-------------------------
 v_testdb_node0001  | /opt/data/testdb/v_testdb_node0001_catalog/Catalog | CATALOG       |             704296 |             195943 | 21%
 v_testdb_node0001  | /opt/data/testdb/v_testdb_node0001_data            | DATA,TEMP     |             704296 |             195943 | 21%
(2 rows)

=> SELECT sum(used_bytes) AS proj_bytes,
          round(sum(used_bytes) / 1024.0 / 1024 / 1024, 2) AS gib
   FROM v_monitor.projection_storage;
    proj_bytes    |   gib
------------------+---------
 75462849411      |   70.28
(1 row)
```

同一個檔案系統上的 catalog 與 data 路徑當然回報相同用量：已用 **704,296 MB**、剩 **195,943 MB（21%）**。這個數字也順便說明「加密整個資料目錄」不是零成本——LUKS 是整個 block device 加密，IO 模式與檔案大小都會受影響，而這台機器已經有 70.28 GiB 投影資料、檔案系統使用率 78%，要先確認剩餘空間夠不夠做金鑰輪替與暫存。

---

## 五、Vertica 真正提供的加密位置與金鑰管理

### 5.1 傳輸層：TLS 與 Spread 控制通道

官方文件把「EncryptSpreadComm、data_channel TLS、server TLS」明確列為 **in-transit** 的安全設定。本機三項都是關的，而且三者有先後順序：

1. `EncryptSpreadComm = 'vertica'`（由叢集自己產生 Spread 金鑰）或 `'aws-kms|<key-name>'`（啟動時從 AWS KMS 取金鑰）。官方文件註明明確寫**需要重啟資料庫**。
2. 設定 `data_channel` TLS configuration 並建立節點憑證，讓節點間資料通道加密。
3. 設定 `server` TLS configuration（或自訂名稱並改 `ServerTLSConfig`），再 `TLSMODE` 設 `ENABLE` 或更高。

`MinTLSVersion` 目前是 `2`（TLS 1.2 起），`TLSCipherSuites` 空、`TLSRenegotiationLimit` 0。這些都只影響連線，不影響磁碟上的 ROS / catalog 檔案。官方也提醒：啟用 internode 加密後，依網路品質與資料量，部分查詢可能變慢——這是「加密的代價」，不是 bug。

### 5.2 EON communal 與 S3 server-side encryption

EON 的 communal storage 不在節點磁碟上，而在 S3（或 S3 相容物件儲存）或 HDFS。Vertica 支援的是 **S3 原生的 server-side encryption（SSE）**，不是自己加密物件內容：

| 模式 | 參數設定 | 金鑰在哪 | 本機實查 |
|---|---|---|---|
| SSE-S3 | `S3ServerSideEncryption = 'AES256'` | S3 服務管理（AES-256） | 參數空 |
| SSE-KMS | `S3ServerSideEncryption = 'aws:kms'` + `S3SseKmsKeyId = '<key-id>'` | AWS KMS，需 `kms:Decrypt` / `Encrypt` 權限 | 參數空 |
| SSE-C | `S3SseCustomerAlgorithm = 'AES256'` + `S3SseCustomerKey = '<32 字元或 44 字元 base64>'` | 客戶端每次請求自帶 | 參數空 |

官方 S3 object store 文件寫：**預設讀寫 S3 資料不加密**；若 bucket 使用 SSE，資料庫必須有對應權限或設定才能存取。bucket 若是預設加密設定（SSE-S3），依文件可不改設定讀寫；若不是預設加密設定，則要設 `S3ServerSideEncryption = 'AES256'`。SSE-KMS 還需要 `aws:kms` 設定與 KMS key 權限，SSE-C 則是每次操作帶 key。SSE-KMS 的金鑰權限在 KMS 管理，不在 Vertica 內；SSE-C 的 key 是每次操作由 client 提供，所以不要把 key 寫進資料庫設定或 SQL。

本機 `testdb` 非 EON，這 4 個 S3 參數都是空字串，**EON 的實際 communal 設定未在本機驗證**；上表與設定步驟是依照 Vertica 25.4 官方文件整理，標記為文件導向。

### 5.3 備份：vbr 寫 S3 時可加密，本機備份沒有做

官方文件「Encrypting backups on Amazon S3」明確寫：**只支援 server-side encryption，不支援 client-side encryption**。備份設定檔的 `[CloudStorage]` 段有三個參數：

- `cloud_storage_encrypt_transport = True`：傳輸加密；使用 SSE-KMS 時必須開啟。
- `cloud_storage_encrypt_at_rest = sse`：備份落地加密；不給 KMS key 就用 SSE-S3。
- `cloud_storage_sse_kms_key_id = <key-id>`：KMS key ID。

有一個容易踩的細節：官方文件指出，**若在建立初始備份後才開加密，只有之後新增的 increment 會被加密**；要讓整份備份都加密，必須重新做一份完整備份。本機沒有跑過 vbr，備份目的地與加密狀態**未實測**；若備份放在本機磁碟而非 S3，Vertica 不提供備份檔加密，必須靠備份目的地所在的檔案系統或 volume 加密。

### 5.4 欄位層：Voltage SecureData 存在，但本機無法使用

Vertica 的欄位層加密是透過 **Voltage SecureData Appliance（SDA）** 的格式保留加密（FPE）函式，例如 `VoltageSecureProtect` / `VoltageSecureAccess`，文件所說的「encrypted at rest」指的是**欄位值以密文儲存**，不是整個資料檔加密。這需要外部的 Voltage SecureData Appliance、policy 與憑證，**不是**資料庫開關。

本機實查：

```sql
=> SELECT count(*) AS aes_funcs FROM v_catalog.user_functions
   WHERE schema_name = 'public'
     AND (function_name LIKE 'encrypt%' OR function_name LIKE 'decrypt%');
 aes_funcs
-----------
        28

=> SELECT count(*) AS voltage_funcs FROM v_catalog.user_functions
   WHERE function_name ILIKE 'Voltage%';
 voltage_funcs
---------------
             9
```

函式存在，但實際呼叫失敗：

```sql
=> SELECT encrypt_aes256('hello-vertica');
ERROR 2929:  Couldn't create new UDx side process, failed to get UDx side process info from zygote: Broken pipe

=> SELECT VoltageSecureProtect('test' USING PARAMETERS format='ssn');
ERROR 2858:  Could not find function definition
HINT:  This usually happens due to missing or corrupt libraries, libraries built with the wrong SDK version,
or due to a concurrent session dropping the library or function. Try recreating the library and function

=> SELECT VoltageSecureVersion();
ERROR 5401:  User-defined transform function VoltageSecureVersion must have an OVER clause
```

這三個錯誤的意義不同：`ERROR 2929` 是 UDx side process 起不來（本機 zygote/UDx 執行環境問題，不是金鑰錯）；`ERROR 2858` 是 Voltage 函式所需的程式庫或 SDA 設定不存在；`ERROR 5401` 是函式被歸類成 transform function、語法上需要 `OVER`。總結：**本機沒有可用的欄位加密路徑**，而且就算修好 UDx，仍需要 SecureData Appliance 才能做 FPE；這裡不做任何「假設它能用」的示範。

### 5.5 `CREATE KEY` 不等於資料加密金鑰

`v_catalog.cryptographic_keys` 的官方定義是「Stores private keys created by `CREATE KEY`」，`CREATE KEY` 語法為 `CREATE KEY name TYPE 'AES' | 'RSA' LENGTH ...`，用途在 TLS 章節：產生 RSA 私鑰、匯入私鑰、建立 CA 與 server 憑證。它本機 0 筆，**不能**被解讀為「所以資料沒加密」或「所以資料已加密」的證據；它只是告訴你「這裡沒有 TLS 憑證用的私鑰」。同樣地，`EncryptSpreadComm` 管的是 Spread 控制通道，`S3Sse*` 管的是 S3 物件；這三個名字都含「加密」，但沒有一個會加密 `/opt/data/.../v_testdb_node0001_data` 裡的 ROS 檔。

---

## 六、沒有內建 at-rest 時，補償措施怎麼排

先看威脅模型：要防的是「拿到磁碟映像 / 報廢磁碟 / 備份檔 / 物件儲存讀取權」的人，不是「已連上資料庫的 SQL 使用者」（那是權限與 access policy 的範圍）。依這個前提，補償措施的優先順序如下：

| 順序 | 補償措施 | 保護對象 | 本機現況 | 備註 |
|---|---|---|---|---|
| 1 | OS / VM 磁碟加密（LUKS dm-crypt、EBS 加密、GCP CMEK、Azure 磁碟加密） | catalog、data、temp、本機備份 | ❌ 未啟用 | 對 Vertica 透明；需停機或新 volume |
| 2 | 陣列 / SAN 控制器加密 | 整個 LUN | 未知（容器看不到） | 需儲存團隊確認；換控制器要金鑰 |
| 3 | S3 SSE-KMS（EON communal / 外部表） | 物件儲存中的資料 | 未設定（本機非 EON） | 權限與輪替在 KMS |
| 4 | vbr S3 備份加密（`cloud_storage_encrypt_at_rest = sse`） | 備份檔 | 未設定 | 舊 increment 不會補加密 |
| 5 | 欄位層加密 / tokenization（Voltage 或應用端） | 高敏感欄位 | 函式不可用 | 只保護特定欄位，查詢需改寫 |
| 6 | 權限、審計、金鑰託管 | 降低濫用風險 | 部分（檔案 700） | 不能取代加密，只能補強 |

**金鑰管理（KMS）該怎麼放**：

- **資料磁碟的金鑰**：由 OS 層管理（LUKS header、TPM、Tang/Clevis、雲端 KMS），不要跟資料庫備份放在同一台機器。遺失金鑰等於遺失整顆磁碟，必須有 escrow（託管）與輪替程序。
- **Spread 金鑰**：`EncryptSpreadComm = 'vertica'` 是資料庫自己產生；要集中管理就設 `aws-kms|<key-name>`，但注意官方文件說**啟動時才去 KMS 取**，所以 KMS 不可達時資料庫可能起不來；啟用要重啟。
- **S3 金鑰**：SSE-KMS 用 key policy + IAM 控制，記得 KMS key 與 bucket 同 region；SSE-C 的 key 由應用每次提供，不要寫進查詢或設定檔。
- **備份金鑰**：`cloud_storage_sse_kms_key_id` 與 bucket policy 要一起備份文件；不然還原時會發現解不開。
- **不要把金鑰寫在 SQL 裡**：本機用一個追蹤字串驗證，成功的查詢文字會原樣進入查詢歷史：

```sql
=> SELECT 'marker_literal_20261230' AS m;
=> SELECT start_timestamp, success, left(request, 100) AS req
   FROM v_monitor.query_requests
   WHERE request LIKE 'select ''marker_literal%' ORDER BY start_timestamp DESC LIMIT 3;
       start_timestamp        | success |                  req
------------------------------+---------+----------------------------------------
 2026-12-30 05:04:08.525345+08 | t       | select 'marker_literal_20261230' as m;
(1 row)
```

`query_requests` 目前有 **431,776** 列，查詢文字就是其中一個欄位。任何寫在 SQL 字面裡的金鑰（例如 `WHERE x = decrypt_aes256(col, 'my-key')`）都會留在查詢歷史與可能的外部日誌；正確做法是參數化、或在應用層/檢視層用受控的函式與權限隔離，而不是把 key 拼進 SQL。

---

## 七、開啟前的檢查清單（文件導向，未實測）

這一段是「如果要開，順序長怎樣」，**本機沒有執行**，不要當成已驗證的 runbook。

### 7.1 先確認你要保護的是哪一種資料

1. `SELECT node_name, location_path, location_usage FROM v_catalog.storage_locations;` 找出 DATA / TEMP / CATALOG 的實際路徑。
2. 若是 EON，另外找 communal storage 的路徑與類型（S3 / HDFS）；若是 Enterprise，確認備份目的地路徑。
3. 列出所有會複製資料的地方：節點磁碟、備份磁碟、S3 bucket、 exported CSV、log（`dbLog`、query_requests）。

### 7.2 OS 磁碟加密（以 LUKS 為例，未實測）

官方文件沒有內建 at-rest，所以最常見做法是作業系統層 LUKS：

1. 先在測試叢集演練金鑰產生、掛載、重開機自動解鎖（或手動輸入 passphrase）。
2. 停 Vertica（`admintools -t stop_db`），卸載資料卷，格式化並 `cryptsetup luksFormat`、`luksOpen`、建立 ext4。
3. 把原本 `/opt/data` 複製進加密卷，確認擁有者與權限（`dbadmin`）不變，掛載點一致。
4. 啟動資料庫，執行 `SELECT version()`、`SELECT count(*) FROM ...` 與一次完整備份/還原演練。
5. 量測查詢效能差異（AES-NI 開啟與否、I/O 大小）；若要有數字，就照基準方法量多次取中位數，而不是只看第一次。
6. 備份 LUKS header 與金鑰 escrow；確認磁碟報廢時的清除程序。

### 7.3 S3 / EON 與備份

- **S3 SSE-KMS**：先確認 bucket 預設加密與 KMS key policy，再在測試環境設 `S3ServerSideEncryption = 'aws:kms'`、`S3SseKmsKeyId`，用 `COPY ... FROM 's3://...'` 讀取與寫出，並從 CloudTrail/KMS 日誌確認有 `Decrypt`/`Encrypt` 呼叫。本機沒有 EON，這部分未實測。
- **vbr**：在備份設定檔加入 `[CloudStorage]` 三個參數，跑一份**新的**完整備份，再檢查物件 metadata（例如 S3 的 `ServerSideEncryption` 欄位）；不要只開設定就以為舊備份也加密了。
- **EON 節點的 local depot / catalog**：EON 的 communal 在 S3，不代表節點上的 depot 與 catalog 自動加密；本機節點路徑仍在 OS 磁碟上，仍需 7.2 的磁碟層保護。

---

## 八、常見錯誤與反模式

1. **把 TLS 當成 at-rest**：`SECURITY_CONFIG_CHECK` 全綠只表示網路層安全；磁碟上的 ROS 檔仍然明文。TLS 保護的是「路上」，不是「躺著」。
2. **看到 `cryptographic_keys` 就以為有資料加密**：它是 `CREATE KEY` 的私鑰表，供 TLS 憑證使用。本機 0 筆，不代表「所以資料沒加密」；反過來，未來 TLS 建好後它會變多筆，也不代表資料檔被加密。
3. **以為 `EncryptSpreadComm` 會加密資料**：它只加密 Spread 控制通道（且需要重啟）；`data_channel` TLS 只是節點間通道。兩者都與 ROS 檔無關。
4. **把金鑰寫進 SQL 或檢視定義**：查詢文字會進 `v_monitor.query_requests`（本機 431,776 列），有權限看系統表的人就看得到；用參數化、KMS、或限制函式執行權限。
5. **只加密 communal，忘了 local depot / 備份**：S3 SSE 保護的是 S3 上的物件；節點磁碟、舊的 S3 備份 increment、以及匯出的 CSV 仍然是明文。備份加密開啟前後的 increment 差異是官方明講的坑。
6. **以為壓縮或編碼等於加密**：Vertica 會壓縮與編碼 ROS 資料，但這不是密碼學保護；有檔案讀取權的人仍可透過工具還原。
7. **在正式環境直接試開 `EncryptSpreadComm` / TLS**：這些會改安全設定、需要重啟、且順序錯誤可能讓節點無法加入；先在測試環境照官方順序做，並準備回復計畫。

---

## 九、風險與建議

### 現在就能做（唯讀 / 低風險）

- 用本文第四節的 SQL 做一次基準盤點，存下輸出與日期：`v_monitor.configuration_parameters`、`SECURITY_CONFIG_CHECK('NETWORK')`、`v_catalog.vs_tls_configurations`、`v_catalog.cryptographic_keys`、`v_catalog.storage_locations`、`v_monitor.disk_storage`。
- 在資產清冊標明：這台 `testdb` 的資料目錄在 `/dev/sda2` ext4、無 LUKS；`/etc/crypttab` 只有表頭；5 個 TLS configuration 全 DISABLE；S3 參數全空。
- 盤點 `v_monitor.query_requests` 的保存期限與誰有 SELECT 權限（金鑰若曾出現在 SQL 會留在裡面）。
- 檢查備份清單與目的地：是否只有本機磁碟、是否有 S3 SSE 設定、是否有舊的未加密備份。
- 確認 EON（如果有）的 communal 路徑與 S3 bucket 的預設加密，再決定是否要補 `S3ServerSideEncryption`。

### 需要變更（要窗口 / 要核准 / 本機未實測）

- 開 OS 磁碟加密（LUKS / 雲端 volume 加密 / 陣列加密）：需要停機、複製資料、量測效能與備份金鑰。
- 設 `EncryptSpreadComm` 與 TLS：需要重啟，且順序是 Spread → data_channel → server；先確認 `SECURITY_CONFIG_CHECK` 與用戶端憑證。
- EON / S3 communal 改 SSE-KMS：需要 KMS key policy、bucket policy、測試讀寫與還原；不要把 KMS key 與資料放在同一帳號的過寬權限下。
- vbr 備份加密：要重新做完整備份，並確認還原流程；舊 increment 不會自動補加密。
- 欄位層加密：要採購/接入 Voltage SecureData 或自行開發 UDF，並改寫查詢與 access policy；本機目前 `ERROR 2929` / `ERROR 2858`，不是「開個參數」就能完成。

### 合規對照（常被問到的三條）

- **PCI DSS**：要求儲存的 PAN 無法被讀取（encryption / hashing / truncation / tokenization）；若磁碟層沒有加密，至少要有欄位層 tokenization 或加密，並限制解密權限。本文不替代正式合規判斷，請以稽核師與最新版條文為準。
- **HIPAA Security Rule**：`45 CFR 164.312(a)(2)(iv)` 把 encryption and decryption 列為 addressable 的存取控制實作；未加密時要記錄等效補償措施與風險分析。
- **GDPR Art. 32(1)(a)**：明列「encryption of personal data」為適當技術措施之一；能否主張「已加密」取決於實際資料與金鑰是否分離。

---

## 十、參考資料

- Vertica 25.4 官方文件：Security parameters（`EncryptSpreadComm`、`ServerTLSConfig`、`MinTLSVersion`）  
  https://docs.vertica.com/25.4.x/en/sql-reference/config-parameters/security-parameters/
- Vertica 25.4 官方文件：S3 object store（SSE-S3 / SSE-KMS / SSE-C）  
  https://docs.vertica.com/25.4.x/en/sql-reference/file-systems-and-object-stores/s3-object-store/
- Vertica 25.4 官方文件：Additional considerations for cloud storage（vbr S3 備份加密）  
  https://docs.vertica.com/25.4.x/en/admin/backup-and-restore/setting-up-backup-locations/additional-considerations-cloud-storage/
- Vertica 25.4 官方文件：How OpenText Analytics Database and SecureData work together（欄位層加密）  
  https://docs.vertica.com/25.4.x/en/voltage-securedata-integration/how-and-securedata-work-together/
- Vertica 25.4 官方文件：CRYPTOGRAPHIC_KEYS  
  https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-catalog-schema/cryptographic-keys/
- Vertica 25.4 官方文件：CREATE KEY  
  https://docs.vertica.com/25.4.x/en/sql-reference/statements/create-statements/create-key/
- Vertica 25.4 官方文件：SECURITY_CONFIG_CHECK  
  https://docs.vertica.com/25.4.x/en/sql-reference/functions/management-functions/db-functions/security-config-check/
- Vertica 25.4 官方文件：TLS protocol overview  
  https://docs.vertica.com/25.4.x/en/security-and-authentication/tls-protocol
- Vertica Forum：built-in encryption at rest 是否預設啟用（社群討論，非官方文件）  
  https://forum.vertica.com/discussion/242564/vertica-by-itself-no-voltage-integration-does-it-have-data-encrypted-at-rest-by-default
