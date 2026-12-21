**English** · [Русский](Совместимость)

# Versions and compatibility

## Scope of these instructions

These pages were checked against the local server source on 9 December 2026: server version `0.5.2`
(development builds), commit `7064875`, and Shared commit `5669e96`. This is a source review, not a claim that
every deployment scenario was tested on a released build. For a different release, check its release notes
and the files shipped with its installer.

The server and client have separate version numbers. Matching their application versions is not required;
the client must use a protocol the server supports.

| Component | Source reviewed | Protocol |
|---|---|---|
| Server | `0.5.2`, commit `7064875` | Current `4`, minimum supported `4` |
| Client | `0.8.2`, commit `a294b92`, Shared `5669e96` | Current `4`; for other builds, check the release notes and their Shared definitions |

The server refuses a client with a protocol below its minimum (`426 Upgrade Required`), so clients older than
protocol 4 must be updated. The protocol changed during testing: pre-releases may have announced the same number
with a different message schema. A matching number alone does not establish compatibility with those builds.
Use a client and server release intended to work together.

## Before updating

1. Read the server and client release notes, including database and protocol changes.
2. Record the running images with `docker compose images` and keep the current release tag or offline archive.
   For a source build, also record `git rev-parse HEAD` and `git submodule status`.
3. Make a complete [backup](Updates-and-Backups), including uploaded files and configuration.
4. Arrange a maintenance window: restarting the server interrupts connections and calls.
5. After updating, repeat the [first connection check](Installation#first-connection-check) with the intended client.

## When a client reports a protocol mismatch

Check the installed client and server releases before changing network settings. A mismatch means the
connection reached the server but the protocol was rejected. Use a compatible client or update the server
and clients together. Restoring an old server after a database upgrade also requires its matching backup.

The protocol source is in
[`ProtocolVersion.cs`](https://github.com/puffer-bit/FlowRate-Shared/blob/5669e96/Shared.Core/Protocol/ProtocolVersion.cs).
For the exact definitions of a release, use the Shared commit referenced by that server release.
