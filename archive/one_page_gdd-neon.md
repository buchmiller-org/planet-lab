# One-Page GDD: *Project: Foldgrid* (Working Title)

> **High-Concept Pitch:** A PC-native spatial merge & micro-automation game where you push back fog across a terraforming world, engineer compact **belt-free merge contraptions**, and **compress** solved sectors into clean logistics nodes feeding the next tier of scale.
>
> **Target Feel:** The tactile snap of *Merge Dragons* × the clean geometric clarity of *Shapez* / *Mini Metro* — built strictly for mouse & keyboard, zero mobile friction, completable in a tight **2–4 hour** arc.

---

## 1. Design Pillars

1. **Merge-First, Never Belt-First:** Automation manipulates *discrete items on a square grid* (Spawners, Magnets, Auto-Fusers, Pushers). No conveyors, splitters, or traffic jams—spatial merging stays the star from minute 1 to hour 3.
2. **Spatial Packing Over Grinding:** 3-of-a-kind merges work, but **5-for-2 efficiency**, **chain cascades**, and **adjacency bonuses** on tight cleared land are the real puzzle.
3. **Compress to Escalate:** When a Sector's goal is met, its local mini-factory collapses into a single **Sector Module** tile—eliminating late-game Tier-1 clutter and turning your past solutions into clean inputs for the next era.
4. **Zero-Friction PC Tactility:** Box-select + hotkey merging, instant undo, hover merge previews, and snappy Web Audio "snap/chime" feedback. Light pressure, zero base destruction, zero timers.

---

## 2. Core Loop (30-Sec / 5-Min / 1-Hr)

```mermaid
flowchart LR
    A["Harvest & Drop Items"] --> B["Spatial Merge (3-for-1 / 5-for-2 + Cascades)"]
    B --> C["Place Grid Automation (Magnets, Fusers, Pushers)"]
    C --> D["Feed Sector Beacon & Push Back Fog"]
    D --> E["Compress Sector into Output Module"]
    E --> F["Link Supply Line to Next Sector / Core"]
    F --> A
```

| Cadence | What the Player Is Doing | Core Satisfaction |
| :--- | :--- | :--- |
| **30-Second Loop** | Box-select loose tiles, hit `Space` for snappy **5-merges**, trigger adjacent chain cascades, and drag items onto fog-edge tiles or Beacons. | Instant tactile dopamine; watching cluttered tiles snap into gleaming higher-tier pieces. |
| **5-Minute Loop** | Unlock cleared tiles, place a compact **Spawner → Magnet → 5-Merge Auto-Fuser → Pusher** rig, and tweak placement to maximize adjacency bonuses without jamming. | "Aha!" spatial puzzle solving; turning manual clicking into a self-running little machine. |
| **1-Hour Loop** | Complete a Sector's Beacon quota, hit **Compress Sector** (watching 40 tiles fold into a sleek 2×2 Module), run a glowing Supply Line into a newly revealed Biome Sector, and tackle a fresh merge chain. | Scale shift & visual relief; zero clutter, steady sense of terraforming the whole map. |

---

## 3. Core Systems Specification

### A. Grid & Merge Rules
- **Square Tile Grid:** Single continuous ~64×64 fog-covered map (starting with a 9×9 cleared landing pad). Square tiles keep box-select, cardinal pushing, and 3×3 radii crystal clear and cheap to render in HTML5 Canvas.
- **3-Merge vs. 5-Merge:** `3 × Tier N → 1 × Tier N+1`. `5 × Tier N → 2 × Tier N+1` (+33% output). Hotkey bulk-merge automatically prioritizes 5-groups before 3-groups.
- **Chain Cascades:** When a merge spawns an item adjacent to 2+ identical items, it auto-chains after a crisp 200ms beat, granting a **Cascade Spark** (bonus charge to the nearest Fog Beacon).
- **Adjacency Modifiers:** Special buildings/terrain tiles reward tight packing (e.g., *Resonator* grants orthogonal Spawners a +20% double-drop chance; *Amplifier* cuts adjacent Auto-Fuser cooldowns).

### B. The 4-Piece Merge-Native Automation Toolkit
*Runs on a lightweight discrete simulation tick (e.g., 4–5 ticks/sec) — near-zero browser CPU load.*
1. **Spawner (Extractor):** Emits a discrete Tier-1 item onto an open orthogonal tile every N ticks. Pauses cleanly when surrounded (no overflow/lag).
2. **Magnet (Puller):** Pulls matching-tier items within a 3×3 (upgradable to 5×5) zone 1 tile closer each tick to cluster drops for merging.
3. **Auto-Fuser:** Monitors its adjacent tiles; when **3 or 5** (player-toggleable!) identical items touch it, fuses them and ejects the result out its marked output face.
4. **Pusher (Piston):** Shoves any item on its facing tile straight along a cardinal line until it hits an obstacle, another item, or a Beacon/Receiver.

