# Lemonade Remixed

Lemonade Remixed brings the 2002 classic **Lemonade Tycoon Deluxe** (Hexacto)
to macOS and puts your lemonade stand in the MacBook notch. It installs in
seconds from your own copy of the game and runs it unchanged, so it plays
exactly like the original. The app adds a sharp picture at any size, sound
controls, an in-game Advisor, and a notch you can glance at, open, and play
from while you work.

**AI disclosure:** Lemonade Remixed uses substantial AI assistance for code,
tests, documentation, debugging and maintenance. There is no audited percentage
of AI-generated code; the testing status below states what has actually been
checked. This describes Lemonade Remixed's workflow, not the authorship of the
original game.

<p align="center">
  <img src="mac/Resources/icon/AppIcon-1024.png" alt="Lemonade Remixed app icon" width="160">
</p>

<p align="center">
  <strong>Lemonade Tycoon, in your Mac's notch.</strong><br>
  The original game, sharp at any size. Your own copy. No Wine windows, ever.
</p>

<p align="center">
  <img alt="macOS 14 or later" src="https://img.shields.io/badge/macOS-14%2B-0A84FF?logo=apple">
  <img alt="Apple Silicon app" src="https://img.shields.io/badge/app-arm64%20Swift-30D158">
  <img alt="Wine 9 inside the app" src="https://img.shields.io/badge/runtime-Wine%209%20(bundled)-722F37">
  <img alt="Metal picture" src="https://img.shields.io/badge/picture-Metal%2C%20crisp%20pixels-5E5CE6">
  <img alt="Playable in the notch" src="https://img.shields.io/badge/notch-playable-FFD60A">
  <img alt="Version 1.0.1" src="https://img.shields.io/badge/version-1.0.1-FF9F0A">
  <img alt="GPL-3.0 license" src="https://img.shields.io/badge/license-GPL--3.0-8E8E93">
  <img alt="Game data not included" src="https://img.shields.io/badge/game%20data-not%20included-FF453A">
  <a href="https://discord.gg/xwHfUD2bxW"><img alt="Join the Discord" src="https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&amp;logoColor=white"></a>
</p>

<p align="center">
  <a href="#the-notch">The notch</a> ·
  <a href="#get-the-game">Get the game</a> ·
  <a href="#build-and-play">Build and play</a> ·
  <a href="#what-it-adds">What it adds</a> ·
  <a href="#testing-status">Testing status</a> ·
  <a href="#how-it-works">How it works</a>
</p>

<p align="center">
  <img src="docs/images/notch-open.gif" alt="Clicking the notch drops the live game down from the menu bar" width="800">
</p>

> [!IMPORTANT]
> **Lemonade Remixed doesn't include the game.** You build the app from source
> on your own Mac and bring your own copy of the original installer; the app
> unpacks it on your machine. Nothing from the original game is committed or
> distributed here, and there is no prebuilt download yet.

## The notch

On a MacBook with a notch, the game lives at the top of your screen. It keeps
running in every view, and the notch and the game window take turns showing it.

**Closed.** Your stand, live, on the left of the notch. On the right, the street
carries on with your cash and today's sales taking turns. During a day, click
the right side to fast-forward; a lemon outline ties both sides together.

<p align="center"><img src="docs/images/notch-closed.png" alt="The closed notch: the live stand on the left, fast-forward and cash on the right" width="700"></p>

**Small view.** Click the notch and the game drops down. While you sell, it's
the live street around your cart, with your cash, Skip, Fast and Full game.
It stays open while you work in other apps.

<p align="center"><img src="docs/images/notch-selling.png" alt="The small view during a day: customers at the cart" width="620"></p>

**Planning.** Before a day, the small view becomes a planner beside the game's
own tabs: forecast and rent, popularity and satisfaction, recipe and price,
one-click restock and the Advisor's tip on the left; rent, upgrades, staff,
marketing, recipe, supplies and results on the right, clickable at full
sharpness. When the game asks a question, you answer it right there.

<p align="center"><img src="docs/images/notch-planning.png" alt="The planner beside the game's tabs, showing an upgrade" width="560"></p>

**Full game.** The whole game at 1×, hanging from the notch. Click anywhere
else, or press Esc, and it shrinks back to the small view.

<p align="center"><img src="docs/images/notch-full-game.png" alt="The full game opened from the notch" width="620"></p>

Closing the game window with the notch on keeps the game running in the notch;
⌘Tab or the Dock icon brings the window back. On a Mac without a notch, the
same strip sits at the top centre as a pill. You can turn the notch off in
**Settings** (⌘,).

## Get the game

