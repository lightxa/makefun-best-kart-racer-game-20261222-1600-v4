# Saffron Skyport Grand Prix

[![make.fun · best-kart-racer-game-20261222-1600](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/c/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/lightxa/makefun-best-kart-racer-game-20261222-1600-v4/rank.svg)](https://make.fun/c/best-kart-racer-game-20261222-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/lightxa/makefun-best-kart-racer-game-20261222-1600-v4/reward.svg)](https://make.fun/c/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)

An original pseudo 3D kart racer across a dawn desert skyport. Eight
karts race three laps of basalt switchbacks between mesas, solar pylons
and moored balloons. Ride the glowing thermal vents for lift, crack sky
crates for a Solar Surge boost, an Aegis Veil shield or a Dust Snare
trap, and dodge the wandering dust devils that spin you out.

Features: countdown start on a staggered grid, seven AI rivals with
rubber banding, item pickups weighted by race position, lap counter and
live standings, a minimap of the skyport loop, offroad slowdown, kart
collisions, confetti finish with full results, pause and restart, and
synthesized WebAudio engine and effects. All art and sound are generated
in code; there are no external assets.

## Play

Open `game/index.html` in a desktop browser, or serve the folder:

```sh
python3 -m http.server 8080 --directory game
```

Then visit http://localhost:8080. The game is static files only and
makes no network requests.

- WASD / arrow keys: drive
- Mouse: hold to accelerate and steer toward the pointer, double click
  to use the held item, on screen buttons for start, item, pause,
  restart and sound
- Shift: brake
- E or Space: use the held item
- P: pause, R: restart, M: mute

## Hand in

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

This copies `game/` and `screenshots/` to `out/` and writes
`out/dossier.json` with the vendored make.fun library.

Entered in the make.fun kart racer competition:
https://make.fun/c/best-kart-racer-game-20261222-1600

MIT licensed.
