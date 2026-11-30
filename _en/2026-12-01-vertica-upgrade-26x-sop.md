---
layout: post_en
title: "Vertica 25.4 to 26.x Upgrade SOP: Pre-checks, Order of Operations, and Rollback Criteria"
date: 2026-12-01 05:00:00 +0800
categories: vertica operations
tags: [vertica, upgrade, 26.x, operations, rollback, catalog, sop]
description: "An upgrade is not one install_vertica command; it is four gates: path confirmation, pre-checks, the offline execution window, and post-upgrade verification. This article turns 25.4 to 26.x into a checklist, with every SQL check actually run on v25.4.0-0 and its real output shown. The upgrade itself needs a maintenance window, so it was not executed here."
image: /assets/images/og/vertica-upgrade-26x-sop-en.png
faq:
  - q: "Can Vertica 25.4 be upgraded directly to 26.2?"
    a: "Yes. The documentation states that since 12.0.x you can upgrade from your current version directly to the latest, skipping interim versions. The entire database must be stopped first, so there is no rolling upgrade."
  - q: "How long should the upgrade window be?"
    a: "The documented rate is one to two hours per 20 GB of catalog memory. The metadata pool here measured 137,165 KB (0.131 GB), which extrapolates to 0.4–0.8 minutes of catalog conversion. The window is dominated by backup, package installation, and verification, not by the catalog step."
  - q: "Which number matters most before upgrading?"
    a: "Catalog memory and free disk. The metadata pool is 137,165 KB, about 3x that in RAM (roughly 402 MB) per the documentation, and the filesystem holding /opt/data had 206,391 MB free (22%)."
  - q: "Can I downgrade to 25.4 if the upgrade fails?"
    a: "Vertica does not support downgrades. Rollback means reinstalling the old RPM and restoring the pre-upgrade backup, so both must be ready before you stop the database."
  - q: "What is different about upgrading an EON database?"
    a: "Data lives in communal storage and the upgrade does not touch those data files, but the backup is not catalog-only: a full vbr backup still copies ROS objects. Only an in-db restore point is catalog-level. This eondb has 3 nodes, K-Safe=0, 4 shards, and no restore point at all, so one should be created before upgrading."
---

<!--more-->

## 1. The short version

Most failed upgrades do not fail because the package will not install. They fail because nobody agreed on what to verify and when to stop. Split 25.4 to 26.x into four gates, each with a decision rule:

1. **Path gate**: confirm the source version is supported and pick the right target (26.1, 26.2, or the LTS line).
2. **Pre-check gate**: catalog memory, disk, ROS containers, delete vectors, failed loads, UDx compatibility.
3. **Execution gate**: stop the database, remove add-on packages, replace the RPM, run `update_vertica`, start.
4. **Rollback gate**: decide which symptoms mean "stop repairing, reinstall the old version, restore".

Every SQL statement below was executed on `v25.4.0-0`. **The upgrade itself was not executed**; that section follows the official 26.1 documentation step by step and is labelled accordingly.

## 2. Environment

| Item | Value |
|---|---|
| Database | local `testdb`, Vertica Analytic Database **v25.4.0-0** |
| Build | `v25.4.0-0-ff72226db9584d058d44cac4c161a7ec5a0505b7` |
| Nodes | 1 (`v_testdb_node0001`), K-Safe=0 |
| Scale | 479 user tables, 486 projection rows, 1,459 ROS containers, 1.507 billion rows |
| License | Community Edition, 1TB, node_restriction=3, size limit enforced |
| OS | Ubuntu 26.04.1 LTS, kernel 7.0.0-42-generic |
| Reference cluster | EON `eondb`: 3 nodes, K-Safe=0, 4 shards, 11.16 GiB of data |

The license audit measured a database size of **279,826,508,376 bytes (279.8 GB, 25.45% of the 1TB limit)** in the 2026-12-01 00:04 `Total` row.

