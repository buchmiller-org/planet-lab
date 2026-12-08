# HEXAFORM — One-Page GDD (v1.4)
*PC Web Browser · Mouse & Keyboard · Pure `2→1` Hex Merge × Staged Planet Terraforming · Single-Player*

> *Previous factory concept archived at [archive/one_page_gdd-v0.3.md](../../archive/one_page_gdd-v0.3.md). Exact v1.4 progression & chains in [hexaform_content_v1.0.md](./hexaform_content_v1.0.md). Visual & logo direction in [hexaform_art_and_branding.md](./hexaform_art_and_branding.md).*

---

## Pitch & Premise
**A pure, menu-free `2→1` hex-grid merge game where you terraform a barren planet from scratch so a Colony Ship can finally land.** You begin on a small, rocky landing basin surrounded by frozen glaciers and swirling dust storms—no global energy bars, no storage clutter, and zero bio materials until the planet can actually support life. Merge raw resources directly on the hex grid into increasingly powerful **Terraforming Modules** and feed them into fixed **Planetary Stations** to discretely jump **Warmth** and **Atmo**. Crossing milestones melts and clears huge new frontier zones, reveals buried finite wrecks and one-time upgrade landmarks, unlocks ecological life in stages (**Algae → Mushrooms → Forests & Oases**), and culminates in awakening the **Colony Landing Beacon** to welcome the Colony Ship.

**Visual Roadmap:** Build **Phase 1** in crisp **flat overhead 2D vector / greybox art** ([hexaform_concept_hex_v1_vector.jpg](./art/hexaform_concept_hex_v1_vector.jpg)) with smaller, denser axial hexes `(q, r)` decoupled from rendering—allowing a clean **Phase 2** upgrade to **cozy 2.5D tilted/beveled diorama graphics**.

---

## Design Pillars
1. **Terraform From Scratch with Discrete Stats (Zero Idle Rates):** Planetary stats (**Warmth**, **Atmo**, **Vitality**) never tick passively `/sec` and never go down. Feeding merged Modules into fixed Stations or growing Living hexes produces immediate, permanent stat jumps.
2. **Fixed Terraforming Stations + Tiered Module Fuel:** Instead of spamming 20 identical heaters across the floor, you merge raw shards up to `T3 / T4 / T5` Modules on open hexes and feed them into fixed **Thermal Stations** and **Atmo Spires**. As Stations level up, they demand higher-tier Modules—keeping space clean and giving deep merges real purpose.
3. **Phased Zone Unlocks + Local Obstacles (Hybrid):** Crossing Warmth & Atmo milestones melts/clears entire **30–55 hex zones** in dramatic waves. Inside each newly revealed zone sit `3–5` scattered local obstacles, fresh natural anchors, finite buried wrecks, and one-time upgrade landmarks.
4. **Rover Onboard Battery & Fast-Install Workflow (Zero Global Power):** Each Rover carries its own onboard charge (`2` to start; `+1` per Rover Dock upgrade), chains directly from task to task, and returns to Dock to recharge only when empty. Rovers perform quick **`1.5s` installs** and leave machines to finish independently; installed Extractors **auto-cycle** whenever their single Pod is cleared.
5. **One-Time Landmark Perks & Colony Ship Finale:** Special landmarks yield exclusive permanent upgrades (faster Rover recharge, faster Extractor auto-cycles, faster Rover speed)—not generic material spam—building toward a clear **Colony Ship Arrival** climax.

---

## Staged Progression Arc

```mermaid
flowchart LR
    P1["Phase 1: Barren Landing (Ember & Alloy only)"] -- "Warmth ≥ 15" --> P2["Phase 2: Thaw Zone (Water + Algae + Crystal Spire)"]
    P2 -- "Atmo ≥ 15" --> P3["Phase 3: Clear Dust Flats (Mushrooms + Brine Geyser)"]
    P3 -- "Warmth ≥ 45 & Atmo ≥ 45" --> P4["Phase 4: Breathable Frontier (Forests & Blooming Oases)"]
    P4 -- "Warmth ≥ 75, Atmo ≥ 75, Vitality ≥ 50" --> P5["Finale: Colony Beacon -> Colony Ship Lands!"]
```

