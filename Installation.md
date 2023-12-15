Installing and managing pretix, still requires some Linux experience to get it right. If you’re not feeling comfortable managing a Linux server, check out the hosting and service offers at [pretix.eu](https://pretix.eu/).

# Install Instructions

1. **Create Directories and Set Directory Permissions**
   ```bash
   mkdir data pretix
   chown -R 15371:15371 pretix data
   ```

2. **Run Docker Compose:**
   ```bash
   docker compose up -d
   ```

3. **Set up Cronjob for pretix Jobs:**
   ```bash
   15,45 * * * * /usr/bin/docker exec pretix pretix cron
   ```