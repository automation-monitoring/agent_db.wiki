By default a statement runs on **every database** agent_db connects to: every *Connection String* entry, or every
database with *Monitor all DBs*. The `execution_scope` of a statement limits that.

## Configuration
```yaml
    <statement_name>:
      packages: [...]
      execution_scope:
        connection_string:          # only on these databases (connection strings)
          - <database_1>
          - <database_2>
        db_hostname:                # only for these Checkmk hosts
          - <host_name>
```

| Key | The statement runs only if... |
| ------ | ------ |
| `connection_string` | the current connection string (database) is in the list |
| `db_hostname` | the Checkmk host name is in the list |

If both are set, both must match.

## Examples
Server-wide values that are the same for every database should run once. The default configuration runs these
MSSQL statements only on `master`, e.g.:

```yaml
    mssql_version:
      packages: [standard]
      execution_scope:
        connection_string:
          - master
```

SQL Agent jobs are stored in `msdb`, so `mssql_jobs` is limited to `msdb`. It only runs if agent_db connects
to `msdb` at all, see [MSSQL](MSSQL#monitor-all-dbs).

```yaml
    mssql_jobs:
      packages: [standard]
      execution_scope:
        connection_string:
          - msdb
```

A custom statement only for one database host:

```yaml
    mssql_count_company_employees:
      separator: sep(0)
      check_header: custom_sql
      item: Count Employees
      type: number
      packages: [custom_a]
      execution_scope:
        db_hostname:
          - db-hr01
        connection_string:
          - hr
```
