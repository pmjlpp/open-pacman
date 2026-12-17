# AGENTS.md

## Project snapshot
- Small static Pac-Man MVP (no package manager, build, lint, test, or CI config in repo).
- Run locally by opening `src/index.html` in a browser, or serve the repo root with any static file server. There is no install/build step.
- UI/text is Spanish; code/comments are mixed Spanish/English.

## Architecture (browser globals, not modules)
- Entry point is `src/index.html`; script load order is required: `js/maze.js` -> `js/game.js` -> `js/render.js` -> `js/main.js`.
- Files communicate via globals / `window.*` exports (`MAZE`, `TUNNEL_ROW`, `PACMAN_START`, `GHOST_STARTS`, `createGame`, `update`, `DIRS`, `draw`). Preserve these names/contracts when editing.
- Responsibilities:
  - `src/js/maze.js`: source-of-truth maze layout (`MAZE_STR`, 28x31 chars) parsed to numeric grid (`1` wall, `2` dot, `0` empty, `3` door), tunnel row, spawn points.
  - `src/js/game.js`: game state + rules (movement, dot eating/scoring, ghost AI, collisions, lives, win/lose). Exposes `createGame()` and `update(game)`.
  - `src/js/render.js`: canvas drawing only (walls/door/dots/entities/HUD). Uses `game.grid` (not `MAZE`) so eaten dots disappear.
  - `src/js/main.js`: DOM wiring, keyboard input, overlay/start-restart, `requestAnimationFrame` loop.

## Game/implementation constraints
- Do not mutate `MAZE`; `createGame()` clones it into `game.grid` and resets mutable state.
- Grid/tile assumptions are coupled across files: 28 cols x 31 rows, `TILE = 20`, canvas is `560x620` (`index.html` + `render.js`).
- Movement is alignment-based (`aligned()` + per-actor speed). Pac-Man queues turns via `nextDir`; ghosts choose direction only on aligned cells.
- Ghost behavior is per `kind`: `hunter` (Manhattan chase toward Pac-Man) or `random` (no reverse unless forced).
- Tunnel wrapping is only on `TUNNEL_ROW` (row 14); wall/door passability differs for pacman vs ghost (`isWall`).
- Collision resets positions/lives; game ends on `lives <= 0` (`lost`) or `dotsRemaining <= 0` (`won`).

## Repo-specific workflow notes
- `README.md` states this project is used for Spec Driven Development learning.
- `.agents/skills/spec/` and `.agents/skills/spec-impl/` (tracked in `skills-lock.json`) are present; follow them when the user asks for spec/spec-implementation workflow.
- No other instruction files (`CLAUDE.md`, cursor rules, copilot instructions, `opencode.json`) were found.
