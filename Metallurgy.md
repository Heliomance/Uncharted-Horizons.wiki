<sub>[Focus Areas](Focus-Areas) · Design document §3</sub>

**Available from:** [F04](Fire#f04--smelting-discovery "Smelting Discovery · CORE · Primitive") (Smelting Discovery)

**15 breakthroughs** — CORE 8 · STANDARD 2 · UNCOMMON 2 · RARE 1 · UNIQUE 2 — Primitive – Atomic

**Builds on:** [Fire](Fire) (4) · [Observation](Observation) (1) · [Mining](Mining) (3) · [Construction](Construction) (1) · [Philosophy and the Arts](Philosophy-and-the-Arts) (1) · [Trade](Trade) (1) · [Textiles & Materials](Textiles-and-Materials) (1) · [Water Management](Water-Management) (2) · [Mechanics](Mechanics) (2) · [Chemistry](Chemistry) (4) · [Electricity](Electricity) (1) · [Materials Science](Materials-Science) (1)

**Leads into:** [Fire](Fire) (2) · [Construction](Construction) (4) · [Seafaring](Seafaring) (3) · [Warfare](Warfare) (9) · [Trade](Trade) (1) · [Mechanics](Mechanics) (4) · [Thermodynamics](Thermodynamics) (3) · [Chemistry](Chemistry) (1) · [Electricity](Electricity) (2) · [Aeronautics](Aeronautics) (3) · [Energy Systems](Energy-Systems) (1)

<sub>The numbers count prerequisite links between this focus and the other. [How to read the tables](Mechanical-Grounding#notation-in-the-unlocks-column).</sub>

## Overview

| ID | Breakthrough | Tier | Era | Prerequisites |
|---|---|---|---|---|
| [ME01](#me01--copper-working) | Copper Working | CORE | Primitive | [F04](Fire#f04--smelting-discovery "Smelting Discovery · CORE · Primitive") (Smelting) |
| [ME-B](#me-b--bellows) | Bellows | CORE | Ancient | [ME01](#me01--copper-working "Copper Working · CORE · Primitive") + [TX01](Textiles-and-Materials#tx01--weaving "Weaving · CORE · Primitive") (Weaving — leather working) |
| [ME02](#me02--bronze-alloy) | Bronze Alloy | STANDARD | Ancient | [ME01](#me01--copper-working "Copper Working · CORE · Primitive") + Copper in territory (extracted, traded or captured) |
| [ME04](#me04--iron-smelting) | Iron Smelting | CORE | Ancient | [F03](Fire#f03--charcoal-production "Charcoal Production · CORE · Primitive") (Charcoal) + [ME-B](#me-b--bellows "Bellows · CORE · Ancient") (Bellows) + iron deposits in territory |
| [ME05](#me05--steel-production) | Steel Production | CORE | Classical | [ME04](#me04--iron-smelting "Iron Smelting · CORE · Ancient") + ([MI06](Mining#mi06--coal-discovery "Coal Discovery · CORE · Medieval") (Coal) or [F03](Fire#f03--charcoal-production "Charcoal Production · CORE · Primitive") (Charcoal)) + [ME-B](#me-b--bellows "Bellows · CORE · Ancient") (Bellows) |
| [ME06](#me06--damascuswootz-steel) | Damascus/Wootz Steel | UNIQUE | Classical | [ME05](#me05--steel-production "Steel Production · CORE · Classical") (Steel) + [MI05](Mining#mi05--deep-shaft-mining "Deep Shaft Mining · CORE · Ancient") (Deep Mining) + Desert/arid or Tropical biome |
| [ME08](#me08--blast-furnace) | Blast Furnace | CORE | Medieval | [ME04](#me04--iron-smelting "Iron Smelting · CORE · Ancient") + [CO02](Construction#co02--post-and-lintel "Post and Lintel · CORE · Ancient") (Post and Lintel) + ([WM05](Water-Management#wm05--water-mill "Water Mill · CORE · Classical") or [MC04](Mechanics#mc04--windmill "Windmill · CORE · Medieval") — bellows driven by a mill) + ([MI06](Mining#mi06--coal-discovery "Coal Discovery · CORE · Medieval") or [F03](Fire#f03--charcoal-production "Charcoal Production · CORE · Primitive")) — Coal Discovery, or Charcoal Production |
| [ME09](#me09--crucible-steel) | Crucible Steel | UNCOMMON | Medieval | [ME05](#me05--steel-production "Steel Production · CORE · Classical") + [CH01](Chemistry#ch01--alchemy "Alchemy · CORE · Classical") (Alchemy) |
| [ME12](#me12--bessemer-process) | Bessemer Process | CORE | Modern | [ME08](#me08--blast-furnace "Blast Furnace · CORE · Medieval") + [CH05](Chemistry#ch05--oxygen-theory "Oxygen Theory · CORE · Early Modern") (Oxygen Theory) |
| [ME13](#me13--aluminium-extraction) | Aluminium Extraction | CORE | Modern | [EL03](Electricity#el03--electromagnetism "Electromagnetism · CORE · Early Modern") (Electromagnetism) + [CH06](Chemistry#ch06--periodic-table "Periodic Table · CORE · Modern") (Periodic Table) |
| [ME14](#me14--titanium-working) | Titanium Working | UNCOMMON | Atomic | [ME12](#me12--bessemer-process "Bessemer Process · CORE · Modern") + [CH06](Chemistry#ch06--periodic-table "Periodic Table · CORE · Modern") (Periodic Table) |
| [ME15](#me15--memory-alloys) | Memory Alloys | RARE | Atomic | [ME14](#me14--titanium-working "Titanium Working · UNCOMMON · Atomic") + [MS01](Materials-Science#ms01--composite-materials "Composite Materials · CORE · Atomic") (Composite Materials) |
| [ME16](#me16--sacred-bronze-tradition) | Sacred Bronze Tradition | UNIQUE | Ancient | [ME02](#me02--bronze-alloy "Bronze Alloy · STANDARD · Ancient") (Bronze) + [CU02](Philosophy-and-the-Arts#cu02--monumental-architecture "Monumental Architecture · CORE · Ancient") (Monumental Architecture) + River biome |
| [ME17](#me17--assaying) | Assaying | STANDARD | Classical | [TR02](Trade#tr02--currency "Currency · CORE · Ancient") (Currency) + [O06](Observation#o06--natural-philosophy "Natural Philosophy · CORE · Classical") (Natural Philosophy) |
| [ME18](#me18--plate-armour) | Plate Armour | CORE | Medieval | [ME05](#me05--steel-production "Steel Production · CORE · Classical") (Steel) + ([WM05](Water-Management#wm05--water-mill "Water Mill · CORE · Classical") or [MC04](Mechanics#mc04--windmill "Windmill · CORE · Medieval") — a mill to drive the hammers) |

## Prerequisite map

```mermaid
flowchart LR
  n_ME01["ME01 Copper Working"]:::CORE
  n_ME_B["ME-B Bellows"]:::CORE
  n_ME04["ME04 Iron Smelting"]:::CORE
  n_ME05["ME05 Steel Production"]:::CORE
  n_ME06["ME06 Damascus/Wootz Steel"]:::UNIQUE
  n_ME09["ME09 Crucible Steel"]:::UNCOMMON
  n_ME18["ME18 Plate Armour"]:::CORE
  n_ME08["ME08 Blast Furnace"]:::CORE
  n_ME12["ME12 Bessemer Process"]:::CORE
  n_ME14["ME14 Titanium Working"]:::UNCOMMON
  n_ME15["ME15 Memory Alloys"]:::RARE
  n_ME02["ME02 Bronze Alloy"]:::STANDARD
  n_ME16["ME16 Sacred Bronze Tradition"]:::UNIQUE
  n_ME13["ME13 Aluminium Extraction"]:::CORE
  n_ME17["ME17 Assaying"]:::STANDARD
  n_ME01 --> n_ME_B
  n_ME01 --> n_ME02
  n_ME_B --> n_ME04
  n_ME04 --> n_ME05
  n_ME_B --> n_ME05
  n_ME05 --> n_ME06
  n_ME04 --> n_ME08
  n_ME05 --> n_ME09
  n_ME08 --> n_ME12
  n_ME12 --> n_ME14
  n_ME14 --> n_ME15
  n_ME02 --> n_ME16
  n_ME05 --> n_ME18
  classDef CORE fill:#dbeafe,stroke:#1d4ed8,color:#0b1b3b
  classDef STANDARD fill:#f1f5f9,stroke:#64748b,color:#0f172a
  classDef UNCOMMON fill:#dcfce7,stroke:#15803d,color:#052e16
  classDef RARE fill:#fef3c7,stroke:#b45309,color:#3b2005
  classDef UNIQUE fill:#fae8ff,stroke:#a21caf,color:#3b0a3f
```

<sub>Prerequisites within this focus. Box colour is the tier (blue CORE, grey STANDARD, green UNCOMMON, amber RARE, purple UNIQUE); dotted arrows are alternatives (“or”); a line can pass behind another box, so follow it from its start. 14 of these 15 breakthroughs also need breakthroughs from other foci, which the overview above lists.</sub>

## Breakthroughs

### ME01 · Copper Working

- **Tier:** CORE · **Era:** Primitive
- **Prerequisites:** [F04](Fire#f04--smelting-discovery "Smelting Discovery · CORE · Primitive") (Smelting)
- **Unlocks:** **Copper Warrior**ⁿ [unit, Melee; cost 45; mv 2; str 9 (Warrior 8); requires **Copper**]. The first worked metal, in the first metal hand.
- **Notes:** First worked metal.
- **Leads to:** [ME-B Bellows](#me-b--bellows "Bellows · CORE · Ancient"), [ME02 Bronze Alloy](#me02--bronze-alloy "Bronze Alloy · STANDARD · Ancient"), [TR02 Currency](Trade#tr02--currency "Currency · CORE · Ancient"), [CH01 Alchemy](Chemistry#ch01--alchemy "Alchemy · CORE · Classical"), [EL02 Voltaic Pile (Battery)](Electricity#el02--voltaic-pile-battery "Voltaic Pile (Battery) · CORE · Early Modern"), [EL08 Baghdad Battery](Electricity#el08--baghdad-battery "Baghdad Battery · RARE · Classical")

### ME-B · Bellows

- **Tier:** CORE · **Era:** Ancient
- **Prerequisites:** [ME01](#me01--copper-working "Copper Working · CORE · Primitive") + [TX01](Textiles-and-Materials#tx01--weaving "Weaving · CORE · Primitive") (Weaving — leather working)
- **Unlocks:** **Forge** (the canonical Metal Casting building: ⟨[+15]% Production when constructing [Land] units [in this city]⟩, ⟨[+1 Production] from [Iron] tiles [in this city]⟩). Forced air makes the iron path ([ME04](#me04--iron-smelting "Iron Smelting · CORE · Ancient")) possible.
- **Notes:** Forced air changes everything about metallurgy.
- **Leads to:** [F10 Thermal Lance](Fire#f10--thermal-lance "Thermal Lance · RARE · Ancient"), [F11 Volcanic Forge Tradition](Fire#f11--volcanic-forge-tradition "Volcanic Forge Tradition · UNIQUE · Classical"), [ME04 Iron Smelting](#me04--iron-smelting "Iron Smelting · CORE · Ancient"), [ME05 Steel Production](#me05--steel-production "Steel Production · CORE · Classical")

### ME02 · Bronze Alloy

- **Tier:** STANDARD · **Era:** Ancient
- **Prerequisites:** [ME01](#me01--copper-working "Copper Working · CORE · Primitive") + Copper in territory (extracted, traded or captured)
- **Unlocks:** **Statue of Zeus** (world wonder); ⟨[+10]% Strength &lt;for [Melee] units>⟩ (bronze arms and armour). Requires **Copper** in territory (Civ V has no tin; the resource rule of [Section 1.2](Discovery-Mechanics#strategic-resource-access) applies).
- **Notes:** Civ V has no tin; the resource rule of [Section 1.2](Discovery-Mechanics#strategic-resource-access) applies to Copper.
- **Leads to:** [ME16 Sacred Bronze Tradition](#me16--sacred-bronze-tradition "Sacred Bronze Tradition · UNIQUE · Ancient"), [TH14 Atmospheric Engine](Thermodynamics#th14--atmospheric-engine "Atmospheric Engine · STANDARD · Medieval")

### ME04 · Iron Smelting

- **Tier:** CORE · **Era:** Ancient
- **Prerequisites:** [F03](Fire#f03--charcoal-production "Charcoal Production · CORE · Primitive") (Charcoal) + [ME-B](#me-b--bellows "Bellows · CORE · Ancient") (Bellows) + iron deposits in territory
- **Unlocks:** **Swordsman** (unit); **Colossus** (world wonder). The Iron Age begins.
- **Leads to:** [ME05 Steel Production](#me05--steel-production "Steel Production · CORE · Classical"), [ME08 Blast Furnace](#me08--blast-furnace "Blast Furnace · CORE · Medieval"), [SF07 Viking Longship](Seafaring#sf07--viking-longship "Viking Longship · UNIQUE · Medieval"), [SF09 Caravel/Deep Ocean Ship](Seafaring#sf09--caraveldeep-ocean-ship "Caravel/Deep Ocean Ship · STANDARD · Medieval"), [WA26 Professional Army](Warfare#wa26--professional-army "Professional Army · STANDARD · Classical"), [WA27 Stirrup](Warfare#wa27--stirrup "Stirrup · STANDARD · Medieval")

### ME05 · Steel Production

- **Tier:** CORE · **Era:** Classical
- **Prerequisites:** [ME04](#me04--iron-smelting "Iron Smelting · CORE · Ancient") + ([MI06](Mining#mi06--coal-discovery "Coal Discovery · CORE · Medieval") (Coal) or [F03](Fire#f03--charcoal-production "Charcoal Production · CORE · Primitive") (Charcoal)) + [ME-B](#me-b--bellows "Bellows · CORE · Ancient") (Bellows)
- **Unlocks:** **Pikeman** (unit); ⟨[+1 Gold] from [Iron] tiles [in all cities]⟩ — pots, pans and pipes (Cast Iron, merged here in v3.100: China cast iron and made steel from it in the same centuries). (The Longswordsman and Armory move to Plate Armour, [ME18](#me18--plate-armour "Plate Armour · CORE · Medieval"); the Arsenal and Kremlin to Star Fort, [CO25](Construction#co25--star-fort "Star Fort · STANDARD · Early Modern"); the Knight to Stirrup, [WA27](Warfare#wa27--stirrup "Stirrup · STANDARD · Medieval").)
- **Leads to:** [ME06 Damascus/Wootz Steel](#me06--damascuswootz-steel "Damascus/Wootz Steel · UNIQUE · Classical"), [ME09 Crucible Steel](#me09--crucible-steel "Crucible Steel · UNCOMMON · Medieval"), [ME18 Plate Armour](#me18--plate-armour "Plate Armour · CORE · Medieval"), [CO09 Suspension Bridge](Construction#co09--suspension-bridge "Suspension Bridge · UNCOMMON · Medieval"), [WA16 Rifling](Warfare#wa16--rifling "Rifling · CORE · Early Modern"), [WA18 Pneumatic Weaponry](Warfare#wa18--pneumatic-weaponry "Pneumatic Weaponry · RARE · Early Modern"), [WA22 Cannons](Warfare#wa22--cannons "Cannons · STANDARD · Medieval"), [WA23 Bushido Warrior Code](Warfare#wa23--bushido-warrior-code "Bushido Warrior Code · UNIQUE · Medieval"), [MC05 Clockwork](Mechanics#mc05--clockwork "Clockwork · CORE · Medieval"), [MC10 Precision Machining](Mechanics#mc10--precision-machining "Precision Machining · CORE · Early Modern"), [MC15 Mainspring Energy Storage](Mechanics#mc15--mainspring-energy-storage "Mainspring Energy Storage · RARE · Medieval"), [TH14 Atmospheric Engine](Thermodynamics#th14--atmospheric-engine "Atmospheric Engine · STANDARD · Medieval")

### ME06 · Damascus/Wootz Steel

- **Tier:** UNIQUE · **Era:** Classical
- **Prerequisites:** [ME05](#me05--steel-production "Steel Production · CORE · Classical") (Steel) + [MI05](Mining#mi05--deep-shaft-mining "Deep Shaft Mining · CORE · Ancient") (Deep Mining) + Desert/arid or Tropical biome
- **Unlocks:** **Swordsmith**ⁿ [replaces Armory; 160/1; requires a **Barracks** in this city; ⟨New [Military] units start with [15] XP [in this city]⟩; ⟨[+2 Gold] from each Trade Route⟩ — blades sold across the world]. Civ unique: ⟨[+10]% Strength &lt;for [Melee] units>⟩.
- **Notes:** Indian/Middle Eastern technique — requires specific high-carbon ore deposits found in warm climates.
- **Leads to:** [WA23 Bushido Warrior Code](Warfare#wa23--bushido-warrior-code "Bushido Warrior Code · UNIQUE · Medieval")

### ME08 · Blast Furnace

- **Tier:** CORE · **Era:** Medieval
- **Prerequisites:** [ME04](#me04--iron-smelting "Iron Smelting · CORE · Ancient") + [CO02](Construction#co02--post-and-lintel "Post and Lintel · CORE · Ancient") (Post and Lintel) + ([WM05](Water-Management#wm05--water-mill "Water Mill · CORE · Classical") or [MC04](Mechanics#mc04--windmill "Windmill · CORE · Medieval") — bellows driven by a mill) + ([MI06](Mining#mi06--coal-discovery "Coal Discovery · CORE · Medieval") or [F03](Fire#f03--charcoal-production "Charcoal Production · CORE · Primitive")) — Coal Discovery, or Charcoal Production
- **Unlocks:** **Ironworks** (national wonder). Requires **Coal**. **Charcoal Kiln**ⁿ [210/2; ⟨Provides [1] [Coal] &lt;in cities without a [Distillery]> &lt;when number of [Worked [non-[{non-[Forest]} {non-[Jungle]} {non-[Peat Cutting]}]] Tiles in this city] is more than [2]>⟩ and ⟨Provides [1] [Coal] &lt;in cities with a [Distillery]> &lt;when number of [⁠[Worked [non-[{non-[Forest]} {non-[Jungle]} {non-[Peat Cutting]}]] Tiles in this city] - min([Worked [Peat Cutting] Tiles in this city], 1)] is more than [2]>⟩; ⟨[-10]% [Production] [in this city] &lt;in cities without a [Distillery]> &lt;when number of [Worked [non-[{non-[Forest]} {non-[Jungle]} {non-[Peat Cutting]}]] Tiles in this city] is more than [2]>⟩ and ⟨[-10]% [Production] [in this city] &lt;in cities with a [Distillery]> &lt;when number of [⁠[Worked [non-[{non-[Forest]} {non-[Jungle]} {non-[Peat Cutting]}]] Tiles in this city] - min([Worked [Peat Cutting] Tiles in this city], 1)] is more than [2]>⟩ — in a city with a Distillery, one worked Peat Cutting is smoking malt and does not count as fuel (`min(…, 1)`, so a Distillery claims a bog only if there is one to claim)] — lit only while its city works at least three fuel tiles: forest, jungle or a Peat Cutting. Unworked woods feed nothing, and a cold kiln costs nothing. Charcoal counts as Coal, so it fuels a Factory or an Ironclad like any other; the −10% cancels a Factory's own +10%, so a kiln-fed Factory is worth only its flat +4 at any size — charcoal does not scale with industry, which is why coal won. Either fuel opens the furnace — coal where there are seams, charcoal where there are none — and every civilisation can raise kilns: an expensive way to get Coal, worth it to a civilisation short of seams, or to one pushing to raise a coal-powered army larger than its seams could supply.
- **Notes:** In our world, Sweden ran charcoal blast furnaces into the 19th century, and England's iron was charcoal-smelted until coke took over in the 1700s.
- **Leads to:** [ME12 Bessemer Process](#me12--bessemer-process "Bessemer Process · CORE · Modern"), [CO10 Iron-Frame Construction](Construction#co10--iron-frame-construction "Iron-Frame Construction · CORE · Early Modern"), [CO23 Railway Network](Construction#co23--railway-network "Railway Network · CORE · Early Modern"), [SF12 Ironclad](Seafaring#sf12--ironclad "Ironclad · STANDARD · Modern"), [WA22 Cannons](Warfare#wa22--cannons "Cannons · STANDARD · Medieval"), [MC08 Steam Engine](Mechanics#mc08--steam-engine "Steam Engine · CORE · Early Modern"), [ES03 Coal Power Plant](Energy-Systems#es03--coal-power-plant "Coal Power Plant · STANDARD · Modern")

### ME09 · Crucible Steel

- **Tier:** UNCOMMON · **Era:** Medieval
- **Prerequisites:** [ME05](#me05--steel-production "Steel Production · CORE · Classical") + [CH01](Chemistry#ch01--alchemy "Alchemy · CORE · Classical") (Alchemy)
- **Unlocks:** ⟨[+10]% Strength &lt;for [Melee] units>⟩ — the finest pre-industrial steel. (Stacks with a Damascus tradition, as it did historically.)

### ME12 · Bessemer Process

- **Tier:** CORE · **Era:** Modern
- **Prerequisites:** [ME08](#me08--blast-furnace "Blast Furnace · CORE · Medieval") + [CH05](Chemistry#ch05--oxygen-theory "Oxygen Theory · CORE · Early Modern") (Oxygen Theory)
- **Unlocks:** **Battleship** (unit — steel hulls); ⟨[+1 Production] from [Iron] tiles [in all cities]⟩ (cheap steel). Prerequisite for Railway Network ([CO23](Construction#co23--railway-network "Railway Network · CORE · Early Modern")) and Reinforced Concrete ([CO11](Construction#co11--reinforced-concrete "Reinforced Concrete · STANDARD · Modern")).
- **Leads to:** [ME14 Titanium Working](#me14--titanium-working "Titanium Working · UNCOMMON · Atomic"), [CO11 Reinforced Concrete](Construction#co11--reinforced-concrete "Reinforced Concrete · STANDARD · Modern"), [WA19 Railgun Concept](Warfare#wa19--railgun-concept "Railgun Concept · RARE · Modern"), [TH03 Turbine Design](Thermodynamics#th03--turbine-design "Turbine Design · CORE · Modern"), [AE04 Jet Engine](Aeronautics#ae04--jet-engine "Jet Engine · STANDARD · Modern")

### ME13 · Aluminium Extraction

- **Tier:** CORE · **Era:** Modern
- **Prerequisites:** [EL03](Electricity#el03--electromagnetism "Electromagnetism · CORE · Early Modern") (Electromagnetism) + [CH06](Chemistry#ch06--periodic-table "Periodic Table · CORE · Modern") (Periodic Table)
- **Unlocks:** *Reveals* **Aluminum** (the canonical Electricity `revealedBy`); ⟨[+1 Production] from [Aluminum] tiles [in all cities]⟩.
- **Leads to:** [AE13 Rigid Airship](Aeronautics#ae13--rigid-airship "Rigid Airship · STANDARD · Modern")

### ME14 · Titanium Working

- **Tier:** UNCOMMON · **Era:** Atomic
- **Prerequisites:** [ME12](#me12--bessemer-process "Bessemer Process · CORE · Modern") + [CH06](Chemistry#ch06--periodic-table "Periodic Table · CORE · Modern") (Periodic Table)
- **Unlocks:** **Modern Armor** (unit); ⟨[+10]% Strength &lt;for [Armored] units>⟩.
- **Leads to:** [ME15 Memory Alloys](#me15--memory-alloys "Memory Alloys · RARE · Atomic"), [AE04 Jet Engine](Aeronautics#ae04--jet-engine "Jet Engine · STANDARD · Modern")

### ME15 · Memory Alloys

- **Tier:** RARE · **Era:** Atomic
- **Prerequisites:** [ME14](#me14--titanium-working "Titanium Working · UNCOMMON · Atomic") + [MS01](Materials-Science#ms01--composite-materials "Composite Materials · CORE · Atomic") (Composite Materials)
- **Unlocks:** ⟨[-33]% maintenance cost for [All] buildings [in all cities]⟩ (structures that repair themselves); all Military units gain the **Adaptive Armour**ⁿ promotion (⟨[+10]% Strength &lt;when defending>⟩).

### ME16 · Sacred Bronze Tradition

- **Tier:** UNIQUE · **Era:** Ancient
- **Prerequisites:** [ME02](#me02--bronze-alloy "Bronze Alloy · STANDARD · Ancient") (Bronze) + [CU02](Philosophy-and-the-Arts#cu02--monumental-architecture "Monumental Architecture · CORE · Ancient") (Monumental Architecture) + River biome
- **Unlocks:** **Bronze Foundry Temple**ⁿ [replaces Temple; 100/2; requires a **Shrine** in this city; +2 Faith, +1 Production, +1 Culture; ⟨Provides [1] [Copper]⟩ — the base luxury, cast rather than mined]. Civ unique: ⟨[+1 Culture, +1 Faith] from [Copper] tiles [in all cities]⟩ — the metal is sacred before it is useful.
- **Notes:** Shang/Zhou Chinese ritual bronzes, West African Benin bronzes.

### ME17 · Assaying

- **Tier:** STANDARD · **Era:** Classical
- **Prerequisites:** [TR02](Trade#tr02--currency "Currency · CORE · Ancient") (Currency) + [O06](Observation#o06--natural-philosophy "Natural Philosophy · CORE · Classical") (Natural Philosophy)
- **Unlocks:** **Mint** — metal tested for its purity, so the coin can be trusted.
- **Notes:** Archimedes and the crown (c. 250 BC).

### ME18 · Plate Armour

- **Tier:** CORE · **Era:** Medieval
- **Prerequisites:** [ME05](#me05--steel-production "Steel Production · CORE · Classical") (Steel) + ([WM05](Water-Management#wm05--water-mill "Water Mill · CORE · Classical") or [MC04](Mechanics#mc04--windmill "Windmill · CORE · Medieval") — a mill to drive the hammers)
- **Unlocks:** **Longswordsman** (unit); **Armory** — steel beaten to shape under mill-driven hammers.
- **Notes:** 14th–15th c.
