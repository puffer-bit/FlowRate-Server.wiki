**English** · [Русский](Установка)

# Installation

You need:

- a Linux machine, x64 or arm64, with SSH access;
- an IP address your users can reach: a public one for the internet, or the LAN address for a home network;
- free ports `26666`, `4433`, `7114` and `50051` (see [Network and ports](Network-and-Ports)).

You don't need to install a database separately. SQLite is built in, and [PostgreSQL](PostgreSQL) is optional.

## Install a release

Run this on the machine that will host FlowRate. It installs the newest pre-release:

```sh
curl -fsSL "$(curl -fsSL https://api.github.com/repos/puffer-bit/FlowRate-Server/releases \
    | grep -o 'https://[^"]*/releases/download/[^"]*/install.sh' | head -n 1)" | sudo sh
```

To install a particular [release](https://github.com/puffer-bit/FlowRate-Server/releases), use its tag:

```sh
curl -fsSL https://github.com/puffer-bit/FlowRate-Server/releases/download/<tag>/install.sh | sudo sh
```

The installer:

1. Offers to install Docker if it is missing. The Docker Compose plugin is needed too.
2. Creates `/opt/flowrate` with the Compose files, `.env` and `secrets/`.
3. Detects the public IP and asks you to confirm it. For a LAN-only server, enter the machine's LAN IP.
4. Asks about [push notifications](Push-Notifications). Leave the answer empty to keep them off.
5. Downloads the images, offers to open the client ports in an active ufw or firewalld, and starts both containers.

### Installer options

Pass options after `sh -s --` when piping, or directly to `sh install.sh`:

```sh
curl -fsSL https://github.com/puffer-bit/FlowRate-Server/releases/download/<tag>/install.sh \
    | sudo sh -s -- --public-ip 203.0.113.5 --no-push
```

| Option | Effect |
|---|---|
| `--public-ip IP` | Use this address instead of asking. |
| `--no-push` | Push notifications off. |
| `--fcm-key FILE` | Push notifications straight to Firebase with this key (see [Push notifications](Push-Notifications)). |
| `--push-relay URL` | Push notifications through a relay. |
| `--network bridge` | Bridge networking instead of the host network (see [Network and ports](Network-and-Ports#bridge-mode)). |
| `--dir DIR` | Another install directory instead of `/opt/flowrate`. |
| `--version TAG` | Another release than the newest one (online installer only). |
| `-y` | Ask nothing; use detected and default values. |

`203.0.113.5` is an example; use your own IP.

### Without access to ghcr.io

Each release also ships an archive with the images. Unpack it and run the installer from its folder:

```sh
tar -xzf FlowRateServer-*.tar.gz && cd FlowRateServer-*/
sudo sh install.sh
```

## Build from source instead

With Git, Docker and the Docker Compose plugin installed:

```sh
git clone --recurse-submodules https://github.com/puffer-bit/FlowRate-Server.git
cd FlowRate-Server
cp .env.example .env
mkdir -p secrets
```

Set `PUBLIC_IP` in `.env` (see [Configuration](Configuration)), then build and start:

```sh
docker compose up -d --build
```

For an existing checkout, run `git submodule update --init --recursive` before building.

## Check the first start

Run Compose commands from the installation directory: `/opt/flowrate`, or the repository root for a source
build. Add `sudo` if your account needs it.

```sh
cd /opt/flowrate
docker compose ps
docker compose logs --tail 100 server mediasoup
```

Both services should become `healthy`. This line in the server log means the server reached the SFU:

```
Connection with SFU node <id> is up.
```

On the first start the server creates its database, a self-signed certificate for the panel, a local SFU
node and a default coordinator on `0.0.0.0:26666`.

## First connection check

1. Set up [network and ports](Network-and-Ports) for your scenario: VPS, home router or LAN.
2. Open the [control panel](Control-Panel) through SSH. The coordinator should be **Online**,
   and the `local` SFU node should be connected and assigned to that coordinator.
3. Connect a client to `<server-ip>:26666`, then give your account the `Admin` role in the panel.
   Check that server settings are available in the client. `127.0.0.1` only works for a client on the server machine.
4. Connect a second participant. Send a message and a small file: the other participant should see
   the message and be able to download the file.
5. Create a voice session and join with both participants. Check audio in both directions.
   To test internet access, one participant should connect from another network.
6. Share a screen from a desktop client: the other participant should see it.
   Android can watch shared screens and send its camera; screen sharing starts from a desktop client.

`healthy` confirms the container's checked ports respond. It does not test internet access,
user permissions or media delivery. If a step fails, see [Troubleshooting](Troubleshooting).

## After the first start

Make the [first backup](Updates-and-Backups) and verify restoration on a separate installation.
Before updating, check [version compatibility](Compatibility).
