<sub>[Focus Areas](Focus-Areas) · Design document §3</sub>

**Available from:** Game Start

**10 breakthroughs** — CORE 3 · STANDARD 1 · UNCOMMON 3 · RARE 1 · UNIQUE 2 — Primitive – Ancient

**Builds on:** [Fire](Fire) (1) · [Observation](Observation) (1) · [Philosophy and the Arts](Philosophy-and-the-Arts) (1) · [Trade](Trade) (1)

**Leads into:** [Fire](Fire) (1) · [Observation](Observation) (1) · [Mining](Mining) (2) · [Construction](Construction) (3) · [Seafaring](Seafaring) (1) · [Warfare](Warfare) (1) · [Philosophy and the Arts](Philosophy-and-the-Arts) (1) · [Water Management](Water-Management) (1) · [Mechanics](Mechanics) (1)

<sub>The numbers count prerequisite links between this focus and the other. [How to read the tables](Mechanical-Grounding#notation-in-the-unlocks-column).</sub>

## Overview

| ID | Breakthrough | Tier | Era | Prerequisites |
|---|---|---|---|---|
| [S01](#s01--tool-knapping) | Tool Knapping | CORE | Primitive | None |
| [S02](#s02--grinding--polishing) | Grinding & Polishing | STANDARD | Primitive | [S01](#s01--tool-knapping "Tool Knapping · CORE · Primitive") |
| [S03](#s03--quarrying) | Quarrying | CORE | Ancient | [S01](#s01--tool-knapping "Tool Knapping · CORE · Primitive") |
| [S04](#s04--ore-identification) | Ore Identification | CORE | Primitive | [S01](#s01--tool-knapping "Tool Knapping · CORE · Primitive") |
| [S05](#s05--obsidian-working) | Obsidian Working | UNCOMMON | Primitive | [S01](#s01--tool-knapping "Tool Knapping · CORE · Primitive") + Volcanic region |
| [S07](#s07--flint-knapping-mastery) | Flint Knapping Mastery | UNCOMMON | Primitive | [S01](#s01--tool-knapping "Tool Knapping · CORE · Primitive") |
| [S08](#s08--jadegemstone-working) | Jade/Gemstone Working | UNCOMMON | Ancient | [S02](#s02--grinding--polishing "Grinding & Polishing · STANDARD · Primitive") |
| [S09](#s09--geopolymer-concrete) | Geopolymer Concrete | RARE | Ancient | [S03](#s03--quarrying "Quarrying · CORE · Ancient") + [F02](Fire#f02--kiln-construction "Kiln Construction · CORE · Primitive") (Kiln Construction) |
| [S10](#s10--obsidian-trade-empire) | Obsidian Trade Empire | UNIQUE | Ancient | [S05](#s05--obsidian-working "Obsidian Working · UNCOMMON · Primitive") (Obsidian Working) + [TR01](Trade#tr01--barter-system "Barter System · STANDARD · Primitive") + Volcanic region |
| [S11](#s11--megalithic-observatory) | Megalithic Observatory | UNIQUE | Ancient | [CU02](Philosophy-and-the-Arts#cu02--monumental-architecture "Monumental Architecture · CORE · Ancient") (Monumental Architecture — the megaliths) + [O01](Observation#o01--star-tracking "Star Tracking · CORE · Primitive") + Isolated start or Coastal start |

## Prerequisite map

```mermaid
flowchart LR
  n_S01["S01 Tool Knapping"]:::CORE
  n_S02["S02 Grinding #38; Polishing"]:::STANDARD
  n_S08["S08 Jade/Gemstone Working"]:::UNCOMMON
  n_S03["S03 Quarrying"]:::CORE
  n_S09["S09 Geopolymer Concrete"]:::RARE
  n_S04["S04 Ore Identification"]:::CORE
  n_S05["S05 Obsidian Working"]:::UNCOMMON
  n_S10["S10 Obsidian Trade Empire"]:::UNIQUE
  n_S07["S07 Flint Knapping Mastery"]:::UNCOMMON
  n_S11["S11 Megalithic Observatory"]:::UNIQUE
  n_S01 --> n_S02
  n_S01 --> n_S03
  n_S01 --> n_S04
  n_S01 --> n_S05
  n_S01 --> n_S07
  n_S02 --> n_S08
  n_S03 --> n_S09
  n_S05 --> n_S10
  classDef CORE fill:#dbeafe,stroke:#1d4ed8,color:#0b1b3b
  classDef STANDARD fill:#f1f5f9,stroke:#64748b,color:#0f172a
  classDef UNCOMMON fill:#dcfce7,stroke:#15803d,color:#052e16
  classDef RARE fill:#fef3c7,stroke:#b45309,color:#3b2005
  classDef UNIQUE fill:#fae8ff,stroke:#a21caf,color:#3b0a3f
```

<sub>Prerequisites within this focus. Box colour is the tier (blue CORE, grey STANDARD, green UNCOMMON, amber RARE, purple UNIQUE); dotted arrows are alternatives (“or”); a line can pass behind another box, so follow it from its start. 3 of these 10 breakthroughs also need breakthroughs from other foci, which the overview above lists.</sub>

## Breakthroughs

### S01 · Tool Knapping

- **Tier:** CORE · **Era:** Primitive
- **Prerequisites:** None
- **Unlocks:** **Warrior**, **Scout** (units); **Remove Forest**, **Remove Jungle** (improvements). Stone tools: the first weapons and the first clearing of land.
- **Notes:** Foundation.
- **Leads to:** [S02 Grinding & Polishing](#s02--grinding--polishing "Grinding & Polishing · STANDARD · Primitive"), [S03 Quarrying](#s03--quarrying "Quarrying · CORE · Ancient"), [S04 Ore Identification](#s04--ore-identification "Ore Identification · CORE · Primitive"), [S05 Obsidian Working](#s05--obsidian-working "Obsidian Working · UNCOMMON · Primitive"), [S07 Flint Knapping Mastery](#s07--flint-knapping-mastery "Flint Knapping Mastery · UNCOMMON · Primitive"), [SF02 Dugout Canoe](Seafaring#sf02--dugout-canoe "Dugout Canoe · CORE · Primitive"), [WA03 Archery](Warfare#wa03--archery "Archery · CORE · Primitive"), [CU04 Musical Instruments](Philosophy-and-the-Arts#cu04--musical-instruments "Musical Instruments · STANDARD · Primitive"), [MC01 Wheel](Mechanics#mc01--wheel "Wheel · CORE · Primitive")

### S02 · Grinding & Polishing

- **Tier:** STANDARD · **Era:** Primitive
- **Prerequisites:** [S01](#s01--tool-knapping "Tool Knapping · CORE · Primitive")
- **Unlocks:** ⟨[-25]% construction time for [Quarry] improvements⟩ — polished stone cuts stone. Polished tools and decorative stonework.
- **Notes:** Neolithic revolution in tool quality.
- **Leads to:** [S08 Jade/Gemstone Working](#s08--jadegemstone-working "Jade/Gemstone Working · UNCOMMON · Ancient")

### S03 · Quarrying

- **Tier:** CORE · **Era:** Ancient
- **Prerequisites:** [S01](#s01--tool-knapping "Tool Knapping · CORE · Primitive")
- **Unlocks:** **Walls**, **Stone Works** (and the Babylonian **Walls of Babylon**); **Quarry** (improvement); *unlocks* **[Construction](Construction)** focus.
- **Leads to:** [S09 Geopolymer Concrete](#s09--geopolymer-concrete "Geopolymer Concrete · RARE · Ancient"), [CO02 Post and Lintel](Construction#co02--post-and-lintel "Post and Lintel · CORE · Ancient"), [CO03 Arch Construction](Construction#co03--arch-construction "Arch Construction · CORE · Ancient"), [CO05 Corbel Arch/Vault](Construction#co05--corbel-archvault "Corbel Arch/Vault · STANDARD · Ancient"), [WM01 Canal Building](Water-Management#wm01--canal-building "Canal Building · CORE · Ancient")

### S04 · Ore Identification

- **Tier:** CORE · **Era:** Primitive
- **Prerequisites:** [S01](#s01--tool-knapping "Tool Knapping · CORE · Primitive")
- **Unlocks:** *Reveals* **Copper**, **Gold Ore**, **Gems** and **Iron** (their `revealedBy` — hidden until now); **Mine** (improvement); *unlocks* **[Mining](Mining)** focus. Suddenly you see where the wealth is buried.
- **Notes:** Exciting map reveal moment — suddenly you see where the wealth is buried.
- **Leads to:** [F04 Smelting Discovery](Fire#f04--smelting-discovery "Smelting Discovery · CORE · Primitive"), [O08 Geological Observation](Observation#o08--geological-observation "Geological Observation · CORE · Ancient"), [MI05 Deep Shaft Mining](Mining#mi05--deep-shaft-mining "Deep Shaft Mining · CORE · Ancient"), [MI06B Volcanic Ash Processing](Mining#mi06b--volcanic-ash-processing "Volcanic Ash Processing · STANDARD · Ancient")

### S05 · Obsidian Working

- **Tier:** UNCOMMON · **Era:** Primitive
- **Prerequisites:** [S01](#s01--tool-knapping "Tool Knapping · CORE · Primitive") + Volcanic region
- **Unlocks:** *Reveals* **Obsidian**ⁿ (new luxury resource, found on Volcanic tiles; improved by Mine); **Obsidian Warrior**ⁿ [unit, Sword type; cost 45; mv 2; str 10; requires **Obsidian**]. Sharper than steel, and a luxury besides.
- **Notes:** Sharper than modern surgical steel.
- **Leads to:** [S10 Obsidian Trade Empire](#s10--obsidian-trade-empire "Obsidian Trade Empire · UNIQUE · Ancient")

### S07 · Flint Knapping Mastery

- **Tier:** UNCOMMON · **Era:** Primitive
- **Prerequisites:** [S01](#s01--tool-knapping "Tool Knapping · CORE · Primitive")
- **Unlocks:** ⟨[+10]% Strength &lt;for [Ranged] units>⟩. Better points fly truer.

### S08 · Jade/Gemstone Working

- **Tier:** UNCOMMON · **Era:** Ancient
- **Prerequisites:** [S02](#s02--grinding--polishing "Grinding & Polishing · STANDARD · Primitive")
- **Unlocks:** **Jeweler**ⁿ [95/1; +2 Gold; ⟨[+1 Gold] from [Gems] tiles [in this city]⟩; ⟨[+1 Gold] from [Silver] tiles [in this city]⟩; ⟨Provides [1] [Jewelry]⟩].

### S09 · Geopolymer Concrete

- **Tier:** RARE · **Era:** Ancient
- **Prerequisites:** [S03](#s03--quarrying "Quarrying · CORE · Ancient") + [F02](Fire#f02--kiln-construction "Kiln Construction · CORE · Primitive") (Kiln Construction)
- **Unlocks:** **Geopolymer Works**ⁿ [30/0; cityHealth +25; ⟨[-25]% maintenance cost for [All] buildings [in this city]⟩]. Buildings that shrug off siege and time — without the Roman Concrete path.
- **Notes:** Speculative: Egyptian/ancient concrete theories.

### S10 · Obsidian Trade Empire

- **Tier:** UNIQUE · **Era:** Ancient
- **Prerequisites:** [S05](#s05--obsidian-working "Obsidian Working · UNCOMMON · Primitive") (Obsidian Working) + [TR01](Trade#tr01--barter-system "Barter System · STANDARD · Primitive") + Volcanic region
- **Unlocks:** **Obsidian Exchange**ⁿ [replaces Market; 100/0; +3 Gold; Gold +25%; Merchant ×1; ⟨[+2 Gold] from [Obsidian] tiles [in this city]⟩]. Civ uniques: ⟨[+2 Gold] from [Volcanic] tiles [in all cities]⟩; ⟨[+1 Production] from [Obsidian] tiles [in all cities]⟩. Every vent you hold is a trade good.
- **Notes:** Mesoamerican obsidian trade networks spanned thousands of miles.

### S11 · Megalithic Observatory

- **Tier:** UNIQUE · **Era:** Ancient
- **Prerequisites:** [CU02](Philosophy-and-the-Arts#cu02--monumental-architecture "Monumental Architecture · CORE · Ancient") (Monumental Architecture — the megaliths) + [O01](Observation#o01--star-tracking "Star Tracking · CORE · Primitive") + Isolated start or Coastal start
- **Unlocks:** **Standing Stones**ⁿ [national wonder; 100/0; +3 Science, +2 Faith; +10% Insight to [Observation](Observation) and [Mathematics](Mathematics)]. Civ unique: ⟨[+1 Science] from all [World Wonder] buildings⟩ and ⟨[+1 Science] from all [Monument] buildings⟩ — every monument is an instrument.
- **Notes:** Stonehenge, Newgrange, Carnac.
