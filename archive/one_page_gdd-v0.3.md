# TERRAFOLD — Unified One-Page GDD (v0.3)
*PC Web Browser · Mouse & Keyboard Only · Free on itch.io · Finite 3–5 hr Campaign · 15–30 min Sessions*

## Pitch
**A belt-free merge game where you merge machines, not just items.** You land on a planet buried in toxic mist. Hand-merge raw resources from fixed deposits into grid-automation pieces, pack compact contraptions onto tight cleared land, and **box-select working rigs to fold them into single portable High-Tier Nodes**. Carry Nodes wherever you need them, add their rates together, reclaim the freed tiles, and scale up until you fold the planet's core into a single gleaming tile.

**Visual Vibe:** Warm, tactile **Sci-Fi Botanical Terraforming** (muted toxic mist vs. sunlit terrain, soft drop shadows, glowing miniature arcology Nodes, crisp Roman-numeral tier pips `I`–`VII`). Procedural/vector-friendly for a solo dev, deliberately avoiding sterile white-grid *Shapez* flatness.

---

## Design Pillars
1. **One Rule for Items & Machines; Nodes Simply Add Up:** Combine **3 identical → 1 higher tier** (or **5 → 2** for +33% efficiency) for all items and machines (`3× Magnet I → Magnet II`). Any number of same-item Nodes merge into **1 Node** with their **exact summed rate** (no compounding bonus).
2. **Merge-Native Automation (Zero Belts):** Machines manipulate *discrete items on a square grid* at 5 ticks/sec. No conveyors, splitters, or traffic jams—spatial packing and 5-merge efficiency stay the core puzzle from minute 1 to hour 4.
3. **Fold Often, Reclaim Land:** Compression is your signature **5–10 minute move**. Folding a rig taps its deposit, banks its exact throughput into a portable 1×1 Node, and immediately frees precious tiles right where you need them.
4. **Respect the Player:** Zero timers, energy bars, or base destruction. Deterministic ticks with pause/step debugging, Lock keys, Undo, and copy/paste text saves.

---

## Core Loop
```mermaid
flowchart LR
    A["Base Spawner on Deposit"] --> B["3/5 Merge Items (M) or Forge Machine (K on T3+)"]
    B --> C["Build Compact Grid Rig (Spawner, Magnet, Fuser, Pusher)"]
    C --> D["Box-Select & Fold Rig (C) -> Portable High-Tier Node"]
    D --> E["Reclaim Land -> Merge Same-Item Nodes or Stack Higher Rig"]
    E --> F["Carry Portable Node to Beacon, Geo-Vent, or Planet Core"]
    F --> A
```

| Scale | Player Loop |
| :--- | :--- |
| **30 sec** | Box-select loose items → **`M`** (smart-merges 5s first, then 3s; manual cascades fire after 200ms). Select any **Tier III+** item → **`K`** to **Forge** it into its family's machine, or merge 3/5 identical machines to upgrade them. |
| **5–10 min** | Pack a tight 5-merge rig around a Deposit → hit **`C`** to preview its exact items/min rate → **fold it into a portable 1×1 Node** (tapping the deposit) → carry the Node wherever needed and reuse the freed land. *Natural stopping point: one clean fold per short session.* |
| **45–60 min** | Stack folded Nodes into higher-tier rigs, merge weak Nodes into strong ones (`exact sum`), wake a dormant **Geo-Vent** by carrying a Node from an earlier sector to feed it, and satisfy the Sector Beacon to unlock the next fog zone + new Base Spawners. |

---

## Core Systems & Deterministic Rules

