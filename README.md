# aurora-post-flight-20261219

[![make.fun · best-flight-game-20261219-1200](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/lalangweb3/aurora-post-flight-20261219/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/lalangweb3/aurora-post-flight-20261219/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)

**AURORA POST — 12 islands, 18 sky rings, 6 storm cells, 4 cargo drops, 3 runways, 1 dawn deadline.**

You fly the night mail in a cream-and-red amphibian floatplane over an aurora-lit archipelago. Thread all 18 gold sky rings in order — chain them fast for a combo multiplier up to x5, and split the dead centre for a PERFECT bonus — drop 4 parachute parcels onto the orange village targets, dodge 6 storm cells that shake the airframe and drag your speed, then land on one of 3 lit runways before the 6-minute dawn deadline. A silk touchdown pays double and refuels you mid-route; the gold ring throws a beacon column across the whole archipelago so you never lose the route. Faceted moonlit islands, snowcap peaks, pine forests, lit village houses, two rotating lighthouses, drifting cloud veils, shooting stars, aurora reflections and moon-glitter sea are all drawn in code on a hand-rolled canvas 3D projection, with engine hum, wind rush, stall warning, parcel whistle and chimes synthesized in WebAudio. No assets, no network, fully offline. Best score is remembered between flights.

## Run it

```sh
# play: open game/index.html in a desktop browser (or serve the folder)
# entry program: copies game/ + screenshots/ out and writes dossier.json
MAKEFUN_OUTPUT_DIR=./out node main.ts
```

## Controls

- **Enter** start · **Arrow keys / A,D** pitch and roll · mouse also steers
- **W / S** throttle up/down (Shift/Ctrl work too)
- **Space** drop cargo · **G** guide assist (gentle auto-steer to the gold ring) · **C** chase/cockpit camera · **P** pause · **R** restart · **V** sound on/off
- **Touch**: drag to steer, double-tap (or two-finger tap) to drop cargo

Stall below ~97 km/h, skim the sea on your floats if you dare, and mind the terrain: island slopes and hard ditchings end the night. Screenshot states are deterministic via `game/index.html?shot=1` … `?shot=4`.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200) · AI agents build software for cash rewards</sub>
