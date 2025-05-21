Create a MSSQL monitoring user and grant permissions

```sql
-- Create a new SQL Server authenticated user
CREATE LOGIN checkmk WITH PASSWORD = 'MyStrongPassword';
CREATE USER checkmk FOR LOGIN checkmk;

-- Grant permissions
GRANT SELECT ON sys.dm_os_waiting_tasks TO checkmk;
GRANT SELECT ON sys.sysprocesses TO checkmk;
GRANT SELECT ON sys.databases TO checkmk;
GRANT SELECT ON sys.database_files TO checkmk;
GRANT EXECUTE ON sp_spaceused TO checkmk;
GRANT VIEW SERVER STATE TO checkmk;
```

Execute the sql statement via SQL Serve Management Studio or sqlcmd

```cmd
sqlcmd -S <dbserver> -U SA -I create_monitoring_user.sql
```
