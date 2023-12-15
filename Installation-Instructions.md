Installing and managing pretix, still requires some Linux experience to get it right. If you’re not feeling comfortable managing a Linux server, check out the hosting and service offers at [pretix.eu](https://pretix.eu/).

# Installation Instructions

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

# Plugin Installation Instructions

1. **Explore Pretix Marketplace and Choose Plugins:**

Visit the [Pretix Marketplace](https://marketplace.pretix.eu/)
- Avoid paid plugins for cost reasons.
- Be cautious with 3rd-party plugins; their quality is unverified, and there's no official support
- Check the plugins install instructions to identify the "plugin-name" for the Dockerfile

2. **Edit Dockerfile to include your chosen plugins:**
Replace `<plugin-name>` with your chosen plugin
   ```Dockerfile
   FROM pretix/standalone:YOUR_CURRENT_VERSION
   USER root
   RUN pip3 install <plugin-name>
   ...
   USER pretixuser
   RUN cd /pretix/src && make production
   ```

3. **Build Docker Image:**
   ```bash
   docker build . -t pretix
   ```
4. **Restart the Docker Compose Serivces**
   ```bash
   docker compose up -d
   ```
   15,45 * * * * /usr/bin/docker exec pretix pretix cron
   ```