![The four upgrade gates: path, pre-checks, offline execution, verification, with rollback if any check fails]({{ '/assets/images/upgrade-gates.svg' | relative_url }}){: loading="lazy" }

## 3. Path gate: where 25.4 can go

### Direct upgrade is allowed, but "direct" has a price

The official *Upgrading Vertica* page is explicit: **since 12.0.x you can upgrade from your current version directly to the latest version, skipping interim versions**. So 25.4 to 26.2 does not have to pass through 26.1.

"Skip interim versions" is not the same as "skip testing". The documented procedure stops the whole database:

```text
1. Full backup
2. Stop the database with admintools
3. Uninstall add-on packages such as vertica-R-lang
4. rpm -Uvh / dpkg -i the new server package on one node
5. update_vertica --rpm/--deb with the original install_opts
6. Start the database; startup converts the catalog
7. Manually start any node that did not come up
8. Take another backup
```

The database is offline, so more K-Safety does not turn this into a rolling upgrade. K-Safety matters *before* the window: if you lose a node a week earlier, you can still wait for the window. During the upgrade, every node goes down together.

### Choosing the target (checked 2026-12-01)

| Version | Released | Maintained until | Nature |
|---|---|---|---|
| 25.4 | 2025-10-17 | 2028-10-31 | Current version |
| 26.1 | 2026-01-29 | 2029-02-28 | Engine release |
| 26.2 | 2026-04-28 | 2029-04-30 | Engine release, latest |
| 26.3 | 2026-09-09 | 2027-09-09 | **MCP Server and Management Console only, no engine update** |

The official lifecycle page (updated 2026-10-16) describes the cadence: `.2` is an Innovation release with the engine and two years of support, `.4` is LTS with five years, and odd releases such as `.3` update only auxiliary components. As of the check date the table listed nothing newer than 26.3, so **26.4 LTS has no published date**; do not put "wait for 26.4" into a project plan.

Two other documented changes affect the decision:

- **The first item in the 26.1 removed list is Community Edition trial RPMs, images, and containers.** Teams that spun up environments from trial images need to confirm the new download path; do not assume the old image tag keeps getting updates.
- 26.1 documentation uses the OpenText Analytics Database name. SQL and the `version()` output format are unchanged, so scripts do not need renaming.

### When not to upgrade yet

- **The source version is out of support**: 23.4 maintenance ended 2026-10-31. The official guidance for unsupported versions is to contact support, not to force the upgrade; crossing an EOL version leaves you without a vendor backstop.
- **The OS is not on the target support matrix**: this host is Ubuntu 26.04.1 and the 26.x matrix has to be checked separately. An unsupported OS stops the installer at the platform check; no SQL change fixes that.
- **A UDx has `is_valid=false`**: fix it first. This cluster has one, and carrying it into the window means debugging a compile problem while the business is down.
- **Free space in the catalog directory is too low**: the documentation says to compare current catalog usage with free space in the same directory; if free space is down to the same order of magnitude as the catalog, clean up first.

An upgrade buys support and features. It does not fix slow queries; leave performance to statistics and projections.

## 4. Pre-check gate: 11 check groups, all executed

Each block below is a statement actually run on `testdb`, with real output trimmed to the necessary columns.

### 4.1 Version and build consistency

```sql
=> select version();
               version
-------------------------------------
 Vertica Analytic Database v25.4.0-0

=> select node_name, node_state, is_primary, build_info
   from v_catalog.nodes order by node_name;
     node_name     | node_state | is_primary |                     build_info
-------------------+------------+------------+----------------------------------------------------
 v_testdb_node0001 | UP         | t          | v25.4.0-0-ff72226db9584d058d44cac4c161a7ec5a0505b7
```

`v_catalog.nodes` has no `vertica_version` column (querying it returns `ERROR 2624`); use `build_info` or `version()`. On a multi-node cluster the check is whether `build_info` has exactly one distinct value. A mix means a previous upgrade was interrupted: repair that before planning the next one.

