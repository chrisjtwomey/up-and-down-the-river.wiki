# Bots

A hand short of people, bots can play the empty seats. In the lobby, whoever runs
the table taps **Add a bot**.

A bot takes a seat like anybody else: it has a name, it is dealt a hand, and it
bids and plays it. **Kick** it from the ⋯ beside it, as you would a person.

## What a bot needs

**A bot needs cards of its own to hold**, so adding one sets **Cards** to *Virtual
cards*. At a table with real cards there is nothing for a bot to hold and nothing
it could do.

The switch back to real cards is **refused while any bot is seated**, and the
*Real cards* region is shut on every screen while one is sitting there — greyed,
dashed, and saying why instead of how.

**A bot is never handed the table**: somebody has to be able to start the game.

## How a bot plays

- **It bids what its hand looks worth** — top trumps, aces and kings, and a void
  when there are trumps to ruff with — and it will not call the number screw the
  dealer forbids.
- **It plays to make its bid and no more.** Wanting a trick, it takes it with the
  cheapest card that will. Having made its bid, it ducks — because an overtrick
  pays less than an exact one.
- **It plays through the same rules as everybody else**, so it cannot renege, play
  out of turn, or play a card it does not hold.
- **It has no opinion about a bum deal**, so it agrees to one.
- **It waits for the deal to be watched.** The round is dealt on the devices
  before it is bid, and a bot that bid while the cards were in the air had bid
  before anybody saw one. Each device says when its table is up — the deal played
  out, or was tapped away, or was never played at all — and the first hand of the
  round is bid only then.

## What a bot is not

**A bot is nobody.** A table of bots alone does not count as somebody being there:
the table plays on only while a player still in the game, or a screen watching, is
looking at it. Close the last window on a table of bots and it stops where it is.

A bot's bid is **not announced** in the line that says what somebody did. A line
is for what somebody did while you were looking away, and a bot answers the moment
it is asked — a table with three of them kept three lines stacked up through the
whole of the bidding. What a bot did is still shown: its chip pops in the strip,
and its number slams onto its pile.

## Timing

| | |
|---|---|
| `BOT_DELAY` | How long a bot waits before it acts, in milliseconds. Default **1250** — long enough that it does not answer before the table has read the last card, short enough that three of them are not a wait. |
| `BOT_DEAL_WAIT` | The longest it waits for a device that says nothing at all. Default **9000**. |

**Game speed does not change this.** What the table itself paces is untouched by a
screen's own setting: a bot still thinks for `BOT_DELAY` whatever your device is
set to.

## See also

- **[Real cards and virtual cards](Real-cards-and-virtual-cards)**
- **[Setting up a game](Setting-up-a-game)**
- **[Dev controls](Dev-controls)** — a whole table of stand-ins, for testing.
