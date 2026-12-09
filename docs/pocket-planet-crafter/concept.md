# Future Game Concept — "Pocket Planet Crafter" (Working Title)

## Elevator Pitch
A 2D top-down take on **The Planet Crafter**. You control a single astronaut on a barren alien world: mine resources, loot crashed wrecks, craft machines from recipes, and raise the planet's **Heat, Pressure, Oxygen, and Biomass** to turn it from dead rock into a living world.

**Merging is NOT a pillar.** (An earlier draft centred on merge-crafting; that was dropped.)

## Decisions (Session 2)
* **Perspective:** top-down, free movement (*Forager* / *Core Keeper* feel).
* **v1 prototype:** a near-faithful 2D translation of The Planet Crafter's core loop. It is acceptable to be close to a pure copy at first.
* **Differentiation:** a deliberate twist is deferred. Direction is still open, so v1 should be built to keep options open (e.g. keep the terraform stats and world-state systems cleanly separated and data-driven).

## Core Loop (v1)
1. **Explore & Gather:** move around a small hand-crafted 2D map, mine ore nodes, open supply crates, and scavenge wrecks.
2. **Craft:** spend resources on recipes (e.g. `3 Iron + 2 Silica → Heater`) via a blueprint menu. Craft tools, suit upgrades, and terraforming machines.
3. **Survive softly:** Oxygen and Power act as limits on how far and long you can roam. Refill at base.
4. **Terraform:** placed machines raise Heat, Pressure, Oxygen, and Biomass. Crossing milestones changes the map visually and unlocks new zones and recipes.

## Key Pillars
* **One character, strong presence:** exploration and wreck-looting are the main hook.
* **Planet Crafter progression:** environmental milestones unlock regions and tech (melt ice to reach caves, raise biomass to unlock seed vaults) instead of arbitrary gates.
* **Visible transformation:** the map must clearly change as stats rise (barren rock, then water and algae, then forest).

## Twist Candidates (undecided, revisit after v1 is playable)
* Visible planet simulation (water/flora/weather spread).
* Ecosystem seeding with self-terraforming creatures and plants.
* Exploration hazards (storms, fog) cleared by terraforming.
* Cozy tone (no death, soft limits).

## Open Questions
* Should machines be placed anywhere in the open world, or only on base/outpost pads?
* How large should the v1 map be, and how many stages and recipes are needed to prove the loop?
* How is hauling kept quick (cargo capacity, base storage range, late-game shortcuts)?

## Decisions (Session 3)
* **Survival is a pillar:** Oxygen, Water and Food. The starting suit holds only a small reserve.
* **Supplies:** crafted at base and carried in cargo (they take cargo space), then used automatically when a meter runs low. Upgrades such as tanks and recyclers reduce the dependence over time.
* **Slow progression:** upgrades and tier-2 machines are blueprints found in wrecks, gated further by terraform milestones. Terraform rates are slow.
* **Base building** is deferred to v3. The leading idea is that base buildings are the crafting stations (Fabricator, Life Support, Greenhouse, Storage, Refinery) that gate recipes.
