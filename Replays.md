# Replays

**A game can be watched again, exactly as it was played.**

Every table writes down what happened to it as it happens: the game starting,
each round opening, each bid, each card, each trick taken, each round scored, the
finish. A scorecard keeps only what those added up to; **the trail keeps the
sequence**, so a game can be walked back through instead of watched in the hope of
catching the moment.

## Watching one

![The replay viewer](https://raw.githubusercontent.com/wiki/chrisjtwomey/up-and-down-the-river/img/replay.webp)

On a past game's card, press **Replay**. It opens `replay.html?g=<id>` — the table
as it was, on the screen a table is shown on, with the rounds, the transport and
the points under it and nothing else on the page.

**`replay.html?g=<id>` is the whole address**: no table, no key. Anyone who can
reach the server can watch a game on file.

It is also one of the three doors on the [dev page](Dev-controls) — **Replays**,
listing the game a table is playing now and every game on file. A game's trail is
kept beside its scorecard, so **a game whose table went hours ago is watched
exactly like one still in play**.

The button is offered only where the table can meet it: `/games.json` says which
games still have a trail beside them, because a scorecard outlives its trail by the
cap they share.

## Seen from

**Seen from**, above the screen, switches whose screen you are watching — the
table, or **any player's own device, hand and all**.

A copy hands over a watching key a seat, and that key opens that seat's screen
without putting anybody at the table. Changing it asks the copy for nothing,
because it is the same moment of the same game looked at from somewhere else.

## Moving about in it

**Two levels, because a game is two levels.**

### The rounds

A mark a round in the strip. **A hand thrown in gets its own**, because it was a
second go and looked different.

**⏮** and **⏭** move a round at a time. Back part way through a round goes to the
**top of it** first, the way a track does: the same press means *this one again*
and *the one before*, and which you meant is where you are. On from the last round
is the end of the game. Both say so when there is nowhere to go.

### The points

Under the rounds, **the round on show as a rail** with the points marked along it
in the order they happened. The first round takes the game starting with it.

**Press anywhere on it and the head goes there; drag the head and it follows.**
Only letting go asks the copy to move, because a seek re-seeds it from the nearest
picture and plays it forward — doing that for every pixel of a drag would make the
drag the slowest part of it.

**A hand on the rail stops a replay playing itself**, because two clocks on one
copy would fight over where it is.

### What a mark wears

What it is:

| | |
|---|---|
| a bid | the number that was said |
| a card | itself, in the colour of its suit |
| a trick opening | a divider through the rail |
| 🎬 | the game starts |
| 🃏 | the round is dealt |
| ♻️ | thrown in and dealt again |
| ✔ | a trick taken |
| ↩ | one taken back |
| 📝 | the round is scored |
| ⟲ | the round put back |
| ⚠️ | the table forced |
| 🏁 | the game ends |

A round is mostly cards, and forty of them named at once is not a thing to read;
the head wears whatever point it is standing on.

**Pass over a mark and it says what happened there** — *Nia plays 9♠ — point 42 of
214*. That sentence is made once, on the server, when the copy is made, so the
mark and the line beside the rail never drift apart.

## Playing it back

**Play** runs it at the pace the table played it. **Pause** stops it where it
stands.

**½× 1× 2× 4×** is how fast. The speed divides every beat, **the game's own ones
included**, so half speed is the whole game slowed down rather than the gaps
between the cards stretched.

The screens draw at it too: the copy tells every screen on it how fast it is
going, and **each multiplies that by its own [Game speed](Themes-and-settings#game-speed)
setting**. A screen set to `0.5×` watching a replay at `2×` draws at `1×`.

**⌂ Stop watching** lets the copy go.

## What a replay is, and is not

**Never onto the table it happened at.** A real game has people at it, and taking
their screens over to look at the past would be its own kind of bug. **A copy of
the table is made instead**, seeded from the trail, and the screens point at that.
The game carries on beside it, untouched.

**A point is put back through the game's own verbs** — a bid through the same door
a device's bid goes through, a card through the deck, a round scored the way a
round scores. So **a replayed table is one the rules could have reached**, and a
replay that could not happen is one that **stops rather than one that lies**.

While a copy is open the panes are the copy's, and **none of them can be acted
in**: the game they show has already been played.

**Changing a copy forks it.** The two forcing controls on the dev page — the record
and the players panel — work on a copy, and pressing one there forks it. Changing a
copy is changing a copy, whichever control does it.

## What is written down

**A point is the thing that happened, not a picture of the table** — twenty-odd
bytes against three kilobytes.

**A picture is taken only where the game could not be worked out again without
one:**

1. **The game starting**, because it is the one point with nothing behind it to
   work out from.
2. **A round opening**, because the deal is shuffled and will never come round the
   same way twice.
3. **The finish**, because the accolades are drawn rather than reckoned.

Those pictures carry **no table talk, no keys and no hands out of anybody's seat**.

Moving about is that same thing from the nearest picture: back to the round, then
forward one point at a time. **That is the only honest way**, because the pictures
are the only states the trail actually holds.

> A trail written before the game-starting picture existed — a game already on
> file — **opens on its second point**, because the state at its first was never
> written down and a replay stops rather than invents.

It goes in a file of its own, `data/trail/CODE.jsonl`, one line a point, appended.
That is not tidiness: a table's own record is rewritten whole after every
broadcast, so a trail kept there would be written again for every card — some
hundreds of megabytes over one game, on a machine that may well be a phone.

## Past games

Beside **Replay** on each card is the **⋯** of what else can be done with that
game. It holds **Delete this game**, which asks first and then takes it off **this
device**. The table keeps its own copy, so *Look on the table* brings it back with
the code — the confirm says so, because deleting a game everybody played sounds
like more than it is.

## See also

- **[Dev controls](Dev-controls)** — the other way into a replay, with the panes.
- **[Accolades](Accolades)** — why the finish keeps a picture.
