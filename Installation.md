agent_db is a Checkmk extension package (MKP). The MKP files are in the GitHub repository under
[mkps](https://github.com/automation-monitoring/agent_db/tree/main/mkps) and on the
[Checkmk Exchange](https://exchange.checkmk.com/).

## Install

### Option A: GUI (commercial editions)
1. Download the latest `agent_db-<version>.mkp` from [mkps](https://github.com/automation-monitoring/agent_db/tree/main/mkps).
2. `Setup > Maintenance > Extension packages > Upload package`, select the file and upload it.
3. Click the *Enable* icon of the package if it isn't enabled yet.
4. Activate the changes.

### Option B: command line (all editions, also Community / Raw)
Run as site user (`omd su <site>`). The first line finds the latest version; to install a specific version,
set it by hand instead, e.g. `agent_db_version=1.2.0`.

```bash
agent_db_version=$(curl -s https://api.github.com/repos/automation-monitoring/agent_db/contents/mkps | grep -o 'agent_db-[0-9.]*\.mkp' | sed 's/^agent_db-//;s/\.mkp$//' | sort -uV | tail -1)
echo "agent_db $agent_db_version"
cd ~/tmp;curl -fL -O https://github.com/automation-monitoring/agent_db/raw/refs/heads/main/mkps/agent_db-$agent_db_version.mkp
mkp add agent_db-$agent_db_version.mkp
mkp enable agent_db $agent_db_version
```

Then reload the core and the site Apache, so the GUI knows the new rules:
```bash
cmk -R;omd reload apache
```

## Check the installation
- `mkp list` (or `Setup > Maintenance > Extension packages`) shows `agent_db` as *Enabled (active on this site)*.
- In the Setup menu, the search for `Database Special Agent` finds the rule
  `Setup > Agents > Other integrations > Database Special Agent`.

> ⚠️ No rule found? Activate the changes, or reload Apache (`omd reload apache`) after a command line install.

Next: [Quick-Start](Quick-Start)

## Update
Install the new version the same way (GUI upload, or `mkp add` + `mkp enable` with the new version). Then
disable the old version and load the new plugin code:

```bash
mkp disable agent_db <old-version>
cmk -R;omd reload apache
omd restart automation-helper    # Checkmk 2.4 and newer
```

Your rules, check parameters and your own `agent_db.yml` stay as they are. Read the upgrade notes in the
[Changelog](Changelog) first. If you use your own `~/local/etc/agent_db.yml`, new statements of the new
version don't appear automatically, see
[Configuration-File: after an update](Configuration-File#after-an-update).

## Uninstall
```bash
mkp disable agent_db <version>
mkp remove agent_db <version>
cmk -R;omd reload apache
```
The *Database Special Agent* rules remain in the configuration but have no effect. Delete them before or
after removing the package. Your own files (`~/local/etc/agent_db.yml`, own SQL files) are not part of the
package and stay.
