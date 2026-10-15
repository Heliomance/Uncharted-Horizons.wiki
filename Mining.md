<sub>[Focus Areas](Focus-Areas) · Design document §3</sub>

**Available from:** [S04](Stonework#s04--ore-identification "Ore Identification · CORE · Primitive") (Ore Identification)

*Also reachable in this focus (dual-path; home focus in parentheses): Explosives / non-gunpowder ([CH08](Chemistry#ch08--explosives-non-gunpowder "Explosives (non-gunpowder) · STANDARD · Modern"), from [Chemistry](Chemistry)).*

**10 breakthroughs** — CORE 6 · STANDARD 3 · UNIQUE 1 — Ancient – Space

**Builds on:** [Fire](Fire) (1) · [Stonework](Stonework) (2) · [Observation](Observation) (1) · [Construction](Construction) (1) · [Mechanics](Mechanics) (1) · [Chemistry](Chemistry) (3) · [Nuclear Physics](Nuclear-Physics) (1) · [Space Engineering](Space-Engineering) (1)

**Leads into:** [Fire](Fire) (1) · [Farming](Farming) (1) · [Metallurgy](Metallurgy) (3) · [Construction](Construction) (1) · [Warfare](Warfare) (1) · [Mechanics](Mechanics) (1) · [Chemistry](Chemistry) (1) · [Nuclear Physics](Nuclear-Physics) (1) · [Quintessic Physics](Quintessic-Physics) (1) · [Space Engineering](Space-Engineering) (1) · [Energy Systems](Energy-Systems) (3)

<sub>The numbers count prerequisite links between this focus and the other. [How to read the tables](Mechanical-Grounding#notation-in-the-unlocks-column).</sub>

**Resource System Note:** Surface mineral deposits (copper, tin, gold, iron, gems) are revealed by [S04](Stonework#s04--ore-identification "Ore Identification · CORE · Primitive") (Ore Identification) and become extractable through [F04](Fire#f04--smelting-discovery "Smelting Discovery · CORE · Primitive") (Smelting — for soft metals) and [ME04](Metallurgy#me04--iron-smelting "Iron Smelting · CORE · Ancient") (Iron Smelting — for iron). The Mining focus is about going deeper, finding strategic resources, and improving extraction efficiency.

## Overview

| ID | Breakthrough | Tier | Era | Prerequisites |
|---|---|---|---|---|
| [MI05](#mi05--deep-shaft-mining) | Deep Shaft Mining | CORE | Ancient | [S04](Stonework#s04--ore-identification "Ore Identification · CORE · Primitive") + [CO01](Construction#co01--mud-brick-construction "Mud Brick Construction · CORE · Primitive") (Mud Brick — shaft support) |
| [MI06](#mi06--coal-discovery) | Coal Discovery | CORE | Medieval | [MI05](#mi05--deep-shaft-mining "Deep Shaft Mining · CORE · Ancient") |
| [MI06B](#mi06b--volcanic-ash-processing) | Volcanic Ash Processing | STANDARD | Ancient | [S04](Stonework#s04--ore-identification "Ore Identification · CORE · Primitive") + Volcanic region |
| [MI07](#mi07--petroleum-discovery) | Petroleum Discovery | CORE | Early Modern | [MI05](#mi05--deep-shaft-mining "Deep Shaft Mining · CORE · Ancient") + [O08](Observation#o08--geological-observation "Geological Observation · CORE · Ancient") (Geological Observation) + [MC08](Mechanics#mc08--steam-engine "Steam Engine · CORE · Early Modern") (Steam Engine — the steam-driven drilling rig, and an industry that wanted lamp oil) |
| [MI08](#mi08--saltpeter-mining) | Saltpeter Mining | CORE | Medieval | [MI05](#mi05--deep-shaft-mining "Deep Shaft Mining · CORE · Ancient") + [CH01](Chemistry#ch01--alchemy "Alchemy · CORE · Classical") (Alchemy — saltpetre was an alchemist's find) |
| [MI10](#mi10--uranium-discovery) | Uranium Discovery | CORE | Modern | [MI05](#mi05--deep-shaft-mining "Deep Shaft Mining · CORE · Ancient") + [NP01](Nuclear-Physics#np01--radioactivity "Radioactivity · CORE · Modern") (Radioactivity) |
| [MI11](#mi11--rare-earth-extraction) | Rare Earth Extraction | CORE | Atomic | [MI05](#mi05--deep-shaft-mining "Deep Shaft Mining · CORE · Ancient") + [CH06](Chemistry#ch06--periodic-table "Periodic Table · CORE · Modern") (Periodic Table) |
| [MI12](#mi12--asteroid-prospecting) | Asteroid Prospecting | STANDARD | Space | [SE02](Space-Engineering#se02--orbital-assembly "Orbital Assembly · STANDARD · Space") (Orbital Assembly) + [MI05](#mi05--deep-shaft-mining "Deep Shaft Mining · CORE · Ancient") |
| [MI13](#mi13--wood-gas-production) | Wood Gas Production | STANDARD | Early Modern | [F03](Fire#f03--charcoal-production "Charcoal Production · CORE · Primitive") (Charcoal) + [CH05](Chemistry#ch05--oxygen-theory "Oxygen Theory · CORE · Early Modern") (Oxygen Theory) |
| [MI14](#mi14--deep-earth-tradition) | Deep Earth Tradition | UNIQUE | Ancient | [MI05](#mi05--deep-shaft-mining "Deep Shaft Mining · CORE · Ancient") + Mountain/highland biome |

## Prerequisite map

```mermaid
flowchart LR
  n_MI05["MI05 Deep Shaft Mining"]:::CORE
  n_MI06["MI06 Coal Discovery"]:::CORE
  n_MI07["MI07 Petroleum Discovery"]:::CORE
  n_MI08["MI08 Saltpeter Mining"]:::CORE
  n_MI10["MI10 Uranium Discovery"]:::CORE
  n_MI11["MI11 Rare Earth Extraction"]:::CORE
  n_MI12["MI12 Asteroid Prospecting"]:::STANDARD
  n_MI14["MI14 Deep Earth Tradition"]:::UNIQUE
  n_MI06B["MI06B Volcanic Ash Processing"]:::STANDARD
  n_MI13["MI13 Wood Gas Production"]:::STANDARD
  n_MI05 --> n_MI06
  n_MI05 --> n_MI07
  n_MI05 --> n_MI08
  n_MI05 --> n_MI10
  n_MI05 --> n_MI11
  n_MI05 --> n_MI12
  n_MI05 --> n_MI14
  classDef CORE fill:#dbeafe,stroke:#1d4ed8,color:#0b1b3b
  classDef STANDARD fill:#f1f5f9,stroke:#64748b,color:#0f172a
  classDef UNCOMMON fill:#dcfce7,stroke:#15803d,color:#052e16
  classDef RARE fill:#fef3c7,stroke:#b45309,color:#3b2005
  classDef UNIQUE fill:#fae8ff,stroke:#a21caf,color:#3b0a3f
```

<sub>Prerequisites within this focus. Box colour is the tier (blue CORE, grey STANDARD, green UNCOMMON, amber RARE, purple UNIQUE); dotted arrows are alternatives (“or”); a line can pass behind another box, so follow it from its start. 8 of these 10 breakthroughs also need breakthroughs from other foci, which the overview above lists.</sub>

## Breakthroughs

### MI05 · Deep Shaft Mining

- **Tier:** CORE · **Era:** Ancient
- **Prerequisites:** [S04](Stonework#s04--ore-identification "Ore Identification · CORE · Primitive") + [CO01](Construction#co01--mud-brick-construction "Mud Brick Construction · CORE · Primitive") (Mud Brick — shaft support)
- **Unlocks:** *Reveals* **Silver** and **Salt** (deep deposits — the second reveal); ⟨[+1 Production] from [Mine] tiles [in all cities]⟩. Going underground changes everything.
- **Notes:** Going underground changes everything.
- **Leads to:** [MI06 Coal Discovery](#mi06--coal-discovery "Coal Discovery · CORE · Medieval"), [MI07 Petroleum Discovery](#mi07--petroleum-discovery "Petroleum Discovery · CORE · Early Modern"), [MI08 Saltpeter Mining](#mi08--saltpeter-mining "Saltpeter Mining · CORE · Medieval"), [MI10 Uranium Discovery](#mi10--uranium-discovery "Uranium Discovery · CORE · Modern"), [MI11 Rare Earth Extraction](#mi11--rare-earth-extraction "Rare Earth Extraction · CORE · Atomic"), [MI12 Asteroid Prospecting](#mi12--asteroid-prospecting "Asteroid Prospecting · STANDARD · Space"), [MI14 Deep Earth Tradition](#mi14--deep-earth-tradition "Deep Earth Tradition · UNIQUE · Ancient"), [ME06 Damascus/Wootz Steel](Metallurgy#me06--damascuswootz-steel "Damascus/Wootz Steel · UNIQUE · Classical"), [QM-E16 Boundary Survey](Quintessic-Physics#qm-e16--boundary-survey "Boundary Survey · CORE · Modern"), [ES09 Geothermal Power](Energy-Systems#es09--geothermal-power "Geothermal Power · UNCOMMON · Modern")

### MI06 · Coal Discovery

- **Tier:** CORE · **Era:** Medieval
- **Prerequisites:** [MI05](#mi05--deep-shaft-mining "Deep Shaft Mining · CORE · Ancient")
- **Unlocks:** *Reveals* **Coal** (the canonical Industrialization `revealedBy`); ⟨[+1 Production] from [Coal] tiles [in all cities]⟩. **Absent in [FOSSIL_FUELS_ABSENT](Worked-Example-Worlds#the-no-fossil-fuels-world) worlds**, where there is no coal to discover: the Removal Truth gives Coal ⟨Doesn't generate naturally⟩, and a discovery with nothing to find does not exist. Charcoal and renewable paths substitute.
- **Notes:** Prerequisite for Industrial revolution paths.
- **Leads to:** [ME05 Steel Production](Metallurgy#me05--steel-production "Steel Production · CORE · Classical"), [ME08 Blast Furnace](Metallurgy#me08--blast-furnace "Blast Furnace · CORE · Medieval")

### MI06B · Volcanic Ash Processing

- **Tier:** STANDARD · **Era:** Ancient
- **Prerequisites:** [S04](Stonework#s04--ore-identification "Ore Identification · CORE · Primitive") + Volcanic region
- **Unlocks:** **Pozzolana Works**ⁿ [20/0; cityHealth +10; ⟨[-25]% maintenance cost for [All] buildings [in this city]⟩; ⟨Must have an owned [Volcanic] within [2] tiles⟩]; ⟨[+1 Food] from [Volcanic] tiles [in all cities]⟩ (fertile ash). Prerequisite for Roman Concrete ([CO04](Construction#co04--roman-concrete "Roman Concrete · STANDARD · Classical")).
- **Leads to:** [CO04 Roman Concrete](Construction#co04--roman-concrete "Roman Concrete · STANDARD · Classical")

### MI07 · Petroleum Discovery

- **Tier:** CORE · **Era:** Early Modern
- **Prerequisites:** [MI05](#mi05--deep-shaft-mining "Deep Shaft Mining · CORE · Ancient") + [O08](Observation#o08--geological-observation "Geological Observation · CORE · Ancient") (Geological Observation) + [MC08](Mechanics#mc08--steam-engine "Steam Engine · CORE · Early Modern") (Steam Engine — the steam-driven drilling rig, and an industry that wanted lamp oil)
- **Unlocks:** *Reveals* **Oil** (the canonical Biology `revealedBy`); **Oil well**, **Offshore Platform** (improvements); ⟨[+1 Gold] from [Oil] tiles [in all cities]⟩ (kerosene). **Absent in [FOSSIL_FUELS_ABSENT](Worked-Example-Worlds#the-no-fossil-fuels-world) worlds**, where there is no petroleum to discover: the Removal Truth gives Oil ⟨Doesn't generate naturally⟩, and a discovery with nothing to find does not exist. Bio-organic chemistry and alcohol engines substitute.
- **Leads to:** [MC09 Internal Combustion Engine](Mechanics#mc09--internal-combustion-engine "Internal Combustion Engine · CORE · Modern"), [CH09 Petrochemistry](Chemistry#ch09--petrochemistry "Petrochemistry · STANDARD · Modern"), [ES05 Oil Power Plant](Energy-Systems#es05--oil-power-plant "Oil Power Plant · STANDARD · Modern")

### MI08 · Saltpeter Mining

- **Tier:** CORE · **Era:** Medieval
- **Prerequisites:** [MI05](#mi05--deep-shaft-mining "Deep Shaft Mining · CORE · Ancient") + [CH01](Chemistry#ch01--alchemy "Alchemy · CORE · Classical") (Alchemy — saltpetre was an alchemist's find)
- **Unlocks:** *Reveals* **Saltpeter**ⁿ (new strategic resource; on Desert, Plains and Hill tiles; improved by Mine; deposits of 2–4, like Iron); ⟨[+1] Unit Supply per city⟩ (preserved rations). **The gunpowder strategic — consumed by** the Musketman ([WA10](Warfare#wa10--gunpowder "Gunpowder · CORE · Medieval")), the Cannon ([WA22](Warfare#wa22--cannons "Cannons · STANDARD · Medieval")) and the Fireworks Ground ([F07](Fire#f07--advanced-pyrotechnics "Advanced Pyrotechnics · CORE · Medieval")); the Air Rifleman ([WA18](Warfare#wa18--pneumatic-weaponry "Pneumatic Weaponry · RARE · Early Modern")) pointedly needs none. A civilisation in a gunpowder world without nitre fights with pikes and crossbows until Rifling ([WA16](Warfare#wa16--rifling "Rifling · CORE · Early Modern")), exactly as an iron-less civilisation fights with Pikemen — and trades or marches for it meanwhile. Valuable even in [GUNPOWDER_ABSENT](Worked-Example-Worlds#the-no-gunpowder-world) worlds.
- **Notes:** Valuable for food/military supply even in [GUNPOWDER_ABSENT](Worked-Example-Worlds#the-no-gunpowder-world) games.
- **Leads to:** [F07 Advanced Pyrotechnics](Fire#f07--advanced-pyrotechnics "Advanced Pyrotechnics · CORE · Medieval"), [FA16 Nitrate Fertiliser](Farming#fa16--nitrate-fertiliser "Nitrate Fertiliser · STANDARD · Early Modern"), [WA10 Gunpowder](Warfare#wa10--gunpowder "Gunpowder · CORE · Medieval")

### MI10 · Uranium Discovery

- **Tier:** CORE · **Era:** Modern
- **Prerequisites:** [MI05](#mi05--deep-shaft-mining "Deep Shaft Mining · CORE · Ancient") + [NP01](Nuclear-Physics#np01--radioactivity "Radioactivity · CORE · Modern") (Radioactivity)
- **Unlocks:** *Reveals* **Uranium** (the canonical Atomic Theory `revealedBy`). Atomic worlds only.
- **Leads to:** [NP03 Nuclear Fission](Nuclear-Physics#np03--nuclear-fission "Nuclear Fission · CORE · Atomic")

### MI11 · Rare Earth Extraction

- **Tier:** CORE · **Era:** Atomic
- **Prerequisites:** [MI05](#mi05--deep-shaft-mining "Deep Shaft Mining · CORE · Ancient") + [CH06](Chemistry#ch06--periodic-table "Periodic Table · CORE · Modern") (Periodic Table)
- **Unlocks:** *Reveals* **Rare Earths**ⁿ (new strategic resource; on Hills and Mountain-adjacent tiles; improved by Mine; each deposit provides 2–4, like Aluminum); ⟨[+1 Science] from [Rare Earths] tiles [in all cities]⟩. The late-game high-tech strategic Civ V never had: **consumed by** the Microchip Foundry ([EN03](Electronics#en03--integrated-circuit "Integrated Circuit · CORE · Atomic")), the Fab ([EN06](Electronics#en06--semiconductor-mastery "Semiconductor Mastery · STANDARD · Atomic")), the Drone ([WA20](Warfare#wa20--drone-warfare "Drone Warfare · CORE · Atomic")) and the Solar Farm ([ES07](Energy-Systems#es07--solar-panel "Solar Panel · STANDARD · Atomic")), and a prerequisite for Miniaturisation ([EN10](Electronics#en10--miniaturization "Miniaturization · STANDARD · Atomic")). A civilisation without it cannot build the electronics line — or must trade, conquer, or (Substance worlds) transmute for it.

### MI12 · Asteroid Prospecting

- **Tier:** STANDARD · **Era:** Space
- **Prerequisites:** [SE02](Space-Engineering#se02--orbital-assembly "Orbital Assembly · STANDARD · Space") (Orbital Assembly) + [MI05](#mi05--deep-shaft-mining "Deep Shaft Mining · CORE · Ancient")
- **Unlocks:** **Asteroid Mining Station**ⁿ [940/5; ⟨Provides [2] [Iron]⟩; ⟨Provides [2] [Aluminum]⟩; ⟨Provides [2] [Aluminum] &lt;after discovering [Orbital Resource Delivery]>⟩; ⟨Provides [2] [Rare Earths] &lt;after discovering [Orbital Resource Delivery]>⟩; ⟨Limited to [3] per Civilization⟩] — the Recycling Center pattern: strategic resources from orbit end scarcity.
- **Leads to:** [SE06 Orbital Resource Delivery](Space-Engineering#se06--orbital-resource-delivery "Orbital Resource Delivery · STANDARD · Space")

### MI13 · Wood Gas Production

- **Tier:** STANDARD · **Era:** Early Modern
- **Prerequisites:** [F03](Fire#f03--charcoal-production "Charcoal Production · CORE · Primitive") (Charcoal) + [CH05](Chemistry#ch05--oxygen-theory "Oxygen Theory · CORE · Early Modern") (Oxygen Theory)
- **Unlocks:** ⟨[-25]% construction time for [Lumber mill] improvements⟩ — timber becomes fuel. **Strategically critical in [FOSSIL_FUELS_ABSENT](Worked-Example-Worlds#the-no-fossil-fuels-world) worlds.** *Also discoverable through [Chemistry](Chemistry).*
- **Notes:** Historical: wood gas vehicles were widespread in WWII fuel-scarce Europe.
- **Leads to:** [ES03-W Biomass Power Plant](Energy-Systems#es03-w--biomass-power-plant "Biomass Power Plant · STANDARD · Modern")

### MI14 · Deep Earth Tradition

- **Tier:** UNIQUE · **Era:** Ancient
- **Prerequisites:** [MI05](#mi05--deep-shaft-mining "Deep Shaft Mining · CORE · Ancient") + Mountain/highland biome
- **Unlocks:** **Mining Temple**ⁿ [replaces Stone Works; 75/1; +1 Production, +1 Faith; ⟨[+1 Production] from [Mine] tiles [in this city]⟩; +5% Insight to Mining]. Civ unique: ⟨[+1 Production] from [{Mine} {Hill}] tiles [in all cities]⟩ — the mountain's mines are sacred, and they pay.
- **Notes:** Cornish/Saxon/Andean mining traditions where mining was a sacred craft.
