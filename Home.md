Agent DB is a Database Special Agent for `checkmk`!

The intention behind the development is to change the way how the monitoring data is gathered from the databases. In a checkmk enterprise setup the executed SQL statements or database commands are shipped within the checkmk agent plugins to the database servers. 

That requires a checkmk agent is running on the database server, mostly with permissions to query all databases running on that server. The management of these permissions can be really challenging.

In some environments this way of access via local plugin is completely prohibited by compliance policies. In that case DBAs are providing only access for a dedicated monitoring user via TCP to their database.

 