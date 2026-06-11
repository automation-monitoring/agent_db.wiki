## Prepare Database
Create a database monitoring user e.g.`checkmk` and grant the necessary privileges.
Agent DB connects via this user to the database and executes queries to retrieve monitoring data.

```sql
CREATE USER checkmk WITH PASSWORD 'YOUR_PASSWORD';
GRANT pg_read_all_stats TO checkmk;
```

The `pg_read_all_stats` role provides read-only access to all `pg_stat_*` views, which is sufficient for most of the monitoring queries. This is the most straightforward way to grant the required permissions on modern PostgreSQL versions.

The `pg_read_all_stats` role is available from PostgreSQL 10 onwards. For older versions, you may need to grant permissions on specific system tables individually.

### Custom Queries

If you are using custom queries that access user tables (like `postgres_select_cities`for `world-db`), you will need to grant `SELECT` privileges on those tables to the monitoring user.

```sql
GRANT SELECT ON TABLE your_table_name TO checkmk;
```

For the dummy database `world-db` the table `city` is used, so the grant statement would be:

```sql
GRANT SELECT ON TABLE city TO checkmk;
```
