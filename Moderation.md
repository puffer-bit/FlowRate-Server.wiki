**English** · [Русский](Модерация)

# Moderation

## Kicks

Users with `KickMembers` can kick lower-ranked participants from a voice session.
A kick removes a participant only from that session and does not prevent rejoining.
Creating a session grants no kicking or banning permissions.

## Bans

Bans cover the whole coordinator; there are no per-session bans. Banning requires the `BanMembers` permission
and works only on users ranked below you (see [Roles and permissions](Roles-and-Permissions)). Session creators
do not receive it automatically.

| Ban | Effect |
|---|---|
| **Account** | Disconnects every device of the account and blocks logins. It doesn't block the IP address. |
| **IP address** | Disconnects and blocks every connection from that address, logged in or not, including file downloads. It doesn't ban the account if it connects from somewhere else. |

When banning you can:

- add a reason (up to 1000 characters). The banned user sees it, and their client stops reconnecting;
- make the ban permanent or set when it ends. An expired ban stops working immediately;
- for an IP ban, use the account's last known address or enter one.

Active bans are listed in the client (server settings → **Users**) and in the panel (the coordinator → **Global bans**). Both can lift a
ban. The panel can show bans while the coordinator is stopped, but changes need it running.

Banned users stay visible in member lists with a ban mark. A ban never bypasses the account's password,
code or passkey: when it ends, the user still has to log in normally.

How bans are implemented is described in the repository: [`docs/moderation.md`](https://github.com/puffer-bit/FlowRate-Server/blob/main/docs/moderation.md).
