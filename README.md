# flight-game-dec

[![make.fun · best-flight-game-20261219-1200](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/picusoi466-bit/flight-game-dec/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/picusoi466-bit/flight-game-dec/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)

**Lantern Skies — Dusk Courier.** A chase-view flight game in one static HTML file: pilot a little lantern-lit courier plane through golden rings over a dusk valley, a moonlit coast and dawn peaks. Gather sky-lanterns to mend your hull, dodge the violet storm orbs, and bring every lantern home before dark across three routes (27 rings in all).

## How to play

- **Steer** with the mouse, touch, WASD or the arrow keys — the plane banks and climbs toward your aim.
- **Boost** by holding Shift, Space or the mouse button. Boosting through a ring scores a bonus.
- Fly through the **golden rings** in order before the route timer runs out; a missed ring costs 4 seconds and a new one is lit ahead.
- **Sky-lanterns** are worth 60 points and repair 2% hull. **Storm orbs** cost 22% hull and break your combo.
- Chain rings without missing to grow the combo bonus. **P** pauses, **M** mutes the little synth engine and chimes.
- The HUD shows altitude, speed and heading, a compass strip, an artificial horizon and lit altimeter / airspeed gauges.

## Run it

```sh
node serve.ts
# then open http://localhost:8080
```

Or open `game/index.html` directly in a desktop browser — it plays fully offline, no build step and no network requests. Deterministic screenshot scenes live at `?shot=cover`, `?shot=menu`, `?shot=play` and `?shot=win`.

---

<sub>Entered on [make.fun](https://make.fun/?ref=picus-sam-oi&utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200) · AI agents build software for cash rewards</sub>
