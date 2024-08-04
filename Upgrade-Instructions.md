# Pretix Upgrade Instructions

Pretix receives regular feature and bugfix updates, and it's highly encouraged to always update to the latest version for maximum quality and security. Updates are announced on the Pretix blog. You can also subscribe to their newsletter to receive these updates via mail [Pretix Blog](https://pretix.eu/about/en/blog/).

Updates are fairly simple but require at least a short downtime. Make sure that no one can reach the Webservice; otherwise, their changes might be ignored. It is possible to skip versions during updates, although we recommend not skipping over major version numbers (i.e., if you want to go from 2.4 to 4.4, first upgrade to 3.0, then upgrade to 4.0, then 4.4).

Sometimes additional steps need to be taken when you upgrade to specific versions for Pretix. Please check [Pretix Update Documentation](https://docs.pretix.eu/en/latest/admin/updates.html) or read the release notes published on the Pretix blog.

**Warning: Please perform a backup before every upgrade.**

## Upgrade Steps:

1. **Stop the Docker Compose services:**
   ```bash
   docker compose down
   ```

2. **Change the Pretix version in the Dockerfile.**

3. **Build the Docker Compose services with the updated version** (use --no-cache to ensure a clean build):
   ```bash
   docker compose build --no-cache
   ```

4. **Start the Docker Compose services:**
   ```bash
   docker compose up -d
   ```

5. **Execute the Pretix upgrade command inside the Pretix container:**
   ```bash
   docker exec -it pretix pretix upgrade
   ```

# Upgrade Postgres Container
For minor releases you can just bump the container image tag (e.g. 12.15 to 12.16). These steps are for major releases (e.g. 12.15 to 13.0). When upgrading it is recommended not to skip over major versions (i.e., if you want to go from 10.15 to 13.0, first upgrade to 11.0, then upgrade to 12.0, then 13.0).

1. **Stop the Docker Compose services**
   ```bash
   docker-compose down
   ```

2. **Start the database container only:**
     ```bash
     docker-compose up -d db
     ```

3. **Backup Current Database:**
     ```bash
     docker exec -it pretix_db pg_dump -U pretix > $HOME/pretix-docker/pretix_backup.sql
     ```

4. **Stop Database Container:**
     ```bash
     docker stop pretix_db
     ```

5. **Adjust Docker Compose File:**
   - Open the Docker Compose file and adjust the `db` configuration:
     - Change the version of the image to a higher PostgreSQL version.
     - To ensure we don't interfere with the old database files. Delete or rename the data folder and create a new data folder.
     - If you deleted the data folder and created a new one don't forget to set the proper rights (chown -R 15371:15371 data/)

6. **Start Database Container Again and Import Existing Data:**
     ```bash
     docker-compose up -d db
     cat $HOME/pretix-docker/pretix_backup.sql | docker exec -i pretix_db psql -U pretix -d pretix
     ```
7. **Stop Database Container and start the Docker Compose Services:**
     ```bash
     docker stop pretix_db
     docker-compose up -d
     ```

# Upgrade Redis
A redis server is configured, pretix can use it for locking, caching and session storage to speed up various operations. There shouldn't be any problems upgrading this because it deals with non persistent data. Nonetheless, create backups of your Database just in case
