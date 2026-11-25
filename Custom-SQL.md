This feature is very useful when developing your own Checkmk plugin would be too much work and you only need to interpret the results of a simple SQL query. The supported data types are `number` and `string`.

## Add your own statements
Place your custom SQL statements as  `.sql` files in the corresponding backend folder.

```bash
~/local/share/check_mk/agents/db/
```

Example of the directory structure:
```bash
├── mssql
│ └── sql
│   ├── mssql_my_custom_query1.sql
│   ├── mssql_my_custom_query2.sql
├── mysql
│ └── sql
│   ├── mysql_count_custom_databases.sql
├── oracle
│ └── sql
│   ├── oracle_my_custom_string_query.sql
```

## Configure Statements in agent_db.yml
To declare a statement as custom SQL, several parameters are required.

### Required parameters
| Paramater | Values | Description |
| ------ | ------ | ------ |
| check_header | custom_sql | Declares the statement as custom SQL |
| item | itemname | Will be used to create the Checkmk Service Name e.g., `MSSQL Custom itemname` |

Checkmk can now recognize the new custom SQL check(s). As a result, the check is always OK. In the Check details , the full JSON will be displayed and can be used for debugging or analysis.

```bash
{'backend': 'mssql',
'backend_service_prefix': 'MSSQL',
'check_header': 'custom_sql',
'item': 'Count Employees',
'packages': ['mssql_pkg_standard'],
'result': [[[5]]],
'separator': 'sep(0)',
'statement_name': 'mssql_count_company_employees',
'timeout_sec': 2}
```

### Optional parameters
| Paramater | Values | Description |
| ------ | ------ | ------ |
| type | number/string | Defines the logic used within the check_plugin. If it is not set or is unknown, the default logic is used |
| metric | metricname | Name of the metric used within Checkmk, also shown in the rrd graphs |
| unit| unitname | Used in the Service Summary |

<details>
<summary>Examples</summary>

```yaml
mssql_my_custom_query1:
  separator: sep(0)
  check_header: custom_sql
  item: Company Sites
  timeout_sec: 2
  type: string
  metric: sites
  unit: S.T.A.R. Labs Sites

mssql_count_company_employees:
  separator: sep(0)
  check_header: custom_sql
  item: Count Employees
  timeout_sec: 2
  type: number
  metric: employees
  unit: Emp. of STARK INDUSTRIES
```
</details>

## One service per result row
A statement that returns several rows can create one service per row, see [Multiline Custom SQL](multiline-custom-sql) (agent_db 1.2.0 or newer).
