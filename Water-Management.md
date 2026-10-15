<sub>[Focus Areas](Focus-Areas) · Design document §3</sub>

**Available from:** [FA01](Farming#fa01--irrigation "Irrigation · CORE · Primitive") (Irrigation)

**11 breakthroughs** — CORE 3 · STANDARD 3 · UNCOMMON 1 · UNIQUE 4 — Ancient – Atomic

**Builds on:** [Stonework](Stonework) (1) · [Observation](Observation) (1) · [Farming](Farming) (3) · [Construction](Construction) (4) · [Trade](Trade) (2) · [Mechanics](Mechanics) (1) · [Chemistry](Chemistry) (1) · [Electricity](Electricity) (1)

**Leads into:** [Metallurgy](Metallurgy) (2) · [Philosophy and the Arts](Philosophy-and-the-Arts) (1) · [Medicine](Medicine) (1) · [Textiles & Materials](Textiles-and-Materials) (1) · [Mechanics](Mechanics) (3)

<sub>The numbers count prerequisite links between this focus and the other. [How to read the tables](Mechanical-Grounding#notation-in-the-unlocks-column).</sub>

## Overview

| ID | Breakthrough | Tier | Era | Prerequisites |
|---|---|---|---|---|
| [WM01](#wm01--canal-building) | Canal Building | CORE | Ancient | [FA01](Farming#fa01--irrigation "Irrigation · CORE · Primitive") + [S03](Stonework#s03--quarrying "Quarrying · CORE · Ancient") (Quarrying) |
| [WM02](#wm02--aqueduct) | Aqueduct | CORE | Ancient | [WM01](#wm01--canal-building "Canal Building · CORE · Ancient") + [CO03](Construction#co03--arch-construction "Arch Construction · CORE · Ancient") (Arch) |
| [WM03](#wm03--qanat-system) | Qanat System | UNIQUE | Ancient | [FA01](Farming#fa01--irrigation "Irrigation · CORE · Primitive") + Desert/arid biome |
| [WM05](#wm05--water-mill) | Water Mill | CORE | Classical | [WM01](#wm01--canal-building "Canal Building · CORE · Ancient") + [MC03](Mechanics#mc03--gearing "Gearing · CORE · Classical") (Gearing) |
| [WM06](#wm06--dam-construction) | Dam Construction | STANDARD | Modern | [WM02](#wm02--aqueduct "Aqueduct · CORE · Ancient") (Aqueduct — flood control) + [CO11](Construction#co11--reinforced-concrete "Reinforced Concrete · STANDARD · Modern") (Reinforced Concrete) + [EL06](Electricity#el06--electric-generator "Electric Generator · CORE · Modern") (Electric Generator) |
| [WM07](#wm07--desalination) | Desalination | STANDARD | Atomic | [CH06](Chemistry#ch06--periodic-table "Periodic Table · CORE · Modern") (Periodic Table) + [WM02](#wm02--aqueduct "Aqueduct · CORE · Ancient") |
| [WM08](#wm08--stepwell-architecture) | Stepwell Architecture | UNIQUE | Ancient | [WM02](#wm02--aqueduct "Aqueduct · CORE · Ancient") + Arid/semi-arid biome |
| [WM09](#wm09--rice-paddy-mastery) | Rice Paddy Mastery | UNIQUE | Ancient | [FA01](Farming#fa01--irrigation "Irrigation · CORE · Primitive") + [WM01](#wm01--canal-building "Canal Building · CORE · Ancient") + River biome + Tropical or Temperate biome |
| [WM10](#wm10--ice-architecture) | Ice Architecture | UNIQUE | Ancient | [CO01](Construction#co01--mud-brick-construction "Mud Brick Construction · CORE · Primitive") + [WM02](#wm02--aqueduct "Aqueduct · CORE · Ancient") + Tundra/Arctic biome |
| [WM11](#wm11--industrial-canal-network) | Industrial Canal Network | STANDARD | Early Modern | [WM01](#wm01--canal-building "Canal Building · CORE · Ancient") (Canal Building) + [CO03](Construction#co03--arch-construction "Arch Construction · CORE · Ancient") (Arch Construction) + [TR03](Trade#tr03--caravansary "Caravansary · STANDARD · Ancient") (Caravansary) + [TR06](Trade#tr06--joint-stock-company "Joint Stock Company · STANDARD · Early Modern") (Joint Stock Company — the canal companies' capital) + River biome |
| [WM12](#wm12--tidal-mill) | Tidal Mill | UNCOMMON | Medieval | [WM05](#wm05--water-mill "Water Mill · CORE · Classical") (Water Mill) + [O04](Observation#o04--tidal-patterns "Tidal Patterns · STANDARD · Primitive") (Tidal Patterns) |

## Prerequisite map

```mermaid
flowchart LR
  n_WM01["WM01 Canal Building"]:::CORE
  n_WM02["WM02 Aqueduct"]:::CORE
  n_WM06["WM06 Dam Construction"]:::STANDARD
  n_WM07["WM07 Desalination"]:::STANDARD
  n_WM08["WM08 Stepwell Architecture"]:::UNIQUE
  n_WM10["WM10 Ice Architecture"]:::UNIQUE
  n_WM05["WM05 Water Mill"]:::CORE
  n_WM12["WM12 Tidal Mill"]:::UNCOMMON
  n_WM09["WM09 Rice Paddy Mastery"]:::UNIQUE
  n_WM11["WM11 Industrial Canal Network"]:::STANDARD
  n_WM03["WM03 Qanat System"]:::UNIQUE
  n_WM01 --> n_WM02
  n_WM01 --> n_WM05
  n_WM02 --> n_WM06
  n_WM02 --> n_WM07
  n_WM02 --> n_WM08
  n_WM01 --> n_WM09
  n_WM02 --> n_WM10
  n_WM01 --> n_WM11
  n_WM05 --> n_WM12
  classDef CORE fill:#dbeafe,stroke:#1d4ed8,color:#0b1b3b
  classDef STANDARD fill:#f1f5f9,stroke:#64748b,color:#0f172a
  classDef UNCOMMON fill:#dcfce7,stroke:#15803d,color:#052e16
  classDef RARE fill:#fef3c7,stroke:#b45309,color:#3b2005
  classDef UNIQUE fill:#fae8ff,stroke:#a21caf,color:#3b0a3f
```

<sub>Prerequisites within this focus. Box colour is the tier (blue CORE, grey STANDARD, green UNCOMMON, amber RARE, purple UNIQUE); dotted arrows are alternatives (“or”); a line can pass behind another box, so follow it from its start. 10 of these 11 breakthroughs also need breakthroughs from other foci, which the overview above lists.</sub>

## Breakthroughs

### WM01 · Canal Building

- **Tier:** CORE · **Era:** Ancient
- **Prerequisites:** [FA01](Farming#fa01--irrigation "Irrigation · CORE · Primitive") + [S03](Stonework#s03--quarrying "Quarrying · CORE · Ancient") (Quarrying)
- **Unlocks:** *Unlocks* the Water Management chain. ⟨[+1 Production] in cities on [River] tiles⟩ (barge and mill-race); ⟨[+1 Gold] from each Trade Route⟩ (bulk goods by water). (Civ V has no canal improvement; the connection is abstracted.)
- **Leads to:** [CU10 Sacred River Tradition](Philosophy-and-the-Arts#cu10--sacred-river-tradition "Sacred River Tradition · UNIQUE · Ancient"), [TX10 Paper Making](Textiles-and-Materials#tx10--paper-making "Paper Making · CORE · Ancient"), [WM02 Aqueduct](#wm02--aqueduct "Aqueduct · CORE · Ancient"), [WM05 Water Mill](#wm05--water-mill "Water Mill · CORE · Classical"), [WM09 Rice Paddy Mastery](#wm09--rice-paddy-mastery "Rice Paddy Mastery · UNIQUE · Ancient"), [WM11 Industrial Canal Network](#wm11--industrial-canal-network "Industrial Canal Network · STANDARD · Early Modern"), [MC07 Hero's Aeolipile (Early Steam)](Mechanics#mc07--heros-aeolipile-early-steam "Hero's Aeolipile (Early Steam) · RARE · Classical")

### WM02 · Aqueduct

- **Tier:** CORE · **Era:** Ancient
- **Prerequisites:** [WM01](#wm01--canal-building "Canal Building · CORE · Ancient") + [CO03](Construction#co03--arch-construction "Arch Construction · CORE · Ancient") (Arch)
- **Unlocks:** **Aqueduct**; **Hanging Gardens** (world wonder). **Remove Marsh** (improvement; and the Dutch **Polder** is gated here); draining is one use of a bog — Turbary ([F16](Fire#f16--turbary "Turbary · STANDARD · Ancient")) offers the other, cutting it for peat; ⟨[+1 Food] from [Flood plains] tiles [in all cities]⟩ — the river kept in its bed (Flood Control, merged here in v3.102: the two shared their prerequisites, and Roman hydraulic engineering did both).
- **Leads to:** [MD16 Miasma Engineering](Medicine#md16--miasma-engineering "Miasma Engineering · STANDARD · Modern"), [WM06 Dam Construction](#wm06--dam-construction "Dam Construction · STANDARD · Modern"), [WM07 Desalination](#wm07--desalination "Desalination · STANDARD · Atomic"), [WM08 Stepwell Architecture](#wm08--stepwell-architecture "Stepwell Architecture · UNIQUE · Ancient"), [WM10 Ice Architecture](#wm10--ice-architecture "Ice Architecture · UNIQUE · Ancient")

### WM03 · Qanat System

- **Tier:** UNIQUE · **Era:** Ancient
- **Prerequisites:** [FA01](Farming#fa01--irrigation "Irrigation · CORE · Primitive") + Desert/arid biome
- **Unlocks:** **Qanat**ⁿ [replaces Aqueduct; 100/1; ⟨[40]% Food is carried over after population increases [in this city]⟩; ⟨[+1 Food] from [Desert] tiles [in this city]⟩; needs no fresh water]. Civ unique: ⟨[+1 Food] from [Desert] tiles [in all cities]⟩ — water that never sees the sun.
- **Notes:** Persian-inspired.

### WM05 · Water Mill

- **Tier:** CORE · **Era:** Classical
- **Prerequisites:** [WM01](#wm01--canal-building "Canal Building · CORE · Ancient") + [MC03](Mechanics#mc03--gearing "Gearing · CORE · Classical") (Gearing)
- **Unlocks:** **Water Mill**. *Also discoverable through [Energy Systems](Energy-Systems).*
- **Notes:** Absorbs the former ES01 (Water Wheel), which duplicated it. Its alternative on the industrial chain, for a civilisation without a river or water source, is the Windmill ([MC04](Mechanics#mc04--windmill "Windmill · CORE · Medieval"), v3.117).
- **Leads to:** [ME08 Blast Furnace](Metallurgy#me08--blast-furnace "Blast Furnace · CORE · Medieval"), [ME18 Plate Armour](Metallurgy#me18--plate-armour "Plate Armour · CORE · Medieval"), [WM12 Tidal Mill](#wm12--tidal-mill "Tidal Mill · UNCOMMON · Medieval"), [MC08 Steam Engine](Mechanics#mc08--steam-engine "Steam Engine · CORE · Early Modern"), [MC19 Crank and Connecting Rod](Mechanics#mc19--crank-and-connecting-rod "Crank and Connecting Rod · CORE · Medieval")

### WM06 · Dam Construction

- **Tier:** STANDARD · **Era:** Modern
- **Prerequisites:** [WM02](#wm02--aqueduct "Aqueduct · CORE · Ancient") (Aqueduct — flood control) + [CO11](Construction#co11--reinforced-concrete "Reinforced Concrete · STANDARD · Modern") (Reinforced Concrete) + [EL06](Electricity#el06--electric-generator "Electric Generator · CORE · Modern") (Electric Generator)
- **Unlocks:** ⟨[+1 Food] from [River] tiles [in all cities]⟩ — reservoirs that water the fields. **Hydro Plant** (canonical — requires **Aluminum**, must be on a River, +1 Production from River tiles; not a grid plant, so it stands beside one, as in Civ V) — the dam and its turbines (Hydroelectric Dam, merged here in v3.103).

### WM07 · Desalination

- **Tier:** STANDARD · **Era:** Atomic
- **Prerequisites:** [CH06](Chemistry#ch06--periodic-table "Periodic Table · CORE · Modern") (Periodic Table) + [WM02](#wm02--aqueduct "Aqueduct · CORE · Ancient")
- **Unlocks:** **Desalination Plant**ⁿ [125/1; ⟨[+1 Food] from [Desert] tiles [in this city]⟩; ⟨Must be next to [Coast]⟩] — the desert coast becomes a garden.

### WM08 · Stepwell Architecture

- **Tier:** UNIQUE · **Era:** Ancient
- **Prerequisites:** [WM02](#wm02--aqueduct "Aqueduct · CORE · Ancient") + Arid/semi-arid biome
- **Unlocks:** **Stepwell**ⁿ [65/1; +1 Food, +1 Culture, +1 Happiness; ⟨[+1 Food] from [Desert] tiles [in this city]⟩]. Civ unique: ⟨[+1 Happiness] in cities on [Desert] tiles⟩ — cool stone, deep water, and shade.
- **Notes:** Indian-inspired.

### WM09 · Rice Paddy Mastery

- **Tier:** UNIQUE · **Era:** Ancient
- **Prerequisites:** [FA01](Farming#fa01--irrigation "Irrigation · CORE · Primitive") + [WM01](#wm01--canal-building "Canal Building · CORE · Ancient") + River biome + Tropical or Temperate biome
- **Unlocks:** **Paddy Field**ⁿ [improvement on Marsh and on Grassland or Plains beside a River; 6 turns; +2 Food]; **Rice Granary**ⁿ [replaces Granary; 60/1; +2 Food; ⟨[+1 Food] from [Marsh] tiles [in this city]⟩]. Civ unique: ⟨[+1 Food] from [Paddy Field] tiles [in all cities]⟩ — the valley feeds a multitude.
- **Notes:** East/Southeast Asian rice civilisation.

### WM10 · Ice Architecture

- **Tier:** UNIQUE · **Era:** Ancient
- **Prerequisites:** [CO01](Construction#co01--mud-brick-construction "Mud Brick Construction · CORE · Primitive") + [WM02](#wm02--aqueduct "Aqueduct · CORE · Ancient") + Tundra/Arctic biome
- **Unlocks:** **Ice Hall**ⁿ [replaces Walls; 75/0; cityStrength +5; ⟨[+1 Food] from [Snow] tiles [in this city]⟩]. Civ uniques: ⟨[+1 Production] from [Snow] tiles [in all cities]⟩; ⟨No Maintenance costs for improvements in [Snow] tiles⟩; ⟨No Maintenance costs for improvements in [Tundra] tiles⟩ (the ice roads). Building with what the cold provides.
- **Notes:** Inuit/Sámi/Siberian arctic architecture.

### WM11 · Industrial Canal Network

- **Tier:** STANDARD · **Era:** Early Modern
- **Prerequisites:** [WM01](#wm01--canal-building "Canal Building · CORE · Ancient") (Canal Building) + [CO03](Construction#co03--arch-construction "Arch Construction · CORE · Ancient") (Arch Construction) + [TR03](Trade#tr03--caravansary "Caravansary · STANDARD · Ancient") (Caravansary) + [TR06](Trade#tr06--joint-stock-company "Joint Stock Company · STANDARD · Early Modern") (Joint Stock Company — the canal companies' capital) + River biome
- **Unlocks:** **Pound Lock**ⁿ [60/0; ⟨[+2 Gold, +2 Production] from each Trade Route⟩; ⟨Must be on [River]⟩] — one horse pulls thirty tons. **Competing Solution** ([§1.2](Competing-Solutions)): the alternative to Railway Network ([CO23](Construction#co23--railway-network "Railway Network · CORE · Early Modern")), detour margin ×1.5 while Railway Network exists in this world; if Railway Network is discovered first this is never developed, and if it arrives later this is *superseded*. Requires River. The Pound Lock carries ⟨Unavailable &lt;after discovering [Railway Network]>⟩.
- **Notes:** Britain's Canal Mania (1790s–1810s) enabled the early Industrial Revolution. One horse could pull 30 tons on a canal barge versus 1 ton on a road cart.

### WM12 · Tidal Mill

- **Tier:** UNCOMMON · **Era:** Medieval
- **Prerequisites:** [WM05](#wm05--water-mill "Water Mill · CORE · Classical") (Water Mill) + [O04](Observation#o04--tidal-patterns "Tidal Patterns · STANDARD · Primitive") (Tidal Patterns)
- **Unlocks:** **Tidal Mill**ⁿ [35/0; ⟨Must be next to [Coast]⟩; ⟨[+2 Food, +1 Production] [in this city] &lt;in cities without a [Water Mill]>⟩] — a mill for a coast with no river: it yields the Water Mill's own output, and never alongside one.
- **Notes:** Northern Ireland (7th c.) to the Thames (11th c.).
