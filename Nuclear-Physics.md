<sub>[Focus Areas](Focus-Areas) · Design document §3</sub>

**Available from:** [CH06](Chemistry#ch06--periodic-table "Periodic Table · CORE · Modern") + [MA05](Mathematics#ma05--calculus "Calculus · CORE · Early Modern") (Corpuscular/atomic worlds only — in Elemental worlds this focus never coheres; see [Quintessic Physics](Quintessic-Physics) for the niche equivalent)

**20 breakthroughs** — CORE 3 · STANDARD 13 · UNCOMMON 1 · RARE 3 — Modern – Space

**Builds on:** [Mining](Mining) (1) · [Mathematics](Mathematics) (1) · [Thermodynamics](Thermodynamics) (1) · [Chemistry](Chemistry) (1) · [Optics](Optics) (1) · [Electricity](Electricity) (5) · [Electronics](Electronics) (1) · [Quantum Physics](Quantum-Physics) (3) · [Rocketry](Rocketry) (1) · [Materials Science](Materials-Science) (1) · [Energy Systems](Energy-Systems) (4)

**Leads into:** [Mining](Mining) (1) · [Seafaring](Seafaring) (1) · [Quantum Physics](Quantum-Physics) (1) · [Rocketry](Rocketry) (4) · [Space Engineering](Space-Engineering) (2) · [Energy Systems](Energy-Systems) (3)

<sub>The numbers count prerequisite links between this focus and the other. [How to read the tables](Mechanical-Grounding#notation-in-the-unlocks-column).</sub>

## Overview

| ID | Breakthrough | Tier | Era | Prerequisites |
|---|---|---|---|---|
| [NP01](#np01--radioactivity) | Radioactivity | CORE | Modern | [CH06](Chemistry#ch06--periodic-table "Periodic Table · CORE · Modern") (Periodic Table) + [OP08](Optics#op08--spectroscopy "Spectroscopy · CORE · Modern") (Spectroscopy) |
| [NP02](#np02--atomic-model) | Atomic Model | CORE | Modern | [NP01](#np01--radioactivity "Radioactivity · CORE · Modern") + [MA05](Mathematics#ma05--calculus "Calculus · CORE · Early Modern") + [EL03](Electricity#el03--electromagnetism "Electromagnetism · CORE · Early Modern") |
| [NP03](#np03--nuclear-fission) | Nuclear Fission | CORE | Atomic | [NP02](#np02--atomic-model "Atomic Model · CORE · Modern") + [MI10](Mining#mi10--uranium-discovery "Uranium Discovery · CORE · Modern") (Uranium) |
| [NP04](#np04--nuclear-fusion) | Nuclear Fusion | STANDARD | Atomic | [NP02](#np02--atomic-model "Atomic Model · CORE · Modern") + [TH01](Thermodynamics#th01--laws-of-thermodynamics "Laws of Thermodynamics · CORE · Early Modern") + [EL11](Electricity#el11--superconductivity "Superconductivity · STANDARD · Atomic") (Superconductivity) |
| [NP05](#np05--nuclear-weapons) | Nuclear Weapons | STANDARD | Atomic | [NP03](#np03--nuclear-fission "Nuclear Fission · CORE · Atomic") |
| [NP06](#np06--thermonuclear-weapon) | Thermonuclear Weapon | STANDARD | Atomic | [NP05](#np05--nuclear-weapons "Nuclear Weapons · STANDARD · Atomic") + [NP04](#np04--nuclear-fusion "Nuclear Fusion · STANDARD · Atomic") |
| [NP07](#np07--breeder-reactor) | Breeder Reactor | UNCOMMON | Atomic | [NP03](#np03--nuclear-fission "Nuclear Fission · CORE · Atomic") |
| [NP08](#np08--thorium-reactor) | Thorium Reactor | STANDARD | Atomic | [NP03](#np03--nuclear-fission "Nuclear Fission · CORE · Atomic") (Nuclear Fission) |
| [NP09](#np09--compact-fusion) | Compact Fusion | RARE | Space | [NP04](#np04--nuclear-fusion "Nuclear Fusion · STANDARD · Atomic") + [MS01](Materials-Science#ms01--composite-materials "Composite Materials · CORE · Atomic") + [EL12](Electricity#el12--room-temperature-superconductor "Room Temperature Superconductor · RARE · Atomic") (Room Temp Superconductor) — **cost ×4** |
| [NP10](#np10--cold-fusion) | Cold Fusion | RARE | Atomic | [NP02](#np02--atomic-model "Atomic Model · CORE · Modern") + [EL02](Electricity#el02--voltaic-pile-battery "Voltaic Pile (Battery) · CORE · Early Modern") (Voltaic Pile — electrochemistry) |
| [NP11](#np11--antimatter-production) | Antimatter Production | STANDARD | Space | ([NP04](#np04--nuclear-fusion "Nuclear Fusion · STANDARD · Atomic") or [NP03](#np03--nuclear-fission "Nuclear Fission · CORE · Atomic")) + [QP04](Quantum-Physics#qp04--particle-accelerator "Particle Accelerator · CORE · Atomic") (Particle Accelerator) — **cost ×2.5** |
| [NP15](#np15--superconducting-storage-rings) | Superconducting Storage Rings | STANDARD | Space | [EL11](Electricity#el11--superconductivity "Superconductivity · STANDARD · Atomic") + ([ES06](Energy-Systems#es06--nuclear-fission-plant "Nuclear Fission Plant · CORE · Atomic") or [ES14](Energy-Systems#es14--advanced-fission "Advanced Fission · STANDARD · Space") or [ES08](Energy-Systems#es08--fusion-reactor "Fusion Reactor · STANDARD · Space")) — **cost ×2.5** |
| [NP12](#np12--particle-laboratories) | Particle Laboratories | STANDARD | Space | [NP02](#np02--atomic-model "Atomic Model · CORE · Modern") + [QP04](Quantum-Physics#qp04--particle-accelerator "Particle Accelerator · CORE · Atomic") — **cost ×2.5** |
| [NP13](#np13--hardened-shelters) | Hardened Shelters | STANDARD | Space | [NP12](#np12--particle-laboratories "Particle Laboratories · STANDARD · Space") — **cost ×2.5** |
| [NP16](#np16--particle-beam-weapons) | Particle-Beam Weapons | STANDARD | Space | [NP15](#np15--superconducting-storage-rings "Superconducting Storage Rings · STANDARD · Space") — **cost ×2.5** |
| [NP17](#np17--particle-beam-artillery) | Particle-Beam Artillery | STANDARD | Space | [NP16](#np16--particle-beam-weapons "Particle-Beam Weapons · STANDARD · Space") + [NP13](#np13--hardened-shelters "Hardened Shelters · STANDARD · Space") — **cost ×4** |

**The Fission Deep Path**

| ID | Breakthrough | Tier | Era | Prerequisites |
|---|---|---|---|---|
| [NP-F01](#np-f01--advanced-fuel-cycles) | Advanced Fuel Cycles | STANDARD | Atomic | [NP07](#np07--breeder-reactor "Breeder Reactor · UNCOMMON · Atomic") (Breeder Reactor) + ([NP08](#np08--thorium-reactor "Thorium Reactor · STANDARD · Atomic") Thorium Reactor, or [ES06](Energy-Systems#es06--nuclear-fission-plant "Nuclear Fission Plant · CORE · Atomic") Nuclear Fission Plant) |
| [NP-F02](#np-f02--micro-fission-reactors) | Micro-Fission Reactors | STANDARD | Atomic | [NP-F01](#np-f01--advanced-fuel-cycles "Advanced Fuel Cycles · STANDARD · Atomic") + [EN10](Electronics#en10--miniaturization "Miniaturization · STANDARD · Atomic") (Miniaturization) |
| [NP-F03](#np-f03--fission-fragment-propulsion) | Fission Fragment Propulsion | STANDARD | Space | [NP-F01](#np-f01--advanced-fuel-cycles "Advanced Fuel Cycles · STANDARD · Atomic") + [RK02](Rocketry#rk02--liquid-fuel-rocket "Liquid Fuel Rocket · CORE · Modern") (Liquid Fuel Rocket) — **cost ×2.5** |
| [NP-F04](#np-f04--quantum-fission-cascade) | Quantum Fission Cascade | RARE | Space | [NP-F02](#np-f02--micro-fission-reactors "Micro-Fission Reactors · STANDARD · Atomic") + [QP02](Quantum-Physics#qp02--quantum-mechanics-formalism "Quantum Mechanics Formalism · CORE · Atomic") (Quantum Mechanics) — **cost ×4** |

## Prerequisite map

```mermaid
flowchart LR
  n_NP01["NP01 Radioactivity"]:::CORE
  n_NP02["NP02 Atomic Model"]:::CORE
  n_NP03["NP03 Nuclear Fission"]:::CORE
  n_NP05["NP05 Nuclear Weapons"]:::STANDARD
  n_NP06["NP06 Thermonuclear Weapon"]:::STANDARD
  n_NP07["NP07 Breeder Reactor"]:::UNCOMMON
  n_NP_F01["NP-F01 Advanced Fuel Cycles"]:::STANDARD
  n_NP_F02["NP-F02 Micro-Fission Reactors"]:::STANDARD
  n_NP_F04["NP-F04 Quantum Fission Cascade"]:::RARE
  n_NP_F03["NP-F03 Fission Fragment Propulsion"]:::STANDARD
  n_NP08["NP08 Thorium Reactor"]:::STANDARD
  n_NP11["NP11 Antimatter Production"]:::STANDARD
  n_NP04["NP04 Nuclear Fusion"]:::STANDARD
  n_NP09["NP09 Compact Fusion"]:::RARE
  n_NP10["NP10 Cold Fusion"]:::RARE
  n_NP12["NP12 Particle Laboratories"]:::STANDARD
  n_NP13["NP13 Hardened Shelters"]:::STANDARD
  n_NP17["NP17 Particle-Beam Artillery"]:::STANDARD
  n_NP15["NP15 Superconducting Storage Rings"]:::STANDARD
  n_NP16["NP16 Particle-Beam Weapons"]:::STANDARD
  n_NP01 --> n_NP02
  n_NP02 --> n_NP03
  n_NP02 --> n_NP04
  n_NP03 --> n_NP05
  n_NP05 --> n_NP06
  n_NP04 --> n_NP06
  n_NP03 --> n_NP07
  n_NP03 --> n_NP08
  n_NP04 --> n_NP09
  n_NP02 --> n_NP10
  n_NP04 -.-> n_NP11
  n_NP03 -.-> n_NP11
  n_NP02 --> n_NP12
  n_NP12 --> n_NP13
  n_NP15 --> n_NP16
  n_NP16 --> n_NP17
  n_NP13 --> n_NP17
  n_NP07 --> n_NP_F01
  n_NP08 -.-> n_NP_F01
  n_NP_F01 --> n_NP_F02
  n_NP_F01 --> n_NP_F03
  n_NP_F02 --> n_NP_F04
  classDef CORE fill:#dbeafe,stroke:#1d4ed8,color:#0b1b3b
  classDef STANDARD fill:#f1f5f9,stroke:#64748b,color:#0f172a
  classDef UNCOMMON fill:#dcfce7,stroke:#15803d,color:#052e16
  classDef RARE fill:#fef3c7,stroke:#b45309,color:#3b2005
  classDef UNIQUE fill:#fae8ff,stroke:#a21caf,color:#3b0a3f
```

<sub>Prerequisites within this focus. Box colour is the tier (blue CORE, grey STANDARD, green UNCOMMON, amber RARE, purple UNIQUE); dotted arrows are alternatives (“or”); a line can pass behind another box, so follow it from its start. 13 of these 20 breakthroughs also need breakthroughs from other foci, which the overview above lists.</sub>

## Breakthroughs

### NP01 · Radioactivity

- **Tier:** CORE · **Era:** Modern
- **Prerequisites:** [CH06](Chemistry#ch06--periodic-table "Periodic Table · CORE · Modern") (Periodic Table) + [OP08](Optics#op08--spectroscopy "Spectroscopy · CORE · Modern") (Spectroscopy)
- **Unlocks:** ⟨[+1 Gold] from [Uranium] tiles [in all cities]⟩ — radium, the costliest substance on Earth. Uranium detection: prerequisite for Uranium Discovery ([MI10](Mining#mi10--uranium-discovery "Uranium Discovery · CORE · Modern")). Atomic worlds only.
- **Leads to:** [MI10 Uranium Discovery](Mining#mi10--uranium-discovery "Uranium Discovery · CORE · Modern"), [NP02 Atomic Model](#np02--atomic-model "Atomic Model · CORE · Modern"), [SE03 Radiation Shielding](Space-Engineering#se03--radiation-shielding "Radiation Shielding · STANDARD · Space")

### NP02 · Atomic Model

- **Tier:** CORE · **Era:** Modern
- **Prerequisites:** [NP01](#np01--radioactivity "Radioactivity · CORE · Modern") + [MA05](Mathematics#ma05--calculus "Calculus · CORE · Early Modern") + [EL03](Electricity#el03--electromagnetism "Electromagnetism · CORE · Early Modern")
- **Unlocks:** **Nuclear Physics Lab**ⁿ [250/1; requires a **Research Lab** in this city; +2 Science; Great Scientist points 2]; grants [HIGH_ENERGY_PHYSICS](Foundational-Questions#the-deep-physics-tokens-symmetry-principle). The atom has parts.
- **Leads to:** [NP03 Nuclear Fission](#np03--nuclear-fission "Nuclear Fission · CORE · Atomic"), [NP04 Nuclear Fusion](#np04--nuclear-fusion "Nuclear Fusion · STANDARD · Atomic"), [NP10 Cold Fusion](#np10--cold-fusion "Cold Fusion · RARE · Atomic"), [NP12 Particle Laboratories](#np12--particle-laboratories "Particle Laboratories · STANDARD · Space"), [QP01 Wave-Particle Duality](Quantum-Physics#qp01--wave-particle-duality "Wave-Particle Duality · CORE · Modern")

### NP03 · Nuclear Fission

- **Tier:** CORE · **Era:** Atomic
- **Prerequisites:** [NP02](#np02--atomic-model "Atomic Model · CORE · Modern") + [MI10](Mining#mi10--uranium-discovery "Uranium Discovery · CORE · Modern") (Uranium)
- **Unlocks:** ⟨Reveal up to [all] [Uranium] within a [20] tile radius⟩ (a Triggerable on discovery — prospectors know what to look for). Prerequisite for Nuclear Weapons ([NP05](#np05--nuclear-weapons "Nuclear Weapons · STANDARD · Atomic")), the Nuclear Plant ([ES06](Energy-Systems#es06--nuclear-fission-plant "Nuclear Fission Plant · CORE · Atomic")) and the fission-path chain. Atomic worlds only — the familiar reactor, familiar in every way.
- **Leads to:** [SF14 Nuclear Submarine](Seafaring#sf14--nuclear-submarine "Nuclear Submarine · STANDARD · Atomic"), [NP05 Nuclear Weapons](#np05--nuclear-weapons "Nuclear Weapons · STANDARD · Atomic"), [NP07 Breeder Reactor](#np07--breeder-reactor "Breeder Reactor · UNCOMMON · Atomic"), [NP08 Thorium Reactor](#np08--thorium-reactor "Thorium Reactor · STANDARD · Atomic"), [NP11 Antimatter Production](#np11--antimatter-production "Antimatter Production · STANDARD · Space"), [RK08 Nuclear Thermal Rocket](Rocketry#rk08--nuclear-thermal-rocket "Nuclear Thermal Rocket · STANDARD · Space"), [ES06 Nuclear Fission Plant](Energy-Systems#es06--nuclear-fission-plant "Nuclear Fission Plant · CORE · Atomic")

### NP04 · Nuclear Fusion

- **Tier:** STANDARD · **Era:** Atomic
- **Prerequisites:** [NP02](#np02--atomic-model "Atomic Model · CORE · Modern") + [TH01](Thermodynamics#th01--laws-of-thermodynamics "Laws of Thermodynamics · CORE · Early Modern") + [EL11](Electricity#el11--superconductivity "Superconductivity · STANDARD · Atomic") (Superconductivity)
- **Unlocks:** The clean, abundant path — prerequisite for the Fusion Reactor ([ES08](Energy-Systems#es08--fusion-reactor "Fusion Reactor · STANDARD · Space")). **Dead-ends in FQ2-Impossible worlds (~25%)** and underperforms in FQ2-Marginal ones (~15%); when it fails, the Fission Deep Path ([NP-F01](#np-f01--advanced-fuel-cycles "Advanced Fuel Cycles · STANDARD · Atomic")–04) is the way forward, and the fissile economy becomes the atomic world's whole energy story.
- **Leads to:** [NP06 Thermonuclear Weapon](#np06--thermonuclear-weapon "Thermonuclear Weapon · STANDARD · Atomic"), [NP09 Compact Fusion](#np09--compact-fusion "Compact Fusion · RARE · Space"), [NP11 Antimatter Production](#np11--antimatter-production "Antimatter Production · STANDARD · Space"), [RK10 Fusion Drive](Rocketry#rk10--fusion-drive "Fusion Drive · STANDARD · Space"), [RK14 Bussard Ramjet](Rocketry#rk14--bussard-ramjet "Bussard Ramjet · RARE · Space"), [ES08 Fusion Reactor](Energy-Systems#es08--fusion-reactor "Fusion Reactor · STANDARD · Space")

### NP05 · Nuclear Weapons

- **Tier:** STANDARD · **Era:** Atomic
- **Prerequisites:** [NP03](#np03--nuclear-fission "Nuclear Fission · CORE · Atomic")
- **Unlocks:** **Manhattan Project** (national wonder — the canonical enabler); **Atomic Bomb** (unit; requires **Uranium**; `<when nuclear weapons are enabled>`). Deterrence is no mechanic — the bombs simply exist, as in the base game.
- **Leads to:** [NP06 Thermonuclear Weapon](#np06--thermonuclear-weapon "Thermonuclear Weapon · STANDARD · Atomic"), [RK13 Orion Nuclear Pulse](Rocketry#rk13--orion-nuclear-pulse "Orion Nuclear Pulse · RARE · Space"), [SE13 Planetary Defense](Space-Engineering#se13--planetary-defense "Planetary Defense · STANDARD · Space")

### NP06 · Thermonuclear Weapon

- **Tier:** STANDARD · **Era:** Atomic
- **Prerequisites:** [NP05](#np05--nuclear-weapons "Nuclear Weapons · STANDARD · Atomic") + [NP04](#np04--nuclear-fusion "Nuclear Fusion · STANDARD · Atomic")
- **Unlocks:** **Nuclear Missile** (unit; requires **Uranium**). Requires Fusion ([NP04](#np04--nuclear-fusion "Nuclear Fusion · STANDARD · Atomic")): in FQ2-Impossible worlds the hydrogen bomb never comes, and the fission bomb is the ceiling.
- **Notes:** Requires Nuclear Fusion ([NP04](#np04--nuclear-fusion "Nuclear Fusion · STANDARD · Atomic")), which dead-ends in FQ2-Impossible worlds.

### NP07 · Breeder Reactor

- **Tier:** UNCOMMON · **Era:** Atomic
- **Prerequisites:** [NP03](#np03--nuclear-fission "Nuclear Fission · CORE · Atomic")
- **Unlocks:** ⟨[+100]% [Uranium] resource production⟩ — the Arabian-Oil pattern: a reactor that makes more fuel than it burns doubles what every deposit yields.
- **Leads to:** [NP-F01 Advanced Fuel Cycles](#np-f01--advanced-fuel-cycles "Advanced Fuel Cycles · STANDARD · Atomic")

### NP08 · Thorium Reactor

- **Tier:** STANDARD · **Era:** Atomic
- **Prerequisites:** [NP03](#np03--nuclear-fission "Nuclear Fission · CORE · Atomic") (Nuclear Fission)
- **Unlocks:** **Thorium Reactor**ⁿ [625/3; requires a **Factory** in this city; +4 Production; ⟨[+10]% [Production] [in this city]⟩; needs **no Uranium**; ⟨Remove [{Power Plant} {non-[Thorium Reactor]}] [in this city]⟩ — a grid plant: ⟨Power Plant⟩ (tag)] — the route for the uranium-poor, and the safer one. (Civ V has no Thorium resource; the breakthrough itself is the gate.) **Competing Solution** ([§1.2](Competing-Solutions)): the alternative to Nuclear Fission Plant ([ES06](Energy-Systems#es06--nuclear-fission-plant "Nuclear Fission Plant · CORE · Atomic")), detour margin ×1.5 while Nuclear Fission Plant exists in this world; if Nuclear Fission Plant is discovered first this is never developed, and if it arrives later this *persists* — it needs no Uranium and cannot melt down.
- **Leads to:** [NP-F01 Advanced Fuel Cycles](#np-f01--advanced-fuel-cycles "Advanced Fuel Cycles · STANDARD · Atomic")

### NP09 · Compact Fusion

- **Tier:** RARE · **Era:** Space
- **Prerequisites:** [NP04](#np04--nuclear-fusion "Nuclear Fusion · STANDARD · Atomic") + [MS01](Materials-Science#ms01--composite-materials "Composite Materials · CORE · Atomic") + [EL12](Electricity#el12--room-temperature-superconductor "Room Temperature Superconductor · RARE · Atomic") (Room Temp Superconductor) — **cost ×4**
- **Unlocks:** **Compact Fusion Plant**ⁿ [a grid plant: ⟨Power Plant⟩ (tag); ⟨Remove [{Power Plant} {non-[Compact Fusion Plant]}] [in this city]⟩; 1125/6; requires a **Factory** in this city; +8 Production; ⟨[+15]% [Production] [in this city]⟩]; ⟨[+1] Movement &lt;for [Water] units>⟩ (fusion-powered hulls). Requires the Room-Temperature Superconductor ([EL12](Electricity#el12--room-temperature-superconductor "Room Temperature Superconductor · RARE · Atomic")).
- **Notes:** W18 — Capstone B, rare (where fusion works).

### NP10 · Cold Fusion

- **Tier:** RARE · **Era:** Atomic
- **Prerequisites:** [NP02](#np02--atomic-model "Atomic Model · CORE · Modern") + [EL02](Electricity#el02--voltaic-pile-battery "Voltaic Pile (Battery) · CORE · Early Modern") (Voltaic Pile — electrochemistry)
- **Unlocks:** **Cold Fusion Cell**ⁿ [625/3; +3 Production; +2 Happiness — clean, distributed, and needing no fuel]. Extremely hard to reach: deep investment in both Nuclear Physics and Electrochemistry.
- **Notes:** Speculative.

### NP11 · Antimatter Production

- **Tier:** STANDARD · **Era:** Space
- **Prerequisites:** ([NP04](#np04--nuclear-fusion "Nuclear Fusion · STANDARD · Atomic") or [NP03](#np03--nuclear-fission "Nuclear Fission · CORE · Atomic")) + [QP04](Quantum-Physics#qp04--particle-accelerator "Particle Accelerator · CORE · Atomic") (Particle Accelerator) — **cost ×2.5**
- **Unlocks:** ⟨Triggers a [Antimatter in Bulk] event⟩ on discovery — the Science Advisor reports that antimatter can be made and held, and the physicists turn to exotic matter. Prerequisite for Exotic Matter Synthesis ([QP11](Quantum-Physics#qp11--exotic-matter-synthesis "Exotic Matter Synthesis · STANDARD · Space")).
- **Notes:** W18 — Pool (left Tachyonic's build in balance round two).

### NP15 · Superconducting Storage Rings

- **Tier:** STANDARD · **Era:** Space
- **Prerequisites:** [EL11](Electricity#el11--superconductivity "Superconductivity · STANDARD · Atomic") + ([ES06](Energy-Systems#es06--nuclear-fission-plant "Nuclear Fission Plant · CORE · Atomic") or [ES14](Energy-Systems#es14--advanced-fission "Advanced Fission · STANDARD · Space") or [ES08](Energy-Systems#es08--fusion-reactor "Fusion Reactor · STANDARD · Space")) — **cost ×2.5**
- **Unlocks:** ⟨[+15]% [Science] &lt;in cities with a [Nuclear Physics Lab]>⟩ — antimatter is held in magnetic traps and storage rings, and the converter ring is one at ship scale.
- **Notes:** W18 — Pool; Tachyonic engineering — the converter ring (atomic worlds).
- **Leads to:** [NP16 Particle-Beam Weapons](#np16--particle-beam-weapons "Particle-Beam Weapons · STANDARD · Space")

### NP12 · Particle Laboratories

- **Tier:** STANDARD · **Era:** Space
- **Prerequisites:** [NP02](#np02--atomic-model "Atomic Model · CORE · Modern") + [QP04](Quantum-Physics#qp04--particle-accelerator "Particle Accelerator · CORE · Atomic") — **cost ×2.5**
- **Unlocks:** ⟨[+15]% Great Person generation [in all cities]⟩ — accelerator laboratories as a home for big science.
- **Notes:** W18 — Entry: opens the pool.
- **Leads to:** [NP13 Hardened Shelters](#np13--hardened-shelters "Hardened Shelters · STANDARD · Space")

### NP13 · Hardened Shelters

- **Tier:** STANDARD · **Era:** Space
- **Prerequisites:** [NP12](#np12--particle-laboratories "Particle Laboratories · STANDARD · Space") — **cost ×2.5**
- **Unlocks:** ⟨Population loss from nuclear attacks [-50]% [in all cities]⟩, ⟨Damage to garrison from nuclear attacks [-50]% [in all cities]⟩; fallback ⟨[+15]% Strength for cities &lt;when nuclear weapons are disabled>⟩.
- **Notes:** W18 — Pool.
- **Leads to:** [NP17 Particle-Beam Artillery](#np17--particle-beam-artillery "Particle-Beam Artillery · STANDARD · Space")

### NP16 · Particle-Beam Weapons

- **Tier:** STANDARD · **Era:** Space
- **Prerequisites:** [NP15](#np15--superconducting-storage-rings "Superconducting Storage Rings · STANDARD · Space") — **cost ×2.5**
- **Unlocks:** ⟨[+20]% Strength &lt;for [Siege] units>⟩ — beams strike; lasers (Optics) defend.
- **Notes:** W18 — First step of capstone A.
- **Leads to:** [NP17 Particle-Beam Artillery](#np17--particle-beam-artillery "Particle-Beam Artillery · STANDARD · Space")

### NP17 · Particle-Beam Artillery

- **Tier:** STANDARD · **Era:** Space
- **Prerequisites:** [NP16](#np16--particle-beam-weapons "Particle-Beam Weapons · STANDARD · Space") + [NP13](#np13--hardened-shelters "Hardened Shelters · STANDARD · Space") — **cost ×4**
- **Unlocks:** **Particle Beam Cannon**ⁿ [unit, Siege; statistics set at spec; a long-range siege unit].
- **Notes:** W18 — Capstone A.

## The Fission Deep Path

The deep fission path represents what happens when a civilisation pushes fission technology to its limits rather than pivoting to fusion. [NP-F01](#np-f01--advanced-fuel-cycles "Advanced Fuel Cycles · STANDARD · Atomic") is the gateway — the alternative in a Competing Solutions group whose primary is Nuclear Fusion ([NP04](#np04--nuclear-fusion "Nuclear Fusion · STANDARD · Atomic")). Discover fusion first and the deep fission path is never developed; reach advanced fuel cycles first and the chain opens and *persists* — its micro-reactors and endurance remain worth having after fusion arrives. But a civilisation that invests heavily in breeder reactors and thorium before fusion arrives may discover advanced fuel cycles — and from there, the rest of the chain follows. In FQ2-Impossible worlds Nuclear Fusion dead-ends — a dead-ended breakthrough obsoletes nothing — so the deep fission path can never be obsoleted.

### NP-F01 · Advanced Fuel Cycles

- **Tier:** STANDARD · **Era:** Atomic
- **Prerequisites:** [NP07](#np07--breeder-reactor "Breeder Reactor · UNCOMMON · Atomic") (Breeder Reactor) + ([NP08](#np08--thorium-reactor "Thorium Reactor · STANDARD · Atomic") Thorium Reactor, or [ES06](Energy-Systems#es06--nuclear-fission-plant "Nuclear Fission Plant · CORE · Atomic") Nuclear Fission Plant)
- **Unlocks:** ⟨[+50]% [Uranium] resource production⟩ (fuel from seawater). **Competing Solution** ([§1.2](Competing-Solutions)): the alternative to Nuclear Fusion ([NP04](#np04--nuclear-fusion "Nuclear Fusion · STANDARD · Atomic")), detour margin ×1.5 while Nuclear Fusion exists in this world; if Nuclear Fusion is discovered first this is never developed, and if it arrives later this *persists* — the deep fission chain it opens keeps its micro-reactors and endurance.
- **Notes:** Gateway to the deep fission chain.
- **Leads to:** [NP-F02 Micro-Fission Reactors](#np-f02--micro-fission-reactors "Micro-Fission Reactors · STANDARD · Atomic"), [NP-F03 Fission Fragment Propulsion](#np-f03--fission-fragment-propulsion "Fission Fragment Propulsion · STANDARD · Space"), [ES14 Advanced Fission](Energy-Systems#es14--advanced-fission "Advanced Fission · STANDARD · Space")

### NP-F02 · Micro-Fission Reactors

- **Tier:** STANDARD · **Era:** Atomic
- **Prerequisites:** [NP-F01](#np-f01--advanced-fuel-cycles "Advanced Fuel Cycles · STANDARD · Atomic") + [EN10](Electronics#en10--miniaturization "Miniaturization · STANDARD · Atomic") (Miniaturization)
- **Unlocks:** **Micro-Reactor**ⁿ [500/3; requires a **Factory** in this city; +3 Production; ⟨[+10]% [Production] [in this city]⟩; requires **Uranium**; ⟨Remove [{Power Plant} {non-[Micro-Reactor]}] [in this city]⟩ — a grid plant: ⟨Power Plant⟩ (tag) — power for the town that cannot afford the plant]; ⟨[+1] Movement &lt;for [Armored] units>⟩ (reactors small enough for a hull). Fusion civilisations never build these.
- **Leads to:** [NP-F04 Quantum Fission Cascade](#np-f04--quantum-fission-cascade "Quantum Fission Cascade · RARE · Space")

### NP-F03 · Fission Fragment Propulsion

- **Tier:** STANDARD · **Era:** Space
- **Prerequisites:** [NP-F01](#np-f01--advanced-fuel-cycles "Advanced Fuel Cycles · STANDARD · Atomic") + [RK02](Rocketry#rk02--liquid-fuel-rocket "Liquid Fuel Rocket · CORE · Modern") (Liquid Fuel Rocket) — **cost ×2.5**
- **Unlocks:** ⟨Propulsion⟩ (tag), counted toward the Boosters' propulsion by Orbital Mechanics ([RK04](Rocketry#rk04--orbital-mechanics "Orbital Mechanics · CORE · Atomic")) — the fission-fragment drive: more efficient than chemistry, longer-lived than fusion. The no-fusion road to the stars.
- **Notes:** W18 — Pool. The no-fusion path to deep space.

### NP-F04 · Quantum Fission Cascade

- **Tier:** RARE · **Era:** Space
- **Prerequisites:** [NP-F02](#np-f02--micro-fission-reactors "Micro-Fission Reactors · STANDARD · Atomic") + [QP02](Quantum-Physics#qp02--quantum-mechanics-formalism "Quantum Mechanics Formalism · CORE · Atomic") (Quantum Mechanics) — **cost ×4**
- **Unlocks:** **Cascade Reactor**ⁿ [a grid plant: ⟨Power Plant⟩ (tag); ⟨Remove [{Power Plant} {non-[Cascade Reactor]}] [in this city]⟩; 1125/6; requires a **Factory** in this city; +8 Production; ⟨[+15]% [Production] [in this city]⟩; requires **Uranium** — approaching fusion's density with fission's fuel]. The endgame energy of a fission-path civilisation.
- **Notes:** W18 — Capstone B, rare (the fission road).
