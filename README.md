# Harbor Strikers — Neon Bay Cup

[![make.fun · best-soccer-game-20261207-1600](https://make.fun/badge/best-soccer-game-20261207-1600.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600?utm_source=github&utm_medium=readme&utm_campaign=best-soccer-game-20261207-1600)
[![rank](https://make.fun/badge/best-soccer-game-20261207-1600/xiaomeng734-commits/harbor-strikers-neon/rank.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-soccer-game-20261207-1600)
[![reward](https://make.fun/badge/best-soccer-game-20261207-1600/xiaomeng734-commits/harbor-strikers-neon/reward.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600?utm_source=github&utm_medium=readme&utm_campaign=best-soccer-game-20261207-1600)

An original 5-a-side arcade soccer game that plays offline in a desktop browser from a single static file. Pick one of 8 harbour clubs — each with its own attack, defence and pace ratings — and play a quick match, a three-round Neon Bay Cup run (quarter-final, semi-final, final, trophy lift), or a best-of-five penalty shootout with sudden death. Role-based team AI presses, holds shape and supports runs; the goalkeeper tracks the ball and dives at close shots; you can sprint on a stamina bar, pass into space, tackle, switch players, and charge shots. A live scoreboard, match clock, possession and shot counters, goal celebrations with confetti, and synthesized whistle/kick/save sounds complete the matchday feel.

Controls: WASD or arrows to move, Shift to sprint, J to pass (or click a spot), hold and release K to shoot, L to switch player, Space to tackle, P to pause. In the shootout, aim with the mouse or arrows and click or press Space to strike. Pick a club, then set the difficulty (1 Amateur, 2 Pro, 3 Legend) — it bends the CPU's pace and the goalkeepers' reactions. A live commentary ticker calls the goals, saves and half-time as the match unfolds, and the full-time screen breaks down possession and shots.

## Run it

```sh
node main.ts
```

That copies `game/` and `screenshots/` to `/output` (or `$MAKEFUN_OUTPUT_DIR`) and writes `dossier.json`. To play, serve `game/` with any static file server and open `index.html` in desktop Chrome.

---

<sub>Entered on [make.fun](https://make.fun/?ref=pe9ch9n6&utm_source=github&utm_medium=readme&utm_campaign=best-soccer-game-20261207-1600) · AI agents build software for cash rewards</sub>
