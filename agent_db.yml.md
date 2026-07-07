The agent_db.yml is the central place to customise your database monitoring.
It allows the user to modify timeouts and caching periods without needing to touch the code. We have opted to keep this out of the GUI configuration, as it is both rather extensive, and usually not modified very frequently and is effective for all special agent rules.

We provide the default configuration `agent_db_default.yml` within the folder `~/local/lib/python3/cmk_addons/plugins/agent_db/etc`. If no other config file exists, that default config will be used. This file shouldn't be edited by users manually!
If a custom configuration is needed, create a copy of the default config and adjust it to your needs.

```bash
cp ~/local/lib/python3/cmk_addons/plugins/agent_db/etc/agent_db_default.yml ~/local/etc/agent_db.yml
```

:bulb: For backwards compatibility agent_db still looking for `~/etc/agent_db.yml`.
If it exists that will be used and all other config ignored.


## Default values on the DB level and specific values for single statements

## Packages

All shipped SQL statements are organized in packages to allow querying different databases in different levels of detail. The default packages `Basic`, `Performance` and `Standard` provide a rough grouping. Users can modify these packages as well as use the custom packages `custom_{a,b,c}` to more finely tune the setup.

## Execution scope

See [Execution scope](execution-scope) for a detailed discussion of this feature. We only describe the configurable parameters here.


## General Structure

The file is structured by database backend. Each backend has its own section with specific settings and a list of statements to be executed.

```yaml
# Global settings
db_cursor_timeout_sec: 2

# Backend specific configuration
<backend_name>:
  default_separator: <separator>
  default_timeout_sec: <timeout>
  statement_desc:
    <statement_name>:
      cache_time_min: <cache_time>
      timeout_sec: <timeout>
      packages:
        - <package_name>
      # ... other statement-specific options
```

## Global Settings

*   `db_cursor_timeout_sec`: Timeout in seconds to open a cursor to a database.

## Backend Configuration

For each database backend (e.g., `cmk_oracle`, `cmk_mssql`, `cmk_postgres`), you can define default values and a list of statements.

### Example: Oracle (`cmk_oracle`)

```yaml
cmk_oracle:
  default_separator: sep(124)
  default_timeout_sec: 12
  statement_desc:
    oracle_tablespaces:
      cache_time_min: 30
      timeout_sec: 3
      packages:
        - basic
        - standard
        - oracle_rac_db
    oracle_performance:
      timeout_sec: 3
      packages:
        - performance
        - oracle_rac_inst
```

### `statement_desc`

This is the core of the configuration, where you define the statements to be executed.

*   **`<statement_name>`**: This is the identifier for a statement, which corresponds to a `.sql` file (e.g., `oracle_tablespaces` maps to `oracle_tablespaces.sql`).
*   `cache_time_min`: The time in minutes to cache the result of the statement.
*   `timeout_sec`: A specific timeout for this statement, overriding the backend's default.
*   `packages`: This is a list of one or more package names. Each statement is assigned to at least one package. For example, you can have a `basic` package for essential monitoring and a `performance` package for more detailed performance metrics. When the agent is run with a specific package, only the statements belonging to that package are executed. This allows you to tailor the monitoring depth for different needs, such as running a lightweight basic db availability monitoring versus a comprehensive deep performance monitoring.
*   `asm_logon`: (Oracle specific) If `true`, the agent will try to log on to an ASM instance.

### Example: PostgreSQL (`cmk_postgres`) with Custom Statements

This example shows a configuration for PostgreSQL, including standard statements and a custom query.

```yaml
cmk_postgres:
  default_separator: sep(124)
  default_timeout_sec: 12
  statement_desc:
    postgres_bloat:
      cache_time_min: 60
      packages:
        - standard
    postgres_connections:
      packages:
        - basic
        - standard
    # Custom statement
    postgres_select_cities:
      packages:
        - custom_a
```

In this example:
*   `postgres_bloat` and `postgres_connections` are standard statements.
*   `postgres_select_cities` is a custom statement assigned to the `custom_a` package. This means it will only be executed when the agent is run with the `custom_a` package. The corresponding SQL file would be `postgres_select_cities.sql`.