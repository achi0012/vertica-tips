---
layout: post_en
title: "Data-at-Rest Encryption in Vertica and Key Management: How Far Can It Go?"
date: 2026-12-30 05:00:00 +0800
categories: vertica security
tags: [vertica, encryption, at-rest, security, key-management, compliance]
description: "Vertica 25.4 has no built-in switch for encrypting data files at rest: none of the 563 configuration parameters on testdb turns it on, all five TLS configurations are DISABLE, EncryptSpreadComm is empty, cryptographic_keys and certificates both hold zero rows, and the data directory sits on a directly mounted ext4 /dev/sda2 with only a comment in /etc/crypttab. Using real query output, this article maps what Vertica does encrypt (TLS, Spread, S3 SSE, vbr backups, Voltage SecureData), then covers the OS disk encryption, key management, and compliance controls you need when none of it is enabled."
image: /assets/images/og/vertica-disk-encryption-at-rest-en.png
faq:
  - q: "Does Vertica have a built-in data-at-rest encryption switch?"
    a: "Not on this 25.4.0-0 testdb. Of 563 rows in v_monitor.configuration_parameters, only 14 names match encrypt, tls, or s3sse, and every one belongs to TLS, Spread, or S3; none turns on data-file encryption. All five TLS configurations are DISABLE, EncryptSpreadComm is empty, v_catalog.cryptographic_keys has 0 rows, certificates has 0 rows, and the data directory /opt/data/testdb/v_testdb_node0001_data lives on a directly mounted ext4 /dev/sda2 where /etc/crypttab contains only its header."
  - q: "What does Vertica actually encrypt, then?"
    a: "In transit: client-server server TLS, internode data_channel TLS, and the Spread control channel can be encrypted, though all are disabled here. Object storage: EON communal storage or external tables can use S3 SSE-S3, SSE-KMS, or SSE-C, but the S3 parameters here are empty. Backups: vbr can set cloud_storage_encrypt_at_rest=sse for S3, not tested here. Column level: Voltage SecureData or your own UDF; this host has 9 Voltage and 28 AES functions in the catalog, but calling them fails."
  - q: "Is v_catalog.cryptographic_keys a data encryption key table?"
    a: "No. It stores private keys created by CREATE KEY for CREATE CERTIFICATE and TLS configurations such as server, data_channel, and https; it is not a table of data encryption keys for ROS files. This host has 0 rows only because no TLS key was created. Having 100 rows there would still say nothing about whether data on disk is encrypted."
  - q: "If disk encryption is off, what is the minimum to fix before a compliance audit?"
    a: "First move the data, catalog, temp, and backups onto encrypted OS, VM, or array storage such as LUKS or cloud volume encryption, and verify that /dev/mapper or the cloud setting is actually active. For EON S3 communal storage, switch to SSE-KMS and restrict kms:Decrypt. Put backups on encrypted object storage or an encrypted volume. Finally, keep a read-only SQL check of TLSMODE, EncryptSpreadComm, S3ServerSideEncryption, and certificate counts as audit evidence, along with a key rotation record."
---
<!--more-->

---

## 1. Bottom line first

“Does Vertica encrypt data at rest?” has two answers: **yes in transit, and no built-in switch for data files on disk.**

On 2026-12-30 I ran read-only queries against `testdb` (Vertica **v25.4.0-0**, single node). The results you can take straight into a compliance discussion:

- **There is no built-in at-rest encryption parameter.** `v_monitor.configuration_parameters` has **563** entries; only **14** names match `encrypt`, `tls`, or `s3sse`, and all belong to TLS, Spread, or S3. None turns on data-file encryption.
- **The network layer is entirely off.** `SECURITY_CONFIG_CHECK('NETWORK')` reports Spread unencrypted, the data channel TLSMODE DISABLE, and client-server TLS DISABLE. All five TLS configurations (`LDAPAuth`, `LDAPLink`, `data_channel`, `https`, `server`) report `mode = DISABLE`.
- **Key and certificate tables are empty.** `v_catalog.cryptographic_keys` has **0** rows, `v_catalog.certificates` **0**, and `v_catalog.vs_secret_manager_certificates` **0**. `cryptographic_keys` holds `CREATE KEY` private keys for TLS certificates, **not** data encryption keys.
- **The OS disk is not encrypted either.** The data directory `/opt/data/testdb/v_testdb_node0001_data` lives on a directly mounted **ext4** `/dev/sda2`; `lsblk` shows no `crypt` device, and `/etc/crypttab` has only its comment header. `v_monitor.disk_storage` reports **704,296 MB** used and **195,943 MB (21%)** free on that path.
- **Off-node options exist but are not configured here.** `S3ServerSideEncryption`, `S3SseCustomerAlgorithm`, `S3SseCustomerKey`, and `S3SseKmsKeyId` are all empty strings. EON communal storage and vbr backup encryption depend on those parameters or on the storage layer; this article can only document them, **not test them here**.
- **Column functions exist but do not work here.** Schema `public` contains **28** `encrypt_*` / `decrypt_*` AES functions and **9** `VoltageSecure*` functions, but calls return `ERROR 2929` and `ERROR 2858` respectively. There is no SecureData Appliance attached; that section is marked **not tested**.

