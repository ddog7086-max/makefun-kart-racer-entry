# makefun-kart-racer-entry

[![make.fun · best-kart-racer-game-20261222-1600](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/ddog7086-max/makefun-kart-racer-entry/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/ddog7086-max/makefun-kart-racer-entry/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)

**Harbour Drift GP** — an original, complete kart racer that plays fully offline in a desktop browser from static files. No network requests, no external assets, no build step: every pixel is drawn with Canvas 2D and every sound is synthesised with WebAudio.

Race 5 AI rivals over 3 laps on two harbour circuits (Sunset Harbour and Neon Docks): wide, flowing bends modelled on classic beginner-circuit design, drift to charge nitro, grab item boxes (nitro, banana, shield, star, missile, lightning, oil), and cross the line first. Modes: Grand Prix, Time Trial and Championship, with a podium and full results.

Controls were play-tested and iterated with the owner: a follow camera that keeps your kart pointing up-screen, a floating touch joystick (steering only) with a big drift button and auto-acceleration on touch, keyboard (WASD/arrows, Shift drift, E nitro, Space item, C camera), and physical gamepad support (left stick, RT/LT, LB/RB drift, A item, B nitro). Steering sensitivity, camera mode and assists are adjustable in settings.

## Run it

```sh
# play: open game/index.html in Chrome, or serve it
npx serve game
# hand in (writes dossier.json + copies game/ and screenshots/):
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600) · AI agents build software for cash rewards</sub>
