# Open Questions

These need to be resolved before moving to implementation planning.

---

## Config

**Q1: YAML tooling approach**
YAML is the preferred config format. How is it parsed in the browser?
- Option A: `js-yaml` loaded as a script tag — no build step, one small dependency
- Option B: Introduce a build step (e.g. Vite) — more tooling, unlocks bundling and imports

---

## World / Outdoor Navigation

**Q2: Block depth navigation**
Blocks are 1–2 tiles deep. Does depth become a navigation dimension (player can move front-to-back within a block), or is it only a visual/config detail (depth determines which side of the street a door faces, but the player stays on one plane)?

**Q3: Road/separator crossing trigger**
When crossing a separator to move to the next block, does the player need to be at a designated crosswalk point, or can they cross anywhere along the separator row?
- Option A: Crosswalk only — more realistic, natural trigger point for animation
- Option B: Anywhere — simpler to implement

**Q4: Block transition animation duration**
- Option A: ~150ms — snappy, game-feel
- Option B: ~400ms — cinematic, more grounded

**Q5: Pre-wipe pan**
Before the black wipe plays, should the camera briefly pan/scroll in the direction of travel to reinforce motion?
- Option A: Include — stronger sense of direction
- Option B: Skip — simpler, wipe alone is sufficient

---

## Characters

**Q6: Character customization model**
Should the character selection screen offer only preset characters defined in the config, or also allow free color-picking (shirt, pants, skin)?
- Option A: Presets only — simpler, designer-controlled
- Option B: Free customization — more expressive, more complex UI
- Option C: Presets as starting points + free adjustment

---

## Resolved

| Decision | Resolution |
|----------|------------|
| Config format | ASCII map file + screen definition files + YAML config |
| Navigation model | Graph of maps with explicit directed transitions; no implicit stack |
| Hierarchical maps | Any map can link to any other map; same file format at every level |
| Multi-floor interiors | Supported — staircase tile transitions to a separate floor map |
| Screen grid dimensions | `screen_cols: 12`, `screen_rows: 8`, `cell_size_pixels: 64` (canvas = 768×512) — all configurable |
| Canvas size | Derived from grid: `width = screen_cols × cell_size_pixels`, `height = screen_rows × cell_size_pixels` |
