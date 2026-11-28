## Where to look
Work through these from top to bottom:

1. **`<prefix> DB Connect <database>`**: CRIT `Unable to connect to database ...` means the login failed. The
   service details show the database error.
2. **`Check_MK`** service of the host: CRIT `[special_db] Agent exited with code 1: ...` means agent_db itself
   stopped, e.g. because of a configuration error. The message follows the colon.
3. **`Agent DB Stats <database>`**: CRIT `N of M statements failed` means the login worked but some
   statements failed. The details list each failed statement with the database error.
4. **The raw agent output**, as site user on the Checkmk server that monitors the host:
   ```bash
   cmk -d <hostname>
   ```
   Every statement appears as a section `<<<name>>>`; errors are printed at the end.
5. **The log file** `~/var/log/agent_db/<hostname>.log`. Set *Loglevel* to `Debug` in the rule (and activate
   the changes) to see every statement; set it back to `Error` afterwards.

## Connection errors (DB Connect CRIT)

| Error in the service details | Cause and fix |
| ------ | ------ |
| `connection to server at "...", port 5432 failed: timeout expired` (PostgreSQL), `Port ... reachable from checkmk server?` | No network connection: wrong port, firewall, listener not listening on that address |
| `password authentication failed for user "checkmk"` (PostgreSQL) | Wrong password, or `pg_hba.conf` has no entry for the Checkmk server |
| `(1045, "Access denied for user 'checkmk'@'192.0.2.10' (using password: YES)")` (MySQL) | Wrong password, or the user's host part doesn't match the Checkmk server's address (shown in the message) |
| `ORA-12514: TNS:listener does not currently know of service requested` | Wrong *Connection String*: use the service name of the CDB or PDB (`lsnrctl services`) |
| `ORA-01017: invalid credential or not authorized; logon denied` (older versions: `invalid username/password`) | Wrong user or password; for a CDB common user the name starts with `C##` |
| `(18456, b"Login failed for user 'checkmk'. ...` (MSSQL) | Wrong password, or SQL Server authentication isn't enabled |

## agent_db stops (Check_MK CRIT)
```
[special_db] Agent exited with code 1: Custom host attribute 'db_cstr' is not available as host macro for <host>. ...
```
The rule uses `<<db_cstr>>`, but the attribute has no value on the host, is misspelled, or *Add to monitoring
configuration* is off. See [Custom-Host-Attributes](Custom-Host-Attributes#troubleshooting).

```
[special_db] Agent exited with code 1: No DB connect string provided. Please define either via Checkmk ruleset or custom host attribute.
```
Oracle needs a *Connection String* (service name), see [Oracle](Oracle#2-create-the-agent_db-rule).

```
DPI-1047: Cannot locate a 64-bit Oracle Client library
```
The Oracle Instant Client is missing on the Checkmk server, see [Requirements](Requirements#oracle-only-oracle-instant-client).

```
[special_db]:   in "/omd/sites/<site>/local/etc/agent_db.yml", line 5, column 1
```
YAML syntax error in your own configuration file. Check it with
`python3 -c "import yaml; yaml.safe_load(open('$HOME/local/etc/agent_db.yml'))"`, see
[Configuration-File](Configuration-File).

```
[special_db] Agent exited with code 1: No statement_desc found in agent.yml for backend cmk_postgres
```
Your own configuration file has no section for this backend. Start again from a copy of the default
configuration.

## Statements fail (Agent DB Stats CRIT)
The details show which statement failed and why:

![Agent DB Stats CRIT: postgres_select_cities failed](images/agent-db-stats-statement-failed.png)

| Error | Cause and fix |
| ------ | ------ |
| `postgres_select_cities: relation "city" does not exist` | Example statement: in `basic` before agent_db 1.2.1, now in the package `examples`. Update agent_db, or remove `examples` from the rule |
| `permission denied ...`, `ORA-00942: table or view does not exist`, `The SELECT permission was denied ...` | The monitoring user lacks a privilege: compare with the DBA script of the backend page |
| `... timeout ...` | The statement took longer than `timeout_sec`; raise it in your [Configuration-File](Configuration-File) |
| `column '...' not found in result columns` | [Multiline-Custom-SQL](Multiline-Custom-SQL#troubleshooting) configuration error |

## Fewer services than expected
- **Packages:** if *Default Statement Packages* isn't ticked in the rule, no statement runs. With only
  `Standard` (the preselected value), PostgreSQL only gets the locks. Select `Basic` too, see
  [Services-and-Thresholds](Services-and-Thresholds).
- **Discovery:** after changing packages, connection strings or *Monitor all DBs*, run a service discovery.
- **MSSQL SQL Agent jobs:** add `msdb` to the *Connection String* or use *Monitor all DBs*.
- **Oracle PDB user:** a local PDB user doesn't see instance-wide values; use a CDB common user, see
  [Oracle](Oracle#for-your-dba).
- **Feature not used:** RMAN, Data Guard, ASM, availability groups, mirroring, replicas, backups and jobs
  only create services if they exist.

## No rule *Database Special Agent* in Setup
After a command line installation the GUI doesn't know the new rule yet: `omd reload apache`, or activate the
changes. Check that the package is enabled: `mkp list`.

## Still stuck?
Open an issue on [GitHub](https://github.com/automation-monitoring/agent_db/issues) with the Checkmk version,
agent_db version, backend and the error message (without passwords).
