**English** · [Русский](Настройка)

# Configuration (`.env`)

The `.env` file lives next to `docker-compose.yml`: `/opt/flowrate/.env` after installation, or the
repository root for a source build. The installer creates it. For a manual setup, copy
[`.env.example`](https://github.com/puffer-bit/FlowRate-Server/blob/main/.env.example).

For a basic server, set `PUBLIC_IP` and leave everything else at its default.

| Variable | Default | What to set |
| --- | --- | --- |
| `PUBLIC_IP` | `127.0.0.1` (this machine only) | The address clients send media to, without a scheme or port. A public IP for internet access, the LAN IP for a home network. |
| `PUBLIC_HOST` | empty (uses `PUBLIC_IP`) | The domain or IP users connect to, without a scheme or port. Only used in the login links and QR codes of the [control panel](Control-Panel#devices-and-login-codes). |
| `RTC_LISTEN_IP` | empty (all interfaces) | The local address the SFU binds. Usually leave it empty; see [Network and ports](Network-and-Ports#rtc_listen_ip). Ignored in bridge mode. |
| `PANEL_LISTEN_IP` | `127.0.0.1` | Where the [control panel](Control-Panel) listens. Keep it for SSH access, or set a trusted LAN address. Open it wider only as described in [Certificates and domains](Certificates-and-Domains#opening-the-panel-to-the-network). |
| `PUSH_SERVICE_ACCOUNT_FILE` | empty | Name of a Firebase key file inside `secrets/`, e.g. `firebase-adminsdk.json`. Just the name, not a path. See [Push notifications](Push-Notifications). |
| `PUSH_RELAY_URL` | empty | URL of a push relay. Both push settings empty means no push notifications. |
| `PASSKEY_DOMAIN` | empty | Domain for passkey logins, e.g. `chat.example.com`. Empty turns passkeys off. See [Login and security](Login-and-Security#passkeys). |
| `SFU_GRPC_USERNAME`, `SFU_GRPC_PASSWORD` | empty | Optional password for the SFU's internal API. Set both or neither. See [SFU nodes](SFU-Nodes#sfu-password). |
| `POSTGRES_PASSWORD`, `POSTGRES_PORT` | empty, `5432` | Only with [PostgreSQL](PostgreSQL). |
| `COMPOSE_FILE` | not set | Extra Compose files for [bridge mode](Network-and-Ports#bridge-mode) and [PostgreSQL](PostgreSQL). |

Choose addresses using the [network scenarios](Network-and-Ports#choose-a-network-scenario).
When changing `PANEL_LISTEN_IP`, also check the SSH tunnel and container health check: the default check connects to `127.0.0.1:7114`.

## Applying changes

Run this from the same directory:

```sh
docker compose up -d
```

Compose recreates the containers whose settings changed, which can briefly interrupt calls.
`docker compose restart` does **not** pick up changes to `.env`.

## What is not in `.env`

Server name, connection password, user limits, welcome message, roles, chats and SFU assignments are set in
the [control panel](Control-Panel) and stored in the database.

SFU credentials are both: `.env` configures the SFU itself, and it fills the server's copy only on the very
first start. Later changes have to be made in the panel too.

A server started without Docker (`dotnet Server.Asp.dll`) does not read `.env`. It takes the same settings from
`appsettings.json` or environment variables.
