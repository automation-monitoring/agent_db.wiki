## Prepare Database
Create a monitoring user and grant permissions

1. Save or copy the following script and change `MyStrongPW` to your own `StrongPW`
```sql
SELECT NAME FROM v$database;
CREATE USER "checkmk" PROFILE "DEFAULT"
IDENTIFIED BY "MyStrongPW" DEFAULT TABLESPACE "USERS"
TEMPORARY TABLESPACE "TEMP"
ACCOUNT UNLOCK;

GRANT SELECT ANY DICTIONARY TO "checkmk";
GRANT SELECT ANY TABLE TO "checkmk";
GRANT CREATE SESSION TO "checkmk";
GRANT CONNECT TO "checkmk";
exit;
```

2. Pass the script on to your DBA or, if you have permission and the appropriate authorisations, run it via sqlplus from cmd:

Example: Please adjust
```cmd
sqlplus sys@//localhost/XEPDB1 as sysdba @/tmp/create_monitoring_user.sql
```ment Sketch
TODO: Create a sketch

## Prepare Database
Create a monitoring user and grant permissions

1. Save or copy the following script and change `MyStrongPW` to your own `StrongPW`
```sql
SELECT NAME FROM v$database;
CREATE USER "checkmk" PROFILE "DEFAULT"
IDENTIFIED BY "MyStrongPW" DEFAULT TABLESPACE "USERS"
TEMPORARY TABLESPACE "TEMP"
ACCOUNT UNLOCK;

GRANT SELECT ANY DICTIONARY TO "checkmk";
GRANT SELECT ANY TABLE TO "checkmk";
GRANT CREATE SESSION TO "checkmk";
GRANT CONNECT TO "checkmk";
exit;
```

2. Pass the script on to your DBA or, if you have permission and the appropriate authorisations, run it via sqlplus from cmd:

Example: Please adjust
```cmd
sqlplus sys@//localhost/XEPDB1 as sysdba @/tmp/create_monitoring_user.sql
```