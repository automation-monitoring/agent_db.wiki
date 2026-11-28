How to update: [Installation](Installation#update). Read the upgrade notes of every version between your
version and the new one.

## Upgrade notes

| Version | What to do |
| ------ | ------ |
| 1.2.1 | The custom SQL examples (`PostgreSQL Custom City population`, `PostgreSQL Custom Count Tables`, `MySQL Custom Count Databases`, `MySQL Custom Table Comments`) are no longer in `basic` but in the new package `examples`: their services vanish, remove them with a service discovery, or add `examples` under *Custom Statement Packages* to keep them. Own configuration file: nothing changes |
| 1.2.0 | Nothing. New example `postgres_select_cities_multiline` in the default configuration (package `custom_multiline`, not active). Own configuration: take it over if you want it |
| 1.1.2 | **Custom host attributes:** enable *Add to monitoring configuration* on every attribute used as `<<attribute>>` in a rule, then activate changes, see [Custom-Host-Attributes](Custom-Host-Attributes) |
| 1.1.1 | The default configuration moved to `~/local/lib/python3/cmk_addons/plugins/agent_db/etc/agent_db_default.yml`. Keep own changes in `~/local/etc/agent_db.yml`, see [Configuration-File](Configuration-File) |
| 1.1.0 | The MKP ships a default configuration; `~/etc/agent_db.yml` is no longer required. If you still have it, move it to `~/local/etc/agent_db.yml` (it is preferred over all other files) |
| 1.0.0 | Requires Checkmk 2.4 or newer in practice; stay on 0.10.x with Checkmk 2.3 |

## Versions

| Version | Changes |
| ------- | ------- |
| 1.2.1 | Custom SQL examples (City population, Count Tables, Count Databases, Table Comments) moved from basic to the new package examples, no more CRIT Agent DB Stats on databases without table city; Fix packages list of postgres_txn_wraparound; README links to the wiki Quick-Start |
| 1.2.0 | Multiline custom SQL: one service per result row via item_columns and value_column (column index or name), contributed by maxiking203; Multiline configuration errors are shown in Agent DB Stats; New example postgres_select_cities_multiline (package custom_multiline) |
| 1.1.4 | Description as Markdown table without HTML markup for Checkmk Exchange |
| 1.1.3 | Use current Checkmk label "Add to monitoring configuration" in custom host attribute hints; Shorten description for Checkmk Exchange (max 5000 chars), newest version first |
| 1.1.2 | Fix custom host attribute placeholders on Checkmk 2.4+ (HTTP 401): resolved via host macros; Requires "Add to monitoring configuration" on the custom host attribute |
| 1.1.1 | New location for default config cmk_addons/plugins/agent_db/etc/agent_db_default.yml |
| 1.1.0 | Merge PR #5 from Sebastian Böhm - cstr display adjusted; Fix issues #6 - Ship default configuration via mkp package and adjust config load logic; Fix issues #7 - switch to pymysql module |
| 1.0.0 | Fix log messages in web.log related to agent_db_stats metrics; Add statement for mysql_slaves for MySQL 8 and up |
| 0.10.4 | Use Default Graph for db_connection_time to show warn/crit again; Add manpages for Database Connection Time |
| 0.10.3 | Migrate remaining legacy plugins. This version should be 2.4.0-ready |
| 0.10.2 | Pass passwords securely, fix crash when no logging is set |
| 0.10.1 | Intermediary migration step: Server Side Call and Special Agent rule migrated |
| 0.9.45 | Fix yet another issue breaking Oracle ASM functionality; Fix postgres_sessions issue always showing running sessions equal to total sessions in some setups; Add missing metric query_runtime_mssql_maxservermem |
| 0.9.44 | Fix bug breaking the entire Oracle ASM functionality introduced in 0.9.43 |
| 0.9.43 | Include failing statements in logging; Fix interpretation of similar statement names as versions of one another; No longer explicitly include password store params in command line arguments; Fix broken password store functionality for Oracle ASM |
| 0.9.42 | Fix plugin-breaking bug introduced in 0.9.41; Fix failing discovery on hosts with agent_db_stats but without postgres_version |
| 0.9.41 | Carry forward postgres_version functionality for Checkmk 2.3 |
| 0.9.40 | Fix mssql_maxservermem (check, rule, config example) |
