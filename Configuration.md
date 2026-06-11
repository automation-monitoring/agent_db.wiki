## Prepare Database(s)
>💡 In case you have already a monitoring user created on your databases, skip this step.

### Create a user for the database backend you would like to monitor
- [MSSQL](MSSQL#Prepare-Database)
- [MySQL/MariaDB](MySQL-and-MariaDB#prepare-database)
- [Oracle](Oracle#Prepare-Database)
- [PostgreSQL](PostgresSQL#Prepare-Database)

## Add DB Host(s) to your checkmk environment
If you have the host already configured skip this step.

<img width="290" height="194" alt="image" src="https://github.com/user-attachments/assets/cd8578c0-afbc-4b76-ac47-5591b859e9cd" />

<details>
  <summary>💡 Tip</summary>

In setups with virtual or cluster ip-addresses we recommend to monitor the database itself and the db server(s) on separate hosts. This allows even complex setups with different listeners on different IPs to be neatly integrated. 
</details>

## Create a Checkmk Setup Rule
![image](https://github.com/user-attachments/assets/1671c86d-d3d7-45d8-a25b-b8f5d9f8def2)

