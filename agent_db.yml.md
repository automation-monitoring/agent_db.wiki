# agent_db.yml

agent_db.yml allows the user to modify timeouts and caching periods without needing to touch the code. We have opted to keep this out of the GUI configuration, as it is both rather extensive, and usually not modified very frequently.

## Default values on the DB level and specific values for single statements

## Packages

All shipped SQL statements are organized in packages to allow querying different databases in different levels of detail. The default packages "Basic", "Performance" and "Standard" provide a rough grouping. Users can modify these packages as well as use the custom packages custom_{a,b,c} to more finely tune the setup.

## Execution scope

See [Execution scope](execution-scope) for a detailed discussion of this feature. We only describe the configurable parameters here.