# Troubleshooting

## A device cannot reach the table

**The devices must be on the same network as the server.** No internet is needed,
but one network is.

- Check the address the console printed, and that the device is on that Wi-Fi.
- **The QR code says `localhost`** — the server could not work out its own address,
  or it is in a container. Set `PUBLIC_URL=http://192.168.1.5:8787` to the address
  the devices actually use. See [Hosting a table](Hosting-a-table).
- **The machine has more than one address** — the picker on the TV screen chooses
  which one goes into the QR code. On a hotspot, pick the hotspot one.
- **A hotspot with client isolation** keeps its devices apart. The devices only need
  to reach the host, and that path generally stays open; if not, look for that
  setting on the hotspot.
- **Plane Wi-Fi usually walls the passengers off** from each other. Nothing in the
  app can undo that — share one phone's hotspot instead.

## The page loads but the game never connects

You will see: `can't establish a connection to the server at wss://.../ws`.
**Firefox fails silently here**, because it never asks about a WebSocket.

The game runs on **one WebSocket at `/ws`**. Almost always this is a proxy that
does not pass the upgrade:

1. Pass the `Upgrade` and `Connection` headers to `/ws`.
2. Keep the path as `/ws` — do not strip or rewrite it.
3. Set `PUBLIC_URL` to the address people type.

Recipes for nginx, Caddy, Traefik, Apache and Cloudflare Tunnel are in
[Hosting a table](Hosting-a-table#behind-a-reverse-proxy).

**When the socket cannot connect the page says so at the bottom of the screen**,
with the address it tried and what to check.

### Over https with a self-signed certificate

Open `https://<host>/net.json` in a tab and accept the warning first. **Firefox
will not ask for a WebSocket**, so it fails without a word until the certificate is
trusted.

## The device screen goes to sleep mid-game

**The Screen Wake Lock API only exists on a secure page.** `http://localhost` counts
as secure; `http://192.168.1.5:8787` on a device does not.

The pill in the top bar says what happened:

| | |
|---|---|
| `☀ screen on` | the browser is holding it |
| `☀ screen on*` | a best-effort silent video is holding it |
| `☾ may sleep` | neither worked — **an iDevice ignores the video fallback** |

Serve https:

```sh
npm run cert
npm start        # the console now says (https)
```

Accept the certificate warning once on each device.

## Scan the code is not there

**A browser only hands over the camera on a secure page.** The button hides itself:

- on plain `http` to another machine — run `npm run cert`;
- on **Safari**, which cannot read a code at all;
- in the [Android app](The-Android-app), where the scanner is on the app's own first
  screen instead.

Use the phone's own camera app on the QR code, or type the address.

## The game is stuck

**Look at what the screen says**, because each of the three has its own way out:

| It says | What it is | The way out |
|---|---|---|
| **❚❚ paused** | somebody pressed Pause | the same button lets it go |
| **Waiting on Ann. No answer for 3 minutes.** | a seat nobody is behind | *Bid for* / *Play for* them, or *Auto-play their hand* |
| **Paused — Ann has not answered for 5 minutes** | the idle clock, at a table with real cards | the host taps **Carry on** |

A **fourth** case is a beat nothing is left to end — a trick or a hand the table hung
on. The host's row then shows **Start the hand** or **Take the trick in**, and only
then.

If none of those is it, the phase itself may be stuck: every bid in and the phase
never turned. That is the one thing the round's own numbers cannot unstick, and
**Phase** on the [dev page](Dev-controls)'s Players panel is what unsticks it.

## A number on the scorecard is wrong

**Tap the scored round on the scorecard and retype it.** That is the way — see
[the editable scorecard](Running-the-table#the-scorecard-is-editable).

The tricks have to total the hand, so the sheet holds the whole round rather than
one cell.

**The round in play is not editable.** Put it back with *Reset round* and play it
again.

## A player has gone and the game will not move

See [When a device goes](Running-the-table#when-a-device-goes). In short:

- **Bid for them** / **Play a card for them** — one turn at a time.
- **Auto-play their hand** — for good, on a virtual table.
- **Let back in** — hands the seat back.

With **real cards** there is no hand for the table to take, so the host bids the
number the player at the table asks for.

## The table vanished

- **The server restarted?** A table in play is written to disk and read back — rejoin
  should return you to the round it was in. `KEEP_HOURS`, 6 by default, is how long a
  table nobody has touched is kept.
- **Nobody was at it.** A lobby or a finished game goes five minutes after the last
  person; a game in play is given half an hour. **Nothing is scored and nothing is
  filed** — the table is simply taken away, and its code opens nothing afterwards.
- **Somebody ended it.** Every device is told, and the front page says so rather than
  sending the player back with nothing said.

## Two screens are acting as the same player

On a **dev server** each pane carries **act as**, and the device that holds the seat
is *not* thrown off. Press **Stop acting**.

Otherwise: a seat is one browser, and **two tabs of `play.html` share it**. A second
seat needs a second browser profile or a private window.

## The theme flashes the wrong colours on load

That is the symptom of `ui.js` not being first in the `<head>`. It puts on the saved
theme before the page is drawn; anywhere else and the page paints in the colours it
opens with and corrects itself in front of you. `test-pages.js` checks the tag is
there.

## Bots will not play

- **Bots need virtual cards.** Adding one switches **Cards** to *Virtual cards*, and
  the switch back is refused while any are seated.
- **A bot waits for the deal to be watched.** Each device says when its table is up;
  a device that says nothing at all is waited for `BOT_DEAL_WAIT` (9 s) and no longer.
- **A table of bots alone plays only while it is looked at.** Bots are nobody: close
  the last window on such a table and it stops where it is.

## The Android app cannot be reached by other phones

**Say yes to the local network permission.** Without it Android 16 and later cut the
app off from the Wi-Fi.

If you are using **Termux** instead: the Google Play build declares no local network
permission and Android blocks it — the handshake even completes and then no byte
passes. Install Termux from [F-Droid](https://f-droid.org/en/packages/com.termux/)
or [GitHub](https://github.com/termux/termux-app/releases).

## A CI build will not install over my local one

**Android refuses an update signed by a different key.** A debug APK is signed with a
key made on the machine that built it. Uninstall first, or set the release signing
secrets and install release APKs, which all carry one key. See
[The Android app](The-Android-app#signing).

## See also

- **[Hosting a table](Hosting-a-table)**
- **[Running the table](Running-the-table)**
- **[Dev controls](Dev-controls)** — for a game nothing else will put right.
