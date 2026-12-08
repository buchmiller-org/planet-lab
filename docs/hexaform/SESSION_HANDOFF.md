# HEXAFORM — Session Handoff & Next Steps

*Last updated: 2026-12-07 · Ready to pick up in a fresh session.*

---

## 1. Where We Left Off

We pivoted away from the original factory/automation concept (*Terrafold*, now archived in `archive/`) and iterated through **four playable single-file greybox prototypes** (`v1` → `v4`) to arrive at **HEXAFORM**: a pure, menu-free **`2→1` hex-grid merge game** where you terraform a barren planet from scratch until a **Colony Ship** can land.

### Current Locked-In Core Design (GDD v1.4 · `site/prototypes/hexaform/v4.html`)
* **Pure `2→1` On-Board Merging (All `1-hex`, Zero Menus):** Every item except Plain Resource Pods and the fixed Base Landing Pod merges `2→1` directly on the board. Swap-on-drop + Scrap prevents stalemates; binary downgrade refunds exact lower-tier planters inside Pods when using Lv.2 on Lv.1 targets.
* **Terraform From Scratch with Discrete Stats (Zero Idle `/sec` Rates):**
  * **Warmth**, **Atmo**, and **Vitality** only increase in instant, permanent discrete jumps (never tick passively, never go down).
  * **Fixed Terraforming Stations** (`Thermal Station`, `Atmo Spire`) accept merged Modules (`T3 → T4 → T5` as stations level up `Lv.1 → Lv.2 → Lv.3`), keeping board space clean and rewarding deep merges.
* **Phased Zone Unlocks + Local Obstacles (6 Zones):**
  * Start small in **Zone 0 (Landing Basin)** with only **Ember** & **Atmo** chains active (zero bio clutter at Minute 0).
  * Crossing **Warmth** (`15`, `45`) and **Atmo** (`15`, `45`) thresholds melts/clears large **Glacier** and **Dust Storm** zones, revealing `3–4` local obstacles per zone, fresh natural anchors, **finite buried Wrecks (`2–3` runs)**, and **3 one-time Microchip Upgrade Landmarks** (`2× Rover Recharge`, `+50% Extractor Speed`, `+50% Rover Speed`).
  * **Staged Bio Unlocks:** **Algae** (`+2`/`+3` Vit) unlocks at `Warmth ≥ 15` → **Mushroom Groves** (`+3`/`+5` Vit) at `Atmo ≥ 15` → **Meadows & Blooming Oases** (`+6`/`+10` Vit) at `Warmth ≥ 45 & Atmo ≥ 45`.
  * **Colony Ship Finale (Zone 5 — Colony Summit):** Unlocks at `75 Warmth · 75 Atmo · 50 Vitality`; feeding the **Colony Landing Beacon** lands the Colony Ship with a Victory & Stats screen + endless play option.
* **Rover Onboard Battery, Task Queueing & Extractor Assist (Zero Global Power):**
  * Rovers carry onboard charges (`2` on Dock I → `3` on Dock II → `4` on Dock III).
  * **Interruptible Recharging & Immediate Return:** Rovers dispatch anytime `charge ≥ 1` (interrupting Dock recharge or return trips), support **task queueing (`Q1`, `Q2`)**, and return straight to Dock once no tasks remain.
  * **Attended vs. Unattended Consistency:** Rovers perform quick `1.5s` installs on Stations, Obstacles, Bio Planters, and Extractors (which then run unattended), while staying on site for bare hand-mining (`7s`, `1` shard fallback), Wreck salvaging, Microchip scans, and **`4×` Extractor Assist**.
  * **Auto-Cycling On-Node Extractors + Brine Geysers:** Extractors installed directly ON **Mountains** (`Thermal Drill`), **Brine Geysers** (`Brine Sifter` — fixes Water/Algae soft-lock), **Crystal Spires** (`Crystal Tap`), and **Living Tiles** (`Bio-Dome`) auto-cycle (`18s → 13s → 9s`, yielding `2+` shards) whenever their single Pod is unpacked—and double-clicking any cycling Extractor dispatches a Rover for **`4×` speed Assist**.
* **UX Polish Already Built Into `v4`:** Compact hexes (`hexSize: 31`), screen-sized locked zone badges, contextual floating popovers, click-to-toggle popups, stays closed after drags, double-click fast Pod unpack & Rover dispatch, drag Rare Crates straight off Wrecks, and visual-only periodic flavor events.

