The `Connection string` is used to define the database to connect to. There are some specialties, for the different types of
backends.

* **Oracle** - SID oder Service Name
* **MySQL / MariaDB** - Database name
* **MSSQL** - Database name
* **PostgreSQL** - Database name

💡 If the connection string starts with a '(' then it is assumed to be a TNS entry and it will override the host and port settings.

### Custom Host Attributes
You can use custom host attributes to define the connection string directly in the host configuration.

> ⚠️ Since agent_db 1.1.2 the attribute needs **Add to monitoring configuration** enabled, see
> [Custom Host Attributes](custom-host-attributes) for the full setup.

To do this, create first the custom host attributes<br>
<img width="639" height="272" alt="image" src="https://github.com/user-attachments/assets/ae105fc3-bacd-48f7-a803-38ac5032029e" />

In this example we assign two databases to be monitored on this host<br>
<img width="642" height="228" alt="image" src="https://github.com/user-attachments/assets/bd09dc77-3c1f-4da8-87c8-ad274cf178ff" />


To use the custom host attribute instead of an implicitly defined database in the ruleset use the syntax
`<<custom_host_attr>>`. This is often used if you have many databases with a lot of similar parameters, but only minor
differences in the configuration, such as the connection string. This option prevents the need to create a separate rule for each
database host.