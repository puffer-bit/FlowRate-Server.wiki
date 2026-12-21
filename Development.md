**English** · [Русский](Разработка)

# Development

Documentation for working on the code lives in the repository, next to the code it describes, so it changes
in the same pull requests.

| Topic | Where |
|---|---|
| Building, running, tests, repository layout | [`DEVELOPMENT.md`](https://github.com/puffer-bit/FlowRate-Server/blob/main/DEVELOPMENT.md) |
| Releasing, update and rollback checks | [`docs/releasing.md`](https://github.com/puffer-bit/FlowRate-Server/blob/main/docs/releasing.md) |
| Database projects, migrations, PostgreSQL tests, SQLite import internals | [`docs/postgresql.md`](https://github.com/puffer-bit/FlowRate-Server/blob/main/docs/postgresql.md) |
| Roles: protocol, panel API, server layout, adding a permission | [`docs/roles.md`](https://github.com/puffer-bit/FlowRate-Server/blob/main/docs/roles.md) |
| Login protocol: second stage, passkeys, security requests, devices | [`docs/authentication.md`](https://github.com/puffer-bit/FlowRate-Server/blob/main/docs/authentication.md) |
| Bans: services, storage, protocol | [`docs/moderation.md`](https://github.com/puffer-bit/FlowRate-Server/blob/main/docs/moderation.md) |
| Control panel (React) | [`src/Web/admin-panel/README.md`](https://github.com/puffer-bit/FlowRate-Server/blob/main/src/Web/admin-panel/README.md) |
| Protocol shared with the client | [FlowRate-Shared](https://github.com/puffer-bit/FlowRate-Shared) |

The links point to `main`, which is updated on releases. For work in progress, switch the branch in the
GitHub file view.

## Maintaining the wiki

Each English page has a Russian counterpart, linked at the top. Update both in the same working change:

1. Check commands, defaults, permissions and UI labels against the implementation of the target release.
2. Keep steps, examples, limitations and screenshot markers equivalent in both languages.
3. Update [Compatibility](Compatibility) when reviewing against another source revision; distinguish source
   review from checks performed on a running release.
4. Check relative page links, section anchors and navigation. Keep executable examples equivalent.
5. For backup or migration changes, test the procedure on disposable data before describing it as tested.

Keep the operational instructions here and implementation details in the repository documents.
Screenshot markers are text until an image of the corresponding interface is available.
