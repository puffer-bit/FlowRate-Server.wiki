[English](PostgreSQL) · **Русский**

# PostgreSQL

По умолчанию сервер использует SQLite, и для компании друзей этого достаточно. PostgreSQL — по желанию.
Загруженные файлы и сертификаты в любом случае лежат в томе `server-data`.

## Новая установка с PostgreSQL

В [`.env`](Настройка) задайте `POSTGRES_PASSWORD` и добавьте одну строку. Для обычной сети хоста:

```dotenv
COMPOSE_FILE=docker-compose.yml:docker-compose.postgresql.yml
```

Для [режима bridge](Сеть-и-порты#режим-bridge):

```dotenv
COMPOSE_FILE=docker-compose.yml:docker-compose.bridge.yml:docker-compose.postgresql.yml:docker-compose.postgresql.bridge.yml
```

Затем `docker compose up -d`. PostgreSQL 17 запустится в отдельном контейнере, данные будут в томе
`postgres-data`. В режиме хоста база слушает только `127.0.0.1:${POSTGRES_PORT}`, в режиме bridge порт наружу
не публикуется. Установщик сохраняет этот выбор при обновлениях.

- Если в пароле есть `$`, возьмите его в одинарные кавычки.
- `POSTGRES_PASSWORD` используется только при создании тома. Чтобы сменить пароль позже, сначала поменяйте его
  пользователю внутри PostgreSQL.

## Перенос существующего сервера с SQLite

Переключение на PostgreSQL **не** переносит данные. Для этого есть отдельная команда импорта.

1. Остановите сервер и сделайте бэкап `server-data` вместе с `.env` и `secrets/` (см. [Обновления и бэкапы](Обновления-и-бэкапы)):
   ```sh
   docker compose stop server
   ```
2. Добавьте в `.env` строку `COMPOSE_FILE` для PostgreSQL (выше), сохранив свой сетевой режим. Проект Compose
   и том `server-data` оставьте прежними.
3. Запустите только PostgreSQL, сделайте пробный прогон, затем настоящий импорт, затем сервер:
   ```sh
   docker compose up -d --wait postgres
   docker compose run --rm --no-deps server import-sqlite --source /data/server.db --dry-run
   docker compose run --rm --no-deps server import-sqlite --source /data/server.db
   docker compose up -d server
   ```

> [!WARNING]
> Не запускайте обычный сервер на пустом PostgreSQL до импорта. Он заполнит базу ролями и настройками по
> умолчанию, и импорт откажется работать с такой базой.

- Версия сервера при импорте должна совпадать с той, что работала с базой SQLite.
- Пробный прогон проверяет весь импорт и откатывает его.
- Настоящий импорт сохраняет данные, только если все таблицы прошли проверку. Импорт закончен, только когда
  появилось итоговое сообщение `Import committed`.
- Идентификаторы, пароли, ключи доступа и файлы продолжают работать. Файл SQLite только читается и не меняется.
- Вернуться назад, пока никто не успел ничего написать: остановите сервер, уберите строку PostgreSQL из `.env`
  и восстановите бэкап. Изменения, сделанные уже на PostgreSQL, обратно в SQLite не переносятся.

## Бэкапы и восстановление

Дамп PostgreSQL и содержимое `/data` должны относиться к одному состоянию сервера.
Остановите `server` на всё время копирования, а PostgreSQL оставьте работающим:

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

При ошибке после остановки сервер остаётся остановленным. Исправьте причину и повторите бэкап.
`pg_restore --list` проверяет чтение оглавления дампа; проверка восстановления требует отдельной базы.
Сохраните защищённую копию на другой машине вместе с тегом релиза или офлайн-архивом.

Для восстановления на чистой машине сначала восстановите настройки и `/data` по странице
[Обновления и бэкапы](Обновления-и-бэкапы#восстановление-sqlite-и-файлов), но **не запускайте сервер**.
В той же оболочке задайте путь к бэкапу, поднимите только PostgreSQL и загрузите дамп:

```sh
backup_dir=/path/to/flowrate-backup-XXXXXXXX
cd /opt/flowrate
docker compose up -d --wait postgres
docker compose exec -T postgres pg_restore -U flowrate -d flowrate \
    --exit-on-error --no-owner --no-privileges < "$backup_dir/postgres.dump"
```

Команда рассчитана на пустую базу `flowrate`, созданную контейнером, и ту же основную версию PostgreSQL
(в текущем Compose — 17). При ошибке не запускайте сервер и не повторяйте импорт поверх частично
восстановленных таблиц: сначала подготовьте пустую базу заново.

Для восстановления поверх существующей базы сначала сохраните её отдельный бэкап, остановите `server`
и завершите восстановление `/data`. Следующие команды **удаляют текущую базу `flowrate`**;
выполняйте их только на выбранной машине восстановления без других подключений к базе:

```sh
docker compose up -d --wait postgres
docker compose exec -T postgres dropdb -U flowrate --if-exists flowrate
docker compose exec -T postgres createdb -U flowrate -O flowrate flowrate
docker compose exec -T postgres pg_restore -U flowrate -d flowrate \
    --exit-on-error --no-owner --no-privileges < "$backup_dir/postgres.dump"
```

После успешного восстановления базы и файлов запустите `docker compose up -d --wait`.
Проверьте старые учётные записи, сообщения и скачивание сохранённого вложения, затем чат и голос
со вторым участником. Не запускайте `import-sqlite` для восстановления дампа PostgreSQL.

## Без Docker

Перед запуском сервера задайте переменные окружения:

```sh
export Database__Provider=PostgreSql
export Database__ConnectionString='Host=127.0.0.1;Port=5432;Database=flowrate;Username=flowrate;Password=replace-me'
```

Пользователю базы нужны права создавать и менять таблицы. Миграции сервер применяет сам при запуске. Команда
импорта: `dotnet Server.Asp.dll import-sqlite --source /path/to/server.db [--dry-run]`.
