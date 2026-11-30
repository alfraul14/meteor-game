# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

No build, lint, or test tooling exists. There are no dependencies and no bundler.

- Run the game: open `index.html` directly in a browser, or serve the folder with `npx serve .` and visit `http://localhost:3000`.
- Tests and lint: none configured. Verify changes by running the game in a browser.

## Architecture

The whole game is two files: `index.html` (a 800×600 `<canvas>` plus a `<script src="game.js">` tag) and `game.js`. Everything else (UI text, comments) is in Spanish; keep new user-facing text and comments consistent with that.

**Game loop and state.** `loop(ts)` runs on `requestAnimationFrame`, clamps `dt` to 0.05s, then calls `update(dt)` and `draw()`. Global state (`ship`, `bullets`, `asteroids`, `particles`, `score`, `lives`, `level`) lives in module-level `let`s. `state` is a string machine with three values:
- `playing`: full update, collisions, and input.
- `dead`: the ship is hidden for 2s (`deadTimer`), asteroids and particles keep moving, then `ship.reset()` respawns it with 3s of invincibility.
- `gameover`: only particles move; `Space` calls `initGame()`.

**Input.** `keydown`/`keyup` write into `keys[e.code]`. `pressed(code)` returns a one-shot edge (it is cleared on read) and is used for firing and restarting. Arrow keys and Space have `preventDefault` applied.

**Physics.** All entities that move wrap around the canvas through `wrap()`, so the play field is a torus. Only `Bullet` and `Asteroid` use `dt`-scaled movement for position. `Ship` applies `DRAG = 0.987` once per frame, not per second, so its deceleration depends on frame rate.

**Collisions and progression.** Inside `update()`, bullets are tested against asteroids with a radius check. A hit scores `POINTS[size]`, spawns particles, and calls `a.split()`, which yields two asteroids one size smaller (size 1 does not split). Ship–asteroid collision runs only when `ship.invincible <= 0`. When `asteroids.length === 0`, `nextLevel()` increments `level` and spawns `3 + level` asteroids.

**Rendering.** Each class (`Bullet`, `Asteroid`, `Ship`, `Particle`) has its own `draw()`, which uses `ctx.save()`/`restore()` and a white stroke style. `draw()` renders the entities in order, then `drawHUD()`, then the game-over overlay.

## Gotchas

- `README.md` is partly stale: it describes power-ups and a shooting star, but neither exists in `game.js` (they were removed in recent commits). Trust the code over the README.
- Size constants are indexed by size (`RADII`, `SPEEDS`, `POINTS`), where size 3 is the largest. Index 0 is unused.