### 4.2 K-Safety and epochs

```sql
=> select designed_fault_tolerance, current_fault_tolerance,
          node_count, node_down_count, current_epoch, last_good_epoch
   from v_monitor.system;
 designed_fault_tolerance | current_fault_tolerance | node_count | node_down_count | current_epoch | last_good_epoch
--------------------------+-------------------------+------------+-----------------+---------------+-----------------
                        0 |                       0 |          1 |               0 |       2348510 |         2348509
```

A single-node Community Edition database can only be 0-safe. Before a production upgrade, `node_down_count` must be 0 and `current_fault_tolerance` must equal the designed value. `current_epoch` being one ahead of `last_good_epoch` is normal: the current epoch has not yet been marked good.

### 4.3 License and capacity

```sql
=> select licensetype, size, node_restriction, is_size_limit_enforced, end_date
   from v_catalog.licenses;
    licensetype    | size | node_restriction | is_size_limit_enforced | end_date
-------------------+------+------------------+------------------------+-----------
 Community Edition | 1TB  |                3 | t                      | Perpetual

=> select database_size_bytes, license_size_bytes, usage_percent, audit_end_timestamp
   from v_catalog.license_audits where audited_data='Total'
   order by audit_end_timestamp desc limit 1;
 database_size_bytes | license_size_bytes |  usage_percent   |      audit_end_timestamp
---------------------+--------------------+------------------+-------------------------------
        279826508376 |     1099511627776 | 0.25450072678359 | 2026-12-01 00:04:40.527443+08
```

The upgrade does not change the license, but it changes when you hit the ceiling. CE is 1TB with `node_restriction=3`, and the local EON cluster has exactly three nodes; adding a fourth would violate the license, which is not a post-upgrade detail.

### 4.4 Catalog memory: the number that sizes the window

```sql
=> select node_name, pool_name, memory_size_kb
   from resource_pool_status where pool_name='metadata';
     node_name     | pool_name | memory_size_kb
-------------------+-----------+----------------
 v_testdb_node0001 | metadata  |         137165
```

137,165 KB is **134.0 MB, or 0.131 GB**. Both documented formulas use this number:

- RAM requirement is roughly 3x catalog memory, so **about 402 MB**. `free -g` shows 21 GB available here, so this gate is easy.
- Duration is one to two hours per 20 GB, which extrapolates to **0.4–0.8 minutes**. That is arithmetic, not a measurement; the real window is driven by backup, package installation, and verification.

On the EON cluster the three nodes report 127,794, 126,696, and 122,280 KB (122.6 MB average). Same query, but every node has to be checked.

### 4.5 Disk: do not use `disk_storage` to size the catalog

```sql
=> select node_name, storage_usage, storage_path,
          disk_space_used_mb, disk_space_free_mb, disk_space_free_percent
   from v_monitor.disk_storage order by storage_usage;
     node_name     | storage_usage |                    storage_path                    | used_mb | free_mb | free_pct
-------------------+---------------+----------------------------------------------------+---------+---------+----------
 v_testdb_node0001 | CATALOG       | /opt/data/testdb/v_testdb_node0001_catalog/Catalog |  693848 |  206391 | 22%
 v_testdb_node0001 | DATA,TEMP     | /opt/data/testdb/v_testdb_node0001_data            |  693848 |  206391 | 22%
```

The two rows report **identical** used and free values because this view reports the filesystem, not the catalog directory. To measure the catalog itself, use the documented `du` and `df` pair:

```bash
$ du -s -BG v_testdb_node0001_catalog
$ df -BG v_testdb_node0001_catalog
```

Run as a normal user here, `du` returned:

```text
du: cannot read directory '/opt/data/testdb/v_testdb_node0001_catalog': Permission denied
```

