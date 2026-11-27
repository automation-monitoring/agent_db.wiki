A normal [custom SQL](Custom-SQL) statement creates **one** service: the item name is static (`item`) and only
the first row of the result is evaluated. In **multiline mode** agent_db creates **one service per result
row** instead, e.g. one value per category, queue, tenant or table. One statement is enough, no need for a
separate statement with a hard coded filter for every category.

> 💡 Since agent_db **1.2.0**. Thanks to [maxiking203](https://github.com/maxiking203) for the
> contribution.

## 1. Write the statement
Place the `.sql` file in the backend folder as for every custom SQL statement
(`~/local/share/check_mk/agents/db/<backend>/sql/`). The statement may return any number of rows; it needs
at least one column for the item name and one column with the value.

```sql
select name, population from city order by name
```

## 2. Configure it in agent_db.yml
In your own [configuration file](Configuration-File).
Multiline mode is switched on when **both** `item_columns` and `value_column` are set. A static `item` is
ignored then.

| Parameter | Values | Description |
| ------ | ------ | ------ |
| check_header | custom_sql | Declares the statement as custom SQL (required) |
| item_columns | list of columns | Columns combined to the item name (required). Each entry is a 0-based column index (`0`) or a column name (`name`), mixing is fine: `[0, name]` |
| value_column | column | Column with the value to check (required), index or name |
| item_prefix | text | Optional text put in front of the item name |
| item_column_separator | text | Optional separator between the item columns and the prefix, default `" "` (a space) |
| type | number/string | As for normal custom SQL |
| metric, unit | | As for normal custom SQL |

```yaml
cmk_postgres:
  statement_desc:
    postgres_select_cities_multiline:
      separator: sep(0)
      check_header: custom_sql
      item_columns: [name]
      item_prefix: City
      value_column: population
      timeout_sec: 2
      type: number
      metric: population
      packages:
        - custom_multiline
```

With the rows `Berlin 3755251` and `Munich 1512491` this creates the services
`PostgreSQL Custom City Berlin` and `PostgreSQL Custom City Munich`. agent_db ships this statement as
example in `agent_db_default.yml`, in the package `custom_multiline`, which is not active by default.

<details>
<summary>More examples</summary>

Several item columns and an own separator (MySQL), service `MySQL Custom ML-1-Munich`:

```yaml
mysql_city_ids:
  separator: sep(0)
  check_header: custom_sql
  item_columns: [0, name]
  item_column_separator: "-"
  item_prefix: ML
  value_column: 2
  type: number
```

String values (Oracle), service `ORA Custom Status Munich` with the text of the second column:

```yaml
oracle_city_status:
  separator: sep(0)
  check_header: custom_sql
  item_columns: [NAME]
  item_prefix: Status
  value_column: 1
  type: string
```
</details>

## Column names
Column names must be written as the database reports them:

| Backend | Column names |
| ------ | ------ |
| Oracle | **upper case** (`NAME`, `POPULATION`), unless the column alias is quoted (`as "name"`) |
| PostgreSQL | lower case unless quoted |
| MySQL / MariaDB, MSSQL | as written in the statement or the table |

Column indexes always work, independent of the backend.

## Rediscover the services
New rows mean new services: run a service discovery on the host after the first run and whenever the
result gets new rows. Rows that disappear show up as vanished services.

## Troubleshooting
A wrong `item_columns` or `value_column` does not crash the agent. The statement creates no service, and the
service **Agent DB Stats** of the database goes CRIT with the reason, e.g.:

```
Statement postgres_select_cities_multiline: column 'populaton' not found in result columns ['name', 'population'].
Statement postgres_select_cities_multiline: value_column 7 out of range for row with 2 columns (2 of 2 rows skipped)
```

The same message is in the agent log `~/var/log/agent_db/<hostname>.log`.
