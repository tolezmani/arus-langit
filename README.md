# ARUS LANGIT — Archipelago Mail Pilot

![make.fun bounty](https://make.fun/badge/best-flight-game-20261219-1200.svg)
![rank](https://make.fun/badge/best-flight-game-20261219-1200/tolezmani/arus-langit/rank.svg)
![reward](https://make.fun/badge/best-flight-game-20261219-1200/tolezmani/arus-langit/reward.svg)

Bounty: https://make.fun/bounty/best-flight-game-20261219-1200

An original desktop flight game in a single offline HTML file. You are the mail
pilot of a small island archipelago: pick one of three propeller planes, fly
three missions (a morning mail run, a medicine cargo drop, and a storm
rescue), thread the floating gate rings in order, mind the crosswind, fuel
and hull, drop cargo on the target zone, and bring her down gently on the
destination strip for an S/A/B grade. Between missions, spend points on
engine, tank and hull upgrades.

## How to play

Open `game/index.html` in a desktop browser (no server, no network needed),
or serve the folder with any static file server.

- **Arrow keys / WASD** — pitch (climb/dive) and roll/bank (banking turns you)
- **Shift / Ctrl** or **+ / −** — throttle up / down
- **Space** — drop cargo (medicine mission)
- **Mouse** — move to steer gently, or drag for stronger steering; click buttons
- **P / Esc** — pause · **R** — restart mission · **M** — mute

Fly through every ring in order (the next one glows gold), watch the stall
warning at low speed, and land on the striped strip at low speed with a
gentle descent. Hitting terrain or water, running out of fuel, or breaking
the hull ends the mission. The HUD shows ALT, SPD, HDG, FUEL, HULL, ring
progress, score, compass, minimap and instrument gauges; ATC radio messages
guide each leg.

Screenshot states for review: `game/index.html?shot=title`, `?shot=flight`,
`?shot=storm`, `?shot=landing`.

## Layout

- `game/index.html` — the whole game: one static file, canvas rendering,
  procedural WebAudio sound, no external assets and no network requests.
- `screenshots/` — four JPEG renders of the game (title, flight, storm,
  landing); the first by name is the cover.
- `main.ts` — hands the entry in: copies `game/` and `screenshots/` to the
  output directory and writes `dossier.json` with the vendored library.
  Run locally with `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`.
- `vendor/makefun-game.ts` — the make.fun kit library, copied unmodified.
- `LICENSE` — MIT.
[![make.fun · best-flight-game-20261219-1200](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/tolezmani/arus-langit/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/tolezmani/arus-langit/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
Entry for the make.fun bounty: https://make.fun/bounty/best-flight-game-20261219-1200
