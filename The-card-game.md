# The card game

Up the River, Down the River is a trick-taking game where you say how many
tricks you will win **before** you play the hand, and you are paid for being
exactly right. It goes by many names — Oh Hell, Blackout, Contract Whist — and
every table plays it a little differently, which is why nearly everything on
this page is a rule you can set.

You need a standard 52-card deck and two or more players. The app keeps the
score; it can also deal the cards.

## The shape of a game

A game is a **run of rounds**, and each round deals a different number of cards.
The classic pattern goes *down the river* and back *up* it: the hands get
smaller one card at a time until everybody is dealt a single card, then grow
back to where they started.

With 4 players, a biggest hand of 7, and *down then up*:

```
7  6  5  4  3  2  1  1  1  1  2  3  4  5  6  7
```

The 1-card hand repeats once per player, so **every player deals the one-card
round exactly once**. That is 16 rounds in all.

The biggest hand cannot be more than the deck allows: 52 cards between the
players, so 4 players can be dealt 13 at most, and 6 players 8.

Four patterns are available: **down then up**, **up then down**, **down only**,
and **up only**.

## A round, step by step

### 1. The deal

One player deals. The deal moves on one seat every round, so everybody deals
their share.

After the cards are dealt, **the next card off the deck is turned face up: that
suit is trumps** for the round. When there is no card left to turn — 4 players
at 13 cards uses the whole deck — the hand is played at **no trumps**.

### 2. The bidding

Starting **left of the dealer** and going round, each player says how many
tricks they will take. A bid can be anything from nought up to the number of
cards in the hand.

**The dealer bids last**, and this is where *screw the dealer* bites.

### 3. Screw the dealer

With this rule on, **the bids must not add up to the number of tricks**. Since
the dealer bids last, the dealer is the one forbidden a number: whatever would
make the total come out level.

So somebody always has to be wrong. In a 5-card hand where the first three
players bid 2, 1 and 1, the dealer may not bid 1 — that would total 5 and every
player could, in theory, make their bid.

The app disables the forbidden number on the dealer's pad, and the server
refuses it if it is sent anyway.

### 4. The play

The player **left of the dealer leads** the first trick. Everybody else plays
one card in turn, going round.

- **You must follow the suit that was led if you hold it.** If you have none of
  it, you may play anything, including a trump.
- **The highest trump takes the trick.** If no trump was played, the highest
  card of the suit that was led takes it.
- **The winner of a trick leads the next one.**

The hand is over when every card has been played. Each player has taken some
number of tricks, and the tricks always total the size of the hand.

### 5. The scoring

**Make your bid exactly and you are paid a bonus plus the tricks you took.**

With the default 10-point bonus: bid 2 and take 2 scores **12**.

What happens when you miss is a rule the table sets. The default is *must make
the bid*:

| | bid 2, took 1 | bid 2, took 2 | bid 2, took 3 |
|---|---|---|---|
| **must make the bid** (default) | 0 | 12 | 3 |
| **must make the bid, with a penalty** | −1 | 12 | 3 |
| **0 points** | 0 | 12 | 0 |
| **minus 1 per trick off** | −1 | 12 | −1 |
| **tricks won only** | 1 | 12 | 3 |

Under *must make the bid*, going over your bid is not a disaster — you still
score the tricks you took — but you lose the bonus, so an overtrick is always
worth less than an exact one. Coming up short pays nothing at all.

The bonus itself can be set to **10, 5, 1 or 0**.

**Bidding nought is a real bid.** Take no tricks and you are paid the bonus and
nothing else — 10 points for successfully staying out of the way.

### 6. And on to the next round

The deal moves one seat to the left, the hand size changes to the next number in
the pattern, and it starts again.

## Winning

**The highest total after the last round wins.** Then the
[accolades](Accolades) are drawn and paid, which can change the order — so the
player leading before the accolades is not always the winner.

## What the app adds

- It works out the round pattern, whose turn it is to bid, what is forbidden,
  and what every round paid.
- It can [deal the cards itself](Real-cards-and-virtual-cards) and play the
  hand out on the devices, or just keep score while you play with a real deck.
- It fills empty seats with [bots](Bots).
- It [writes down what happened](Replays) so a game can be watched again.

## See also

- **[Setting up a game](Setting-up-a-game)** — every one of these rules, and
  where to change it.
- **[Real cards and virtual cards](Real-cards-and-virtual-cards)**
- **[Accolades](Accolades)**
