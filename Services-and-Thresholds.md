Which services agent_db creates, with which [statement package](Statement-Packages) and where you set the
thresholds. The lists show the shipped default configuration (`agent_db_default.yml`) of agent_db 1.2.0.

## How thresholds work
Most services are created by the standard Checkmk database checks (the same ones the Checkmk agent
plugins use). Their thresholds are set in the usual Checkmk rules under
`Setup > Services > Service monitoring rules`; search for the rule name in the tables below. To find the rule
of a single service, open the service and use `Parameters for this service`.

agent_db adds four own rules:

| Rule | Services | Default |
| ------ | ------ | ------ |
| **Database connection time** | `<prefix> DB Connect <database>` | WARN 1.5 s / CRIT 3 s; CRIT if the login fails |
| **Database query statistics** | `Agent DB Stats <database>` | Query runtime WARN 10 s / CRIT 30 s (per statement); CRIT if a statement fails |
| **Custom SQL: Number** | custom SQL services with `type: number` | no levels; upper and lower levels possible |
| **Custom SQL: String** | custom SQL services with `type: string` | OK; CRIT if *String to expect (RegEx)* doesn't match |

The item of the first two rules is the database name (connection string), e.g. `master` or `FREEPDB1`.

## Services of every database
| Service | Meaning |
| ------ | ------ |
| `<prefix> DB Connect <database>` | Login and connection time. `<prefix>`: `ORA`, `MSSQL`, `PostgreSQL`, `MySQL` |
| `Agent DB Stats <database>` | Runtime of each statement; lists failed statements with the database error |

These two come with every package. Services from the packages follow.

