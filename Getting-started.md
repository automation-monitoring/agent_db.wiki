## Download
Download current MKP Version from GitHub 
[mkps](https://github.com/automation-monitoring/agent_db/tree/main/mkps)

## Install
>Upload -> Enable -> Activate MKP within Checkmk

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

If the Checkmk site does not have Internet access, download the file from Github and copy it manually via scp to the Checkmk server to `~/etc/agent_db.yml`