It needs dbadmin or root. `df -h /opt/data` reports 880G total, 633G used, **202G available (76%)**, which matches the SQL view's 206,391 MB / 22%.

### 4.6 Configuration snapshot: `configuration_parameters` is not complete

```sql
=> select parameter_name, current_value, default_value
   from configuration_parameters
   where parameter_name in ('ProfileExecution','MaxClientSessions','EnableDepot',
                            'MoveOutInterval','UseDepotForReads') order by 1;
   parameter_name   | current_value | default_value
--------------------+---------------+---------------
 MaxClientSessions  | 50            | 50
 UseDepotForReads   | 1             | 1

=> select get_config_parameter('MoveOutInterval') as moveout;
 moveout
---------
     300
```

`MoveOutInterval` is absent from the view but returns 300 through the function. `ProfileExecution` and `EnableDepot` return `ERROR 5202: Unknown configuration parameter` through the function as well. Snapshot parameters from both sources before upgrading, or you will conclude a parameter vanished and fail to restore it afterwards.

### 4.7 ROS pushback

```sql
=> select node_name, projection_schema, projection_name, ros_count, used_bytes
   from v_monitor.projection_storage order by ros_count desc limit 5;
     node_name     | projection_schema |       projection_name        | ros_count | used_bytes
-------------------+-------------------+------------------------------+-----------+------------
 v_testdb_node0001 | ADA               | LOWIDOC_V6_super             |       267 |  137250436
 v_testdb_node0001 | lowi              | lowidoc_super                |       123 | 7224309568
 v_testdb_node0001 | lowi_rap          | judicial_super               |        57 | 44225562112
 v_testdb_node0001 | lowi              | lowi_simulation_action_super |        38 |      41933
 v_testdb_node0001 | lowi              | lowi_simulation_agent_super  |        31 |      35239

=> select max(ros_count) as max_ros,
          sum(case when ros_count >= 100 then 1 else 0 end) as ge100,
          count(*) as projection_rows
   from v_monitor.projection_storage;
 max_ros | ge100 | projection_rows
---------+-------+-----------------
     267 |     2 |             486
```

`v_catalog.projections` has no `ros_count` column (`ERROR 2624`); use `v_monitor.projection_storage`. Two projections hold more than 100 ROS containers, with a maximum of 267. That does not block an upgrade, but it means mergeout is behind; the post-upgrade restart will catch up and queries will be slower for a few hours, so budget for that.

### 4.8 Delete vectors and failed loads

```sql
=> select count(*) as dv_containers, sum(deleted_row_count) as deleted_rows,
          sum(used_bytes) as dv_bytes
   from v_monitor.delete_vectors;
 dv_containers | deleted_rows | dv_bytes
---------------+--------------+----------
           154 |       291677 |   682899

=> select schema_name, table_name, load_start, accepted_row_count, rejected_row_count
   from v_monitor.load_streams where rejected_row_count > 0
   order by load_start desc limit 5;
 schema_name | table_name | load_start | accepted_row_count | rejected_row_count
-------------+------------+------------+--------------------+--------------------
(0 rows)
```

291,677 deleted rows in 154 containers totalling 667 KB is small; you can `PURGE` before the upgrade or carry it. `load_streams` is empty, so there are no rejected loads to investigate. The empty result is the finding, but keep the query in the SOP: it also proves nobody was loading data right before the shutdown.

### 4.9 UDx compatibility: the easiest gate to miss

```sql
=> select count(*) as libraries, sum(case when is_valid then 0 else 1 end) as invalid
   from v_monitor.user_libraries;
 libraries | invalid
-----------+---------
        32 |       1

=> select lib_sdk_version, count(*) as n
   from v_monitor.user_libraries group by 1 order by 2 desc;
 lib_sdk_version | n
-----------------+----
 25.2.0          | 17
                 | 14
 10.0.1          |  1
```

