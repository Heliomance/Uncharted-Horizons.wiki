<sub>[Focus Areas](Focus-Areas) · Design document §3</sub>

**Available from:** [AH02](Animal-Husbandry#ah02--herd-animal-domestication "Herd Animal Domestication · CORE · Primitive") (Herd Animals — wool/leather) or [G01](Foraging#g01--plant-identification "Plant Identification · CORE · Primitive") (Plant fibers)

**8 breakthroughs** — CORE 3 · STANDARD 2 · UNIQUE 3 — Primitive – Atomic

**Builds on:** [Fire](Fire) (1) · [Foraging](Foraging) (3) · [Animal Husbandry](Animal-Husbandry) (1) · [Trade](Trade) (1) · [Water Management](Water-Management) (1) · [Mechanics](Mechanics) (1) · [Chemistry](Chemistry) (2)

**Leads into:** [Metallurgy](Metallurgy) (1) · [Construction](Construction) (1) · [Seafaring](Seafaring) (1) · [Mechanics](Mechanics) (2) · [Rocketry](Rocketry) (1) · [Materials Science](Materials-Science) (1) · [Aeronautics](Aeronautics) (3)

<sub>The numbers count prerequisite links between this focus and the other. [How to read the tables](Mechanical-Grounding#notation-in-the-unlocks-column).</sub>

## Overview

| ID | Breakthrough | Tier | Era | Prerequisites |
|---|---|---|---|---|
| [TX01](#tx01--weaving) | Weaving | CORE | Primitive | [G01](Foraging#g01--plant-identification "Plant Identification · CORE · Primitive") or [AH02](Animal-Husbandry#ah02--herd-animal-domestication "Herd Animal Domestication · CORE · Primitive") |
| [TX02](#tx02--dyeing) | Dyeing | STANDARD | Ancient | [TX01](#tx01--weaving "Weaving · CORE · Primitive") + [G01](Foraging#g01--plant-identification "Plant Identification · CORE · Primitive") |
| [TX03](#tx03--silk-production) | Silk Production | UNIQUE | Ancient | [G05](Foraging#g05--insect-cultivation "Insect Cultivation · UNCOMMON · Primitive") (Insect Cultivation) + [TX01](#tx01--weaving "Weaving · CORE · Primitive") + Temperate/subtropical biome |
| [TX05](#tx05--cotton-gin) | Cotton Gin | STANDARD | Early Modern | [TX01](#tx01--weaving "Weaving · CORE · Primitive") + [MC03](Mechanics#mc03--gearing "Gearing · CORE · Classical") (Gearing) |
| [TX08](#tx08--carbon-fiber) | Carbon Fiber | CORE | Atomic | [CH07](Chemistry#ch07--organic-chemistry "Organic Chemistry · CORE · Modern") + [CH11](Chemistry#ch11--polymer-science "Polymer Science · CORE · Modern") (Polymer Science) |
| [TX10](#tx10--paper-making) | Paper Making | CORE | Ancient | [TX01](#tx01--weaving "Weaving · CORE · Primitive") + ([WM01](Water-Management#wm01--canal-building "Canal Building · CORE · Ancient") (Canal — water processing) or [F02](Fire#f02--kiln-construction "Kiln Construction · CORE · Primitive") (Kiln Construction — bark processing)) |
| [TX11](#tx11--tapa-cloth-tradition) | Tapa Cloth Tradition | UNIQUE | Primitive | [TX01](#tx01--weaving "Weaving · CORE · Primitive") + Tropical biome + Coastal biome |
| [TX12](#tx12--imperial-dye-mastery) | Imperial Dye Mastery | UNIQUE | Ancient | [TX02](#tx02--dyeing "Dyeing · STANDARD · Ancient") (Dyeing) + [TR01](Trade#tr01--barter-system "Barter System · STANDARD · Primitive") + Coastal biome |

## Prerequisite map

```mermaid
flowchart LR
  n_TX01["TX01 Weaving"]:::CORE
  n_TX02["TX02 Dyeing"]:::STANDARD
  n_TX12["TX12 Imperial Dye Mastery"]:::UNIQUE
  n_TX03["TX03 Silk Production"]:::UNIQUE
  n_TX05["TX05 Cotton Gin"]:::STANDARD
  n_TX10["TX10 Paper Making"]:::CORE
  n_TX11["TX11 Tapa Cloth Tradition"]:::UNIQUE
  n_TX08["TX08 Carbon Fiber"]:::CORE
  n_TX01 --> n_TX02
  n_TX01 --> n_TX03
  n_TX01 --> n_TX05
  n_TX01 --> n_TX10
  n_TX01 --> n_TX11
  n_TX02 --> n_TX12
  classDef CORE fill:#dbeafe,stroke:#1d4ed8,color:#0b1b3b
  classDef STANDARD fill:#f1f5f9,stroke:#64748b,color:#0f172a
  classDef UNCOMMON fill:#dcfce7,stroke:#15803d,color:#052e16
  classDef RARE fill:#fef3c7,stroke:#b45309,color:#3b2005
  classDef UNIQUE fill:#fae8ff,stroke:#a21caf,color:#3b0a3f
```

<sub>Prerequisites within this focus. Box colour is the tier (blue CORE, grey STANDARD, green UNCOMMON, amber RARE, purple UNIQUE); dotted arrows are alternatives (“or”); a line can pass behind another box, so follow it from its start. 7 of these 8 breakthroughs also need breakthroughs from other foci, which the overview above lists.</sub>

## Breakthroughs

### TX01 · Weaving

- **Tier:** CORE · **Era:** Primitive
- **Prerequisites:** [G01](Foraging#g01--plant-identification "Plant Identification · CORE · Primitive") or [AH02](Animal-Husbandry#ah02--herd-animal-domestication "Herd Animal Domestication · CORE · Primitive")
- **Unlocks:** **Weaver**ⁿ [10/0; +1 Gold]. Cloth, sails ([SF03](Seafaring#sf03--sail-invention "Sail Invention · CORE · Ancient")) and leather for the bellows ([ME-B](Metallurgy#me-b--bellows "Bellows · CORE · Ancient")). Wool spun and worn: ⟨[+1 Production] from [Sheep] tiles [in all cities]⟩; ⟨[+1 Happiness] in cities on [Tundra] tiles⟩ (Wool Processing, merged here in v3.101).
- **Leads to:** [ME-B Bellows](Metallurgy#me-b--bellows "Bellows · CORE · Ancient"), [CO09 Suspension Bridge](Construction#co09--suspension-bridge "Suspension Bridge · UNCOMMON · Medieval"), [SF03 Sail Invention](Seafaring#sf03--sail-invention "Sail Invention · CORE · Ancient"), [TX02 Dyeing](#tx02--dyeing "Dyeing · STANDARD · Ancient"), [TX03 Silk Production](#tx03--silk-production "Silk Production · UNIQUE · Ancient"), [TX05 Cotton Gin](#tx05--cotton-gin "Cotton Gin · STANDARD · Early Modern"), [TX10 Paper Making](#tx10--paper-making "Paper Making · CORE · Ancient"), [TX11 Tapa Cloth Tradition](#tx11--tapa-cloth-tradition "Tapa Cloth Tradition · UNIQUE · Primitive"), [MC04 Windmill](Mechanics#mc04--windmill "Windmill · CORE · Medieval"), [AE01 Hot Air Balloon](Aeronautics#ae01--hot-air-balloon "Hot Air Balloon · STANDARD · Early Modern"), [AE09 Ornithopter](Aeronautics#ae09--ornithopter "Ornithopter · RARE · Early Modern")

### TX02 · Dyeing

- **Tier:** STANDARD · **Era:** Ancient
- **Prerequisites:** [TX01](#tx01--weaving "Weaving · CORE · Primitive") + [G01](Foraging#g01--plant-identification "Plant Identification · CORE · Primitive")
- **Unlocks:** **Dye Works**ⁿ [45/1; +2 Gold; ⟨[+1 Gold] from [Dyes] tiles [in this city]⟩].
- **Leads to:** [TX12 Imperial Dye Mastery](#tx12--imperial-dye-mastery "Imperial Dye Mastery · UNIQUE · Ancient")

### TX03 · Silk Production

- **Tier:** UNIQUE · **Era:** Ancient
- **Prerequisites:** [G05](Foraging#g05--insect-cultivation "Insect Cultivation · UNCOMMON · Primitive") (Insect Cultivation) + [TX01](#tx01--weaving "Weaving · CORE · Primitive") + Temperate/subtropical biome
- **Unlocks:** **Silk Weavers**ⁿ [replaces Weaver; 95/1; +2 Gold, +1 Culture; ⟨Provides [1] [Silk]⟩ — the base luxury, made rather than found]. Civ uniques: ⟨[+2 Gold] from each Trade Route⟩ and ⟨[+1 Culture] from each Trade Route⟩ — the Silk Road carries more than silk.
- **Notes:** Chinese-inspired.

### TX05 · Cotton Gin

- **Tier:** STANDARD · **Era:** Early Modern
- **Prerequisites:** [TX01](#tx01--weaving "Weaving · CORE · Primitive") + [MC03](Mechanics#mc03--gearing "Gearing · CORE · Classical") (Gearing)
- **Unlocks:** **Textile Mill**ⁿ [220/2; requires a **Weaver** in this city; +2 Gold; Engineer ×1; ⟨[+1 Gold] from [Cotton] tiles [in this city]⟩].

### TX08 · Carbon Fiber

- **Tier:** CORE · **Era:** Atomic
- **Prerequisites:** [CH07](Chemistry#ch07--organic-chemistry "Organic Chemistry · CORE · Modern") + [CH11](Chemistry#ch11--polymer-science "Polymer Science · CORE · Modern") (Polymer Science)
- **Unlocks:** ⟨[+10]% Strength &lt;for [Air] units>⟩ — the cable that reaches orbit. ⟨All newly-trained [Land] units [in all cities] receive the [Flak Jacket] promotion⟩ (**Flak Jacket**ⁿ: ⟨[+15]% Strength &lt;when defending> &lt;vs [Ranged] units>⟩) — two engineered fibres of the same years (Kevlar/Armor Textiles, merged here in v3.104).
- **Leads to:** [RK12 Space Elevator](Rocketry#rk12--space-elevator "Space Elevator · UNCOMMON · Space"), [MS01 Composite Materials](Materials-Science#ms01--composite-materials "Composite Materials · CORE · Atomic"), [AE12 Grand Aerostat](Aeronautics#ae12--grand-aerostat "Grand Aerostat · STANDARD · Atomic")

### TX10 · Paper Making

- **Tier:** CORE · **Era:** Ancient
- **Prerequisites:** [TX01](#tx01--weaving "Weaving · CORE · Primitive") + ([WM01](Water-Management#wm01--canal-building "Canal Building · CORE · Ancient") (Canal — water processing) or [F02](Fire#f02--kiln-construction "Kiln Construction · CORE · Primitive") (Kiln Construction — bark processing))
- **Unlocks:** ⟨[+15]% Production when constructing [Library] buildings [in all cities]⟩ — cheap paper, cheap books. Prerequisite for the Printing Press ([MC06](Mechanics#mc06--printing-press "Printing Press · CORE · Medieval")).
- **Leads to:** [MC06 Printing Press](Mechanics#mc06--printing-press "Printing Press · CORE · Medieval")

### TX11 · Tapa Cloth Tradition

- **Tier:** UNIQUE · **Era:** Primitive
- **Prerequisites:** [TX01](#tx01--weaving "Weaving · CORE · Primitive") + Tropical biome + Coastal biome
- **Unlocks:** **Tapa Workshop**ⁿ [replaces Weaver; 30/1; +2 Culture; Great Artist points 2; ⟨[+1 Culture] from [Jungle] tiles [in this city]⟩]. Civ unique: ⟨[+1 Culture] from [Jungle] tiles [in all cities]⟩ — the bark is the canvas.
- **Notes:** Polynesian/Melanesian/Central African bark cloth.

### TX12 · Imperial Dye Mastery

- **Tier:** UNIQUE · **Era:** Ancient
- **Prerequisites:** [TX02](#tx02--dyeing "Dyeing · STANDARD · Ancient") (Dyeing) + [TR01](Trade#tr01--barter-system "Barter System · STANDARD · Primitive") + Coastal biome
- **Unlocks:** **Imperial Dye Works**ⁿ [replaces Dye Works; 110/1; +3 Gold, +2 Culture; ⟨Provides [1] [Dyes]⟩]. Civ unique: ⟨[+2 Gold, +1 Culture] from [Dyes] tiles [in all cities]⟩ — purple is power.
- **Notes:** Phoenician purple, Indian indigo, Mesoamerican cochineal.
