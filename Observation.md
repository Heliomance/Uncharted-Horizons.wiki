<sub>[Focus Areas](Focus-Areas) · Design document §3</sub>

**Available from:** Game Start

**15 breakthroughs** — CORE 6 · STANDARD 6 · UNCOMMON 1 · RARE 1 · UNIQUE 1 — Primitive – Modern

**Builds on:** [Foraging](Foraging) (1) · [Stonework](Stonework) (1) · [Social Organization](Social-Organization) (2) · [Seafaring](Seafaring) (1) · [Mathematics](Mathematics) (2) · [Mechanics](Mechanics) (1) · [Chemistry](Chemistry) (1)

**Leads into:** [Fire](Fire) (2) · [Stonework](Stonework) (1) · [Animal Husbandry](Animal-Husbandry) (11) · [Mining](Mining) (1) · [Metallurgy](Metallurgy) (1) · [Seafaring](Seafaring) (3) · [Warfare](Warfare) (1) · [Mathematics](Mathematics) (2) · [Philosophy and the Arts](Philosophy-and-the-Arts) (2) · [Medicine](Medicine) (1) · [Water Management](Water-Management) (1) · [Thermodynamics](Thermodynamics) (2) · [Chemistry](Chemistry) (1) · [Electricity](Electricity) (1) · [Genetics](Genetics) (1) · [Aeronautics](Aeronautics) (1) · [Space Engineering](Space-Engineering) (1) · [Energy Systems](Energy-Systems) (1)

