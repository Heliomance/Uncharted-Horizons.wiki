<sub>[Focus Areas](Focus-Areas) · Design document §3</sub>

**Available from:** [O06](Observation#o06--natural-philosophy "Natural Philosophy · CORE · Classical") (Natural Philosophy) + [CH04](Chemistry#ch04--distillation "Distillation · CORE · Medieval") (Distillation — acids)

**11 breakthroughs** — CORE 4 · STANDARD 4 · UNCOMMON 1 · RARE 2 — Classical – Atomic

**Builds on:** [Observation](Observation) (1) · [Social Organization](Social-Organization) (1) · [Metallurgy](Metallurgy) (2) · [Construction](Construction) (1) · [Mathematics](Mathematics) (2) · [Mechanics](Mechanics) (1) · [Thermodynamics](Thermodynamics) (2) · [Chemistry](Chemistry) (3) · [Materials Science](Materials-Science) (1)

**Leads into:** [Metallurgy](Metallurgy) (1) · [Warfare](Warfare) (1) · [Water Management](Water-Management) (1) · [Thermodynamics](Thermodynamics) (1) · [Electronics](Electronics) (3) · [Computing](Computing) (2) · [Nuclear Physics](Nuclear-Physics) (5) · [Quintessic Physics](Quintessic-Physics) (4) · [Quantum Physics](Quantum-Physics) (3) · [Relativity & Cosmology](Relativity-and-Cosmology) (2) · [Rocketry](Rocketry) (2) · [Aeronautics](Aeronautics) (3) · [Energy Systems](Energy-Systems) (4)

<sub>The numbers count prerequisite links between this focus and the other. [How to read the tables](Mechanical-Grounding#notation-in-the-unlocks-column).</sub>

**Theory-agnostic:** electricity is a *phenomenon* — amber sparks, piles produce current, coils turn shafts — so the whole EL chain works identically in every world. What differs is the *account*: an atomic world explains current as electron flow; an elemental world treats it as a manifestation of a fundamental element or phase (a "fluid" or an aspect of the fire/metal phases), and unifies it with the rest of physics through Aetheric/Great-Harmony Field Theory ([QM-E04](Quintessic-Physics#qm-e04--unified-field-theory-elemental "Unified Field Theory (Elemental) · CORE · Atomic")) rather than atomic electromagnetism. No EL breakthrough requires atomic theory; [EL03](#el03--electromagnetism "Electromagnetism · CORE · Early Modern") (Electromagnetism) is the empirical field theory and stands in both kinds of world. Downstream nodes that need the *deep* unification read the [HIGH_ENERGY_PHYSICS](Foundational-Questions#the-deep-physics-tokens-symmetry-principle) token.

## Overview

| ID | Breakthrough | Tier | Era | Prerequisites |
|---|---|---|---|---|
| [EL02](#el02--voltaic-pile-battery) | Voltaic Pile (Battery) | CORE | Early Modern | [O06](Observation#o06--natural-philosophy "Natural Philosophy · CORE · Classical") (Natural Philosophy) + [CH04](Chemistry#ch04--distillation "Distillation · CORE · Medieval") (Distillation — acids) + [ME01](Metallurgy#me01--copper-working "Copper Working · CORE · Primitive") |
| [EL03](#el03--electromagnetism) | Electromagnetism | CORE | Early Modern | [EL02](#el02--voltaic-pile-battery "Voltaic Pile (Battery) · CORE · Early Modern") + [MA05](Mathematics#ma05--calculus "Calculus · CORE · Early Modern") (Calculus) |
| [EL04](#el04--telegraph) | Telegraph | STANDARD | Early Modern | [EL02](#el02--voltaic-pile-battery "Voltaic Pile (Battery) · CORE · Early Modern") + [SO04](Social-Organization#so04--writing "Writing · CORE · Ancient") (Writing) |
| [EL06](#el06--electric-generator) | Electric Generator | CORE | Modern | [EL03](#el03--electromagnetism "Electromagnetism · CORE · Early Modern") + [TH03](Thermodynamics#th03--turbine-design "Turbine Design · CORE · Modern") (Turbine) |
| [EL07](#el07--power-grid) | Power Grid | CORE | Modern | [EL06](#el06--electric-generator "Electric Generator · CORE · Modern") + [CO10](Construction#co10--iron-frame-construction "Iron-Frame Construction · CORE · Early Modern") (Iron-Frame Construction) |
| [EL08](#el08--baghdad-battery) | Baghdad Battery | RARE | Classical | [CH01](Chemistry#ch01--alchemy "Alchemy · CORE · Classical") (Alchemy) + [ME01](Metallurgy#me01--copper-working "Copper Working · CORE · Primitive") |
| [EL09](#el09--wireless-transmission) | Wireless Transmission | STANDARD | Modern | [EL03](#el03--electromagnetism "Electromagnetism · CORE · Early Modern") + [MA05](Mathematics#ma05--calculus "Calculus · CORE · Early Modern") (Calculus) + [MC10](Mechanics#mc10--precision-machining "Precision Machining · CORE · Early Modern") (Precision Machining) |
| [EL10](#el10--piezoelectricity) | Piezoelectricity | UNCOMMON | Modern | [EL03](#el03--electromagnetism "Electromagnetism · CORE · Early Modern") + [CH06](Chemistry#ch06--periodic-table "Periodic Table · CORE · Modern") (Periodic Table — crystallography) |
| [EL11](#el11--superconductivity) | Superconductivity | STANDARD | Atomic | [TH02](Thermodynamics#th02--refrigeration "Refrigeration · STANDARD · Modern") (Refrigeration — cryogenics) + [EL03](#el03--electromagnetism "Electromagnetism · CORE · Early Modern") |
| [EL12](#el12--room-temperature-superconductor) | Room Temperature Superconductor | RARE | Atomic | [EL11](#el11--superconductivity "Superconductivity · STANDARD · Atomic") + [MS02](Materials-Science#ms02--nanotechnology--fine-structuring "Nanotechnology / Fine Structuring · CORE · Atomic") (Nanotechnology) |
| [EL14](#el14--direct-current-stations) | Direct-Current Stations | STANDARD | Modern | [EL06](#el06--electric-generator "Electric Generator · CORE · Modern") (Electric Generator) + [EL02](#el02--voltaic-pile-battery "Voltaic Pile (Battery) · CORE · Early Modern") (Voltaic Pile) |

## Prerequisite map

```mermaid
flowchart LR
  n_EL02["EL02 Voltaic Pile (Battery)"]:::CORE
  n_EL03["EL03 Electromagnetism"]:::CORE
  n_EL06["EL06 Electric Generator"]:::CORE
  n_EL07["EL07 Power Grid"]:::CORE
  n_EL14["EL14 Direct-Current Stations"]:::STANDARD
  n_EL09["EL09 Wireless Transmission"]:::STANDARD
  n_EL10["EL10 Piezoelectricity"]:::UNCOMMON
  n_EL11["EL11 Superconductivity"]:::STANDARD
  n_EL12["EL12 Room Temperature Superconductor"]:::RARE
  n_EL04["EL04 Telegraph"]:::STANDARD
  n_EL08["EL08 Baghdad Battery"]:::RARE
  n_EL02 --> n_EL03
  n_EL02 --> n_EL04
  n_EL03 --> n_EL06
  n_EL06 --> n_EL07
  n_EL03 --> n_EL09
  n_EL03 --> n_EL10
  n_EL03 --> n_EL11
  n_EL11 --> n_EL12
  n_EL06 --> n_EL14
  n_EL02 --> n_EL14
  classDef CORE fill:#dbeafe,stroke:#1d4ed8,color:#0b1b3b
  classDef STANDARD fill:#f1f5f9,stroke:#64748b,color:#0f172a
  classDef UNCOMMON fill:#dcfce7,stroke:#15803d,color:#052e16
  classDef RARE fill:#fef3c7,stroke:#b45309,color:#3b2005
  classDef UNIQUE fill:#fae8ff,stroke:#a21caf,color:#3b0a3f
```

<sub>Prerequisites within this focus. Box colour is the tier (blue CORE, grey STANDARD, green UNCOMMON, amber RARE, purple UNIQUE); dotted arrows are alternatives (“or”); a line can pass behind another box, so follow it from its start. 10 of these 11 breakthroughs also need breakthroughs from other foci, which the overview above lists.</sub>

## Breakthroughs

### EL02 · Voltaic Pile (Battery)

- **Tier:** CORE · **Era:** Early Modern
- **Prerequisites:** [O06](Observation#o06--natural-philosophy "Natural Philosophy · CORE · Classical") (Natural Philosophy) + [CH04](Chemistry#ch04--distillation "Distillation · CORE · Medieval") (Distillation — acids) + [ME01](Metallurgy#me01--copper-working "Copper Working · CORE · Primitive")
- **Unlocks:** ⟨[+1 Gold] from [Silver] tiles [in all cities]⟩; ⟨[+1 Gold] from [Gold Ore] tiles [in all cities]⟩ — electroplating makes precious metal go further; ⟨[+1 Gold] from [Luxury resource] tiles [in all cities]⟩ — every luxury dressed in gold (Electrochemistry, merged here in v3.99: Davy's electrolysis was the pile put to work). Prerequisite for the Telegraph ([EL04](#el04--telegraph "Telegraph · STANDARD · Early Modern")), Cold Fusion ([NP10](Nuclear-Physics#np10--cold-fusion "Cold Fusion · RARE · Atomic")) and Electric Aviation ([AE11](Aeronautics#ae11--electric-aviation "Electric Aviation · UNCOMMON · Atomic")). ⟨[+1 Culture] from all [Museum] buildings⟩ — galvanic demonstrations draw the crowds: Galvani's frogs and Volta's pile were one line of experiment (Static Electricity, merged here in v3.105). Foundation of electrical science.
- **Leads to:** [EL03 Electromagnetism](#el03--electromagnetism "Electromagnetism · CORE · Early Modern"), [EL04 Telegraph](#el04--telegraph "Telegraph · STANDARD · Early Modern"), [EL14 Direct-Current Stations](#el14--direct-current-stations "Direct-Current Stations · STANDARD · Modern"), [NP10 Cold Fusion](Nuclear-Physics#np10--cold-fusion "Cold Fusion · RARE · Atomic"), [AE11 Electric Aviation](Aeronautics#ae11--electric-aviation "Electric Aviation · UNCOMMON · Atomic")

### EL03 · Electromagnetism

- **Tier:** CORE · **Era:** Early Modern
- **Prerequisites:** [EL02](#el02--voltaic-pile-battery "Voltaic Pile (Battery) · CORE · Early Modern") + [MA05](Mathematics#ma05--calculus "Calculus · CORE · Early Modern") (Calculus)
- **Unlocks:** ⟨[Great Scientist] is earned [+10]% faster⟩ — two forces found to be one. Foundation of all electrical technology — motors, generators, radio. Theory-agnostic: stands in every world.
- **Leads to:** [ME13 Aluminium Extraction](Metallurgy#me13--aluminium-extraction "Aluminium Extraction · CORE · Modern"), [WA19 Railgun Concept](Warfare#wa19--railgun-concept "Railgun Concept · RARE · Modern"), [EL06 Electric Generator](#el06--electric-generator "Electric Generator · CORE · Modern"), [EL09 Wireless Transmission](#el09--wireless-transmission "Wireless Transmission · STANDARD · Modern"), [EL10 Piezoelectricity](#el10--piezoelectricity "Piezoelectricity · UNCOMMON · Modern"), [EL11 Superconductivity](#el11--superconductivity "Superconductivity · STANDARD · Atomic"), [EN01 Vacuum Tube](Electronics#en01--vacuum-tube "Vacuum Tube · CORE · Modern"), [NP02 Atomic Model](Nuclear-Physics#np02--atomic-model "Atomic Model · CORE · Modern"), [QM-E04 Unified Field Theory (Elemental)](Quintessic-Physics#qm-e04--unified-field-theory-elemental "Unified Field Theory (Elemental) · CORE · Atomic"), [QM-E15 Aetheric Electrodynamics (Fire-Flow Dynamics)](Quintessic-Physics#qm-e15--aetheric-electrodynamics-fire-flow-dynamics "Aetheric Electrodynamics (Fire-Flow Dynamics) · STANDARD · Atomic"), [QP03 Quantum Electrodynamics](Quantum-Physics#qp03--quantum-electrodynamics "Quantum Electrodynamics · CORE · Atomic"), [QP04 Particle Accelerator](Quantum-Physics#qp04--particle-accelerator "Particle Accelerator · CORE · Atomic"), [RC01 Special Relativity](Relativity-and-Cosmology#rc01--special-relativity "Special Relativity · CORE · Modern")

### EL04 · Telegraph

- **Tier:** STANDARD · **Era:** Early Modern
- **Prerequisites:** [EL02](#el02--voltaic-pile-battery "Voltaic Pile (Battery) · CORE · Early Modern") + [SO04](Social-Organization#so04--writing "Writing · CORE · Ancient") (Writing)
- **Unlocks:** **Telegraph Office**ⁿ [160/1; +1 Gold; cityStrength +3; ⟨[+1 Gold] from each Trade Route⟩].
- **Leads to:** [CP04 Internet](Computing#cp04--internet "Internet · CORE · Atomic")

### EL06 · Electric Generator

- **Tier:** CORE · **Era:** Modern
- **Prerequisites:** [EL03](#el03--electromagnetism "Electromagnetism · CORE · Early Modern") + [TH03](Thermodynamics#th03--turbine-design "Turbine Design · CORE · Modern") (Turbine)
- **Unlocks:** *Unlocks* **[Electronics](Electronics)** focus — generators on every turbine. Power plants become possible (Energy Systems). ⟨[-25]% construction time for [Railroad] improvements⟩ — electric traction: the motor is the generator run backwards (Electric Motor, merged here in v3.103).
- **Leads to:** [WM06 Dam Construction](Water-Management#wm06--dam-construction "Dam Construction · STANDARD · Modern"), [EL07 Power Grid](#el07--power-grid "Power Grid · CORE · Modern"), [EL14 Direct-Current Stations](#el14--direct-current-stations "Direct-Current Stations · STANDARD · Modern"), [RK09 Ion Drive](Rocketry#rk09--ion-drive "Ion Drive · STANDARD · Space"), [AE02 Dirigible/Airship](Aeronautics#ae02--dirigibleairship "Dirigible/Airship · STANDARD · Modern")

### EL07 · Power Grid

- **Tier:** CORE · **Era:** Modern
- **Prerequisites:** [EL06](#el06--electric-generator "Electric Generator · CORE · Modern") + [CO10](Construction#co10--iron-frame-construction "Iron-Frame Construction · CORE · Early Modern") (Iron-Frame Construction)
- **Unlocks:** ⟨[+2 Production] [in all cities connected to capital]⟩ and ⟨[+1 Happiness] [in all cities connected to capital]⟩ — the grid, and electric light. ⟨[+3 Production] [in all cities connected to capital] &lt;in cities without a [Power Plant]>⟩ — transmission: a town on the network draws on the great stations and needs no plant of its own. The primary of the electrification Competing Solution; Direct-Current Stations ([EL14](#el14--direct-current-stations "Direct-Current Stations · STANDARD · Modern")) are its alternative. AC is central generation and therefore fragile: cut a road or railway, or blockade a harbour, and every city behind the break drops off the grid and loses its grid power.
- **Notes:** CORE since v3.112: both great instruments — [QP04](Quantum-Physics#qp04--particle-accelerator "Particle Accelerator · CORE · Atomic") Particle Accelerator and [QM-E08](Quintessic-Physics#qm-e08--boundary-furnace--cycle-limit-observatory "Boundary Furnace / Cycle-Limit Observatory · CORE · Atomic") Boundary Furnace, CORE so that a CORE unified theory never waits on an idea that can be lost — need it.
- **Leads to:** [QM-E08 Boundary Furnace / Cycle-Limit Observatory](Quintessic-Physics#qm-e08--boundary-furnace--cycle-limit-observatory "Boundary Furnace / Cycle-Limit Observatory · CORE · Atomic"), [QP04 Particle Accelerator](Quantum-Physics#qp04--particle-accelerator "Particle Accelerator · CORE · Atomic"), [ES22 Smart Grid](Energy-Systems#es22--smart-grid "Smart Grid · STANDARD · Space"), [ES18 Superconducting Energy Storage](Energy-Systems#es18--superconducting-energy-storage "Superconducting Energy Storage · STANDARD · Space")

### EL08 · Baghdad Battery

- **Tier:** RARE · **Era:** Classical
- **Prerequisites:** [CH01](Chemistry#ch01--alchemy "Alchemy · CORE · Classical") (Alchemy) + [ME01](Metallurgy#me01--copper-working "Copper Working · CORE · Primitive")
- **Unlocks:** ⟨[+1 Gold] from [Gold Ore] tiles [in all cities]⟩; ⟨[+1 Gold] from [Silver] tiles [in all cities]⟩ (plating); *reveals* the Voltaic Pile ([EL02](#el02--voltaic-pile-battery "Voltaic Pile (Battery) · CORE · Early Modern")) as a concept a millennium early.
- **Notes:** What if the Baghdad Battery led somewhere?

### EL09 · Wireless Transmission

- **Tier:** STANDARD · **Era:** Modern
- **Prerequisites:** [EL03](#el03--electromagnetism "Electromagnetism · CORE · Early Modern") + [MA05](Mathematics#ma05--calculus "Calculus · CORE · Early Modern") (Calculus) + [MC10](Mechanics#mc10--precision-machining "Precision Machining · CORE · Early Modern") (Precision Machining)
- **Unlocks:** **Radio Transmitter**ⁿ [250/1; ⟨New [Military] units start with [15] XP [in this city]⟩; ⟨[+25]% spy effectiveness [in this city]⟩ (`<when espionage is enabled>`)]. Prerequisite for Radio ([EN11](Electronics#en11--radio "Radio · STANDARD · Modern")) and the Internet ([CP04](Computing#cp04--internet "Internet · CORE · Atomic")). **Telephone Exchange**ⁿ [375/2; +2 Gold; ⟨[+1 Gold] from each Trade Route⟩] — Bell and Marconi: telecommunication by wire and without (Telephone, merged here in v3.103).
- **Leads to:** [EN04 Radar](Electronics#en04--radar "Radar · STANDARD · Modern"), [EN11 Radio](Electronics#en11--radio "Radio · STANDARD · Modern"), [CP04 Internet](Computing#cp04--internet "Internet · CORE · Atomic"), [QM-E18 Aether Telegraphy (Flow Signalling)](Quintessic-Physics#qm-e18--aether-telegraphy-flow-signalling "Aether Telegraphy (Flow Signalling) · STANDARD · Atomic")

### EL10 · Piezoelectricity

- **Tier:** UNCOMMON · **Era:** Modern
- **Prerequisites:** [EL03](#el03--electromagnetism "Electromagnetism · CORE · Early Modern") + [CH06](Chemistry#ch06--periodic-table "Periodic Table · CORE · Modern") (Periodic Table — crystallography)
- **Unlocks:** All Water units gain the **Sonar**ⁿ promotion (⟨Can see invisible [Submarine] units⟩) — the pressure-sensing crystal.

### EL11 · Superconductivity

- **Tier:** STANDARD · **Era:** Atomic
- **Prerequisites:** [TH02](Thermodynamics#th02--refrigeration "Refrigeration · STANDARD · Modern") (Refrigeration — cryogenics) + [EL03](#el03--electromagnetism "Electromagnetism · CORE · Early Modern")
- **Unlocks:** ⟨[+1 Production] [in all cities connected to capital]⟩ (a lossless grid); ⟨[+1 Happiness] [in all cities] &lt;in cities with a [Hospital]>⟩ (imaging). Prerequisite for Fusion ([NP04](Nuclear-Physics#np04--nuclear-fusion "Nuclear Fusion · STANDARD · Atomic")) and some FTL paths.
- **Leads to:** [TH20 Boundary Ring / Cycle-Limit Ring](Thermodynamics#th20--boundary-ring--cycle-limit-ring "Boundary Ring / Cycle-Limit Ring · STANDARD · Space"), [EL12 Room Temperature Superconductor](#el12--room-temperature-superconductor "Room Temperature Superconductor · RARE · Atomic"), [NP04 Nuclear Fusion](Nuclear-Physics#np04--nuclear-fusion "Nuclear Fusion · STANDARD · Atomic"), [NP15 Superconducting Storage Rings](Nuclear-Physics#np15--superconducting-storage-rings "Superconducting Storage Rings · STANDARD · Space"), [RC10 Gravitic Lift](Relativity-and-Cosmology#rc10--gravitic-lift "Gravitic Lift · STANDARD · Space"), [RK15 Mass Driver](Rocketry#rk15--mass-driver "Mass Driver · UNCOMMON · Space"), [ES08 Fusion Reactor](Energy-Systems#es08--fusion-reactor "Fusion Reactor · STANDARD · Space"), [ES18 Superconducting Energy Storage](Energy-Systems#es18--superconducting-energy-storage "Superconducting Energy Storage · STANDARD · Space")

### EL12 · Room Temperature Superconductor

- **Tier:** RARE · **Era:** Atomic
- **Prerequisites:** [EL11](#el11--superconductivity "Superconductivity · STANDARD · Atomic") + [MS02](Materials-Science#ms02--nanotechnology--fine-structuring "Nanotechnology / Fine Structuring · CORE · Atomic") (Nanotechnology)
- **Unlocks:** ⟨[+2 Production] [in all cities connected to capital]⟩; ⟨[+1] Movement &lt;for [Civilian] units>⟩ (maglev). **Frontier Question [FQ3](World-Truths#truth-axes "FQ3: Superconductivity Ceiling")** validates here. *Also reachable through [Electronics](Electronics) or [Materials Science](Materials-Science).*
- **Leads to:** [NP09 Compact Fusion](Nuclear-Physics#np09--compact-fusion "Compact Fusion · RARE · Space"), [AE11 Electric Aviation](Aeronautics#ae11--electric-aviation "Electric Aviation · UNCOMMON · Atomic")

### EL14 · Direct-Current Stations

- **Tier:** STANDARD · **Era:** Modern
- **Prerequisites:** [EL06](#el06--electric-generator "Electric Generator · CORE · Modern") (Electric Generator) + [EL02](#el02--voltaic-pile-battery "Voltaic Pile (Battery) · CORE · Early Modern") (Voltaic Pile)
- **Unlocks:** **Generating Station**ⁿ [a grid plant: ⟨Power Plant⟩ (tag); 310/2; requires a **Factory** in this city; +2 Production; ⟨[+5]% [Production] [in this city]⟩; ⟨Remove [{Power Plant} {non-[Generating Station]}] [in this city]⟩ — a neighbourhood station, built in any city, connected or not]; ⟨[+2 Production] from all [Generating Station] buildings &lt;after discovering [Aluminium Extraction]>⟩ (direct current is what aluminium smelting runs on — the Hall–Héroult cell is electrolysis). **Competing Solution** ([§1.2](Competing-Solutions)): the alternative to the Power Grid ([EL07](#el07--power-grid "Power Grid · CORE · Modern")), detour margin ×1.5; if the grid is discovered first this is never developed, and if it arrives later this *persists* — it works where the network does not reach. The trade: a Generating Station is a cheap, weak plant in the city's plant slot, so a connected city that builds one gives up AC's free grid power; a disconnected city has nothing to give up. **The War of the Currents** (an easter egg). *Thomas Edison* and *Nikola Tesla* are already in Unciv's canonical Engineer name group (`UnitNameGroups.json`), so the egg needs no new data: it turns on which civilisation's Great Engineers they become. Unciv never reuses a Great Person's name within a game (`gameInfo.unitNamesTaken`), so at most one civilisation ever receives each — the war can be fought between two rivals. The fork records the Great Person names each civilisation receives (one line where Unciv assigns the name, `UniqueTriggerActivation`), and while the race is still open the discovery roll reads that record: a civilisation that has had **Edison**, DC's champion, finds Direct-Current Stations first — the Power Grid cannot fire until they have, and their detour margin is dropped; one that has had **Tesla**, whose induction motor was the heart of the AC system, never develops DC at all — Direct-Current Stations are locked out, a Path Not Taken. The effects are not mirror images because lock-out runs one way: a primary is never locked out, so Edison's AC still arrives in time, and DC persists beside it.
- **Notes:** Edison's Pearl Street station, 1882: power had to be made within a mile or two of where it was used.
