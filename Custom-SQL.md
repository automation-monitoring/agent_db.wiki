Turn the result of your own SQL query into a Checkmk service, without writing a Checkmk plugin. Useful for
business values (open orders, queue length), application states or anything else a query can answer.

A custom SQL statement creates **one service** from the **first column of the first row**. For one service
per row see [Multiline-Custom-SQL](Multiline-Custom-SQL).

## Example: number of open orders (PostgreSQL)

### 1. Write the SQL file
As site user, put the statement into the folder of the backend (`oracle`, `mssql`, `postgres` or `mysql`):

```bash
cat > ~/local/share/check_mk/agents/db/postgres/sql/postgres_open_orders.sql <<'EOF'
select count(*) from orders where status = 'open'
EOF
```

The file name (without `.sql`) is the statement name. Start it with the backend name, as the shipped
statements do, and read [the note on version numbers](Caching-and-SQL-Versions#version-specific-sql-files).

### 2. Configure it in agent_db.yml
In your own [configuration file](Configuration-File), under the backend's `statement_desc`:

```yaml
cmk_postgres:
  statement_desc:
    postgres_open_orders:
      separator: sep(0)
      check_header: custom_sql
      item: Open Orders
      type: number
      metric: open_orders
      unit: orders
      timeout_sec: 5
      packages: [custom_a]
```

### 3. Select the package and discover
- Select the package (`Custom Package A`) in the rule of the host, or use a package that is already selected.
- The monitoring user needs `SELECT` on the table (see the DBA section of your backend).
- Run a service discovery: the new service is `PostgreSQL Custom Open Orders`.

## Parameters

| Parameter | Required | Description |
| ------ | ------ | ------ |
| `check_header` | yes | `custom_sql` |
| `item` | yes | Service name part: `<prefix> Custom <item>`, e.g. `MSSQL Custom Open Orders` |
| `separator` | yes | `sep(0)` |
| `packages` | yes | Package(s) the statement belongs to |
| `type` | no | `number` or `string`, see below. Without `type` the service is always OK and shows the raw result in the details |
| `metric` | no | `number`: metric name, gives a graph |
| `unit` | no | `number`: unit text shown behind the value |
| `timeout_sec` | no | Query timeout |
| `instance_in_item` | no | `true`: put the database into the service name, `<prefix> <DATABASE> Custom <item>`. Use it if the statement runs on several databases of one host |
| `execution_scope` | no | Only on some databases or hosts, see [Execution-Scope](Execution-Scope) |

## Types and thresholds

| `type` | Service | Thresholds |
| ------ | ------ | ------ |
| `number` | Shows the value (with `unit`) and the metric | Rule **Custom SQL: Number**: upper and/or lower levels |
| `string` | Shows the text | Rule **Custom SQL: String**: *String to expect (RegEx)*; CRIT if the text doesn't match |
| none | `Statement name: ...`, details: the full result | Always OK; good for testing a new statement |

The rules are under `Setup > Services > Service monitoring rules`; the item is the full service name, e.g.
`PostgreSQL Custom Open Orders`.

## Troubleshooting
- **No service after discovery:** package not selected in the rule, wrong backend section in `agent_db.yml`,
  or the statement fails. Look at `Agent DB Stats <database>`: a failing statement is listed there with the
  database error, e.g. `relation "orders" does not exist` or `permission denied for table orders`.
- **Service UNKNOWN `No data in agent output`:** the statement ran before but no longer returns data, e.g.
  the package was removed or the `item` was renamed. Run a service discovery.
- Test the statement as the monitoring user in a SQL client first; the result must have at least one row.
- Debug the raw output: `cmk -d <host> | grep -A2 custom_sql`.
