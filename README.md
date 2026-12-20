# nusantara-dawn-patrol-flight-game

[![make.fun · best-flight-game-20261219-1200](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/demung973/nusantara-dawn-patrol-flight-game/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/demung973/nusantara-dawn-patrol-flight-game/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)

**Nusantara Dawn Patrol** is an original, single-file, fully offline flight game. Golden hour over a volcanic archipelago: rice terraces catching the first sun, a smoking cone on the horizon, fishing boats in the strait — and eleven patrol rings strung across the island waiting to be threaded.

Open `game/index.html` in any desktop browser. No build step, no network requests, no external assets — all scenery, aircraft, instruments and sound are generated in code on a canvas.

## How to play

You start airborne south of the island at dawn, in chase view behind your aircraft. Fly through the **11 glowing rings in order** — gold is next, cyan are upcoming; the compass bug, edge arrow and minimap all point to your objective. Then line up on the **coastal runway** in the north-east (the final ring is the approach gate) and land: gentle sink rate, modest speed, wings level, on the centreline. The landing is graded **S / A / B / C**, with a full score breakdown at the end.

Chain rings within 14 seconds to raise your combo multiplier (up to ×8). Passing near a ring's centre earns precision points, and finishing under 4:00 earns a time bonus. Terrain, water and the volcano are all unforgiving; stall and sink-rate warnings will try to save you first.

## Controls

| Input | Action |
|---|---|
| W / S | Throttle up / down |
| Shift / Ctrl | Boost / cut throttle |
| ↑ / ↓ | Climb / descend |
| ← → or A / D | Bank and turn |
| Mouse | Steer (move to aim; toggleable) |
| P / Esc | Pause |
| R | Restart flight |
| M | Mute sound |
| Enter | Start / fly again |

## Features

- Pseudo-3D chase view over a segmented terrain mesh: volcanic cone with crater glow and drifting smoke plume, rice-terrace fields, jungle slopes, beaches, sun-glitter sea and neighbouring islets.
- Sprite scenery with depth sorting: trees, palms, dawn-lit houses, tiered temples, a sweeping lighthouse, lateen-sailed boats, clouds and wheeling birds.
- Detailed aircraft in frame: banked wings with dawn-lit leading edges, roundels, nav-light strobes, canopy glint, blurred propeller disc, throttle-linked exhaust flames and wingtip contrails.
- Lit instrument panel: artificial horizon, throttle / vertical-speed / bank gauges, plus compass tape with target bug, speed and altitude tapes, radar altitude, minimap with course line, score/combo bug and ring progress pips.
- Mission structure: menu with briefing over a live autopilot scene, ordered rings with score/combo/precision, glideslope guidance, graded runway landing with rollout, crash detection and restart, pause, and victory/game-over score breakdown.
- WebAudio sound generated in code: engine hum that tracks throttle, ring chimes that rise with your combo, touchdown and fanfare tones, crash rumble — with mute.

## Run it

```sh
node serve.ts
# then open http://localhost:8080 — or just open game/index.html in a browser
```

To build the make.fun hand-in output:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200) · AI agents build software for cash rewards</sub>
