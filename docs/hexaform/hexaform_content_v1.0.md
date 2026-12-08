# HEXAFORM — v1.4 Milestone Progression & Content Sheet

Concrete progression numbers for **Prototype v4** (`site/prototypes/hexaform/v4.html`), reflecting **Terraforming From Scratch**, **Discrete Stats (`Warmth`, `Atmo`, `Vitality`)**, **Fixed Terraforming Stations**, **Rover Onboard Battery**, **Auto-Cycling Extractors**, **Brine Geysers**, **One-Time Upgrade Landmarks**, and the **Colony Ship Finale** (see [hexaform_gdd-v1.0.md](./hexaform_gdd-v1.0.md)).

---

## 1. Six Phased Map Zones (`RADIUS = 10` · Compact Hexes)

| Zone | Unlock Milestone | What Reveals Inside | Staged Unlocks |
| :--- | :--- | :--- | :--- |
| **0. Landing Basin** | Minute 0 | ~28 cleared Stone/Dust hexes, 1 Mountain, 1 Brine Geyser, 3 local Obstacles, **Thermal Station #1**, **Atmo Spire #1** | Only **Ember** & **Atmo** chains active (zero bio clutter!) |
| **1. Frozen Basin** *(NW)* | **`Warmth ≥ 15`** | ~45 hexes thaw → **Water Lakes**, Moist Dirt, 1 Crystal Spire, 4 Obstacles, 1 Finite Wreck (`2` runs), **Cryo-Capacitor Landmark**, **Thermal Station #2 (Lv.2)** | Unlocks **Bio Stage 1: Algae** (`Spore` drops begin!) |
| **2. Dust Flats** *(SE)* | **`Atmo ≥ 15`** | ~45 hexes clear → **Clean Sand**, Stone, 1 Mountain, 1 Brine Geyser, 4 Obstacles, 1 Finite Wreck (`2` runs), **Turbo Servo Landmark**, **Atmo Spire #2 (Lv.2)** | Unlocks **Bio Stage 2: Mushrooms** (`Seed` drops from Mushrooms!) |
| **3. Deep Permafrost** *(Outer NW)* | **`Warmth ≥ 45`** | ~50 outer hexes → Moist Dirt, Water, 1 Crystal Spire, 1 Finite Freighter (`3` runs), **Orbital Booster Landmark** | Deep frontier + speed upgrade |
| **4. Outer Badlands** *(Outer E/S)* | **`Atmo ≥ 45`** | ~50 outer hexes → Clean Sand, Stone, 1 Mountain, 1 Brine Geyser, 1 Finite Freighter (`3` runs) | When **both `Warmth ≥ 45` & `Atmo ≥ 45`**: **Bio Stage 3 (Meadows, Forests & Oases)** unlocks! |
| **5. Colony Summit** *(North)* | **`Warmth ≥ 75` · `Atmo ≥ 75` · `Vitality ≥ 50`** | Dramatic northern plateau with the **Colony Landing Beacon** | Deliver final high-tier Modules → **Colony Ship Arrival Finale!** |

---

## 2. Fixed Terraforming Stations & Tiered Fuel (`2→1`)

Dragging the required Module onto a Station dispatches a Rover (`1.5s` install, `1` Rover charge) → `4s` spool-up → **permanent discrete stat jump!** After `3` deliveries at a tier, the Station upgrades to the next tier and requests higher-tier Modules.

### Ember → Thermal Modules (`Warmth`)
* **Sources:** Volcanic Mountains (`Thermal Drill`) & Basalt Obstacles
* **Chain:** `Ember Ore (T1)` → `Heat Coil (T2)` → **`Thermal Core I (T3)`** (`+5 Warmth` at Lv.1 Station) → **`Thermal Reactor II (T4)`** (`+12 Warmth` at Lv.2 Station) → **`Magma Engine III (T5)`** (`+25 Warmth` at Lv.3 Station)

### Alloy → Atmo Modules (`Atmo`)
* **Sources:** Brine Geysers (`Brine Sifter`) & Salt/Debris Obstacles
* **Chain:** `Mineral Alloy (T1)` → `Filter Frame (T2)` → **`Atmo Scrubber I (T3)`** (`+5 Atmo` at Lv.1 Spire) → **`Atmo Condenser II (T4)`** (`+12 Atmo` at Lv.2 Spire) → **`Sky Generator III (T5)`** (`+25 Atmo` at Lv.3 Spire)

---

## 3. Staged Bio Chains (`2→1` · Unlocked Progressively)

| Chain | Unlock Trigger | T1 | T2 | T3 (Planter I · Pow 1) | T4 (Planter II · Pow 2) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Spore** | `Warmth ≥ 15` | Bio Spore | Mycelium Kit | **Spore Planter I** (`Water→Algae +5 Vit`; at `Atmo≥15`: `Stone→Mushrooms +5 Vit`) | **Spore Planter II** (`Algae→Reef +8 Vit`; `Shroom→Canopy +8 Vit`; binary downgrade!) |
| **Seed** | `Atmo ≥ 15` *(from Mushrooms & Wrecks)* | Wild Seed | Sprout Pod | **Flora Planter I** *(needs `Warmth≥45 & Atmo≥45`)*: `Dirt→Meadow +6 Vit`, `Sand→Oasis +6 Vit` | **Flora Planter II** (`Meadow→Forest +10 Vit`, `Oasis→Sanctuary +10 Vit`; binary downgrade!) |

---

## 4. Rover Onboard Battery, Auto-Cycling Extractors & One-Time Landmarks

* **Rover Docks (`2→1` from `Rover Chip → Drone Kit` in Finite Wrecks):**
  * `Rover Dock I`: **1 Rover · `2` onboard charges** (`8s/charge` recharge)
  * `Rover Dock II`: **1 Rover · `3` onboard charges** (`1.2×` speed)
  * `Rover Dock III`: **1 Rover · `4` onboard charges** (`1.45×` speed)
* **On-Node Auto-Cycling Extractors (Rover installs once in `1.5s`, then auto-cycles whenever Pod is cleared!):**
  * **Thermal Drill** *(on Mountain)*: `24s` (Lv.1) → `17s` (Lv.2) → `12s` (Lv.3) → `Ember Pod`
  * **Brine Sifter** *(on Brine Geyser)*: `24s` (Lv.1) → `17s` (Lv.2) → `Alloy Pod`
  * **Crystal Tap** *(on Crystal Spire)*: `24s` (Lv.1) → `17s` (Lv.2) → `Spore Pod`
  * **Bio-Dome** *(on ANY Living Tile)*: `24s` (Lv.1) → `16s` (Lv.2) → Rich Ecosystem Pod (`Algae→Spores`, `Mushrooms→Seeds`, `Meadow/Oasis→Mixed Bio`)
* **One-Time Landmark Microchips (No Generic Material Drops!):**
  1. **Cryo-Capacitor Relay** *(Zone 1)*: Permanently **doubles Rover Dock recharge speed** (`8s → 4s/charge`).
  2. **Turbo Servo Relay** *(Zone 2)*: Permanently **boosts all Extractor auto-cycle speed by `+50%`**.
  3. **Orbital Thruster Beacon** *(Zone 3)*: Permanently **boosts Rover move & install speed by `+50%`**.
