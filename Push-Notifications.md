**English** · [Русский](Push-уведомления)

# Push notifications

Push notifications let the Android client receive messages and calls while the app is closed. They are off
until you pick one of two delivery methods. Users in **Do not disturb** get no pushes.

| Method | When to use |
|---|---|
| **Firebase key** | You have your own Firebase project. The server sends to Firebase directly. |
| **Relay** | You don't have a key. Someone who does runs a relay, and your server sends through it. |

## Using the installer

```sh
sudo sh install.sh --fcm-key firebase-adminsdk.json        # Firebase key
sudo sh install.sh --push-relay https://relay.example.com  # relay
sudo sh install.sh --no-push                               # off
```

This works on later runs too. The installer copies the key into `secrets/` and updates `.env`.

To get a Firebase key: Firebase console → Project settings → Service accounts → Generate new private key.

## By hand

- **Firebase**: put the key into `secrets/firebase-adminsdk.json` (mode `644`) and set
  `PUSH_SERVICE_ACCOUNT_FILE=firebase-adminsdk.json`.
- **Relay**: set `PUSH_RELAY_URL=https://relay.example.com` and leave `PUSH_SERVICE_ACCOUNT_FILE` empty.

Then run `docker compose up -d`. If both are set, the key wins. Clear both to turn notifications off.

The key file is readable by the container, so allow only trusted users on the host and in `secrets/`.

## Through a proxy

Each coordinator can send its pushes through a SOCKS5 proxy: see [Proxy for outgoing requests](Control-Panel#proxy-for-outgoing-requests).

A relay can go through one too. Set it in the relay's configuration, `Relay` section (or the environment
variables `Relay__Proxy` and `Relay__ProxyMode`):

```json
"Relay": {
  "Proxy": "socks5://user:password@127.0.0.1:1080",
  "ProxyMode": "Fallback"
}
```

`ProxyMode` is `Off`, `Fallback` (only when Google can't be reached directly) or `Always`.
