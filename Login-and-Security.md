**English** · [Русский](Вход-и-безопасность)

# Login and security

An account is a set of **devices**. Every device has a key of its own, made on the device: the app keeps it in the
system keyring (Windows: in the TPM when the computer has one; Android: in the Keystore), the server only knows its
public part. A device logs in by signing a one-time challenge, so a copy of the server database, or of the app's data
folder on a computer with a keyring, logs nobody in.

## What a user has

| What | What it is for |
|---|---|
| **Devices** | Log in on their own, every time the app starts. A device ends after 90 days without connecting (a temporary one after a day), or when it is removed. Time online counts as use. |
| **Recovery phrase** | 24 words made when the account is registered. The phrase **alone** adds a device to the account, one-time codes or not: it is what brings the account back when every device is lost. The server never sees it. |
| **Password** | 8–128 characters, stored as a hash. Together with one-time codes it lets the user add a device by username. |
| **One-time codes** | 6-digit codes from an authenticator app (TOTP). |
| **Passkeys** | A security key, or a passkey on a phone or computer, confirmed with a PIN or biometrics. |

The **server password**, when the server has one, is asked at every login. The app can remember it (in the system
keyring, never in its database).

## Registering

**New account** in the connect window registers at once, without any question: the server gives the user a generated
name, which they can change later. The app then shows the **recovery phrase** and asks to save it. Until the user
confirms, the phrase waits in the system keyring and the app asks again at every start.

## Logging in on a new device

**Log in to an existing account…** in the connect window offers four ways:

| Way | What the user needs |
|---|---|
| **Username** | The password and/or one-time code of the account. An account without them cannot be logged in to by username. |
| **Recovery phrase** | The 24 words. Enough on its own. |
| **From another device** | A device where they are logged in. The new device shows a code and a QR code; on the other device: **Security → Add a device**, enter the code, check what it says and approve. The code works for 5 minutes. |
| **Login code** | A one-time code from the administrator (see below). |

**Do not remember this device** makes a temporary device, for someone else's computer: nothing is saved there, and it
logs out when the app closes (or ends by itself after a day).

Every time a device is added, the user's other connected devices ask **"Was it you?"**. **No** removes the new device
and opens Security to make a new recovery phrase, which whoever added it may know.

## Security in the app

The server menu (click the server name) → **Security**. The window has three parts:

- **Devices** — every device of the account, how and when it was added, the last login and address. Remove one, or
  all others; **Add a device** approves a new one by its code.
- **Logging in by username** — the password, one-time codes and passkeys. Changes ask for the current password and
  code, so an open session alone cannot lock the owner out.
- **Recovery phrase** — show it (only when it is kept on this device) or make a new one. A new phrase replaces the old
  one; the devices stay logged in. Changing it asks for the current password and code, if the user has them.

**Log out on this device**, at the bottom of the window, removes this device from the account.

## Backups and sync between computers

Settings → **Profiles, servers and security** → an account → **Export encrypted backup…** writes a file with the
server, the user's private notes about people and the muted chats — never passwords nor device keys. Only the recovery
phrase of the account opens it; **Restore from a backup…** puts it back on another device.

**Choose a sync folder…** does the same by itself: pick a folder a cloud or Syncthing keeps in step between the
computers, and at every connect each device leaves its encrypted backup there and takes what the others left. Nothing
is deleted or overwritten. The server is not involved.

## When a user lost everything

When a user lost every device **and** the recovery phrase, and has no password, the administrator gives them a
**login code** in the [control panel](Control-Panel): **Roles → Users → Login → Give out a login code**. It is shown
once, adds one device, and works for 15 minutes. Give it to the user yourself; codes given before stop working.
The panel also shows a login link and its QR code: opened on the new device, it fills in the server and the code
(see [Control panel](Control-Panel#devices-and-login-codes)).

In the same place the administrator sees and removes the user's devices, and removes the password, codes and passkeys
of a user who lost the device with the authenticator app.

> Screenshot: add the connection window with Login code selected and no active code entered.

## How logging in is protected

- Every login is checked against bans first; a banned user is refused before anything else.
- A wrong signature, phrase, code or password closes the connection. The second step of a login by username allows
  three tries within two minutes. Login attempts count against the per-IP login rate limit, which stops codes from
  being guessed.
- The server keeps only public keys and hashes: device keys, the hash of the recovery key, hashes of passwords and
  login codes.
- Names are compared ignoring case, so `Alice` and `alice` cannot both exist.

## Passkeys

Passkeys are off until the server has a domain, because every passkey belongs to a domain.

1. Choose the domain users reach the server by, for example `chat.example.com`, and set up its DNS.
2. Set `PASSKEY_DOMAIN=chat.example.com` in [`.env`](Configuration) and run `docker compose up -d`.
3. To add passkeys through the panel, it must be opened **by that domain**, not by `localhost`. Through an SSH
   tunnel, map the domain to `127.0.0.1` in your computer's hosts file and open `https://chat.example.com:7114/`.

> [!WARNING]
> Changing `PASSKEY_DOMAIN` later makes every registered passkey unusable. The apps do not log in with passkeys yet;
> a user who has passkeys alone logs in with the recovery phrase, another device or a login code.

## Several devices

- A user can be online from up to **5** devices at once. The 6th connection is refused, and the others stay
  connected.
- The online-user limit counts people, not devices.
- In a voice session a user takes part from one device. Joining from another device moves them there, and
  the first device is disconnected from the session.
- Banning or deleting a user disconnects all their devices.

## Known gaps

One-time code secrets are stored in the database unencrypted. Anyone who can read the database can generate
codes, so protect the data volume and its backups.

The login protocol is described in the repository: [`docs/authentication.md`](https://github.com/puffer-bit/FlowRate-Server/blob/main/docs/authentication.md).