> I did not enable any encryption setting or restart the database. Every “how to enable it” section is **documentation-oriented**; every query output shown is from the live system on 2026-12-30.

---

## 2. Lab environment

| Item | Measured value |
|---|---|
| Database | `testdb`, Vertica Analytic Database **v25.4.0-0** |
| Node | One: `v_testdb_node0001` (`node_address` 192.168.100.9) |
| Host resources | `total_memory_bytes = 32,969,662,464` (**30.71 GiB**), `processor_core_count = 6` |
| Data volume | `v_monitor.projection_storage` total **75,462,849,411 bytes (70.28 GiB)** |
| Storage paths | `v_catalog.storage_locations`: `/opt/data/testdb/v_testdb_node0001_data` (DATA,TEMP); catalog `/opt/data/testdb/v_testdb_node0001_catalog/Catalog` |
| File system | `/dev/sda2`, ext4, 880G total, 644G used (78%), 192G available |
| Query history | `v_monitor.query_requests`: **431,776** rows |
| Lab objects | **None** (read-only throughout; no schema or table created) |
| Time | 2026-12-30 05:00–05:10 (Asia/Taipei) |

```sql
=> SELECT version() AS v;
                                  v
----------------------------------------------------------------------
 Vertica Analytic Database v25.4.0-0
(1 row)
```

---

## 3. Where encryption sits: a four-layer coverage map

Draw the layers first, or you will mistake TLS for at-rest encryption and a key table for a disk cipher:

![Four layers of at-rest encryption coverage in Vertica 25.4 and their measured state on testdb: transport TLS all DISABLE, node disk ext4 with no LUKS, remote S3 parameters empty, column functions present but calls failing]({{ '/assets/images/encryption-at-rest-layers.svg' | relative_url }}){: loading="lazy" }

| Layer | Built-in Vertica mechanism | State here | Protects ROS data files? |
|---|---|---|---|
| Transport, client ↔ node | `server` TLS configuration, TLS authentication | DISABLE | ❌ Network only |
| Transport, node ↔ node | Spread control channel (`EncryptSpreadComm`), `data_channel` TLS | Spread empty, TLS DISABLE | ❌ Network only |
| Node disk | **None**; relies on OS, RAID, or VM disk encryption | ext4 direct mount, no LUKS | ⚠️ External fix required |
| Remote object store | S3 SSE-S3 / SSE-KMS / SSE-C (EON communal, external tables) | All parameters empty (not EON here) | ⚠️ EON/S3 paths only |
| Backups | vbr with S3 server-side encryption | Not configured, not tested | ⚠️ S3 backups only |
| Column level | Voltage SecureData, custom UDF | Functions present, calls fail | ⚠️ Needs external SDA |

**The key point**: the first two rows are in-transit encryption, and the last three cover only specific paths. **Nothing in this list protects the data files on the local node.** Anyone who can mount `v_testdb_node0001_data` (or copy the virtual disk and mount it elsewhere) can read the files.

---

## 4. Five read-only queries: what this host actually shows

### 4.1 Only 14 of 563 parameters mention encryption at all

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

These 14 rows are not encryption switches; they select a TLS configuration or set S3 SSE options. There is no `EncryptData`, `DataAtRestEncryption`, or `DiskEncryption`. `S3ServerSideEncryption` and `EncryptSpreadComm` are the only two that can change encryption behaviour through parameters on this host, and both are currently empty strings, meaning disabled.

### 4.2 `SECURITY_CONFIG_CHECK` only checks the network layer, and everything fails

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

