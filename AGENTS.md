# AGENTS.md

Pac-Man clone in plain Vanilla JS + HTML + CSS. No build step, no package.json, no tests, no linter.

## Running

- Open `src/index.html` directly in a browser (classic `<script>` tags, no modules, so `file://` works).
- Or serve statically: `python3 -m http.server` from `src/` and visit `/index.html`.
- There is no compile/lint/test command. Verify changes by loading the page and playing.

## Architecture / wiring

- **Script load order is load-bearing** (`src/index.html:19-22`): `maze.js → game.js → render.js → main.js`.
- Everything is global via `window.*` — no `import`/`export`. `maze.js` exports `MAZE`, `TUNNEL_ROW`, `PACMAN_START`, `GHOST_STARTS`; `game.js` exports `createGame`, `update`, `DIRS`; `render.js` exports `draw`. `main.js` runs the rAF loop and reads these globals. Don't convert to ES modules without reordering the scripts.
- `render.js` depends on `DIRS` from `game.js` (loaded before it). Keep that dependency direction.
- `game.js` depends on maze globals; `main.js` depends on `createGame`/`update`/`draw`/`MAZE`.

## Maze & rendering invariants

- Grid is **28 cols × 31 rows**, tile size 20px → canvas `560×620` (`src/index.html:11`). Keep these in sync if you change either.
- Tile codes: `1` wall, `2` dot, `0` empty/free, `3` pen door (`parseTile` in `maze.js`). Pacman is blocked by walls + door; ghosts only by walls (`isWall`).
- `MAZE` is the pristine template and must never be mutated. `createGame` deep-copies it into `game.grid`; dots are eaten from `game.grid` only. Always render from `game.grid`, never `MAZE`.
- Movement uses fractional cell coords with speeds like `0.125` (1/8 cell/frame) so actors realign every 8 frames. Turn/direction logic only runs when `aligned()` is true — don't break that alignment contract.
- Tunnel wrap only happens on `TUNNEL_ROW` (row 14).

## Style conventions (match existing code)

- Code style is non-standard: spaces inside parens/calls, e.g. `if ( aligned( p.x ) )`, `ctx.fillText( 'x', 8, 4 )`; single quotes; heavy spaced-out formatting. Follow surrounding style.
- Comments are in Spanish.

## Process

- The repo teaches Spec Driven Development (see `README.md`) using two skills, both pinned in `skills-lock.json`:
  - **`spec`** (`.agents/skills/spec/SKILL.md`) — guided spec designer. Use it for larger features: it asks clarifying questions, builds the spec section by section, and saves it to `specs/NN-slug.md` in **Draft** state. It never writes code; it ends by telling you to review and approve the spec.
  - **`spec-impl`** (`.agents/skills/spec-impl/SKILL.md`) — implements an **Approved** spec. Run it as `/spec-impl NN-slug`. It refuses specs whose state does not mean "Approved" (any language), creates/switches to branch `spec-NN-slug`, shows the objective/scope/plan/criteria, then implements the plan step by step pausing for diff review after each step.
- Workflow: author with `spec` → review and set state to `Approved` manually → implement with `spec-impl` → verify acceptance criteria → set state to `Implemented`.
- `specs/.spec-config.yml` controls automation (defaults shown): `AutoCreateBranch: true` (auto-create the branch) and `AutoCommitSteps: false` (never auto-commit; committing is the user's call).
