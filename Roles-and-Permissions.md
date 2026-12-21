**English** · [Русский](Роли-и-права)

# Roles and permissions

Roles work like Discord roles. Each coordinator has its own. A role is a named set of permissions with a place
in the role order, and a user can have any number of roles. What a user may do is everything their roles
allow together with `@everyone`.

Roles are managed in the client (server settings → **Roles**, with the `ManageRoles` permission) or in the
[control panel](Control-Panel). Changes reach everyone at once, wherever they were made.

## Default roles

A new coordinator gets two roles:

| Role | Permissions |
|---|---|
| `@everyone` | `CreateSessions`, `ViewSessions`, `SendMessages`, `AttachFiles`, `JoinSessions`, `Speak`, `ShareVideo`, `PokeMembers` |
| `Admin` | `Administrator`. Nobody has it at first: assign it to yourself in the panel. |

These are the initial permissions of a new coordinator. Server management and viewing its settings require an appropriate role.

## Permissions

| Permission | Allows |
|---|---|
| `Administrator` | Everything. Role order still applies. |
| `ViewCoordinatorSettings` | View server settings and the user list, including users' IP addresses. |
| `ManageCoordinatorSettings` | Change server settings. |
| `ManageRoles` | Manage and assign roles below your highest role. |
| `CreateSessions` | Create sessions without extra rights in them. |
| `ManageSessions` | Change and delete sessions, arrange sessions and categories, and change session permissions. |
| `KickMembers` | Kick from voice sessions. |
| `BanMembers` | Ban accounts and IP addresses, freeze and reinstate accounts. |
| `ApproveMembers` | Admit or reject users waiting to enter a session. |
| `ManageMessages` | Delete other users' messages. |
| `ManageUsers` | Change other users' names and avatars. |
| `ViewSessions` | See server channels, subject to session permissions. |
| `SendMessages` | Send messages, edit and delete your own. |
| `AttachFiles` | Attach files and images. |
| `JoinSessions` | Join voice sessions. |
| `Speak` | Send voice. |
| `ShareVideo` | Send video and share the screen. |
| `PokeMembers` | Send an attention signal to session participants. |
| `MoveMembers` | Move participants between voice sessions past capacity and approval; join a full session yourself while still requiring approval. |
| `ManageBots` | Create, list and delete [bots](#bots) and give them new login codes. |

The client hides unavailable actions. Hierarchy rules still apply to actions on users.

## Role order

A role only manages what is below it:

- You can edit, move, delete, assign or remove only roles **strictly below** your highest role.
- You can't give a role a permission you don't have yourself.
- You can act on a user (kick, ban, rename, change roles) only if their highest role is strictly below yours.
  This applies to administrators too: two users with the same highest role can't act on each other.
- Up to 100 roles per coordinator.

## Permissions in individual sessions

Sessions have no host or owner. Management requires `ManageSessions`, kicking requires `KickMembers`,
and admitting waiting users requires `ApproveMembers`. The creator does not receive these automatically.

For one session, a role can allow or deny `ViewSessions`, `SendMessages`, `AttachFiles`, `JoinSessions`,
`Speak`, `ShareVideo`, `PokeMembers` and `ManageMessages`. Configure overrides in the client's session
permissions window; changing them requires `ManageSessions`.

The `@everyone` override applies first, then the combined overrides of the user's other roles.
Among those other roles, an allow takes precedence over a deny. Overrides do not restrict `Administrator`.
Viewing channels also requires coordinator-wide `ViewSessions`: a session-level allow alone is insufficient.

For example, to hide one channel from ordinary members, deny `ViewSessions` for `@everyone` in that channel
and allow it for the channel's member role. That role must still have coordinator-wide viewing permission.
To give users access only to direct chats and groups, remove coordinator-wide `ViewSessions` from `@everyone`
and do not grant it through their other roles. Direct chats, groups and their calls use membership rather than this permission.

> Screenshot: add the session permissions window with a selected role and its allow/deny settings.

## Bots

A bot is an account for a program, such as a music bot. Users with `ManageBots` create bots in the client:
server settings → **User settings** → **Bots** → **Create bot**. The app shows the bot's login code once; the bot
logs in with it a single time within a day and keeps its own device key after that. **New code** logs the bot out
and replaces its code; **Delete** removes the bot, its messages stay.

- What a bot may do comes from its roles, like any user. Deleting a bot follows the [role order](#role-order).
- **Bots** in the same settings page (**Max bots** in the panel) limits how many bots may exist: 5 by default,
  `0` allows none. Bots are counted apart from users and don't take places in the online limit.
- A **debug bot**, for testing, is marked apart and not counted in the bot limit.
- Bots are marked with a robot badge. They can't use security settings, add devices, receive push notifications
  or manage other bots.

## What admins can't see

Personal chats and groups belong only to their participants. Administrator permissions don't give access to
other people's private conversations or their attachments.

Request and API details are in the repository: [`docs/roles.md`](https://github.com/puffer-bit/FlowRate-Server/blob/main/docs/roles.md).
