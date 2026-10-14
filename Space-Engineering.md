<sub>[Focus Areas](Focus-Areas) · Design document §3</sub>

**Available from:** [RK03](Rocketry#rk03--multi-stage-rocket "Multi-Stage Rocket · CORE · Atomic") (Multi-Stage Rocket) + [MS01](Materials-Science#ms01--composite-materials "Composite Materials · CORE · Atomic") (Composite Materials)

**10 breakthroughs** — STANDARD 8 · UNCOMMON 2 — Atomic – Space

**Builds on:** [Observation](Observation) (1) · [Mining](Mining) (1) · [Construction](Construction) (2) · [Warfare](Warfare) (1) · [Medicine](Medicine) (1) · [Mechanics](Mechanics) (2) · [Chemistry](Chemistry) (2) · [Nuclear Physics](Nuclear-Physics) (2) · [Quintessic Physics](Quintessic-Physics) (2) · [Rocketry](Rocketry) (3) · [Materials Science](Materials-Science) (1) · [Genetics](Genetics) (2) · [Energy Systems](Energy-Systems) (1)

**Leads into:** [Mining](Mining) (1) · [Construction](Construction) (1) · [Relativity & Cosmology](Relativity-and-Cosmology) (1)

<sub>The numbers count prerequisite links between this focus and the other. [How to read the tables](Mechanical-Grounding#notation-in-the-unlocks-column).</sub>

All Space Engineering breakthroughs represent orbital and deep-space projects managed from Earth. They provide Earth-based bonuses (buildings, resource income, strategic advantages) and serve as prerequisites for the FTL/sub-light victory conditions. No new playable maps are opened.

## Overview

| ID | Breakthrough | Tier | Era | Prerequisites |
|---|---|---|---|---|
| [SE01](#se01--life-support-systems) | Life Support Systems | STANDARD | Atomic | [MD05](Medicine#md05--germ-theory "Germ Theory · CORE · Modern") + [CH05](Chemistry#ch05--oxygen-theory "Oxygen Theory · CORE · Early Modern") + [CO17](Construction#co17--sealed-environments "Sealed Environments · STANDARD · Modern") (Sealed Environments) |
| [SE02](#se02--orbital-assembly) | Orbital Assembly | STANDARD | Space | [RK03](Rocketry#rk03--multi-stage-rocket "Multi-Stage Rocket · CORE · Atomic") + [CO11](Construction#co11--reinforced-concrete "Reinforced Concrete · STANDARD · Modern") (Reinforced Concrete) + [MC12](Mechanics#mc12--robotics "Robotics · STANDARD · Atomic") (Robotics) |
| [SE03](#se03--radiation-shielding) | Radiation Shielding | STANDARD | Space | ([NP01](Nuclear-Physics#np01--radioactivity "Radioactivity · CORE · Modern") Radioactivity, or [QM-E16](Quintessic-Physics#qm-e16--boundary-survey "Boundary Survey · CORE · Modern") Boundary Survey) + [MS01](Materials-Science#ms01--composite-materials "Composite Materials · CORE · Atomic") |
| [SE05](#se05--closed-loop-ecology) | Closed-Loop Ecology | STANDARD | Space | [SE01](#se01--life-support-systems "Life Support Systems · STANDARD · Atomic") + [GN05](Genetics#gn05--synthetic-biology "Synthetic Biology · STANDARD · Space") (Synthetic Biology) |
| [SE06](#se06--orbital-resource-delivery) | Orbital Resource Delivery | STANDARD | Space | [MI12](Mining#mi12--asteroid-prospecting "Asteroid Prospecting · STANDARD · Space") (Asteroid Prospecting) + [CH06](Chemistry#ch06--periodic-table "Periodic Table · CORE · Modern") + [MC12](Mechanics#mc12--robotics "Robotics · STANDARD · Atomic") (Robotics) |
| [SE07](#se07--planetary-engineering-theory) | Planetary Engineering Theory | STANDARD | Space | [GN07](Genetics#gn07--extremophile-engineering "Extremophile Engineering · STANDARD · Space") + [SE06](#se06--orbital-resource-delivery "Orbital Resource Delivery · STANDARD · Space") + [O12](Observation#o12--atmospheric-science "Atmospheric Science · STANDARD · Modern") (Atmospheric Science) |
| [SE08](#se08--oneill-cylinder) | O'Neill Cylinder | UNCOMMON | Space | [SE02](#se02--orbital-assembly "Orbital Assembly · STANDARD · Space") + [SE05](#se05--closed-loop-ecology "Closed-Loop Ecology · STANDARD · Space") |
| [SE09](#se09--advanced-solar-power) | Advanced Solar Power | UNCOMMON | Space | [SE02](#se02--orbital-assembly "Orbital Assembly · STANDARD · Space") (Orbital Assembly) + [RK07](Rocketry#rk07--reusable-launch-vehicle "Reusable Launch Vehicle · STANDARD · Space") (Reusable Launch Vehicle) + [ES07](Energy-Systems#es07--solar-panel "Solar Panel · STANDARD · Atomic") (Solar Panel) |
| [SE11](#se11--generation-ship) | Generation Ship | STANDARD | Space | [SE05](#se05--closed-loop-ecology "Closed-Loop Ecology · STANDARD · Space") + [SE02](#se02--orbital-assembly "Orbital Assembly · STANDARD · Space") (Orbital Assembly) |
| [SE13](#se13--planetary-defense) | Planetary Defense | STANDARD | Space | [RK05](Rocketry#rk05--satellite-technology "Satellite Technology · CORE · Atomic") + ([WA20](Warfare#wa20--drone-warfare "Drone Warfare · CORE · Atomic") Drones, or [NP05](Nuclear-Physics#np05--nuclear-weapons "Nuclear Weapons · STANDARD · Atomic") Nuclear Weapons, or [QM-E20](Quintessic-Physics#qm-e20--quintessic-warhead "Quintessic Warhead · STANDARD · Atomic") Quintessic Warhead) |

## Prerequisite map

```mermaid
flowchart LR
  n_SE01["SE01 Life Support Systems"]:::STANDARD
  n_SE05["SE05 Closed-Loop Ecology"]:::STANDARD
  n_SE08["SE08 O'Neill Cylinder"]:::UNCOMMON
  n_SE11["SE11 Generation Ship"]:::STANDARD
  n_SE02["SE02 Orbital Assembly"]:::STANDARD
  n_SE09["SE09 Advanced Solar Power"]:::UNCOMMON
  n_SE03["SE03 Radiation Shielding"]:::STANDARD
  n_SE06["SE06 Orbital Resource Delivery"]:::STANDARD
  n_SE07["SE07 Planetary Engineering Theory"]:::STANDARD
  n_SE13["SE13 Planetary Defense"]:::STANDARD
  n_SE01 --> n_SE05
  n_SE06 --> n_SE07
  n_SE02 --> n_SE08
  n_SE05 --> n_SE08
  n_SE02 --> n_SE09
  n_SE05 --> n_SE11
  n_SE02 --> n_SE11
  classDef CORE fill:#dbeafe,stroke:#1d4ed8,color:#0b1b3b
  classDef STANDARD fill:#f1f5f9,stroke:#64748b,color:#0f172a
  classDef UNCOMMON fill:#dcfce7,stroke:#15803d,color:#052e16
  classDef RARE fill:#fef3c7,stroke:#b45309,color:#3b2005
  classDef UNIQUE fill:#fae8ff,stroke:#a21caf,color:#3b0a3f
```

<sub>Prerequisites within this focus. Box colour is the tier (blue CORE, grey STANDARD, green UNCOMMON, amber RARE, purple UNIQUE); dotted arrows are alternatives (“or”); a line can pass behind another box, so follow it from its start. 8 of these 10 breakthroughs also need breakthroughs from other foci, which the overview above lists.</sub>

## Breakthroughs

### SE01 · Life Support Systems

- **Tier:** STANDARD · **Era:** Atomic
- **Prerequisites:** [MD05](Medicine#md05--germ-theory "Germ Theory · CORE · Modern") + [CH05](Chemistry#ch05--oxygen-theory "Oxygen Theory · CORE · Early Modern") + [CO17](Construction#co17--sealed-environments "Sealed Environments · STANDARD · Modern") (Sealed Environments)
- **Unlocks:** ⟨[+10]% Strength &lt;for [Submarine] units>⟩ — the sealed hull breathes. Prerequisite for crewed spaceflight.
- **Leads to:** [SE05 Closed-Loop Ecology](#se05--closed-loop-ecology "Closed-Loop Ecology · STANDARD · Space")

### SE02 · Orbital Assembly

- **Tier:** STANDARD · **Era:** Space
- **Prerequisites:** [RK03](Rocketry#rk03--multi-stage-rocket "Multi-Stage Rocket · CORE · Atomic") + [CO11](Construction#co11--reinforced-concrete "Reinforced Concrete · STANDARD · Modern") (Reinforced Concrete) + [MC12](Mechanics#mc12--robotics "Robotics · STANDARD · Atomic") (Robotics)
- **Unlocks:** **Orbital Shipyard**ⁿ [1000/3; ⟨Can only be built &lt;in [Capital] cities>⟩; ⟨Destroyed when the city is captured⟩; ⟨[+25]% Production when constructing [Spaceship part] units [in all cities]⟩ — one yard in orbit, above the capital, where every city's parts are finished].
- **Leads to:** [MI12 Asteroid Prospecting](Mining#mi12--asteroid-prospecting "Asteroid Prospecting · STANDARD · Space"), [CO15 Orbital Construction](Construction#co15--orbital-construction "Orbital Construction · STANDARD · Space"), [RC11 Gravitational Leakage Survey](Relativity-and-Cosmology#rc11--gravitational-leakage-survey "Gravitational Leakage Survey · STANDARD · Space"), [SE08 O'Neill Cylinder](#se08--oneill-cylinder "O'Neill Cylinder · UNCOMMON · Space"), [SE09 Advanced Solar Power](#se09--advanced-solar-power "Advanced Solar Power · UNCOMMON · Space"), [SE11 Generation Ship](#se11--generation-ship "Generation Ship · STANDARD · Space")

### SE03 · Radiation Shielding

- **Tier:** STANDARD · **Era:** Space
- **Prerequisites:** ([NP01](Nuclear-Physics#np01--radioactivity "Radioactivity · CORE · Modern") Radioactivity, or [QM-E16](Quintessic-Physics#qm-e16--boundary-survey "Boundary Survey · CORE · Modern") Boundary Survey) + [MS01](Materials-Science#ms01--composite-materials "Composite Materials · CORE · Atomic")
- **Unlocks:** **Bomb Shelter** (canonical; after [MS17](Materials-Science#ms17--transformation-media "Transformation Media · STANDARD · Space") Transformation Media it gains two uniques that halve what still gets through — see [MS17](Materials-Science#ms17--transformation-media "Transformation Media · STANDARD · Space")). Radiation is named for what it does, and stellar radiation exists in every world; the warm ores taught both worlds what to shield against.
- **Notes:** Radiation is named for what it does, and stellar radiation exists in every world; the warm ores taught both worlds what to shield against.

### SE05 · Closed-Loop Ecology

- **Tier:** STANDARD · **Era:** Space
- **Prerequisites:** [SE01](#se01--life-support-systems "Life Support Systems · STANDARD · Atomic") + [GN05](Genetics#gn05--synthetic-biology "Synthetic Biology · STANDARD · Space") (Synthetic Biology)
- **Unlocks:** ⟨[-10]% maintenance cost for [All] buildings [in all cities]⟩ — nothing wasted. Prerequisite for every crewed ship.
- **Leads to:** [SE08 O'Neill Cylinder](#se08--oneill-cylinder "O'Neill Cylinder · UNCOMMON · Space"), [SE11 Generation Ship](#se11--generation-ship "Generation Ship · STANDARD · Space")

### SE06 · Orbital Resource Delivery

- **Tier:** STANDARD · **Era:** Space
- **Prerequisites:** [MI12](Mining#mi12--asteroid-prospecting "Asteroid Prospecting · STANDARD · Space") (Asteroid Prospecting) + [CH06](Chemistry#ch06--periodic-table "Periodic Table · CORE · Modern") + [MC12](Mechanics#mc12--robotics "Robotics · STANDARD · Atomic") (Robotics)
- **Unlocks:** Upgrades every **Asteroid Mining Station**: each also provides 2 Aluminum and 2 Rare Earths — deliveries from orbit, not just the belt.
- **Leads to:** [SE07 Planetary Engineering Theory](#se07--planetary-engineering-theory "Planetary Engineering Theory · STANDARD · Space")

### SE07 · Planetary Engineering Theory

- **Tier:** STANDARD · **Era:** Space
- **Prerequisites:** [GN07](Genetics#gn07--extremophile-engineering "Extremophile Engineering · STANDARD · Space") + [SE06](#se06--orbital-resource-delivery "Orbital Resource Delivery · STANDARD · Space") + [O12](Observation#o12--atmospheric-science "Atmospheric Science · STANDARD · Modern") (Atmospheric Science)
- **Unlocks:** ⟨[-25]% construction time for [All] improvements⟩ — hard land made gentle.
- **Notes:** Not actual off-world terraforming — applied to Earth's own climate challenges.

### SE08 · O'Neill Cylinder

- **Tier:** UNCOMMON · **Era:** Space
- **Prerequisites:** [SE02](#se02--orbital-assembly "Orbital Assembly · STANDARD · Space") + [SE05](#se05--closed-loop-ecology "Closed-Loop Ecology · STANDARD · Space")
- **Unlocks:** ⟨[Great Engineer] is earned [+10]% faster⟩ — the engineering of whole worlds. **O'Neill Project**ⁿ [world wonder; 1500; +8 Science, +4 Culture; ⟨[+10]% [Science] [in all cities]⟩].
- **Notes:** The ultimate engineering achievement — but you manage it from Earth.

### SE09 · Advanced Solar Power

- **Tier:** UNCOMMON · **Era:** Space
- **Prerequisites:** [SE02](#se02--orbital-assembly "Orbital Assembly · STANDARD · Space") (Orbital Assembly) + [RK07](Rocketry#rk07--reusable-launch-vehicle "Reusable Launch Vehicle · STANDARD · Space") (Reusable Launch Vehicle) + [ES07](Energy-Systems#es07--solar-panel "Solar Panel · STANDARD · Atomic") (Solar Panel)
- **Unlocks:** ⟨[+1 Production] from all [Solar Plant] buildings⟩. **Orbital Solar Array**ⁿ [world wonder; 2000; ⟨[+25]% [Production] [in all cities]⟩] — space-based solar power at scale, of which [ES11](Energy-Systems#es11--beamed-power "Beamed Power · UNCOMMON · Space") Beamed Power's small stations are the forerunners ([ES11](Energy-Systems#es11--beamed-power "Beamed Power · UNCOMMON · Space") is not required: chaining one UNCOMMON row on another would make the era's biggest project rare in practice).
- **Notes:** W18 (Space Engineering, settled) — replaces the Dyson Swarm; no forcefields, replicators or star-scale works in the Space era.

### SE11 · Generation Ship

- **Tier:** STANDARD · **Era:** Space
- **Prerequisites:** [SE05](#se05--closed-loop-ecology "Closed-Loop Ecology · STANDARD · Space") + [SE02](#se02--orbital-assembly "Orbital Assembly · STANDARD · Space") (Orbital Assembly)
- **Unlocks:** **Voyage**ⁿ — a new *stockpiled* resource, never placed on the map: the clock of a ship already underway. **Generation Ship**ⁿ [national wonder; 1500 — logically far cheaper than an FTL ship; ⟨Requires at least [2] population⟩ and ⟨Excess Food converted to Production when under construction⟩ — the Settler's own uniques, so the city stops growing while it builds; ⟨[-1] population [in this city]⟩ on completion — a Triggerable, fired when the building is built, and `addPopulation` never takes a city below one citizen (`CityPopulationManager`); ⟨Provides [1] [Voyage]⟩ — one turn of voyage per turn]. The **Generation Ship Victory** ([§4](Victories)) is won at 150 Voyage on Standard speed, the number scaled to game speed by the World-Truth ruleset derivation. A national wonder is destroyed when its city is captured (`CityConquestFunctions`), so losing the launch site stops the clock until it is rebuilt — at the cost of another citizen. A deliberately slow challenge beside the intended FTL victory.

### SE13 · Planetary Defense

- **Tier:** STANDARD · **Era:** Space
- **Prerequisites:** [RK05](Rocketry#rk05--satellite-technology "Satellite Technology · CORE · Atomic") + ([WA20](Warfare#wa20--drone-warfare "Drone Warfare · CORE · Atomic") Drones, or [NP05](Nuclear-Physics#np05--nuclear-weapons "Nuclear Weapons · STANDARD · Atomic") Nuclear Weapons, or [QM-E20](Quintessic-Physics#qm-e20--quintessic-warhead "Quintessic Warhead · STANDARD · Atomic") Quintessic Warhead)
- **Unlocks:** **Planetary Defense Network**ⁿ [national wonder; 750/0; cityStrength +10; cityHealth +100; ⟨[+15]% Strength for cities⟩; ⟨Cost increases by [180] per owned city⟩] — one network for the whole planet, hardest at its centre; ⟨[+15]% Strength for cities⟩ — every city under the orbital umbrella. (Asteroid events have no Unciv mechanism.)
