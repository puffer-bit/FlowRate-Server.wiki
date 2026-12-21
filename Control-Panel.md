**English** · [Русский](Панель-управления)

# Control panel

The control panel is a browser page for managing the server: coordinators, SFU nodes, settings, roles,
users and bans.

> [!CAUTION]
> The panel has its own administrators, but it can change everything on the server. It listens only on
> `127.0.0.1` by default. Keep it that way, or limit it to a trusted LAN. Before opening it wider, follow
> [Certificates and domains](Certificates-and-Domains#opening-the-panel-to-the-network).

## Opening it

On your own computer, open an SSH tunnel to the server and leave it running:

```sh
ssh -N -o ExitOnForwardFailure=yes -L 7114:127.0.0.1:7114 user@server
```

Then open **https://localhost:7114/**. The certificate is self-signed, so the browser shows a warning the
first time. If the server runs on the same computer, open the URL directly without a tunnel.

To reach the panel from a trusted LAN instead, set `PANEL_LISTEN_IP` in [`.env`](Configuration) to the
server's LAN address and run `docker compose up -d`.
To open it to the internet, with a real certificate and one-time codes, see [Certificates and domains](Certificates-and-Domains#opening-the-panel-to-the-network).

## First login

The panel has its own administrators, separate from coordinator users and roles. On the first start with no
administrator, the server writes a **setup code** to its log (it changes on every start):

```sh
docker compose logs server | grep -i "setup code"
```

Open the panel, enter the code, choose a username (3–32 characters) and a password (at least 10), and you are
signed in as the first administrator. More administrators and the **Require one-time codes** switch are on the
**Administrators** page. A session ends after 7 days without use, or 30 days at most.

If every administrator is lost, run `docker compose run --rm --no-deps server reset-panel-accounts --yes`, then
start the server and create a new administrator with the code from the log. Coordinators and their users are not touched.

## First setup

1. **SFU nodes**: check that the `local` node is connected.
2. **Coordinators** → open the default coordinator → **Settings** in the side menu. **General** has the name
   and the message of the day; **Users & access** has the user limits (64 online and 256 registered at first),
   the bot limit, the server password and the allowed IPs; **Media & uploads** has the file limits. Save.
3. Connect from a client once, so your account exists on the server.
4. **Users** in the side menu of the coordinator: give your account the `Admin` role.
   From then on you can manage the server from the client too. See [Roles and permissions](Roles-and-Permissions).

### Give yourself Admin

On the **Users** page of the coordinator, find the account you just connected with (search by name or `#id`)
and click it. In the panel that opens, under **Roles**, tick `Admin`: the change is saved immediately. If the row is missing, check that this is the same
coordinator the client connected to. Confirm the username before assigning the role.

> Screenshot: add the user panel on the Users page with Admin ticked for your own account.

### Check the SFU assignment

Open **Coordinators → the coordinator → Settings → SFU nodes**. The `local` node must be selected,
and its status must show a connection. Save the settings if you changed the assignment.

> Screenshot: add Settings → SFU nodes with the connected local node selected.

## Devices and login codes

**Users** of the coordinator → click a user → **Login & devices** shows:

- **Devices** — every device of the account: platform, app version, how and when it was added, the last login and
  address, and whether it is online. **Remove** logs a lost or stolen device out; it has to be added again.
- **Give out a login code** — for a user who lost every device and the recovery phrase and has no password. The code
  is shown once, adds one device and works for 15 minutes; codes given before stop working. Give it to the user
  yourself. They enter it in the connect window: **Log in to an existing account… → Login code**.
  With the code the panel shows a login link and its QR code: opened or scanned on the new device, it fills in the
  server and the code. The link uses `PUBLIC_HOST`, else `PUBLIC_IP` from [`.env`](Configuration); without them,
  and with the panel opened on `localhost` through a tunnel, only the code is shown.
- The password, one-time codes and passkeys of the user, to set up or take away.

See [Login and security](Login-and-Security).

> Screenshot: add the Login window with Devices and Give out a login code; omit active codes and personal data.

## Coordinator address and port

`0.0.0.0` means "listen on all interfaces". Clients still connect by the machine's real IP or domain.

Changing the listen address or port restarts the coordinator and disconnects its users. After changing the
port, update the firewall and router as well. In bridge mode, also update the Compose port mapping. The
built-in health check expects `26666`.

## Proxy for outgoing requests

**Settings → Proxy** gives each coordinator a SOCKS5 proxy for its outgoing requests, for when a site or Google
can't be reached from the server directly. FlowRate only speaks SOCKS5 to it: whatever is behind it, such as a
VLESS or Hysteria2 outbound of sing-box or Xray, you set up on the server yourself.

- **Proxy host / port**: where the SOCKS5 inbound listens. With the default Compose setup (host network) that is
  `127.0.0.1` and its port. In bridge mode the server runs in its own network: put the proxy into the same Compose
  project and use its service name, or make it listen on the Docker bridge address of the host.
- **Username / password**: only if the inbound wants them. The password is never shown again.
- **Through the proxy**, for each service:
  - **Straight**: never.
  - **When unreachable**: straight first; when the host gives no connection, breaks the TLS handshake or answers
    451, the request goes through the proxy, and so does that host for the next hour.
  - **Always**: every request.

| Service | What goes through the proxy |
|---|---|
| Link previews | Pages and images fetched for previews of links in messages. |
| Push notifications to FCM | Pushes when the server has its own Firebase key. |
| Push notifications to the relay | Pushes when the server sends through a relay. |

Only the push row that matches the server's [push setup](Push-Notifications) is active. **Make link previews**
turns previews off for the coordinator altogether.

**The proxy looks up host names** applies to link previews. By default the server looks up the site itself, checks
that the address is public and asks the proxy for exactly that address. Where the local DNS gives wrong answers
for blocked sites, turn it on: the proxy then gets the name and looks it up. The address is no longer checked, so
the proxy must not be able to reach your home or server networks.

**Try** next to each service checks it with the values on the page, saved or not: it fetches a page as a preview
would (set the address below the table) or reaches the push hosts without sending anything, and says which way it
went and why it failed. Saved changes apply to the next request, without a restart.

## More coordinators

One installation can run several independent coordinators, each with its own users, roles and chats:
**Coordinators → Create coordinator**. Each needs its own free port (open it like `26666`) and at least one
assigned SFU node, otherwise its voice sessions can't start. The default limit is 4 coordinators.

If a new coordinator fails to start, for example because the port is taken, it shows up as **Failed**. Fix
its settings and save to retry. The others keep running.
