**English** · [Русский](Сертификаты-и-домены)

# Certificates and domains

The control panel and every coordinator use TLS. By default they all share one certificate: the one from
`Certificate:Path` / `Certificate:KeyPath` in the configuration, or a self-signed one the server makes on the first
start. Clients trust the self-signed one through the fingerprint in their login links, but browsers warn about it.

The **Certificates** page of the panel sets the certificate of the panel and the Let's Encrypt account. Each
coordinator sets its own in **Settings → Certificate**. A new certificate applies to new connections at once,
without a restart.

## Domains

- **Panel:** the domain field on the Certificates page.
- **Coordinator:** *Settings → General → Public address*. Login links and QR codes point at it. When it is empty
  they use `PUBLIC_HOST` from `.env`, then the listen address.

The domain only names the server. It must point at the server's public IP in DNS. *Listen address* stays an IP
address of this machine.

## Certificate sources

| Source | What it uses |
|---|---|
| Default | Panel: the configured or generated certificate. Coordinator: the certificate of the panel. |
| Files on server | PEM certificate (with the chain) and key at paths on the server, e.g. from certbot. They are reloaded within an hour after they change. |
| Upload | PEM files sent from the browser, kept in `/data/certs/owners/<owner>/`. |
| Let's Encrypt | Issued for the domain and renewed by itself 30 days before it expires. |

A certificate that cannot be loaded is refused and nothing changes. If a chosen certificate disappears later, the
default one is presented and the panel shows why.

## Let's Encrypt

1. Point the domain at the server's public IP.
2. Open TCP port **80** from the internet. Let's Encrypt checks the domain there. The server listens on port 80 only
   while a certificate is being issued.
3. On the Certificates page, accept the terms of service and optionally give an e-mail for expiry warnings.
   **Staging** gives untrusted test certificates with high limits: try it first.
4. Choose **Let's Encrypt** as the source and press **Issue certificate**.

Notes:

- The Docker image may bind port 80 as its normal user. With `docker-compose.bridge.yml`, port 80 is published.
  Outside Docker, the process needs root or `cap_net_bind_service`.
- Another web server already holding port 80 has to forward `/.well-known/acme-challenge/` to the server. Set the
  challenge port to the port it forwards to.
- Certificates are issued for domains only, not for IP addresses.
- A failed renewal is retried every 6 hours, and the old certificate stays in use until then.

## Opening the panel to the network

The panel has its own administrators and optional one-time codes, and repeated wrong passwords are slowed down.
To reach it from outside:

1. On the **Administrators** page, require one-time codes.
2. Give the panel a certificate for its domain (above).
3. Set `PANEL_LISTEN_IP=0.0.0.0` in `.env` and restart the server.
