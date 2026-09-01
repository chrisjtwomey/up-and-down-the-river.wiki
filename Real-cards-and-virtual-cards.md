# Real cards and virtual cards

The table plays one of two ways, set by **Cards** in the lobby. It is the rule
that decides what everybody will be doing for the whole game, so it cannot be
changed once the game has started.

|  | **Real cards** | **Virtual cards** |
|---|---|---|
| Who deals | a person, with a real deck | the server |
| Where your hand is | in your hand | on your device |
| Who picks trumps | the deck on your table | the deck turns it |
| Who counts the tricks | the dealer taps who took each one | the cards count themselves |
| What a device is for | bidding, and reading the score | the whole hand |
| Bots | not possible | yes |

## Real cards

The app is a scorecard and a bidding pad. You deal a real deck between you and
play the hand on the table in front of you.

1. Deal the cards yourselves. The app says whose deal it is and how many cards.
2. **Bid on your device**, in turn. The server only accepts a bid from the
   player whose turn it is.
3. Play the hand at the table, as you always would.
4. **After each trick, the dealer taps who took it** on their own device. A TV
   screen that runs the table can tap it too — it holds no seat, and everybody
   can see it.
5. Every other screen follows: the pills show won against bid, the tally counts
   the tricks played, a line says who took it.
6. The last trick scores the round, the next round opens, and the deal moves on.

**Nobody picks trumps in the app.** The deck on your table decides it, so no
screen asks. *Turn a card for trumps* is a virtual-deck rule only.

**A wrong tap is undone** with *Take back the last trick*.

**The deal scene is only a shuffle.** On a device the deck is riffled and squared
up, and the scene clears itself before any card goes out — the real dealer deals
the real cards. A tap skips it. On the TV screen the full deal plays and stays up
while the bids come in.

**Who dealt can be corrected** while the deal is still on the TV screen: a person
did the dealing and can have been the wrong one. The ring moves to the seat that
deals now, and the round is *not* dealt again — the hand did not change. Only
before anybody has bid, because the order of bidding is the dealer's.

## Virtual cards

![A trick on the TV screen](https://raw.githubusercontent.com/wiki/chrisjtwomey/up-and-down-the-river/img/host-trick.webp)

The server becomes the dealer, and the whole hand is played on the devices.

1. It shuffles a 52-card deck and deals to each device. **A hand is a secret**:
   the server sends each socket the table and *its own cards only*. The TV screen
   is dealt none.
2. It **turns the next card for trumps** before the bidding, so everybody bids
   knowing it. With nothing left in the deck — four players at thirteen cards —
   the hand is played at **no trumps**.
3. Bidding runs as it always does, in order, with screw the dealer if it is on.
4. The bids stand to be read for a couple of seconds before a card is played.
   The felt says *Bids are in* over the middle, with what they total and who
   leads.
5. **The player left of the dealer leads.** On a device the round is played on
   the felt — see [Playing on your device](Playing-on-your-device). Cards you may
   not play are dimmed.
6. **The highest trump takes the trick**, or the highest card of the suit led.
   The trick stays on the table for a second and a half so everybody sees it,
   then the winner leads.
7. **When the last trick is played the round scores itself.** Nobody types
   anything in.

On the TV screen the trick lies in the middle, and a card back stands for the
seat the table waits on — peeking, the way their pile does — until their card
lands on it.

### What the rules being on the server buys you

**A device cannot renege, play out of turn, or play a card it does not hold.**
The rules are held on the server, not on the screens, so a modified client
changes nothing.

### What changes at a virtual table

- **Nobody counts the tricks.** A tap that says who took one is refused.
- **Nobody picks the trump.** The deck turns it.
- **Undo last step deals that hand again**, because those cards are gone.
- **The empty seats can be played by [bots](Bots).**
- **A device that goes quiet** would stop the table, so whoever runs it gets
  *Play a card for them*. The server picks, and only from the cards the rules
  allow, so nobody chooses another player's card.

## Switching between them

**Only in the lobby.** Once the game has started the rule is fixed.

The switch to *Real cards* is **refused while any bot is seated** — a bot has
nothing to hold at a table with real cards and nothing it could do. Take the bots
off first. Every screen shuts the *Real cards* region while one is sitting there:
greyed, dashed, and saying why instead of how.

## See also

- **[Playing on your device](Playing-on-your-device)** — the felt, in full.
- **[Bots](Bots)**
- **[Setting up a game](Setting-up-a-game)**
