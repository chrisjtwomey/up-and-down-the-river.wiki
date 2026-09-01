# Themes and settings

Every page carries one **⚙** button in the top bar, and it opens the settings
page. It **lies over the page it was opened from**, with a back arrow of its own,
so a game underneath keeps its place and its socket.

It is three panels.

## Themes

**Appearance** heads the panel — *system*, *light* or *dark* — with a line under
it, because it belongs with the themes without being one of them: it is the half
of a theme that is showing, not a theme.

Then **the seven sets of colours**:

| | the bars | the table | the page |
|---|---|---|---|
| **Original** | the green baize, as it always was | green | cream to white |
| **River** | slate teal into indigo | the night river | white to warm sand |
| **Casino** | burgundy | red baize | cream |
| **Parlour** | deep red | the green baize, red-backed cards | cream |
| **Midnight** | near-black | black baize edged in gold | cream |
| **Saloon** | plum, the smoke the boat puts up | plum | warm white |
| **Harbour** | navy | navy baize with brass | white |

**Original** is what it opens as. The other six are rooms to move it into, each a
cloth a card table really comes in.

**River** is the drawing the game is named for. The bars and buttons are the boat,
in slate teal and indigo; the page they sit on is the sun, white going to warm
sand. Its card table is the night river, deep indigo with a teal glow at the
middle.

Each is drawn as itself — a tile with the bar across the top, the page under it,
and the table with two cards lying on it and a bid stamped in gold — because a
name is a poor way to ask what a set of colours looks like.

**Every swatch works in both light and dark.**

### Two things a theme does not touch

- **A playing card is white paper with a white edge**, in a green room and in a
  red one. A card's whites are declared once and are not a swatch's to change.
- **The gold every theme marks with** — the bid stamp, the winner, the lead, the
  trick just taken — is turned toward copper in all of them, so a highlight
  carries some red without red being asked to mean two things. **A refusal is
  still the only red thing.**

A card is backed in **the colour of the room it is dealt in**, not the colour of
the cloth. Parlour is where that is visible: red-backed cards on green baize.

### Whose choice it is

**It is this screen's choice and nobody else's.** The table is not told, and two
devices at one game can sit in different colours.

The choice is kept on the device and put back on before the page is drawn.

> The [Android app](The-Android-app)'s splash and its notification stay green
> whichever is picked, because those are compiled into the app and cannot read a
> browser setting. The app's own menu keeps its own choice too: it is served from
> the app and a table is served over the network — two origins, two stores.

## Gameplay

### Game speed

`0.5×`, `1×` or `2×`. It is written the way a speed is written on anything that
plays — **bigger is quicker** — so every duration is divided by it. `2×` draws the
deal, the cards, the gather, the putting away and the finish in half the time.

**It belongs to the screen, not to the table.** Everybody at a table may have a
different one, and none of them changes the game for anybody else: what it moves
is how this screen draws what happened, never what happened or when the table
allowed it.

**It cannot slow everything down.** A beat this screen holds while the table waits
for it — a trick left up to be read, what a round paid — sits inside a window the
table grants. Those beats are cut short at `2×` and left alone at `0.5×`; past the
window the table moves on and cuts the beat anyway.

What the table itself paces is untouched: a bot still thinks for `BOT_DELAY`.

**A [replay](Replays) is the one thing the table has a say in.** A copy being
watched tells every screen how fast it is being played back, and **the two
multiply**: a screen set to `0.5×` watching a replay at `2×` draws at `1×`, which
is what both asked for. A real table is always `1×` — what happened, happened when
it did.

### Animations

**Full**, **reduced**, or **off**. Both the deal and the finish follow the system
"reduce motion" setting by default. On macOS that is System Settings →
Accessibility → Display → Reduce motion.

With reduce motion on: the cards fade in at their seats instead of flying, the
places fade in together, no paper falls, and the standings simply appear in their
new order with the new scores. With **Animations: Off** the felt is drawn without
the deal and without any movement — **everything is still reachable**.

To override it for one page, open it with a flag. The choice is saved for that
browser:

- `host.html?motion=full` — always play the full deal
- `host.html?motion=reduced` — always play the short fade
- `host.html?motion=off` — never animate

From the browser console on the TV screen: `playDeal()`, `playFinale()`, either
with `'reduced'`.

## This screen

How one display is set up, and nothing about the game:

- **Full screen** — left out where a browser cannot honour it, so it is not
  offered on Safari on an iDevice.
- **Text size** — on the TV screen only, 100% to 200%, so the table can read it
  from across the room. Remembered in that browser.

## Who you are

On a device the settings page also holds **your name** and **the photo** that goes
on the back of your cards.

At a table they are the seat's, changed in the lobby. **A change made during a
game goes with the next table**, because the scorecard is a column under the name
it has.

## The way back

**A ‹ at the left of the bar**, on every page but the front one, where back has
nowhere to go. The TV screen, a seat and Past games go to the front page; a replay
goes back to Past games, which is where it was opened from.

It is a link and not a button, so a screen that may not touch the game can still
be left.

**Leaving a page is not leaving a table**: the seat and the socket are held, and
the front page offers the table back under *You are in a game*. Giving the seat up
is **Leave the game**; putting the table down is **End the table**. Both are behind
a question.

## See also

- **[Playing on your device](Playing-on-your-device)**
- **[The TV screen](The-TV-screen)**