Two things to notice. First, this function **only reports NETWORK** (the docs say only `NETWORK` is supported today), so an all-green `SECURITY_CONFIG_CHECK` does not mean data on disk is encrypted. Second, it explicitly warns not to change other security parameters while Spread is unencrypted. The documented order is Spread first, restart, then `data_channel` TLS, and only then client-server TLS.

### 4.3 All five TLS configurations are DISABLE; keys and certificates are zero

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

`certificate` is an OID, not a certificate name; `0` means none assigned, and `mode = DISABLE` means TLS is off. `cryptographic_keys` has columns `oid, name, owner, type, length, has_password, key, secret_manager_oid, secret_name, secret_manager_config`: it is where `CREATE KEY` private keys live for TLS certificates and `CREATE CERTIFICATE`. It is **not** a data encryption key table. With no TLS configured, it is empty.

### 4.4 Data path and OS disk: ext4 direct mount, no LUKS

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

`/opt/data/testdb` is not a separate mount; it shares the root file system on `/dev/sda2`. The file system type of `sda2` is plain `ext4`, not `crypt` or `dm-crypt`. `/etc/crypttab` contains only its header line, so nothing is unlocked at boot. `dmsetup ls` inside this container failed with `Permission denied`, but `lsblk` and `findmnt` are enough to show that the data path is not using device-mapper encryption.

Also note the permissions on the data directory: `drwx------ dbadmin dbadmin`. That keeps ordinary Linux users out, but not root, not a DBA with sudo, and not someone who can copy the virtual disk. **File permissions are not encryption.**

### 4.5 Disk usage and projection volume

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

Catalog and data share one file system, so both paths naturally report the same usage: **704,296 MB** used, **195,943 MB (21%)** free. This is also a reminder that encrypting the whole data directory is not free: LUKS encrypts the entire block device and affects I/O patterns and file sizes. This host already holds 70.28 GiB of projection data and its file system is 78% used, so check free space for key rotation and temporary copies before you start.

---

## 5. What Vertica really offers for encryption and key management

### 5.1 Transport: TLS and the Spread control channel

The official docs list `EncryptSpreadComm`, `data_channel` TLS, and `server` TLS explicitly as **in-transit** security settings. All three are off here, and they have a required order:

1. `EncryptSpreadComm = 'vertica'` (the cluster generates the Spread key) or `'aws-kms|<key-name>'` (fetched from AWS KMS at startup). The docs state plainly that this **requires a database restart**.
2. Configure the `data_channel` TLS configuration and create node certificates so internode data traffic is encrypted.
3. Configure the `server` TLS configuration (or a custom name via `ServerTLSConfig`) and set `TLSMODE` to `ENABLE` or higher.

`MinTLSVersion` is `2` (TLS 1.2 minimum), `TLSCipherSuites` is empty, and `TLSRenegotiationLimit` is 0. None of these touches ROS or catalog files on disk. The docs also warn that enabling internode encryption can slow some queries depending on traffic and network quality; that is the cost of encryption, not a bug.

### 5.2 EON communal storage and S3 server-side encryption

EON communal storage does not live on node disks; it is on S3 (or S3-compatible object storage) or HDFS. What Vertica supports is **S3's own server-side encryption (SSE)**, not encryption performed by Vertica itself:

| Mode | Parameters | Where the key lives | Measured here |
|---|---|---|---|
| SSE-S3 | `S3ServerSideEncryption = 'AES256'` | S3 service, AES-256 | Empty |
| SSE-KMS | `S3ServerSideEncryption = 'aws:kms'` + `S3SseKmsKeyId = '<key-id>'` | AWS KMS; needs `kms:Decrypt` / `Encrypt` | Empty |
| SSE-C | `S3SseCustomerAlgorithm = 'AES256'` + `S3SseCustomerKey = '<32-char or 44-char base64>'` | Client sends it per request | Empty |

The official S3 object store page states that **by default the database reads and writes S3 data unencrypted**; if a bucket uses SSE, the database needs the matching permissions or settings. For a bucket with the default encryption settings (SSE-S3), the docs say the database can read and write with no further changes; otherwise set `S3ServerSideEncryption = 'AES256'`. SSE-KMS also needs `aws:kms` plus KMS key permissions, and SSE-C supplies the key per operation. SSE-KMS key permissions live in KMS, not Vertica; SSE-C keys are supplied by the client on each operation, so never store them in database settings or SQL.

This `testdb` is not EON; all four S3 parameters are empty. **EON communal encryption is not verified on this host**; the table and steps above are from the Vertica 25.4 documentation and marked documentation-oriented.

