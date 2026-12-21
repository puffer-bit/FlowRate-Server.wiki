**English** · [Русский](Веб-клиент)

# Web client

FlowRate also runs in a browser, without installing anything. Each coordinator can serve this web client itself, at
`/app` on its own port. Opening `https://chat.example.com:26666` in a browser then opens FlowRate on that server.
The web client has chat, voice, screen sharing and the camera, and shows the screens and cameras of others.

The web client is **off** by default. A server that does not turn it on serves no web pages at all.

## Turning it on

1. Give the coordinator a certificate that browsers trust: Let's Encrypt or your own, see
   [Certificates and domains](Certificates-and-Domains). Browsers do not accept the self-signed certificate the
   server makes for itself. The page opens with a warning at best, and the connection to the server fails.
2. In the panel, open the coordinator: *Settings → General → Browser client → Web client*. Turn it on and save.
   It applies at once, without a restart.
3. The panel shows the address of the client: `https://<public address>:<port>/app/`. The address of the coordinator
   without `/app` leads there too.

The first time it opens, the client fills its connect form with the server it was opened from. After that it
remembers the server like the apps do.

If the panel says **Not in this build**, the server image was built without the web client. The release images
always include it. For your own build, see [Your own build of the server](#your-own-build-of-the-server).

## Login links

When the web client is on, a login code in the panel (**Roles → Users → Login → Give out a login code**) also comes
with a web link: `https://<host>:<port>/app/#login?…`. It opens the web client with the code filled in. The part
after `#` stays in the browser and never reaches the server.

## Updates

The web client is part of the server image, and each server release includes the matching client version. After
the server is updated, a tab that is already open shows **A new version of FlowRate is available** with a
**Reload** button. New visits load the new version straight away.

## What the browser keeps

- Data such as the account, the saved servers and the history is kept in the site storage of the browser. It is
  separate for each address the client is opened from.
- Secrets are encrypted with a key that only this browser holds.
- Only one tab uses the client at a time. A second tab offers to take over.
- Clearing the site data of the browser logs the client out of everything.
- The media cache is small: 64 MB by default and 256 MB at most.

## Your own build of the server

The image takes the web client from a FlowRate-Client release named in `src/Server/Server.Asp/web-client.json`:

```json
{
  "version": "0.8.2",
  "sha256": "<SHA-256 of FlowRateClient-0.8.2-web.zip>"
}
```

A pre-release version such as `0.8.2-dev.2612072050` works the same way. The build downloads `FlowRateClient-<version>-web.zip` from that release and checks the SHA-256. The release lists
the checksum beside the archive in `FlowRateClient-<version>-web.zip.sha256`. If `version` is empty, the image has no
web client. To try another release without editing the file:

```bash
docker compose build --build-arg WEB_CLIENT_VERSION=0.8.2 --build-arg WEB_CLIENT_SHA256=<sha256> server
```

## Hosting the web client yourself

The web client is a static site, so any web server can host it. For example, you can host it on your own domain
and point it at a FlowRate server.

1. Download `FlowRateClient-<version>-web.zip` from the
   [client releases](https://github.com/puffer-bit/FlowRate-Client/releases). Choose the version that works with
   your server, see [Compatibility](Compatibility).
2. Unpack it into the folder of the site.
3. Optionally, put a `server.json` beside `index.html`. The client then fills its connect form with this server on
   the first visit:

   ```json
   { "host": "chat.example.com", "port": 26666 }
   ```

4. Serve the folder over **HTTPS**. Browsers allow the microphone, the encryption and the storage the client needs
   only on secure pages. The FlowRate server it connects to also needs a trusted certificate.

Each file of the site has a Brotli (`.br`) and a gzip (`.gz`) copy beside it. Let the web server send those
copies: `dotnet.native.wasm` is about 65 MB as it is and 12 MB in Brotli. Send `.wasm` as `application/wasm`.
Most web servers do that already.

### Caddy

```caddy
web.example.com {
    root * /var/www/flowrate
    file_server {
        precompressed br gzip
    }
    header Cache-Control "no-cache"
}
```

### nginx

```nginx
server {
    listen 443 ssl;
    http2 on;
    server_name web.example.com;

    ssl_certificate     /etc/letsencrypt/live/web.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/web.example.com/privkey.pem;

    root /var/www/flowrate;
    index index.html;

    location / {
        gzip_static on;
        # With the ngx_brotli module only; without it the gzip copies are sent
        # brotli_static on;
        add_header Cache-Control "no-cache";
        try_files $uri $uri/ =404;
    }
}
```

`mime.types` of nginx 1.21 and newer knows `.wasm`. On an older version, add
`application/wasm wasm;` to it.

`Cache-Control: no-cache` makes browsers check for a newer file on every visit. A file that has not changed costs
only a short `304` answer. To update the site, unpack the new archive over it. Its `version.json` tells open tabs
to offer a reload.
