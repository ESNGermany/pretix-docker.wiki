# Upgrade Pretix

Pretix receives regular feature and bugfix updates, and it's highly encouraged to always update to the latest version for maximum quality and security. Updates are announced on the Pretix blog. You can also subscribe to their newsletter to receive these updates via mail [Pretix Blog](https://pretix.eu/about/en/blog/).

Updates are fairly simple but require at least a short downtime. Make sure that no one can reach the Webservice; otherwise, their changes might be ignored. It is possible to skip versions during updates, although we recommend not skipping over major version numbers (i.e., if you want to go from 2.4 to 4.4, first upgrade to 3.0, then upgrade to 4.0, then 4.4). Sometimes additional steps need to be taken when you upgrade to specific versions for Pretix. Please check [Pretix Update Documentation](https://docs.pretix.eu/en/latest/admin/updates.html) or read the release notes published on the Pretix blog.

**Warning: Please perform a backup before every upgrade.**

## Upgrade Steps:

1. Stop the Docker Compose services:
   ```bash
   docker-compose down
   ```

2. Change the Pretix version in the Dockerfile.

3. Build the Docker Compose services with the updated version (use --no-cache to ensure a clean build):
   ```bash
   docker-compose build --no-cache
   ```

4. Start the Docker Compose services:
   ```bash
   docker-compose up
   ```

5. Execute the Pretix upgrade command inside the Pretix container:
   ```bash
   docker exec -it pretix pretix upgrade
   ```

# Upgrade Postgres Container

Feel free to add specific instructions for upgrading the PostgreSQL container if needed.