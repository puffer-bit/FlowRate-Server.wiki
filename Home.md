**English** · [Русский](Главная)

# FlowRate Server

FlowRate is a self-hosted chat with voice, video and screen sharing. This wiki is for the person who runs
the server: how to install it, set it up and keep it running. The people who only connect to your server
need the [FlowRate Client](https://github.com/puffer-bit/FlowRate-Client) and the address you give them.

> [!WARNING]
> FlowRate is still under development. Expect bugs and breaking changes between versions.

> [!CAUTION]
> **End-to-end encryption is not implemented yet.** Messages, files and other chat content are not encrypted end-to-end. The server operator can read **any** message, including private chats and groups. Do not treat FlowRate as private from the server's administrator.

## Start here

1. **[Installation](Installation)**: one command on a Linux machine.
2. **[Network and ports](Network-and-Ports)**: what to open in the firewall and forward on the router.
3. **[Control panel](Control-Panel)**: name the server and make yourself an administrator.
4. Complete the [first connection check](Installation#first-connection-check): a message, a file and voice with a second participant.
5. Set up [backup and restore](Updates-and-Backups) before regular use.

## All pages

| Section | Pages |
|---|---|
| Setup | [Installation](Installation) · [Configuration (`.env`)](Configuration) · [Network and ports](Network-and-Ports) · [Control panel](Control-Panel) · [Certificates and domains](Certificates-and-Domains) |
| People and access | [Roles and permissions](Roles-and-Permissions) · [Login and security](Login-and-Security) · [Moderation](Moderation) |
| Optional features | [Push notifications](Push-Notifications) · [SFU nodes](SFU-Nodes) · [PostgreSQL](PostgreSQL) · [Web client](Web-Client) |
| Maintenance | [Updates and backups](Updates-and-Backups) · [Troubleshooting](Troubleshooting) · [Compatibility](Compatibility) |
| Code | [Development](Development) |

## How it fits together

```
 FlowRate clients ──── 26666/tcp ─────► server ──── 50051/tcp (gRPC) ───► SFU (mediasoup)
        │              chat, files,          │                                  ▲
        │              logins                └─ 7114/tcp: control panel         │
        │                                       (your browser, via SSH)         │
        └─────────────── 4433/tcp + udp: voice, video, screens ─────────────────┘
```

The installation runs two Docker containers: `server` and `mediasoup`. See [Compatibility](Compatibility) for the source versions used to review these instructions.

| Term | Meaning |
|---|---|
| **Server** | The main process. It holds the database and serves chats, files, logins and the control panel. |
| **Coordinator** | One FlowRate "server" as users see it: its own address, users, roles, chats and sessions. A single installation can run several of them, but one is usually enough. |
| **SFU** | The media service (mediasoup). It forwards voice, video and screen sharing between participants. |
| **Control panel** | A browser page for the administrator. It has its own administrators, and by default it listens only on localhost, so you reach it through SSH. |
| **Session** | A voice room. Roles determine management and admission permissions; creating a session grants no extra rights. |