1. Download **Lemonade Tycoon Deluxe** (the Zone.com edition) from the
   abandonware archive at [Old Games Download](https://oldgamesdownload.com/lemonade-tycoon/).
   [My Abandonware](https://www.myabandonware.com/game/lemonade-tycoon-c4f) also lists it.
   Neither site is connected to this project, and the game's rights belong to
   their owners.
2. Unzip it. You need `Setup.exe` and the registration name and key in its `readme.txt`.

The app checks the installer's SHA-256 before using it. The same links are in
the app under **Help ▸ Where to Get the Game**.

## Build and play

| Need | Notes |
|---|---|
| A Mac with macOS 14 or later | Tested on Apple Silicon. Intel Macs are untested. |
| Xcode command-line tools | `xcode-select --install` |
| Rosetta 2 (Apple Silicon) | `softwareupdate --install-rosetta --agree-to-license`; Wine runs the game through it. |

That's all: no Homebrew. The build downloads the rest once and checks each
file's SHA-256: Wine 9.0 (the version the game is tested on; newer Wine breaks
its copy protection, so Lemonade Remixed keeps a
[copy of Gcenx's build](https://github.com/chrissotraidis/lemonaderemixed/releases/tag/runtime-wine-9.0_3)),
[llvm-mingw](https://github.com/mstorsjo/llvm-mingw) for the small in-game agent,
and the embeddable Windows Python. The first build downloads about 250 MB and
takes a few minutes.

### With PadMint

[PadMint](https://github.com/chrissotraidis/padmint) builds it for you: choose
**Lemonade Remixed**, and it fetches the source and tools, builds the app and
hands you `LemonadeRemixed.app`. Open it and choose your `Setup.exe`.

### From the command line

```sh
git clone https://github.com/chrissotraidis/lemonaderemixed.git
cd lemonaderemixed
mac/bundle.sh          # builds mac/build/Lemonade Remixed.app
open "mac/build/Lemonade Remixed.app"
```

If a download keeps failing, `bundle.sh` prints the file's address and SHA-256.
Download it another way, put it in `mac/build/cache/`, and run `bundle.sh`
again: it uses any cached file whose checksum matches.

On first launch, choose `Setup.exe` and enter the name and key. The game
installs into the app's own folder in Application Support in about 20 seconds
and goes straight to the main menu. Saves stay there across updates.

## What it adds

<p align="center"><img src="docs/images/window-advisor.png" alt="The game in its own window with the Advisor open" width="620"></p>

| Feature | What you get |
|---|---|
| The notch | Your stand live in the menu bar, a small view you can plan and sell from, and the full game one click away. |
| Sharp picture | Crisp game pixels at any window size or full screen, from a frame tap inside the game (no screen recording). **Pixel-Perfect** (⌘2) keeps whole-number scaling. |
| Wine out of sight | Wine runs headless: no Wine windows, Dock icons or file-access prompts. |
| Sound | **Mute** (⌘M) and 25–100% volume, saved between launches. |
| Advisor | A game-style button beside the speaker opens a panel over the game's own left panel: morning tips from the forecast, buying several packs at once with no pop-ups, saved recipes, one-click restock and an end-of-day summary. |
| Settings (⌘,) | Notch on or off, sound and picture, and where to get the game. |

Every action goes through the game's own interface, so the rules are exactly
the original's.

## Testing status

| Area | Status |
|---|---|
| Install from your own `Setup.exe`, registration, launch, saves | Played by the maintainer on an Apple Silicon MacBook (macOS 26). |
| Sharp picture, window, full screen, sound controls | Played by the maintainer. |
| Advisor and quality-of-life features | Played by the maintainer. |
| Notch: closed, small view, planning, full game | Played daily by the maintainer on a MacBook with a notch. |
| Macs without a notch (the pill) | Checked by simulating a notchless screen; not yet seen on a real notchless Mac or an external display. |
| Intel Macs, macOS 14 and 15 | Not tested. |
| macOS 28 | Unknown. The bundled Wine is Intel code that runs through Rosetta 2, which Apple scales back after macOS 27; see [G10 in GOALS.md](docs/GOALS.md#g10-ship). |
| iPhone and iPad | Not yet. Needs the native engine described in [docs/PORT.md](docs/PORT.md). |
| Widget, prebuilt download | Planned; see [docs/GOALS.md](docs/GOALS.md). |

## How it works

- [tools/unpack_installer.py](tools/unpack_installer.py) and
  `RemixCore.InstallerArchive` unpack the original VISE installer and check every
  file against the CRC-32 it records.
- [runtime/helper](runtime/helper) is a small Windows Python program inside Wine.
  It launches the game, reads its state from fixed memory addresses
  ([docs/STATE.md](docs/STATE.md)) and clicks through its interface for the
  app's actions, over a local connection.
- [runtime/agent](runtime/agent) stands in for the game's sound library. It
  applies the app's volume and copies each finished frame to a shared file that
  the app draws with Metal.
- [mac](mac) is the Swift app: the window, the Advisor, the notch and Settings.

The original game is Windows software, so the app runs it in a copy of
[Wine](https://www.winehq.org) bundled inside, out of sight: no Wine windows,
setup or Dock icons. That keeps the game exactly as it was, and it's also why
the app is Mac-only for now.

## What's next

The plan is a native engine written in Swift that plays the same game with
your own copy's art and sound, without Wine. That brings Lemonade Remixed to
iPhone and iPad, and keeps the Mac app running past macOS 27. The phases,
sizes and risks are in [docs/PORT.md](docs/PORT.md).

## Documents

- [docs/GOALS.md](docs/GOALS.md): the build plan as goals, each with its test.
- [docs/PORT.md](docs/PORT.md): the plan for a native engine on Mac, iPhone and iPad.
- [docs/MECHANICS.md](docs/MECHANICS.md): how the original game works, with the numbers measured so far.
- [docs/PLAN.md](docs/PLAN.md): what the remix adds and why.
- [docs/STATE.md](docs/STATE.md): where the game keeps its state in memory.
- [docs/ORIGINAL.md](docs/ORIGINAL.md): running the original under Wine for reference.

## License, credits and legal

Lemonade Remixed's own code is released under the [GNU GPL v3](LICENSE).

*Lemonade Tycoon* is a trademark of its owners. Lemonade Remixed isn't
affiliated with them and doesn't include the game; the screenshots above show
the original game running in the app. The build bundles
[Wine](https://www.winehq.org) (LGPL, via Gcenx's macOS builds), the embeddable
Windows [Python](https://www.python.org) (PSF License) and the
[VT323](https://fonts.google.com/specimen/VT323) font (SIL Open Font License).
The app icon is original artwork.