### 1. Deposits, Merging & Machine Forging
- **Fixed Deposits & Base Spawners:** Raw resources come from fixed Deposits embedded in the map (**Ore**, **Silica**, **Crystal**, plus Sector-specific **Geo-Vents**). Base Spawners are earned strictly from **Beacon milestones** and must sit on a Deposit. Folding a rig permanently **Taps** any Deposit inside it (consuming the Base Spawner into the Node).
- **3-for-1 / 5-for-2 Everywhere (Items & Machines):** Slows high-tier climbs (giving automation real work) and rewards compact 5-merge rigs (+33% output per Deposit).
- **Forge Fork (`K` on Tier III+):** Instead of merging further, press **`K`** on any **Tier III or higher** item to forge its family's machine (`Ore → Pusher`, `Silica → Auto-Fuser`, `Crystal → Magnet`). *Accepting Tier III+ (`T3 → Machine I`, `T4+ → Machine II` or `3× Machine I`) prevents soft-locks if all deposits of a family are folded into Tier IV+ Nodes.* Scrapping (`X`) a machine refunds it cleanly.
- **Manual Cascades Only & Locking (`L`):** Manual merges (`M`) auto-chain adjacent matches after a 200ms beat (previewed on hover). **Automated Fuser merges never auto-cascade.** Locked pieces (`L`) ignore bulk-merge, Magnets, and Pushers.

