**English** · [Русский](SFU-узлы)

# SFU nodes

The SFU (mediasoup) forwards voice, video and screen sharing. The installation runs one SFU next to the server,
the `local` node. That is enough for a typical server, so this page is optional.

## Several nodes

Additional SFUs on other machines are added in the [control panel](Control-Panel) under **SFU nodes**. Each
coordinator uses the nodes assigned to it in its settings.

- New voice sessions are spread over the connected nodes by session count, not by measured load.
- A healthy session stays on its node when another node is added or comes back.
- When a node drops, its sessions move to another assigned node. People stay in the session, but media pauses
  while clients reconnect.
- When no assigned node is available, sessions wait. People can still join and see a "waiting for server"
  status. Media starts on its own once a node is back.

## SFU password

The SFU's internal API (port `50051`) can require a username and password. For the local node, set both
`SFU_GRPC_USERNAME` and `SFU_GRPC_PASSWORD` in [`.env`](Configuration) and run `docker compose up -d`.

- Set both or neither. Setting only one stops the SFU from starting. The username can't contain `:`.
- On a **new** database, these values also go into the server's node settings. On an existing installation
  the server keeps its stored copy, so set the same values in the panel: **SFU nodes → Credentials → Edit**.
  **Connect without credentials** removes them.
- Changing credentials reconnects the node and can interrupt calls.

The password is sent in plain text. Keep the SFU on loopback or a trusted private network. For an untrusted
network, put a TLS-terminating HTTP/2 gRPC proxy in front of the SFU and tick **Use TLS** in the panel.
