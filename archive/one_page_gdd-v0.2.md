# TERRAFOLD — Unified One-Page GDD (v0.2)
*PC Web Browser · Mouse & Keyboard Only · Free on itch.io · Finite 3–5 hr Campaign · 15–30 min Sessions*

## Pitch
**A belt-free merge game where you merge machines, not just items.** You land on a planet buried in toxic mist. Hand-merge raw resources into grid-automation pieces, pack compact contraptions onto tight cleared land, and **box-select working rigs to fold them into single High-Tier Spawners**. Clearing clutter frees prime land *and* unlocks the next scale of merging—all the way up to folding the planet's core into a single gleaming tile.

**Visual Vibe:** Warm, tactile **Sci-Fi Botanical Terraforming** (muted toxic mist vs. sunlit terrain, soft drop shadows, glowing arcology domes, crisp Roman-numeral tier pips `I`–`VII`). Procedural/vector-friendly for a solo dev, deliberately avoiding sterile white-grid *Shapez* flatness.

---

## Design Pillars
1. **One Universal Rule at Every Scale:** Combine **3 identical → 1 higher tier** (or **5 → 2** for +33% efficiency). It governs items, machines (`3× Magnet I → Magnet II`), and compressed Spawners alike.
2. **Merge-Native Automation (Zero Belts):** Machines manipulate *discrete items on a square grid* at 5 ticks/sec. No conveyors, splitters, or traffic jams—spatial packing stays the core puzzle from minute 1 to hour 4.
3. **Fold Often, Reclaim Land:** Compression isn't a rare endgame reset—it's your signature **5–10 minute move**. Efficient, tight rigs fold into stronger Spawners and immediately return precious tiles right where you need them.
4. **Respect the Player:** Zero timers, energy bars, or base destruction. Deterministic ticks with pause/step debugging, Lock keys, Undo, Unpack, and copy/paste text saves.

---

## Core Loop
```mermaid
flowchart LR
    A["Harvest & Drop Items"] --> B["3/5 Merge Items into Higher Tiers & Machines"]
    B --> C["Build Compact Grid Rig (Spawner, Magnet, Fuser, Pusher)"]
    C --> D["Box-Select & Fold Rig (C) into High-Tier Spawner"]
    D --> E["Reclaim Land -> Merge Spawners or Stack Next Tier Rig"]
    E --> F["Link Supply Line Arc to Next Sector / Core"]
    F --> A
```

| Scale | Player Loop |
| :--- | :--- |
| **30 sec** | Box-select loose items → **`M`** (smart-merges 5s first, then 3s; manual cascades fire after 200ms). Top tier of a raw chain **becomes a placeable machine** (e.g., Ore IV = Pusher I, Crystal IV = Magnet I). Drop on matching machines or merge 3/5 to upgrade them in place. |
| **5–10 min** | Pack a tight local rig on cleared land → hit **`C`** to preview its steady-state rate & compactness grade → **fold it into a 1×1 Compressed Spawner** → immediately reuse the freed tiles for the next tier. *Natural stopping point: one clean fold per short session.* |
| **45–60 min** | Stack folded Spawners into higher-tier rigs (or merge 3/5 identical Compressed Spawners into a faster one) → satisfy the Sector Beacon → drag a **Supply Line Arc** into the next fog-cleared Sector to power its native Extractor. |

---

## Core Systems & Deterministic Rules

### 1. Merging & Anti-Surprise Rules
- **3-for-1 / 5-for-2 Everywhere:** Slows high-tier climbs (giving automation real work to do) and makes spatial packing a genuine skill.
- **Manual Cascades Only:** Manual merges (`M`) auto-chain adjacent matches after a 200ms beat (previewed on hover). **Automated Fuser merges never auto-cascade**, keeping running rigs 100% predictable.
- **Locking (`L`):** Locked items/machines are immune to bulk-merge, Magnets, and Pushers—eliminating accidental mis-merges.

