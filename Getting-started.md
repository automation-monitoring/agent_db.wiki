## Download & Install MKP

### CMK Enterprise via GUI
Download current MKP Version from GitHub 
[mkps](https://github.com/automation-monitoring/agent_db/tree/main/mkps)
>Upload -> Enable -> Activate MKP within Checkmk

or install via CMD!

### CMK Raw or Enterprise via CMD

Install agent_db
```bash
agent_db_version=0.9.45
cd ~/tmp;curl -L -O https://github.com/automation-monitoring/agent_db/raw/refs/heads/main/mkps/agent_db-$agent_db_version.mkp
mkp add agent_db-$agent_db_version.mkp
mkp enable agent_db $agent_db_version
```

Reload Core + Site Apache
```bash
cmk -R;omd reload apache
```

## Validate 
After installation and activation the Ruleset should be found in `Setup` by typing `Database Special` or `Agent DB`

![image](https://github.com/user-attachments/assets/1671c86d-d3d7-45d8-a25b-b8f5d9f8def2)

>⚠️ If no Rule is displayed -> Changes activated?

>⚠️ Please do not create a Rule at this point, first provide the `Main Config`

## Provide Main Config
Agent DB has a main config file which is needed to define basic configuration.

Login via ssh to your Checkmk site.

**Important:** Use the site user!

### Download the default main config from GitHub  
```bash
if [ -z "$OMD_SITE" ]; then
    echo -e "\nPlease download the config within a checkmk site.\n  ---> login as site user and try again!"
else
    wget -O ~/etc/agent_db.yml https://github.com/automation-monitoring/agent_db/raw/refs/heads/main/etc/agent_db.yml
fi
```

If the Checkmk site does not have Internet access, download the file from Github and copy it manually via scp to the Checkmk server to `~/etc/agent_db.yml`. In a setup with distributed monitoring, use the following approach:

1. Move the `agent_db.yml` file from `~/etc` to `{$OMD_ROOT}/local/share/check_mk/agents/db`
2. Create a symlink in `~/etc` that points to the statement folder

💡 Now, every time you run `Activate Changes` the new version will be synchronized with the corresponding remote nodes, provided that any changes have been made.
