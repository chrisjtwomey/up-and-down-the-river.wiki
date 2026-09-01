# The Android app

**The phone can be the whole table**: the app carries the server inside it, so one
phone hosts and plays, and everybody else joins with a browser. No Termux, no
laptop.

`android/` is an Android Studio project. It embeds
[Node.js for Mobile](https://github.com/nodejs-mobile/nodejs-mobile) and runs
`server.js` **unchanged**, with the pages served from the app's own files.

## Getting the APK

Every tag and every release builds one and attaches it: take
`up-down-the-river-<version>.apk` from the
[latest release](https://github.com/chrisjtwomey/up-and-down-the-river/releases).

That one is signed with the project's own key, so the next release installs over
it. The `-debug.apk` beside it is for working on the app.

Android asks whether to allow the install, because it did not come from a store.
Say yes, open the app, and **allow the local network when it asks**.

> **Android asks for the local network permission on first run. Say yes.** Without
> it Android 16 and later cut the app off from the Wi-Fi, and no other phone can
> reach the table.

## The menu

The app opens on a menu, on the same cream the phone drew behind it, with a
horizon across it: cream sky above, the game's own felt below standing in for the
river, and the boat on the line between them.

| | |
|---|---|
| **Back to the table** | Only while a table is running on this phone. Added above the rest rather than swapped for anything, so nothing under your thumb changes meaning. |
| **Start Game** | The host-or-join screen. A back arrow at its top brings the menu back. |
| **Settings** | The game's own — Themes, Appearance, and the rows that belong to the screen. |
| **Quit Game** | Closes the app. |

**Closing the app has never stopped the table**: the server outlives the app so
that a phone in a pocket cannot end somebody else's game. So with a table running,
Quit asks first — **Stop the table and quit**, **Leave it running**, **Cancel**.

Which build it is sits quietly in the bottom right corner, read off the installed
package, so it is the same number the phone shows under the app's name.

## Hosting on this phone

**Host on this phone** starts the server and opens the landing page, where **Start
a table** takes seat 1 as usual.

That page **leads with Start when it is read on the phone that runs the server**,
and with Join everywhere else — the host wants a table, a player wants a seat. Join
is still there for the host: a table made from a TV screen needs a seat taken in it.

The others scan the QR code with a camera, or type the address.

### Putting the table down

**Stop hosting table**, at the foot of the landing page, under *Past games* and *TV
screen*. It asks first, then stops the server and comes back to the Host-or-Join
screen.

**The table itself is kept on disk**, so hosting again picks it up where it was.

The system back gesture only leaves the screen and **leaves the server running**.

Only the app sees that button, and only on the phone that serves the page.

### The notification

While a table is open the app shows a notification, so **Android leaves the server
running with the screen off**. **Stop** on that notification closes the table.

Tapping it comes back to the chooser you already had, rather than building another
on top of it, so back is one step out.

**The phone is held awake for a table that is being played, not for one that is
merely open**: once every phone has gone and nothing has happened for five minutes,
it is allowed to sleep, and the next player to arrive wakes it. A game left open
overnight no longer costs a night of battery.

## Joining somebody else's table

**Joining needs no server of our own.** The app's first screen has *Join a table*:

- **Scan their code** — reads the QR code on their TV or phone and opens that table
  here.
- **Their address**, typed by hand.

**Neither starts the server on this phone.**

> The scanner is on that screen and not on a table's join page because a browser
> hands over the camera only on a **secure page**: the app's own screen is one, and
> a table reached over plain `http` is not. The only place a scanner could
> otherwise live is a server we started ourselves — which would be a server running
> for a game played on another phone.

## Building it yourself

```sh
android/tools/build-local.sh              # debug APK
android/tools/build-local.sh assembleRelease
```

**One command, and it needs nothing installed first**: no Android Studio, no
`JAVA_HOME`. It fetches what is missing — a JDK through Homebrew, and the Android
command line tools, SDK, CMake and NDK into `~/Library/Android/sdk` — then
assembles the node project and builds.

The first run downloads about 2 GB and takes a few minutes; after that a build is
under a minute.

The APK lands in `android/app/build/outputs/apk/debug/` as
`up-down-the-river-dev-debug.apk`, or with the version you name:

```sh
APP_VERSION=v0.2.0 android/tools/build-local.sh
adb install -r android/app/build/outputs/apk/debug/up-down-the-river-*-debug.apk
adb logcat -s UpTheRiver-node UpTheRiver        # the server's own output
```

With the SDK already in place, `android/tools/prepare.sh` and `gradle
assembleDebug` do the same in two steps. **`prepare.sh` must run again after any
change to `server.js`, `game.js` or `public/`**: the app carries a copy, and the
copy is not in git.

### Signing

A debug APK is signed with a key made on the machine that built it, and **Android
refuses an update signed by a different key**. So a CI build cannot install over a
local one: uninstall first, or set the release signing secrets and install release
APKs, which all carry one key.

One key of your own ends that. Make it once, keep it safe — **without it no later
build can update an installed app** — and give it to the workflow:

```sh
keytool -genkeypair -v -keystore release.keystore -alias rivertable \
  -keyalg RSA -keysize 2048 -validity 10950
base64 -i release.keystore | gh secret set ANDROID_KEYSTORE_BASE64
gh secret set ANDROID_KEYSTORE_PASSWORD   # what keytool asked for
gh secret set ANDROID_KEY_ALIAS -b rivertable
gh secret set ANDROID_KEY_PASSWORD
```

Every release then carries `table-server-release.apk` as well, and each one
installs over the last.

> A store made with `openssl` instead of `keytool` is PKCS12, which is the type the
> signing config names.

## Working on it without building an APK each time

**Three loops, from slowest to fastest. Reach for the last one that fits.**

1. **Native code changed** — Java, the manifest, `chooser.html`:
   `android/tools/build-local.sh && adb install -r <the apk>`. Under a minute.
2. **The server or the pages changed:** `android/tools/push-dev.sh`. It writes the
   node project straight into the app and takes about two seconds. A change under
   `public/` needs nothing else — a debug build runs node with `DEV=1`, so **every
   open screen reloads itself**. A change to `server.js`, `game.js` or a dependency
   restarts the runtime, which the script notices and does for you.
3. **Pages only, and no phone in the loop at all:** `npm run dev` on the laptop,
   then *Join a table* in the app with the laptop's address. Same live reload, no
   push. This exercises the laptop's server rather than the phone's, so it suits
   screen work and not much else.

`push-dev.sh` works on a **debug build only**: it writes into the app's own folder
with `run-as`, which Android allows for a debuggable app and nobody else.

## Worth knowing

- **Only `arm64-v8a` is built**, which is every phone from about 2017. The APK is
  about 70 MB, nearly all of it the Node runtime.
- **The runtime is Node 18.** The server needs nothing newer, and `npm test` runs
  on Node 18 in CI to keep it that way.
- **iPhones cannot host.** Node.js for Mobile builds for iOS, but publishing to a
  phone needs a Mac and a paid developer account. An iPhone joins as a player like
  any other browser.
- `libnode.so` is built for 4 KB memory pages. Android warns about that on a
  debuggable build, and a phone running 16 KB pages could not load it at all. No
  phone ships that way by default today. It becomes a real limit at target API 36,
  and the answer is a rebuilt Node.js for Mobile.

## The Java

| | |
|---|---|
| `MainActivity` | the chooser |
| `TableActivity` | the table in a WebView |
| `NodeService` | the server and its notification |
| `CameraForWeb` | the one answer both WebViews give a page that asks for the camera |

## See also

- **[Hosting a table](Hosting-a-table)**
- **[Troubleshooting](Troubleshooting)**
