The configuration file `agent_db.yml` defines **which SQL statements exist, which package they belong to and how
they run** (timeouts, caching, scope). It applies to all *Database Special Agent* rules of the site. The GUI rule
only selects the packages.

You don't need your own configuration file to get started: agent_db ships a default configuration.

## Which file is used?
agent_db reads exactly **one** file, the first one that exists:

| Order | File | Purpose |
| ------ | ------ | ------ |
| 1 | `~/etc/agent_db.yml` | Old location (before 1.1.0), still read for compatibility. Move it to 2. |
| 2 | `~/local/etc/agent_db.yml` | **Your own configuration** |
| 3 | `~/local/lib/python3/cmk_addons/plugins/agent_db/etc/agent_db_default.yml` | Default configuration from the MKP (since 1.1.1). Don't edit it: an update overwrites it. |

The files are not merged: your own file replaces the default completely. The file is read on every run of the
special agent, so changes take effect at the next check interval without activating changes. New services
need a service discovery.

## Create your own configuration
As site user:
```bash
mkdir -p ~/local/etc
cp ~/local/lib/python3/cmk_addons/plugins/agent_db/etc/agent_db_default.yml ~/local/etc/agent_db.yml
```
Then edit `~/local/etc/agent_db.yml`. Check the YAML syntax before the next run, e.g.
`python3 -c "import yaml; yaml.safe_load(open('$HOME/local/etc/agent_db.yml'))"`. A broken file stops agent_db
for all hosts, see [Troubleshooting](Troubleshooting).

## Structure
```yaml
db_cursor_timeout_sec: 2            # global: connect timeout in seconds

cmk_oracle:                         # backend: cmk_oracle, cmk_mssql, cmk_postgres, cmk_mysql
  default_separator: sep(124)       # defaults for all statements of this backend
  default_timeout_sec: 12
  statement_desc:
    oracle_tablespaces:             # statement name = name of the SQL file
      cache_time_min: 30
      timeout_sec: 3
      packages: [basic, standard, oracle_rac_db]
```

### Global keys
| Key | Description |
| ------ | ------ |
| `db_cursor_timeout_sec` | Timeout in seconds to connect to the database. If the connection isn't ready in time, no statement runs and `DB Connect` is CRIT |

### Backend keys
| Key | Description |
| ------ | ------ |
| `default_separator` | Separator of the agent section for statements without own `separator`, e.g. `sep(124)` (`\|`), `sep(59)` (`;`), `sep(0)`, or `null` (whitespace) |
| `default_timeout_sec` | Query timeout for statements without own `timeout_sec`; default 15 |
| `statement_desc` | The statements, see below |

### Statement keys
| Key | Description |
| ------ | ------ |
| `packages` | **Required.** List of [packages](Statement-Packages) the statement belongs to. It runs if one of them is selected in the rule. Always a YAML list: `[basic]` or one `- basic` per line |
| `timeout_sec` | Query timeout in seconds |
| `cache_time_min` | Run the statement only every N minutes and reuse the result in between, see [Caching-and-SQL-Versions](Caching-and-SQL-Versions) |
| `separator` | Separator for this statement (overrides `default_separator`). Must match what the Checkmk check expects; only change it for your own statements |
| `check_header` | Name of the agent section; default is the statement name. `custom_sql` for [custom SQL](Custom-SQL) |
| `execution_scope` | Run only on some databases or hosts, see [Execution-Scope](Execution-Scope) |
| `asm_logon` | Oracle: run with the ASM credentials of the rule (`oracle_asm_diskgroup`) |
| `item`, `type`, `metric`, `unit`, `item_columns`, `value_column`, ... | Custom SQL, see [Custom-SQL](Custom-SQL) and [Multiline-Custom-SQL](Multiline-Custom-SQL) |

The SQL text itself is in `~/local/share/check_mk/agents/db/<backend>/sql/<statement_name>.sql`, where
`<backend>` is `oracle`, `mssql`, `postgres` or `mysql`.

## Common changes

### Remove the example statements
The default configuration contains [example statements](Services-and-Thresholds#example-statements-in-the-default-configuration).
`postgres_select_cities` in `basic` makes `Agent DB Stats` CRIT on every PostgreSQL database without a table
`city`. In your own configuration, delete the statement or move it to an unused package:

```yaml
    postgres_select_cities:
      ...
      packages:
        - custom_examples           # was: basic
```

Do the same with the other examples you don't want (`postgres_cus_count_tables`, `mysql_count_databases`,
`mysql_table_comments`). Then run a service discovery to remove their services.

### Move a statement to another package
Change its `packages` list, e.g. add `standard` to `postgres_stat_database` so it also runs with `Standard`
alone.

### Longer timeout for a slow statement
Set `timeout_sec` for that statement. A statement that times out is listed as failed in `Agent DB Stats`.

## After an update
Your own file doesn't change when you update agent_db, so **new statements and fixes in the default
configuration don't reach you**. After every update, compare your file with the new default and take over
what you need:

```bash
diff ~/local/etc/agent_db.yml ~/local/lib/python3/cmk_addons/plugins/agent_db/etc/agent_db_default.yml
```

The [Changelog](Changelog) mentions changes of the default configuration.