## Oracle
`<SID>` is the instance, `<SID>.<PDB>` a pluggable database. Which services appear depends on the user
(common user in the CDB or local user in a PDB, see [Oracle](Oracle#for-your-dba)) and on the database
features in use.

| Service | Statement | Packages | Rule |
| ------ | ------ | ------ | ------ |
| `ORA <SID>[.<PDB>].<TS> Tablespace` | oracle_tablespaces | basic, standard, oracle_rac_db | Oracle tablespaces |
| `ASM Diskgroup <name>` | oracle_asm_diskgroup | basic | ASM disk group (used space and growth) |
| `ORA <SID>[.<PDB>] Instance`, `... Uptime` | oracle_instance | standard, oracle_rac_inst | Oracle instance; Uptime since last reboot of devices with modules |
| `ORA <SID>[.<PDB>] Sessions` | oracle_sessions | standard, oracle_rac_inst | Oracle sessions |
| `ORA <SID> Processes` | oracle_processes | standard, oracle_rac_inst | Oracle processes |
| `ORA <SID>[.<PDB>] Locks` | oracle_locks | standard, oracle_rac_inst | Oracle Locks |
| `ORA <SID>[.<PDB>] Long Active Sessions` | oracle_longactivesessions | standard | Oracle long active sessions |
| `ORA <SID>[.<PDB>] Undo Retention` | oracle_undostat | standard, oracle_rac_inst | Oracle undo retention |
| `ORA <SID> Logswitches` | oracle_logswitches | standard, oracle_rac_inst | Oracle Logswitches |
| `ORA <SID> Recovery Status` | oracle_recovery_status | standard, oracle_rac_inst | Oracle recovery status |
| `ORA <SID> Recovery Area` | oracle_recovery_area | standard, oracle_rac_inst | Oracle recovery area |
| `ORA <SID> RMAN Backup` | oracle_rman | standard, oracle_rac_inst | Oracle RMAN backups |
| `ORA <SID> Dataguard-Stats` | oracle_dataguard_stats | standard | Oracle Data Guard stats |
| `ORA <SID>[.<PDB>] Performance` | oracle_performance | performance, oracle_rac_inst | Oracle performance |
| `ORA <database> Oracle Version` | oracle_version (always) | - | - |

RMAN, recovery area, Data Guard and ASM services only appear if the database uses these features.

## MSSQL
| Service | Statement | Packages | Rule |
| ------ | ------ | ------ | ------ |
| `MSSQL DB <db> Database` | mssql_databases | basic, standard | MSSQL databases properties |
| `MSSQL DB <db> Sizes` | mssql_tablespaces | basic, standard | MSSQL size of tablespace |
| `MSSQL Version` | mssql_version | standard | MSSQL Version |
| `MSSQL Connections DB <db>` | mssql_connections | standard | MSSQL connections |
| `MSSQL DB Blocked Sessions` | mssql_blocked_sessions | standard | MSSQL blocked sessions |
| `MSSQL Datafile DB.<db>.<file>` | mssql_datafiles | standard | MSSQL datafile sizes |
| `MSSQL Transactionlog DB.<db>.<file>` | mssql_transactionlogs | standard | MSSQL transaction log sizes |
| `MSSQL <db> Backup` | mssql_backup | standard | MSSQL backup summary |
| `MSSQL job <name>` | mssql_jobs (runs on `msdb`) | standard | MSSQL jobs |
| `MSSQL Availability Group <name>` | mssql_availability_groups | standard | - |
| `MSSQL Mirroring Status: <db>` | mssql_mirroring | standard | MSSQL mirroring state |
| `MSSQL SQLServer <db> File Sizes` | mssql_counters | standard, performance | MSSQL log and datafile sizes |
| `MSSQL SQLServer <db> Transactions` | mssql_counters | standard, performance | MSSQL transactions |
| `MSSQL SQLServer:Locks <type> Locks` | mssql_counters | standard, performance | MSSQL locks |
| `MSSQL SQLServer Locks per Batch`, `... SQL_Statistics ...` | mssql_counters | standard, performance | MSSQL statistics |
| `MSSQL SQLServer:Buffer_Manager page_life_expectancy` | mssql_counters | standard, performance | MSSQL page life expectancy |
| `MSSQL SQLServer:Buffer_Manager None Page Activity` | mssql_counters | standard, performance | MSSQL page activity |
| `MSSQL SQLServer:... cache_hit_ratio` | mssql_counters | standard, performance | - |
| `MSSQL Max Server Memory` | mssql_maxservermem | performance | MSSQL Max Server Memory |

- Datafile and transaction log services cover the databases agent_db connects to: only `master` by default,
  all with *Monitor all DBs*.
- **SQL Agent jobs** are read from `msdb` and only if agent_db connects to `msdb`: add `msdb` to the
  *Connection String* (e.g. `master` and `msdb`) or use *Monitor all DBs*.
- Backups, jobs, availability groups and mirroring only appear if they exist.

## PostgreSQL
`MAIN` is the instance name, `<db>` the database.

| Service | Statement | Packages | Rule |
| ------ | ------ | ------ | ------ |
| `PostgreSQL DB MAIN/<db> Size` | postgres_stat_database | basic | PostgreSQL database statistics |
| `PostgreSQL DB MAIN/<db> Statistics` | postgres_stat_database | basic | PostgreSQL database statistics |
| `PostgreSQL Locks MAIN/<db>` | postgres_locks | basic, standard | PostgreSQL Locks |
| `PostgreSQL Query Duration MAIN/<db>` | postgres_query_duration | basic | - |
| `PostgreSQL Daemon Sessions MAIN` | postgres_sessions | basic | PostgreSQL Sessions |
| `PostgreSQL Connections MAIN/<db>` | postgres_connections | basic | PostgreSQL database connections |
| `PostgreSQL Version MAIN` | postgres_version | basic | - |
| `PostgreSQL Bloat MAIN/<db>` | postgres_bloat | basic | PostgreSQL database bloat |
| `PostgreSQL VACUUM MAIN/<db>`, `PostgreSQL ANALYZE MAIN/<db>` | postgres_stats | basic | PostgreSQL VACUUM and ANALYZE |
| `PostgreSQL Cache Hitratio MAIN/<db>` | postgres_cache_hitratio | basic | PostgreSQL Cache Hitratio |
| `PostgreSQL Transaction Wraparound MAIN/<db>` | postgres_txn_wraparound | basic | PostgreSQL Transaction Wraparound |

Size, statistics, cache hit ratio and wraparound cover all databases of the cluster. Locks, query duration,
connections, bloat and vacuum/analyze only cover the databases agent_db connects to (*Connection String* or
*Monitor all DBs*).

> 💡 New tables that were never vacuumed or analyzed make `PostgreSQL VACUUM`/`ANALYZE` WARN until
> autovacuum has run. Adjust in the rule *PostgreSQL VACUUM and ANALYZE* if needed.

## MySQL / MariaDB
`mysql` is the connection string, used as instance name.

| Service | Statement | Packages | Rule |
| ------ | ------ | ------ | ------ |
| `MySQL DB Size mysql:<db>` | mysql_capacity | basic, standard | MySQL database sizes |
| `MySQL Version mysql` | mysql_global | basic, standard | - |
| `MySQL Sessions mysql` | mysql_global | basic, standard | MySQL sessions & connections |
| `MySQL Connections mysql` | mysql_global | basic, standard | MySQL connections |
| `MySQL InnoDB IO mysql` | mysql_global | basic, standard | MySQL InnoDB throughput |
| `MySQL DB Slave mysql` | mysql_slaves | basic, standard | MySQL replica/slave |

The replica service only appears on a replica.

## Example statements in the default configuration
The default configuration contains a few [custom SQL](Custom-SQL) examples. Some are in the package `basic`
and appear as services:

| Service | Statement | Package | Note |
| ------ | ------ | ------ | ------ |
| `MySQL Custom Count Databases` | mysql_count_databases | basic | number of databases |
| `MySQL Custom Table Comments` | mysql_table_comments | basic | table comments, always OK |
| `PostgreSQL Custom Count Tables` | postgres_cus_count_tables | basic | number of tables |
| `PostgreSQL Custom City population` | postgres_select_cities | basic | ⚠️ needs a table `city`, otherwise `Agent DB Stats` is CRIT |
| `PostgreSQL Custom City <name>` | postgres_select_cities_multiline | custom_multiline | [Multiline-Custom-SQL](Multiline-Custom-SQL) example |
| `MSSQL Custom Count Employees` | mssql_count_company_employees | stark_industries | example only, never active |

To remove them, see [Configuration-File](Configuration-File#remove-the-example-statements).
