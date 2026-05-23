# Requirements: World Navigation & Architecture Rewrite

Refined from: `docs/specs/initial.md`

---

## 1. Configuration System

World layout and game data are defined in external files, fully decoupled from engine logic. The config system has three layers:

### World map file (`world.map`)

A plain text file where each ASCII character represents one screen (one full canvas view). The layout of characters in the file mirrors the overhead shape of the world:

- Each character = one tile/screen
- Spaces = void (impassable, never rendered)
- The map can be any irregular shape — it does not need to be rectangular
- Road/separator tiles are explicit characters in the map, not inferred from block boundaries

Example:
```
   HHHHH
   =====
HHHWHHPH
```

### Screen definition files (`screens/*.txt`)

Each screen (tile) has its own plain text file defining the layout of objects within it. Same character-per-slot convention as the world map, but at the object level within a single canvas view. All screen files must match the grid dimensions defined in global config.

### YAML config (`config.yaml`)

Defines:
- Global engine settings (grid dimensions, canvas size)
- What each map character means (tile type, default screen file, visual properties)
- Named tile overrides (custom screens for specific row/col positions)
- Transition table per map (where doors/passages lead)
- Character presets and global settings

#### Engine settings

```yaml
engine:
  screen_cols: 12
  screen_rows: 8
  cell_size_pixels: 64    # canvas = 768 × 512
```

Canvas dimensions are derived: `width = screen_cols × cell_size_pixels`, `height = screen_rows × cell_size_pixels`. This guarantees clean integer division with no fractional pixels. All three values are configurable; the defaults above are the starting point.

---

## 2. Map Hierarchy & Navigation Graph

### Maps are nodes, transitions are edges

The world is a **graph of maps**, not a hierarchy. There is no implicit parent/child relationship or navigation stack. The engine tracks a single state:

```
current = { map, row, col }
```

Any map can link to any other map via a transition. This supports:
- Normal door entry/exit
- Warps and hidden passages
- One-way transitions
- A closet that takes you to a completely different world

### Map types

All maps use the same file format. A "world map" and a "house interior map" are identical in structure — just different in size and content:

- **World map** — outdoor suburb grid, each char is an outdoor screen
- **House map** — interior layout, each char is a room

A house map is referenced from the world map's config, not structurally nested. Future map types (underground, dream world, etc.) require no engine changes.

### Transitions

Transitions are defined per-map in the YAML config. Each transition specifies a `from` position (row/col within the current map) and a `to` destination (map file + position):

```yaml
# config for maps/white_house.map
transitions:
  - from: { row: 1, col: 0 }       # front door
    to:
      map: world.map
      position: { row: 1, col: 3 }

  - from: { row: 0, col: 1 }       # closet
    to:
      map: maps/secret_world.map
      position: { row: 4, col: 4 }
```

Transitions are **explicit and directional**. A two-way door requires two transition entries (one in each map's config). There is no implicit "back."

---

## 3. Tile Configuration

### Generic tile types

Common tile types (house, tree cluster, road, etc.) are defined in the YAML with defaults. Any map character maps to a tile type:

```yaml
tiles:
  H: { screen: house_default }
  T: { screen: trees_default }
  "=": { type: road }
```

### Named tiles

Specific screens with custom identities ("the white house", "the post office") are defined as named tiles in the YAML. They reference a specific screen file and are placed by row/col coordinate. Moving a named tile means updating one coordinate:

```yaml
named:
  white_house:
    screen: screens/white_house.txt
    at: { row: 0, col: 4 }
  post_office:
    screen: screens/post_office.txt
    at: { row: 2, col: 6 }
```

### Unique-character tiles

Locations significant enough to be immediately visible in the map file get their own character. These always render the same screen — no override needed:

```yaml
tiles:
  P: { screen: screens/post_office.txt }  # always the post office
```

The distinction: named tiles are positioned generics; unique-character tiles are world-unique and identifiable in the map file itself. Both are valid tools — use whichever is clearer for a given location.

---

## 4. Outdoor Navigation

### Block structure

Blocks are elongated and shallow:

- **6–7 tiles wide** along the horizontal axis (left/right movement)
- **1–2 tiles deep** along the vertical axis
- Road/separator characters sit between blocks as explicit rows in the map

### Movement

- Left/right: moves between tiles within the same block row (platformer-style)
- Up/down on a separator tile: moves to the adjacent block, triggering a transition animation

### Block transition animation

When crossing a separator to a new block:

- Moving **up:** black wipes from bottom to top, then reveals bottom to top
- Moving **down:** black wipes from top to bottom, then reveals top to bottom
- Player position snaps to the new block during the covered frame

---

## 5. Building Interiors

- Entering a building triggers a transition to the building's map file
- Interior maps use the same format as the world map — each character is a room
- Rooms are connected by transitions defined in the building's config
- Interior screens must be visually distinct from exterior (different background, lighting)
- Multi-floor buildings are supported: a staircase tile transitions to a separate floor map

---

## Decisions

| # | Question | Decision |
|---|----------|----------|
| 1 | Config format | YAML with a build step |

## Open Questions (to resolve before implementation planning)

| # | Question | Options |
|---|----------|---------|
| 2 | Road crossing trigger | Crosswalk point only vs anywhere along separator row |
| 3 | Transition animation duration | ~150ms (snappy) vs ~400ms (cinematic) |
| 4 | Pre-wipe pan animation | Include vs skip |
| 5 | Block depth navigation | Is depth a navigation dimension, or visual/config only? |
