<sub>[Focus Areas](Focus-Areas) · Design document §3</sub>

**Available from:** [O03](Observation#o03--animal-behavior-study "Animal Behavior Study · CORE · Primitive") (Animal Behavior Study)

*Also reachable in this focus (dual-path; home focus in parentheses): Vaccination ([MD04](Medicine#md04--vaccination "Vaccination · STANDARD · Early Modern"), from [Medicine](Medicine)); Selective Breeding ([FA03](Farming#fa03--selective-breeding "Selective Breeding · STANDARD · Ancient"), from [Farming](Farming)).*

**12 breakthroughs** — CORE 2 · STANDARD 3 · UNCOMMON 3 · UNIQUE 4 — Primitive – Medieval

**Builds on:** [Observation](Observation) (11) · [Farming](Farming) (2) · [Warfare](Warfare) (1) · [Medicine](Medicine) (1)

**Leads into:** [Farming](Farming) (2) · [Warfare](Warfare) (4) · [Medicine](Medicine) (1) · [Trade](Trade) (2) · [Textiles & Materials](Textiles-and-Materials) (1)

<sub>The numbers count prerequisite links between this focus and the other. [How to read the tables](Mechanical-Grounding#notation-in-the-unlocks-column).</sub>

## Overview

| ID | Breakthrough | Tier | Era | Prerequisites |
|---|---|---|---|---|
| [AH01](#ah01--dog-domestication) | Dog Domestication | STANDARD | Primitive | [O03](Observation#o03--animal-behavior-study "Animal Behavior Study · CORE · Primitive") |
| [AH02](#ah02--herd-animal-domestication) | Herd Animal Domestication | CORE | Primitive | [O03](Observation#o03--animal-behavior-study "Animal Behavior Study · CORE · Primitive") |
| [AH03](#ah03--horse-domestication) | Horse Domestication | CORE | Ancient | [O03](Observation#o03--animal-behavior-study "Animal Behavior Study · CORE · Primitive") + Grassland/steppe access |
| [AH05](#ah05--camel-domestication) | Camel Domestication | UNCOMMON | Ancient | [O03](Observation#o03--animal-behavior-study "Animal Behavior Study · CORE · Primitive") + Desert biome |
| [AH06](#ah06--elephant-domestication) | Elephant Domestication | UNCOMMON | Ancient | [O03](Observation#o03--animal-behavior-study "Animal Behavior Study · CORE · Primitive") + Tropical biome |
| [AH07](#ah07--falconry) | Falconry | UNCOMMON | Classical | [O03](Observation#o03--animal-behavior-study "Animal Behavior Study · CORE · Primitive") + [O09](Observation#o09--migratory-pattern-mapping "Migratory Pattern Mapping · UNCOMMON · Primitive") (Migratory Patterns) |
| [AH08](#ah08--carrier-pigeon-networks) | Carrier Pigeon Networks | STANDARD | Medieval | [FA03](Farming#fa03--selective-breeding "Selective Breeding · STANDARD · Ancient") (Selective Breeding) + [O09](Observation#o09--migratory-pattern-mapping "Migratory Pattern Mapping · UNCOMMON · Primitive") (Migratory Patterns) |
| [AH10](#ah10--llamaalpaca-domestication) | Llama/Alpaca Domestication | UNIQUE | Primitive | [O03](Observation#o03--animal-behavior-study "Animal Behavior Study · CORE · Primitive") + Mountain biome |
| [AH11](#ah11--veterinary-medicine) | Veterinary Medicine | STANDARD | Classical | [FA03](Farming#fa03--selective-breeding "Selective Breeding · STANDARD · Ancient") (Selective Breeding) + [MD01](Medicine#md01--surgical-techniques "Surgical Techniques · STANDARD · Ancient") (Surgical Techniques) |
| [AH12](#ah12--reindeer-herding) | Reindeer Herding | UNIQUE | Primitive | [O03](Observation#o03--animal-behavior-study "Animal Behavior Study · CORE · Primitive") + Tundra biome |
| [AH13](#ah13--steppe-rider-tradition) | Steppe Rider Tradition | UNIQUE | Ancient | [AH03](#ah03--horse-domestication "Horse Domestication · CORE · Ancient") (Horse) + [O03](Observation#o03--animal-behavior-study "Animal Behavior Study · CORE · Primitive") + Grassland/steppe biome |
| [AH14](#ah14--war-elephant-tradition) | War Elephant Tradition | UNIQUE | Classical | [AH06](#ah06--elephant-domestication "Elephant Domestication · UNCOMMON · Ancient") (Elephant Domestication) + [WA01](Warfare#wa01--formation-fighting "Formation Fighting · CORE · Ancient") + Tropical biome |

## Prerequisite map

```mermaid
flowchart LR
  n_AH01["AH01 Dog Domestication"]:::STANDARD
  n_AH02["AH02 Herd Animal Domestication"]:::CORE
  n_AH03["AH03 Horse Domestication"]:::CORE
  n_AH13["AH13 Steppe Rider Tradition"]:::UNIQUE
  n_AH05["AH05 Camel Domestication"]:::UNCOMMON
  n_AH06["AH06 Elephant Domestication"]:::UNCOMMON
  n_AH14["AH14 War Elephant Tradition"]:::UNIQUE
  n_AH07["AH07 Falconry"]:::UNCOMMON
  n_AH08["AH08 Carrier Pigeon Networks"]:::STANDARD
  n_AH10["AH10 Llama/Alpaca Domestication"]:::UNIQUE
  n_AH11["AH11 Veterinary Medicine"]:::STANDARD
  n_AH12["AH12 Reindeer Herding"]:::UNIQUE
  n_AH03 --> n_AH13
  n_AH06 --> n_AH14
  classDef CORE fill:#dbeafe,stroke:#1d4ed8,color:#0b1b3b
  classDef STANDARD fill:#f1f5f9,stroke:#64748b,color:#0f172a
  classDef UNCOMMON fill:#dcfce7,stroke:#15803d,color:#052e16
  classDef RARE fill:#fef3c7,stroke:#b45309,color:#3b2005
  classDef UNIQUE fill:#fae8ff,stroke:#a21caf,color:#3b0a3f
```

<sub>Prerequisites within this focus. Box colour is the tier (blue CORE, grey STANDARD, green UNCOMMON, amber RARE, purple UNIQUE); dotted arrows are alternatives (“or”); a line can pass behind another box, so follow it from its start. 12 of these 12 breakthroughs also need breakthroughs from other foci, which the overview above lists.</sub>

## Breakthroughs

### AH01 · Dog Domestication

- **Tier:** STANDARD · **Era:** Primitive
- **Prerequisites:** [O03](Observation#o03--animal-behavior-study "Animal Behavior Study · CORE · Primitive")
- **Unlocks:** ⟨[+1] Sight &lt;for [Scout] units>⟩; ⟨[+1 Food] from [Deer] tiles [in all cities]⟩. The first companion, and the first hunting partner.
- **Notes:** First domestication.

### AH02 · Herd Animal Domestication

- **Tier:** CORE · **Era:** Primitive
- **Prerequisites:** [O03](Observation#o03--animal-behavior-study "Animal Behavior Study · CORE · Primitive")
- **Unlocks:** **Pasture** (improvement). Prerequisite for Weaving ([TX01](Textiles-and-Materials#tx01--weaving "Weaving · CORE · Primitive")) — wool and leather.
- **Leads to:** [FA03 Selective Breeding](Farming#fa03--selective-breeding "Selective Breeding · STANDARD · Ancient"), [FA14 Pastoral Nomadism](Farming#fa14--pastoral-nomadism "Pastoral Nomadism · UNIQUE · Primitive"), [WA04 Composite Bow](Warfare#wa04--composite-bow "Composite Bow · STANDARD · Ancient"), [MD04 Vaccination](Medicine#md04--vaccination "Vaccination · STANDARD · Early Modern"), [TR03 Caravansary](Trade#tr03--caravansary "Caravansary · STANDARD · Ancient"), [TX01 Weaving](Textiles-and-Materials#tx01--weaving "Weaving · CORE · Primitive")

### AH03 · Horse Domestication

- **Tier:** CORE · **Era:** Ancient
- **Prerequisites:** [O03](Observation#o03--animal-behavior-study "Animal Behavior Study · CORE · Primitive") + Grassland/steppe access
- **Unlocks:** *Reveals* **Horses** (their `revealedBy`); **Stable**; **Circus Maximus** (national wonder); ⟨[+1 Production] from [Horses] tiles [in all cities]⟩.
- **Notes:** Transformative military tech.
- **Leads to:** [AH13 Steppe Rider Tradition](#ah13--steppe-rider-tradition "Steppe Rider Tradition · UNIQUE · Ancient"), [WA07 Cavalry Tactics](Warfare#wa07--cavalry-tactics "Cavalry Tactics · STANDARD · Ancient"), [WA08 Chariot Warfare](Warfare#wa08--chariot-warfare "Chariot Warfare · STANDARD · Ancient"), [WA14 Mongol Combined Arms](Warfare#wa14--mongol-combined-arms "Mongol Combined Arms · UNIQUE · Medieval")

### AH05 · Camel Domestication

- **Tier:** UNCOMMON · **Era:** Ancient
- **Prerequisites:** [O03](Observation#o03--animal-behavior-study "Animal Behavior Study · CORE · Primitive") + Desert biome
- **Unlocks:** Civilian units gain the **Camel Train**ⁿ promotion (⟨Double movement in [Desert]⟩); ⟨No Maintenance costs for improvements in [Desert] tiles⟩. The desert becomes a road.
- **Leads to:** [TR03 Caravansary](Trade#tr03--caravansary "Caravansary · STANDARD · Ancient")

### AH06 · Elephant Domestication

- **Tier:** UNCOMMON · **Era:** Ancient
- **Prerequisites:** [O03](Observation#o03--animal-behavior-study "Animal Behavior Study · CORE · Primitive") + Tropical biome
- **Unlocks:** **Elephant Cavalry**ⁿ [unit, Mounted; cost 70; mv 3; str 12; ⟨[+25]% Strength &lt;vs [Mounted] units>⟩; ⟨No defensive terrain bonus⟩; requires **Ivory**]; ⟨[+1 Production] from [Ivory] tiles [in all cities]⟩ (elephants haul stone). (India's War Elephant remains Indian.)
- **Leads to:** [AH14 War Elephant Tradition](#ah14--war-elephant-tradition "War Elephant Tradition · UNIQUE · Classical")

### AH07 · Falconry

- **Tier:** UNCOMMON · **Era:** Classical
- **Prerequisites:** [O03](Observation#o03--animal-behavior-study "Animal Behavior Study · CORE · Primitive") + [O09](Observation#o09--migratory-pattern-mapping "Migratory Pattern Mapping · UNCOMMON · Primitive") (Migratory Patterns)
- **Unlocks:** ⟨[+1] Sight &lt;for [Ranged] units>⟩; ⟨New [Ranged] units start with [15] XP [in all cities]⟩ — archers trained beside the hawk.

### AH08 · Carrier Pigeon Networks

- **Tier:** STANDARD · **Era:** Medieval
- **Prerequisites:** [FA03](Farming#fa03--selective-breeding "Selective Breeding · STANDARD · Ancient") (Selective Breeding) + [O09](Observation#o09--migratory-pattern-mapping "Migratory Pattern Mapping · UNCOMMON · Primitive") (Migratory Patterns)
- **Unlocks:** **Pigeon Loft**ⁿ [70/1; ⟨[+1 Gold] from each Trade Route⟩; ⟨[+25]% spy effectiveness [in this city]⟩ (`<when espionage is enabled>`)].

### AH10 · Llama/Alpaca Domestication

- **Tier:** UNIQUE · **Era:** Primitive
- **Prerequisites:** [O03](Observation#o03--animal-behavior-study "Animal Behavior Study · CORE · Primitive") + Mountain biome
- **Unlocks:** **Llama Pen**ⁿ [30/1; +1 Food, +1 Production; ⟨[+1 Production] from [Sheep] tiles [in this city]⟩]. Civ uniques: ⟨No Maintenance costs for improvements in [Hill] tiles⟩, and Land units gain the **Llama Train**ⁿ promotion (⟨Double movement in [Hill]⟩). Pack animals without horses, on the roof of the world.
- **Notes:** Andean-inspired.

### AH11 · Veterinary Medicine

- **Tier:** STANDARD · **Era:** Classical
- **Prerequisites:** [FA03](Farming#fa03--selective-breeding "Selective Breeding · STANDARD · Ancient") (Selective Breeding) + [MD01](Medicine#md01--surgical-techniques "Surgical Techniques · STANDARD · Ancient") (Surgical Techniques)
- **Unlocks:** **Veterinary College**ⁿ [40/0; ⟨[Mounted] Units adjacent to this city heal [+10] HP per turn when healing⟩; ⟨[+1 Food] from [Cattle] tiles [in this city]⟩].

### AH12 · Reindeer Herding

- **Tier:** UNIQUE · **Era:** Primitive
- **Prerequisites:** [O03](Observation#o03--animal-behavior-study "Animal Behavior Study · CORE · Primitive") + Tundra biome
- **Unlocks:** **Reindeer Sled**ⁿ [unit, Scout type; cost 30; mv 4; str 5; ⟨Double movement in [Tundra]⟩; ⟨Double movement in [Snow]⟩]; **Herder Camp**ⁿ [20/0; +1 Food; ⟨[+1 Food] from [Tundra] tiles [in this city]⟩]. Civ unique: ⟨[+1 Production] from [Tundra] tiles [in all cities]⟩ — the herd is transport, food, leather and trade.
- **Notes:** Sámi/Siberian indigenous traditions.

### AH13 · Steppe Rider Tradition

- **Tier:** UNIQUE · **Era:** Ancient
- **Prerequisites:** [AH03](#ah03--horse-domestication "Horse Domestication · CORE · Ancient") (Horse) + [O03](Observation#o03--animal-behavior-study "Animal Behavior Study · CORE · Primitive") + Grassland/steppe biome
- **Unlocks:** **Horse Archer**ⁿ [unit, Mounted; cost 60; mv 4; str 6; ranged str 9; range 2; ⟨Can move after attacking⟩; ⟨No defensive terrain bonus⟩; requires **Horses** — available without Composite Bow]; **Nomad Camp**ⁿ [replaces Barracks; 75/1; +1 Production; ⟨New [Mounted] units start with [15] XP [in this city]⟩]. Civ unique: ⟨[+1] Movement &lt;for [Mounted] units>⟩ — born in the saddle.
- **Notes:** Scythian/Turkic horse cultures.

### AH14 · War Elephant Tradition

- **Tier:** UNIQUE · **Era:** Classical
- **Prerequisites:** [AH06](#ah06--elephant-domestication "Elephant Domestication · UNCOMMON · Ancient") (Elephant Domestication) + [WA01](Warfare#wa01--formation-fighting "Formation Fighting · CORE · Ancient") + Tropical biome
- **Unlocks:** **Armoured Elephant**ⁿ [unit, Mounted; cost 100; mv 3; str 18; ⟨[+25]% Strength &lt;when attacking>⟩; ⟨No defensive terrain bonus⟩; requires **Ivory**]; **Elephant Stable**ⁿ [replaces Stable; 100/1; ⟨[+15]% Production when constructing [Mounted] units [in this city]⟩; ⟨[+1 Production] from [Ivory] tiles [in this city]⟩]. Civ unique: ⟨[+1 Production] from [Jungle] tiles [in all cities]⟩ — the forest that feeds the herds.
- **Notes:** Indian/Carthaginian/Khmer.