Of 32 libraries, **one has `is_valid=false`** (`VerticaExt`). That will not fix itself, and an upgrade only makes it harder to diagnose. The 17 tagged `25.2.0` are vendor-supplied. The 14 with a blank SDK field are custom or Python libraries (`VectorOpsLib`, `VerticaExtPy_*` and similar) and must be reloaded and tested in a staging environment. The Java `vsecure` is a 10.0.1 jar and needs its JVM and SDK compatibility confirmed after the upgrade.

The official *Before you upgrade* page requires an inventory of third-party C++ and Java UDx libraries because compiled libraries may need rebuilding against the new SDK. This query is that inventory:

```sql
=> select lib_name, lib_sdk_version, lib_build_tag, is_valid
   from v_monitor.user_libraries order by is_valid, lib_name;
```

### 4.10 Aggregate projections: does the 26.1 required task apply?

26.1's *After you upgrade* has a **required** item: projections with pre-aggregated data (LAPs, TopK) that were partitioned with a GROUP BY clause in an earlier release must be rebuilt. Find out whether you have any:

```sql
=> select count(*) as agg_projections,
          sum(case when partition_range_min is not null
                    or partition_range_max is not null then 1 else 0 end) as partitioned_agg
   from v_catalog.projections where is_aggregate_projection;
 agg_projections | partitioned_agg
-----------------+----------------
               0 |
```

Zero here, so the task is a no-op. If production returns anything else, schedule the rebuild for the same night, not the next day.

### 4.11 EON extra checks (read-only)

```sql
=> select location_label, node_name, location_usage, location_path, sharing_type, disk_percent
   from v_catalog.storage_locations order by location_usage, node_name;
 location_label  |     node_name     | location_usage |              location_path               | sharing_type | disk_percent
-----------------+-------------------+----------------+------------------------------------------+--------------+--------------
                 |                   | DATA           | s3://verticadb/eondb                     | COMMUNAL     |
                 | v_eondb_node0001  | DATA,TEMP      | /data/eondb/v_eondb_node0001_data        | NONE         |
                 | v_eondb_node0002  | DATA,TEMP      | /data/eondb/v_eondb_node0002_data        | NONE         |
                 | v_eondb_node0003  | DATA,TEMP      | /data/eondb/v_eondb_node0003_data        | NONE         |
 auto-data-depot | v_eondb_node0001  | DEPOT          | /data/depot/eondb/v_eondb_node0001_depot | NONE         | 60%
 auto-data-depot | v_eondb_node0002  | DEPOT          | /data/depot/eondb/v_eondb_node0002_depot | NONE         | 60%
 auto-data-depot | v_eondb_node0003  | DEPOT          | /data/depot/eondb/v_eondb_node0003_depot | NONE         | 60%
```

Four more queries:

| Query | Result |
|---|---|
| `select node_name, node_state from v_catalog.nodes` | `v_eondb_node0001/0002/0003` all `UP` |
| `select count(*) from v_catalog.shards` | 4 |
| `select count(*) from v_monitor.database_snapshots` | 0 |
| `select count(*) from v_monitor.archives` | 0 |
| `select count(*) from v_monitor.archive_restore_points` | 0 |

**No restore point exists.** The action is obvious: create one before upgrading. These statements change state, so they were not run here:

```sql
CREATE ARCHIVE upgrade_2026q4;
SAVE RESTORE POINT TO ARCHIVE upgrade_2026q4;
```

## 5. Execution gate: the documented order, plus two things I actually hit

The steps below follow the 26.1 *Upgrade Vertica* page exactly and were **not executed** here (they need a maintenance window and root).

