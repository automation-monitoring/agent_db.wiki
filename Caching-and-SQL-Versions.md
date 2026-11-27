## Caching
Expensive statements don't have to run every minute. With `cache_time_min` a statement runs at most every N
minutes; in between agent_db sends the stored result.

```yaml
    oracle_tablespaces:
      cache_time_min: 30
      packages: [basic, standard]
```

- The default configuration caches `oracle_tablespaces` (30 minutes) and `oracle_rman` (10 minutes).
- The results are stored per host, database and statement in `~/var/tmp/agent_db/cache/`.
- agent_db marks the section as cached for Checkmk, so the service shows the age of the data and doesn't go
  stale while the cache is valid.
- To force a fresh query, delete the cache file of the statement (or the whole directory).

## Version-specific SQL files
Some statements need different SQL for different database versions, e.g. new views since Oracle 12.1. agent_db
picks the file by the version of the connected database:

```
oracle_tablespaces_92.sql      # Oracle 9.2 and newer
oracle_tablespaces_121.sql     # Oracle 12.1 and newer
postgres_sessions_9.3.sql      # PostgreSQL 9.3 and newer
postgres_sessions.sql          # fallback without version
```

Rules:
1. Files named `<statement>_<version>.sql` are candidates. The version uses the format of the backend: Oracle
   `92`, `121`, `180` (major and minor without a dot), PostgreSQL `9.3`.
2. agent_db takes the **highest version that is not newer than the database**. An Oracle 19c database gets
   `oracle_tablespaces_121.sql`.
3. If no file fits, it takes `<statement>.sql` without version. If that doesn't exist either, the statement is
   skipped and logged as error.

The statement name in `agent_db.yml` is always without version: `oracle_tablespaces`.

> ⚠️ Don't name a statement like another statement plus `_<number>`: with `postgres_check` and
> `postgres_check_2`, agent_db reads `postgres_check_2.sql` as version 2 of `postgres_check`. Use
> `postgres_check2` instead.
