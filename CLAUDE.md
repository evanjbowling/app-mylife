# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the App

No build process or dependencies required. This is a single-file static HTML application.

- Open `index.html` directly in a browser, or
- Serve locally: `python3 -m http.server 8000` then visit `http://localhost:8000`

## Architecture

The entire application lives in `index.html` — a vanilla HTML5 canvas game with no external libraries or build tools.

**Game state** is managed through three global objects:
- `player` — position (x, y), dimensions, speed
- `map` — current tile index, total tile count
- `time` — `isDay` boolean, current hour

**World structure:** 26 explorable tiles (indices 0–25), each defined in the `tiles` object as an array of objects (houses, trees, special locations). Tile transitions happen at canvas edges — when the player walks off the right/left boundary, `currentTile` increments/decrements.

**Rendering pipeline:** All drawing happens in `draw()`, called on every input event. It draws layers in order: sky → ground → tile objects → player → celestial body (sun/moon).

**Key drawing functions:**
- `drawHouse(ctx, x, y, options)` — configurable colors, door, windows, roof style
- `drawTree(ctx, x, y)` — trunk + foliage
- `drawRink(ctx, x, y)` — ice skating rink with perspective trapezoids and goal nets
- `drawPlayer(ctx, x, y)` — stick figure character

**Input:** Arrow keys and WASD via `keydown` listener; on-screen buttons trigger the same `movePlayer()` function. `toggleTime()` switches `isDay` and redraws.

**Canvas:** 800×600px fixed size, no scaling or responsive behavior.

## Commits

Use [Conventional Commits](https://www.conventionalcommits.org/). Format: `type: description` (e.g. `feat: add character selection screen`, `fix: prevent player walking into sky`, `docs: update open questions`). Do not add `Co-Authored-By` trailers.
