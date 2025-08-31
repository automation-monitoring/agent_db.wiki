# Example Environment Sketch
<img width="1169" height="690" alt="mssql_environment_sketch-High Availability Setup drawio" src="https://github.com/user-attachments/assets/f499348a-eff8-435a-ad4d-2720b78665e9" />

# Prepare MSSQL Database
Create a monitoring user and grant permissions

1. Save or copy the following script and change `MyStrongPW` to your own `StrongPW`
```sql
-- Create a new SQL Server authenticated user
CREATE LOGIN checkmk WITH PASSWORD = 'MyStrongPW';
CREATE USER checkmk FOR LOGIN checkmk;

-- Grant permissions
GRANT SELECT ON sys.dm_os_waiting_tasks TO checkmk;
GRANT SELECT ON sys.sysprocesses TO checkmk;
GRANT SELECT ON sys.databases TO checkmk;
GRANT SELECT ON sys.database_files TO checkmk;
GRANT EXECUTE ON sp_spaceused TO checkmk;
GRANT VIEW SERVER STATE TO checkmk;
```

Execute the script via SQL Server Management Studio or sqlcmd
```cmd
sqlcmd -S <dbserver> -U SA -I create_monitoring_user.sql
```

# Monitor a specific MSSQL named instance
For the `MSSQL` backend is an additional field in the checkmk GUI Rule definition available called -> `Instance`
 
In most cases it is not necessary to define a named instance, but if you like to monitor a db-host with several named instances you can define the instance here. 

<img width="637" height="494" alt="Pasted image 20240318103241" src="https://github.com/user-attachments/assets/86fae34b-2131-414f-9acb-4cb59a22b992" />

<details>
  <summary>ℹ️ Inline Help</summary>

In case of a MSSQL named instance, the instance name must be specified here. Otherwise, leave **empty!**.
If you monitor databases using availability groups (avg), it is not necessary to specify an instance, because the mssql avg listener configuration defines the underlying mssql instances.
</details>
