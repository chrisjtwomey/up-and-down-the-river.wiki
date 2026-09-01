# Setting up a game

**One device is enough.** A TV screen is optional, and so is everything else on
this page — the fast path is *Start a table*, everybody scans the code, *Start
game*.

## Starting a table

There are two ways in, and they make the same table.

### From a device

Open the site, type your name when it asks, and press **Start a table**. That
makes a table, takes seat 1, and hands you the controls.

**The table host is a player.** The first player to take a seat runs the table
from their own device: the rules, the seat order, who deals first, start, undo
and new game. So a game needs no TV screen at all.

### From a TV screen

Open `/host.html` and press **Start a table**. The screen holds the table, and
shows the code and the QR code big enough for the room to read. It has the same
powers the host's device does.

See **[The TV screen](The-TV-screen)** for what that screen can and cannot do.

## Joining

The server makes a **4-character table code** and a QR code carrying the join
address.

Three ways to a seat:

1. **Point a phone camera at the QR code.** It lands on the join page with the
   code already filled in.
2. **Scan the code from inside the app.** The join panel has **Scan the code**,
   which opens the camera and decodes it without leaving the page. The decoding
   is the browser's own, so nothing is downloaded and no picture leaves the
   device.
3. **Type the address and the code.** The console prints the address, and it is
   on the TV screen under the QR code.

Every device must be **on the same network as the server**. No internet is
needed — see [Hosting a table](Hosting-a-table).

> **The camera button needs a secure page.** A browser only hands over the
> camera over `https`, so *Scan the code* hides itself on plain `http` to
> another machine, and on Safari, which cannot read a code at all. Run
> `npm run cert` for https, or use the phone's own camera app on the QR code.
> In the [Android app](The-Android-app) the scanner is on the app's own first
> screen, where it needs no server of ours.

The **first visit asks for a name** before anything else. After that the front
page says who the device plays as, and the name and photo are changed on the
settings page under ⚙.

**Nobody can join after the game starts.**

## The seats

![The seats in the lobby](https://raw.githubusercontent.com/wiki/chrisjtwomey/up-and-down-the-river/img/host-lobby.webp)

The seat order **is the order of play**. In the lobby the host can:

- **Drag a player** by the handle at the left of the row to a new place.
- **Remove one**, from the ⋯ beside them.
- **Say who deals the first round**, from that same ⋯. Without a choice, seat 1
  deals. The deal then moves on one seat each round.
- **Make somebody else the table host**, again from the ⋯.

## Filling the empty seats

A hand short of people? **Add a bot.** See [Bots](Bots).

A bot needs cards of its own to hold, so adding one switches **Cards** to
*Virtual cards*, and switching back is refused while any bot is seated.

## The rules

The host sets them in the lobby, and every device shows them. On a device they
fold away under a **Rules** heading that says what they are while it is shut —
*14 rounds · real cards · screw the dealer* — and open themselves for whoever is
setting them.

### Cards

**Real cards** or **Virtual cards** — the one rule that decides what everybody
at the table will be doing for the whole game. Both answers stand on the page at
once, side by side, and the one in force wears the outline.

A greyed region means one of two things: you are not the host, or *the table*
would refuse it. The second is dashed as well as grey, and says why instead of
how — a bot at the table shuts *Real cards*.

See **[Real cards and virtual cards](Real-cards-and-virtual-cards)**.

### The shape of the game

| Rule | What it does |
|---|---|
| **Biggest hand** | The largest number of cards dealt. Capped by the deck: 52 cards between the players. |
| **Rounds of 1 card** | How many times the one-card hand repeats. One per player by default, so everybody deals it. |
| **Round pattern** | *Down then up*, *up then down*, *down only*, or *up only*. |

Example: 4 players, *down then up*, biggest hand 7 →
`7 6 5 4 3 2 1 1 1 1 2 3 4 5 6 7`.

### What a bid pays

| Rule | Options |
|---|---|
| **Exact bid pays** | 10, 5, 1 or 0, plus the tricks won. |
| **Missed bid pays** | *must make the bid* (default), *must make the bid, with a penalty*, *0 points*, *minus 1 per trick off*, or *tricks won only*. |

The table in [The card game](The-card-game#5-the-scoring) works each of those
through with a bid of 2.

### The two variants

- **Screw the dealer** — the dealer may not bid the number that would make the
  bids total the tricks. The forbidden number is disabled on the dealer's pad,
  and the server refuses it.
- **Turn a card for trumps** — virtual deck only. With real cards the deck on the
  table decides everything about trumps, so nothing on a device asks about them.

### The prizes at the end

- **Accolades** — which of the eleven this table plays for. A table that has
  never been asked plays with all of them.
- **How many are drawn** — from none to five. Three by default.
- **Each one pays** — 20, 10, 5, or nothing.

See **[Accolades](Accolades)**.

## Starting

The host presses **Start game**. The first round opens with the deal on every
screen: the deck shuffled and dealt round the table, with a line over it naming
whose deal it is.

From here on, see **[Running the table](Running-the-table)**.

## See also

- **[The card game](The-card-game)** — what all these rules mean.
- **[Playing on your device](Playing-on-your-device)**
- **[Hosting a table](Hosting-a-table)** — getting a server up in the first place.
