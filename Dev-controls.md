# Dev controls

`/dev.html` is **every screen at once**: the TV screen across the top and under it
one device per seat, live, side by side. Press a button and every pane updates
together.

It is two things at once — a way to build and read a table while working on the
code, and **the way to put a real game right** when something has gone wrong at an
actual table.

```sh
npm run dev        # sets DEV=1
```

## The three doors

It asks what you are here for before it draws anything else:

| | |
|---|---|
| **A new table** | Stand-ins in every seat, ready to play, in the number the box says. **A dev server's alone** — on any other the door says so rather than failing when pressed. |
| **A table already in play** | On a dev server, every table this server is running, as a list to press. On any other, its code and its host key, which the TV screen showing it has under ⚙. |
| **Replays** | The game a table is playing now, and every game on file. **This one needs no table and no key.** |

**A code in the address is that question already answered.**
`dev.html#c=CODE&t=TOKEN` opens straight onto that table — which is what **Dev
controls** under ⚙ on the TV screen writes. `dev.html#g=ID` opens straight onto a
game watched again. The page writes back whichever it lands on, so a reload comes
to the same place.

**⌂** in the band puts the question back at any time.

## The page

![The dev page](https://raw.githubusercontent.com/wiki/chrisjtwomey/up-and-down-the-river/img/dev-page.webp)

**Two halves.** The screens on the left, the tools on the right, where **Players**
and **State** are two tabs of one full-height column. Each half scrolls on its own,
so reading a long record does not send the screens off the top.

- **Tools ▴** in the band folds the right half away and gives the screens the whole
  width — what you want when you are watching a hand play rather than building one.
- **Preview size** under ⚙ — 50%, 65%, 80% or 100%, how big the panes are drawn.
  Remembered, like the tab.
- Under 1000px wide there is no room to halve anything, so the tools go back under
  the screens and the page scrolls as one.

**The device of whoever runs the table stands first in that row, ringed in gold.**
It moves with the job, not with the seating, so the pane with the table's buttons
on it is always in the same place.

**It talks the same protocol as a device**, so the states it makes are states a
real game can reach. The only extra is a dev-only message that forces values the
protocol would refuse.

## The band

One band at the foot of the window, three rows — **the same rows in the same places
whether the page is on a table or on a game watched again**. What changes is the
verbs.

### On a table

| | |
|---|---|
| **Tables** | Every table this server is running: its code, how many are at it, what it is doing, and whether it is a real game (*real*) or stand-ins (*stand*). Press one and the page opens on it; the ✕ **destroys** that table after a confirm. **New table** makes another. |
| **Go to** | The whole scorecard as cells: the lobby, every round with its hand size, the finish. Click a round and the game is taken there — the card is rebuilt and played up to it with rounds a real table could make. The **bid / tricks** toggle says where the round lands. |
| **One-shots** | Fill bids, fill tricks, play the round through, a bum deal vote, and **randomise** (shuffles the rules and plays a random number of rounds). |
| **❚❚ Pause / ▶ Play** and **Step** | Pause is the same control the host screen has. **Step**, which only the dev page has, then lets the table make exactly one move: one bid, or one card. It is how a hand is read at your own pace rather than at a bot's. Step is live only while paused, and **it invents nothing** — it is the move the bots were going to make anyway. |

The filled bids keep the screw-the-dealer rule, the filled tricks always total the
hand size, and every played round gets a trump, **so nothing on screen is
impossible**.

### On a replay

**⏮ ◀ ▶ Play ▶ ⏭** stands where Pause and Step stand: a round back or on at the
outside, a point back or on inside those. Under it, the **Points** timeline. The
one-shots go, because a replay invents nothing.

See **[Replays](Replays)** for the whole of it.

## Players

The **forcing** half, for the states the rules cannot reach.

> Everything that stays *inside* the rules is on the scores page — the row of
> controls under the bids, the ⋯ on each standings row, and the [editable
> scorecard](Running-the-table#the-scorecard-is-editable). Those need no dev page
> and no token in a link.

It opens with the round it is editing named — *Round 3 of 7 · 5 cards* — and under
that a line each for the things that belong to the hand rather than to any one
player:

| | |
|---|---|
| **Phase** | Forces the game to lobby, bid, tricks or done. The one thing the round's own numbers cannot unstick: every bid in and the phase never turned. |
| **Trump** | Turns this round's trump. **Virtual cards only** — with real cards the deck on the table decides. |
| **Deal again** | Winds the redeal count on, which is what makes a fresh deal land without a bum-deal vote. |
| **Trick** | Counts the trick to a seat, or takes the last one back. **Real cards only** — where the cards are dealt they count themselves. |
| **Vote** | Opens a bum-deal vote or cancels it, and says who asked and how it stands. |
| **Photos** | Puts a stand-in picture on every seat, or takes them all off. **The one control that works on a copy without forking it** — a photo is a look and not a state. |

**A line that does not apply to this table is not there**, rather than offered and
refused a press at a time.

Then **one row a seat**: name, who hosts, who deals, bot, this round's bid and
tricks, a photo on or off, and **Hand over**.

Under each seat's values, a row of verbs — **and every one of them is a state a
real table reaches on its own**:

| | |
|---|---|
| **Device off** | The odd one: **nothing is sent**. A device goes quiet by its socket going, which here means its pane not being drawn. Then the table decides for itself that nobody is behind that seat, and every away path lights up together. **Device on** draws the pane again. |
| **Leave** | What that device's own Leave button does. |
| **Kick** | The seat put out, which only the lobby allows — so mid-game the button says so rather than earning a refusal. |
| **Time out** | The idle clock run out on that seat. A table of stand-ins is never idle, so **this is the only way to reach it**. |
| **Rejoin** | Gives a seat the table took over back, by name. |

Beside them, acting **for** a seat: **Bid for** and **Play for** are the table's own
two messages, so they appear on exactly the seat the table would take them for.
**✓** and **✗** are that seat's answer to a bum-deal vote, and **💬** says a line in
the talk as that seat.

### Hand ▾

The cards a seat holds, on a table that deals them. **It has a door of its own,
because a hand is a secret**: the state every screen is sent says how many cards a
seat holds and never which, so the panel asks the table for them and draws nothing
until they come. That answer is every player's cards at once, so **it needs
`DEV=1`**.

The picker is the deck itself: this seat's cards marked, a card another seat holds
shut with a line saying whose, and the rest there to be taken.

Moving a card changes two hands, so every hand is sent, and **the table holds what
comes in to a real deck and to the round it is in**: what is not a card is dropped,
a card an earlier seat already holds is not dealt again, and a hand stops at the
round's own size.

## State

**The whole table as JSON**, the same record it is saved to disk as: rounds, seats,
rules, hands, everything.

The box says what it holds as you type in it: a head naming the record (*table AAAA
· 3 seats · round 2 of 15*), the lines numbered down the side, the JSON coloured,
and a foot with its size. **Whether the text is even JSON is a ✓ or a ✗** in the
head, with the parse error where the name was; **Apply goes dim until it parses**,
so a half-typed record is caught here rather than by the table.

A table that has moved under the text **rings the box in gold**.

- **Apply** — the table becomes what the text says. A record the table will not have
  says why beside the button, and **the edit stays in the box to be put right**.
- **Reload** — throws the edits away and reads the table afresh.
- **Copy** — takes the record to the clipboard, which is how a broken table is kept
  before it is mended.

**The table's code, its keys and the pictures stay as they are, whatever the text
says.**

This is the raw way to any state the other controls cannot reach, **and it works on
any server**.

## Fixing a real game

The TV screen offers **Dev controls** under ⚙, **on any server**. It opens the dev
page on *that table*, so a game in play can be put right: a mistyped trick three
rounds back, the wrong dealer, a phase that got stuck.

It goes by the host token, so it is offered only where that screen holds one.

**What the page may do follows the server, not the table:**

### On a server started with `DEV=1`

A real table takes **every** control a table of stand-ins does — jump to, fill
scorecard, randomise, all of it. **The top bar turns red** and the page says real
players may be at the table, because every click lands on their game. Nothing is
taken away.

### On a normal server

The host token opens **the two controls that put a game right and invent nothing**:
the forced values of the **Players** panel, and the **State** record itself.

Everything that makes data up is refused — **and, being refused, is not shown**. The
tables strip, **New table**, the scrubber and the one-shots are put away before
anything is drawn. A control that draws itself and then answers a refusal teaches
the limits one click at a time; this way the page offers what works and nothing
else.

> **That is the point**: a game broken by a bug is broken on the server it is
> running on, not on the one with `DEV=1` set.

## What the server allows, and why

- **Anything that invents data** — a table of stand-ins, filled bids, a played-out
  card — **needs `DEV=1`**. **Step** goes with them: it invents nothing, but walking
  a table on by hand is a developer's tool, and the host screen's **Pause** is the
  control a real table gets.
- **The list of tables needs `DEV=1`.** A table's four characters are its only door,
  and a listing handed to a page that has not proved anything would open every table
  at once.
- **Opening the page on a table** needs that table's host token, or `DEV=1`. Nothing
  else: **the page cannot ask for a seat**.
- **Forcing a state** needs only the host or the table host of that table, which is
  authority they already have. So does reading and rewriting the record whole.
- **A real table never hands its seat tokens out.** It hands out a *watch* token a
  seat instead, which opens that screen and can do nothing else. The record read off
  a real table carries neither — nor the cards in anybody's hand.
- **The keys are the table's own, never the text's.** A pasted record cannot change
  the host token, cannot hand anybody a seat, and cannot leave a table nobody can
  open.
- **A watching socket is refused every message but `ping`**, and is left out of who
  counts as online.
- **Forced bids and tricks are checked for shape**: one whole number a seat, no
  bigger than the hand. Junk is dropped rather than stored.

## The panes

One a player, so you can see what each of them sees.

**On a real table they open as watching windows**: the same page, off the same
state, with a **👁** badge and nothing on the game that can be pressed. A watching
window **cannot send anything to the game**, and **it does not put that player back
at the table**, so a sleeping device still reads as offline.

It opens with `play.html#c=CODE&w=WATCHTOKEN`, and **that link never saves itself in
the browser**, so watching cannot evict your own seat.

**On a dev server each pane carries an `act as` button.** It asks the server for the
seat itself and puts it in the pane, which then bids and plays as that player — **the
device that holds the seat is not thrown off**, so mind that two screens are then the
one player. **Stop acting** puts the pane back to only watching.

On a table of stand-ins the previews open with a `#c=CODE&t=TOKEN` link. **Inside a
frame the seat is kept in memory only**, so the panes do not overwrite each other,
and none of them touches your own saved seat. The same link opened in a tab *does*
claim the seat, which is also how you move a seat to another device.

## Still to come

**Rules** — the rules form, editable after the start. The server answers its action
already; only the control is missing.

## See also

- **[Replays](Replays)**
- **[Running the table](Running-the-table)** — everything that stays inside the
  rules, which needs none of this.