```bash
# 1. Full backup (Enterprise: vbr; EON: a full vbr backup still copies ROS
#    objects, only an in-db restore point is catalog-only)
# 2. Stop the database
admintools -t stop_db -d testdb

# 3. Remove add-on packages, otherwise the server package will not install
rpm -e vertica-R-lang

# 4. Replace the package on a single node
rpm -Uvh /home/dbadmin/vertica-26.2.x.RHEL8.x86_64.rpm
# or dpkg -i vertica_26.2.x_amd64.deb

# 5. Run on the same node; the package is pushed to the whole cluster
/opt/vertica/sbin/update_vertica --rpm /home/dbadmin/vertica-26.2.x.RHEL8.x86_64.rpm --dba-user dbadmin

# 6. Start; catalog conversion happens here
admintools -t start_db -d testdb
```

Two hard requirements from the documentation:

1. **Reuse the options from the last install.** They are on the `install_opts` line of `/opt/vertica/config/admintools.conf`. Omitting any of them restores defaults and reconfigures the cluster.
2. **Do not pass `--hosts`.** The upgrade script discovers cluster membership.

### Pitfall one: a normal account cannot even run `--help`

Running `/opt/vertica/sbin/install_vertica --help` as a normal user here fails before printing usage:

```text
PermissionError: [Errno 13] Permission denied: '/opt/vertica/config/cryptfile_pass_valt.dat'
```

Running it as `dbadmin` via sudo returns:

```text
Vertica installation and update operations must be run as root.
Hint: Try again with su or sudo
```

So the upgrade account is **root**, not dbadmin. dbadmin owns the files and runs the database, but the installer requires root. Rehearse sudo access and check for `S0311` (root missing from sudoers) beforehand.

### Pitfall two: treating "direct upgrade" as "skip the rehearsal"

The documentation recommends sandboxing a secondary subcluster for Eon: move it into a sandbox, upgrade inside the sandbox, downgrade it if needed, remove the sandbox, then upgrade the main cluster. Enterprise has no sandbox, so the equivalent is restoring the backup to a similarly sized host and doing the upgrade plus smoke tests there.

### Backup size and window: do not mix the two scales

The license audit measured **279.8 GB** for testdb. That is the logical size including all data; Enterprise full-backup space and time should be estimated from that, not from the 0.131 GB catalog. EON's `eondb` holds 11.16 GiB of data, but a full vbr backup still copies ROS objects (it is not catalog-only; see the measured EON backup article in this series); only an in-db restore point is catalog-level. Keeping those numbers apart prevents both "the EON backup takes minutes" and "the upgrade takes under a minute" mistakes.

Local `vbr` is a symlink to `vbr.py`, and `vbr --version` returns `option --version not recognized`; determine the version from the package or `--help`, not from the filename.

## 6. Post-upgrade verification

Based on *After you upgrade* and the system tables available here:

| # | Check | Statement or action | Pass condition |
|---|---|---|---|
| 1 | Version consistency | `select version(); select build_info from v_catalog.nodes group by 1;` | One build, equal to the target |
| 2 | Node state | `select node_name, node_state from v_catalog.nodes;` | All UP |
| 3 | K-Safety restored | `select current_fault_tolerance, node_down_count from v_monitor.system;` | Designed value, down=0 |
| 4 | Catalog memory | `select memory_size_kb from resource_pool_status where pool_name='metadata';` | Not larger than before; restart the node if it is |
| 5 | License | latest `Total` row in `v_catalog.license_audits` | Under 1TB |
| 6 | Projections | `select count(*) from v_catalog.projections where is_up_to_date = false;` | 0, or a known rebuild in progress |
| 7 | Smoke tests | Run `EXPLAIN` plus the query for 3–5 representative statements | No unexpected plan-shape change |
| 8 | Libraries | `select * from v_monitor.user_libraries where is_valid = false;` | No new invalid libraries |
| 9 | Aggregate projections | Rebuild partitioned pre-aggregate projections if any exist | Rebuild complete |
| 10 | Add-on packages | `admintools --force-reinstall` only if the upgrade reported package failures | All packages present |

One more that gets forgotten: **the streaming scheduler is upgraded separately**. The 26.1 documentation puts *Upgrading the streaming data scheduler utility* under post-upgrade tasks; vkafka's scheduler does not follow the server RPM.

