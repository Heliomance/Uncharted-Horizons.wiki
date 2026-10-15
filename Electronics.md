<sub>[Focus Areas](Focus-Areas) · Design document §3</sub>

**Available from:** [EL06](Electricity#el06--electric-generator "Electric Generator · CORE · Modern") + [EL03](Electricity#el03--electromagnetism "Electromagnetism · CORE · Early Modern")

*Also reachable in this focus (dual-path; home focus in parentheses): Room Temperature Superconductor ([EL12](Electricity#el12--room-temperature-superconductor "Room Temperature Superconductor · RARE · Atomic"), from [Electricity](Electricity)).*

**9 breakthroughs** — CORE 3 · STANDARD 4 · UNCOMMON 1 · RARE 1 — Modern – Atomic

**Builds on:** [Mechanics](Mechanics) (2) · [Chemistry](Chemistry) (2) · [Optics](Optics) (2) · [Electricity](Electricity) (3) · [Quintessic Physics](Quintessic-Physics) (3) · [Quantum Physics](Quantum-Physics) (2)

**Leads into:** [Farming](Farming) (1) · [Warfare](Warfare) (3) · [Philosophy and the Arts](Philosophy-and-the-Arts) (1) · [Medicine](Medicine) (1) · [Mechanics](Mechanics) (1) · [Computing](Computing) (4) · [Nuclear Physics](Nuclear-Physics) (1) · [Quintessic Physics](Quintessic-Physics) (1) · [Rocketry](Rocketry) (2) · [Aeronautics](Aeronautics) (2) · [Energy Systems](Energy-Systems) (1)

<sub>The numbers count prerequisite links between this focus and the other. [How to read the tables](Mechanical-Grounding#notation-in-the-unlocks-column).</sub>

## Overview

| ID | Breakthrough | Tier | Era | Prerequisites |
|---|---|---|---|---|
| [EN01](#en01--vacuum-tube) | Vacuum Tube | CORE | Modern | [EL03](Electricity#el03--electromagnetism "Electromagnetism · CORE · Early Modern") + [OP01](Optics#op01--glassmaking "Glassmaking · CORE · Ancient") (Glassmaking) |
| [EN02](#en02--transistor) | Transistor | CORE | Atomic | [EN01](#en01--vacuum-tube "Vacuum Tube · CORE · Modern") + [QP01](Quantum-Physics#qp01--wave-particle-duality "Wave-Particle Duality · CORE · Modern") (Wave-Particle Duality) |
| [EN03](#en03--integrated-circuit) | Integrated Circuit | CORE | Atomic | ([EN02](#en02--transistor "Transistor · CORE · Atomic") Transistor, or [QM-E03](Quintessic-Physics#qm-e03--resonant-state-computing "Resonant-State Computing · CORE · Atomic") Resonant-State Computing) + [MC10](Mechanics#mc10--precision-machining "Precision Machining · CORE · Early Modern") (Precision Machining) |
| [EN04](#en04--radar) | Radar | STANDARD | Modern | [EN01](#en01--vacuum-tube "Vacuum Tube · CORE · Modern") + [EL09](Electricity#el09--wireless-transmission "Wireless Transmission · STANDARD · Modern") (Wireless) |
| [EN06](#en06--semiconductor-mastery) | Semiconductor Mastery | STANDARD | Atomic | (([EN02](#en02--transistor "Transistor · CORE · Atomic") Transistor + [CH11](Chemistry#ch11--polymer-science "Polymer Science · CORE · Modern") Polymer) or [QM-E03](Quintessic-Physics#qm-e03--resonant-state-computing "Resonant-State Computing · CORE · Atomic") Resonant-State Computing) + [CH06](Chemistry#ch06--periodic-table "Periodic Table · CORE · Modern") (Periodic Table — crystallography) |
| [EN07](#en07--mems) | MEMS | UNCOMMON | Atomic | [EN03](#en03--integrated-circuit "Integrated Circuit · CORE · Atomic") + [MC12](Mechanics#mc12--robotics "Robotics · STANDARD · Atomic") (Robotics) |
| [EN09](#en09--spintronics) | Spintronics | RARE | Atomic | [EN06](#en06--semiconductor-mastery "Semiconductor Mastery · STANDARD · Atomic") + [QP02](Quantum-Physics#qp02--quantum-mechanics-formalism "Quantum Mechanics Formalism · CORE · Atomic") (Quantum Mechanics) |
| [EN10](#en10--miniaturization) | Miniaturization | STANDARD | Atomic | ([EN02](#en02--transistor "Transistor · CORE · Atomic") Transistor, or [QM-E03](Quintessic-Physics#qm-e03--resonant-state-computing "Resonant-State Computing · CORE · Atomic") Resonant-State Computing) + [EN03](#en03--integrated-circuit "Integrated Circuit · CORE · Atomic") + [EN06](#en06--semiconductor-mastery "Semiconductor Mastery · STANDARD · Atomic") — **cost ×2.5 in Elemental worlds** |
| [EN11](#en11--radio) | Radio | STANDARD | Modern | [EN01](#en01--vacuum-tube "Vacuum Tube · CORE · Modern") + [EL09](Electricity#el09--wireless-transmission "Wireless Transmission · STANDARD · Modern") + [OP02](Optics#op02--lens-grinding "Lens Grinding · CORE · Medieval") (Lens Grinding) |

## Prerequisite map

```mermaid
flowchart LR
  n_EN01["EN01 Vacuum Tube"]:::CORE
  n_EN02["EN02 Transistor"]:::CORE
  n_EN03["EN03 Integrated Circuit"]:::CORE
  n_EN07["EN07 MEMS"]:::UNCOMMON
  n_EN10["EN10 Miniaturization"]:::STANDARD
  n_EN06["EN06 Semiconductor Mastery"]:::STANDARD
  n_EN09["EN09 Spintronics"]:::RARE
  n_EN04["EN04 Radar"]:::STANDARD
  n_EN11["EN11 Radio"]:::STANDARD
  n_EN01 --> n_EN02
  n_EN02 -.-> n_EN03
  n_EN01 --> n_EN04
  n_EN02 -.-> n_EN06
  n_EN03 --> n_EN07
  n_EN06 --> n_EN09
  n_EN03 --> n_EN10
  n_EN06 --> n_EN10
  n_EN02 -.-> n_EN10
  n_EN01 --> n_EN11
  classDef CORE fill:#dbeafe,stroke:#1d4ed8,color:#0b1b3b
  classDef STANDARD fill:#f1f5f9,stroke:#64748b,color:#0f172a
  classDef UNCOMMON fill:#dcfce7,stroke:#15803d,color:#052e16
  classDef RARE fill:#fef3c7,stroke:#b45309,color:#3b2005
  classDef UNIQUE fill:#fae8ff,stroke:#a21caf,color:#3b0a3f
```

<sub>Prerequisites within this focus. Box colour is the tier (blue CORE, grey STANDARD, green UNCOMMON, amber RARE, purple UNIQUE); dotted arrows are alternatives (“or”); a line can pass behind another box, so follow it from its start. 9 of these 9 breakthroughs also need breakthroughs from other foci, which the overview above lists.</sub>

## Breakthroughs

### EN01 · Vacuum Tube

- **Tier:** CORE · **Era:** Modern
- **Prerequisites:** [EL03](Electricity#el03--electromagnetism "Electromagnetism · CORE · Early Modern") + [OP01](Optics#op01--glassmaking "Glassmaking · CORE · Ancient") (Glassmaking)
- **Unlocks:** ⟨[+15]% Production when constructing [Air] units [in all cities]⟩ — valve radios and instruments in every cockpit. Prerequisite for Radar ([EN04](#en04--radar "Radar · STANDARD · Modern")) and Radio ([EN11](#en11--radio "Radio · STANDARD · Modern"), with television). Shared craft in every world, and named as in ours: a heated metal boils electric fire into the evacuated bulb and a charged grid steers it. (The crystal rectifier is likewise shared; in a Process world it passes flow along the generative cycle's arrow.)
- **Notes:** Shared craft: a heated metal boils electric fire into the evacuated bulb and a charged grid steers it — amplification works in every world. (The crystal rectifier is likewise shared: a junction passes flow one way; in a Process world that way is the generative cycle's arrow.)
- **Leads to:** [PH10 Information Theory](Philosophy-and-the-Arts#ph10--information-theory "Information Theory · CORE · Atomic"), [EN02 Transistor](#en02--transistor "Transistor · CORE · Atomic"), [EN04 Radar](#en04--radar "Radar · STANDARD · Modern"), [EN11 Radio](#en11--radio "Radio · STANDARD · Modern"), [CP13 Analog Computing Mastery](Computing#cp13--analog-computing-mastery "Analog Computing Mastery · STANDARD · Modern"), [QM-E03 Resonant-State Computing](Quintessic-Physics#qm-e03--resonant-state-computing "Resonant-State Computing · CORE · Atomic")

### EN02 · Transistor

- **Tier:** CORE · **Era:** Atomic
- **Prerequisites:** [EN01](#en01--vacuum-tube "Vacuum Tube · CORE · Modern") + [QP01](Quantum-Physics#qp01--wave-particle-duality "Wave-Particle Duality · CORE · Modern") (Wave-Particle Duality)
- **Unlocks:** *Unlocks* **[Computing](Computing)** focus (the atomic route). Atomic worlds only — the semiconductor is a quantum device.
- **Notes:** Most important electronics breakthrough.
- **Leads to:** [EN03 Integrated Circuit](#en03--integrated-circuit "Integrated Circuit · CORE · Atomic"), [EN06 Semiconductor Mastery](#en06--semiconductor-mastery "Semiconductor Mastery · STANDARD · Atomic"), [EN10 Miniaturization](#en10--miniaturization "Miniaturization · STANDARD · Atomic"), [CP01 Programmable Computer](Computing#cp01--programmable-computer "Programmable Computer · CORE · Atomic")

### EN03 · Integrated Circuit

- **Tier:** CORE · **Era:** Atomic
- **Prerequisites:** ([EN02](#en02--transistor "Transistor · CORE · Atomic") Transistor, or [QM-E03](Quintessic-Physics#qm-e03--resonant-state-computing "Resonant-State Computing · CORE · Atomic") Resonant-State Computing) + [MC10](Mechanics#mc10--precision-machining "Precision Machining · CORE · Early Modern") (Precision Machining)
- **Unlocks:** **Microchip Foundry**ⁿ [375/2; +3 Gold; requires **Rare Earths**]. Many switching elements cut into one piece — in every world, and under the same name; what is integrated differs by world, not what it is called.
- **Leads to:** [WA20 Drone Warfare](Warfare#wa20--drone-warfare "Drone Warfare · CORE · Atomic"), [WA21 Powered Armor](Warfare#wa21--powered-armor "Powered Armor · RARE · Atomic"), [MD12 Cybernetic Enhancement](Medicine#md12--cybernetic-enhancement "Cybernetic Enhancement · RARE · Atomic"), [MC12 Robotics](Mechanics#mc12--robotics "Robotics · STANDARD · Atomic"), [EN07 MEMS](#en07--mems "MEMS · UNCOMMON · Atomic"), [EN10 Miniaturization](#en10--miniaturization "Miniaturization · STANDARD · Atomic"), [CP11 Neural Interface](Computing#cp11--neural-interface "Neural Interface · RARE · Atomic"), [RK05 Satellite Technology](Rocketry#rk05--satellite-technology "Satellite Technology · CORE · Atomic")

### EN04 · Radar

- **Tier:** STANDARD · **Era:** Modern
- **Prerequisites:** [EN01](#en01--vacuum-tube "Vacuum Tube · CORE · Modern") + [EL09](Electricity#el09--wireless-transmission "Wireless Transmission · STANDARD · Modern") (Wireless)
- **Unlocks:** **Anti-Aircraft Gun**, **Fighter**, **Bomber**, **Paratrooper** (units — canonical Radar; Fighter and Bomber require **Oil**); **Radar Station**ⁿ [125/1; cityStrength +5].
- **Leads to:** [AE07 Stealth Technology](Aeronautics#ae07--stealth-technology "Stealth Technology · UNCOMMON · Atomic")

### EN06 · Semiconductor Mastery

- **Tier:** STANDARD · **Era:** Atomic
- **Prerequisites:** (([EN02](#en02--transistor "Transistor · CORE · Atomic") Transistor + [CH11](Chemistry#ch11--polymer-science "Polymer Science · CORE · Modern") Polymer) or [QM-E03](Quintessic-Physics#qm-e03--resonant-state-computing "Resonant-State Computing · CORE · Atomic") Resonant-State Computing) + [CH06](Chemistry#ch06--periodic-table "Periodic Table · CORE · Modern") (Periodic Table — crystallography)
- **Unlocks:** Two faces, unequal — and that is the point. *Atomic:* **Fab**ⁿ [500/3; requires a **Microchip Foundry** in this city; +4 Gold; requires **Rare Earths**; ⟨Remove [Neuromorphic Foundry] [in this city]⟩] — Moore's law begins, and belongs to silicon. *Elemental:* **Resonant Crystal Works**ⁿ [250/1; +2 Gold; requires **Rare Earths**] — a flawless switching crystal, but one that does not shrink: *"computation in this world is slower to miniaturise than silicon"* (Model I §7). In elemental worlds the breakthrough is **Resonant Crystal Mastery** — not a rename but a different craft: the crystal switches by resonance, not as a semiconductor, and it does not shrink.
- **Notes:** Silicon or resonant crystal — the craft of growing a flawless switching substrate is the same craft.
- **Leads to:** [FA11 Vertical Farming](Farming#fa11--vertical-farming "Vertical Farming · UNCOMMON · Space"), [EN09 Spintronics](#en09--spintronics "Spintronics · RARE · Atomic"), [EN10 Miniaturization](#en10--miniaturization "Miniaturization · STANDARD · Atomic"), [CP09 Artificial General Intelligence](Computing#cp09--artificial-general-intelligence "Artificial General Intelligence · UNCOMMON · Space"), [ES07 Solar Panel](Energy-Systems#es07--solar-panel "Solar Panel · STANDARD · Atomic")

### EN07 · MEMS

- **Tier:** UNCOMMON · **Era:** Atomic
- **Prerequisites:** [EN03](#en03--integrated-circuit "Integrated Circuit · CORE · Atomic") + [MC12](Mechanics#mc12--robotics "Robotics · STANDARD · Atomic") (Robotics)
- **Unlocks:** ⟨[-10]% maintenance cost for [All] buildings [in all cities]⟩ — buildings that sense themselves.

### EN09 · Spintronics

- **Tier:** RARE · **Era:** Atomic
- **Prerequisites:** [EN06](#en06--semiconductor-mastery "Semiconductor Mastery · STANDARD · Atomic") + [QP02](Quantum-Physics#qp02--quantum-mechanics-formalism "Quantum Mechanics Formalism · CORE · Atomic") (Quantum Mechanics)
- **Unlocks:** ⟨[+2 Science] from all [Fab] buildings⟩; ⟨[+2 Science] from all [Research Lab] buildings⟩ — memory that needs no power. Atomic worlds only.

### EN10 · Miniaturization

- **Tier:** STANDARD · **Era:** Atomic
- **Prerequisites:** ([EN02](#en02--transistor "Transistor · CORE · Atomic") Transistor, or [QM-E03](Quintessic-Physics#qm-e03--resonant-state-computing "Resonant-State Computing · CORE · Atomic") Resonant-State Computing) + [EN03](#en03--integrated-circuit "Integrated Circuit · CORE · Atomic") + [EN06](#en06--semiconductor-mastery "Semiconductor Mastery · STANDARD · Atomic") — **cost ×2.5 in Elemental worlds**
- **Unlocks:** ⟨[+1 Happiness] [in all cities]⟩ (everyone carries a computer); ⟨[+25]% spy effectiveness [in all cities]⟩ (`<when espionage is enabled>`). Requires **Rare Earths**. Possible in every world, but a pocket-sized resonance computer is *"slower to miniaturise than silicon"* (Model I §7), so Elemental worlds pay two and a half times the Insight — the clearest use of the cost-multiplier lever. Prerequisite for Powered Armour ([WA21](Warfare#wa21--powered-armor "Powered Armor · RARE · Atomic")), which therefore arrives late, not never, in Elemental worlds.
- **Leads to:** [WA21 Powered Armor](Warfare#wa21--powered-armor "Powered Armor · RARE · Atomic"), [NP-F02 Micro-Fission Reactors](Nuclear-Physics#np-f02--micro-fission-reactors "Micro-Fission Reactors · STANDARD · Atomic"), [AE11 Electric Aviation](Aeronautics#ae11--electric-aviation "Electric Aviation · UNCOMMON · Atomic")

### EN11 · Radio

- **Tier:** STANDARD · **Era:** Modern
- **Prerequisites:** [EN01](#en01--vacuum-tube "Vacuum Tube · CORE · Modern") + [EL09](Electricity#el09--wireless-transmission "Wireless Transmission · STANDARD · Modern") + [OP02](Optics#op02--lens-grinding "Lens Grinding · CORE · Medieval") (Lens Grinding)
- **Unlocks:** **Broadcast Tower**; **Eiffel Tower** (world wonder); **National Intelligence Agency** (national wonder). The world in every home. ⟨[+2 Gold] from all [Broadcast Tower] buildings⟩ — advertising revenue; **Sydney Opera House**, **CN Tower** (world wonders); ⟨Resting point for Influence with City-States is increased by [10]⟩ — soft power, broadcast by sound and then by picture (Television, merged here in v3.103, with Mass Media merged into it in v3.100).
- **Notes:** Relocated from the former Communications focus.
- **Leads to:** [RK16 Satellite Communications](Rocketry#rk16--satellite-communications "Satellite Communications · STANDARD · Atomic")
