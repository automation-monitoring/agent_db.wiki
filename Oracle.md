## For your DBA
agent_db connects from the Checkmk server to the Oracle listener (default port 1521) and runs read-only
queries against the data dictionary (`v$`, `dba_`/`cdb_` views). It needs a user with these two privileges:
`CREATE SESSION` and `SELECT ANY DICTIONARY`. It doesn't need access to application data.

### Variant A: whole container database (recommended for CDBs)
One common user in the CDB root sees the CDB and all PDBs. Run as `SYSDBA` in `CDB$ROOT` and replace
`MyStrongPW`:

```sql
CREATE USER c##checkmk IDENTIFIED BY "MyStrongPW" CONTAINER=ALL;
GRANT CREATE SESSION, SELECT ANY DICTIONARY TO c##checkmk CONTAINER=ALL;
ALTER USER c##checkmk SET CONTAINER_DATA=ALL CONTAINER=CURRENT;
```

Checkmk then connects to the service name of the CDB (e.g. `ORCL`) and gets instance-wide services
(sessions, processes, performance) plus the tablespaces, locks and sessions of every PDB.

### Variant B: one PDB or a non-CDB database
A local user in the PDB (or in a non-CDB database). Run as `SYSDBA` in the PDB, e.g. after
`ALTER SESSION SET CONTAINER = ORCLPDB1;`:

```sql
CREATE USER checkmk IDENTIFIED BY "MyStrongPW";
GRANT CREATE SESSION, SELECT ANY DICTIONARY TO checkmk;
```

Checkmk connects to the service name of the PDB and only sees this PDB, plus a few instance values.

### Check
- The listener port must be reachable from the Checkmk server.
- Test the login from any client: `sqlplus checkmk/MyStrongPW@//<db-host>:1521/<service_name>`
- Tell the Checkmk admin: user, password, port, **service name**.

> If you use password profiles with expiry, give the monitoring user a profile without expiry, otherwise
> monitoring stops when the password expires.

## In Checkmk
Requirement on the Checkmk server: the [Oracle Instant Client](Requirements#oracle-only-oracle-instant-client).

Rule: [Quick-Start](Quick-Start) with these Oracle values:

| Field | Value |
| ------ | ------ |
| TCP Port | `1521` or the port of your listener |
| Connection String | **required**: service name of the CDB (variant A) or PDB (variant B), or a TNS descriptor |
| User | `c##checkmk` (A) or `checkmk` (B) |
| Default Statement Packages | `Basic`, `Standard` (+ `Performance`) |
| Oracle Specific Statement Packages | `Oracle Pluggable Database` for container databases |

Services are named `ORA <SID> ...` for the instance and `ORA <SID>.<PDB> ...` for a PDB, e.g.
`ORA ORCL.ORCLPDB1.USERS Tablespace`. Full list: [Services-and-Thresholds](Services-and-Thresholds#oracle).

### Several databases on one host
Add one *Connection String* entry per service name, or use a custom host attribute with the names separated
by `;` (`PDB1;PDB2`), see [Custom-Host-Attributes](Custom-Host-Attributes).

### TNS descriptor
A connection string that starts with `(` is passed to Oracle as it is and replaces host and port. Use it for
failover addresses or special connect data:

```
(DESCRIPTION=(ADDRESS_LIST=(ADDRESS=(PROTOCOL=TCP)(HOST=db1)(PORT=1521))(ADDRESS=(PROTOCOL=TCP)(HOST=db2)(PORT=1521)))(CONNECT_DATA=(SERVICE_NAME=ORCL)))
```

### Oracle Specific Statement Packages
| Package | Use it for |
| ------ | ------ |
| Oracle Pluggable Database | Container databases (CDB/PDB) |
| Oracle RAC Instance (Node) | The rule of **each RAC node**: instance values like sessions, undo, locks, RMAN, recovery |
| Oracle RAC Database (Cluster) | The rule of the **RAC database** (SCAN address): database-wide values like tablespaces, so they aren't checked once per node |

For RAC, create one host per node and one host for the database (SCAN listener), each with its own rule.

### ASM
ASM disk groups are part of the package `Basic`. Without ASM credentials the query runs over the normal
database connection. With **ASM Credentials** in the rule (user and password of an ASM user, e.g. with
`SYSASM`/`SYSDBA`), agent_db logs on to the service `+ASM` on the same host and port for this query.

### Archive log mode
`ORA <SID> Instance` is WARN if the database runs in `noarchivelog` mode. If that is intended (test
systems), set the expected state in the rule `Oracle instance`.
