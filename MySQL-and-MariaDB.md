## For your DBA
agent_db connects from the Checkmk server to MySQL or MariaDB (default port 3306) and reads status
variables, `information_schema` and the replica status. It needs a user that may log in from the Checkmk
server.

### 1. Create the user
Run as root and replace the IP address (the Checkmk server, or `%` for any host) and `MyStrongPW`:

```sql
CREATE USER 'checkmk'@'192.0.2.10' IDENTIFIED BY 'MyStrongPW';
GRANT SELECT, PROCESS, REPLICATION CLIENT, SHOW DATABASES ON *.* TO 'checkmk'@'192.0.2.10';
```

| Privilege | Why |
| ------ | ------ |
| `SELECT` | Database sizes: `information_schema` only lists tables the user can read. Without it, the sizes are incomplete; custom SQL needs it for its tables |
| `PROCESS` | Sessions and InnoDB status |
| `REPLICATION CLIENT` | Replica status (`SHOW REPLICA STATUS`) |
| `SHOW DATABASES` | List of all databases |

These are global privileges, so the grant must be `ON *.*`. A grant `ON mysql.*` fails with
`ERROR 1221: Incorrect usage of DB GRANT and GLOBAL PRIVILEGES`.

**MariaDB 10.5 and newer:** `REPLICATION CLIENT` is called `BINLOG MONITOR` there (the old name still
works), and the replica status needs `SLAVE MONITOR` in addition:

```sql
GRANT SLAVE MONITOR ON *.* TO 'checkmk'@'192.0.2.10';
```

### 2. Network
`bind-address` in the server configuration must include an address the Checkmk server can reach.

### Check
- Test the login from any client: `mysql -h <db-host> -P 3306 -u checkmk -p`
- Tell the Checkmk admin: user, password, port.

## In Checkmk
Rule: [Quick-Start](Quick-Start) with these values:

| Field | Value |
| ------ | ------ |
| Database Backend | `MySQL` (also for MariaDB) |
| TCP Port | `3306` or the port of your server |
| Connection String | empty (= `mysql`) |
| Default Statement Packages | `Basic` (`Standard` has the same statements) |

Services are named `MySQL ... mysql` (the connection string is the instance name), sizes per database as
`MySQL DB Size mysql:<database>`. Full list: [Services-and-Thresholds](Services-and-Thresholds#mysql--mariadb).

Several MySQL servers on one host: one rule per port; if they share the IP address, one Checkmk host per server.
