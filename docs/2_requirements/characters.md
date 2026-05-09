# Requirements: Characters

Refined from: `docs/specs/characters.md`

---

## 1. Character Selection Screen

On game start, before the world loads, the player is presented with a character selection screen. The available characters are defined entirely by the config file — the engine renders whatever presets are configured.

---

## 2. Character Config

Character presets live in `config.yaml` alongside world config:

```yaml
characters:
  presets:
    - name: Default
      shirt: "#4a90d9"
      pants: "#555555"
      skin: "#f5c5a3"
    - name: Red Shirt
      shirt: "#cc2200"
      pants: "#222222"
      skin: "#f5c5a3"
```

Each preset defines the three configurable appearance properties:
- `shirt` — shirt color
- `pants` — pants color
- `skin` — skin tone

---

## Open Questions

| # | Question | Options |
|---|----------|---------|
| 1 | Customization model | Presets only vs free color-picking vs presets as starting points + free adjustment |