### 5.3 Backups: vbr can encrypt S3 backups, but nothing is set here

The official “Encrypting backups on Amazon S3” section is explicit: **only server-side encryption is supported; client-side encryption is not.** Three parameters in the `[CloudStorage]` section of the vbr config file:

- `cloud_storage_encrypt_transport = True`: transport encryption; required when using SSE-KMS.
- `cloud_storage_encrypt_at_rest = sse`: at-rest encryption; uses SSE-S3 if no KMS key is supplied.
- `cloud_storage_sse_kms_key_id = <key-id>`: the KMS key ID.

One easy trap: the docs note that **if you enable encryption after the initial backup, only later increments are encrypted**. To encrypt the whole backup, take a new full backup. No vbr job has been run here, and the backup destination and encryption state are **not tested**. If backups go to a local disk rather than S3, Vertica does not encrypt backup files; you must rely on the file system or volume underneath.

### 5.4 Column level: Voltage SecureData exists, but it does not work here

Vertica's column-level encryption is implemented through **Voltage SecureData Appliance (SDA)** format-preserving encryption (FPE) functions such as `VoltageSecureProtect` and `VoltageSecureAccess`. What the docs call “encrypted at rest” there means **ciphertext stored in column values**, not whole-file encryption. It requires an external SecureData Appliance, policies, and credentials; it is **not** a database switch.

Measured on this host:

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

The functions exist, but the calls fail:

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

The errors mean different things: `ERROR 2929` means the UDx side process could not start (a host UDx/zygote issue, not a wrong key); `ERROR 2858` means the library or SDA configuration the Voltage function needs is absent; `ERROR 5401` means the function is classified as a transform function and syntactically needs an `OVER` clause. Bottom line: **there is no working column-encryption path on this host**, and even after fixing UDx, FPE still requires a SecureData Appliance. I do not pretend it works.

### 5.5 `CREATE KEY` is not a data encryption key

`v_catalog.cryptographic_keys` is officially defined as “Stores private keys created by `CREATE KEY`”. `CREATE KEY` syntax is `CREATE KEY name TYPE 'AES' | 'RSA' LENGTH ...`, and the documentation uses it in the TLS section: generating RSA private keys, importing keys, and creating CA and server certificates. Its 0 rows here **cannot** be read as “data is encrypted” or “data is not encrypted”; it only says “no private keys for TLS certificates exist”. Likewise, `EncryptSpreadComm` covers the Spread control channel and `S3Sse*` covers S3 objects. All three names contain “encrypt”, but none of them encrypts the ROS files under `/opt/data/.../v_testdb_node0001_data`.

---

## 6. Compensating controls when built-in at-rest encryption does not exist

Start with the threat model: you are protecting against someone who obtains a disk image, a retired disk, a backup file, or object-store read access, not against a SQL user who already connected (that is privileges and access policies). Under that model, order the controls as follows:

| Order | Control | Protects | State here | Notes |
|---|---|---|---|---|
| 1 | OS / VM disk encryption (LUKS dm-crypt, EBS encryption, GCP CMEK, Azure disk encryption) | catalog, data, temp, local backups | ❌ Off | Transparent to Vertica; needs downtime or a new volume |
| 2 | Array / SAN controller encryption | Whole LUN | Unknown (invisible in container) | Confirm with storage team; controller replacement needs keys |
| 3 | S3 SSE-KMS (EON communal / external tables) | Data in object storage | Not set (not EON here) | Permissions and rotation live in KMS |
| 4 | vbr S3 backup encryption (`cloud_storage_encrypt_at_rest = sse`) | Backup files | Not set | Existing increments are not retroactively encrypted |
| 5 | Column encryption / tokenization (Voltage or application) | Specific sensitive columns | Functions unusable | Protects only selected columns; queries must change |
| 6 | Permissions, audit, key custody | Reduces misuse risk | Partial (`700` on data dir) | Cannot replace encryption, only reinforce it |

**Where key management belongs**:

