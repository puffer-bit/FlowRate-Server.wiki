**English** · [Русский](База-PostgreSQL)

# PostgreSQL

The server uses SQLite by default, and that is fine for a group of friends. PostgreSQL is optional. Either way,
uploaded files and certificates stay in the `server-data` volume.

## New installation with PostgreSQL

In [`.env`](Configuration), set `POSTGRES_PASSWORD` and add one line. For the default host networking:

```dotenv
COMPOSE_FILE=docker-compose.yml:docker-compose.postgresql.yml
```

For [bridge mode](Network-and-Ports#bridge-mode):

```dotenv
COMPOSE_FILE=docker-compose.yml:docker-compose.bridge.yml:docker-compose.postgresql.yml:docker-compose.postgresql.bridge.yml
```

Then run `docker compose up -d`. PostgreSQL 17 starts in its own container with its data in the `postgres-data`
volume. In host mode it listens only on `127.0.0.1:${POSTGRES_PORT}`. In bridge mode no port is published. The
installer keeps this choice on updates.

- Put the password in single quotes if it contains `$`.
- `POSTGRES_PASSWORD` is used only when the volume is created. To change it later, change the user's password
  inside PostgreSQL first.

## Moving an existing SQLite server

Switching to PostgreSQL does **not** copy your data. A separate import command does.

1. Stop the server and back up `server-data` together with `.env` and `secrets/` (see [Updates and backups](Updates-and-Backups)):
   ```sh
   docker compose stop server
   ```
2. Add the PostgreSQL `COMPOSE_FILE` line above to `.env`, keeping your network mode. Keep the same Compose
   project and the `server-data` volume.
3. Start only PostgreSQL, do a dry run, then the real import, then the server:
   ```sh
   docker compose up -d --wait postgres
   docker compose run --rm --no-deps server import-sqlite --source /data/server.db --dry-run
   docker compose run --rm --no-deps server import-sqlite --source /data/server.db
   docker compose up -d server
   ```

> [!WARNING]
> Don't start the normal server on the empty PostgreSQL before importing. It fills the database with default
> roles and settings, and the import then refuses that database.

- The import must use the same server version as the SQLite database.
- The dry run checks the whole import and then rolls it back.
- The real import commits only if every table checks out. Only the final `Import committed` message means it
  finished.
- IDs, passwords, passkeys and files keep working. The SQLite file is only read and stays as it was.
- To go back before anyone has written new data: stop the server, remove the PostgreSQL line from `.env` and
  restore the backup. Changes made after switching can't be moved back to SQLite.

## Backups and restore

The PostgreSQL dump and `/data` must represent the same server state.
Stop `server` for the whole copy, leaving PostgreSQL running:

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
    docker compose exec -T postgres pg_dump -U flowrate -d flowrate -Fc \
        > "$backup_dir/postgres.dump"
    docker compose run --rm --no-deps -T --user 0 --entrypoint tar server \
        -czf - -C /data . > "$backup_dir/server-data.tar.gz"
    docker compose exec -T postgres pg_restore --list < "$backup_dir/postgres.dump" > /dev/null
    tar -tzf "$backup_dir/server-data.tar.gz" > /dev/null
    docker compose start server
    cd "$backup_dir"
    sha256sum config.tar.gz server-data.tar.gz postgres.dump images.txt > SHA256SUMS
    sha256sum -c SHA256SUMS
)
```

If a command fails after stopping the server, it stays stopped. Resolve the error and repeat the backup.
`pg_restore --list` checks that the dump's table of contents can be read; verifying restoration requires
another database. Keep a protected copy on another machine with the release tag or offline archive.

To restore on a clean machine, first restore configuration and `/data` using
[Updates and backups](Updates-and-Backups#restore-sqlite-and-files), but **do not start the server**.
In the same shell, set the backup path, start only PostgreSQL and load the dump:

```sh
backup_dir=/path/to/flowrate-backup-XXXXXXXX
cd /opt/flowrate
docker compose up -d --wait postgres
docker compose exec -T postgres pg_restore -U flowrate -d flowrate \
    --exit-on-error --no-owner --no-privileges < "$backup_dir/postgres.dump"
```

This assumes the empty `flowrate` database created by the container and the same PostgreSQL major version
(17 in the current Compose file). If it fails, do not start the server or repeat the import over partially
restored tables: prepare an empty database again first.

To replace an existing database, first make a separate backup of it, stop `server`, and finish restoring
`/data`. The following commands **delete the current `flowrate` database**;
run them only on the selected recovery machine with no other database connections:

```sh
docker compose up -d --wait postgres
docker compose exec -T postgres dropdb -U flowrate --if-exists flowrate
docker compose exec -T postgres createdb -U flowrate -O flowrate flowrate
docker compose exec -T postgres pg_restore -U flowrate -d flowrate \
    --exit-on-error --no-owner --no-privileges < "$backup_dir/postgres.dump"
```

After successfully restoring both database and files, run `docker compose up -d --wait`.
Check old accounts, messages and downloading an existing attachment, then chat and voice with a second
participant. Do not use `import-sqlite` to restore a PostgreSQL dump.

## Without Docker

Set these environment variables before starting the server:

```sh
export Database__Provider=PostgreSql
export Database__ConnectionString='Host=127.0.0.1;Port=5432;Database=flowrate;Username=flowrate;Password=replace-me'
```

The database user must be able to create and alter tables. The server applies migrations itself on start. The
import command is `dotnet Server.Asp.dll import-sqlite --source /path/to/server.db [--dry-run]`.
