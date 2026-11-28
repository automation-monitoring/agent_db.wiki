All fields of the rule `Setup > Agents > Other integrations > Database Special Agent`. One rule describes the
connection to one database server or listener; assign it to the host with the rule conditions.

Every text field also accepts a custom host attribute as `<<attribute_name>>`, so one rule can serve many
hosts, see [Custom-Host-Attributes](Custom-Host-Attributes).

## Database Backend
Choose the backend. The fields below depend on it.

| Field | Backends | Description |
| ------ | ------ | ------ |
| TCP Port | all | Port of the listener. Prefilled with the default: Oracle 1521, MSSQL 1433, PostgreSQL 5432, MySQL 3306 |
| Instance | MSSQL | Name of a **named instance**. Leave it empty for the default instance and for availability group listeners, see [MSSQL](MSSQL#named-instances) |
| ASM Credentials | Oracle | User and password for Oracle ASM, see [Oracle](Oracle#asm) |
| Default Statement Packages | all | Which statements run: `Basic`, `Standard`, `Performance`, `Custom Package A/B/C`. Off in a new rule (= no package, only the login is checked); when ticked, `Standard` is preselected. See below |
| Oracle Specific Statement Packages | Oracle | `Oracle Pluggable Database`, `Oracle RAC Instance (Node)`, `Oracle RAC Database (Cluster)`, see [Oracle](Oracle) |
| Custom Statement Packages | all | Free package names from your [agent_db.yml](Configuration-File), e.g. `custom_multiline` |
| Monitor all DBs | MSSQL, PostgreSQL | Monitor every database of the server, see below |

### Which packages?
A package is a group of SQL statements. Which statement belongs to which package is defined in the
[configuration file](Configuration-File); the default assignment is:

| Package | Contents |
| ------ | ------ |
| `Basic` | Availability, sizes, sessions, connections. For PostgreSQL almost everything |
| `Standard` | The usual operational checks (Oracle and MSSQL: most services) |
| `Performance` | Performance counters (Oracle performance, MSSQL counters and memory) |
| `Custom Package A/B/C` | Empty; for your own statements |

**Recommendation:** `Basic` + `Standard`. Add `Performance` if you want the performance counters. The
service list per package is in [Services-and-Thresholds](Services-and-Thresholds), the concept in
[Statement-Packages](Statement-Packages).

### Monitor all DBs
Only MSSQL and PostgreSQL. agent_db first connects to the database from *Connection String* (default
`master` / `postgres`), reads the list of all databases (MSSQL: `sys.databases`, PostgreSQL: all non-template
databases) and then runs the statements for each of them. New databases are picked up automatically; run a
service discovery to get their services.

- **Exclude the following DBs:** database names to skip, e.g. `tempdb`, `model`.
- Each database gets its own `DB Connect` and `Agent DB Stats` service.
- The monitoring user needs access to all databases (the DBA scripts on the backend pages grant it).

## Connection String
The database(s) to connect to. Add one entry per database; agent_db runs the statements for each entry.

| Backend | Meaning | Default if empty |
| ------ | ------ | ------ |
| Oracle | Service name or SID of the database or PDB, or a full TNS descriptor | **none, required** |
| MSSQL | Database name | `master` |
| PostgreSQL | Database name | `postgres` |
| MySQL | Database name | `mysql` |

- An entry that starts with `(` is used as **TNS connect descriptor** and replaces host and port, e.g.
  `(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(HOST=db1)(PORT=1521))(CONNECT_DATA=(SERVICE_NAME=ORCL)))`.
- With a custom host attribute (`<<db_cstr>>`) only the **first** entry is used. Put several databases into
  the attribute value, separated by `;`, e.g. `PDB1;PDB2`.
- Statements that only make sense once per server run only on one database, see
  [Execution-Scope](Execution-Scope).

## User / Password
The monitoring user from the DBA. The password can be entered directly or taken from the Checkmk password
store (`Setup > General > Passwords`); it isn't visible in the command line of the special agent.

## Enforce DNS Lookup
If enabled, agent_db connects to the **host name** and resolves it on every run, instead of using the IP address
from the host configuration. Use it for database hosts whose address changes, e.g. failover names. Default:
off (field not set).

## Loglevel
`Debug`, `Info`, `Warning`, `Error` (default), `No logging`. The log file is
`~/var/log/agent_db/<hostname>.log` on the Checkmk server that runs the special agent. Use `Debug` only for
troubleshooting: it logs every statement.