- **Disk keys**: managed at the OS layer (LUKS header, TPM, Tang/Clevis, cloud KMS), never on the same host as the backups. Losing the key means losing the disk; have escrow and rotation procedures.
- **Spread key**: `EncryptSpreadComm = 'vertica'` lets the database generate it; for centralized management use `aws-kms|<key-name>`. The docs say it is **fetched at startup**, so an unreachable KMS can block startup, and enabling it requires a restart.
- **S3 keys**: SSE-KMS uses key policies plus IAM; keep the KMS key in the same region as the bucket. SSE-C keys are supplied per request; do not put them in query text or config files.
- **Backup keys**: document `cloud_storage_sse_kms_key_id` and the bucket policy together with the backup; otherwise a restore may find itself unable to decrypt.
- **Never put keys in SQL**: a marker string on this host shows that successful query text is stored verbatim in query history:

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

`query_requests` holds **431,776** rows, and query text is one of its columns. Any key written as a SQL literal, for example `WHERE x = decrypt_aes256(col, 'my-key')`, stays in query history and possibly external logs. Parameterize it, or isolate the function behind controlled views and privileges instead of concatenating the key into SQL.

---

## 7. A pre-enable checklist (documentation-oriented, not tested)

This section describes the order if you decide to enable encryption. **None of it was executed on this host**; do not treat it as a verified runbook.

### 7.1 First decide which data you are protecting

1. `SELECT node_name, location_path, location_usage FROM v_catalog.storage_locations;` to find the actual DATA, TEMP, and CATALOG paths.
2. For EON, also find the communal storage path and type (S3 or HDFS); for Enterprise, confirm the backup destination.
3. List every place data is copied: node disks, backup disks, S3 buckets, exported CSV, logs (`dbLog`, `query_requests`).

### 7.2 OS disk encryption (LUKS as an example, not tested)

Since there is no built-in at-rest feature, the usual approach is operating-system level LUKS:

1. Rehearse key generation, mount, and boot-time unlock (or manual passphrase) on a test cluster.
2. Stop Vertica (`admintools -t stop_db`), unmount the data volume, run `cryptsetup luksFormat` and `luksOpen`, and create ext4.
3. Copy the existing `/opt/data` into the encrypted volume, verify ownership and permissions (`dbadmin`) and that the mount point is unchanged.
4. Start the database and run `SELECT version()`, a `count(*)` on real tables, and a full backup/restore rehearsal.
5. Measure query performance with and without encryption (AES-NI enabled, I/O sizes); if you want numbers, follow a benchmark method with repeated runs and medians rather than trusting the first run.
6. Back up the LUKS header and escrow the key, and confirm the disk disposal procedure.

### 7.3 S3 / EON and backups

- **S3 SSE-KMS**: confirm bucket default encryption and the KMS key policy, then in a test environment set `S3ServerSideEncryption = 'aws:kms'` and `S3SseKmsKeyId`, read and write with `COPY ... FROM 's3://...'`, and confirm `Decrypt`/`Encrypt` calls in CloudTrail or KMS logs. This host is not EON; this part is not tested.
- **vbr**: add the three `[CloudStorage]` parameters to the backup config, take a **new** full backup, and inspect object metadata (for example the S3 `ServerSideEncryption` field). Do not assume setting the option encrypts old backups.
- **EON local depot and catalog**: communal storage on S3 does not mean the depot and catalog on each node are encrypted. Those still sit on node disks and still need 7.2.

---

## 8. Common mistakes and anti-patterns

1. **Mistaking TLS for at-rest encryption**: an all-green `SECURITY_CONFIG_CHECK` only covers the network. TLS protects data on the wire, not data sitting on disk.
2. **Assuming `cryptographic_keys` means data encryption**: it is the `CREATE KEY` table for TLS certificates. Zero rows here does not mean “data is not encrypted”, and many rows later would not mean “data files are encrypted”.
3. **Expecting `EncryptSpreadComm` to encrypt data**: it encrypts only the Spread control channel and requires a restart; `data_channel` TLS encrypts only internode traffic. Neither touches ROS files.
4. **Putting keys in SQL or view definitions**: query text is retained in `v_monitor.query_requests` (431,776 rows here). Anyone who can read system tables can read it. Use parameters, KMS, or restrict execute privileges on the functions.
5. **Encrypting communal storage but forgetting the depot and backups**: S3 SSE protects objects in S3; node disks, older S3 backup increments, and exported CSV remain plaintext. The docs explicitly note the increment behaviour when backup encryption is enabled late.
6. **Treating compression as encryption**: Vertica compresses and encodes ROS data, but that is not cryptographic protection; someone with file read access can still recover it with tools.
7. **Turning on `EncryptSpreadComm` or TLS directly in production**: these change security settings, require restarts, and wrong ordering can prevent nodes from joining. Test first in a lab following the documented order, with a rollback plan.

