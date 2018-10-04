Create a sh script in home director:

`touch launcher.sh`

`nano launcher.sh`

```
#!/bin/sh
# launcher.sh
# navigate to home directory, then to script directory, then execute python script in virtualenv

cd /
cd ./Python/script-directory/
venv/bin/python application.py
```

Make executable:

`chmod 755 launcher.sh`

Set up cron:

`crontab -e`

Add to cron:

`@reboot sudo sh ./launcher.sh`

***

If full path is needed:

`/home/[user]/launcher.sh`

`/home/[user]/Python/script-directory/`
