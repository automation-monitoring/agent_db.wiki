## For your DBA
agent_db connects from the Checkmk server to SQL Server over TCP (default port 1433) with **SQL Server
authentication** and reads the dynamic management views, `sys.databases`, the performance counters and the
SQL Agent jobs in `msdb`. It doesn't change anything.

### 1. Create the login
SQL Server 2014 or newer. Run as `sysadmin` (SQL Server Management Studio or `sqlcmd`) and replace
`MyStrongPW`:

```sql
CREATE LOGIN checkmk WITH PASSWORD = 'MyStrongPW';
GRANT VIEW SERVER STATE TO checkmk;
GRANT VIEW ANY DEFINITION TO checkmk;
GRANT CONNECT ANY DATABASE TO checkmk;
GRANT SELECT ALL USER SECURABLES TO checkmk;
```

| Permission | Why |
| ------ | ------ |
| `VIEW SERVER STATE` | Sessions, locks, counters, availability groups, memory |
| `VIEW ANY DEFINITION` | Database and file properties |
| `CONNECT ANY DATABASE` | Connect to every database (*Monitor all DBs*, file sizes per database) without a user in each database |
| `SELECT ALL USER SECURABLES` | Read access to `msdb` (jobs, backups) and to tables for custom SQL; no change rights |

Save the script as `create_monitoring_user.sql` and run it, e.g.:
```cmd
sqlcmd -S <dbserver> -U sa -i create_monitoring_user.sql
```

### 2. Server settings
- **SQL Server and Windows Authentication mode** must be enabled (server properties > Security).
- **TCP/IP** must be enabled for the instance (SQL Server Configuration Manager), and the Checkmk server must
  reach its port. A named instance usually has its own port; tell it to the Checkmk admin.

### Check
- Test the login from any client: `sqlcmd -S <db-host>,1433 -U checkmk -P MyStrongPW -Q "SELECT @@VERSION"`
- Tell the Checkmk admin: user, password, port, instance name (if named instance).

## In Checkmk
Rule: [Quick-Start](Quick-Start) with these MSSQL values:

| Field | Value |
| ------ | ------ |
| Instance | empty, except for named instances (see below) |
| TCP Port | `1433` or the port of the instance |
| Connection String | empty (= `master`) |
| Default Statement Packages | `Basic`, `Standard` (+ `Performance`) |
| Monitor all DBs | optional: one connection per database, see below |

Services are named `MSSQL ...`, e.g. `MSSQL DB master Sizes` or `MSSQL SQLServer:Buffer_Manager
page_life_expectancy`. Full list: [Services-and-Thresholds](Services-and-Thresholds#mssql).

### Named instances
Enter the instance name in **Instance** and the instance's **TCP Port**; agent_db connects to
`<host>:<port>\<instance>`. Leave *Instance* empty for the default instance. To monitor several instances
on one server, create one rule per instance (and one Checkmk host per instance if you want separate hosts).

### Availability groups
Monitor an availability group through its **listener**: create a Checkmk host with the listener's address and
leave *Instance* empty; the listener points to the current primary replica. Monitor the replicas as separate
hosts if you need instance values of every node. Availability group and mirroring states appear with the
package `Standard`.

![MSSQL high availability setup: listener host and replica hosts](https://github.com/user-attachments/assets/f499348a-eff8-435a-ad4d-2720b78665e9)

### Monitor all DBs
Without it, agent_db connects to `master` only: server-wide services (databases, sizes, counters, connections
per database) cover all databases, but data/log file details only cover `master`. With **Monitor all DBs**
agent_db connects to every database in `sys.databases` and adds per database a `DB Connect` and an
`Agent DB Stats` service. Exclude databases you don't want, e.g. `model` or `tempdb`.
