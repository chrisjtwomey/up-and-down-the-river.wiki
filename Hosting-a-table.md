# Hosting a table

The game is one small Node server. Everybody's device talks to it over the local
network; **nothing talks to the internet**.

## On a laptop or a desktop

```sh
npm install
npm start
```

The console prints the addresses:

```
  host screen:  http://localhost:8787/host.html
  players join: http://localhost:8787/
  on this network: http://192.168.1.5:8787/
```

The players' devices must be **on the same network as the server**. Scan the QR
code on the TV screen, or type the network address.

Set `PORT` to use a different port.

## Serving https

Devices only keep their screens awake on a **secure page**, and a browser only
hands the camera to the in-page QR scanner on one.

```sh
npm run cert     # writes certs/key.pem and certs/cert.pem for this machine
npm start        # the console now says (https)
```

`npm run cert` needs `openssl`, and puts every address of this machine in the
certificate. Nobody signed it, so **each device shows a warning the first time** —
accept it once and the screen lock works.

`TLS_KEY` and `TLS_CERT` point at your own certificate. `NO_TLS=1` forces plain
http.

## On a phone

**The phone can be the whole table**: the [Android app](The-Android-app) carries
the server inside it, so one phone hosts and plays and everybody else joins with a
browser. No Termux, no laptop.

An **iPhone cannot host** — it joins as a player like any other browser.

### Termux, if you would rather

Node runs in Termux, so an Android phone can run `node server.js` directly.

