# The TV screen

`/host.html` is the screen for the wall: the code, the lobby, the bids as they
land, the standings and the scorecard, drawn big enough to read across a room.

A TV screen belongs to one table, and it asks which before it draws anything.

## The two doors

### Start a table

![The lobby, with the code and the QR code](https://raw.githubusercontent.com/wiki/chrisjtwomey/up-and-down-the-river/img/host-lobby.webp)

Makes a new table, and this screen holds it. The code and the QR code are on
this screen alone, and the host's device says the screen is there.

This screen then has **the table's controls**: the row under the bids, the ⋯ on
each standings row, the editable scorecard, undo and new game. See
[Running the table](Running-the-table).

### Show a table

Type a table code and press **Show a table**. The screen shows a game that is
already running, and **changes nothing at it** — the players keep their seats
and their devices still run the game.

That is what lets it take a code alone with no key: it is shown only what is
already on show. None of the table's controls appear — no bum deal, no undo, no
new game, no trick pad, no vote buttons.

**Use it to put a game that started on a device up on a television without
moving anybody.**

## Which address goes in the QR code

If the machine has more than one network address, a picker on the TV screen
chooses which one goes into the QR code. On a hotspot, pick the hotspot one.

The server **builds the QR code itself**, so nothing is sent to an outside
service. It is always black on white, whatever the page theme is, because a
camera cannot read an inverted code.

## What plays on it

![The TV screen during a round](https://raw.githubusercontent.com/wiki/chrisjtwomey/up-and-down-the-river/img/host-round.webp)

- **The deal**, at the start of every round: a card flies to each seat in dealing
  order, with the player names, and a line naming whose deal it is.
- **The scene holds while the bids come in.** Each player's name gains their bid
  as it arrives — the number slams down in gold and the card takes the hit. The
  player to act glows and their pile peeks: the top card tips up and shivers
  every few seconds. A line reads *"Waiting for Amy to bid"*.
- It closes itself when the last bid lands. **One tap lands the deal early, a
  second tap dismisses it.**
- **The trick**, at a virtual table: it lies in the middle, and a card back
  stands for the seat being waited on until their card lands on it.
- **The finish**, when the last round is scored: the places, then each accolade
  paid in, then the winner. See [Accolades](Accolades).

**A screen that opens on a game already over does not replay the finish.**

## The dealer is marked, not written

The round line across the top is the round and the hand size — *Round 3 · 5
cards*. The dealer is **ringed where they sit**: a gold dashed outline round
their cards and the name under them, with **dealer** cutting the line at the top.

A name in a line has to be read and then matched to a seat; the ring is the
answer where the question is asked.

## Under ⚙

- **Text size** — scales the page from 100% to 200%, so the table can read it
  from across the room. Remembered in that browser.
- **Themes and appearance** — see [Themes and settings](Themes-and-settings).
- **Dev controls** — opens the [dev page](Dev-controls) on this table, to put a
  game in play right. Offered wherever this screen holds the table's host token.
- **End this table** — while showing one. It asks first.

## Keeping the screen awake

The TV screen and the player devices ask the browser to hold the display awake
while a game is on, and release it in the lobby and after the last round. A pill
in the top bar says what happened:

| | |
|---|---|
| `☀ screen on` | the browser is holding it |
| `☀ screen on*` | a best-effort silent video is holding it |
| `☾ may sleep` | neither worked |

**The Screen Wake Lock API only exists on a secure page.** `http://localhost`
counts as secure, but `http://192.168.1.5:8787` on a device does not, so devices
fall back to the silent video — which an iDevice ignores.

To fix it, serve https:

```sh
npm run cert     # makes certs/key.pem and certs/cert.pem for this machine
npm start        # the console now says (https)
```

`npm run cert` needs `openssl`, and puts every address of this machine in the
certificate. Nobody signed it, so each device shows a warning the first time.
Accept it once and the screen lock works.

Set `TLS_KEY` and `TLS_CERT` to use your own certificate, or `NO_TLS=1` to force
plain http.

## Other screens

- **A second TV screen** on the same table: *Show a table* with the code.
- **A watching window**: opened from the [dev page](Dev-controls), it shows one
  player's own screen without putting anybody at the table.

## See also

- **[Running the table](Running-the-table)**
- **[Themes and settings](Themes-and-settings)**
- **[Troubleshooting](Troubleshooting)**
