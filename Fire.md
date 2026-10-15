<sub>[Focus Areas](Focus-Areas) · Design document §3</sub>

**Available from:** Game Start

**12 breakthroughs** — CORE 5 · STANDARD 2 · UNCOMMON 2 · RARE 1 · UNIQUE 2 — Primitive – Medieval

**Builds on:** [Foraging](Foraging) (1) · [Stonework](Stonework) (1) · [Observation](Observation) (2) · [Social Organization](Social-Organization) (1) · [Mining](Mining) (1) · [Metallurgy](Metallurgy) (2) · [Warfare](Warfare) (1)

**Leads into:** [Foraging](Foraging) (1) · [Stonework](Stonework) (1) · [Mining](Mining) (1) · [Metallurgy](Metallurgy) (4) · [Warfare](Warfare) (2) · [Textiles & Materials](Textiles-and-Materials) (1) · [Mechanics](Mechanics) (1) · [Chemistry](Chemistry) (1) · [Optics](Optics) (2) · [Aeronautics](Aeronautics) (1)

<sub>The numbers count prerequisite links between this focus and the other. [How to read the tables](Mechanical-Grounding#notation-in-the-unlocks-column).</sub>

## Overview

| ID | Breakthrough | Tier | Era | Prerequisites |
|---|---|---|---|---|
| [F01](#f01--controlled-fire) | Controlled Fire | CORE | Primitive | None |
| [F02](#f02--kiln-construction) | Kiln Construction | CORE | Primitive | [F01](#f01--controlled-fire "Controlled Fire · CORE · Primitive") |
| [F03](#f03--charcoal-production) | Charcoal Production | CORE | Primitive | [F01](#f01--controlled-fire "Controlled Fire · CORE · Primitive") |
| [F04](#f04--smelting-discovery) | Smelting Discovery | CORE | Primitive | [F03](#f03--charcoal-production "Charcoal Production · CORE · Primitive") + [S04](Stonework#s04--ore-identification "Ore Identification · CORE · Primitive") (Ore Identification) |
| [F05](#f05--signal-fires) | Signal Fires | STANDARD | Ancient | [F01](#f01--controlled-fire "Controlled Fire · CORE · Primitive") + [SO03](Social-Organization#so03--tribal-law "Tribal Law · CORE · Primitive") (Tribal Law) |
| [F06](#f06--greek-fire) | Greek Fire | UNCOMMON | Classical | [F03](#f03--charcoal-production "Charcoal Production · CORE · Primitive") (Charcoal Production — wood tar) + [O08](Observation#o08--geological-observation "Geological Observation · CORE · Ancient") (Geological Observation — sulphur) |
| [F07](#f07--advanced-pyrotechnics) | Advanced Pyrotechnics | CORE | Medieval | [F03](#f03--charcoal-production "Charcoal Production · CORE · Primitive") + [O08](Observation#o08--geological-observation "Geological Observation · CORE · Ancient") (Geological Observation — sulphur) + [MI08](Mining#mi08--saltpeter-mining "Saltpeter Mining · CORE · Medieval") (Saltpeter Mining — the oxidiser) |
| [F09](#f09--controlled-burn-agriculture) | Controlled Burn Agriculture | UNCOMMON | Primitive | [F01](#f01--controlled-fire "Controlled Fire · CORE · Primitive") + [G02](Foraging#g02--seed-saving "Seed Saving · CORE · Primitive") (Seed Saving) |
| [F10](#f10--thermal-lance) | Thermal Lance | RARE | Ancient | [F01](#f01--controlled-fire "Controlled Fire · CORE · Primitive") + [F03](#f03--charcoal-production "Charcoal Production · CORE · Primitive") + [ME-B](Metallurgy#me-b--bellows "Bellows · CORE · Ancient") (Bellows) |
| [F11](#f11--volcanic-forge-tradition) | Volcanic Forge Tradition | UNIQUE | Classical | [F03](#f03--charcoal-production "Charcoal Production · CORE · Primitive") + [ME-B](Metallurgy#me-b--bellows "Bellows · CORE · Ancient") (Bellows) + Volcanic region |
| [F15](#f15--signal-fire-network) | Signal Fire Network | UNIQUE | Ancient | [F05](#f05--signal-fires "Signal Fires · STANDARD · Ancient") (Signal Fires) + [WA06](Warfare#wa06--fortification-design "Fortification Design · CORE · Ancient") (Fortification Design) + Mountain/highland or Many neighbors biome |
| [F16](#f16--turbary) | Turbary | STANDARD | Ancient | [F03](#f03--charcoal-production "Charcoal Production · CORE · Primitive") (Charcoal Production) + Marsh in territory |

## Prerequisite map

```mermaid
flowchart LR
  n_F01["F01 Controlled Fire"]:::CORE
  n_F02["F02 Kiln Construction"]:::CORE
  n_F03["F03 Charcoal Production"]:::CORE
  n_F04["F04 Smelting Discovery"]:::CORE
  n_F06["F06 Greek Fire"]:::UNCOMMON
  n_F07["F07 Advanced Pyrotechnics"]:::CORE
  n_F10["F10 Thermal Lance"]:::RARE
  n_F11["F11 Volcanic Forge Tradition"]:::UNIQUE
  n_F16["F16 Turbary"]:::STANDARD
  n_F05["F05 Signal Fires"]:::STANDARD
  n_F15["F15 Signal Fire Network"]:::UNIQUE
  n_F09["F09 Controlled Burn Agriculture"]:::UNCOMMON
  n_F01 --> n_F02
  n_F01 --> n_F03
  n_F03 --> n_F04
  n_F01 --> n_F05
  n_F03 --> n_F06
  n_F03 --> n_F07
  n_F01 --> n_F09
  n_F01 --> n_F10
  n_F03 --> n_F10
  n_F03 --> n_F11
  n_F05 --> n_F15
  n_F03 --> n_F16
  classDef CORE fill:#dbeafe,stroke:#1d4ed8,color:#0b1b3b
  classDef STANDARD fill:#f1f5f9,stroke:#64748b,color:#0f172a
  classDef UNCOMMON fill:#dcfce7,stroke:#15803d,color:#052e16
  classDef RARE fill:#fef3c7,stroke:#b45309,color:#3b2005
  classDef UNIQUE fill:#fae8ff,stroke:#a21caf,color:#3b0a3f
```

<sub>Prerequisites within this focus. Box colour is the tier (blue CORE, grey STANDARD, green UNCOMMON, amber RARE, purple UNIQUE); dotted arrows are alternatives (“or”); a line can pass behind another box, so follow it from its start. 8 of these 12 breakthroughs also need breakthroughs from other foci, which the overview above lists.</sub>

## Breakthroughs

### F01 · Controlled Fire

- **Tier:** CORE · **Era:** Primitive
- **Prerequisites:** None
- **Unlocks:** ⟨[+1 Production] [in all cities]⟩ (work by firelight); ⟨[+1 Food] from [Tundra] tiles [in all cities]⟩ (warmth). The foundation: fire makes every settlement a little more productive and the cold lands habitable.
- **Notes:** Foundation of civilization.
- **Leads to:** [F02 Kiln Construction](#f02--kiln-construction "Kiln Construction · CORE · Primitive"), [F03 Charcoal Production](#f03--charcoal-production "Charcoal Production · CORE · Primitive"), [F05 Signal Fires](#f05--signal-fires "Signal Fires · STANDARD · Ancient"), [F09 Controlled Burn Agriculture](#f09--controlled-burn-agriculture "Controlled Burn Agriculture · UNCOMMON · Primitive"), [F10 Thermal Lance](#f10--thermal-lance "Thermal Lance · RARE · Ancient"), [G04 Fermentation](Foraging#g04--fermentation "Fermentation · STANDARD · Primitive"), [MC07 Hero's Aeolipile (Early Steam)](Mechanics#mc07--heros-aeolipile-early-steam "Hero's Aeolipile (Early Steam) · RARE · Classical"), [CH04 Distillation](Chemistry#ch04--distillation "Distillation · CORE · Medieval"), [AE01 Hot Air Balloon](Aeronautics#ae01--hot-air-balloon "Hot Air Balloon · STANDARD · Early Modern")

### F02 · Kiln Construction

- **Tier:** CORE · **Era:** Primitive
- **Prerequisites:** [F01](#f01--controlled-fire "Controlled Fire · CORE · Primitive")
- **Unlocks:** **Shrine** (and the Maya **Pyramid** it is replaced by). ⟨[+25]% City Strength from defensive buildings⟩ — walls of fired brick. Kiln heat — fired pots, glazes, fired brick — leads on to Glassmaking ([OP01](Optics#op01--glassmaking "Glassmaking · CORE · Ancient")) and Geopolymer Concrete ([S09](Stonework#s09--geopolymer-concrete "Geopolymer Concrete · RARE · Ancient")).
- **Leads to:** [S09 Geopolymer Concrete](Stonework#s09--geopolymer-concrete "Geopolymer Concrete · RARE · Ancient"), [TX10 Paper Making](Textiles-and-Materials#tx10--paper-making "Paper Making · CORE · Ancient"), [OP01 Glassmaking](Optics#op01--glassmaking "Glassmaking · CORE · Ancient")

### F03 · Charcoal Production

- **Tier:** CORE · **Era:** Primitive
- **Prerequisites:** [F01](#f01--controlled-fire "Controlled Fire · CORE · Primitive")
- **Unlocks:** ⟨[+25]% Production when constructing [Melee] units [in all cities]⟩ — hotter fires, harder blades. The hotter fire that makes smelting ([F04](#f04--smelting-discovery "Smelting Discovery · CORE · Primitive")) and iron ([ME04](Metallurgy#me04--iron-smelting "Iron Smelting · CORE · Ancient")) possible. Wood tar, the kiln's by-product: ⟨[-25]% maintenance on road & railroads⟩; ⟨[+10]% Strength &lt;for [Water] units>⟩ — tarred roads, caulked hulls (Pitch and Tar, merged here in v3.101).
- **Notes:** Key bridge to Metallurgy.
- **Leads to:** [F04 Smelting Discovery](#f04--smelting-discovery "Smelting Discovery · CORE · Primitive"), [F06 Greek Fire](#f06--greek-fire "Greek Fire · UNCOMMON · Classical"), [F07 Advanced Pyrotechnics](#f07--advanced-pyrotechnics "Advanced Pyrotechnics · CORE · Medieval"), [F10 Thermal Lance](#f10--thermal-lance "Thermal Lance · RARE · Ancient"), [F11 Volcanic Forge Tradition](#f11--volcanic-forge-tradition "Volcanic Forge Tradition · UNIQUE · Classical"), [F16 Turbary](#f16--turbary "Turbary · STANDARD · Ancient"), [MI13 Wood Gas Production](Mining#mi13--wood-gas-production "Wood Gas Production · STANDARD · Early Modern"), [ME04 Iron Smelting](Metallurgy#me04--iron-smelting "Iron Smelting · CORE · Ancient"), [ME05 Steel Production](Metallurgy#me05--steel-production "Steel Production · CORE · Classical"), [ME08 Blast Furnace](Metallurgy#me08--blast-furnace "Blast Furnace · CORE · Medieval"), [OP01 Glassmaking](Optics#op01--glassmaking "Glassmaking · CORE · Ancient")

### F04 · Smelting Discovery

- **Tier:** CORE · **Era:** Primitive
- **Prerequisites:** [F03](#f03--charcoal-production "Charcoal Production · CORE · Primitive") + [S04](Stonework#s04--ore-identification "Ore Identification · CORE · Primitive") (Ore Identification)
- **Unlocks:** *Unlocks* **[Metallurgy](Metallurgy)** focus. ⟨[+1 Production] from [Copper] tiles [in all cities]⟩ and ⟨[+1 Gold] from [Gold Ore] tiles [in all cities]⟩ — the ores Ore Identification ([S04](Stonework#s04--ore-identification "Ore Identification · CORE · Primitive")) revealed become worth working.
- **Notes:** The moment someone puts green rock near hot charcoal. Transformative.
- **Leads to:** [ME01 Copper Working](Metallurgy#me01--copper-working "Copper Working · CORE · Primitive")

### F05 · Signal Fires

- **Tier:** STANDARD · **Era:** Ancient
- **Prerequisites:** [F01](#f01--controlled-fire "Controlled Fire · CORE · Primitive") + [SO03](Social-Organization#so03--tribal-law "Tribal Law · CORE · Primitive") (Tribal Law)
- **Unlocks:** **Signal Fire**ⁿ [improvement on Hill; 5 turns; ⟨[+1] Sight⟩; ⟨Gives a defensive bonus of [20]%⟩]. An early-warning post on high ground.
- **Leads to:** [F15 Signal Fire Network](#f15--signal-fire-network "Signal Fire Network · UNIQUE · Ancient")

### F06 · Greek Fire

- **Tier:** UNCOMMON · **Era:** Classical
- **Prerequisites:** [F03](#f03--charcoal-production "Charcoal Production · CORE · Primitive") (Charcoal Production — wood tar) + [O08](Observation#o08--geological-observation "Geological Observation · CORE · Ancient") (Geological Observation — sulphur)
- **Unlocks:** **Fire Ship**ⁿ [unit, Melee Water; cost 70; mv 4; str 14; ⟨[+50]% Strength &lt;when attacking>⟩; ⟨[+50]% Strength &lt;vs [Water] units>⟩]; ⟨[+25]% Strength &lt;for [Siege] units> &lt;vs cities> &lt;when attacking>⟩. Pine pitch, sulfur and a siphon — no petroleum required. *Also discoverable through [Warfare](Warfare) or [Seafaring](Seafaring) focus.*
- **Notes:** Historical Byzantine weapon.
- **Leads to:** [WA12 Greek Fire Naval Warfare](Warfare#wa12--greek-fire-naval-warfare "Greek Fire Naval Warfare · UNCOMMON · Classical")

### F07 · Advanced Pyrotechnics

- **Tier:** CORE · **Era:** Medieval
- **Prerequisites:** [F03](#f03--charcoal-production "Charcoal Production · CORE · Primitive") + [O08](Observation#o08--geological-observation "Geological Observation · CORE · Ancient") (Geological Observation — sulphur) + [MI08](Mining#mi08--saltpeter-mining "Saltpeter Mining · CORE · Medieval") (Saltpeter Mining — the oxidiser)
- **Unlocks:** **Fireworks Ground**ⁿ [70/1; +1 Culture, +1 Happiness; requires **Saltpeter**]. Prerequisite for Gunpowder ([WA10](Warfare#wa10--gunpowder "Gunpowder · CORE · Medieval")) unless [GUNPOWDER_ABSENT](Worked-Example-Worlds#the-no-gunpowder-world).
- **Leads to:** [WA10 Gunpowder](Warfare#wa10--gunpowder "Gunpowder · CORE · Medieval")

### F09 · Controlled Burn Agriculture

- **Tier:** UNCOMMON · **Era:** Primitive
- **Prerequisites:** [F01](#f01--controlled-fire "Controlled Fire · CORE · Primitive") + [G02](Foraging#g02--seed-saving "Seed Saving · CORE · Primitive") (Seed Saving)
- **Unlocks:** ⟨[-50]% construction time for [Remove Forest] improvements⟩ and ⟨[-50]% construction time for [Remove Jungle] improvements⟩; ⟨[+25]% Yield from pillaging tiles⟩ (burning what you clear). Land is opened fast — and what is burnt gives back.

### F10 · Thermal Lance

- **Tier:** RARE · **Era:** Ancient
- **Prerequisites:** [F01](#f01--controlled-fire "Controlled Fire · CORE · Primitive") + [F03](#f03--charcoal-production "Charcoal Production · CORE · Primitive") + [ME-B](Metallurgy#me-b--bellows "Bellows · CORE · Ancient") (Bellows)
- **Unlocks:** ⟨[+30]% Production when constructing [All] wonders [in all cities]⟩. Stone shaped by directed heat.
- **Notes:** Speculative: what if directed-heat tools were developed early?

### F11 · Volcanic Forge Tradition

- **Tier:** UNIQUE · **Era:** Classical
- **Prerequisites:** [F03](#f03--charcoal-production "Charcoal Production · CORE · Primitive") + [ME-B](Metallurgy#me-b--bellows "Bellows · CORE · Ancient") (Bellows) + Volcanic region
- **Unlocks:** **Volcanic Forge**ⁿ [replaces Forge; 120/1; +2 Production; ⟨[+1 Production] from [Volcanic] tiles [in this city]⟩; ⟨[+15]% Production when constructing [Land] units [in this city]⟩; ⟨Must have an owned [Volcanic] within [2] tiles⟩]. Civ unique: ⟨[+1 Production] from [Volcanic] tiles [in all cities]⟩ — the more vents you hold, the more you forge.
- **Notes:** Icelandic/Japanese tradition of forging with Earth's own heat.

### F15 · Signal Fire Network

- **Tier:** UNIQUE · **Era:** Ancient
- **Prerequisites:** [F05](#f05--signal-fires "Signal Fires · STANDARD · Ancient") (Signal Fires) + [WA06](Warfare#wa06--fortification-design "Fortification Design · CORE · Ancient") (Fortification Design) + Mountain/highland or Many neighbors biome
- **Unlocks:** **Signal Tower**ⁿ [20/0; ⟨[+10]% Strength for cities⟩ (applies to this city)]. Civ unique: ⟨[+20]% Strength &lt;for [Military] units> &lt;when defending> &lt;in [Hill] tiles>⟩ — the high ground warns and holds.
- **Notes:** Greek phryctoriae, Chinese beacon towers, Gondor. Relocated from the former Communications focus.

### F16 · Turbary

- **Tier:** STANDARD · **Era:** Ancient
- **Prerequisites:** [F03](#f03--charcoal-production "Charcoal Production · CORE · Primitive") (Charcoal Production) + Marsh in territory
- **Unlocks:** **Peat Cutting**ⁿ (improvement; `terrainsCanBeBuiltOn: [Marsh]`; 6 turns; ⟨[+2 Production]⟩; ⟨Does not need removal of [Marsh]⟩) — fuel burned where it lies. A bog can now be drained (the Aqueduct's flood control, [WM02](Water-Management#wm02--aqueduct "Aqueduct · CORE · Ancient")) or cut. A worked Peat Cutting also counts as a fuel tile for a Charcoal Kiln ([ME08](Metallurgy#me08--blast-furnace "Blast Furnace · CORE · Medieval")), and lets a city's Distillery make Whisky ([CH04](Chemistry#ch04--distillation "Distillation · CORE · Medieval")). Needs a Marsh in the civilisation's territory: a people with no bogs never learns to burn them. (Named apart from its improvement under the filter discipline of [§7.0](Mechanical-Grounding#filter-discipline), since the kiln and the Distillery both filter on `[Peat Cutting]`.)
- **Notes:** Pliny described the Chauci burning peat in the first century; the right to cut it, *turbary*, is one of the traditional common rights of English law.