## 7. Rollback gate: when to stop repairing

Vertica **does not support downgrades**. The documentation says that if an upgrade fails you reinstall the previous version and restore from backup. "Rollback" therefore means "reinstall plus restore", which costs far more than the upgrade itself. That is why the backup must be complete and verified readable before the shutdown.

### Roll back when you see these

- Startup exceeds twice the estimated window with no sign of completing catalog conversion and `vsql` cannot connect at all.
- `v_catalog.nodes` shows two different `build_info` values and rerunning `update_vertica` does not converge.
- Core business queries regress badly (a projection scan becomes a full table scan) and `EXPLAIN` shows a version behaviour change rather than a statistics problem.
- The license audit exceeds the limit and the database becomes read-only or rejects writes.

### Before you roll back

1. Confirm the pre-upgrade full backup exists and is readable (`vbr --task listbackup`).
2. The old RPM/DEB is on the host and readable by dbadmin.
3. Grants have been exported (official *Backing up and restoring grants*).
4. The decision maker and decision time are written into the change ticket. Do not improvise this under pressure.

## 8. Common mistakes and anti-patterns

1. **Sizing the catalog with `disk_storage`.** Both rows returned identical used/free values (693,848 / 206,391 MB), so any catalog estimate from that view is wrong.
2. **Running the installer as a normal user.** Even `install_vertica --help` dies with `PermissionError` first.
3. **Skipping the UDx inventory.** Of 32 libraries, one is invalid and 14 have a blank SDK field. Discovering that inside the window means debugging a build while the business is down.
4. **Believing K-Safe=1 makes the upgrade rolling.** The documentation stops the entire database; replacing RPMs is not a rolling operation.
5. **Forgetting the R language pack.** The documentation says the server package installation fails if add-on packages are still installed.
6. **Omitting `install_opts`.** `update_vertica` restores defaults and reconfigures the cluster, which is usually worse than a failed upgrade.

## 9. Risks and recommendations

### Do now (read-only, low risk)

- Save the 11 check groups as `precheck.sql` and run them weekly to build a baseline.
- Watch three numbers: metadata pool memory, maximum `projection_storage.ros_count`, and `user_libraries.is_valid`.
- Check free space with `df -BG` on the filesystems holding catalog and data; this host has 202G free (76% used).
- Check the target version's support matrix against the OS. This host runs Ubuntu 26.04.1; do not assume "25.4 works, so 26.x works".

### Needs a change window and approval

- Create an EON restore point (`CREATE ARCHIVE` plus `SAVE RESTORE POINT`).
- Rehearse the full upgrade on a sandbox subcluster or a restored host.
- Production window: stop, replace packages, start, verify, back up again. With a 0.131 GB catalog, conversion is 0.4–0.8 minutes by the documented rate; the rest is backup and verification.
- After the upgrade, align SELinux/firewall settings, Management Console, the vkafka scheduler, and JDBC/ODBC drivers with the new version.

## References

- Upgrade Vertica (26.1): https://docs.vertica.com/26.1.x/en/setup/upgrading/upgrade/
- Before you upgrade (26.1): https://docs.vertica.com/26.1.x/en/setup/upgrading/before-you-upgrade/
- After you upgrade (26.1): https://docs.vertica.com/26.1.x/en/setup/upgrading/after-you-upgrade/
- Checking catalog storage space (26.1): https://docs.vertica.com/26.1.x/en/setup/upgrading/before-you-upgrade/checking-catalog-storage-space/
- Upgrading Vertica overview (26.2): https://docs.vertica.com/26.2.x/en/setup/upgrading/
- Vertica Product Lifecycle: https://docs.rocketsoftware.com/bundle/vertica_plc/page/product-lifecycle.html
- Deprecated and removed functionality (26.1): https://docs.vertica.com/26.1.x/en/new-features/deprecated-and-removed-functionality/