### 2. The 4-Piece Deterministic Grid Toolkit
*Fixed simulation rate: **5 ticks/sec**. Strict phase order every tick: `1. Spawners → 2. Pushers → 3. Magnets → 4. Auto-Fusers`.*
- **Spawner (Base or Compressed):** Rotatable (`R`), single output face. Drops 1 discrete item onto its facing tile every N ticks; pauses cleanly if blocked.
- **Pusher:** Rotatable (`R`). Shoves an item on its input tile straight along its facing direction until blocked by an obstacle, item, or machine.
- **Magnet:** Pulls items matching its pinned filter (auto-latches or manually set) within a **3×3** (`Tier I`) or **5×5** (`Tier II`) radius 1 tile closer per tick. Deterministic tie-break: shortest distance, then reading order (top-to-bottom, left-to-right).
- **Auto-Fuser (1×1 Internal Hopper):** Rotatable single output face (`R`) plus **3 or 5 visible internal hopper slots** (toggled via `F`). Accepts matching items pushed/pulled onto it (auto-locks to the first item's type until it fires), then snaps and ejects `1` (from 3) or `2` (from 5) `Tier+1` items out its output face. *Solves 1×1 geometry cleanly with zero diagonal-input jank.*

### 3. Recursive Compression (`C`) — Exploit-Proof & Stackable
- **Self-Contained Rule:** Any box-selected rig whose item sources are **Base Spawners or previously Compressed Spawners** (no dangling external inputs) can be folded into a single **1×1 Compressed Spawner** outputting its Tier-N product. *Because Compressed Spawners are themselves self-contained sources, compressions stack recursively (`T1 → fold T3 Spawner → fold T5 Spawner`) with zero port-mapping bugs!*
- **Anti-Cheese Rate Formula:** Before committing, `C` displays Grade (`C`/`B`/`A`/`S`), Compactness Bonus (up to **+25%** for tight footprints), and verified steady-state rate calculated as `min(live 15s average output, theoretical steady-state input ceiling)`—making buffer-flush exploits impossible.
- **Mergeable Spawners:** Combine **3 (or 5) identical Compressed Spawners** into 1 (or 2) upgraded Spawners with combined rate + **+20% synergy bonus** in a single tile.
- **Unpack:** Any Compressed Spawner can be unpacked back into its original rig **if its original footprint is empty** (removes perfectionist anxiety while keeping spatial commitment meaningful).

### 4. Inter-Sector Logistics & Light Offline Progress
- **Single-Tier Supply Line Arcs:** Drag a clean glowing arc from any Compressed Spawner to another Sector's **Receiver Pad** or **Geo-Vent** (no belts, vehicles, or pathfinding). Throughput scales purely by upgrading/merging the source Spawner.
- **Clean Cross-Sector Dependency (No Mixed-Recipe Fusers):** Delivering Sector 1's output to Sector 3's Geo-Vent *powers* that Vent so it operates as a native Base Spawner for Sector 3's chain—keeping every Auto-Fuser 100% pure identical-item merging.
- **Offline Kinetic Capacitor (Max 2 Hours):** While away, unfolded grids pause and only **Compressed Spawners** bank output into a 2-hour Reserve Buffer. Returning gives a tactile **"Discharge Reserves"** burst without letting overnight AFK trivialize a 3–5 hr puzzle.

---

## 5-Sector Campaign (3–5 Hours, Single Continuous Zoomable Map)
1. **Landing Basin (≤15 min):** Manual 3/5 merging, crafting your first machines, first Fog Beacon.
2. **Basalt Shelf:** Tight rocky corridors + Magnets & Auto-Fusers → **teaches first `C` Fold & Unpack**.
3. **Prism Terrace:** Introduces Pushers + **stacking Compressed Spawners** + first **Supply Line Arc** from Sector 1 to wake a Geo-Vent.
4. **Overclock Caldera:** Introduces the single terrain modifier (**Overclock Tiles** that speed up whatever sits on them), rewarding tight S-grade spatial folds.
5. **Planet Core:** Route all 4 Sectors' Supply Lines into the Central Spire → construct the Tier-VII *Genesis Seed* → trigger the **Final Fold** (the entire map collapses into one luminous tile) → **Victory & Stats Screen**.

---

## PC Controls & QoL
| Input | Action | Input | Action |
| :--- | :--- | :--- | :--- |
| `LMB Drag` | Box-select / Move item | `M` | Smart Merge (5s first, then 3s) |
| `C` | Compress selection (preview) | `L` | Lock / Unlock piece |
| `R` / `F` | Rotate / Toggle Fuser `3↔5` | `Q` | Eyedropper (pick hovered type) |
| `X` / `Del` | Scrap (full refund) | `Ctrl+Z` / `Ctrl+Y` | Undo / Redo (last 30 edits) |
| `Space` / `.` | Pause-Resume / Step 1 Tick | `Alt` | Toggle next-tick flow arrows |
| `WASD` / `MMB` | Pan camera | `Scroll` / `Tab` | Zoom / Merge Codex |

*Undo Scope:* Covers structural edits (place, rotate, scrap, lock) and recent manual merges if target tiles are unobstructed; never rewinds live simulation ticks. Compression uses explicit **Unpack** rather than `Ctrl+Z`.

---

## Tech Guardrails
- **Render vs. Sim:** PixiJS (WebGL) or clean HTML5 Canvas at 60fps interpolating a decoupled **5 ticks/sec** discrete grid sim.
- **Cheap Math at Scale:** Compressed Spawners run pure rate math; cap active unfolded items per sector if needed.
- **Saves:** Versioned JSON (`saveVersion: 1`) compressed with `lz-string`, auto-saved to IndexedDB every 15s + one-click **Export / Import Base64 Save String**.
- **Hidden Tab:** Automatically pauses the live sim and routes elapsed time into the 2-hour Offline Capacitor on return.

---

## Explicitly Out of Scope for v1
Conveyor belts, splitters, or tunnels · Macro-belt second map layer · Vehicle/transport upgrade tiers · Expeditions (Option B) · Combat, raids, fog regrowth, or decay · Procedural/endless mode · Mobile/touch UI · Blueprint copy/paste · Multiplayer, accounts, or cloud saves · Heavy custom sprite-sheet art pipelines (stick to stylized procedural canvas + Web Audio API chimes).

---

## Prototype Test #1 (7–10 Days, Solo Greybox)
**Scope:** Sector 1 only — 2 raw chains, the 4 grid machines, `M` / `L` / `Space` / `.` / `Alt` controls, and `C` folding into a Compressed Spawner (+ Unpack).
**Pass Gate:** (1) `Box-select + M` and building a 5-merge Auto-Fuser rig feels snappy and legible; (2) pressing `C` produces an instant *"ohhh"* relief and an immediate itch to build on the reclaimed land; (3) stacking two folded Spawners into a higher rig clicks without tutorial walls.