### 2. The 4-Piece Deterministic Grid Toolkit
*Fixed simulation rate: **5 ticks/sec** (`300 ticks/min`). Strict phase order every tick: `1. Spawners/Nodes → 2. Sliding Items & Pushers → 3. Magnets → 4. Auto-Fusers`.*
- **Spawner (Base) / Portable Node:** Rotatable (`R`), single output face. Emits 1 discrete item onto its facing tile via a fractional rate accumulator, naturally capped at **1 item/tick (`300/min`)**; pauses cleanly if blocked.
- **Pusher:** Rotatable (`R`). Imparts **straight-line glide momentum (`1 tile/tick`)** to an item on its input tile until it hits a wall, machine, or another item—bridging open gaps cleanly without recreating conveyor belts.
- **Magnet:** Pulls items matching its pinned filter (auto-latches or manually set) within a **3×3** (`Tier I`) or **5×5** (`Tier II`) radius 1 tile closer per tick. Deterministic tie-break: shortest distance, then reading order (top-to-bottom, left-to-right).
- **Auto-Fuser (1×1 Internal Hopper):** Rotatable single output face (`R`) plus **3 or 5 visible internal hopper slots** (toggled via `F`). Accepts matching items pushed/pulled onto it (auto-locks to the first item's type until it fires), then snaps and ejects `1` (from 3) or `2` (from 5) `Tier+1` items out its output face.

### 3. Recursive Compression (`C`) — Exact, Portable & Stackable
- **Self-Contained Rule:** Any box-selected rig whose sources are **Base Spawners, awakened Geo-Vents, or previously folded Nodes** (no dangling external inputs) can be folded into a **portable 1×1 Node** outputting its Tier-N product—provided `verified_rate > 0`. *Because folded Nodes are self-contained sources, compressions stack recursively (`T1 → fold T3 Node → fold T5 Node`) with zero port-mapping bugs.*
- **Isolated Fast-Forward Measurement:** Pressing `C` runs a deterministic headless copy of the selected rig (starting from **empty hoppers and empty floor**) for **3,000 ticks** (<5ms) and measures steady-state output over the final **1,000 ticks**. **Rate (items/min) is the only stat shown**—zero grades, zero buffer-flush exploits.
- **Exact-Sum Node Merging (No Unpack):** Combine any **2+ same-item Nodes** into **1 Node** whose rate is the **exact sum** of its inputs (`12/m + 18/m → 30/m`). Nothing is ever wasted, removing the need for Unpack.

### 4. Inter-Sector Logistics, Terrain & Offline Progress
- **Portable Nodes + Dormant Geo-Vents:** No cables, arcs, or Receiver Pads—simply **pick up and carry** any folded Node to a Beacon, the Planet Core, or another Sector's dormant **Geo-Vent** (feeding the Geo-Vent wakes it up as a native Base Spawner, and folding a rig containing *both* the feeding Node and the Vent stays 100% self-contained!).
- **Single Terrain Modifier (Overclock Tiles):** Speeds up unfolded machines sitting on it (baked into the Node's rate when folded). **Folded Nodes ignore terrain bonuses**—no double-dipping.
- **Offline Kinetic Capacitor & Global `4×` Hyper-Tick:** While away (capped at **2 hours**), unfolded grids pause and only **folded Nodes** bank offline time into a **Reserve Charge**. Clicking **Discharge** runs the entire grid at **4× speed (`20 ticks/sec`)** until the Reserve drains—zero downstream jams, zero output-cap conflicts, identical ratios.

---

## 5-Sector Campaign (3–5 Hours, Single Continuous Zoomable Map)
1. **Landing Basin (≤15 min):** Manual 3/5 merging, Forge Fork (`K`), first Fog Beacon → earns extra Base Spawners.
2. **Basalt Shelf:** Tight rocky corridors around deposits → **teaches first `C` Fold**, tapping deposits, and exact-sum Node merging.
3. **Prism Terrace:** Introduces Pushers + **stacking folded Nodes** + carrying a Sector 1 Node to awaken a **Geo-Vent**.
4. **Overclock Caldera:** Introduces **Overclock Tiles** around high-tier deposits, rewarding tight 5-merge spatial rigs before folding.
5. **Planet Core:** Carry high-tier Nodes from all 4 Sectors to the Central Spire → construct the Tier-VII *Genesis Seed* → trigger the **Final Fold** (the entire map collapses into one luminous tile) → **Victory & Stats Screen**.

---

## PC Controls & QoL
| Input | Action | Input | Action |
| :--- | :--- | :--- | :--- |
| `LMB Drag` | Box-select / Move item or Node | `M` | Smart Merge (5s first, then 3s) |
| `K` | Forge machine (from Tier III+) | `C` | Fold selection (shows exact rate) |
| `L` | Lock / Unlock piece | `Q` | Eyedropper (pick hovered type) |
| `R` / `F` | Rotate / Toggle Fuser `3↔5` | `X` / `Del` | Scrap (full refund) |
| `Space` / `.` | Pause-Resume / Step 1 Tick | `Alt` | Toggle next-tick flow arrows |
| `WASD` / `MMB` | Pan camera | `Scroll` / `Tab` | Zoom / Merge Codex |
| `Ctrl+Z` / `Y` | Undo / Redo (last 30 edits) | Hover | Live merge preview, tier, rate |

*Undo Scope:* Covers structural edits (place, rotate, forge, scrap, lock) and recent manual merges if tiles are unobstructed; never rewinds live ticks. Folding is a confirmed milestone excluded from `Ctrl+Z`.

---

## Tech Guardrails
- **Render vs. Sim:** PixiJS (WebGL) or clean HTML5 Canvas at 60fps interpolating a decoupled **5 ticks/sec** (`20 ticks/sec` during 4× Discharge) discrete grid sim.
- **Live vs. Offline Nodes:** Live Nodes emit discrete items up to `1/tick` (`300/min`); offline Reserve calculation uses pure rate math. Cap active unfolded items per sector if needed.
- **Saves:** Versioned JSON (`saveVersion: 1`) compressed with `lz-string`, auto-saved to IndexedDB every 15s + one-click **Export / Import Base64 Save String**.
- **Hidden Tab:** Automatically pauses the live sim and credits folded Nodes' elapsed time (up to 2h) to the Reserve Charge on return.

---

## Explicitly Out of Scope for v1
Conveyor belts, splitters, or tunnels · Supply-line arcs, Receiver Pads, or vehicle tiers · Grades (`C/B/A/S`), compactness bonuses, or Unpack · Expeditions (Option B) · Combat, raids, fog regrowth, or decay · Procedural/endless mode · Mobile/touch UI · Blueprint copy/paste · Multiplayer, accounts, or cloud saves · Heavy custom sprite-sheet art pipelines (stick to stylized procedural canvas + Web Audio API chimes).

---

## Prototype Test #1 (7–10 Days, Solo Greybox)
**Scope:** Sector 1 sandbox — 3 starter deposits (Ore, Silica, Crystal), the 4 grid machines, Forge Fork (`K` on T3+), `M` / `L` / `Space` / `.` / `Alt` controls, headless 3,000-tick `C` folding into portable Nodes, and exact-sum Node merging.
**Pass Gate:** (1) `Box-select + M`, `K` forging, and building a 5-merge Auto-Fuser rig feels snappy and legible; (2) pressing `C` gives an instant *"ohhh"* relief and immediate urge to reuse the freed land; (3) stacking folded Nodes into a higher rig clicks without tutorial walls.
