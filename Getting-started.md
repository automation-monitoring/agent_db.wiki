## Download & Install MKP

### `UI` Checkmk Enterprise / Pro / Ultimate via GUI
Download current MKP Version from GitHub 
[mkps](https://github.com/automation-monitoring/agent_db/tree/main/mkps)
>Upload -> Enable -> Activate MKP within Checkmk

### `CMD` Checkmk Raw / Community  

Install the latest agent_db version (to install a specific version set it by hand, e.g. `agent_db_version=1.1.4`)
```bash
agent_db_version=$(curl -s https://api.github.com/repos/automation-monitoring/agent_db/contents/mkps | grep -o 'agent_db-[0-9.]*\.mkp' | sed 's/^agent_db-//;s/\.mkp$//' | sort -uV | tail -1)
echo "agent_db $agent_db_version"
cd ~/tmp;curl -fL -O https://github.com/automation-monitoring/agent_db/raw/refs/heads/main/mkps/agent_db-$agent_db_version.mkp
mkp add agent_db-$agent_db_version.mkp
mkp enable agent_db $agent_db_version
```

Reload Core + Site Apache
```bash
cmk -R;omd reload apache
```
*CMD works also for the Enterprise Editions.


## Validate 
After installation and activation the Ruleset should be found in `Setup` by typing `Database Special` or `Agent DB`

![image](https://github.com/user-attachments/assets/1671c86d-d3d7-45d8-a25b-b8f5d9f8def2)

>⚠️ If no Rule is displayed -> Changes activated?

