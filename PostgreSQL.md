## For your DBA
agent_db connects from the Checkmk server to PostgreSQL (default port 5432) and reads the statistics views
(`pg_stat_*`, `pg_database`, `pg_locks`, ...). It needs a login role that is a member of the built-in role
`pg_monitor` (PostgreSQL 10 and newer). It doesn't need access to application data.

### 1. Create the role
Run as superuser, e.g. `psql -U postgres`, and replace `MyStrongPW`:

```sql
CREATE ROLE checkmk LOGIN PASSWORD 'MyStrongPW' IN ROLE pg_monitor;
```

Only for [custom SQL](Custom-SQL) statements that read your own tables: grant `SELECT` on those tables, in the
database that holds them.

```sql
GRANT SELECT ON TABLE my_table TO checkmk;
```

### 2. Allow the login from the Checkmk server
`pg_hba.conf` (replace the IP with the address of the Checkmk server):

```
# TYPE  DATABASE  USER     ADDRESS           METHOD
host    all       checkmk  192.0.2.10/32     scram-sha-256
```

`all` databases, because agent_db connects to `postgres` by default and, with *Monitor all DBs*, to every
database. `listen_addresses` in `postgresql.conf` must include an address the Checkmk server can reach.
Reload PostgreSQL afterwards (`SELECT pg_reload_conf();`).

### Check
- Test the login from any client: `psql "host=<db-host> port=5432 dbname=postgres user=checkmk"`
- Tell the Checkmk admin: user, password, port and which database(s) to monitor.

## In Checkmk
Rule: [Quick-Start](Quick-Start) with these PostgreSQL values:

| Field | Value |
| ------ | ------ |
| TCP Port | `5432` or the port of your cluster |
| Connection String | empty (= `postgres`) or the database(s) to monitor |
| Default Statement Packages | **`Basic`** + `Standard`: almost all PostgreSQL statements are in `Basic`, `Standard` alone only gives the locks |
| Monitor all DBs | optional, see below |

Services are named `PostgreSQL ... MAIN/<database>`: `MAIN` is the instance name, always the same.
Full list: [Services-and-Thresholds](Services-and-Thresholds#postgresql).

> ⚠️ `Basic` contains the example statement `postgres_select_cities`. Remove it as described in
> [Configuration-File](Configuration-File#remove-the-example-statements), otherwise `Agent DB Stats` is CRIT on
> databases without a table `city`.

### Which databases?
Server-wide values (sessions, version, size and statistics of all databases) come from any connection.
Per-database values (bloat, locks, vacuum/analyze, query duration, connections) need a connection to that
database:
- **Connection String:** list the databases, one entry each.
- **Monitor all DBs:** all non-template databases, new ones automatically; exclude some with
  *Exclude the following DBs*.

### Several clusters on one host
One rule per cluster (port). If the clusters run on the same IP address, create one Checkmk host per cluster.
