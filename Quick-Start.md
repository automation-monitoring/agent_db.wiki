From zero to the first database services in 5 steps. You need a working [installation](Installation) and,
for Oracle, the [Instant Client](Requirements#oracle-only-oracle-instant-client).

Values you need per backend:

| Backend | Port | Connection String | DBA script |
| ------ | ------ | ------ | ------ |
| Oracle | 1521 | **required**: service name (or SID) of the database or PDB, e.g. `ORCLPDB1` | [Oracle](Oracle#for-your-dba) |
| MSSQL | 1433 | optional, default `master` | [MSSQL](MSSQL#for-your-dba) |
| PostgreSQL | 5432 | optional, default `postgres` | [PostgreSQL](PostgreSQL#for-your-dba) |
| MySQL / MariaDB | 3306 | optional, default `mysql` | [MySQL / MariaDB](MySQL-and-MariaDB#for-your-dba) |

## 1. Get a monitoring user
Send the *For your DBA* section of your backend (table above) to your DBA, or run it yourself. You get back a
user name and a password, and the database accepts logins from the Checkmk server.

## 2. Create the host
`Setup > Hosts > Add host`
- **Host name:** the database server or listener, e.g. `db-prod01`.
- **IPv4 address:** its address, unless the host name resolves in DNS.
- **Monitoring agents > Checkmk agent / API integrations:** `Configured API integrations, no Checkmk agent`.
  If a Checkmk agent already runs on that server, keep `API integrations if configured, else Checkmk agent`.

> 💡 For virtual or cluster IP addresses (listeners, availability groups, RAC SCAN), create an own host for
> the database and keep the database servers as separate hosts. Even complex setups with several listeners
> stay clear this way.

## 3. Create the rule
`Setup > Agents > Other integrations > Database Special Agent` (or search for `Database Special Agent` in the
Setup menu) and `Add rule`:

| Field | Value |
| ------ | ------ |
| Database Backend | your backend, e.g. `Postgres` |
| TCP Port | port of the listener (prefilled with the default) |
| Default Statement Packages | **tick the field**, then select **`Basic` and `Standard`** |
| Connection String | Oracle: the service name; the others: leave it out to use the default database |
| User / Password | the monitoring user from step 1 |
| Loglevel | keep `Error` |
| Conditions > Explicit hosts | your host from step 2 |

> ⚠️ *Default Statement Packages* is off in a new rule. Without it no package is selected and agent_db only
> checks the login. Once ticked, only `Standard` is preselected.

![Rule Database Special Agent for PostgreSQL with the packages Basic and Standard](images/rule-postgres-quick-start.png)

Save. Every field is explained in the [Rule-Reference](Rule-Reference).

## 4. Activate and discover
1. Activate the changes.
2. Open the host and run the service discovery (`Run service discovery`), then `Accept all`.
3. Activate the changes again.

## 5. Check the result
After one check interval (1 minute) you see at least these two services per database:

| Service | Meaning |
| ------ | ------ |
| `<prefix> DB Connect <database>`, e.g. `PostgreSQL DB Connect postgres` | login works, connection time |
| `Agent DB Stats <database>` | all SQL statements ran, runtime per statement |

![Services of a MySQL host with the packages Basic and Standard](images/services-mysql-quick-start.png)

The prefix is `ORA`, `MSSQL`, `PostgreSQL` or `MySQL`. With `Basic` and `Standard` you get between about 10
(MySQL) and 90 (MSSQL) services per database; the full list is in
[Services-and-Thresholds](Services-and-Thresholds).

Is `DB Connect` CRIT, or are no services found? See [Troubleshooting](Troubleshooting).

> ⚠️ **PostgreSQL with `Basic`:** the package also contains the example statement `postgres_select_cities`,
> which reads a table `city`. On a database without this table, `Agent DB Stats` goes CRIT with
> `postgres_select_cities: relation "city" does not exist`. Remove the example from your configuration as
> described in [Configuration-File](Configuration-File#remove-the-example-statements).

## Next steps
- Thresholds: [Services-and-Thresholds](Services-and-Thresholds)
- Many databases with one rule: [Custom-Host-Attributes](Custom-Host-Attributes)
- All databases of a server (MSSQL, PostgreSQL): `Monitor all DBs` in the [Rule-Reference](Rule-Reference#monitor-all-dbs)
- Own SQL statements as services: [Custom-SQL](Custom-SQL)
