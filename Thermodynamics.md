<sub>[Focus Areas](Focus-Areas) · Design document §3</sub>

**Available from:** [MC08](Mechanics#mc08--steam-engine "Steam Engine · CORE · Early Modern") (Steam Engine) or [MC07](Mechanics#mc07--heros-aeolipile-early-steam "Hero's Aeolipile (Early Steam) · RARE · Classical") (Hero's Aeolipile)

**19 breakthroughs** — CORE 3 · STANDARD 16 — Classical – Space

**Builds on:** [Observation](Observation) (2) · [Metallurgy](Metallurgy) (3) · [Mathematics](Mathematics) (2) · [Philosophy and the Arts](Philosophy-and-the-Arts) (1) · [Mechanics](Mechanics) (6) · [Chemistry](Chemistry) (3) · [Electricity](Electricity) (1) · [Quintessic Physics](Quintessic-Physics) (1)

**Leads into:** [Medicine](Medicine) (1) · [Chemistry](Chemistry) (3) · [Electricity](Electricity) (2) · [Nuclear Physics](Nuclear-Physics) (1) · [Relativity & Cosmology](Relativity-and-Cosmology) (1) · [Rocketry](Rocketry) (1) · [Aeronautics](Aeronautics) (2) · [Energy Systems](Energy-Systems) (11)

<sub>The numbers count prerequisite links between this focus and the other. [How to read the tables](Mechanical-Grounding#notation-in-the-unlocks-column).</sub>

## Overview

| ID | Breakthrough | Tier | Era | Prerequisites |
|---|---|---|---|---|
| [TH01](#th01--laws-of-thermodynamics) | Laws of Thermodynamics | CORE | Early Modern | [MC08](Mechanics#mc08--steam-engine "Steam Engine · CORE · Early Modern") + [PH04](Philosophy-and-the-Arts#ph04--scientific-method "Scientific Method · CORE · Early Modern") (Scientific Method) |
| [TH02](#th02--refrigeration) | Refrigeration | STANDARD | Modern | [TH01](#th01--laws-of-thermodynamics "Laws of Thermodynamics · CORE · Early Modern") + [CH04](Chemistry#ch04--distillation "Distillation · CORE · Medieval") (Distillation — acids) + [CH06](Chemistry#ch06--periodic-table "Periodic Table · CORE · Modern") (Periodic Table) |
| [TH03](#th03--turbine-design) | Turbine Design | CORE | Modern | [TH01](#th01--laws-of-thermodynamics "Laws of Thermodynamics · CORE · Early Modern") + [MC03](Mechanics#mc03--gearing "Gearing · CORE · Classical") (Gearing) + [ME12](Metallurgy#me12--bessemer-process "Bessemer Process · CORE · Modern") (Bessemer) |
| [TH20](#th20--boundary-ring--cycle-limit-ring) | Boundary Ring / Cycle-Limit Ring | STANDARD | Space | [QM-E05](Quintessic-Physics#qm-e05--re-tempering-reactor "Re-Tempering Reactor · STANDARD · Space") + [EL11](Electricity#el11--superconductivity "Superconductivity · STANDARD · Atomic") — **cost ×4** |
| [TH15](#th15--waste-heat-recovery) | Waste-Heat Recovery | STANDARD | Space | [TH03](#th03--turbine-design "Turbine Design · CORE · Modern") + [TH05](#th05--carnot-efficiency "Carnot Efficiency · STANDARD · Early Modern") — **cost ×2.5** |
| [TH16](#th16--heat-pump-networks) | Heat Pump Networks | STANDARD | Space | [TH15](#th15--waste-heat-recovery "Waste-Heat Recovery · STANDARD · Space") — **cost ×2.5** |
| [TH17](#th17--supercritical-power-cycles) | Supercritical Power Cycles | STANDARD | Space | [TH15](#th15--waste-heat-recovery "Waste-Heat Recovery · STANDARD · Space") — **cost ×2.5** |
| [TH18](#th18--deep-cryogenics) | Deep Cryogenics | STANDARD | Space | [TH15](#th15--waste-heat-recovery "Waste-Heat Recovery · STANDARD · Space") + [TH02](#th02--refrigeration "Refrigeration · STANDARD · Modern") — **cost ×2.5** |
| [TH19](#th19--permafrost-engineering) | Permafrost Engineering | STANDARD | Space | [TH15](#th15--waste-heat-recovery "Waste-Heat Recovery · STANDARD · Space") + tundra tiles in territory — **cost ×2.5** |
| [TH21](#th21--atmospheric-heat-management) | Atmospheric Heat Management | STANDARD | Space | [TH17](#th17--supercritical-power-cycles "Supercritical Power Cycles · STANDARD · Space") + [TH18](#th18--deep-cryogenics "Deep Cryogenics · STANDARD · Space") — **cost ×2.5** |
| [TH22](#th22--geoengineering-programme) | Geoengineering Programme | STANDARD | Space | [TH21](#th21--atmospheric-heat-management "Atmospheric Heat Management · STANDARD · Space") + [TH16](#th16--heat-pump-networks "Heat Pump Networks · STANDARD · Space") — **cost ×4** |
| [TH05](#th05--carnot-efficiency) | Carnot Efficiency | STANDARD | Early Modern | [TH01](#th01--laws-of-thermodynamics "Laws of Thermodynamics · CORE · Early Modern") + [MA05](Mathematics#ma05--calculus "Calculus · CORE · Early Modern") (Calculus) |
| [TH08](#th08--stirling-engine-mastery) | Stirling Engine Mastery | STANDARD | Early Modern | [TH01](#th01--laws-of-thermodynamics "Laws of Thermodynamics · CORE · Early Modern") + [MC08](Mechanics#mc08--steam-engine "Steam Engine · CORE · Early Modern") |
| [TH09](#th09--caloric-theory) | Caloric Theory | STANDARD | Early Modern | [MC08](Mechanics#mc08--steam-engine "Steam Engine · CORE · Early Modern") + [O06](Observation#o06--natural-philosophy "Natural Philosophy · CORE · Classical") (Natural Philosophy) |
| [TH10](#th10--mechanical-equivalent-of-heat) | Mechanical Equivalent of Heat | CORE | Early Modern | ([TH01](#th01--laws-of-thermodynamics "Laws of Thermodynamics · CORE · Early Modern") or [TH09](#th09--caloric-theory "Caloric Theory · STANDARD · Early Modern")) + [MA03](Mathematics#ma03--basic-algebra "Basic Algebra · CORE · Classical") (Basic Algebra) |
| [TH11](#th11--caloric-storage) | Caloric Storage | STANDARD | Modern | [TH09](#th09--caloric-theory "Caloric Theory · STANDARD · Early Modern") (validated) + [CH04](Chemistry#ch04--distillation "Distillation · CORE · Medieval") (Distillation — acids) |
| [TH12](#th12--caloric-projection) | Caloric Projection | STANDARD | Modern | [TH11](#th11--caloric-storage "Caloric Storage · STANDARD · Modern") + WA-any (any military breakthrough) |
| [TH13](#th13--the-weight-of-the-air) | The Weight of the Air | STANDARD | Classical | [MC07](Mechanics#mc07--heros-aeolipile-early-steam "Hero's Aeolipile (Early Steam) · RARE · Classical") (Hero's Aeolipile) + [O06](Observation#o06--natural-philosophy "Natural Philosophy · CORE · Classical") (Natural Philosophy) |
| [TH14](#th14--atmospheric-engine) | Atmospheric Engine | STANDARD | Medieval | [TH13](#th13--the-weight-of-the-air "The Weight of the Air · STANDARD · Classical") + ([ME02](Metallurgy#me02--bronze-alloy "Bronze Alloy · STANDARD · Ancient") or [ME05](Metallurgy#me05--steel-production "Steel Production · CORE · Classical") — bronze or cast iron for the cylinder) + [MC03](Mechanics#mc03--gearing "Gearing · CORE · Classical") (Gearing — the lever and the beam) |

## Prerequisite map

```mermaid
flowchart LR
  n_TH01["TH01 Laws of Thermodynamics"]:::CORE
  n_TH02["TH02 Refrigeration"]:::STANDARD
  n_TH18["TH18 Deep Cryogenics"]:::STANDARD
  n_TH21["TH21 Atmospheric Heat Management"]:::STANDARD
  n_TH22["TH22 Geoengineering Programme"]:::STANDARD
  n_TH03["TH03 Turbine Design"]:::CORE
  n_TH15["TH15 Waste-Heat Recovery"]:::STANDARD
  n_TH16["TH16 Heat Pump Networks"]:::STANDARD
  n_TH17["TH17 Supercritical Power Cycles"]:::STANDARD
  n_TH19["TH19 Permafrost Engineering"]:::STANDARD
  n_TH05["TH05 Carnot Efficiency"]:::STANDARD
  n_TH08["TH08 Stirling Engine Mastery"]:::STANDARD
  n_TH10["TH10 Mechanical Equivalent of Heat"]:::CORE
  n_TH20["TH20 Boundary Ring / Cycle-Limit Ring"]:::STANDARD
  n_TH09["TH09 Caloric Theory"]:::STANDARD
  n_TH11["TH11 Caloric Storage"]:::STANDARD
  n_TH12["TH12 Caloric Projection"]:::STANDARD
  n_TH13["TH13 The Weight of the Air"]:::STANDARD
  n_TH14["TH14 Atmospheric Engine"]:::STANDARD
  n_TH01 --> n_TH02
  n_TH01 --> n_TH03
  n_TH03 --> n_TH15
  n_TH05 --> n_TH15
  n_TH15 --> n_TH16
  n_TH15 --> n_TH17
  n_TH15 --> n_TH18
  n_TH02 --> n_TH18
  n_TH15 --> n_TH19
  n_TH17 --> n_TH21
  n_TH18 --> n_TH21
  n_TH21 --> n_TH22
  n_TH16 --> n_TH22
  n_TH01 --> n_TH05
  n_TH01 --> n_TH08
  n_TH01 -.-> n_TH10
  n_TH09 -.-> n_TH10
  n_TH09 --> n_TH11
  n_TH11 --> n_TH12
  n_TH13 --> n_TH14
  classDef CORE fill:#dbeafe,stroke:#1d4ed8,color:#0b1b3b
  classDef STANDARD fill:#f1f5f9,stroke:#64748b,color:#0f172a
  classDef UNCOMMON fill:#dcfce7,stroke:#15803d,color:#052e16
  classDef RARE fill:#fef3c7,stroke:#b45309,color:#3b2005
  classDef UNIQUE fill:#fae8ff,stroke:#a21caf,color:#3b0a3f
```

<sub>Prerequisites within this focus. Box colour is the tier (blue CORE, grey STANDARD, green UNCOMMON, amber RARE, purple UNIQUE); dotted arrows are alternatives (“or”); a line can pass behind another box, so follow it from its start. 11 of these 19 breakthroughs also need breakthroughs from other foci, which the overview above lists.</sub>

## Breakthroughs

### TH01 · Laws of Thermodynamics

- **Tier:** CORE · **Era:** Early Modern
- **Prerequisites:** [MC08](Mechanics#mc08--steam-engine "Steam Engine · CORE · Early Modern") + [PH04](Philosophy-and-the-Arts#ph04--scientific-method "Scientific Method · CORE · Early Modern") (Scientific Method)
- **Unlocks:** ⟨[+1 Production] from all [Steam Works] buildings⟩ — the engine understood; grants [THERMO_THEORY](Foundational-Questions#understanding-tokens) *if the kinetic account validates*. **Frontier Question [FQ12](Foundational-Questions "FQ12: Nature of Heat"):** resolved by [TH10](#th10--mechanical-equivalent-of-heat "Mechanical Equivalent of Heat · CORE · Early Modern"). In Caloric worlds (~30%) TH01's account dead-ends and [TH09](#th09--caloric-theory "Caloric Theory · STANDARD · Early Modern")/[TH11](#th11--caloric-storage "Caloric Storage · STANDARD · Modern") serve instead.
- **Notes:** The kinetic theory of heat — correct in most universes.
- **Leads to:** [TH02 Refrigeration](#th02--refrigeration "Refrigeration · STANDARD · Modern"), [TH03 Turbine Design](#th03--turbine-design "Turbine Design · CORE · Modern"), [TH05 Carnot Efficiency](#th05--carnot-efficiency "Carnot Efficiency · STANDARD · Early Modern"), [TH08 Stirling Engine Mastery](#th08--stirling-engine-mastery "Stirling Engine Mastery · STANDARD · Early Modern"), [TH10 Mechanical Equivalent of Heat](#th10--mechanical-equivalent-of-heat "Mechanical Equivalent of Heat · CORE · Early Modern"), [CH13 Rocket Propellant](Chemistry#ch13--rocket-propellant "Rocket Propellant · CORE · Modern"), [CH26 Closed-Loop Calorimetry](Chemistry#ch26--closed-loop-calorimetry "Closed-Loop Calorimetry · STANDARD · Early Modern"), [NP04 Nuclear Fusion](Nuclear-Physics#np04--nuclear-fusion "Nuclear Fusion · STANDARD · Atomic"), [RC04 Black Hole Thermodynamics](Relativity-and-Cosmology#rc04--black-hole-thermodynamics "Black Hole Thermodynamics · STANDARD · Atomic"), [RK02 Liquid Fuel Rocket](Rocketry#rk02--liquid-fuel-rocket "Liquid Fuel Rocket · CORE · Modern"), [ES09 Geothermal Power](Energy-Systems#es09--geothermal-power "Geothermal Power · UNCOMMON · Modern")

### TH02 · Refrigeration

- **Tier:** STANDARD · **Era:** Modern
- **Prerequisites:** [TH01](#th01--laws-of-thermodynamics "Laws of Thermodynamics · CORE · Early Modern") + [CH04](Chemistry#ch04--distillation "Distillation · CORE · Medieval") (Distillation — acids) + [CH06](Chemistry#ch06--periodic-table "Periodic Table · CORE · Modern") (Periodic Table)
- **Unlocks:** **Stadium**; ⟨[15]% Food is carried over after population increases [in all cities]⟩ — nothing spoils. ⟨[+1 Gold] from all [Factory] buildings⟩ — industrial gases, liquefied and sold: Linde built the refrigerator and then liquefied air. Liquid gases: rocket oxidiser ([RK02](Rocketry#rk02--liquid-fuel-rocket "Liquid Fuel Rocket · CORE · Modern")), the superconductor path ([EL11](Electricity#el11--superconductivity "Superconductivity · STANDARD · Atomic")), cold storage ([MD13](Medicine#md13--cryogenic-preservation "Cryogenic Preservation · UNCOMMON · Space")) (Cryogenics, merged here in v3.103).
- **Leads to:** [MD13 Cryogenic Preservation](Medicine#md13--cryogenic-preservation "Cryogenic Preservation · UNCOMMON · Space"), [TH18 Deep Cryogenics](#th18--deep-cryogenics "Deep Cryogenics · STANDARD · Space"), [CH27 Formless Reserve](Chemistry#ch27--formless-reserve "Formless Reserve · STANDARD · Modern"), [EL11 Superconductivity](Electricity#el11--superconductivity "Superconductivity · STANDARD · Atomic")

### TH03 · Turbine Design

- **Tier:** CORE · **Era:** Modern
- **Prerequisites:** [TH01](#th01--laws-of-thermodynamics "Laws of Thermodynamics · CORE · Early Modern") + [MC03](Mechanics#mc03--gearing "Gearing · CORE · Classical") (Gearing) + [ME12](Metallurgy#me12--bessemer-process "Bessemer Process · CORE · Modern") (Bessemer)
- **Unlocks:** ⟨[+15]% Production when constructing [Water] units [in all cities]⟩ — turbine-driven ships. Prerequisite for every power plant. ⟨[+1 Happiness] in cities on [Snow] tiles⟩ (district heating) — turbines and heat exchangers, the steam plant's two halves; prerequisite for reactors (Heat Exchanger, merged here in v3.103).
- **Leads to:** [TH15 Waste-Heat Recovery](#th15--waste-heat-recovery "Waste-Heat Recovery · STANDARD · Space"), [EL06 Electric Generator](Electricity#el06--electric-generator "Electric Generator · CORE · Modern"), [AE04 Jet Engine](Aeronautics#ae04--jet-engine "Jet Engine · STANDARD · Modern"), [ES03 Coal Power Plant](Energy-Systems#es03--coal-power-plant "Coal Power Plant · STANDARD · Modern"), [ES03-W Biomass Power Plant](Energy-Systems#es03-w--biomass-power-plant "Biomass Power Plant · STANDARD · Modern"), [ES05 Oil Power Plant](Energy-Systems#es05--oil-power-plant "Oil Power Plant · STANDARD · Modern"), [ES05-W Alcohol/Biogas Power Plant](Energy-Systems#es05-w--alcoholbiogas-power-plant "Alcohol/Biogas Power Plant · STANDARD · Modern"), [ES06 Nuclear Fission Plant](Energy-Systems#es06--nuclear-fission-plant "Nuclear Fission Plant · CORE · Atomic"), [ES08 Fusion Reactor](Energy-Systems#es08--fusion-reactor "Fusion Reactor · STANDARD · Space"), [ES10 Tidal Power](Energy-Systems#es10--tidal-power "Tidal Power · UNCOMMON · Atomic"), [ES15 Quintessic Power Plant](Energy-Systems#es15--quintessic-power-plant "Quintessic Power Plant · STANDARD · Atomic"), [ES16 Caloric Engine Plant](Energy-Systems#es16--caloric-engine-plant "Caloric Engine Plant · UNCOMMON · Modern")

### TH20 · Boundary Ring / Cycle-Limit Ring

- **Tier:** STANDARD · **Era:** Space
- **Prerequisites:** [QM-E05](Quintessic-Physics#qm-e05--re-tempering-reactor "Re-Tempering Reactor · STANDARD · Space") + [EL11](Electricity#el11--superconductivity "Superconductivity · STANDARD · Atomic") — **cost ×4**
- **Unlocks:** ⟨[+15]% [Science] &lt;in cities with a [Deep Matter Lab]>⟩ — the converter ring of elemental worlds, driven by bound-energy release: [NP15](Nuclear-Physics#np15--superconducting-storage-rings "Superconducting Storage Rings · STANDARD · Space")'s mirror.
- **Notes:** W18 — Pool; elemental Tachyonic engineering (elemental worlds only).

### TH15 · Waste-Heat Recovery

- **Tier:** STANDARD · **Era:** Space
- **Prerequisites:** [TH03](#th03--turbine-design "Turbine Design · CORE · Modern") + [TH05](#th05--carnot-efficiency "Carnot Efficiency · STANDARD · Early Modern") — **cost ×2.5**
- **Unlocks:** ⟨[+1 Production] from all [Factory] buildings⟩.
- **Notes:** W18 — Entry: opens the pool.
- **Leads to:** [TH16 Heat Pump Networks](#th16--heat-pump-networks "Heat Pump Networks · STANDARD · Space"), [TH17 Supercritical Power Cycles](#th17--supercritical-power-cycles "Supercritical Power Cycles · STANDARD · Space"), [TH18 Deep Cryogenics](#th18--deep-cryogenics "Deep Cryogenics · STANDARD · Space"), [TH19 Permafrost Engineering](#th19--permafrost-engineering "Permafrost Engineering · STANDARD · Space")

### TH16 · Heat Pump Networks

- **Tier:** STANDARD · **Era:** Space
- **Prerequisites:** [TH15](#th15--waste-heat-recovery "Waste-Heat Recovery · STANDARD · Space") — **cost ×2.5**
- **Unlocks:** ⟨[+1 Production] per [4] population [in all cities]⟩.
- **Notes:** W18 — Pool.
- **Leads to:** [TH22 Geoengineering Programme](#th22--geoengineering-programme "Geoengineering Programme · STANDARD · Space")

### TH17 · Supercritical Power Cycles

- **Tier:** STANDARD · **Era:** Space
- **Prerequisites:** [TH15](#th15--waste-heat-recovery "Waste-Heat Recovery · STANDARD · Space") — **cost ×2.5**
- **Unlocks:** ⟨[+1 Production] from all [Power Plant] buildings⟩.
- **Notes:** W18 — Pool.
- **Leads to:** [TH21 Atmospheric Heat Management](#th21--atmospheric-heat-management "Atmospheric Heat Management · STANDARD · Space")

### TH18 · Deep Cryogenics

- **Tier:** STANDARD · **Era:** Space
- **Prerequisites:** [TH15](#th15--waste-heat-recovery "Waste-Heat Recovery · STANDARD · Space") + [TH02](#th02--refrigeration "Refrigeration · STANDARD · Modern") — **cost ×2.5**
- **Unlocks:** ⟨[+15]% Food is carried over after population increases⟩, stacking with [TH02](#th02--refrigeration "Refrigeration · STANDARD · Modern")'s.
- **Notes:** W18 — Pool.
- **Leads to:** [TH21 Atmospheric Heat Management](#th21--atmospheric-heat-management "Atmospheric Heat Management · STANDARD · Space")

### TH19 · Permafrost Engineering

- **Tier:** STANDARD · **Era:** Space
- **Prerequisites:** [TH15](#th15--waste-heat-recovery "Waste-Heat Recovery · STANDARD · Space") + tundra tiles in territory — **cost ×2.5**
- **Unlocks:** A worker-built improvement that, ⟨&lt;upon building>⟩ it, will ⟨Turn this tile into a [Plains] tile⟩ on tundra (to be tested in play). A civilisation without tundra never becomes eligible, so never wastes a discovery on it.
- **Notes:** W18 — Pool; the one cold-land row.

### TH21 · Atmospheric Heat Management

- **Tier:** STANDARD · **Era:** Space
- **Prerequisites:** [TH17](#th17--supercritical-power-cycles "Supercritical Power Cycles · STANDARD · Space") + [TH18](#th18--deep-cryogenics "Deep Cryogenics · STANDARD · Space") — **cost ×2.5**
- **Unlocks:** ⟨[+10]% [Food] [in all cities]⟩.
- **Notes:** W18 — First step of capstone A.
- **Leads to:** [TH22 Geoengineering Programme](#th22--geoengineering-programme "Geoengineering Programme · STANDARD · Space")

### TH22 · Geoengineering Programme

- **Tier:** STANDARD · **Era:** Space
- **Prerequisites:** [TH21](#th21--atmospheric-heat-management "Atmospheric Heat Management · STANDARD · Space") + [TH16](#th16--heat-pump-networks "Heat Pump Networks · STANDARD · Space") — **cost ×4**
- **Unlocks:** ⟨[+15]% [Food] [in all cities]⟩ — a stabilised climate and reliable harvests (if the fork gains a disaster mechanic, reducing disasters is its natural effect).
- **Notes:** W18 — Capstone A.

### TH05 · Carnot Efficiency

- **Tier:** STANDARD · **Era:** Early Modern
- **Prerequisites:** [TH01](#th01--laws-of-thermodynamics "Laws of Thermodynamics · CORE · Early Modern") + [MA05](Mathematics#ma05--calculus "Calculus · CORE · Early Modern") (Calculus)
- **Unlocks:** ⟨[+1 Production] from every [Engineer]⟩ — the engineer who knows the limit gets closest to it. Knowing the limit gets you closest to it.
- **Leads to:** [TH15 Waste-Heat Recovery](#th15--waste-heat-recovery "Waste-Heat Recovery · STANDARD · Space"), [AE08 Scramjet](Aeronautics#ae08--scramjet "Scramjet · UNCOMMON · Atomic")

### TH08 · Stirling Engine Mastery

- **Tier:** STANDARD · **Era:** Early Modern
- **Prerequisites:** [TH01](#th01--laws-of-thermodynamics "Laws of Thermodynamics · CORE · Early Modern") + [MC08](Mechanics#mc08--steam-engine "Steam Engine · CORE · Early Modern")
- **Unlocks:** **Stirling Works**ⁿ [a grid plant: ⟨Power Plant⟩ (tag); 60/0; requires a **Factory** in this city; +1 Production; burns anything, needs no resource; ⟨Remove [{Power Plant} {non-[Stirling Works]}] [in this city]⟩] — the earliest and weakest plant, fuel-free, holding a city's plant slot until something better is worth the swap. **Strategically vital in [FOSSIL_FUELS_ABSENT](Worked-Example-Worlds#the-no-fossil-fuels-world) worlds.** *Also discoverable through [Mechanics](Mechanics) or [Energy Systems](Energy-Systems).* **Competing Solution** ([§1.2](Competing-Solutions)): the alternative to Internal Combustion Engine ([MC09](Mechanics#mc09--internal-combustion-engine "Internal Combustion Engine · CORE · Modern")), detour margin ×1.5 while Internal Combustion Engine exists in this world; if Internal Combustion Engine is discovered first this is never developed, and if it arrives later this *persists* — it burns anything.
- **Notes:** Less power but universal fuel compatibility.

### TH09 · Caloric Theory

- **Tier:** STANDARD · **Era:** Early Modern
- **Prerequisites:** [MC08](Mechanics#mc08--steam-engine "Steam Engine · CORE · Early Modern") + [O06](Observation#o06--natural-philosophy "Natural Philosophy · CORE · Classical") (Natural Philosophy)
- **Unlocks:** ⟨[+1 Production] from all [Steam Works] buildings⟩ (the engine runs whatever heat is — the bonus Laws of Thermodynamics gives elsewhere); +10% Insight to energy research while held; grants [THERMO_THEORY](Foundational-Questions#understanding-tokens) *if validated*. **[FQ12](Foundational-Questions "FQ12: Nature of Heat"):** resolved by [TH10](#th10--mechanical-equivalent-of-heat "Mechanical Equivalent of Heat · CORE · Early Modern").
- **Notes:** Heat as a weightless fluid — wrong in our world, right in others.
- **Leads to:** [TH10 Mechanical Equivalent of Heat](#th10--mechanical-equivalent-of-heat "Mechanical Equivalent of Heat · CORE · Early Modern"), [TH11 Caloric Storage](#th11--caloric-storage "Caloric Storage · STANDARD · Modern")

### TH10 · Mechanical Equivalent of Heat

- **Tier:** CORE · **Era:** Early Modern
- **Prerequisites:** ([TH01](#th01--laws-of-thermodynamics "Laws of Thermodynamics · CORE · Early Modern") or [TH09](#th09--caloric-theory "Caloric Theory · STANDARD · Early Modern")) + [MA03](Mathematics#ma03--basic-algebra "Basic Algebra · CORE · Classical") (Basic Algebra)
- **Unlocks:** **Joule Laboratory**ⁿ [national wonder; 200/0; +2 Science; on completion ⟨Triggers a [Mechanical Equivalent of Heat] event⟩ and `Reveals` the heat this world has: Turbine Design ([TH03](#th03--turbine-design "Turbine Design · CORE · Modern")) in Kinetic worlds (~70%), the Caloric Reservoir ([TH11](#th11--caloric-storage "Caloric Storage · STANDARD · Modern")) in Caloric worlds (~30%)]. **The decisive experiment for [FQ12](Foundational-Questions "FQ12: Nature of Heat")** — Joule's paddle-wheel and Rumford's cannon: does friction make limitless heat, or is heat a conserved fluid?
- **Notes:** Sometimes the water warms without limit; sometimes the caloric is merely moved.

### TH11 · Caloric Storage

- **Tier:** STANDARD · **Era:** Modern
- **Prerequisites:** [TH09](#th09--caloric-theory "Caloric Theory · STANDARD · Early Modern") (validated) + [CH04](Chemistry#ch04--distillation "Distillation · CORE · Medieval") (Distillation — acids)
- **Unlocks:** **Caloric**ⁿ — a new *stockpiled* resource (heat-fluid; `Stockpiled`, never placed on the map). **Caloric Reservoir**ⁿ [250/1; ⟨Provides [4] [Caloric]⟩; ⟨Remove [Solar Reservoir] [in this city]⟩; ⟨Remove [Heat Exchange] [in this city]⟩ — 4 Caloric a turn and nothing else: a bank, not a factory]; **Solar Reservoir**ⁿ [250/1; ⟨Provides [6] [Caloric]⟩; ⟨Must be on [Desert]⟩; ⟨Caloric Reservoir⟩ (tag); ⟨Remove [{Caloric Reservoir} {non-[Solar Reservoir]}] [in this city]⟩; ⟨Remove [Heat Exchange] [in this city]⟩ — the hot lands bank 6]. (A separate Desert-sited building because no city-terrain conditional exists for `Provides`; its tag makes it match every `[Caloric Reservoir]` filter, since `Building.matchesFilter` matches any exact unique a building has. Either reservoir retires the other, so a desert city banks 6, never 6 and 4.) **Banking Heat**ⁿ — a perpetual process: ⟨Enables conversion of city production to [Caloric]⟩ at **2 Production → 1 Caloric**, ⟨Only available &lt;in cities with a [Caloric Reservoir]>⟩ — which, via its tag, admits the Solar Reservoir too (fork extension, as [CH20](Chemistry#ch20--transmutation-practice "Transmutation Practice · STANDARD · Early Modern")). **Heat Exchange**ⁿ [⟨Costs [40] [Caloric]⟩; +2 Production; +2 Happiness; ⟨[+2 Food, +1 Happiness] in cities on [Snow] tiles⟩; ⟨[+1 Food, +1 Happiness] in cities on [Tundra] tiles⟩ — heat is worth most where there is least of it; ⟨Remove [Caloric Reservoir] [in this city]⟩ — which, via the tag, retires a Solar Reservoir too: a city banks or draws, and can change its mind]. Heat banked in the desert warms the frozen frontier: heat is a real, conserved, storable substance, and here it is also a currency. Only in Caloric worlds. Grants [THERMO_THEORY](Foundational-Questions#understanding-tokens).
- **Notes:** Only in Caloric worlds ([FQ12](Foundational-Questions "FQ12: Nature of Heat")). Bottle the fire, sell it by the barrel.
- **Leads to:** [TH12 Caloric Projection](#th12--caloric-projection "Caloric Projection · STANDARD · Modern"), [ES16 Caloric Engine Plant](Energy-Systems#es16--caloric-engine-plant "Caloric Engine Plant · UNCOMMON · Modern")

### TH12 · Caloric Projection

- **Tier:** STANDARD · **Era:** Modern
- **Prerequisites:** [TH11](#th11--caloric-storage "Caloric Storage · STANDARD · Modern") + WA-any (any military breakthrough)
- **Unlocks:** **Caloric Lance**ⁿ [unit, Siege; cost 150 + ⟨Costs [40] [Caloric]⟩; mv 2; str 25; ranged str 40; range 2; ⟨[+50]% Strength &lt;vs cities>⟩ — armies fielded from banked heat]; **Thermal Ward**ⁿ [⟨Costs [30] [Caloric]⟩; cityStrength +5]. Heat as a munition — no powder, no shot, and every shot drains the treasury of warmth.
- **Notes:** The caloric world's answer to artillery — heat as a munition.

### TH13 · The Weight of the Air

- **Tier:** STANDARD · **Era:** Classical
- **Prerequisites:** [MC07](Mechanics#mc07--heros-aeolipile-early-steam "Hero's Aeolipile (Early Steam) · RARE · Classical") (Hero's Aeolipile) + [O06](Observation#o06--natural-philosophy "Natural Philosophy · CORE · Classical") (Natural Philosophy)
- **Unlocks:** **Condensing Pump**ⁿ [50/1; +1 Happiness; ⟨[+10]% growth [in this city]⟩] — steam condensed in a closed vessel leaves a vacuum, and the air pushes water in behind it: water raised a few metres from any well or stream, for the city's houses and fountains. Every Thermodynamics breakthrough costs ×0.9 for a civilisation that has this (a multiplier, [§1.2](Breakthrough-Tiers#cost-multipliers-world-truth-conditional-thresholds)) — the field it has been exploring longest. Follow-up of the Early Steam chain ([§1.2](Breakthrough-Tiers#rare-gateway-chains)).
- **Notes:** Hero's *Pneumatica* opens, after Strato, by arguing that small vacua exist — the idea Aristotle's *horror vacui* denied, and the one our own history had to wait for Torricelli and Guericke to supply. This is Savery's pump (1698) without the pressure stage that burst its boilers. Savery sold it as *The Miner's Friend*, but its lift was too short for mines; it found its work in houses and gardens.
- **Leads to:** [TH14 Atmospheric Engine](#th14--atmospheric-engine "Atmospheric Engine · STANDARD · Medieval")

### TH14 · Atmospheric Engine

- **Tier:** STANDARD · **Era:** Medieval
- **Prerequisites:** [TH13](#th13--the-weight-of-the-air "The Weight of the Air · STANDARD · Classical") + ([ME02](Metallurgy#me02--bronze-alloy "Bronze Alloy · STANDARD · Ancient") or [ME05](Metallurgy#me05--steel-production "Steel Production · CORE · Classical") — bronze or cast iron for the cylinder) + [MC03](Mechanics#mc03--gearing "Gearing · CORE · Classical") (Gearing — the lever and the beam)
- **Unlocks:** **Engine House**ⁿ [175/1; requires a **Workshop** in this city; ⟨Consumes [1] [Coal]⟩; ⟨[+1 Production] from [Mine] tiles [in this city]⟩; ⟨[+2 Food, +1 Production] [in this city] &lt;in cities without a [Water Mill]>⟩; ⟨Unavailable &lt;after discovering [Steam Engine]>⟩; ⟨[+100]% Production when constructing [Steam Works] buildings [in this city]⟩] — a beam engine that drains deep workings and, where no river turns a wheel, pumps water back over one: a mill away from the river. Stationary, reciprocating and ruinous on fuel, so it burns Coal where Coal is cheap — from a pit, or from a Charcoal Kiln. Makes the Steam Engine ([MC08](Mechanics#mc08--steam-engine "Steam Engine · CORE · Early Modern")) cost ×0.5 (a multiplier, [§1.2](Breakthrough-Tiers#cost-multipliers-world-truth-conditional-thresholds)). **Competing Solution** ([§1.2](Breakthrough-Tiers#cost-multipliers-world-truth-conditional-thresholds)): the alternative to Steam Engine ([MC08](Mechanics#mc08--steam-engine "Steam Engine · CORE · Early Modern")), detour margin ×1.5 while Steam Engine exists in this world; if Steam Engine is discovered first this is never developed, and if it arrives later this is *superseded* — no new Engine Houses, but existing ones keep pumping until converted: a Steam Works in their city goes up twice as fast, reusing the house, beam and pit, and retires them. Converting frees the Coal and gains the Steam Works' power, but gives up the mine and mill yields, so a dry mining town may keep its old engine for a while. Follow-up of the Early Steam chain ([§1.2](Breakthrough-Tiers#rare-gateway-chains)).
- **Notes:** Newcomen's engine (1712) never ran above about one atmosphere: the air did the work, and a piston sealed with leather and a layer of water hid a poor bore, so it needed no machining. It paid only at the pithead, burning coal no one could sell, and in the mid-1700s engines pumped water back over wheels to run mills. Newcomen engines kept working for decades after Watt's arrived, and many were refitted with Watt's condenser rather than replaced.
