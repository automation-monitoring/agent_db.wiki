Monitor an Oracle database with agent_db, step by step. The example is a container database (CDB) with one
pluggable database (PDB), monitored with one common user. Special setups (single PDB user, RAC, ASM, TNS) are
at the end of the page.

What you need:
- agent_db [installed](Installation) and the **Oracle Instant Client** on the Checkmk server, see
  [Requirements](Requirements#oracle-only-oracle-instant-client). The other backends don't need it, Oracle
  does.
- A monitoring user in the database. Your DBA creates it with the script below.

## For your DBA
agent_db connects from the Checkmk server to the Oracle listener (default port 1521) and runs read-only
queries against the data dictionary (`v$`, `dba_`/`cdb_` views). It doesn't need access to application data.

Create a common user in the CDB root: run as `SYSDBA` in `CDB$ROOT` and replace `MyStrongPW`:

```sql
CREATE USER c##checkmk IDENTIFIED BY "MyStrongPW" CONTAINER=ALL;
GRANT CREATE SESSION, SELECT ANY DICTIONARY TO c##checkmk CONTAINER=ALL;
ALTER USER c##checkmk SET CONTAINER_DATA=ALL CONTAINER=CURRENT;
```

Then:
- Make sure the Checkmk server reaches the listener port.
- Test the login from any client: `sqlplus c##checkmk/MyStrongPW@//<db-host>:1521/<cdb_service_name>`
- Tell the Checkmk admin: user, password, port and the **service name of the CDB** (e.g. `ORCL`).

> If you use password profiles with expiry, give the monitoring user a profile without expiry, otherwise
> monitoring stops when the password expires.

## 1. Add the database server as host
`Setup > Hosts > Add host`

1. **Host name:** a name for your database server, here `db-oracle01`.
2. **IPv4 address:** tick it and enter the address of the database server (not needed if the host name is in
   DNS).
3. **Checkmk agent / API integrations:** tick it and choose `Configured API integrations, no Checkmk agent`.
4. Click **Save & view folder**.

![Add host: host name db-oracle01, IPv4 address and "Configured API integrations, no Checkmk agent"](images/ora-add-host.png)

## 2. Create the agent_db rule
`Setup > Agents > Other integrations > Database Special Agent`, click **Add rule**. Under **Value**, choose the
**Database Backend** `Oracle` and fill in these fields:

| Field | Value |
| ------ | ------ |
| TCP Port | The listener port, usually `1521` (here `1522`) |
| Default Statement Packages | Tick it, then tick **Basic** (Standard is already ticked) |
| Oracle Specific Statement Packages | Tick it, then tick **Oracle Pluggable Database** |
| Connection String | Tick it, click **Add new entry** and enter the **service name of the CDB**, here `FREE` |
| User | The monitoring user, here `c##cmk_wiki` |
| Password | Its password |

![Rule values for Oracle: port, packages Basic, Standard and Oracle Pluggable Database, connection string FREE, user](images/ora-rule-values.png)

Oracle needs the **Connection String**; without it agent_db doesn't know which database to log on to.

Scroll down to **Conditions**, tick **Explicit hosts** and choose your host `db-oracle01`:

![Conditions: Explicit hosts db-oracle01](images/ora-rule-conditions.png)

Click **Save**.

## 3. Activate and find the services
1. `Setup > Activate pending changes`, click **Activate on selected sites**.
2. Open the host (`Setup > Hosts`, click `db-oracle01`), click **Save & run service discovery**, then
   **Accept all**.

![Service discovery of db-oracle01: 32 services found](images/ora-discovery.png)

3. Activate the changes again.

## 4. Done
After a minute, `Monitor > All hosts > db-oracle01` shows the database:

![Services of db-oracle01: Oracle CDB and PDB monitored by agent_db](images/ora-services.png)

- `ORA <SID> ...` are the instance values, e.g. `ORA FREE Sessions`.
- `ORA <SID>.<PDB> ...` are the values of each container, e.g. `ORA FREE.FREEPDB1.USERS Tablespace`.
- `ORA DB Connect FREE` and `Agent DB Stats FREE` show that agent_db itself works.

`ORA FREE Instance` is WARN here because the test database runs without archive log mode. If that is
intended (test systems), set the expected log mode in the rule `Oracle instance`.

All services and their rules: [Services-and-Thresholds](Services-and-Thresholds#oracle). Problems:
[Troubleshooting](Troubleshooting).

## Special setups

### Only one PDB, or a non-CDB database
If the DBA can't create a common user, a local user in the PDB (or in a non-CDB database) is enough. Run as
`SYSDBA` in the PDB, e.g. after `ALTER SESSION SET CONTAINER = ORCLPDB1;`:

```sql
CREATE USER checkmk IDENTIFIED BY "MyStrongPW";
GRANT CREATE SESSION, SELECT ANY DICTIONARY TO checkmk;
```

In the rule, use the **service name of the PDB** as Connection String and `checkmk` as user. agent_db then
only sees this PDB plus a few instance values; sessions and processes of the instance are missing.

### Several databases on one host
Add one *Connection String* entry per service name, or use a custom host attribute with the names separated
by `;` (`PDB1;PDB2`), see [Custom-Host-Attributes](Custom-Host-Attributes).

### TNS descriptor
A connection string that starts with `(` is passed to Oracle as it is and replaces host and port. Use it for
failover addresses or special connect data:

```
(DESCRIPTION=(ADDRESS_LIST=(ADDRESS=(PROTOCOL=TCP)(HOST=db1)(PORT=1521))(ADDRESS=(PROTOCOL=TCP)(HOST=db2)(PORT=1521)))(CONNECT_DATA=(SERVICE_NAME=ORCL)))
```

### RAC

| Package | Use it for |
| ------ | ------ |
| Oracle RAC Instance (Node) | The rule of **each RAC node**: instance values like sessions, undo, locks, RMAN, recovery |
| Oracle RAC Database (Cluster) | The rule of the **RAC database** (SCAN address): database-wide values like tablespaces, so they aren't checked once per node |

Create one host per node and one host for the database (SCAN listener), each with its own rule.

### ASM
ASM disk groups are part of the package `Basic`. Without ASM credentials the query runs over the normal
database connection. With **ASM Credentials** in the rule (user and password of an ASM user, e.g. with
`SYSASM`/`SYSDBA`), agent_db logs on to the service `+ASM` on the same host and port for this query.
