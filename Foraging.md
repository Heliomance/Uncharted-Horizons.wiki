<sub>[Focus Areas](Focus-Areas) · Design document §3</sub>

**Available from:** Game Start

**13 breakthroughs** — CORE 4 · STANDARD 1 · UNCOMMON 3 · RARE 1 · UNIQUE 4 — Primitive – Classical

**Builds on:** [Fire](Fire) (1) · [Social Organization](Social-Organization) (1)

**Leads into:** [Fire](Fire) (1) · [Observation](Observation) (1) · [Farming](Farming) (5) · [Construction](Construction) (1) · [Seafaring](Seafaring) (1) · [Medicine](Medicine) (4) · [Trade](Trade) (1) · [Textiles & Materials](Textiles-and-Materials) (3)

<sub>The numbers count prerequisite links between this focus and the other. [How to read the tables](Mechanical-Grounding#notation-in-the-unlocks-column).</sub>

## Overview

| ID | Breakthrough | Tier | Era | Prerequisites |
|---|---|---|---|---|
| [G01](#g01--plant-identification) | Plant Identification | CORE | Primitive | None |
| [G02](#g02--seed-saving) | Seed Saving | CORE | Primitive | [G01](#g01--plant-identification "Plant Identification · CORE · Primitive") |
| [G03](#g03--herbal-medicine) | Herbal Medicine | CORE | Primitive | [G01](#g01--plant-identification "Plant Identification · CORE · Primitive") |
| [G04](#g04--fermentation) | Fermentation | STANDARD | Primitive | [G01](#g01--plant-identification "Plant Identification · CORE · Primitive") + [F01](Fire#f01--controlled-fire "Controlled Fire · CORE · Primitive") |
| [G05](#g05--insect-cultivation) | Insect Cultivation | UNCOMMON | Primitive | [G01](#g01--plant-identification "Plant Identification · CORE · Primitive") |
| [G06](#g06--mycological-knowledge) | Mycological Knowledge | UNCOMMON | Ancient | [G01](#g01--plant-identification "Plant Identification · CORE · Primitive") |
| [G07](#g07--botanical-classification) | Botanical Classification | CORE | Classical | [G01](#g01--plant-identification "Plant Identification · CORE · Primitive") + [SO04](Social-Organization#so04--writing "Writing · CORE · Ancient") (Writing) |
| [G08](#g08--three-sisters-agriculture) | Three Sisters Agriculture | UNIQUE | Primitive | [G02](#g02--seed-saving "Seed Saving · CORE · Primitive") + Temperate or Tropical biome + River or Wetland terrain |
| [G09](#g09--permaculture-principles) | Permaculture Principles | RARE | Primitive | [G01](#g01--plant-identification "Plant Identification · CORE · Primitive") + [G02](#g02--seed-saving "Seed Saving · CORE · Primitive") + Forest biome |
| [G10](#g10--psychoactive-plant-knowledge) | Psychoactive Plant Knowledge | UNCOMMON | Primitive | [G01](#g01--plant-identification "Plant Identification · CORE · Primitive") |
| [G11](#g11--jungle-canopy-living) | Jungle Canopy Living | UNIQUE | Primitive | [G01](#g01--plant-identification "Plant Identification · CORE · Primitive") + Dense jungle/tropical biome |
| [G12](#g12--dreamtime-pathways) | Dreamtime Pathways | UNIQUE | Primitive | [G01](#g01--plant-identification "Plant Identification · CORE · Primitive") + Desert/arid biome + Isolated start |
| [G13](#g13--sacred-grove-tradition) | Sacred Grove Tradition | UNIQUE | Primitive | [G01](#g01--plant-identification "Plant Identification · CORE · Primitive") + Dense forest (temperate) biome |

## Prerequisite map

```mermaid
flowchart LR
  n_G01["G01 Plant Identification"]:::CORE
  n_G02["G02 Seed Saving"]:::CORE
  n_G08["G08 Three Sisters Agriculture"]:::UNIQUE
  n_G09["G09 Permaculture Principles"]:::RARE
  n_G03["G03 Herbal Medicine"]:::CORE
  n_G04["G04 Fermentation"]:::STANDARD
  n_G05["G05 Insect Cultivation"]:::UNCOMMON
  n_G06["G06 Mycological Knowledge"]:::UNCOMMON
  n_G07["G07 Botanical Classification"]:::CORE
  n_G10["G10 Psychoactive Plant Knowledge"]:::UNCOMMON
  n_G11["G11 Jungle Canopy Living"]:::UNIQUE
  n_G12["G12 Dreamtime Pathways"]:::UNIQUE
  n_G13["G13 Sacred Grove Tradition"]:::UNIQUE
  n_G01 --> n_G02
  n_G01 --> n_G03
  n_G01 --> n_G04
  n_G01 --> n_G05
  n_G01 --> n_G06
  n_G01 --> n_G07
  n_G02 --> n_G08
  n_G01 --> n_G09
  n_G02 --> n_G09
  n_G01 --> n_G10
  n_G01 --> n_G11
  n_G01 --> n_G12
  n_G01 --> n_G13
  classDef CORE fill:#dbeafe,stroke:#1d4ed8,color:#0b1b3b
  classDef STANDARD fill:#f1f5f9,stroke:#64748b,color:#0f172a
  classDef UNCOMMON fill:#dcfce7,stroke:#15803d,color:#052e16
  classDef RARE fill:#fef3c7,stroke:#b45309,color:#3b2005
  classDef UNIQUE fill:#fae8ff,stroke:#a21caf,color:#3b0a3f
```

<sub>Prerequisites within this focus. Box colour is the tier (blue CORE, grey STANDARD, green UNCOMMON, amber RARE, purple UNIQUE); dotted arrows are alternatives (“or”); a line can pass behind another box, so follow it from its start. 2 of these 13 breakthroughs also need breakthroughs from other foci, which the overview above lists.</sub>

## Breakthroughs

### G01 · Plant Identification

- **Tier:** CORE · **Era:** Primitive
- **Prerequisites:** None
- **Unlocks:** **Forager's Hut**ⁿ [10/0; +1 Food]. Edible plants and simple remedies; the first building of every camp.
- **Notes:** Foundation.
- **Leads to:** [G02 Seed Saving](#g02--seed-saving "Seed Saving · CORE · Primitive"), [G03 Herbal Medicine](#g03--herbal-medicine "Herbal Medicine · CORE · Primitive"), [G04 Fermentation](#g04--fermentation "Fermentation · STANDARD · Primitive"), [G05 Insect Cultivation](#g05--insect-cultivation "Insect Cultivation · UNCOMMON · Primitive"), [G06 Mycological Knowledge](#g06--mycological-knowledge "Mycological Knowledge · UNCOMMON · Ancient"), [G07 Botanical Classification](#g07--botanical-classification "Botanical Classification · CORE · Classical"), [G09 Permaculture Principles](#g09--permaculture-principles "Permaculture Principles · RARE · Primitive"), [G10 Psychoactive Plant Knowledge](#g10--psychoactive-plant-knowledge "Psychoactive Plant Knowledge · UNCOMMON · Primitive"), [G11 Jungle Canopy Living](#g11--jungle-canopy-living "Jungle Canopy Living · UNIQUE · Primitive"), [G12 Dreamtime Pathways](#g12--dreamtime-pathways "Dreamtime Pathways · UNIQUE · Primitive"), [G13 Sacred Grove Tradition](#g13--sacred-grove-tradition "Sacred Grove Tradition · UNIQUE · Primitive"), [TR12 Potlatch Economy](Trade#tr12--potlatch-economy "Potlatch Economy · UNIQUE · Ancient"), [TX01 Weaving](Textiles-and-Materials#tx01--weaving "Weaving · CORE · Primitive"), [TX02 Dyeing](Textiles-and-Materials#tx02--dyeing "Dyeing · STANDARD · Ancient")

### G02 · Seed Saving

- **Tier:** CORE · **Era:** Primitive
- **Prerequisites:** [G01](#g01--plant-identification "Plant Identification · CORE · Primitive")
- **Unlocks:** **Farm** (improvement); *unlocks* **[Farming](Farming)** focus.
- **Notes:** The moment someone realizes you can plant seeds deliberately.
- **Leads to:** [F09 Controlled Burn Agriculture](Fire#f09--controlled-burn-agriculture "Controlled Burn Agriculture · UNCOMMON · Primitive"), [G08 Three Sisters Agriculture](#g08--three-sisters-agriculture "Three Sisters Agriculture · UNIQUE · Primitive"), [G09 Permaculture Principles](#g09--permaculture-principles "Permaculture Principles · RARE · Primitive"), [FA01 Irrigation](Farming#fa01--irrigation "Irrigation · CORE · Primitive"), [FA02 Crop Rotation](Farming#fa02--crop-rotation "Crop Rotation · STANDARD · Ancient"), [FA03 Selective Breeding](Farming#fa03--selective-breeding "Selective Breeding · STANDARD · Ancient"), [FA14 Pastoral Nomadism](Farming#fa14--pastoral-nomadism "Pastoral Nomadism · UNIQUE · Primitive"), [CO01 Mud Brick Construction](Construction#co01--mud-brick-construction "Mud Brick Construction · CORE · Primitive"), [SF17 Reed Boat Mastery](Seafaring#sf17--reed-boat-mastery "Reed Boat Mastery · UNIQUE · Primitive")

### G03 · Herbal Medicine

- **Tier:** CORE · **Era:** Primitive
- **Prerequisites:** [G01](#g01--plant-identification "Plant Identification · CORE · Primitive")
- **Unlocks:** **Herbalist**ⁿ [10/0; ⟨[Military] Units adjacent to this city heal [+5] HP per turn when healing⟩].
- **Leads to:** [O07 Comparative Anatomy](Observation#o07--comparative-anatomy "Comparative Anatomy · CORE · Classical"), [MD01 Surgical Techniques](Medicine#md01--surgical-techniques "Surgical Techniques · STANDARD · Ancient"), [MD10 Traditional Medicine Integration](Medicine#md10--traditional-medicine-integration "Traditional Medicine Integration · UNIQUE · Classical"), [MD14 Hot Spring Healing Tradition](Medicine#md14--hot-spring-healing-tradition "Hot Spring Healing Tradition · UNIQUE · Ancient"), [MD17 Humoral Medicine](Medicine#md17--humoral-medicine "Humoral Medicine · STANDARD · Modern")

### G04 · Fermentation

- **Tier:** STANDARD · **Era:** Primitive
- **Prerequisites:** [G01](#g01--plant-identification "Plant Identification · CORE · Primitive") + [F01](Fire#f01--controlled-fire "Controlled Fire · CORE · Primitive")
- **Unlocks:** ⟨[+1 Gold] from [Wine] tiles [in all cities]⟩ — fermentation makes the grape a trade good. Beer may have driven civilisation.
- **Notes:** Beer may have driven civilization.

### G05 · Insect Cultivation

- **Tier:** UNCOMMON · **Era:** Primitive
- **Prerequisites:** [G01](#g01--plant-identification "Plant Identification · CORE · Primitive")
- **Unlocks:** ⟨[+1 Gold] from [Silk] tiles [in all cities]⟩ — sericulture. Protein on any terrain. Prerequisite for Silk Production ([TX03](Textiles-and-Materials#tx03--silk-production "Silk Production · UNIQUE · Ancient")).
- **Leads to:** [TX03 Silk Production](Textiles-and-Materials#tx03--silk-production "Silk Production · UNIQUE · Ancient")

### G06 · Mycological Knowledge

- **Tier:** UNCOMMON · **Era:** Ancient
- **Prerequisites:** [G01](#g01--plant-identification "Plant Identification · CORE · Primitive")
- **Unlocks:** **Mushroom Cellar**ⁿ [30/0; ⟨[+1 Food] from [Forest] tiles [in this city]⟩; ⟨[+1 Food] from [Jungle] tiles [in this city]⟩ — mushrooms from woods left standing]. A path less travelled: nothing needs it, but a civilisation that knows its moulds and ferments early is quicker down a whole biological lane — it makes Antibiotics ([MD06](Medicine#md06--antibiotics "Antibiotics · STANDARD · Atomic")), Bio-Organic Synthesis ([CH09-W](Chemistry#ch09-w--bio-organic-synthesis "Bio-Organic Synthesis · STANDARD · Modern")) and Biomass/Biogas ([ES13](Energy-Systems#es13--biomassbiogas "Biomass/Biogas · STANDARD · Modern")) cost ×0.5 (a multiplier, [§1.2](Breakthrough-Tiers#cost-multipliers-world-truth-conditional-thresholds)). *Provisional:* how accelerators are stated — a cost factor or a head start — awaits the discovery-model decision, and these three will be restated with the rest.

### G07 · Botanical Classification

- **Tier:** CORE · **Era:** Classical
- **Prerequisites:** [G01](#g01--plant-identification "Plant Identification · CORE · Primitive") + [SO04](Social-Organization#so04--writing "Writing · CORE · Ancient") (Writing)
- **Unlocks:** **Garden**; **Plantation** (improvement); +10% Insight to [Farming](Farming) and [Medicine](Medicine).
- **Leads to:** [FA03 Selective Breeding](Farming#fa03--selective-breeding "Selective Breeding · STANDARD · Ancient")

### G08 · Three Sisters Agriculture

- **Tier:** UNIQUE · **Era:** Primitive
- **Prerequisites:** [G02](#g02--seed-saving "Seed Saving · CORE · Primitive") + Temperate or Tropical biome + River or Wetland terrain
- **Unlocks:** **Three Sisters Plot**ⁿ [replaces Granary; 60/1; +2 Food; ⟨[+1 Food] from [Wheat] tiles [in this city]⟩; ⟨[+1 Food] from [Bananas] tiles [in this city]⟩]. Civ unique: ⟨[+1 Food] from [{River} {Grassland}] tiles [in all cities]⟩ — companion planting on fertile river land.
- **Notes:** Haudenosaunee-inspired. Complementary crop sets arise naturally in warm, fertile regions.

### G09 · Permaculture Principles

- **Tier:** RARE · **Era:** Primitive
- **Prerequisites:** [G01](#g01--plant-identification "Plant Identification · CORE · Primitive") + [G02](#g02--seed-saving "Seed Saving · CORE · Primitive") + Forest biome
- **Unlocks:** **Food Forest**ⁿ [improvement on Forest or Jungle; 10 turns; +2 Food; ⟨Does not need removal of [Forest]⟩; ⟨Does not need removal of [Jungle]⟩]. Food forever, without felling.
- **Notes:** Speculative early permaculture.

### G10 · Psychoactive Plant Knowledge

- **Tier:** UNCOMMON · **Era:** Primitive
- **Prerequisites:** [G01](#g01--plant-identification "Plant Identification · CORE · Primitive")
- **Unlocks:** ⟨[+1 Faith] from [Incense] tiles [in all cities]⟩ — resins burned for visions. Ceremony as inquiry.

### G11 · Jungle Canopy Living

- **Tier:** UNIQUE · **Era:** Primitive
- **Prerequisites:** [G01](#g01--plant-identification "Plant Identification · CORE · Primitive") + Dense jungle/tropical biome
- **Unlocks:** **Canopy Market**ⁿ [replaces Market; 100/0; +2 Gold; Gold +25%; Merchant ×1; ⟨[+1 Gold] from [Jungle] tiles [in this city]⟩]. Civ unique: ⟨[+1 Food] from [Jungle] tiles [in all cities]⟩ — every jungle tile feeds you, so felling one costs you.
- **Notes:** Amazonian/Southeast Asian arboreal traditions.

### G12 · Dreamtime Pathways

- **Tier:** UNIQUE · **Era:** Primitive
- **Prerequisites:** [G01](#g01--plant-identification "Plant Identification · CORE · Primitive") + Desert/arid biome + Isolated start
- **Unlocks:** **Songline Waystation**ⁿ [20/0; ⟨[+1 Gold] from each Trade Route⟩; ⟨[+1 Culture] from [Desert] tiles [in this city]⟩]. Civ uniques: all Land units gain the **Songline**ⁿ promotion (⟨Double movement in [Desert]⟩; ⟨[+1] Sight⟩), and ⟨[+1 Culture] from [Desert] tiles [in all cities]⟩. The featureless land is a map you carry in your head.
- **Notes:** Aboriginal Australian-inspired.

### G13 · Sacred Grove Tradition

- **Tier:** UNIQUE · **Era:** Primitive
- **Prerequisites:** [G01](#g01--plant-identification "Plant Identification · CORE · Primitive") + Dense forest (temperate) biome
- **Unlocks:** **Sacred Grove**ⁿ [improvement on Forest; 6 turns; +1 Faith, +1 Culture; ⟨Does not need removal of [Forest]⟩; ⟨Irremovable⟩ — the grove cannot be chopped]. Civ unique: ⟨[+1 Faith] from [Forest] tiles without [Improvement] [in all cities]⟩ — the uncut forest is itself a temple.
- **Notes:** Celtic/Germanic/Japanese sacred forest traditions.
