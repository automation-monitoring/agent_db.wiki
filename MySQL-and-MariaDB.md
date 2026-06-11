## Prepare Database
Create a monitoring user and grant permissions

1. Save or copy the following script and change `MyStrongPW` to your own `StrongPW`
```sql
CREATE USER 'checkmk'@'localhost' IDENTIFIED BY '<MyStrongPW>';
GRANT SELECT, SHOW DATABASES ON mysql.* TO 'checkmk'@'localhost';
GRANT REPLICATION CLIENT ON mysql.* TO 'checkmk'@'localhost';
```
