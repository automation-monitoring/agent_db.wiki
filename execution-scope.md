The execution scope allows to define on which particular database the statement should be executed.
If undefined, the statement will be executed against all configured / discovered databases. 

# Configuration
```yaml
    <statement_name>:
      execution_scope:
        connection_string: 
          - <database_1>
          - <database_2>
```

# Example
That isn't useful in any cases, for example the mssql version is the same for all databases of the single instance, so it doesn't make sense to query them multiple times.

```yaml
    mssql_version:
      packages: [standard]
      execution_scope:
        connection_string:
          - master
```