This is a Docker volume bind mount, in the format `HOST_PATH:CONTAINER_PATH:OPTIONS`.

```
- ./db/init.sql : /docker-entrypoint-initdb.d/init.sql : ro
  └─ host ──────┘ └─ container ────────────────────────┘ └ mode
```

**1. `./db/init.sql` is the path on your machine**
It's relative to the folder containing `docker-compose.yml`. It's your script.

**2. `/docker-entrypoint-initdb.d/init.sql` is the path inside the container**
This isn't a Docker function or executable. It's just a file path in the container's filesystem. The path matters because the official Postgres and MySQL images ship with an entrypoint script that checks the folder `/docker-entrypoint-initdb.d/` on first startup. It runs every `.sql` or `.sh` file it finds there. So by placing your `init.sql` at that path, you get it executed automatically to create tables, seed data, and so on.

Your file appears at that location in the container as if it lived there. It isn't copied. It's the same file, shared live.

**3. `ro` means read-only**
The container can read `init.sql` but can't modify or delete it. This protects your host file from being changed by anything running in the container. The other option is `rw` (read-write), which is the default if you leave the third part off.

**One gotcha:** the init scripts only run when the database's data directory is empty, meaning the first time the container starts with a fresh volume. If you edit `init.sql` later and restart, nothing happens. To re-run it, wipe the data volume with `docker compose down -v` and start again.
