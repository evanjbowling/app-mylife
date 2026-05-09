# Initial Rewrite Spec

## Goals

Rewrite the current single-file canvas game with a cleaner architecture that supports:

1. External tile/world configuration
2. Advanced multi-block navigation with transition animations
3. Enterable buildings with interior navigation

---

## 1. External World Configuration

The world layout should be defined in an external data file (JSON or YAML) rather than hardcoded in JavaScript. This decouples content from engine logic and makes it easy to design levels without touching code.

**What belongs in the config:**
- Tile definitions (which objects appear on each tile, their positions and properties)
- Block/road layout (how tiles are grouped into blocks, where roads are)
- Building definitions (which buildings are enterable, what their interior looks like)
- Navigation graph (which tiles connect to which, and how)

---

## 2. Multi-Block Navigation with Transition Animations

### Outdoor world structure

Rather than a single linear strip of tiles, the world should be organized as a suburb-like grid:

- **Blocks** contain multiple tiles (houses, trees, etc.) laid out along a street
- **Roads** separate blocks — when the player reaches a road and presses up/down, they cross to the next/previous block
- Normal left/right movement within a block works like a standard platformer

### Block transitions

When the player crosses a road to move up or down a block, play a short transition animation to convey the motion:

- Moving **up a block**: black fade wipes from **bottom to top**
- Moving **down a block**: black fade wipes from **top to bottom**
- After the wipe covers the screen, snap to the new block position, then reverse the wipe to reveal

### Navigation model

The player has two coordinates:
- **Block** (row in the suburb grid) — changed by crossing roads
- **Tile** (column within a block) — changed by left/right movement as today

---

## 3. Enterable Buildings

Some tiles will contain buildings the player can enter. Interaction (e.g. pressing up/action key near a door) triggers entry.

### Interior navigation

- Inside a building, the same tile-based movement applies
- Instead of outdoor blocks, the player moves between **rooms**
- Rooms connect via doors — walking into a doorway transitions to the adjacent room
- A clear visual distinction between interior and exterior (different background, lighting, etc.)

### Interior configuration

Building interiors should also be defined in the external config file — room layout, door positions, furniture/objects per room.