<sub>The numbers count prerequisite links between this focus and the other. [How to read the tables](Mechanical-Grounding#notation-in-the-unlocks-column).</sub>

## Overview

| ID | Breakthrough | Tier | Era | Prerequisites |
|---|---|---|---|---|
| [O01](#o01--star-tracking) | Star Tracking | CORE | Primitive | None |
| [O02](#o02--weather-prediction) | Weather Prediction | STANDARD | Primitive | [O01](#o01--star-tracking "Star Tracking · CORE · Primitive") |
| [O03](#o03--animal-behavior-study) | Animal Behavior Study | CORE | Primitive | None |
| [O04](#o04--tidal-patterns) | Tidal Patterns | STANDARD | Primitive | [O01](#o01--star-tracking "Star Tracking · CORE · Primitive") + Coastal location |
| [O05](#o05--celestial-mathematics) | Celestial Mathematics | CORE | Ancient | [O01](#o01--star-tracking "Star Tracking · CORE · Primitive") + [SO01](Social-Organization#so01--basic-counting "Basic Counting · CORE · Primitive") (Basic Counting) |
| [O06](#o06--natural-philosophy) | Natural Philosophy | CORE | Classical | [O01](#o01--star-tracking "Star Tracking · CORE · Primitive") + [SO04](Social-Organization#so04--writing "Writing · CORE · Ancient") (Writing) |
| [O07](#o07--comparative-anatomy) | Comparative Anatomy | CORE | Classical | [O03](#o03--animal-behavior-study "Animal Behavior Study · CORE · Primitive") + [G03](Foraging#g03--herbal-medicine "Herbal Medicine · CORE · Primitive") (Herbal Medicine) |
| [O08](#o08--geological-observation) | Geological Observation | CORE | Ancient | [S04](Stonework#s04--ore-identification "Ore Identification · CORE · Primitive") (Ore Identification) |
| [O09](#o09--migratory-pattern-mapping) | Migratory Pattern Mapping | UNCOMMON | Primitive | [O03](#o03--animal-behavior-study "Animal Behavior Study · CORE · Primitive") |
| [O10](#o10--antikythera-style-mechanism) | Antikythera-Style Mechanism | RARE | Classical | [O05](#o05--celestial-mathematics "Celestial Mathematics · CORE · Ancient") + [MC03](Mechanics#mc03--gearing "Gearing · CORE · Ancient") (Gearing) |
| [O12](#o12--atmospheric-science) | Atmospheric Science | STANDARD | Modern | [O02](#o02--weather-prediction "Weather Prediction · STANDARD · Primitive") + [CH05](Chemistry#ch05--oxygen-theory "Oxygen Theory · CORE · Early Modern") (Oxygen Theory) + [MA05](Mathematics#ma05--calculus "Calculus · CORE · Early Modern") (Calculus) |
| [O13](#o13--mechanical-ephemeris) | Mechanical Ephemeris | STANDARD | Classical | [O10](#o10--antikythera-style-mechanism "Antikythera-Style Mechanism · RARE · Classical") + ([SF04](Seafaring#sf04--celestial-navigation "Celestial Navigation · CORE · Ancient") (Celestial Navigation) or [O05](#o05--celestial-mathematics "Celestial Mathematics · CORE · Ancient")) |
| [O14](#o14--tide-computing-engine) | Tide Computing Engine | STANDARD | Medieval | [O10](#o10--antikythera-style-mechanism "Antikythera-Style Mechanism · RARE · Classical") + [O04](#o04--tidal-patterns "Tidal Patterns · STANDARD · Primitive") (Tidal Patterns) |
| [O15](#o15--mechanical-weather-predictor) | Mechanical Weather Predictor | STANDARD | Early Modern | [O10](#o10--antikythera-style-mechanism "Antikythera-Style Mechanism · RARE · Classical") + [O02](#o02--weather-prediction "Weather Prediction · STANDARD · Primitive") (Weather Prediction) + [MA05](Mathematics#ma05--calculus "Calculus · CORE · Early Modern") (Calculus) |
| [O16](#o16--sacred-astronomy-tradition) | Sacred Astronomy Tradition | UNIQUE | Primitive | [O01](#o01--star-tracking "Star Tracking · CORE · Primitive") + Mountain/highland biome |

## Prerequisite map

```mermaid
flowchart LR
  n_O01["O01 Star Tracking"]:::CORE
  n_O02["O02 Weather Prediction"]:::STANDARD
  n_O12["O12 Atmospheric Science"]:::STANDARD
  n_O15["O15 Mechanical Weather Predictor"]:::STANDARD
  n_O04["O04 Tidal Patterns"]:::STANDARD
  n_O14["O14 Tide Computing Engine"]:::STANDARD
  n_O05["O05 Celestial Mathematics"]:::CORE
  n_O10["O10 Antikythera-Style Mechanism"]:::RARE
  n_O13["O13 Mechanical Ephemeris"]:::STANDARD
  n_O06["O06 Natural Philosophy"]:::CORE
  n_O16["O16 Sacred Astronomy Tradition"]:::UNIQUE
  n_O03["O03 Animal Behavior Study"]:::CORE
  n_O07["O07 Comparative Anatomy"]:::CORE
  n_O09["O09 Migratory Pattern Mapping"]:::UNCOMMON
  n_O08["O08 Geological Observation"]:::CORE
  n_O01 --> n_O02
  n_O01 --> n_O04
  n_O01 --> n_O05
  n_O01 --> n_O06
  n_O03 --> n_O07
  n_O03 --> n_O09
  n_O05 --> n_O10
  n_O02 --> n_O12
  n_O10 --> n_O13
  n_O05 -.-> n_O13
  n_O10 --> n_O14
  n_O04 --> n_O14
  n_O10 --> n_O15
  n_O02 --> n_O15
  n_O01 --> n_O16
  classDef CORE fill:#dbeafe,stroke:#1d4ed8,color:#0b1b3b
  classDef STANDARD fill:#f1f5f9,stroke:#64748b,color:#0f172a
  classDef UNCOMMON fill:#dcfce7,stroke:#15803d,color:#052e16
  classDef RARE fill:#fef3c7,stroke:#b45309,color:#3b2005
  classDef UNIQUE fill:#fae8ff,stroke:#a21caf,color:#3b0a3f
```

<sub>Prerequisites within this focus. Box colour is the tier (blue CORE, grey STANDARD, green UNCOMMON, amber RARE, purple UNIQUE); dotted arrows are alternatives (“or”); a line can pass behind another box, so follow it from its start. 8 of these 15 breakthroughs also need breakthroughs from other foci, which the overview above lists.</sub>

## Breakthroughs

### O01 · Star Tracking

- **Tier:** CORE · **Era:** Primitive
- **Prerequisites:** None
- **Unlocks:** ⟨[+1] Movement &lt;for [Scout] units>⟩ (navigating by the stars).
- **Leads to:** [S11 Megalithic Observatory](Stonework#s11--megalithic-observatory "Megalithic Observatory · UNIQUE · Ancient"), [O02 Weather Prediction](#o02--weather-prediction "Weather Prediction · STANDARD · Primitive"), [O04 Tidal Patterns](#o04--tidal-patterns "Tidal Patterns · STANDARD · Primitive"), [O05 Celestial Mathematics](#o05--celestial-mathematics "Celestial Mathematics · CORE · Ancient"), [O06 Natural Philosophy](#o06--natural-philosophy "Natural Philosophy · CORE · Classical"), [O16 Sacred Astronomy Tradition](#o16--sacred-astronomy-tradition "Sacred Astronomy Tradition · UNIQUE · Primitive"), [SF04 Celestial Navigation](Seafaring#sf04--celestial-navigation "Celestial Navigation · CORE · Ancient"), [SF06 Polynesian Wayfinding](Seafaring#sf06--polynesian-wayfinding "Polynesian Wayfinding · UNIQUE · Ancient")

### O02 · Weather Prediction

- **Tier:** STANDARD · **Era:** Primitive
- **Prerequisites:** [O01](#o01--star-tracking "Star Tracking · CORE · Primitive")
- **Unlocks:** ⟨[+5]% growth [in all cities]⟩ and ⟨[+1] Sight &lt;for [Water] units>⟩ — reading the sky for the field and the sea.
- **Leads to:** [O12 Atmospheric Science](#o12--atmospheric-science "Atmospheric Science · STANDARD · Modern"), [O15 Mechanical Weather Predictor](#o15--mechanical-weather-predictor "Mechanical Weather Predictor · STANDARD · Early Modern")

### O03 · Animal Behavior Study

- **Tier:** CORE · **Era:** Primitive
- **Prerequisites:** None
- **Unlocks:** *Unlocks* **[Animal Husbandry](Animal-Husbandry)** focus; **Camp** (improvement — hunting grounds; moved here from [O09](#o09--migratory-pattern-mapping "Migratory Pattern Mapping · UNCOMMON · Primitive")).
- **Leads to:** [O07 Comparative Anatomy](#o07--comparative-anatomy "Comparative Anatomy · CORE · Classical"), [O09 Migratory Pattern Mapping](#o09--migratory-pattern-mapping "Migratory Pattern Mapping · UNCOMMON · Primitive"), [AH01 Dog Domestication](Animal-Husbandry#ah01--dog-domestication "Dog Domestication · STANDARD · Primitive"), [AH02 Herd Animal Domestication](Animal-Husbandry#ah02--herd-animal-domestication "Herd Animal Domestication · CORE · Primitive"), [AH03 Horse Domestication](Animal-Husbandry#ah03--horse-domestication "Horse Domestication · CORE · Ancient"), [AH05 Camel Domestication](Animal-Husbandry#ah05--camel-domestication "Camel Domestication · UNCOMMON · Ancient"), [AH06 Elephant Domestication](Animal-Husbandry#ah06--elephant-domestication "Elephant Domestication · UNCOMMON · Ancient"), [AH07 Falconry](Animal-Husbandry#ah07--falconry "Falconry · UNCOMMON · Classical"), [AH10 Llama/Alpaca Domestication](Animal-Husbandry#ah10--llamaalpaca-domestication "Llama/Alpaca Domestication · UNIQUE · Primitive"), [AH12 Reindeer Herding](Animal-Husbandry#ah12--reindeer-herding "Reindeer Herding · UNIQUE · Primitive"), [AH13 Steppe Rider Tradition](Animal-Husbandry#ah13--steppe-rider-tradition "Steppe Rider Tradition · UNIQUE · Ancient"), [AE09 Ornithopter](Aeronautics#ae09--ornithopter "Ornithopter · RARE · Early Modern")

### O04 · Tidal Patterns

- **Tier:** STANDARD · **Era:** Primitive
- **Prerequisites:** [O01](#o01--star-tracking "Star Tracking · CORE · Primitive") + Coastal location
- **Unlocks:** **Tidal Weir**ⁿ [10/0; ⟨[+1 Food] from [Fish] tiles [in this city]⟩; ⟨Must be next to [Coast]⟩].
- **Leads to:** [O14 Tide Computing Engine](#o14--tide-computing-engine "Tide Computing Engine · STANDARD · Medieval"), [WM12 Tidal Mill](Water-Management#wm12--tidal-mill "Tidal Mill · UNCOMMON · Medieval"), [ES10 Tidal Power](Energy-Systems#es10--tidal-power "Tidal Power · UNCOMMON · Atomic")

### O05 · Celestial Mathematics

- **Tier:** CORE · **Era:** Ancient
- **Prerequisites:** [O01](#o01--star-tracking "Star Tracking · CORE · Primitive") + [SO01](Social-Organization#so01--basic-counting "Basic Counting · CORE · Primitive") (Basic Counting)
- **Unlocks:** *Unlocks* **[Mathematics](Mathematics)** focus; ⟨[+2 Faith] [in capital]⟩ (foretold eclipses).
- **Leads to:** [O10 Antikythera-Style Mechanism](#o10--antikythera-style-mechanism "Antikythera-Style Mechanism · RARE · Classical"), [O13 Mechanical Ephemeris](#o13--mechanical-ephemeris "Mechanical Ephemeris · STANDARD · Classical"), [MA01 Geometry](Mathematics#ma01--geometry "Geometry · CORE · Ancient")

### O06 · Natural Philosophy

- **Tier:** CORE · **Era:** Classical
- **Prerequisites:** [O01](#o01--star-tracking "Star Tracking · CORE · Primitive") + [SO04](Social-Organization#so04--writing "Writing · CORE · Ancient") (Writing)
- **Unlocks:** **The Oracle** (world wonder); **National College** (national wonder — the Academy); +5% Insight to all foci.
- **Leads to:** [ME17 Assaying](Metallurgy#me17--assaying "Assaying · STANDARD · Classical"), [MA05 Calculus](Mathematics#ma05--calculus "Calculus · CORE · Early Modern"), [PH01 Formal Logic](Philosophy-and-the-Arts#ph01--formal-logic "Formal Logic · CORE · Classical"), [PH12 Harmonious Inquiry](Philosophy-and-the-Arts#ph12--harmonious-inquiry "Harmonious Inquiry · UNIQUE · Classical"), [TH09 Caloric Theory](Thermodynamics#th09--caloric-theory "Caloric Theory · STANDARD · Early Modern"), [TH13 The Weight of the Air](Thermodynamics#th13--the-weight-of-the-air "The Weight of the Air · STANDARD · Classical"), [CH01 Alchemy](Chemistry#ch01--alchemy "Alchemy · CORE · Classical"), [EL02 Voltaic Pile (Battery)](Electricity#el02--voltaic-pile-battery "Voltaic Pile (Battery) · CORE · Early Modern")

### O07 · Comparative Anatomy

- **Tier:** CORE · **Era:** Classical
- **Prerequisites:** [O03](#o03--animal-behavior-study "Animal Behavior Study · CORE · Primitive") + [G03](Foraging#g03--herbal-medicine "Herbal Medicine · CORE · Primitive") (Herbal Medicine)
- **Unlocks:** *Unlocks* **[Medicine](Medicine)** focus.
- **Leads to:** [MD03 Anatomy Study](Medicine#md03--anatomy-study "Anatomy Study · CORE · Classical")

### O08 · Geological Observation

- **Tier:** CORE · **Era:** Ancient
- **Prerequisites:** [S04](Stonework#s04--ore-identification "Ore Identification · CORE · Primitive") (Ore Identification)
- **Unlocks:** ⟨Reveal up to [all] [Strategic resource] within a [10] tile radius⟩ (a Triggerable map reveal on discovery — the deposits Ore Identification missed); ⟨[+1 Production] from [Quarry] tiles [in all cities]⟩; ⟨[+1 Production] from [Iron] tiles [in all cities]⟩ (magnetic ore sorting); ⟨[+1 Culture] [in capital]⟩ — the lodestone, a geological curiosity (Magnetism Discovery, merged here in v3.100). Prerequisite for the Compass ([SF08](Seafaring#sf08--compass "Compass · CORE · Medieval")). ⟨[+1 Gold] from all [Dye Works] buildings⟩ (bleaching); ⟨[+1 Happiness] [in capital]⟩ (antiseptic, and matches that strike anywhere) — sulphur, gathered where the vents and springs bring it up (Sulfur Mining, merged here in v3.102). Knowledge, not a resource: sulfur was always the *available* half of gunpowder. Prerequisite for Advanced Pyrotechnics ([F07](Fire#f07--advanced-pyrotechnics "Advanced Pyrotechnics · CORE · Medieval")) and Gunpowder ([WA10](Warfare#wa10--gunpowder "Gunpowder · CORE · Medieval")).
- **Leads to:** [F06 Greek Fire](Fire#f06--greek-fire "Greek Fire · UNCOMMON · Classical"), [F07 Advanced Pyrotechnics](Fire#f07--advanced-pyrotechnics "Advanced Pyrotechnics · CORE · Medieval"), [MI07 Petroleum Discovery](Mining#mi07--petroleum-discovery "Petroleum Discovery · CORE · Early Modern"), [SF08 Compass](Seafaring#sf08--compass "Compass · CORE · Medieval"), [WA10 Gunpowder](Warfare#wa10--gunpowder "Gunpowder · CORE · Medieval")

### O09 · Migratory Pattern Mapping

- **Tier:** UNCOMMON · **Era:** Primitive
- **Prerequisites:** [O03](#o03--animal-behavior-study "Animal Behavior Study · CORE · Primitive")
- **Unlocks:** **Circus**; ⟨[+1 Food] from [Camp] tiles [in all cities]⟩ — knowing where the herds will be.
- **Leads to:** [AH07 Falconry](Animal-Husbandry#ah07--falconry "Falconry · UNCOMMON · Classical"), [AH08 Carrier Pigeon Networks](Animal-Husbandry#ah08--carrier-pigeon-networks "Carrier Pigeon Networks · STANDARD · Medieval")

### O10 · Antikythera-Style Mechanism

- **Tier:** RARE · **Era:** Classical
- **Prerequisites:** [O05](#o05--celestial-mathematics "Celestial Mathematics · CORE · Ancient") + [MC03](Mechanics#mc03--gearing "Gearing · CORE · Ancient") (Gearing)
- **Unlocks:** **Antikythera Engine**ⁿ [national wonder; 120/0; +3 Science, +2 Culture; ⟨[+15]% [Science] [in this city]⟩]; +15% Insight to [Mathematics](Mathematics) and Observation. **Seed of the Antikythera chain** ([O13](#o13--mechanical-ephemeris "Mechanical Ephemeris · STANDARD · Classical")/[O14](#o14--tide-computing-engine "Tide Computing Engine · STANDARD · Medieval")/[O15](#o15--mechanical-weather-predictor "Mechanical Weather Predictor · STANDARD · Early Modern")).
- **Notes:** What if the Antikythera tradition continued?
- **Leads to:** [O13 Mechanical Ephemeris](#o13--mechanical-ephemeris "Mechanical Ephemeris · STANDARD · Classical"), [O14 Tide Computing Engine](#o14--tide-computing-engine "Tide Computing Engine · STANDARD · Medieval"), [O15 Mechanical Weather Predictor](#o15--mechanical-weather-predictor "Mechanical Weather Predictor · STANDARD · Early Modern")

### O12 · Atmospheric Science

- **Tier:** STANDARD · **Era:** Modern
- **Prerequisites:** [O02](#o02--weather-prediction "Weather Prediction · STANDARD · Primitive") + [CH05](Chemistry#ch05--oxygen-theory "Oxygen Theory · CORE · Early Modern") (Oxygen Theory) + [MA05](Mathematics#ma05--calculus "Calculus · CORE · Early Modern") (Calculus)
- **Unlocks:** ⟨[+1 Gold] from all [Harbor] buildings⟩ — storm warnings for shipping. Prerequisite for Planetary Engineering ([SE07](Space-Engineering#se07--planetary-engineering-theory "Planetary Engineering Theory · STANDARD · Space")). (The empire-wide farm bonus belongs to Catalysis, [CH12](Chemistry#ch12--catalysis "Catalysis · STANDARD · Modern") — the Haber process.)
- **Leads to:** [GN07 Extremophile Engineering](Genetics#gn07--extremophile-engineering "Extremophile Engineering · STANDARD · Space"), [SE07 Planetary Engineering Theory](Space-Engineering#se07--planetary-engineering-theory "Planetary Engineering Theory · STANDARD · Space")

### O13 · Mechanical Ephemeris

- **Tier:** STANDARD · **Era:** Classical
- **Prerequisites:** [O10](#o10--antikythera-style-mechanism "Antikythera-Style Mechanism · RARE · Classical") + ([SF04](Seafaring#sf04--celestial-navigation "Celestial Navigation · CORE · Ancient") (Celestial Navigation) or [O05](#o05--celestial-mathematics "Celestial Mathematics · CORE · Ancient"))
- **Unlocks:** ⟨[+1] Movement &lt;for [Water] units>⟩ (perfect celestial navigation); **Ephemeris House**ⁿ [25/0; ⟨[+1 Gold] from each Trade Route⟩ — navigational data sold to all comers].
- **Notes:** Extending the Antikythera tradition into practical navigation.

### O14 · Tide Computing Engine

- **Tier:** STANDARD · **Era:** Medieval
- **Prerequisites:** [O10](#o10--antikythera-style-mechanism "Antikythera-Style Mechanism · RARE · Classical") + [O04](#o04--tidal-patterns "Tidal Patterns · STANDARD · Primitive") (Tidal Patterns)
- **Unlocks:** **Tide Computer**ⁿ [105/1; requires a **Harbor** in this city; ⟨[+1 Production, +1 Gold] from [Water resource] tiles [in this city]⟩; ⟨Must be next to [Coast]⟩; ⟨[+100]% Production when constructing [Seaport] buildings [in this city]⟩] — a Seaport a century early, and so, like the Engine House, an early version that converts: the ruleset derivation gives the canonical Seaport ⟨Remove [Tide Computer] [in this city]⟩, so a Seaport goes up twice as fast where a Tide Computer stands and absorbs it, rather than doubling its yield.
- **Notes:** Lord Kelvin built one in 1873 — what if it came centuries earlier?

### O15 · Mechanical Weather Predictor

- **Tier:** STANDARD · **Era:** Early Modern
- **Prerequisites:** [O10](#o10--antikythera-style-mechanism "Antikythera-Style Mechanism · RARE · Classical") + [O02](#o02--weather-prediction "Weather Prediction · STANDARD · Primitive") (Weather Prediction) + [MA05](Mathematics#ma05--calculus "Calculus · CORE · Early Modern") (Calculus)
- **Unlocks:** **Weather Station**ⁿ [250/2; ⟨[+10]% growth [in this city]⟩; ⟨[+1 Food] from [Farm] tiles [in this city]⟩]. *Also discoverable through [Mechanics](Mechanics).*
- **Notes:** The ultimate expression of the Antikythera tradition — mechanical computers applied to nature.

### O16 · Sacred Astronomy Tradition

- **Tier:** UNIQUE · **Era:** Primitive
- **Prerequisites:** [O01](#o01--star-tracking "Star Tracking · CORE · Primitive") + Mountain/highland biome
- **Unlocks:** **Mountain Observatory**ⁿ [40/1; +2 Science, +1 Faith; ⟨Must be next to [Mountain]⟩ — an Observatory available from the Primitive era]. Civ unique: ⟨[+1 Science] from [Hill] tiles [in all cities]⟩ — the high country watches the sky.
- **Notes:** Babylonian/Andean/Tibetan traditions of mountain stargazing.
