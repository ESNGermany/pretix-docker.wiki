# 1. Create the Folder structure
```
 mkdir data
 mkdir pretix
 mkdir db
 chown -R 15371:15371 pretix
 chown -R 15371:15371 data
```

# 2. Run the Docker compose file
`docker compose up -d`

# 3. Create a new cronjob to run the internal pretix jobs
`15,45 * * * * /usr/bin/docker exec pretix_app pretix cron`