---

## Core Systems

### 1. Fixed Terraforming Stations & Discrete Milestones
* **Thermal Station Sites (`Warmth`):** Accept `Thermal Core I` (`+5`, Lv.1) → `Thermal Reactor II` (`+12`, Lv.2) → `Magma Engine III` (`+25`, Lv.3). Crossing Warmth thresholds melts back Glacier Zones and fills Water basins.
* **Atmo Spire Sites (`Atmo`):** Accept `Atmo Scrubber I` (`+5`, Lv.1) → `Atmo Condenser II` (`+12`, Lv.2) → `Sky Generator III` (`+25`, Lv.3). Crossing Atmo thresholds clears Dust Storm Zones and thickens the air.
* **Vitality (`Biosphere`):** Unlocks strictly in stages once the planet is ready:
  1. `Warmth ≥ 15`: **Algae** unlocks on Water (`+5 Vitality`; Reef Lv.2 `+8`).
  2. `Atmo ≥ 15`: **Mushroom Groves** unlock on Stone (`+5 Vitality`; Shroom Canopy Lv.2 `+8`).
  3. `Warmth ≥ 45` & `Atmo ≥ 45`: **Meadows/Forests** on Moist Dirt & **Blooming Oases** on Clean Sand unlock (`+6` / `+10 Vitality`).
* **Colony Landing Beacon (Finale):** Revealed on the northern **Colony Summit** once `Warmth ≥ 75`, `Atmo ≥ 75`, and `Vitality ≥ 50`. Delivering final high-tier Modules calls down the **Colony Ship** to establish a permanent settlement (with endless cozy gardening afterward).

### 2. Rover Onboard Battery, Fast-Install & Auto-Cycling Extractors
* **Rover Onboard Charge:** Starts at `2` charges on `Rover Dock I` (`3` on `Dock II`, `4` on `Dock III`). Rover chains task-to-task without returning home until `0` charges remain, then recharges at its Dock (`8s/charge` base → `4s/charge` with **Cryo-Capacitor Microchip**).
* **Fast-Install (`1.5s`):** Rovers quickly bolt down Station Modules, Obstacle charges, Bio Planters, or permanent Extractors and immediately become free while the longer countdown completes independently.
* **Auto-Cycling On-Node Extractors (All `1-hex`):** Once installed on a **Mountain** (`Thermal Drill`), **Brine Geyser** (`Brine Sifter` — prevents Water/Algae soft-lock!), **Crystal Spire** (`Crystal Tap`), or **Living Tile** (`Bio-Dome`), Extractors quietly auto-cycle (`24s` base, faster at higher tiers or with the **Turbo Servo Microchip**) whenever their 1 waiting Pod is cleared—no Rover babysitting needed.

### 3. Pure `2→1` Merging, Finite Wrecks & One-Time Landmarks
* **Pure `2→1` On-Board Merge:** Zero crafting menus, zero global energy, zero storage lockers. Swap-on-drop + Recycle prevents deadlocks; double-click fast-unpacks Plain Pods and dispatches Rovers to bare nodes/obstacles/wrecks.
* **Finite Buried Wrecks (`2–3` runs):** Uncovered inside newly unlocked zones; collapse into usable land + a bonus drop on their final salvage run so players keep expanding outward.
* **One-Time Upgrade Landmarks (Microchips):** Three unique landmarks scattered across unlocked zones grant permanent one-time upgrades (Rover Recharge Speed, Extractor Cycle Speed, Rover Move/Install Speed) instead of generic loot.
* **Cozy Objectives & Visual-Only Planet Events:** 2–3 untimed milestone goals guide you toward landmarks and ecosystem variety; periodic flavor events (*Golden Sunburst*, *Gentle Rain*) add planetary atmosphere without free-item spam.
