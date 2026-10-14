<sub>[Focus Areas](Focus-Areas) · Design document §3</sub>

**Available from:** [NP02](Nuclear-Physics#np02--atomic-model "Atomic Model · CORE · Modern") + [MA08](Mathematics#ma08--non-euclidean-geometry "Non-Euclidean Geometry · CORE · Early Modern") (Corpuscular/atomic worlds only — see [Quintessic Physics](Quintessic-Physics) for the elemental equivalent)

**15 breakthroughs** — CORE 7 · STANDARD 7 · RARE 1 — Modern – Space

**Builds on:** [Mathematics](Mathematics) (6) · [Mechanics](Mechanics) (1) · [Optics](Optics) (2) · [Electricity](Electricity) (3) · [Nuclear Physics](Nuclear-Physics) (1) · [Relativity & Cosmology](Relativity-and-Cosmology) (1) · [Rocketry](Rocketry) (1) · [Materials Science](Materials-Science) (1) · [Genetics](Genetics) (1)

**Leads into:** [Optics](Optics) (1) · [Electronics](Electronics) (2) · [Computing](Computing) (1) · [Nuclear Physics](Nuclear-Physics) (3) · [Relativity & Cosmology](Relativity-and-Cosmology) (6) · [Rocketry](Rocketry) (1) · [Materials Science](Materials-Science) (4) · [Genetics](Genetics) (1) · [Energy Systems](Energy-Systems) (3)

<sub>The numbers count prerequisite links between this focus and the other. [How to read the tables](Mechanical-Grounding#notation-in-the-unlocks-column).</sub>

## Overview

| ID | Breakthrough | Tier | Era | Prerequisites |
|---|---|---|---|---|
| [QP01](#qp01--wave-particle-duality) | Wave-Particle Duality | CORE | Modern | [NP02](Nuclear-Physics#np02--atomic-model "Atomic Model · CORE · Modern") + [OP03](Optics#op03--telescope "Telescope · CORE · Early Modern") (Telescope) |
| [QP02](#qp02--quantum-mechanics-formalism) | Quantum Mechanics Formalism | CORE | Atomic | [QP01](#qp01--wave-particle-duality "Wave-Particle Duality · CORE · Modern") + [MA05](Mathematics#ma05--calculus "Calculus · CORE · Early Modern") + [MA13](Mathematics#ma13--topology "Topology · CORE · Modern") (Topology — set theory) |
| [QP03](#qp03--quantum-electrodynamics) | Quantum Electrodynamics | CORE | Atomic | [QP02](#qp02--quantum-mechanics-formalism "Quantum Mechanics Formalism · CORE · Atomic") + [EL03](Electricity#el03--electromagnetism "Electromagnetism · CORE · Early Modern") |
| [QP04](#qp04--particle-accelerator) | Particle Accelerator | CORE | Atomic | [QP02](#qp02--quantum-mechanics-formalism "Quantum Mechanics Formalism · CORE · Atomic") + [EL03](Electricity#el03--electromagnetism "Electromagnetism · CORE · Early Modern") + [EL07](Electricity#el07--power-grid "Power Grid · CORE · Modern") (Power Grid) |
| [QP05](#qp05--quantum-field-theory) | Quantum Field Theory | CORE | Atomic | [QP03](#qp03--quantum-electrodynamics "Quantum Electrodynamics · CORE · Atomic") + [MA13](Mathematics#ma13--topology "Topology · CORE · Modern") (Topology) |
| [QP06](#qp06--standard-model-completion) | Standard Model Completion | STANDARD | Atomic | [QP05](#qp05--quantum-field-theory "Quantum Field Theory · CORE · Atomic") + [QP04](#qp04--particle-accelerator "Particle Accelerator · CORE · Atomic") |
| [QP07](#qp07--quantum-entanglement-mastery) | Quantum Entanglement Mastery | CORE | Space | [QP02](#qp02--quantum-mechanics-formalism "Quantum Mechanics Formalism · CORE · Atomic") + [OP07](Optics#op07--laser "Laser · CORE · Atomic") (Laser) |
| [QP08](#qp08--quantum-gravity-theory) | Quantum Gravity Theory | CORE | Space | [QP05](#qp05--quantum-field-theory "Quantum Field Theory · CORE · Atomic") + [RC02](Relativity-and-Cosmology#rc02--general-relativity "General Relativity · CORE · Modern") (General Relativity) + [QP04](#qp04--particle-accelerator "Particle Accelerator · CORE · Atomic") (Particle Accelerator) |
| [QP09](#qp09--string-theory-validation) | String Theory Validation | STANDARD | Space | [QP08](#qp08--quantum-gravity-theory "Quantum Gravity Theory · CORE · Space") + [MA13](Mathematics#ma13--topology "Topology · CORE · Modern") + [QP04](#qp04--particle-accelerator "Particle Accelerator · CORE · Atomic") |
| [QP10](#qp10--loop-quantum-gravity) | Loop Quantum Gravity | STANDARD | Space | [QP08](#qp08--quantum-gravity-theory "Quantum Gravity Theory · CORE · Space") + [MA08](Mathematics#ma08--non-euclidean-geometry "Non-Euclidean Geometry · CORE · Early Modern") |
| [QP11](#qp11--exotic-matter-synthesis) | Exotic Matter Synthesis | STANDARD | Space | [QP08](#qp08--quantum-gravity-theory "Quantum Gravity Theory · CORE · Space") + [QP12](#qp12--casimir-effect-amplification "Casimir Effect Amplification · STANDARD · Space") (Casimir Effect Amplification) + [MS02](Materials-Science#ms02--nanotechnology--fine-structuring "Nanotechnology / Fine Structuring · CORE · Atomic") (Nanotechnology) |
| [QP12](#qp12--casimir-effect-amplification) | Casimir Effect Amplification | STANDARD | Space | [QP05](#qp05--quantum-field-theory "Quantum Field Theory · CORE · Atomic") + [MC10](Mechanics#mc10--precision-machining "Precision Machining · CORE · Early Modern") (Precision Machining) |
| [QP13](#qp13--hidden-variable-discovery) | Hidden Variable Discovery | RARE | Space | [QP02](#qp02--quantum-mechanics-formalism "Quantum Mechanics Formalism · CORE · Atomic") + [QP07](#qp07--quantum-entanglement-mastery "Quantum Entanglement Mastery · CORE · Space") (Entanglement Mastery) + [MA13](Mathematics#ma13--topology "Topology · CORE · Modern") (Topology — set theory) |
| [QP14](#qp14--quantum-communication) | Quantum Communication | STANDARD | Space | ([QP07](#qp07--quantum-entanglement-mastery "Quantum Entanglement Mastery · CORE · Space") or [GN10](Genetics#gn10--bio-quantum-coherence "Bio-Quantum Coherence · STANDARD · Space")) + [RK16](Rocketry#rk16--satellite-communications "Satellite Communications · STANDARD · Atomic") |
| [QP15](#qp15--beyond-the-standard-model) | Beyond the Standard Model | STANDARD | Space | [QP08](#qp08--quantum-gravity-theory "Quantum Gravity Theory · CORE · Space") (Quantum Gravity Theory) + [QP06](#qp06--standard-model-completion "Standard Model Completion · STANDARD · Atomic") (Standard Model Completion) |

## Prerequisite map

```mermaid
flowchart LR
  n_QP01["QP01 Wave-Particle Duality"]:::CORE
  n_QP02["QP02 Quantum Mechanics Formalism"]:::CORE
  n_QP03["QP03 Quantum Electrodynamics"]:::CORE
  n_QP05["QP05 Quantum Field Theory"]:::CORE
  n_QP06["QP06 Standard Model Completion"]:::STANDARD
  n_QP15["QP15 Beyond the Standard Model"]:::STANDARD
  n_QP08["QP08 Quantum Gravity Theory"]:::CORE
  n_QP09["QP09 String Theory Validation"]:::STANDARD
  n_QP10["QP10 Loop Quantum Gravity"]:::STANDARD
  n_QP11["QP11 Exotic Matter Synthesis"]:::STANDARD
  n_QP12["QP12 Casimir Effect Amplification"]:::STANDARD
  n_QP04["QP04 Particle Accelerator"]:::CORE
  n_QP07["QP07 Quantum Entanglement Mastery"]:::CORE
  n_QP13["QP13 Hidden Variable Discovery"]:::RARE
  n_QP14["QP14 Quantum Communication"]:::STANDARD
  n_QP01 --> n_QP02
  n_QP02 --> n_QP03
  n_QP02 --> n_QP04
  n_QP03 --> n_QP05
  n_QP05 --> n_QP06
  n_QP04 --> n_QP06
  n_QP02 --> n_QP07
  n_QP05 --> n_QP08
  n_QP04 --> n_QP08
  n_QP08 --> n_QP09
  n_QP04 --> n_QP09
  n_QP08 --> n_QP10
  n_QP08 --> n_QP11
  n_QP12 --> n_QP11
  n_QP05 --> n_QP12
  n_QP02 --> n_QP13
  n_QP07 --> n_QP13
  n_QP07 -.-> n_QP14
  n_QP08 --> n_QP15
  n_QP06 --> n_QP15
  classDef CORE fill:#dbeafe,stroke:#1d4ed8,color:#0b1b3b
  classDef STANDARD fill:#f1f5f9,stroke:#64748b,color:#0f172a
  classDef UNCOMMON fill:#dcfce7,stroke:#15803d,color:#052e16
  classDef RARE fill:#fef3c7,stroke:#b45309,color:#3b2005
  classDef UNIQUE fill:#fae8ff,stroke:#a21caf,color:#3b0a3f
```

<sub>Prerequisites within this focus. Box colour is the tier (blue CORE, grey STANDARD, green UNCOMMON, amber RARE, purple UNIQUE); dotted arrows are alternatives (“or”); a line can pass behind another box, so follow it from its start. 13 of these 15 breakthroughs also need breakthroughs from other foci, which the overview above lists.</sub>

## Breakthroughs

### QP01 · Wave-Particle Duality

- **Tier:** CORE · **Era:** Modern
- **Prerequisites:** [NP02](Nuclear-Physics#np02--atomic-model "Atomic Model · CORE · Modern") + [OP03](Optics#op03--telescope "Telescope · CORE · Early Modern") (Telescope)
- **Unlocks:** ⟨[+10]% Strength for cities⟩ (photoelectric sensors see an army coming). Foundation of quantum mechanics. Atomic worlds only; mirrored by Limiting Fineness ([QM-E14](Quintessic-Physics#qm-e14--limiting-fineness "Limiting Fineness · CORE · Modern")).
- **Leads to:** [EN02 Transistor](Electronics#en02--transistor "Transistor · CORE · Atomic"), [QP02 Quantum Mechanics Formalism](#qp02--quantum-mechanics-formalism "Quantum Mechanics Formalism · CORE · Atomic")

### QP02 · Quantum Mechanics Formalism

- **Tier:** CORE · **Era:** Atomic
- **Prerequisites:** [QP01](#qp01--wave-particle-duality "Wave-Particle Duality · CORE · Modern") + [MA05](Mathematics#ma05--calculus "Calculus · CORE · Early Modern") + [MA13](Mathematics#ma13--topology "Topology · CORE · Modern") (Topology — set theory)
- **Unlocks:** ⟨Triggers a [Quantum Strangeness] event⟩ on discovery (the Science Advisor reports what the new mechanics implies); ⟨[Great Engineer] is earned [+10]% faster⟩ — engineering the very small. Semiconductor and laser theory: prerequisite for the Transistor ([EN02](Electronics#en02--transistor "Transistor · CORE · Atomic")) and the Laser ([OP07](Optics#op07--laser "Laser · CORE · Atomic")).
- **Leads to:** [OP07 Laser](Optics#op07--laser "Laser · CORE · Atomic"), [EN09 Spintronics](Electronics#en09--spintronics "Spintronics · RARE · Atomic"), [NP-F04 Quantum Fission Cascade](Nuclear-Physics#np-f04--quantum-fission-cascade "Quantum Fission Cascade · RARE · Space"), [QP03 Quantum Electrodynamics](#qp03--quantum-electrodynamics "Quantum Electrodynamics · CORE · Atomic"), [QP04 Particle Accelerator](#qp04--particle-accelerator "Particle Accelerator · CORE · Atomic"), [QP07 Quantum Entanglement Mastery](#qp07--quantum-entanglement-mastery "Quantum Entanglement Mastery · CORE · Space"), [QP13 Hidden Variable Discovery](#qp13--hidden-variable-discovery "Hidden Variable Discovery · RARE · Space"), [MS02 Nanotechnology / Fine Structuring](Materials-Science#ms02--nanotechnology--fine-structuring "Nanotechnology / Fine Structuring · CORE · Atomic"), [GN10 Bio-Quantum Coherence](Genetics#gn10--bio-quantum-coherence "Bio-Quantum Coherence · STANDARD · Space"), [ES07 Solar Panel](Energy-Systems#es07--solar-panel "Solar Panel · STANDARD · Atomic")

### QP03 · Quantum Electrodynamics

- **Tier:** CORE · **Era:** Atomic
- **Prerequisites:** [QP02](#qp02--quantum-mechanics-formalism "Quantum Mechanics Formalism · CORE · Atomic") + [EL03](Electricity#el03--electromagnetism "Electromagnetism · CORE · Early Modern")
- **Unlocks:** +10% Insight to [Electronics](Electronics). Mirrored by Aetheric Electrodynamics ([QM-E15](Quintessic-Physics#qm-e15--aetheric-electrodynamics-fire-flow-dynamics "Aetheric Electrodynamics (Fire-Flow Dynamics) · STANDARD · Atomic")).
- **Leads to:** [QP05 Quantum Field Theory](#qp05--quantum-field-theory "Quantum Field Theory · CORE · Atomic"), [RK09 Ion Drive](Rocketry#rk09--ion-drive "Ion Drive · STANDARD · Space"), [MS03 Metamaterials](Materials-Science#ms03--metamaterials "Metamaterials · UNCOMMON · Atomic")

### QP04 · Particle Accelerator

- **Tier:** CORE · **Era:** Atomic
- **Prerequisites:** [QP02](#qp02--quantum-mechanics-formalism "Quantum Mechanics Formalism · CORE · Atomic") + [EL03](Electricity#el03--electromagnetism "Electromagnetism · CORE · Early Modern") + [EL07](Electricity#el07--power-grid "Power Grid · CORE · Modern") (Power Grid)
- **Unlocks:** **Particle Accelerator**ⁿ [national wonder — every civilisation may build its own, since the FTL evidence must not be first-come; 750; +6 Science, +1 Happiness; ⟨[+15]% [Science] [in this city]⟩]. The great instrument of atomic physics: Quantum Gravity Theory ([QP08](#qp08--quantum-gravity-theory "Quantum Gravity Theory · CORE · Space")) is built on its data (W17). It settles no FTL condition of its own (W1). Prerequisite for Antimatter Production ([NP11](Nuclear-Physics#np11--antimatter-production "Antimatter Production · STANDARD · Space")). Mirrored by the Boundary Furnace ([QM-E08](Quintessic-Physics#qm-e08--boundary-furnace--cycle-limit-observatory "Boundary Furnace / Cycle-Limit Observatory · CORE · Atomic")).
- **Leads to:** [NP11 Antimatter Production](Nuclear-Physics#np11--antimatter-production "Antimatter Production · STANDARD · Space"), [NP12 Particle Laboratories](Nuclear-Physics#np12--particle-laboratories "Particle Laboratories · STANDARD · Space"), [QP06 Standard Model Completion](#qp06--standard-model-completion "Standard Model Completion · STANDARD · Atomic"), [QP08 Quantum Gravity Theory](#qp08--quantum-gravity-theory "Quantum Gravity Theory · CORE · Space"), [QP09 String Theory Validation](#qp09--string-theory-validation "String Theory Validation · STANDARD · Space"), [RC08 Gravitational Coupling Experiment](Relativity-and-Cosmology#rc08--gravitational-coupling-experiment "Gravitational Coupling Experiment · STANDARD · Space")

### QP05 · Quantum Field Theory

- **Tier:** CORE · **Era:** Atomic
- **Prerequisites:** [QP03](#qp03--quantum-electrodynamics "Quantum Electrodynamics · CORE · Atomic") + [MA13](Mathematics#ma13--topology "Topology · CORE · Modern") (Topology)
- **Unlocks:** Read as [HIGH_ENERGY_PHYSICS](Foundational-Questions#the-deep-physics-tokens-symmetry-principle); prerequisite for the FTL paths.
- **Leads to:** [QP06 Standard Model Completion](#qp06--standard-model-completion "Standard Model Completion · STANDARD · Atomic"), [QP08 Quantum Gravity Theory](#qp08--quantum-gravity-theory "Quantum Gravity Theory · CORE · Space"), [QP12 Casimir Effect Amplification](#qp12--casimir-effect-amplification "Casimir Effect Amplification · STANDARD · Space"), [RC04 Black Hole Thermodynamics](Relativity-and-Cosmology#rc04--black-hole-thermodynamics "Black Hole Thermodynamics · STANDARD · Atomic")

### QP06 · Standard Model Completion

- **Tier:** STANDARD · **Era:** Atomic
- **Prerequisites:** [QP05](#qp05--quantum-field-theory "Quantum Field Theory · CORE · Atomic") + [QP04](#qp04--particle-accelerator "Particle Accelerator · CORE · Atomic")
- **Unlocks:** **Standard Model Institute**ⁿ [national wonder; 1000; +6 Science, +3 Culture]. No longer hosts an FTL condition (W1: no answer before the Space era); still in Tachyonic's build. The search for a tachyonic sector beyond it is [QP15](#qp15--beyond-the-standard-model "Beyond the Standard Model · STANDARD · Space") Beyond the Standard Model. Mirrored by the Complete Catalogue ([QM-E17](Quintessic-Physics#qm-e17--complete-catalogue-complete-phase-codex "Complete Catalogue (Complete Phase Codex) · STANDARD · Atomic")).
- **Leads to:** [QP15 Beyond the Standard Model](#qp15--beyond-the-standard-model "Beyond the Standard Model · STANDARD · Space")

### QP07 · Quantum Entanglement Mastery

- **Tier:** CORE · **Era:** Space
- **Prerequisites:** [QP02](#qp02--quantum-mechanics-formalism "Quantum Mechanics Formalism · CORE · Atomic") + [OP07](Optics#op07--laser "Laser · CORE · Atomic") (Laser)
- **Unlocks:** ⟨All newly-trained [Water] units [in all cities] receive the [Quantum Sensor] promotion⟩ (**Quantum Sensor**ⁿ: ⟨Can see invisible [Submarine] units⟩); ⟨[-25]% enemy spy effectiveness [in all cities]⟩ (`<when espionage is enabled>` — quantum keys). Prerequisite for Quantum Computing ([CP10](Computing#cp10--quantum-computing "Quantum Computing · STANDARD · Space")).
- **Leads to:** [CP10 Quantum Computing](Computing#cp10--quantum-computing "Quantum Computing · STANDARD · Space"), [QP13 Hidden Variable Discovery](#qp13--hidden-variable-discovery "Hidden Variable Discovery · RARE · Space"), [QP14 Quantum Communication](#qp14--quantum-communication "Quantum Communication · STANDARD · Space")

### QP08 · Quantum Gravity Theory

- **Tier:** CORE · **Era:** Space
- **Prerequisites:** [QP05](#qp05--quantum-field-theory "Quantum Field Theory · CORE · Atomic") + [RC02](Relativity-and-Cosmology#rc02--general-relativity "General Relativity · CORE · Modern") (General Relativity) + [QP04](#qp04--particle-accelerator "Particle Accelerator · CORE · Atomic") (Particle Accelerator)
- **Unlocks:** ⟨Reveal up to [all] [Strategic resource] within a [20] tile radius⟩ (a Triggerable on discovery — gravitational mapping); read as [HIGH_ENERGY_PHYSICS](Foundational-Questions#the-deep-physics-tokens-symmetry-principle); the critical node for Warp, Wormhole and Hyperspace FTL.
- **Leads to:** [QP09 String Theory Validation](#qp09--string-theory-validation "String Theory Validation · STANDARD · Space"), [QP10 Loop Quantum Gravity](#qp10--loop-quantum-gravity "Loop Quantum Gravity · STANDARD · Space"), [QP11 Exotic Matter Synthesis](#qp11--exotic-matter-synthesis "Exotic Matter Synthesis · STANDARD · Space"), [QP15 Beyond the Standard Model](#qp15--beyond-the-standard-model "Beyond the Standard Model · STANDARD · Space"), [RC05 Dark Matter Identification](Relativity-and-Cosmology#rc05--dark-matter-identification "Dark Matter Identification · STANDARD · Space"), [RC06 Dark Energy Understanding](Relativity-and-Cosmology#rc06--dark-energy-understanding "Dark Energy Understanding · STANDARD · Space"), [RC07 Closed Timelike Curves](Relativity-and-Cosmology#rc07--closed-timelike-curves "Closed Timelike Curves · STANDARD · Space"), [RC08 Gravitational Coupling Experiment](Relativity-and-Cosmology#rc08--gravitational-coupling-experiment "Gravitational Coupling Experiment · STANDARD · Space"), [ES12 Zero-Point Energy](Energy-Systems#es12--zero-point-energy "Zero-Point Energy · RARE · Space")

### QP09 · String Theory Validation

- **Tier:** STANDARD · **Era:** Space
- **Prerequisites:** [QP08](#qp08--quantum-gravity-theory "Quantum Gravity Theory · CORE · Space") + [MA13](Mathematics#ma13--topology "Topology · CORE · Modern") + [QP04](#qp04--particle-accelerator "Particle Accelerator · CORE · Atomic")
- **Unlocks:** Hosts *extra dimensions exist* (Warp and Hyperspace; a prove row, W4). Mutually exclusive with [QP10](#qp10--loop-quantum-gravity "Loop Quantum Gravity · STANDARD · Space") — if one validates, the other dead-ends. Mirrored by Higher Strata Theory ([QM-E12](Quintessic-Physics#qm-e12--higher-strata-theory "Higher Strata Theory · STANDARD · Space")).

### QP10 · Loop Quantum Gravity

- **Tier:** STANDARD · **Era:** Space
- **Prerequisites:** [QP08](#qp08--quantum-gravity-theory "Quantum Gravity Theory · CORE · Space") + [MA08](Mathematics#ma08--non-euclidean-geometry "Non-Euclidean Geometry · CORE · Early Modern")
- **Unlocks:** Hosts *spacetime is discrete* (Tunnelling; a prove row, W4). Mutually exclusive with [QP09](#qp09--string-theory-validation "String Theory Validation · STANDARD · Space") — discreteness excludes extra dimensions.

### QP11 · Exotic Matter Synthesis

- **Tier:** STANDARD · **Era:** Space
- **Prerequisites:** [QP08](#qp08--quantum-gravity-theory "Quantum Gravity Theory · CORE · Space") + [QP12](#qp12--casimir-effect-amplification "Casimir Effect Amplification · STANDARD · Space") (Casimir Effect Amplification) + [MS02](Materials-Science#ms02--nanotechnology--fine-structuring "Nanotechnology / Fine Structuring · CORE · Atomic") (Nanotechnology)
- **Unlocks:** **Exotic Matter Lab**ⁿ [1000/3; ⟨[+15]% Production when constructing [SS FTL Drive] units [in this city]⟩]; grants [EXOTIC_MATTER](Foundational-Questions#the-deep-physics-tokens-symmetry-principle); prerequisite for Warp and Wormhole FTL. Hosts *exotic matter holds* (merged into the Warp and Wormhole builds, W14): a failure rules both out. Mirrored by the Exotic Matter Forge ([QM-E06](Quintessic-Physics#qm-e06--exotic-matter-elemental "Exotic Matter (Elemental) · STANDARD · Space")).
- **Leads to:** [MS08 Exotic Matter Engineering](Materials-Science#ms08--exotic-matter-engineering "Exotic Matter Engineering · STANDARD · Space")

### QP12 · Casimir Effect Amplification

- **Tier:** STANDARD · **Era:** Space
- **Prerequisites:** [QP05](#qp05--quantum-field-theory "Quantum Field Theory · CORE · Atomic") + [MC10](Mechanics#mc10--precision-machining "Precision Machining · CORE · Early Modern") (Precision Machining)
- **Unlocks:** Prerequisite for Wormhole FTL and Zero-Point Energy ([ES12](Energy-Systems#es12--zero-point-energy "Zero-Point Energy · RARE · Space")). Mirrored by Aetheric Vacuum ([QM-E13](Quintessic-Physics#qm-e13--aetheric-vacuum-void-cycle-tap "Aetheric Vacuum (Void-Cycle Tap) · STANDARD · Space")). Always works as science, whatever [FQ4](World-Truths#truth-axes "FQ4: Vacuum Energy") (Vacuum Energy) decides: a throat is held open by the Casimir effect's negative energy, real in every world. Its report concerns vacuum energy, not the FTL method.
- **Leads to:** [QP11 Exotic Matter Synthesis](#qp11--exotic-matter-synthesis "Exotic Matter Synthesis · STANDARD · Space"), [MS17 Transformation Media](Materials-Science#ms17--transformation-media "Transformation Media · STANDARD · Space"), [ES12 Zero-Point Energy](Energy-Systems#es12--zero-point-energy "Zero-Point Energy · RARE · Space")

### QP13 · Hidden Variable Discovery

- **Tier:** RARE · **Era:** Space
- **Prerequisites:** [QP02](#qp02--quantum-mechanics-formalism "Quantum Mechanics Formalism · CORE · Atomic") + [QP07](#qp07--quantum-entanglement-mastery "Quantum Entanglement Mastery · CORE · Space") (Entanglement Mastery) + [MA13](Mathematics#ma13--topology "Topology · CORE · Modern") (Topology — set theory)
- **Unlocks:** **Determinist Institute**ⁿ [national wonder; 1000; +8 Science]; ⟨[+10]% [Science] [in all cities]⟩; the **Determinist Institute** reveals every breakthrough as soon as the civilisation becomes eligible for it — once its prerequisites are discovered it is Revealed, and so can be pursued as a Grand Endeavour: what was luck becomes calculation (fork engine work). The Deterministic payoff of [FQ5](World-Truths#truth-axes "FQ5: Quantum Foundation"), made concrete as the design review asked.
- **Notes:** What if Bohm was right?

### QP14 · Quantum Communication

- **Tier:** STANDARD · **Era:** Space
- **Prerequisites:** ([QP07](#qp07--quantum-entanglement-mastery "Quantum Entanglement Mastery · CORE · Space") or [GN10](Genetics#gn10--bio-quantum-coherence "Bio-Quantum Coherence · STANDARD · Space")) + [RK16](Rocketry#rk16--satellite-communications "Satellite Communications · STANDARD · Atomic")
- **Unlocks:** ⟨[+2 Gold] from each Trade Route⟩ — every route on the unhackable network. ⟨[-50]% enemy spy effectiveness [in all cities]⟩ (`<when espionage is enabled>` — unhackable). Hosts *tunnelling carries information faster than light — the Hartman effect* (Tunnelling; merged into its build, W14).
- **Notes:** Relocated from the former Communications focus.

### QP15 · Beyond the Standard Model

- **Tier:** STANDARD · **Era:** Space
- **Prerequisites:** [QP08](#qp08--quantum-gravity-theory "Quantum Gravity Theory · CORE · Space") (Quantum Gravity Theory) + [QP06](#qp06--standard-model-completion "Standard Model Completion · STANDARD · Atomic") (Standard Model Completion)
- **Unlocks:** Hosts *a tachyonic sector exists* (atomic Tachyonic; a prove row, W4/W14). The Standard Model is complete and contains no tachyons; whether a tachyonic sector lies beyond it is a question for colliders not yet built — blocked by measurement, so it unlocks the **Very Large Particle Collider**ⁿ [national wonder — every civilisation may build its own; cost set at spec, about 3–6 turns of construction; +6 Science; 2 Scientist slots; a next-generation collider, as the proposed Future Circular Collider would be; on completion it settles the condition]. Mirrored by Beyond the Catalogue ([QM-E28](Quintessic-Physics#qm-e28--beyond-the-catalogue-beyond-the-codex "Beyond the Catalogue (Beyond the Codex) · STANDARD · Space")).
- **Notes:** W1/W14 — the test moved here from [QP06](#qp06--standard-model-completion "Standard Model Completion · STANDARD · Atomic") Standard Model Completion, an Atomic-era row; priced as a decider.
