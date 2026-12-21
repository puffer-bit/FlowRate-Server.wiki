**English** · [Русский](Решение-проблем)

# Troubleshooting

Start with the logs, from the installation directory:

```sh
cd /opt/flowrate
docker compose ps -a
docker compose logs --tail 100 server mediasoup
```

| Symptom | What to check |
| --- | --- |
| A user lost every device and the recovery phrase | Give them a login code: panel → Roles → Users → Login → Give out a login code. See [Login and security](Login-and-Security#when-a-user-lost-everything). |
| The app says the device is no longer one of the account | It was removed, went unused 90 days, or its key is gone (for example a reset keyring or a restored phone backup). Log in again in the connect window. |
| Compose says `set PUBLIC_IP` | `.env` must be next to `docker-compose.yml` with `PUBLIC_IP` set, and Compose must run from that directory. |
| A container exits or stays unhealthy | The logs above. Check that the [ports](Network-and-Ports) are free and that a configured Firebase key exists and is readable. |
| The client can't connect | Use the server's reachable IP and coordinator port (`26666`). Check that the coordinator is running in the panel, the TCP firewall rule and router forwarding. |
| Chat works, voice or video doesn't | `PUBLIC_IP`, **both** TCP and UDP `4433`, router forwarding, and that the `local` SFU node is connected and assigned in the panel. See [Network and ports](Network-and-Ports#if-chat-works-but-voice-doesnt). |
| Voice works but only over TCP | `4433/udp` is blocked, or see [`RTC_LISTEN_IP`](Network-and-Ports#rtc_listen_ip). |
| The panel doesn't open | The SSH tunnel must stay running. Use `https://localhost:7114/`, accept the certificate warning, and check that local port `7114` isn't taken. |
| The SFU stopped connecting after changing its password | Set both credentials in `.env` **and** the same ones on the node in the panel. See [SFU nodes](SFU-Nodes#sfu-password). |
| A change in `.env` has no effect | Run `docker compose up -d`; `restart` doesn't reread `.env`. Settings stored in the database are changed in the [panel](Control-Panel). |
| Passkeys can't be added in the panel | Open the panel by the `PASSKEY_DOMAIN` domain, not `localhost`. See [Login and security](Login-and-Security#passkeys). |
| Link previews don't appear | The server needs outgoing HTTPS. See [Network and ports](Network-and-Ports#outgoing-connections). |

## A container does not start or stays unhealthy

First validate configuration without printing its values, then inspect states and recent messages:

```sh
cd /opt/flowrate
docker compose config --quiet
docker compose ps -a
docker compose logs --tail 100 server mediasoup
sudo ss -lntup | grep -E ':(26666|4433|7114|50051)\b'
```

An error from `config --quiet` concerns the Compose files, `.env` or missing required settings.
For **Exited**, check the cause in the logs; **unhealthy** means a health check is failing.
In the default host mode, a port occupied by another process prevents startup.

The `server` check connects to `127.0.0.1:7114` and `127.0.0.1:26666`. If you changed the coordinator port
or panel address so these endpoints no longer listen, update the Compose health check too.
The `mediasoup` check tests gRPC port `50051`, not voice delivery to clients.

## The client cannot connect

On the client machine with `curl` installed, check the coordinator port, replacing the server address:

```sh
curl -k --connect-timeout 5 --max-time 10 -o /dev/null -w '%{http_code}\n' https://SERVER_IP:26666/
```

An HTTP response, including `404`, confirms a TLS connection reached an HTTP service at that address.
It does not test FlowRate login. `Connection refused` usually means nothing is listening or the connection
is rejected; a timeout calls for checking routing, firewalls and forwarding. A protocol error in the client
itself is covered on [Compatibility](Compatibility).

Here `-k` permits a reachability check with a self-signed certificate; do not use this command to send
passwords or login codes.

## Chat works but voice does not

1. Check `PUBLIC_IP` in your `.env` against the [network scenario](Network-and-Ports#choose-a-network-scenario).
2. In the panel, open **SFU nodes**: the node must be connected. Under **Coordinators → the coordinator → Settings → SFU nodes**,
   assign it to the intended coordinator. A session marked **waiting for SFU node** has no available node.
3. In host mode, use `ss` to confirm `4433` listens on both TCP and UDP. In bridge mode,
   check both published ports with `docker compose ps` and forwarding rules to the Docker bridge.
4. Check cloud firewall and router rules. A successful TCP port check does not establish that UDP works.
5. Repeat the test with two participants, one from another network.
   If media works only over TCP, check UDP and [`RTC_LISTEN_IP`](Network-and-Ports#rtc_listen_ip).

If media is received but a particular user cannot speak or send video, check their microphone and
[permissions](Roles-and-Permissions), including session overrides.

## The panel does not open

On the server, run:

```sh
curl -k --connect-timeout 5 --max-time 10 -o /dev/null -w '%{http_code}\n' https://127.0.0.1:7114/
```

If the local request receives an HTTP response, check the SSH tunnel on your computer.
If the local port is occupied, use another one:

```sh
ssh -N -o ExitOnForwardFailure=yes -L 17114:127.0.0.1:7114 user@server
```

Open `https://localhost:17114/` and leave SSH running. If you changed `PANEL_LISTEN_IP`, the tunnel destination
must match the panel address on the server. Do not expose the panel to the internet to test it.

## What to include in a bug report

Include the server and client versions, OS, host or bridge mode, network type, reproduction steps and the
error time. Attach container states and the relevant log excerpt.
Do not publish `.env`, `secrets/`, a database dump or the full `docker compose config` output:
they may contain passwords, keys and connection strings. Check logs for personal data before sharing them.
