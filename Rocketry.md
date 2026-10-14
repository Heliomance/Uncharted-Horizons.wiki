<sub>[Focus Areas](Focus-Areas) · Design document §3</sub>

**Available from:** [CH13](Chemistry#ch13--rocket-propellant "Rocket Propellant · CORE · Modern") (Rocket Propellant)

**16 breakthroughs** — CORE 4 · STANDARD 7 · UNCOMMON 3 · RARE 2 — Modern – Space

**Builds on:** [Construction](Construction) (2) · [Warfare](Warfare) (1) · [Mathematics](Mathematics) (1) · [Textiles & Materials](Textiles-and-Materials) (1) · [Thermodynamics](Thermodynamics) (1) · [Chemistry](Chemistry) (3) · [Optics](Optics) (1) · [Electricity](Electricity) (2) · [Electronics](Electronics) (2) · [Nuclear Physics](Nuclear-Physics) (4) · [Quintessic Physics](Quintessic-Physics) (5) · [Quantum Physics](Quantum-Physics) (1) · [Relativity & Cosmology](Relativity-and-Cosmology) (1) · [Materials Science](Materials-Science) (1)

**Leads into:** [Nuclear Physics](Nuclear-Physics) (1) · [Quintessic Physics](Quintessic-Physics) (1) · [Quantum Physics](Quantum-Physics) (1) · [Relativity & Cosmology](Relativity-and-Cosmology) (2) · [Aeronautics](Aeronautics) (1) · [Space Engineering](Space-Engineering) (3) · [Energy Systems](Energy-Systems) (1)

<sub>The numbers count prerequisite links between this focus and the other. [How to read the tables](Mechanical-Grounding#notation-in-the-unlocks-column).</sub>

**Elemental-world equivalence:** the propulsion breakthroughs below that name nuclear physics ([RK08](#rk08--nuclear-thermal-rocket "Nuclear Thermal Rocket · STANDARD · Space"), [RK10](#rk10--fusion-drive "Fusion Drive · STANDARD · Space"), [RK13](#rk13--orion-nuclear-pulse "Orion Nuclear Pulse · RARE · Space"), [RK14](#rk14--bussard-ramjet "Bussard Ramjet · RARE · Space")) have straight elemental counterparts with identical mechanics, gated by the Quintessic chain (QM-E) instead of NP/ES. The Quintessic Reactor ([QM-E02](Quintessic-Physics#qm-e02--bound-energy-release "Bound-Energy Release · CORE · Atomic")) substitutes for a fission core, the Re-Tempering Reactor ([QM-E05](Quintessic-Physics#qm-e05--re-tempering-reactor "Re-Tempering Reactor · STANDARD · Space")) for a fusion core. Only the names and flavour change: a *Nuclear Thermal Rocket* is a *Quintessic Thermal Rocket*, an *Orion Nuclear Pulse* is an *Alchemical Pulse Drive*, and so on. The [HIGH_ENERGY_PHYSICS](Foundational-Questions#the-deep-physics-tokens-symmetry-principle) token resolves the prerequisite in either kind of world.

## Overview

| ID | Breakthrough | Tier | Era | Prerequisites |
|---|---|---|---|---|
| [RK02](#rk02--liquid-fuel-rocket) | Liquid Fuel Rocket | CORE | Modern | [CH13](Chemistry#ch13--rocket-propellant "Rocket Propellant · CORE · Modern") (Rocket Propellant — solid-fuel rockets) + [TH01](Thermodynamics#th01--laws-of-thermodynamics "Laws of Thermodynamics · CORE · Early Modern") + ([CH09](Chemistry#ch09--petrochemistry "Petrochemistry · STANDARD · Modern") or [CH09-W](Chemistry#ch09-w--bio-organic-synthesis "Bio-Organic Synthesis · STANDARD · Modern")) |
| [RK03](#rk03--multi-stage-rocket) | Multi-Stage Rocket | CORE | Atomic | [RK02](#rk02--liquid-fuel-rocket "Liquid Fuel Rocket · CORE · Modern") |
| [RK04](#rk04--orbital-mechanics) | Orbital Mechanics | CORE | Atomic | [RK03](#rk03--multi-stage-rocket "Multi-Stage Rocket · CORE · Atomic") + [MA05](Mathematics#ma05--calculus "Calculus · CORE · Early Modern") + [RC01](Relativity-and-Cosmology#rc01--special-relativity "Special Relativity · CORE · Modern") |
| [RK05](#rk05--satellite-technology) | Satellite Technology | CORE | Atomic | [RK03](#rk03--multi-stage-rocket "Multi-Stage Rocket · CORE · Atomic") + [EN03](Electronics#en03--integrated-circuit "Integrated Circuit · CORE · Atomic") |
| [RK06](#rk06--space-station) | Space Station | STANDARD | Space | [RK03](#rk03--multi-stage-rocket "Multi-Stage Rocket · CORE · Atomic") + [CO15](Construction#co15--orbital-construction "Orbital Construction · STANDARD · Space") (Orbital Construction) |
| [RK07](#rk07--reusable-launch-vehicle) | Reusable Launch Vehicle | STANDARD | Space | [RK03](#rk03--multi-stage-rocket "Multi-Stage Rocket · CORE · Atomic") + [MS01](Materials-Science#ms01--composite-materials "Composite Materials · CORE · Atomic") (Composites) |
| [RK08](#rk08--nuclear-thermal-rocket) | Nuclear Thermal Rocket | STANDARD | Space | [RK02](#rk02--liquid-fuel-rocket "Liquid Fuel Rocket · CORE · Modern") + [HIGH_ENERGY_PHYSICS](Foundational-Questions#the-deep-physics-tokens-symmetry-principle) ([NP03](Nuclear-Physics#np03--nuclear-fission "Nuclear Fission · CORE · Atomic") Fission, or [QM-E02](Quintessic-Physics#qm-e02--bound-energy-release "Bound-Energy Release · CORE · Atomic") Quintessic Reactor) |
| [RK09](#rk09--ion-drive) | Ion Drive | STANDARD | Space | [RK02](#rk02--liquid-fuel-rocket "Liquid Fuel Rocket · CORE · Modern") + [EL06](Electricity#el06--electric-generator "Electric Generator · CORE · Modern") (Electric Generator — the motor) + ([QP03](Quantum-Physics#qp03--quantum-electrodynamics "Quantum Electrodynamics · CORE · Atomic") Quantum Electrodynamics, or [QM-E15](Quintessic-Physics#qm-e15--aetheric-electrodynamics-fire-flow-dynamics "Aetheric Electrodynamics (Fire-Flow Dynamics) · STANDARD · Atomic") Aetheric Electrodynamics) |
| [RK10](#rk10--fusion-drive) | Fusion Drive | STANDARD | Space | [RK02](#rk02--liquid-fuel-rocket "Liquid Fuel Rocket · CORE · Modern") + ([NP04](Nuclear-Physics#np04--nuclear-fusion "Nuclear Fusion · STANDARD · Atomic") Fusion or [QM-E05](Quintessic-Physics#qm-e05--re-tempering-reactor "Re-Tempering Reactor · STANDARD · Space") Re-Tempering Reactor) |
| [RK11](#rk11--solar-sail) | Solar Sail | UNCOMMON | Space | [RK04](#rk04--orbital-mechanics "Orbital Mechanics · CORE · Atomic") + [OP07](Optics#op07--laser "Laser · CORE · Atomic") (Laser) |
| [RK12](#rk12--space-elevator) | Space Elevator | UNCOMMON | Space | [TX08](Textiles-and-Materials#tx08--carbon-fiber "Carbon Fiber · CORE · Atomic") (Carbon Fiber) + [CO15](Construction#co15--orbital-construction "Orbital Construction · STANDARD · Space") |
| [RK13](#rk13--orion-nuclear-pulse) | Orion Nuclear Pulse | RARE | Space | [RK02](#rk02--liquid-fuel-rocket "Liquid Fuel Rocket · CORE · Modern") + ([NP05](Nuclear-Physics#np05--nuclear-weapons "Nuclear Weapons · STANDARD · Atomic") Nuclear Weapons, or [QM-E20](Quintessic-Physics#qm-e20--quintessic-warhead "Quintessic Warhead · STANDARD · Atomic") Quintessic Warhead) |
| [RK14](#rk14--bussard-ramjet) | Bussard Ramjet | RARE | Space | [RK09](#rk09--ion-drive "Ion Drive · STANDARD · Space") + ([NP04](Nuclear-Physics#np04--nuclear-fusion "Nuclear Fusion · STANDARD · Atomic") Fusion or [QM-E05](Quintessic-Physics#qm-e05--re-tempering-reactor "Re-Tempering Reactor · STANDARD · Space") Re-Tempering Reactor) |
| [RK15](#rk15--mass-driver) | Mass Driver | UNCOMMON | Space | ([WA19](Warfare#wa19--railgun-concept "Railgun Concept · RARE · Modern") (Railgun) or [EL11](Electricity#el11--superconductivity "Superconductivity · STANDARD · Atomic")) + [RK04](#rk04--orbital-mechanics "Orbital Mechanics · CORE · Atomic") |
| [RK16](#rk16--satellite-communications) | Satellite Communications | STANDARD | Atomic | [RK05](#rk05--satellite-technology "Satellite Technology · CORE · Atomic") + [EN11](Electronics#en11--radio "Radio · STANDARD · Modern") |
| [RK17](#rk17--reconnaissance-satellites) | Reconnaissance Satellites | STANDARD | Space | [RK05](#rk05--satellite-technology "Satellite Technology · CORE · Atomic") (Satellite Technology) + [RK07](#rk07--reusable-launch-vehicle "Reusable Launch Vehicle · STANDARD · Space") (Reusable Launch Vehicle) |

## Prerequisite map

```mermaid
flowchart LR
  n_RK02["RK02 Liquid Fuel Rocket"]:::CORE
  n_RK03["RK03 Multi-Stage Rocket"]:::CORE
  n_RK04["RK04 Orbital Mechanics"]:::CORE
  n_RK11["RK11 Solar Sail"]:::UNCOMMON
  n_RK15["RK15 Mass Driver"]:::UNCOMMON
  n_RK05["RK05 Satellite Technology"]:::CORE
  n_RK16["RK16 Satellite Communications"]:::STANDARD
  n_RK17["RK17 Reconnaissance Satellites"]:::STANDARD
  n_RK06["RK06 Space Station"]:::STANDARD
  n_RK07["RK07 Reusable Launch Vehicle"]:::STANDARD
  n_RK08["RK08 Nuclear Thermal Rocket"]:::STANDARD
  n_RK09["RK09 Ion Drive"]:::STANDARD
  n_RK14["RK14 Bussard Ramjet"]:::RARE
  n_RK10["RK10 Fusion Drive"]:::STANDARD
  n_RK13["RK13 Orion Nuclear Pulse"]:::RARE
  n_RK12["RK12 Space Elevator"]:::UNCOMMON
  n_RK02 --> n_RK03
  n_RK03 --> n_RK04
  n_RK03 --> n_RK05
  n_RK03 --> n_RK06
  n_RK03 --> n_RK07
  n_RK02 --> n_RK08
  n_RK02 --> n_RK09
  n_RK02 --> n_RK10
  n_RK04 --> n_RK11
  n_RK02 --> n_RK13
  n_RK09 --> n_RK14
  n_RK04 --> n_RK15
  n_RK05 --> n_RK16
  n_RK05 --> n_RK17
  n_RK07 --> n_RK17
  classDef CORE fill:#dbeafe,stroke:#1d4ed8,color:#0b1b3b
  classDef STANDARD fill:#f1f5f9,stroke:#64748b,color:#0f172a
  classDef UNCOMMON fill:#dcfce7,stroke:#15803d,color:#052e16
  classDef RARE fill:#fef3c7,stroke:#b45309,color:#3b2005
  classDef UNIQUE fill:#fae8ff,stroke:#a21caf,color:#3b0a3f
```

<sub>Prerequisites within this focus. Box colour is the tier (blue CORE, grey STANDARD, green UNCOMMON, amber RARE, purple UNIQUE); dotted arrows are alternatives (“or”); a line can pass behind another box, so follow it from its start. 14 of these 16 breakthroughs also need breakthroughs from other foci, which the overview above lists.</sub>

## Breakthroughs

### RK02 · Liquid Fuel Rocket

- **Tier:** CORE · **Era:** Modern
- **Prerequisites:** [CH13](Chemistry#ch13--rocket-propellant "Rocket Propellant · CORE · Modern") (Rocket Propellant — solid-fuel rockets) + [TH01](Thermodynamics#th01--laws-of-thermodynamics "Laws of Thermodynamics · CORE · Early Modern") + ([CH09](Chemistry#ch09--petrochemistry "Petrochemistry · STANDARD · Modern") or [CH09-W](Chemistry#ch09-w--bio-organic-synthesis "Bio-Organic Synthesis · STANDARD · Modern"))
- **Unlocks:** **Guided Missile** (unit; moved here from Solid Fuel Rocket in [§7](Base-Game-Object-Assignments) — guidance is what liquid fuel makes possible). Prerequisite for the space programme ([RK03](#rk03--multi-stage-rocket "Multi-Stage Rocket · CORE · Atomic")).
- **Notes:** Bio-ethanol or plant-derived fuels work for rocketry — less efficient but viable.
- **Leads to:** [NP-F03 Fission Fragment Propulsion](Nuclear-Physics#np-f03--fission-fragment-propulsion "Fission Fragment Propulsion · STANDARD · Space"), [RK03 Multi-Stage Rocket](#rk03--multi-stage-rocket "Multi-Stage Rocket · CORE · Atomic"), [RK08 Nuclear Thermal Rocket](#rk08--nuclear-thermal-rocket "Nuclear Thermal Rocket · STANDARD · Space"), [RK09 Ion Drive](#rk09--ion-drive "Ion Drive · STANDARD · Space"), [RK10 Fusion Drive](#rk10--fusion-drive "Fusion Drive · STANDARD · Space"), [RK13 Orion Nuclear Pulse](#rk13--orion-nuclear-pulse "Orion Nuclear Pulse · RARE · Space")

### RK03 · Multi-Stage Rocket

- **Tier:** CORE · **Era:** Atomic
- **Prerequisites:** [RK02](#rk02--liquid-fuel-rocket "Liquid Fuel Rocket · CORE · Modern")
- **Unlocks:** **SS Booster** (spaceship part, up to three — canonical, requires **Aluminum**); ⟨Triggers a [First Orbit] event⟩ on discovery (`Events.json` — the space race begins, and everyone hears it).
- **Leads to:** [RK04 Orbital Mechanics](#rk04--orbital-mechanics "Orbital Mechanics · CORE · Atomic"), [RK05 Satellite Technology](#rk05--satellite-technology "Satellite Technology · CORE · Atomic"), [RK06 Space Station](#rk06--space-station "Space Station · STANDARD · Space"), [RK07 Reusable Launch Vehicle](#rk07--reusable-launch-vehicle "Reusable Launch Vehicle · STANDARD · Space"), [SE02 Orbital Assembly](Space-Engineering#se02--orbital-assembly "Orbital Assembly · STANDARD · Space")

### RK04 · Orbital Mechanics

- **Tier:** CORE · **Era:** Atomic
- **Prerequisites:** [RK03](#rk03--multi-stage-rocket "Multi-Stage Rocket · CORE · Atomic") + [MA05](Mathematics#ma05--calculus "Calculus · CORE · Early Modern") + [RC01](Relativity-and-Cosmology#rc01--special-relativity "Special Relativity · CORE · Modern")
- **Unlocks:** **Apollo Program** (national wonder — the canonical enabler of spaceship parts); **Space Agency**ⁿ [250/1; +2 Gold]. ⟨[+10]% Production when constructing [SS Booster] units [in all cities] &lt;for every [min([Researched [Propulsion] Technologies], 3)]>⟩ — the Boosters are the ship's sub-light stages, so they draw on its propulsion: +10% for each breakthrough tagged ⟨Propulsion⟩ that the civilisation knows, up to three.
- **Leads to:** [RK11 Solar Sail](#rk11--solar-sail "Solar Sail · UNCOMMON · Space"), [RK15 Mass Driver](#rk15--mass-driver "Mass Driver · UNCOMMON · Space")

### RK05 · Satellite Technology

- **Tier:** CORE · **Era:** Atomic
- **Prerequisites:** [RK03](#rk03--multi-stage-rocket "Multi-Stage Rocket · CORE · Atomic") + [EN03](Electronics#en03--integrated-circuit "Integrated Circuit · CORE · Atomic")
- **Unlocks:** **Hubble Space Telescope** (world wonder — two free Great Scientists, +25% to spaceship parts in its city, a free Spaceship Factory); **SS Cockpit** (spaceship part); ⟨Reveals the entire map⟩ (the canonical Satellites unique); ⟨[+25]% spy effectiveness [in all cities]⟩ (`<when espionage is enabled>` — spy satellites).
- **Leads to:** [QM-E19 Celestial Current Survey](Quintessic-Physics#qm-e19--celestial-current-survey "Celestial Current Survey · STANDARD · Space"), [RC05 Dark Matter Identification](Relativity-and-Cosmology#rc05--dark-matter-identification "Dark Matter Identification · STANDARD · Space"), [RC06 Dark Energy Understanding](Relativity-and-Cosmology#rc06--dark-energy-understanding "Dark Energy Understanding · STANDARD · Space"), [RK16 Satellite Communications](#rk16--satellite-communications "Satellite Communications · STANDARD · Atomic"), [RK17 Reconnaissance Satellites](#rk17--reconnaissance-satellites "Reconnaissance Satellites · STANDARD · Space"), [SE13 Planetary Defense](Space-Engineering#se13--planetary-defense "Planetary Defense · STANDARD · Space"), [ES11 Beamed Power](Energy-Systems#es11--beamed-power "Beamed Power · UNCOMMON · Space")

### RK06 · Space Station

- **Tier:** STANDARD · **Era:** Space
- **Prerequisites:** [RK03](#rk03--multi-stage-rocket "Multi-Stage Rocket · CORE · Atomic") + [CO15](Construction#co15--orbital-construction "Orbital Construction · STANDARD · Space") (Orbital Construction)
- **Unlocks:** ⟨[+2 Gold] from all [Spaceship Factory] buildings⟩ — orbit pays. **Space Station**ⁿ [world wonder; 1500; +8 Science, +4 Gold; ⟨[+10]% [Science] [in all cities]⟩] — research in zero gravity, and tourists paying for the view.
- **Notes:** Managed from Earth.

### RK07 · Reusable Launch Vehicle

- **Tier:** STANDARD · **Era:** Space
- **Prerequisites:** [RK03](#rk03--multi-stage-rocket "Multi-Stage Rocket · CORE · Atomic") + [MS01](Materials-Science#ms01--composite-materials "Composite Materials · CORE · Atomic") (Composites)
- **Unlocks:** **Space Port**ⁿ [1000/3; ⟨Can only be built &lt;in [Capital] cities>⟩; ⟨Destroyed when the city is captured⟩; ⟨Launch Complex⟩ (tag); ⟨Remove [{Launch Complex} {non-[Space Port]}] [in this city]⟩; ⟨[+25]% Production when constructing [Spaceship part] units [in all cities] &lt;if [Space Elevator] is not constructed>⟩] — routine launch from the capital, where every part must go to be launched; the first of the capital's launch complexes, each replacing the last.
- **Leads to:** [RK17 Reconnaissance Satellites](#rk17--reconnaissance-satellites "Reconnaissance Satellites · STANDARD · Space"), [QM-E23 Current Sail](Aeronautics#qm-e23--current-sail "Current Sail · STANDARD · Space"), [SE09 Advanced Solar Power](Space-Engineering#se09--advanced-solar-power "Advanced Solar Power · UNCOMMON · Space")

### RK08 · Nuclear Thermal Rocket

- **Tier:** STANDARD · **Era:** Space
- **Prerequisites:** [RK02](#rk02--liquid-fuel-rocket "Liquid Fuel Rocket · CORE · Modern") + [HIGH_ENERGY_PHYSICS](Foundational-Questions#the-deep-physics-tokens-symmetry-principle) ([NP03](Nuclear-Physics#np03--nuclear-fission "Nuclear Fission · CORE · Atomic") Fission, or [QM-E02](Quintessic-Physics#qm-e02--bound-energy-release "Bound-Energy Release · CORE · Atomic") Quintessic Reactor)
- **Unlocks:** ⟨Propulsion⟩ (tag), counted toward the Boosters' propulsion by Orbital Mechanics ([RK04](#rk04--orbital-mechanics "Orbital Mechanics · CORE · Atomic")): nuclear-thermal upper stages. In elemental worlds, where nothing is nuclear, it is named for its reactor as that world's science understands it: Quintessic Thermal Rocket (Substance) / Overcycle Thermal Rocket (Process). (The earlier "Deep Space Probe" is gone: Unciv has no probes.)

### RK09 · Ion Drive

- **Tier:** STANDARD · **Era:** Space
- **Prerequisites:** [RK02](#rk02--liquid-fuel-rocket "Liquid Fuel Rocket · CORE · Modern") + [EL06](Electricity#el06--electric-generator "Electric Generator · CORE · Modern") (Electric Generator — the motor) + ([QP03](Quantum-Physics#qp03--quantum-electrodynamics "Quantum Electrodynamics · CORE · Atomic") Quantum Electrodynamics, or [QM-E15](Quintessic-Physics#qm-e15--aetheric-electrodynamics-fire-flow-dynamics "Aetheric Electrodynamics (Fire-Flow Dynamics) · STANDARD · Atomic") Aetheric Electrodynamics)
- **Unlocks:** ⟨Propulsion⟩ (tag), counted toward the Boosters' propulsion by Orbital Mechanics ([RK04](#rk04--orbital-mechanics "Orbital Mechanics · CORE · Atomic")); prerequisite for Asteroid Prospecting ([MI12](Mining#mi12--asteroid-prospecting "Asteroid Prospecting · STANDARD · Space")). (Probe range has no Unciv mechanism.)
- **Leads to:** [RK14 Bussard Ramjet](#rk14--bussard-ramjet "Bussard Ramjet · RARE · Space")

### RK10 · Fusion Drive

- **Tier:** STANDARD · **Era:** Space
- **Prerequisites:** [RK02](#rk02--liquid-fuel-rocket "Liquid Fuel Rocket · CORE · Modern") + ([NP04](Nuclear-Physics#np04--nuclear-fusion "Nuclear Fusion · STANDARD · Atomic") Fusion or [QM-E05](Quintessic-Physics#qm-e05--re-tempering-reactor "Re-Tempering Reactor · STANDARD · Space") Re-Tempering Reactor)
- **Unlocks:** ⟨Propulsion⟩ (tag), counted toward the Boosters' propulsion by Orbital Mechanics ([RK04](#rk04--orbital-mechanics "Orbital Mechanics · CORE · Atomic")) — the fastest drive. The atomic route requires Nuclear Fusion ([NP04](Nuclear-Physics#np04--nuclear-fusion "Nuclear Fusion · STANDARD · Atomic")), so it is unavailable in FQ2-Impossible worlds; the elemental route runs on the Re-Tempering Reactor ([QM-E05](Quintessic-Physics#qm-e05--re-tempering-reactor "Re-Tempering Reactor · STANDARD · Space")).

### RK11 · Solar Sail

- **Tier:** UNCOMMON · **Era:** Space
- **Prerequisites:** [RK04](#rk04--orbital-mechanics "Orbital Mechanics · CORE · Atomic") + [OP07](Optics#op07--laser "Laser · CORE · Atomic") (Laser)
- **Unlocks:** ⟨Propulsion⟩ (tag), counted toward the Boosters' propulsion by Orbital Mechanics ([RK04](#rk04--orbital-mechanics "Orbital Mechanics · CORE · Atomic")) — free propulsion from sunlight and the laser. The parallel of the Current Sail ([QM-E23](Aeronautics#qm-e23--current-sail "Current Sail · STANDARD · Space")).

### RK12 · Space Elevator

- **Tier:** UNCOMMON · **Era:** Space
- **Prerequisites:** [TX08](Textiles-and-Materials#tx08--carbon-fiber "Carbon Fiber · CORE · Atomic") (Carbon Fiber) + [CO15](Construction#co15--orbital-construction "Orbital Construction · STANDARD · Space")
- **Unlocks:** ⟨[+25]% Production when constructing [Launch Complex] buildings [in all cities]⟩ — the tether's materials serve every launch site. **Space Elevator**ⁿ [world wonder; 1500; +5 Production; ⟨Can only be built &lt;in [Capital] cities>⟩; ⟨Remove [Launch Complex] [in this city]⟩; ⟨[+50]% Production when constructing [Spaceship part] units [in all cities]⟩ — it retires the capital's launch complex, and while a civilisation holds it (built or captured) every complex's bonus lapses] — the end of launch costs, for one city in the world.

### RK13 · Orion Nuclear Pulse

- **Tier:** RARE · **Era:** Space
- **Prerequisites:** [RK02](#rk02--liquid-fuel-rocket "Liquid Fuel Rocket · CORE · Modern") + ([NP05](Nuclear-Physics#np05--nuclear-weapons "Nuclear Weapons · STANDARD · Atomic") Nuclear Weapons, or [QM-E20](Quintessic-Physics#qm-e20--quintessic-warhead "Quintessic Warhead · STANDARD · Atomic") Quintessic Warhead)
- **Unlocks:** ⟨Propulsion⟩ (tag), counted toward the Boosters' propulsion by Orbital Mechanics ([RK04](#rk04--orbital-mechanics "Orbital Mechanics · CORE · Atomic")); ⟨[-1 Happiness] [in all cities]⟩ — a drive made of bombs, and everyone knows it. In elemental worlds: Orion Quintessic Pulse (Substance) / Orion Overcycle Pulse (Process). RARE.

### RK14 · Bussard Ramjet

- **Tier:** RARE · **Era:** Space
- **Prerequisites:** [RK09](#rk09--ion-drive "Ion Drive · STANDARD · Space") + ([NP04](Nuclear-Physics#np04--nuclear-fusion "Nuclear Fusion · STANDARD · Atomic") Fusion or [QM-E05](Quintessic-Physics#qm-e05--re-tempering-reactor "Re-Tempering Reactor · STANDARD · Space") Re-Tempering Reactor)
- **Unlocks:** ⟨Propulsion⟩ (tag), counted toward the Boosters' propulsion by Orbital Mechanics ([RK04](#rk04--orbital-mechanics "Orbital Mechanics · CORE · Atomic")) — a ramjet that gathers its fuel between the stars. The atomic route requires Nuclear Fusion; the elemental route the Re-Tempering Reactor. RARE.

### RK15 · Mass Driver

- **Tier:** UNCOMMON · **Era:** Space
- **Prerequisites:** ([WA19](Warfare#wa19--railgun-concept "Railgun Concept · RARE · Modern") (Railgun) or [EL11](Electricity#el11--superconductivity "Superconductivity · STANDARD · Atomic")) + [RK04](#rk04--orbital-mechanics "Orbital Mechanics · CORE · Atomic")
- **Unlocks:** **Mass Driver**ⁿ [1500/3; ⟨Can only be built &lt;in [Capital] cities>⟩; ⟨Destroyed when the city is captured⟩; ⟨Launch Complex⟩ (tag); ⟨Remove [{Launch Complex} {non-[Mass Driver]}] [in this city]⟩; ⟨[+33]% Production when constructing [Spaceship part] units [in all cities] &lt;if [Space Elevator] is not constructed>⟩] — cargo thrown to orbit by electromagnetism.

### RK16 · Satellite Communications

- **Tier:** STANDARD · **Era:** Atomic
- **Prerequisites:** [RK05](#rk05--satellite-technology "Satellite Technology · CORE · Atomic") + [EN11](Electronics#en11--radio "Radio · STANDARD · Modern")
- **Unlocks:** ⟨[+2 Gold] from each Trade Route⟩; ⟨Resting point for Influence with City-States is increased by [5]⟩ — no distance on a satellite link. The atomic twin of Aether Telegraphy ([QM-E18](Quintessic-Physics#qm-e18--aether-telegraphy-flow-signalling "Aether Telegraphy (Flow Signalling) · STANDARD · Atomic")); prerequisite for Quantum Communication ([QP14](Quantum-Physics#qp14--quantum-communication "Quantum Communication · STANDARD · Space")).
- **Notes:** Relocated from the former Communications focus.
- **Leads to:** [QP14 Quantum Communication](Quantum-Physics#qp14--quantum-communication "Quantum Communication · STANDARD · Space")

### RK17 · Reconnaissance Satellites

- **Tier:** STANDARD · **Era:** Space
- **Prerequisites:** [RK05](#rk05--satellite-technology "Satellite Technology · CORE · Atomic") (Satellite Technology) + [RK07](#rk07--reusable-launch-vehicle "Reusable Launch Vehicle · STANDARD · Space") (Reusable Launch Vehicle)
- **Unlocks:** **Spy Satellite**ⁿ [unit; its own unit type, Satellite, so no ordinary detector filter matches it; statistics set at spec — high movement and good sight; ⟨Ignores terrain cost⟩; ⟨May travel on Water tiles without embarking⟩; ⟨Can pass through impassable tiles⟩; ⟨May enter foreign tiles without open borders⟩; ⟨Cannot attack⟩; ⟨Invisible to others⟩; ⟨Limited to [2] per Civilization⟩; *orbital* (fork engine work: occupies no tile slot, cannot block, be captured or be attacked)]. An endgame scout that gives sight where nothing else can — and since paradrops land only on visible tiles, satellite first, then the drop. Optics' orbital tracking (detectors with ⟨Can see invisible [Satellite] units⟩) belongs to Optics' Space-era pool (deferred).
- **Notes:** W18 (Rocketry, settled) — the one new row; ship-focus prices stay as they are.
