# Using with docker

A sample `docker-compose.yml` file could be the following:

```yml
services:
  torcolo:
    image: m1gnus/torcolo:1.0.0
    restart: unless-stopped
    volumes:
      - ./config.ini:/app/config.ini
      - torcolodb:/app/torcolodb

volumes:
  torcolodb:
```

Where `config.ini` is the desired configuration file for the deployment.

# Usage with SQLite

When using SQLite as DB for torcolo, the suggestion is to create a volume and mount it in a special path: `/app/torcolodb`. The directory `/app/torcolodb` is created in [Dockerfile](https://github.com/proc-hetta/torcolo/blob/master/Dockerfile) and then the user `torcolo` become its owner:

```Dockerfile
# Setup database directory
RUN mkdir /app/torcolodb && chown torcolo:torcolo /app/torcolodb
```

If the SQLite database file is placed inside this volume, then the web application has no trouble in interacting with it.

# Networking

The application server binds in `0.0.0.0:80`, so to access it from outside the container there are some option:
* Expose ports using docker compose [features](https://docs.docker.com/get-started/docker-concepts/running-containers/publishing-ports/)
* Use a reverse proxy well integrated with docker (such as [traefik](https://traefik.io/traefik/))