### Ideas Explicitly Tested & Cut (Avoid Re-Introducing Unless Reconsidered)
* Conveyor/factory automation & tick debugging (archived v0.3)
* `3→1` / `5→2` merging & `7-hex` flower pattern merge (caused board-pair deadlocks on multi-chain maps; 7-hex felt awkward)
* Multi-hex polyhex buildings & off-board Placement Tray (clunky rotation/space UX)
* Crafting menus / Fabricator (diluted pure merge identity)
* Global Battery / Solar Panels & Cargo Lockers (felt unnecessary under `2→1` merging + Rover onboard battery)
* Tile adjacency synergies & free-item random events

---

## 2. Current HEXAFORM Files

* **Core Design Docs (`docs/hexaform/`):**
  * `docs/hexaform/hexaform_gdd-v1.0.md` — Active One-Page GDD (v1.4)
  * `docs/hexaform/hexaform_content_v1.0.md` — Concrete chains, zones, stations & loot sheet (v1.4)
  * `docs/hexaform/hexaform_art_and_branding.md` — Split-biome hexagon `O` logo/icon concept, Phase 1 → Phase 2 art roadmap & concept gallery
* **Playable Single-File Prototypes (`site/prototypes/hexaform/`):**
  * `site/prototypes/hexaform/v4.html` — **Latest prototype** (staged zones, fixed stations, Rover queueing + `4×` assist, balanced Vitality/Spores, Colony Ship finale)
  * `site/prototypes/hexaform/v1.html`, `v2.html`, `v3.html` — Earlier iterations kept for comparison
* **Concept Art (`docs/hexaform/art/`):**
  * `docs/hexaform/art/hexaform_concept_hex_v1_vector.jpg` — Primary Phase 1 overhead vector direction
  * `docs/hexaform/art/hexaform_concept_dir1_isometric_diorama.jpg`, `dir2_topdown_tactile.jpg`, `dir3_cozy_pixel_scifi.jpg` — Earlier mood/lighting references for Phase 2 polish
* **Archive:** `archive/` (legacy *Terrafold* GDDs and concept art — read-only reference)

---

## 3. What Might Be Next

1. **Playtest Latest `site/prototypes/hexaform/v4.html` Updates (Immediate Next Step):**
   * Verify how the newest **Rover queueing, interruptible recharge, `4×` Extractor Assist, and tuned Vitality/Spore curve** feel on a full playthrough from Zone 0 all the way to the **Colony Ship landing**.
   * Note any pacing spikes (e.g., mid-game Module counts to reach `45` / `75` Warmth & Atmo, Wreck drop rates, or Rover recharge speed).
2. **Prototype `v5` Gameplay & Usability Additions (If Needed Before Production Architecture):**
   * **Merge Chain Codex / Reference Drawer:** Compact visual strip showing each chain's `T1 → T5` icons/names so players immediately know what merges into what without guessing.
   * **Save / Load (`localStorage`) + Export/Import Save String** so longer playtests survive refreshes.
   * **More Distinct Mid-Game Landmarks / Choices:** Evaluate if `3` Microchip Landmarks + `4` Finite Wrecks feel rich enough for a full 30–45 minute run, or if we want 1–2 more unique one-time world objectives/perks.
   * **Audio / Tactile Juice Prototype Pass:** Minimal Web Audio API chimes (merge pop pitch-scaling by tier, station spool-up hum, milestone thaw chime) to test cozy zen feel.
3. **Move From Single-File Prototype → Real Production Codebase:**
   * Once gameplay & pacing pass the fun test, scaffold a clean **Vite + TypeScript + Canvas/PixiJS** project with JSON-driven chain/zone configs.
   * Implement **Phase 2 Cozy 2.5D Graphics** (keeping axial `(q, r)` simulation decoupled from rendering projection: slight vertical tilt, beveled hex cliffs, soft shadows, water shimmer, living biome art, and the **HEXAFORM** split-biome hexagon logo/favicon).
   * *(Optional)* Generate the matching AI-painted **Phase 2 Polished 2.5D Hex Frontier** concept art mockup (hit temporary quota in the previous session).

---

## 4. Quick Prompt to Resume in a Fresh Session

> *"Working on HEXAFORM only. Read `docs/hexaform/SESSION_HANDOFF.md`, `docs/hexaform/hexaform_gdd-v1.0.md`, and `docs/hexaform/hexaform_content_v1.0.md` to get up to speed. I just playtested `site/prototypes/hexaform/v4.html` and here is what I noticed: [your playtest notes / next goal]."*
