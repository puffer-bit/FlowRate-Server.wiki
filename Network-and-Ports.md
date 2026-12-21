**English** · [Русский](Сеть-и-порты)

# Network and ports

| Port | What | Who must reach it |
| --- | --- | --- |
| `26666/tcp` | Client connections: chat, logins, uploads and downloads | Your users |
| `4433/tcp` and `4433/udp` | Voice, video and screen sharing (WebRTC) | Your users, **both** TCP and UDP |
| `7114/tcp` | [Control panel](Control-Panel) | Only you, through SSH; localhost by default |
| `50051/tcp` | Server ↔ SFU | Nobody from outside; loopback only |

By default both containers use the host's network, so these ports must be free on the machine.

## Choose a network scenario

| Server location | `PUBLIC_IP` | Client address | What to open |
|---|---|---|---|
| VPS with a public IP | The VPS public IP | `<public-ip>:26666` | `26666/tcp`, `4433/tcp+udp` in the host and cloud firewalls |
| A machine behind a home router, reachable from the internet | The router public IP | `<public-ip>:26666` | The same host ports, forwarded to the server's LAN address |
| LAN only | The server LAN address | `<lan-ip>:26666` | The same ports for LAN access, without internet forwarding |

`PUBLIC_IP` tells clients where to send media. It does not change the coordinator address, open ports
or set up forwarding. The examples below use IPv4. Replace `203.0.113.5` and `192.168.1.50` with your addresses.

### VPS

Set `PUBLIC_IP=203.0.113.5` in `.env` and run `docker compose up -d`.
The installer offers to open client ports in an active ufw or firewalld. Configure the cloud firewall
(security group) separately. Do not expose panel port `7114` or local gRPC port `50051` to the internet.

### Server behind a home router

Give the server a fixed LAN address, for example `192.168.1.50`. Set the router's public IP in `.env`
and leave `RTC_LISTEN_IP` empty. Add these forwards:

| Incoming router port | LAN destination |
|---|---|
| `26666/tcp` | `192.168.1.50:26666/tcp` |
| `4433/tcp` | `192.168.1.50:4433/tcp` |
| `4433/udp` | `192.168.1.50:4433/udp` |

Test from another network, such as mobile internet. Access to the public address from the same LAN depends
on the router's NAT loopback support. With double NAT, both routers need forwarding; with ISP CGNAT,
forwarding on the home router alone is insufficient. You need an externally reachable address or another
connection through which participants can reach both the server and its media ports.

### LAN only

Set `PUBLIC_IP=192.168.1.50`, leave `RTC_LISTEN_IP` empty and run `docker compose up -d`.
Clients connect to `192.168.1.50:26666`. No router port forwarding is needed.
To reach the panel from another computer, use the SSH tunnel described on the
[Control panel](Control-Panel) page.

## If chat works but voice doesn't

It is almost always one of these:

- `PUBLIC_IP` is wrong: it is still `127.0.0.1`, or it is the LAN address while users come from the internet.
- `4433/udp` is closed or not forwarded. Without UDP, media falls back to TCP. Without both, there is no media at all.

## `RTC_LISTEN_IP`

Leave it empty in almost every setup, including when the public IP belongs to your router.

Set it to the public IP only when that IP is assigned to the server itself **and** clients also reach it over
another interface. The typical case is a server that is also the LAN router, with LAN clients connecting to the
public address. Bound to every address, the SFU would then answer UDP from the LAN address, clients would
drop those answers, and media would fall back to TCP.

## Bridge mode

Use bridge mode where containers can't share the host network, for example under Docker Desktop. Install with
`--network bridge`, or add this line to `.env` before starting:

```dotenv
COMPOSE_FILE=docker-compose.yml:docker-compose.bridge.yml
```

Plain `docker compose` commands then keep using both files. WebRTC goes through Docker NAT, so the host
firewall must allow forwarded traffic to the Docker bridge. `RTC_LISTEN_IP` is ignored.

## Outgoing connections

Link previews in messages are fetched by the server, so it needs outgoing HTTPS access to the sites people
link to. It never connects to private, loopback or link-local addresses, never to ports other than 80 and 443,
and it ignores proxy environment variables.
