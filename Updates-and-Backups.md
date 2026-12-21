**English** · [Русский](Обновления-и-бэкапы)

# Updates and backups

Run commands from the installation directory, normally `/opt/flowrate`. Use the same Docker context,
Compose project and configuration as the running server. Add `sudo` to Docker commands if needed.
These examples use the default project name, `flowrate`.

## Where the data is

| What | Where |
|---|---|
| SQLite database, uploaded files, panel certificate | Docker volume `flowrate_server-data`, mounted at `/data` |
| Database with [PostgreSQL](PostgreSQL) | Docker volume `flowrate_postgres-data` |
| Logs | Docker volume `flowrate_server-logs` |
| Configuration and keys | `.env`, Compose files and `secrets/` in the installation directory |

Check the actual data volume before maintenance:

```sh
docker inspect "$(docker compose ps -a -q server)" --format '{{range .Mounts}}{{if eq .Destination "/data"}}{{.Name}}{{end}}{{end}}'
```

Changing the project name changes the default volume names. An empty database after such a change may mean
that a new volume was attached; check the old volume before registering users or importing data.

> [!CAUTION]
> `docker compose down` keeps named volumes. `docker compose down -v` deletes them, including users,
> chats and files. Backups contain private data and keys; keep a protected copy on another machine.

## Back up SQLite and files

The following block creates a separate backup directory in your home folder and prints its path.
The server is stopped while `/data` is copied. The temporary container runs only `tar`, not the server.
The commands do not depend on Docker's host storage path.

```sh
(
    set -eu
    cd /opt/flowrate
    umask 077
    backup_dir=$(mktemp -d "$HOME/flowrate-backup-XXXXXXXX")
    printf 'Backup: %s\n' "$backup_dir"
    docker compose images > "$backup_dir/images.txt"
    tar -czf "$backup_dir/config.tar.gz" .env .env.example docker-compose*.yml secrets
    docker compose stop server
    docker compose run --rm --no-deps -T --user 0 --entrypoint tar server \
        -czf - -C /data . > "$backup_dir/server-data.tar.gz"
    tar -tzf "$backup_dir/server-data.tar.gz" > /dev/null
    docker compose start server
    cd "$backup_dir"
    sha256sum config.tar.gz server-data.tar.gz images.txt > SHA256SUMS
    sha256sum -c SHA256SUMS
)
```

If a command fails after the stop, the server stays stopped. Resolve the error and repeat the backup;
use `docker compose start server` when it is safe to resume. A checksum checks file integrity, not whether
an application can use the backup. Keep the release tag or offline archive with the backup.

This also copies files and certificates for a PostgreSQL installation, but **not its database**.
For a complete PostgreSQL backup, use the sequence on the [PostgreSQL page](PostgreSQL#backups-and-restore).
The log volume is optional for recovery and is not included here.

## Restore SQLite and files

First test on a separate Linux machine with the same architecture and no FlowRate installation.
Use the same server release as the backup. The archive contains its Compose files, but not container images.
For offline recovery, load images from that release's offline archive before running Compose.

1. Copy the backup directory to the recovery machine. Set `backup_dir` to its absolute path and check it:
   ```sh
   backup_dir=/path/to/flowrate-backup-XXXXXXXX
   cd "$backup_dir"
   sha256sum -c SHA256SUMS
   tar -tzf config.tar.gz
   tar -tzf server-data.tar.gz > /dev/null
   ```
2. Create an empty installation directory and restore the configuration. This example assumes the same
   installation path as before; a different path requires adjusting any absolute bind mounts.
   ```sh
   sudo mkdir -p /opt/flowrate
   sudo tar -xzf "$backup_dir/config.tar.gz" -C /opt/flowrate
   cd /opt/flowrate
   docker compose config --quiet
   docker compose create --no-deps server
   ```
3. Restore `/data`. This command refuses a non-empty volume rather than combining databases and files:
   ```sh
   docker compose run --rm --no-deps -T --user 0 --entrypoint sh server \
       -c 'test -z "$(ls -A /data)" && tar -xzf - -C /data' \
       < "$backup_dir/server-data.tar.gz"
   ```
4. For PostgreSQL, restore its dump [before starting the server](PostgreSQL#backups-and-restore).
   On a different machine, review `PUBLIC_IP` and network settings before starting:
   ```sh
   docker compose up -d --wait
   docker compose logs --tail 100 server mediasoup
   ```
5. Repeat the [first connection check](Installation#first-connection-check). Confirm that old accounts,
   roles, chats and attachments are present. Test a known attachment, not just a new upload.

Do not expose a test recovery server to normal users or let it send production push notifications.
Clear both push settings in `.env` as described on [Push notifications](Push-Notifications), and use compatible test clients.

## Restore over an existing installation

Restoration replaces the current state. First make a separate backup of that state and keep it outside the
installation directory. Stop and remove containers with `docker compose down`, without `-v`.
To replace `/data` for either database provider, remove **only the confirmed server data volume** to prepare an empty destination:

```sh
docker volume inspect flowrate_server-data
docker volume rm flowrate_server-data
```

These names apply only to the default project. Do not remove PostgreSQL or log volumes as part of this step.
Then restore the saved configuration and `/data` using the procedure above. Do not start the server between
emptying the volume and finishing restoration. For PostgreSQL, use the separate database procedure as well.

## Update

1. Check [compatibility](Compatibility), record the old release and make a complete backup.
2. Run the new release's installer with the same installation directory and networking mode
   (see [Installation](Installation)). It keeps `.env`, `secrets/` and the volumes.
3. Compare the new `.env.example` with your `.env` for new options.
4. Check container health, login, existing messages and files, and voice with a second participant.

For a source build, update the intended branch, run `git submodule update --init --recursive`, then
`docker compose up -d --build`. Keep any local changes and record the previous commit before updating.

## Rollback

Stop the new stack and preserve its state in a separate backup if it contains changes you need.
Restore the configuration, files and database from the backup made **before** the update, using the
restoration procedures above. Those saved Compose files must select the old release's images; check
`docker compose config --images` against `images.txt` before starting. Load the old offline images if needed.
For a source build, rebuild the recorded old commit and its Shared submodule before restoring data.

Do not run the newer server on the restored old database first. Do not start an installer that automatically
launches the server before restoration is complete. Changes made after the backup are not included in the rollback.

## Logs

```sh
docker compose ps -a
docker compose logs -f --tail 100
docker compose logs --tail 100 mediasoup
```

The volume-copy approach follows [Docker's volume backup and restore documentation](https://docs.docker.com/engine/storage/volumes/#back-up-restore-or-migrate-data-volumes).