### C. Sector Compression & Lite Inter-Sector Logistics
- **Stabilize & Compress:** Each of the 4 outer Sectors has a **Sector Beacon** requiring a target delivery of its signature Tier-5/6 item. Once met, clicking **Compress Sector** animates the local footprint inward into a compact **2×2 Sector Module**.
- **Pride of Engineering (Not an Idle Reset):** A compressed Module's permanent output rate scales with the live efficiency of the rig you compressed (e.g., base rate + bonus tier for sustained 5-merge throughput). Players can **Unpack** a Module anytime if they want to optimize it further.
- **Abstract Supply Lines:** Drag a point-to-point arc from a Sector Module's output port to a **Receiver Pad** in another Sector or the **Central Terraforming Core**. Visual energy/item pulses glide along the arc (3 unlockable visual/rate tiers: *Relay Wire → Mag-Tube → Sky-Beam*). Zero vehicle pathing or traffic simulation.
- **Light Offline Buffer (Kinetic Capacitor):** While closed, compressed Modules store up to **2 hours** of output in a Reserve Buffer. Returning lets you click **Discharge Reserves** for a satisfying burst of materials without letting AFK time skip the puzzle.

> [!NOTE]
> **Prototyping Pivot Gate (Compression vs. Tier-Skip):** Playtest Sector 1 → Sector 2 compression early. If testers feel *loss* rather than *relief* when their Sector 1 contraption folds into a 2×2 Module, either (a) let them toggle a miniature "ghost blueprint" view inside the Module, or (b) pivot to **Spawner Tier-Skip** (upgrading new-sector Spawners to emit Tier-3 directly) while keeping the map footprint intact.

---

## 4. v1 Progression Arc (2–4 Hours, 5 Sectors)

| Sector | Theme / Visual Cue | New Mechanic Introduced | Compressed Output |
| :--- | :--- | :--- | :--- |
| **1. Landing Basin** | Dust → Slate/Teal | Manual box-select merging, 5-merges, Spawners, first Fog Beacon | Tier-5 *Silica Core* |
| **2. Magnet Ridge** | Ochre / Copper | Magnets & Auto-Fusers (5-merge toggle), first Sector Compression | Tier-5 *Flux Coil* |
| **3. Bio-Terrace** | Sage / Emerald | Pushers, multi-input Catalyst merges (combining local flora + Sector 1 Supply Line) | Tier-5 *Bio-Cell* |
| **4. Alloy Foundry** | Amber / Graphite | Adjacency Amplifiers & tight spatial packing constraints around terrain hazards | Tier-6 *Aegis Frame* |
| **5. Central Spire** | Prismatic / White | Connect all 4 Sector Modules via Sky-Beams to synthesize the final Tier-7 *Genesis Seed* → **Victory Screen + Time/Efficiency Summary** (with optional Endless Optimization mode) | **Win State** |

*Recommended Visual Direction:* **Clean Geometric Sci-Fi Terraforming** (flat vector/canvas shapes, distinct silhouettes + color + Roman numeral tier pips `I`–`VII` so every tier is readable at a glance without custom sprite sheets).

---

## 5. PC-Native Controls & Non-Negotiable QoL

| Action | Input | Behavior |
| :--- | :--- | :--- |
| **Select / Box-Select** | `LMB Click / Drag` | Selects items or buildings; hover shows live merge preview & highlights matching items on screen. |
| **Smart Merge** | `Space` or `E` | Merges selected identical items (auto-preferring 5-merges, then 3-merges) toward cursor/center. |
| **Move / Swap** | `LMB Drag` (item) | Snaps cleanly to tile; dragging onto 2+ matching neighbors previews a merge ring. |
| **Rotate / Toggle 3↔5** | `R` / `F` | Rotates Pushers/Fusers; toggles Auto-Fuser between 3-merge and 5-merge threshold. |
| **Pan / Zoom** | `WASD` or `MMB` / `Scroll` | Smooth camera panning and zoom from micro-grid up to full-map Logistics view. |
| **Undo** | `Ctrl + Z` | 20-step undo stack covering manual merges, mis-placements, and deletions (never punished for a misclick). |
| **Merge Codex** | `Tab` | Clean interactive merge tree showing discovered tiers, silhouettes, and recipes. |
| **Save Portability** | Settings Menu | Auto-saves to `localStorage` every 15s + one-click **Export / Import Base64 Save String**. |

---

## 6. Explicitly Out of Scope for v1

Cut ruthlessly so v1 actually ships:
- **No Conveyor Belts, Splitters, or Underground Tunnels** (breaks identity and invites *Shapez* comparisons).
- **No Moving Vehicles / Traffic Simulation** (Supply Lines are clean point-to-point arcs with pulse animations).
- **No Roguelite Expeditions / Move-Budget Side Mode** (Option B is a v2 expansion or separate game).
- **No Combat, Base Raids, Fog Regrowth, or Building Decay.**
- **No Mobile / Touch Layout** (100% desktop mouse + keyboard assumptions).
- **No Procedural Infinite Map Generation** (v1 uses one tightly tuned, hand-authored 5-Sector map; seeded remix maps can wait for v1.1).
- **No Heavy Art/Audio Pipeline** (use procedural geometric Canvas rendering + synthesized Web Audio API clicks/chimes).

---

## 7. Recommended First Prototype Milestone (7-Day Vertical Slice)

Before building all 5 Sectors, build **Sector 1 + Sector 2 only** with placeholder colored polygons and validate three questions:
1. Does `Box-Select + Space` for 5-merges feel genuinely joyful and fast?
2. Does building a `Spawner → Magnet → 5-Merge Auto-Fuser → Pusher` rig create a real "aha!" spatial puzzle?
3. Does pressing **Compress Sector** and dragging your first Supply Line feel thrilling—or do you miss your old tiles?
