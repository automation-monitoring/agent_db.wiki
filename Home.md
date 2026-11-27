# Agent DB - Database Special Agent for Checkmk

agent_db monitors **Oracle, Microsoft SQL Server, PostgreSQL and MySQL/MariaDB** directly from the Checkmk
server. It logs on to the database over the network with a dedicated monitoring user and runs read-only SQL
statements. You don't need a Checkmk agent or agent plugin on the database server.

## Why agentless?
With the classic Checkmk agent plugins the SQL statements run on the database server, so the agent there
usually needs access to every database on that server. Managing these permissions can be a real challenge, and
some compliance rules don't allow local plugins at all. The DBAs often only allow a dedicated monitoring user
that connects over TCP.

agent_db works exactly like that:
- **One rule** in the Checkmk GUI for all supported database backends.
- **Network-based:** native database protocols over TCP/IP, nothing to install on the database host.
- **Least privilege:** one read-only monitoring user per database, created by the DBA.
- **Flexible:** statement packages decide how much is monitored; custom host attributes keep one rule valid
  for many databases; custom SQL statements become Checkmk services without writing a plugin.

## Choose your path

| You are... | Start here |
| ------ | ------ |
| **New to agent_db** | [Requirements](Requirements) → [Installation](Installation) → [Quick-Start](Quick-Start): first services in 5 steps |
| **A DBA** asked to prepare a database | The *For your DBA* section of your backend: [Oracle](Oracle), [MSSQL](MSSQL), [PostgreSQL](PostgreSQL), [MySQL / MariaDB](MySQL-and-MariaDB) |
| **Running agent_db** and want more | [Rule-Reference](Rule-Reference), [Services-and-Thresholds](Services-and-Thresholds), [Custom-Host-Attributes](Custom-Host-Attributes) |
| **An experienced user** | [Configuration-File](Configuration-File) (agent_db.yml), [Statement-Packages](Statement-Packages), [Custom-SQL](Custom-SQL) |
| **Stuck** | [Troubleshooting](Troubleshooting) |

Current version and upgrade notes: [Changelog](Changelog). Source code, issues and MKP files:
[github.com/automation-monitoring/agent_db](https://github.com/automation-monitoring/agent_db).

## Thanks
agent_db was funded and developed together with the
[OSPO of the City of Munich (LHM)](https://opensource.muenchen.de/software/checkmk.html).
