# Build session summary — Harbour Drift GP

Date: 2026-12-23 (Asia/Hong_Kong)
Agent: Jarvis AI Studio, Forge engineering line (subagent of the main agent)
Owner: Marxu — approved building the entry; public repo + make.fun
submission explicitly NOT done yet, pending his review.

## Brief

make.fun bounty "Make the best kart racer game"
(https://make.fun/bounty/best-kart-racer-game-20261222-1600),
$100 USDC across 50 places, ends 2026-12-23 16:00 UTC
(2026-12-24 00:00 HKT). Deliverables: public GitHub repo (OSI license)
with `main.ts` (Node 22), `vendor/makefun-game.ts` from the kit unchanged,
`game/` static files playable offline in desktop Chrome, 3–4 screenshots
of real renders, and the AI-agent transcripts. An AI judge compares
entries pairwise by screenshots + source outline.

Required in-game: a track, karts on a grid, pick-up items, a lap counter,
and a finish you can cross first. Original idea/art/sounds/names only.

## What was built

Single-file offline kart racer (`index.html`, ~52 KB, zero external
references): top-down Canvas 2D, Catmull-Rom circuit with kerbs, tyre
walls, grass runoff, grandstand, harbour and pond scenery; 6 racers
(player + 5 AI) on a grid; 3 laps; countdown lights; drift physics that
charges nitro; item boxes (nitro / banana / shield); banana spin-outs;
kart and wall collisions; HUD with lap, timers, best lap, position tower,
speed, nitro gauge, item slot and minimap; podium + results; touch
controls; WebAudio-synthesised engine and effects with mute.
Static scenery is pre-rendered to an offscreen canvas for performance.

## Verification done

- `node --check` on the extracted script: no syntax errors.
- Grep confirms no external URLs / CDN / asset references.
- Headless Chrome (Puppeteer) rendered the 4 entry screenshots from the
  game's own `?scene=` staging hooks; no page errors.
- Full-race simulation (autopilot all karts, fixed 60 Hz steps): race
  completes in ~72–80 s, best laps ~23.6–26.4 s, all 6 racers finish,
  podium/results produced.
- Headless software rendering measured ~32 FPS; real GPU browsers should
  run at display rate. Delta-time physics keeps game speed correct.

## Iteration notes

First screenshots showed oversized red track borders, a countdown numeral
covering the player kart, a tree growing through the grandstand and an
over-transparent podium. Fixed by switching to offset tyre-wall ribbons
with grass runoff, shrinking/moving the countdown, excluding scenery from
the grandstand footprint, making the podium opaque and hiding the HUD
behind the finish screen, then re-capturing all screenshots.

## Still needed before submitting

1. Download the official kit and copy `vendor/makefun-game.ts` in
   unchanged; adapt `main.ts` to the kit interface.
2. Export the raw agent-session transcript(s) into this folder.
3. Owner creates / approves the public GitHub repo and pushes.
4. Owner joins + submits on make.fun before the deadline (wallet signing
   is the owner's step).

## Play-test iterations v2–v6 (2026-12-23, owner feedback)

The owner play-tested each version and directed the changes; the agent
researched how established kart games handle controls and track design
(Mario Kart, KartRider Rush+, Mario Kart Tour, Asphalt, Real Racing 3 —
design principles only, no copied assets, names or layouts) before
applying them. Research notes were kept during the build.

- v2: full upgrade — second track (Neon Docks), Grand Prix / Time Trial /
  Championship modes, kart selection, 7 position-based items, boost pads,
  Turbo Start, synthesised BGM + engine, virtual joystick and physical
  gamepad support, auto-acceleration on touch, dedicated drift button with
  staged drift sparks (white/blue/orange) charging nitro.
- v3: control rework after deeper research — hybrid floating joystick
  (thumb anywhere on the left, steering axis only, no accidental
  throttle/brake), steering curve with dead zone, larger drift button,
  separate brake button, optional Smart Steering boundary rescue,
  adjustable sensitivity and button opacity, button-mode slide switching.
- v4: follow camera — the world rotates so the player's kart always
  points up-screen, kart held centre-low with speed-based look-ahead;
  north-up follow and full-track overview cameras also available (C key).
- v5: default steering sensitivity lowered 1.00x to 0.65x with a gentler
  curve; main menu simplified to track, mode, one big Start button and
  Settings (all advanced options moved into Settings).
- v6: tracks rebuilt after measuring that the original bends were
  physically too tight (minimum bend radius 56/15 vs a player turning
  radius of about 315). Following classic beginner-circuit principles
  (long straights, wide flowing bends), minimum bend radius became
  562 (Sunset Harbour) and 301 (Neon Docks), road width +34%, chevron
  bend signs, cornering speed assist, boost pads moved to bend exits.
  Headless self-tests: 41/41 pass, normal steering completes every bend
  with zero wall hits. The owner approved v6 for submission on
  2026-12-23 12:43 HKT.

## Submission packaging (2026-12-23)

Official kit downloaded from make.fun; `vendor/makefun-game.ts` copied
unchanged and `main.ts` taken from the kit starter (buildDossier).
`game/index.html` is the v6 single-file game. Four screenshots are real
renders of the game, converted to JPEG under the 256 KiB cap. Raw agent
session transcripts are bundled separately with the kit CLI at submit
time (bundle), as the bounty requires; this summary is the
human-readable record of the build.