> **Termux from Google Play cannot serve the other devices.** That build targets
> Android 17 and declares no local network permission, so Android blocks it in
> both directions: it reaches the internet, and nothing on the Wi-Fi. The
> handshake even completes and then no byte passes, which reads like a broken
> server. Install Termux from
> [F-Droid](https://f-droid.org/en/packages/com.termux/) or
> [GitHub](https://github.com/termux/termux-app/releases) instead; those builds
> target an older API and keep local network access.

On Android the server cannot read the interface list, so it asks the routing table
instead: a UDP socket is connected to an address that is never routed, and the
local address the kernel picks is the device's own. If it still shows none,
`PUBLIC_URL=http://<address>:8787` names it by hand, and `HOST=0.0.0.0` pins the
listening address.

## With no internet at all

**The game never talks to the internet.** The pages, the fonts and the QR code all
come from the server, so a table works anywhere the devices can reach the machine
that runs it — a plane included. The internet was never the requirement; a machine
on the same network is.

### One device makes the network, a laptop runs the table

1. **Before the trip, with internet:** put the project on the laptop and run
   `npm install` once.
2. **On the plane:** turn on one device's hotspot. It needs no signal — the
   hotspot is only a local network.
3. Join the laptop to that hotspot and run `npm start`.
4. The console prints the address the hotspot gave the laptop. Open the host
   screen there, or open the site on any device and press **Start a table** — the
   table host is a player, so no TV screen is needed.
5. Everyone else joins the hotspot and scans the QR code as normal.

### Or one phone does both

Aeroplane mode with Wi-Fi on is enough; no mobile data is needed. One phone shares
its hotspot **and** hosts the table with the [Android app](The-Android-app). The
others join the hotspot, then open the address it shows.

### Worth knowing

- **Plane Wi-Fi usually will not do it.** Most of them wall the passengers off
  from each other, so a phone can reach the internet — or the paywall — and
  nothing else on board. Nothing in this app can undo that.
- **Some hotspots keep their devices apart** ("client isolation"). The devices only
  need to reach the host, and that path generally stays open. If a device cannot
  load the page, look for that setting on the hotspot.
- **If the laptop holds more than one address**, the picker on the TV screen
  chooses which one goes into the QR code. Pick the hotspot one.
- **The joining phones can find the address themselves** if the QR code is out of
  reach: it is the "router" or "gateway" in their own Wi-Fi details.
- **Scan the code with the phone's own camera app**, or with *Scan their code* on
  the Android app's first screen — not the button on a table's join page, which
  hides itself over plain http.
- **Over plain http a device may dim and sleep between turns.** `npm run cert` and
  a restart fix it.

### How the host finds its own address

On a hotspot with no route off it, that is harder than it sounds. **Four things
answer it, so one failing costs nothing:**

1. Its own interface list, which is right whenever the platform will give it.
2. The Android app reads its interfaces in Java as well — tethering included — and
   leaves them in `lan-addrs.txt` for the server, refreshed every half minute.
   `LAN_ADDRS=192.168.1.5,...` does the same on any other machine.
3. The server asks the routing table, first about somewhere off this network and
   then about the local link, which needs no route off it.
4. Every player who arrives brings the address they used, and the table keeps it.

If all four come up empty the TV screen says so plainly and takes the address
typed in. `PUBLIC_URL=http://192.168.1.5:8787` still overrides the lot.

## With Docker

```sh
PUBLIC_URL=http://192.168.1.5:8787 docker compose up --build
```

`PUBLIC_URL` is the address the devices use. **A container cannot see it**, so the
QR code shows this instead of the container's own address. Without it, the QR code
says `localhost`, which no device can reach.

`PUBLIC_URL` **replaces** the detected addresses, it does not add to them. It
accepts a list, and each address appears in the picker on the TV screen:

```sh
PUBLIC_URL=http://192.168.1.5:8787,https://table.example.com
```

The compose file mounts `./certs` read only. Run `npm run cert` on the host first
for https, or delete that line.

### The built image

GitHub Actions builds the container on every push to `main` and on every `v*` tag,
and publishes it to this repository's registry. A machine that runs the table then
needs neither the source nor Node:

```sh
docker run -p 8787:8787 -e PUBLIC_URL=http://192.168.1.5:8787 \
  ghcr.io/chrisjtwomey/up-and-down-the-river:latest
```

- `main` is published as `:main`, and a tag `v1.2.3` as `:1.2.3`, `:1.2`, `:1` and
  `:latest`.
- Built for `linux/amd64` and `linux/arm64`, so a Raspberry Pi or a small ARM
  server runs the same image.
- **Every build runs the test suites first**, then starts the image it just built
  and asks it for a table. A container that cannot serve a game is not published.
- A pull request is built and smoke tested but never published.
- **The first published image is private.** Make it public once, by hand, under
  **Packages** on the repository — GitHub does not do it for you.

## Behind a reverse proxy

The game runs on **one WebSocket at `/ws`**. A proxy that does not pass the upgrade
will serve the page and then fail with `can't establish a connection to the server
at wss://.../ws`. **Firefox fails silently here**, because it never asks about a
WebSocket.

Three rules:

1. **Pass the `Upgrade` and `Connection` headers to `/ws`.**
2. **Keep the path as `/ws`.** Do not strip or rewrite it.
3. **Set `PUBLIC_URL`** to the address people type, so the QR code matches. That
   also hides the server's own private addresses from the picker.

The server pings every 30 seconds, so an idle socket survives a normal proxy
timeout.

### nginx

The `map` goes in the **`http` context**, outside any `server` block. Put it in its
own file at `/etc/nginx/conf.d/websocket.conf`, or at the top of the site file
above `server {`. Inside `server` or `location`, nginx refuses it with `"map"
directive is not allowed here`.

Some distributions define `$connection_upgrade` already. Check with
`grep -rn connection_upgrade /etc/nginx/` first, because defining it twice gives
`duplicate map`. Test with `nginx -t` before you reload.

```nginx
# http context: conf.d/websocket.conf, or above the server block
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

server {
    listen 443 ssl;
    server_name table.example.com;

    location / {
        proxy_pass http://127.0.0.1:8787;
        proxy_http_version 1.1;                      # 1.0 cannot upgrade
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 300s;
    }
}
```

### Caddy

```
table.example.com {
    reverse_proxy 127.0.0.1:8787
}
```

Caddy passes WebSockets on its own. Nothing else is needed.

### Traefik

```yaml
labels:
  - traefik.enable=true
  - traefik.http.routers.table.rule=Host(`table.example.com`)
  - traefik.http.services.table.loadbalancer.server.port=8787
```

Traefik passes WebSockets on its own.

### Apache

`mod_proxy_wstunnel` must be enabled.

```apache
RewriteEngine on
RewriteCond %{HTTP:Upgrade} websocket [NC]
RewriteCond %{HTTP:Connection} upgrade [NC]
RewriteRule ^/ws$ ws://127.0.0.1:8787/ws [P,L]
ProxyPass        / http://127.0.0.1:8787/
ProxyPassReverse / http://127.0.0.1:8787/
```

### Cloudflare Tunnel

WebSockets work with no extra setting. If the tunnel points at an https origin with
a self-signed certificate, add `noTLSVerify: true`, or point it at plain http and
let the server run without a certificate.

## The tables running on this machine

The front page, **read on the machine that serves it**, asks the server what it is
running and offers the rest under **Tables on this device**. Each row carries what
can be done with that table: **Take a seat** while it is still in the lobby, **Take
my seat** when a seat carries this device's name and nobody is behind it, and
**Watch**.

So the device that runs the server never types a code.

`GET /tables.json` answers that, and **only to the machine the server runs on**: a
table's four characters are the only door it has, and a listing handed to every
browser on the network would open every table to anybody who could reach the page.

A table is also that machine's to **end** — the × beside it, or **End this table**
on the settings page while watching one. `POST /table/end?c=CODE`, local only and
never a GET, so no link followed by mistake can end a game.

## Every setting

| | |
|---|---|
| `PORT` | the port to listen on (8787) |
| `HOST` | the address to bind (all) |
| `PUBLIC_URL` | the address in the QR code; **replaces** the detected ones; takes a list |
| `DATA_DIR` | where tables, finished games and trails are written |
| `LAN_ADDRS` | addresses to offer when the platform will not list interfaces |
| `TLS_KEY` / `TLS_CERT` | your own certificate |
| `NO_TLS=1` | plain http even with certificates present |
| `DEV=1` | live reload, and the [dev page](Dev-controls)'s table-making controls |
| `KEEP_HOURS` | how long a table nobody has touched is kept (6) |
| `TABLE_IDLE_MS` | how long a lobby or finished game nobody is at is kept (5 min) |
| `GAME_IDLE_MS` | the same for a game in play (30 min) |
| `IDLE_MS` / `IDLE_WARN_MS` | the clock on a seat nobody is behind, and the warning before it |
| `BOT_DELAY` / `BOT_DEAL_WAIT` | how long a bot waits before it acts, and for a silent device |
| `TRICK_HOLD` | how long a finished trick stays on the table |

## Notes

- **There is no account system.** Anyone with the code and network access can take
  a seat, so use it on a network you trust.
- A table's four characters are its only door. `/tables.json` is answered to the
  serving machine alone for that reason.

## See also

- **[The Android app](The-Android-app)**
- **[Troubleshooting](Troubleshooting)**
