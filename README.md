[![make.fun · best-racing-game-20261202-2000](https://make.fun/badge/best-racing-game-20261202-2000.svg)](https://make.fun/bounty/best-racing-game-20261202-2000?utm_source=github&utm_medium=readme&utm_campaign=best-racing-game-20261202-2000)
[![rank](https://make.fun/badge/best-racing-game-20261202-2000/qx45624sa/apex-rush/rank.svg)](https://make.fun/bounty/best-racing-game-20261202-2000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-racing-game-20261202-2000)
[![reward](https://make.fun/badge/best-racing-game-20261202-2000/qx45624sa/apex-rush/reward.svg)](https://make.fun/bounty/best-racing-game-20261202-2000?utm_source=github&utm_medium=readme&utm_campaign=best-racing-game-20261202-2000)

# APEX RUSH — Sunset Circuit

Original top-down 2D racing game for the make.fun bounty
“Make the best racing game” (https://make.fun/bounty/best-racing-game-20261202-2000).

## Play

Open `game/index.html` in a desktop browser (Chrome recommended).
Single self-contained file — no network requests, works fully offline.

- **Enter** — start the race (3-2-1-GO countdown)
- **↑ / ↓** — accelerate / brake & reverse
- **← / →** — steer (WASD also works)
- **Space** — handbrake drift (leaves skid marks)
- **P** — pause · **R** — restart · **M** — sound on/off

## The game

- Sunset Circuit: a closed loop with sweepers, an S-section and a hairpin,
  red/white curbs, dashed centre line, checkered start/finish line,
  trees, tyre stacks and a grandstand.
- 3 laps against 3 AI rivals (NOVA, COMET, ORBIT), each on its own
  racing line, with rubber-banding. Bump-drafting works; collisions
  exchange speed without draining it.
- HUD: lap counter, race time, best/last lap, live position (1st–4th),
  speed in km/h, live minimap.
- Rules that matter: grass is slow, the barrier stops you (one thump,
  then you can drive back on), checkpoints at 25/50/75% of each lap —
  cut the track and the lap doesn't count. Wrong-way warning included.
- Synthesised engine/drift audio via WebAudio (no audio files).
- Finish screen with total time, best lap and per-lap times.

## Files

- `game/index.html` — the whole game (HTML + CSS + JS, ~31 KB)
- `screenshots/` — 4 real renders from headless-Chrome play-tests:
  1-menu.jpg, 2-start-race.jpg, 3-full-speed.jpg, 4-finish.jpg

## Verification (2026-12-03, headless Chromium + Playwright)

- `node --check` on the extracted script: OK. Zero external
  references / network requests (page `request` listener confirmed).
- Menu → Enter → countdown → racing; driving reaches 507 px/s
  (183 km/h in the straight-line test, 202 km/h top speed on track).
- Scripted auto-driver completed all 3 laps in ~36 s of race time,
  finishing 1st; lap counter, lap times, position and finish screen
  all verified; pause/resume and R-restart verified.
- No console errors or page errors in any run.

## Known notes

- Headless test runs slower than real time (rAF throttling in
  headless shell); on a real 60 fps desktop browser the game runs
  at full speed.
- Submitted to make.fun bounty “Make the best racing game” as APEX RUSH — Sunset Circuit.
