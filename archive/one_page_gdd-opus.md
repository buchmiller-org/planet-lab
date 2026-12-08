# TERRAFOLD — One-Page GDD (v0.1, working title)
*PC browser · Mouse & keyboard · Free on itch.io · Finite campaign, ~6–10 hrs · Sessions of 15–30 min*

## Pitch
**A merge game where you merge factories, not just items.** You drop onto a planet buried in toxic fog. You hand-merge raw materials into belts and machines, then build small factories that push the fog back. When a factory hums, **box-select it and fold it into a single tile.** Clearing the clutter is the reward. Your best builds become stronger nodes, and nodes merge too.

**Theme (can change):** Sci-fi terraforming. The fog is toxic atmosphere, beacons are terraformers, and compressed nodes are arcologies. Avoid flat geometric art so it doesn't look like *Shapez*.

## Design Pillars
1. **Merging never stops.** The core action is the same at minute 1 and hour 8: combine 2 identical pieces into 1 higher-tier piece. Only the scale changes: items → buildings → factories.
2. **Clutter turns into progress.** A messy board is temporary. Folding it away is the main milestone, and the freed space is immediately worth having.
3. **Your build matters.** Compression measures your factory and remembers the result. Efficient builds give stronger nodes.
4. **Respect the player.** No timers or energy bars, and nothing is ever destroyed. Undo covers every player action. Saves can be exported as text.

## Core Loop
| Scale | Loop |
|---|---|
| **30 sec** | Box-select matching pieces → **M** → merges cascade upward → the top tier of a resource chain *becomes a building piece* (Ore T4 = Belt, Crystal T4 = Merge Gate) → drop it on a matching placed building to upgrade it in place → watch throughput go up. |
| **5 min** | Beacon clears a fog patch → you find a deposit or ruin → build a mini-factory that feeds the beacon → reach the target rate → **box-select the factory → C** → preview shows rate and grade → **fold into a Node** → land is freed → expand into the new area. *About one fold per short session, which gives a natural stopping point.* |
| **1 hr (≈1 sector)** | Learn the sector's twist → build and fold several factories → **merge identical Nodes** (2 nodes become 1 node with combined rate, a bonus and half the footprint) → hit the sector's export goal → **the whole sector folds into one tile on the World Map** → connect it to other sectors with macro belts (same belt system, coarser grid) → the next sector's fog opens. |

## Key Rules
- **Merging:** pairs of 2. Bulk merge pairs up everything selected. Shift+M cascades all the way to the top. Locked pieces never merge.
- **Compression:** the selection must have at least one input and one output and must have run at the target rate for 30 s. The node keeps the selection's ports and its **measured rate**, plus a compactness bonus of up to +25% for a small footprint. The grade is shown *before* you commit. No decompressing in v1, but a weak node can still be merged into a better one.
- **Two scales only:** Sector (tile grid) and World Map (sector tiles + macro belts). No third zoom level.
- **Offline progress:** only Nodes produce, at their rate, capped at 8 h. Unfolded belts pause while you're away, which gives another reason to fold.
- **Undo:** the last 50 *player actions* (place, merge, scrap, compress). The running simulation is never rewound.

## Campaign (draft)
1. **Landing Site:** manual merging, first belts. *Tutorial, ≤10 min.*
2. **Basalt Shelf:** narrow, cramped terrain. *Teaches compression.*
3. **Geyser Fields:** deposits produce in bursts. *Teaches splitters and buffers.*
4. **Crystal Caves:** gates need a catalyst from another sector. *Teaches macro belts.*
5. **Twist TBD**
6. **Planet Core:** final fold. The planet becomes one tile, then credits.

## Controls
| Input | Action | Input | Action |
|---|---|---|---|
| LMB drag (empty) | Box-select | **M** / **Shift+M** | Merge pairs / cascade merge |
| LMB drag (piece) | Move / drop to upgrade | **C** | Compress selection (shows preview) |
| **B** + drag | Draw a belt path | **R** | Rotate |
| **Q** | Pick the hovered piece type | **X** / Del | Scrap (full refund) |
| **L** | Lock / unlock (protects from merging) | **Ctrl+Z / Ctrl+Y** | Undo / Redo |
| Scroll | Zoom (zoom far out to switch to World Map) | WASD / MMB drag | Pan |
| **J** | Recipe book / merge tree | Hover | Tooltip: tier, recipe, rate |

## Tech Guardrails
- **Rendering:** WebGL (e.g. PixiJS). The simulation runs at a fixed 10–20 ticks per second, separate from rendering.
- **Belts:** each belt segment keeps a queue of items instead of simulating each item's physics. Cap the number of live (unfolded) entities.
- **Nodes:** pure rate math. This is how CPU cost, offline progress and save size all stay small.
- **Saves:** JSON compressed with lz-string, written to IndexedDB, with a copy/paste export string. Include a save version from day 1.
- **Hidden tab:** pause the simulation and use the offline calculation when the player returns.

## Out of Scope for v1
Expeditions (Option B) · Carts/Trains/Airships vehicle tiers · combat, raids, decay, anything that destroys progress · procedural maps or endless mode · decompressing or entering nodes · blueprint copy/paste · mobile/touch · multiplayer, leaderboards, accounts, cloud saves · monetization beyond a tip link · story beyond flavor text · localization · modding · Steam build

## Prototype Test #1 (greybox, ~2 weeks)
One sector, 3 resource chains, belts and gates, box-merge, compress. **Pass if:** testers *keep merging after belts show up*, and pressing **C** gets a visible "ohhh" reaction. If it fails, rethink Pillar 1 before making any art.