---

## 9. Risk and recommendations

### You can do now (read-only, low risk)

- Run the checklist queries in section 4 and save the output with today’s date: `v_monitor.configuration_parameters`, `SECURITY_CONFIG_CHECK('NETWORK')`, `v_catalog.vs_tls_configurations`, `v_catalog.cryptographic_keys`, `v_catalog.storage_locations`, and `v_monitor.disk_storage`.
- Record in the asset inventory: this `testdb` keeps its data directory on `/dev/sda2` ext4 with no LUKS; `/etc/crypttab` has only a header; all five TLS configurations are DISABLE; S3 parameters are empty.
- Review the retention window and SELECT privileges on `v_monitor.query_requests` (keys that ever appeared in SQL remain there).
- Review the backup list and destinations: local disk only? S3 SSE configured? any old unencrypted backups?
- For EON (if any), check the communal path and the S3 bucket default encryption before deciding whether to set `S3ServerSideEncryption`.

### Requires change (maintenance window, approval, not tested here)

- OS disk encryption (LUKS, cloud volume encryption, array encryption): needs downtime, data copy, performance measurement, and key backup.
- `EncryptSpreadComm` and TLS: needs restarts and follows Spread → data_channel → server; verify `SECURITY_CONFIG_CHECK` and client certificates first.
- EON / S3 communal to SSE-KMS: needs KMS key policies, bucket policies, and tested read/write and restore paths; avoid overly broad permissions on the KMS key.
- vbr backup encryption: requires a new full backup and a restore test; old increments are not retroactively encrypted.
- Column encryption: requires buying or connecting Voltage SecureData or writing your own UDF, then changing queries and access policies. On this host it fails with `ERROR 2929` / `ERROR 2858`; it is not a parameter flip.

### Compliance mapping (the three questions usually asked)

- **PCI DSS**: stored PAN must be unreadable (encryption, hashing, truncation, or tokenization). If disk encryption is missing, at minimum add column-level tokenization or encryption and restrict who can decrypt. This article does not replace a formal compliance assessment; follow the current standard and your assessor.
- **HIPAA Security Rule**: `45 CFR 164.312(a)(2)(iv)` lists encryption and decryption as an addressable access-control implementation; if not used, document the equivalent controls and risk analysis.
- **GDPR Art. 32(1)(a)**: explicitly names “encryption of personal data” as an appropriate technical measure. Whether you can claim data is encrypted depends on the actual data and whether keys are separated from it.

---

## 10. References

- Vertica 25.4 documentation: Security parameters (`EncryptSpreadComm`, `ServerTLSConfig`, `MinTLSVersion`)  
  https://docs.vertica.com/25.4.x/en/sql-reference/config-parameters/security-parameters/
- Vertica 25.4 documentation: S3 object store (SSE-S3, SSE-KMS, SSE-C)  
  https://docs.vertica.com/25.4.x/en/sql-reference/file-systems-and-object-stores/s3-object-store/
- Vertica 25.4 documentation: Additional considerations for cloud storage (vbr S3 backup encryption)  
  https://docs.vertica.com/25.4.x/en/admin/backup-and-restore/setting-up-backup-locations/additional-considerations-cloud-storage/
- Vertica 25.4 documentation: How OpenText Analytics Database and SecureData work together (column-level encryption)  
  https://docs.vertica.com/25.4.x/en/voltage-securedata-integration/how-and-securedata-work-together/
- Vertica 25.4 documentation: CRYPTOGRAPHIC_KEYS  
  https://docs.vertica.com/25.4.x/en/sql-reference/system-tables/v-catalog-schema/cryptographic-keys/
- Vertica 25.4 documentation: CREATE KEY  
  https://docs.vertica.com/25.4.x/en/sql-reference/statements/create-statements/create-key/
- Vertica 25.4 documentation: SECURITY_CONFIG_CHECK  
  https://docs.vertica.com/25.4.x/en/sql-reference/functions/management-functions/db-functions/security-config-check/
- Vertica 25.4 documentation: TLS protocol overview  
  https://docs.vertica.com/25.4.x/en/security-and-authentication/tls-protocol
- Vertica Forum: is data encrypted at rest by default (community discussion, not official documentation)  
  https://forum.vertica.com/discussion/242564/vertica-by-itself-no-voltage-integration-does-it-have-data-encrypted-at-rest-by-default
