# Agent DB - Database Special Agent for checkmk

## Intention
It was developed with the intention of changing the way monitoring data is collected from databases. In a checkmk enterprise environment, the executed SQL statements or database commands are sent to the database servers within the checkmk agent plugins.

This requires a checkmk agent to be running on the database server, which usually has permissions to query all databases running on that server. Managing these permissions can be a real challenge.

In some environments, this type of access via a local plugin is completely prohibited due to compliance policies. In this case, DBAs only grant a dedicated monitoring user access to their database via TCP.