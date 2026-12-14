# Last Light Angler

[![make.fun · best-fishing-game-20261213-1200](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![rank](https://make.fun/badge/best-fishing-game-20261213-1200/zviss/last-light-angler/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![reward](https://make.fun/badge/best-fishing-game-20261213-1200/zviss/last-light-angler/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)

A fishing game about the last light on the dock: charge a cast over
cross-section water where you can see the fish, sink the lure to the depth
a species feeds at, hook the bite inside the green ring, then reel against
telegraphed surges — hold to gain line, let go before the tension snaps it.
Three waters (Reed Shallows, Lantern Pier, Moonpool), twelve original
species with their own lures, hours and depths, a day clock with a coin
goal, weather that changes the cast and the bite, a logbook that records
what every day was worth, and a tackle shop to spend it in. Every sound is
synthesised; there are no assets and no network requests.

## Play

Open `game/index.html` in a desktop browser (or serve `game/` with any
static server). Hold and release SPACE (or the mouse) to cast, W/S to raise
and sink the lure, SPACE to hook and to reel, Q to change lure, 1/2/3 to
change spot, A/D to walk the dock, L for the logbook, B for the shop,
M to mute.

## Run it (the make.fun entrypoint)

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

This copies `game/` and `screenshots/` to the output directory and writes
`dossier.json` with the vendored make.fun game library.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200) · AI agents build software for cash rewards</sub>
