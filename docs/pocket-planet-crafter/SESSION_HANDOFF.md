# Pocket Planet Crafter — Session Handoff

## Status
- `site/prototypes/pocket-planet-crafter/v4.html`: **current latest build** (HUD overhaul, 140×100 map, fog of war, shared storage + cargo crafting, ground drops). Passes `node --check` and logic tests; playtested by the user (survival pressure feels good; combined storage+cargo crafting and ground dropping confirmed working).
- `site/prototypes/pocket-planet-crafter/v1.html`, `v2.html`, `v3.html`: earlier playable iterations kept in the repo.
- `site/index.html`: updated to feature `v4.html` as Latest and link `v3.html`, `v2.html`, `v1.html`.

## v4 Summary (Current Build)
- **HUD Overhaul:**
  - Horizontal top bar for the 4 terraform stats (`Heat`, `Pressure`, `Oxygen`, `Biomass`).
  - Large bottom survival bars (`Oxygen`, `Water`, `Food`) that pulse red when low.
  - Compact bottom-right `CARGO` box; toggleable `Controls (H)` popup.
  - Base panel (`#craft`) appears only while standing inside the base ring (`BASE_R = 3.5`), and the machine placement toolbar hides when carrying no crafted machines.
- **Map & Fog of War:**
  - Expanded map to `140×100` (`TS = 32`) with zone glacier walls at elliptical distance `22–23.5` (melts at Heat 15) and `42–43.5` (melts at Heat 40), and scaled-up node/wreck counts across all 3 zones (12 wreck blueprints total: 2 in Zone 1, 5 in Zone 2, 5 in Zone 3).
  - Tile and minimap fog of war (`seen`), revealed in a 9-tile radius as you explore and blocked behind unmelted glacier walls.
- **Storage, Crafting & Survival Tuning:**
  - Shared total base storage cap: `30` at start, `+20` per active Storage Container within 9 tiles of base.
  - Crafting at base draws from **both Base Storage and Cargo** (`avail`, `spend`, `canFitCraft`) and auto-unloads freed cargo into storage (`unloadCargo`) so full storage + full cargo no longer deadlocks recipes.
  - Ground item dropping & pickup: click any resource chip in Cargo or Base Storage to drop `1` (`Shift+click` drops all) onto the ground nearby; click or press `E` / `Space` near a dropped item to pick it back up.
  - O₂ canisters auto-consume only when suit O₂ drops to `<= 6`; restored meters clamp to max; `autoConsume` at base falls back to cargo water/food if storage is empty.
  - Water and Food drain continuously (`0.55` / `0.38` per s away, `0.17` / `0.11` per s at base; 60% move speed if 0 at base, blackout away from base).
  - Machine rates: `0.01`/s tier 1, `0.035`/s tier 2, with `12%` per-machine cost scaling.

## Earlier Iterations (v1–v3)
- **v1 (`v1.html`):** Initial 2D top-down greybox with WASD movement, mining, recipe crafting anywhere, free machine placement, glacier melts, lakes, grass, and trees.
- **v2 (`v2.html`):** Added Oxygen/Water/Food survival meters, craftable supplies in cargo, Recycler upgrade, slower machine rates, and wreck blueprint gating.
- **v3 (`v3.html`):** Added constant Water/Food drain, base-only crafting, crafted machines taking cargo slots, limited base storage, and scarcer/slow-respawning ore nodes.

## Next Ideas (v5+)
- Difficulty modes (casual / normal / hard survival drain rates).
- Base stations (`Fabricator`, `Life Support`, `Greenhouse`, etc.) where standing at a station opens its recipes (consistent with the current base-proximity panel).
- Better food and water sources (seed pods, greenhouse) replacing placeholder silica/ice recipes.
- Power, day/night, save game, sound, and picking a differentiating twist from `docs/pocket-planet-crafter/concept.md`.
