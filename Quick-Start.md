Your first database in Checkmk with agent_db, step by step. The example is **PostgreSQL**. For the other
backends the steps are the same; only a few values differ, see [Oracle](Oracle), [MSSQL](MSSQL) and
[MySQL / MariaDB](MySQL-and-MariaDB).

What you need:
- agent_db [installed](Installation).
- A PostgreSQL user for monitoring, with user name and password. Your DBA creates it with the script on the
  [PostgreSQL](PostgreSQL#for-your-dba) page.

## 1. Check that agent_db is installed
In the Checkmk menu `Setup`, type `Database Special` into the search field. You see the rule
**Database Special Agent**.

![Setup search finds the rule Database Special Agent](https://github.com/user-attachments/assets/1671c86d-d3d7-45d8-a25b-b8f5d9f8def2)

No result? Then agent_db isn't installed or the changes aren't activated yet, see [Installation](Installation).

## 2. Add the database server as host
`Setup > Hosts > Add host`

1. **Host name:** a name for your database server, here `db-postgres01`.
2. **IPv4 address:** tick it and enter the address of the database server (not needed if the host name is in
   DNS).
3. **Checkmk agent / API integrations:** tick it and choose `Configured API integrations, no Checkmk agent`.
4. Click **Save & view folder**.

![Add host: host name, IPv4 address and "Configured API integrations, no Checkmk agent"](images/qs-add-host.png)

## 3. Create the agent_db rule
Open the rule from step 1 (`Setup > Agents > Other integrations > Database Special Agent`) and click
**Add rule**.

![Rule page Database Special Agent with the button Add rule](images/qs-rule-add.png)

Under **Value**, choose the **Database Backend** `Postgres`:

![Database Backend: choose Postgres](images/qs-rule-backend.png)

Fill in these fields, leave everything else as it is:

| Field | Value |
| ------ | ------ |
| TCP Port | The port of your PostgreSQL, usually `5432` (here `5437`) |
| Default Statement Packages | Tick it, then tick **Basic** (Standard is already ticked) |
| User | The monitoring user, here `cmk_wiki` |
| Password | Its password |

![Rule values: Postgres, port, packages Basic and Standard, user and password](images/qs-rule-values.png)

Scroll down to **Conditions**, tick **Explicit hosts** and choose your host `db-postgres01`:

![Conditions: Explicit hosts db-postgres01](images/qs-rule-conditions.png)

Click **Save** at the top of the page.

## 4. Activate the changes
Open `Setup > Activate pending changes` and click **Activate on selected sites**.

![Activate pending changes: new host and new rule](images/qs-activate.png)

## 5. Find the services
Open the host (`Setup > Hosts`, click `db-postgres01`) and click **Save & run service discovery**.
agent_db logs on to the database and finds about 20 services. Click **Accept all**.

![Service discovery: all data sources OK, 22 services found](images/qs-discovery.png)

Activate the changes again, as in step 4.

## 6. Done
After a minute, `Monitor > All hosts > db-postgres01` shows your PostgreSQL database:

![Services of db-postgres01: PostgreSQL monitored by agent_db, all OK](images/qs-services-postgres.png)

Two services show that agent_db itself works:
- **PostgreSQL DB Connect postgres:** the login works; it shows how long it took.
- **Agent DB Stats postgres:** all SQL statements ran.

## Something doesn't work?
- Service discovery shows an error, or `DB Connect` is CRIT: open the service, the details contain the database
  error, e.g. a wrong password or a blocked port. See [Troubleshooting](Troubleshooting).
- Only very few services: check that **Basic** is ticked in the rule.

## Next steps
- Other backends: [Oracle](Oracle), [MSSQL](MSSQL), [MySQL / MariaDB](MySQL-and-MariaDB)
- All rule fields: [Rule-Reference](Rule-Reference)
- Thresholds: [Services-and-Thresholds](Services-and-Thresholds)
- One rule for many databases: [Custom-Host-Attributes](Custom-Host-Attributes)
