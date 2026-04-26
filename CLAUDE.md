# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the Games

No build step. Open any HTML file directly in a browser:

```bash
open tennis.html
open tictactoe.html
```

## Repository Structure

Each game is a **single self-contained HTML file** — HTML, CSS, and JS all in one file, no external dependencies except a Google Font loaded via `<link>`. No package manager, no bundler, no framework.

## Architecture: tennis.html

### Game Loop
`requestAnimationFrame` loop bootstrapped inside `document.fonts.ready.then(...)` to ensure the pixel font is loaded before first render. Delta time is capped at 50ms to prevent tunneling after tab backgrounding.

### State Machine
`gameState.screen` drives everything: `MENU → CUSTOMIZE → SERVE_SELECT → PLAYING → POINT_OVER → GAME_OVER`. All rendering and logic is gated on this value inside `gameLoop()`.

### Key objects
- `gameState` — screen, difficulty, serve phase, scores
- `playerConfig` — appearance choices (indices into color arrays) + handedness
- `player` / `opponent` — position, `animState`, `animTimer`, `swingDir`
- `ball` — position, velocity, `inPlay` flag, `currentSpeed`
- `tossBall` — separate object for the player-serve toss arc (active only during toss phase)

### Serve state machine
Player serve phases: `TOSS → SWING → IN_FLIGHT` (triggered by two Space presses).
Opponent serve phases: `OPP_WAIT → OPP_TOSS → OPP_SWING → IN_FLIGHT` (timer-driven, automatic).

### Animation system
Each character has `animState` (one of the `AnimState` enum values) and `animTimer` (ms). Swing states self-reset to `IDLE` when `animTimer` reaches 0. Arm angle is computed in `getArmAngle()` and lerped over the 300ms swing window using `t = 1 - animTimer/300`.

### Ball physics
- Hit angle derived from offset between `ball.x` and hitter's `x` at contact, capped at ±60°.
- `clampBallAngle()` adjusts `vx` after each hit so the ball always lands inside court bounds.
- Swept collision (comparing `prevY` vs current `y`) prevents tunneling at high speeds.
- Speed increases by 0.15 per rally exchange up to a per-difficulty cap.

### Auto-swing
Player swings automatically when ball enters a `HIT_ZONE_X = 55px` × `HIT_ZONE_Y = 30px` window around `PLAYER_Y`. Forehand vs backhand is determined by ball side relative to player, flipped for left-handed players.

## Git Workflow

**Commit and push to GitHub after every meaningful unit of work.** This is required — not optional — so that progress is never lost and any state can be restored.

What counts as a commit point: completing a feature, fixing a bug, finishing a refactor, or any change that leaves the code in a working state. Do not batch multiple unrelated changes into one commit.

Commit message format — one concise subject line describing *what changed and why*:

```bash
git add <specific files>
git commit -m "fix serve toss reset when ball falls before swing"
git push
```

Never use `git add -A` or `git add .` without first checking `git status` to confirm only intended files are staged.

Remote: `git@github.com:lukea11/retro-browser-games.git` (SSH, branch `main`).
