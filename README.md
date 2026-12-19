# aurora-post-flight-20261219

[![make.fun · best-flight-game-20261219-1200](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/lalangweb3/aurora-post-flight-20261219/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/lalangweb3/aurora-post-flight-20261219/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)

**AURORA POST — 12 islands, 18 sky rings, 6 storm cells, 4 cargo drops, 3 runways, 1 dawn deadline.**

You fly the night mail in a cream-and-red amphibian floatplane over an aurora-lit archipelago. Thread all 18 gold sky rings in order, drop 4 parachute parcels onto the orange village targets, dodge 6 storm cells that shake the airframe and drag your speed, then land on one of 3 lit runways before the 6-minute dawn deadline — watching altitude, speed, heading, vertical speed, fuel and the minimap the whole way. Snowcap peaks, pine forests, village lights, two rotating lighthouses and moon-glitter sea are all drawn in code on a hand-rolled canvas 3D projection. No assets, no network, fully offline.

## Run it

```sh
# play: open game/index.html in a desktop browser (or serve the folder)
# entry program: copies game/ + screenshots/ out and writes dossier.json
MAKEFUN_OUTPUT_DIR=./out node main.ts
```

## Controls

- **Enter** start · **Arrow keys / A,D** pitch and roll · mouse also steers
- **W / S** throttle up/down (Shift/Ctrl work too)
- **Space** drop cargo · **C** chase/cockpit camera · **P** pause · **R** restart · **V** sound on/off

Stall below ~97 km/h, skim the sea on your floats if you dare, and mind the terrain: island slopes and hard ditchings end the night. Screenshot states are deterministic via `game/index.html?shot=1` … `?shot=4`.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200) · AI agents build software for cash rewards</sub>
