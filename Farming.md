<sub>[Focus Areas](Focus-Areas) · Design document §3</sub>

**Available from:** [G02](Foraging#g02--seed-saving "Seed Saving · CORE · Primitive") (Seed Saving)

*Also reachable in this focus (dual-path; home focus in parentheses): Catalysis ([CH12](Chemistry#ch12--catalysis "Catalysis · STANDARD · Modern"), from [Chemistry](Chemistry)); Biomass/Biogas ([ES13](Energy-Systems#es13--biomassbiogas "Biomass/Biogas · STANDARD · Modern"), from [Energy Systems](Energy-Systems)); Biomass Power Plant ([ES03-W](Energy-Systems#es03-w--biomass-power-plant "Biomass Power Plant · STANDARD · Modern"), from [Energy Systems](Energy-Systems)).*

**12 breakthroughs** — CORE 1 · STANDARD 4 · UNCOMMON 3 · UNIQUE 4 — Primitive – Space

**Builds on:** [Foraging](Foraging) (5) · [Animal Husbandry](Animal-Husbandry) (2) · [Mining](Mining) (1) · [Construction](Construction) (2) · [Chemistry](Chemistry) (1) · [Optics](Optics) (1) · [Electronics](Electronics) (1)

**Leads into:** [Animal Husbandry](Animal-Husbandry) (2) · [Water Management](Water-Management) (3) · [Chemistry](Chemistry) (1) · [Genetics](Genetics) (2) · [Energy Systems](Energy-Systems) (1)

<sub>The numbers count prerequisite links between this focus and the other. [How to read the tables](Mechanical-Grounding#notation-in-the-unlocks-column).</sub>

## Overview

| ID | Breakthrough | Tier | Era | Prerequisites |
|---|---|---|---|---|
| [FA01](#fa01--irrigation) | Irrigation | CORE | Primitive | [G02](Foraging#g02--seed-saving "Seed Saving · CORE · Primitive") + River or Water source |
| [FA02](#fa02--crop-rotation) | Crop Rotation | STANDARD | Ancient | [G02](Foraging#g02--seed-saving "Seed Saving · CORE · Primitive") |
| [FA03](#fa03--selective-breeding) | Selective Breeding | STANDARD | Ancient | [G02](Foraging#g02--seed-saving "Seed Saving · CORE · Primitive") + [AH02](Animal-Husbandry#ah02--herd-animal-domestication "Herd Animal Domestication · CORE · Primitive") + ([G07](Foraging#g07--botanical-classification "Botanical Classification · CORE · Classical") or ([FA01](#fa01--irrigation "Irrigation · CORE · Primitive") + [FA02](#fa02--crop-rotation "Crop Rotation · STANDARD · Ancient"))) — Seed Saving and Herd Animal Domestication; then Botanical Classification, or Irrigation with Crop Rotation |
| [FA06](#fa06--nitrogen-fixation-awareness) | Nitrogen Fixation Awareness | UNCOMMON | Ancient | [FA02](#fa02--crop-rotation "Crop Rotation · STANDARD · Ancient") (Crop Rotation) |
| [FA07](#fa07--chinampa-floating-gardens) | Chinampa (Floating Gardens) | UNIQUE | Ancient | [FA01](#fa01--irrigation "Irrigation · CORE · Primitive") + Lake/wetland terrain |
| [FA09](#fa09--greenhouse-cultivation) | Greenhouse Cultivation | UNCOMMON | Early Modern | [FA03](#fa03--selective-breeding "Selective Breeding · STANDARD · Ancient") + [OP01](Optics#op01--glassmaking "Glassmaking · CORE · Ancient") (Glassmaking) |
| [FA10](#fa10--hydroponics) | Hydroponics | STANDARD | Modern | [FA01](#fa01--irrigation "Irrigation · CORE · Primitive") + [CH06](Chemistry#ch06--periodic-table "Periodic Table · CORE · Modern") (Periodic Table) |
| [FA11](#fa11--vertical-farming) | Vertical Farming | UNCOMMON | Space | [FA10](#fa10--hydroponics "Hydroponics · STANDARD · Modern") + [CO11](Construction#co11--reinforced-concrete "Reinforced Concrete · STANDARD · Modern") (Reinforced Concrete) + [EN06](Electronics#en06--semiconductor-mastery "Semiconductor Mastery · STANDARD · Atomic") (Semiconductor Mastery — LED grow lights) |
| [FA13](#fa13--flood-harvest-tradition) | Flood Harvest Tradition | UNIQUE | Ancient | [FA01](#fa01--irrigation "Irrigation · CORE · Primitive") + Flood-prone river biome |
| [FA14](#fa14--pastoral-nomadism) | Pastoral Nomadism | UNIQUE | Primitive | [G02](Foraging#g02--seed-saving "Seed Saving · CORE · Primitive") + [AH02](Animal-Husbandry#ah02--herd-animal-domestication "Herd Animal Domestication · CORE · Primitive") + Grassland/steppe biome + low city count (≤2) |
| [FA15](#fa15--mountain-terrace-farming) | Mountain Terrace Farming | UNIQUE | Ancient | [FA01](#fa01--irrigation "Irrigation · CORE · Primitive") + [CO01](Construction#co01--mud-brick-construction "Mud Brick Construction · CORE · Primitive") + Mountain/highland biome |
| [FA16](#fa16--nitrate-fertiliser) | Nitrate Fertiliser | STANDARD | Early Modern | [MI08](Mining#mi08--saltpeter-mining "Saltpeter Mining · CORE · Medieval") (Saltpeter Mining) + [FA02](#fa02--crop-rotation "Crop Rotation · STANDARD · Ancient") (Crop Rotation) |

## Prerequisite map

```mermaid
flowchart LR
  n_FA01["FA01 Irrigation"]:::CORE
  n_FA03["FA03 Selective Breeding"]:::STANDARD
  n_FA09["FA09 Greenhouse Cultivation"]:::UNCOMMON
  n_FA07["FA07 Chinampa (Floating Gardens)"]:::UNIQUE
  n_FA10["FA10 Hydroponics"]:::STANDARD
  n_FA11["FA11 Vertical Farming"]:::UNCOMMON
  n_FA13["FA13 Flood Harvest Tradition"]:::UNIQUE
  n_FA15["FA15 Mountain Terrace Farming"]:::UNIQUE
  n_FA02["FA02 Crop Rotation"]:::STANDARD
  n_FA06["FA06 Nitrogen Fixation Awareness"]:::UNCOMMON
  n_FA16["FA16 Nitrate Fertiliser"]:::STANDARD
  n_FA14["FA14 Pastoral Nomadism"]:::UNIQUE
  n_FA01 -.-> n_FA03
  n_FA02 -.-> n_FA03
  n_FA02 --> n_FA06
  n_FA01 --> n_FA07
  n_FA03 --> n_FA09
  n_FA01 --> n_FA10
  n_FA10 --> n_FA11
  n_FA01 --> n_FA13
  n_FA01 --> n_FA15
  n_FA02 --> n_FA16
  classDef CORE fill:#dbeafe,stroke:#1d4ed8,color:#0b1b3b
  classDef STANDARD fill:#f1f5f9,stroke:#64748b,color:#0f172a
  classDef UNCOMMON fill:#dcfce7,stroke:#15803d,color:#052e16
  classDef RARE fill:#fef3c7,stroke:#b45309,color:#3b2005
  classDef UNIQUE fill:#fae8ff,stroke:#a21caf,color:#3b0a3f
```

<sub>Prerequisites within this focus. Box colour is the tier (blue CORE, grey STANDARD, green UNCOMMON, amber RARE, purple UNIQUE); dotted arrows are alternatives (“or”); a line can pass behind another box, so follow it from its start. 9 of these 12 breakthroughs also need breakthroughs from other foci, which the overview above lists.</sub>

## Breakthroughs

### FA01 · Irrigation

- **Tier:** CORE · **Era:** Primitive
- **Prerequisites:** [G02](Foraging#g02--seed-saving "Seed Saving · CORE · Primitive") + River or Water source
- **Unlocks:** *Unlocks* **[Water Management](Water-Management)** focus. ⟨[+1 Food] from [{Farm} {Fresh Water}] tiles [in all cities]⟩ — the canonical Civil-Service farm bonus, arriving with the first irrigation ditch. (Farms already build on Hills in Civ V.)
- **Leads to:** [FA03 Selective Breeding](#fa03--selective-breeding "Selective Breeding · STANDARD · Ancient"), [FA07 Chinampa (Floating Gardens)](#fa07--chinampa-floating-gardens "Chinampa (Floating Gardens) · UNIQUE · Ancient"), [FA10 Hydroponics](#fa10--hydroponics "Hydroponics · STANDARD · Modern"), [FA13 Flood Harvest Tradition](#fa13--flood-harvest-tradition "Flood Harvest Tradition · UNIQUE · Ancient"), [FA15 Mountain Terrace Farming](#fa15--mountain-terrace-farming "Mountain Terrace Farming · UNIQUE · Ancient"), [WM01 Canal Building](Water-Management#wm01--canal-building "Canal Building · CORE · Ancient"), [WM03 Qanat System](Water-Management#wm03--qanat-system "Qanat System · UNIQUE · Ancient"), [WM09 Rice Paddy Mastery](Water-Management#wm09--rice-paddy-mastery "Rice Paddy Mastery · UNIQUE · Ancient")

### FA02 · Crop Rotation

- **Tier:** STANDARD · **Era:** Ancient
- **Prerequisites:** [G02](Foraging#g02--seed-saving "Seed Saving · CORE · Primitive")
- **Unlocks:** ⟨[+1 Food] from [Wheat] tiles [in all cities]⟩ — the soil no longer tires.
- **Leads to:** [FA03 Selective Breeding](#fa03--selective-breeding "Selective Breeding · STANDARD · Ancient"), [FA06 Nitrogen Fixation Awareness](#fa06--nitrogen-fixation-awareness "Nitrogen Fixation Awareness · UNCOMMON · Ancient"), [FA16 Nitrate Fertiliser](#fa16--nitrate-fertiliser "Nitrate Fertiliser · STANDARD · Early Modern")

### FA03 · Selective Breeding

- **Tier:** STANDARD · **Era:** Ancient
- **Prerequisites:** [G02](Foraging#g02--seed-saving "Seed Saving · CORE · Primitive") + [AH02](Animal-Husbandry#ah02--herd-animal-domestication "Herd Animal Domestication · CORE · Primitive") + ([G07](Foraging#g07--botanical-classification "Botanical Classification · CORE · Classical") or ([FA01](#fa01--irrigation "Irrigation · CORE · Primitive") + [FA02](#fa02--crop-rotation "Crop Rotation · STANDARD · Ancient"))) — Seed Saving and Herd Animal Domestication; then Botanical Classification, or Irrigation with Crop Rotation
- **Unlocks:** ⟨[+1 Food] from [Plantation] tiles [in all cities]⟩ — improved varieties of every cultivated crop. ⟨[+1 Production] from [Pasture] tiles [in all cities]⟩ (wool, hide, horn); **War Dog**ⁿ [unit, Melee; cost 35; mv 3; str 7; ⟨Can move after attacking⟩] — the same idea applied to herds (Selective Breeding (Animals), merged here in v3.102). *Also discoverable through [Animal Husbandry](Animal-Husbandry).*
- **Leads to:** [FA09 Greenhouse Cultivation](#fa09--greenhouse-cultivation "Greenhouse Cultivation · UNCOMMON · Early Modern"), [AH08 Carrier Pigeon Networks](Animal-Husbandry#ah08--carrier-pigeon-networks "Carrier Pigeon Networks · STANDARD · Medieval"), [AH11 Veterinary Medicine](Animal-Husbandry#ah11--veterinary-medicine "Veterinary Medicine · STANDARD · Classical"), [CH09-W Bio-Organic Synthesis](Chemistry#ch09-w--bio-organic-synthesis "Bio-Organic Synthesis · STANDARD · Modern"), [GN02 DNA Structure](Genetics#gn02--dna-structure "DNA Structure · STANDARD · Atomic"), [GN03 Genetic Engineering](Genetics#gn03--genetic-engineering "Genetic Engineering · STANDARD · Atomic"), [ES03-W Biomass Power Plant](Energy-Systems#es03-w--biomass-power-plant "Biomass Power Plant · STANDARD · Modern")

### FA06 · Nitrogen Fixation Awareness

- **Tier:** UNCOMMON · **Era:** Ancient
- **Prerequisites:** [FA02](#fa02--crop-rotation "Crop Rotation · STANDARD · Ancient") (Crop Rotation)
- **Unlocks:** ⟨[+1 Food] from [Farm] tiles without [Fresh Water] [in all cities]⟩ — legumes rescue the dry farms that irrigation could not reach.

### FA07 · Chinampa (Floating Gardens)

- **Tier:** UNIQUE · **Era:** Ancient
- **Prerequisites:** [FA01](#fa01--irrigation "Irrigation · CORE · Primitive") + Lake/wetland terrain
- **Unlocks:** **Chinampa Garden**ⁿ [replaces Water Mill; 75/2; +2 Food, +1 Production; ⟨[+1 Food] from [Lakes] tiles [in this city]⟩]. Civ unique: ⟨[+1 Food] from [Lakes] tiles [in all cities]⟩ — every lake is a field. (The Aztec Floating Gardens remain Aztec.)
- **Notes:** Aztec-inspired.

### FA09 · Greenhouse Cultivation

- **Tier:** UNCOMMON · **Era:** Early Modern
- **Prerequisites:** [FA03](#fa03--selective-breeding "Selective Breeding · STANDARD · Ancient") + [OP01](Optics#op01--glassmaking "Glassmaking · CORE · Ancient") (Glassmaking)
- **Unlocks:** **Greenhouse**ⁿ [70/1; ⟨[+1 Food] from [Tundra] tiles [in this city]⟩; ⟨[+1 Food] from [Snow] tiles [in this city]⟩; ⟨[+1 Food] from [Desert] tiles [in this city]⟩]. Any crop in any climate — under glass.

### FA10 · Hydroponics

- **Tier:** STANDARD · **Era:** Modern
- **Prerequisites:** [FA01](#fa01--irrigation "Irrigation · CORE · Primitive") + [CH06](Chemistry#ch06--periodic-table "Periodic Table · CORE · Modern") (Periodic Table)
- **Unlocks:** **Hydroponics Lab**ⁿ [375/2; +2 Food; ⟨[-10]% Food consumption by [Population] [in this city]⟩]. Food without soil.
- **Leads to:** [FA11 Vertical Farming](#fa11--vertical-farming "Vertical Farming · UNCOMMON · Space")

### FA11 · Vertical Farming

- **Tier:** UNCOMMON · **Era:** Space
- **Prerequisites:** [FA10](#fa10--hydroponics "Hydroponics · STANDARD · Modern") + [CO11](Construction#co11--reinforced-concrete "Reinforced Concrete · STANDARD · Modern") (Reinforced Concrete) + [EN06](Electronics#en06--semiconductor-mastery "Semiconductor Mastery · STANDARD · Atomic") (Semiconductor Mastery — LED grow lights)
- **Unlocks:** ⟨[+1 Gold] from all [Hydroponics Lab] buildings⟩ — produce grown and sold inside the city.

### FA13 · Flood Harvest Tradition

- **Tier:** UNIQUE · **Era:** Ancient
- **Prerequisites:** [FA01](#fa01--irrigation "Irrigation · CORE · Primitive") + Flood-prone river biome
- **Unlocks:** **Nilometer**ⁿ [65/1; +2 Food, +1 Culture; ⟨[+1 Food] from [Flood plains] tiles [in this city]⟩; ⟨Must be on [River]⟩]. Civ unique: ⟨[+1 Food, +1 Production] from [Flood plains] tiles [in all cities]⟩ — the inundation is a gift, and you have learned to read it.
- **Notes:** Egyptian/Mesopotamian hydraulic civilisation.

### FA14 · Pastoral Nomadism

- **Tier:** UNIQUE · **Era:** Primitive
- **Prerequisites:** [G02](Foraging#g02--seed-saving "Seed Saving · CORE · Primitive") + [AH02](Animal-Husbandry#ah02--herd-animal-domestication "Herd Animal Domestication · CORE · Primitive") + Grassland/steppe biome + low city count (≤2)
- **Unlocks:** **Yurt Camp**ⁿ [40/1; +1 Food, +1 Production, +1 Culture]. Civ uniques: ⟨[+1 Food] from [Grassland] tiles without [Improvement] [in all cities]⟩ (the herds feed on open range — improving the grass ends it) and ⟨[+1] Movement &lt;for [Settler] units>⟩. Few cities, wide range.
- **Notes:** Mongolian/Kazakh/Maasai pastoral traditions.

### FA15 · Mountain Terrace Farming

- **Tier:** UNIQUE · **Era:** Ancient
- **Prerequisites:** [FA01](#fa01--irrigation "Irrigation · CORE · Primitive") + [CO01](Construction#co01--mud-brick-construction "Mud Brick Construction · CORE · Primitive") + Mountain/highland biome
- **Unlocks:** **Terrace Granary**ⁿ [replaces Granary; 60/1; +2 Food; ⟨[+1 Production] from [Hill] tiles [in this city]⟩]. Civ unique: ⟨[+1 Food] from [Hill] tiles [in all cities]⟩ — the slopes are carved into fields. (The Inca Terrace farm remains Inca.)
- **Notes:** Incan andenes, Philippine Banaue, Balinese subak.

### FA16 · Nitrate Fertiliser

- **Tier:** STANDARD · **Era:** Early Modern
- **Prerequisites:** [MI08](Mining#mi08--saltpeter-mining "Saltpeter Mining · CORE · Medieval") (Saltpeter Mining) + [FA02](#fa02--crop-rotation "Crop Rotation · STANDARD · Ancient") (Crop Rotation)
- **Unlocks:** ⟨[+1 Food] from [Farm] tiles [in all cities] &lt;when number of [Saltpeter] is more than [0]> &lt;before discovering [Catalysis]>⟩ — mined nitrates and guano on every field, for as long as you hold Saltpeter: the Haber process's bonus, bought with a resource the musket also wants. **Competing Solution** ([§1.2](Competing-Solutions)): the alternative to Catalysis ([CH12](Chemistry#ch12--catalysis "Catalysis · STANDARD · Modern")), detour margin ×1.5 while Catalysis exists in this world; if Catalysis is discovered first this is never developed, and if it arrives later this is *superseded*. The bonus simply passes to the Haber process, which needs no Saltpeter.
- **Notes:** Before 1913 the world's fields were fed from Chilean nitrate and Peruvian guano.
