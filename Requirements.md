Check these points before you install agent_db.

## Checkmk

| | |
| ------ | ------ |
| Versions | Tested with **Checkmk 2.4 and 2.5** |
| Editions | All editions. Commercial editions can install the MKP in the GUI, Community (Raw) uses the command line, see [Installation](Installation) |
| Older versions | Checkmk 2.3 only runs agent_db versions below 1.0.0, which are no longer maintained |

The Python database drivers (`oracledb`, `pymssql`, `psycopg2`, `pymysql`) ship with Checkmk, so you
don't need to install them.

## Network
The special agent runs on the **Checkmk server that monitors the database host**. In a distributed setup
that is the remote site that owns the host, not the central site.

That server needs a TCP connection to the database listener:

| Backend | Default port |
| ------ | ------ |
| Oracle | 1521 |
| MSSQL | 1433 (named instances often use another port) |
| PostgreSQL | 5432 |
| MySQL / MariaDB | 3306 |

The database itself must accept logins from the IP address of the Checkmk server, e.g. `pg_hba.conf` for
PostgreSQL or the host part of a MySQL user. The backend pages describe the details.

## Oracle only: Oracle Instant Client
agent_db uses the Oracle driver in *thick mode*, so the **Oracle Instant Client** libraries must be installed
on the Checkmk server. The other backends don't need any client software.

1. Download *Instant Client Basic* (or *Basic Light*) for Linux x86-64 from
   [oracle.com](https://www.oracle.com/database/technologies/instant-client/linux-x86-64-downloads.html)
   as ZIP or RPM. Version 19 or newer works with all supported Oracle database versions.
2. Install it as root and register the library path:

   **Debian / Ubuntu (ZIP)**
   ```bash
   apt install libaio1          # Ubuntu 24.04 / Debian 13: libaio1t64, see below
   mkdir -p /opt/oracle && cd /opt/oracle
   unzip /tmp/instantclient-basic-linux.x64-*.zip
   echo /opt/oracle/instantclient_* > /etc/ld.so.conf.d/oracle-instantclient.conf
   ldconfig
   ```
   On Ubuntu 24.04 and Debian 13 the package is called `libaio1t64` and the library is `libaio.so.1t64`.
   The Instant Client looks for `libaio.so.1`, so create a link once:
   `ln -s /usr/lib/x86_64-linux-gnu/libaio.so.1t64 /usr/lib/x86_64-linux-gnu/libaio.so.1`

   **RHEL / Rocky / Alma / SLES (RPM)**
   ```bash
   dnf install libaio /tmp/oracle-instantclient-basic-*.rpm    # SLES: zypper install
   ```
   The RPM registers its library path itself.
3. Check it as site user:
   ```bash
   python3 -c "import oracledb; oracledb.init_oracle_client(); print(oracledb.clientversion())"
   ```
   It prints the client version, e.g. `(21, 10, 0, 0, 0)`. `DPI-1047: Cannot locate a 64-bit Oracle Client
   library` means the library path isn't registered (step 2).

## Database
A monitoring user with read access to the system views. The DBA creates it with the scripts on the backend
pages: [Oracle](Oracle), [MSSQL](MSSQL), [PostgreSQL](PostgreSQL), [MySQL / MariaDB](MySQL-and-MariaDB).

Next: [Installation](Installation)
