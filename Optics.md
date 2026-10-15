<sub>[Focus Areas](Focus-Areas) · Design document §3</sub>

**Available from:** [OP01](#op01--glassmaking "Glassmaking · CORE · Ancient") (Glassmaking) + [MA01](Mathematics#ma01--geometry "Geometry · CORE · Ancient") (Geometry)

**7 breakthroughs** — CORE 5 · STANDARD 1 · RARE 1 — Ancient – Atomic

**Builds on:** [Fire](Fire) (2) · [Social Organization](Social-Organization) (1) · [Mathematics](Mathematics) (1) · [Philosophy and the Arts](Philosophy-and-the-Arts) (1) · [Chemistry](Chemistry) (1) · [Quintessic Physics](Quintessic-Physics) (1) · [Quantum Physics](Quantum-Physics) (1)

**Leads into:** [Farming](Farming) (1) · [Seafaring](Seafaring) (1) · [Medicine](Medicine) (2) · [Chemistry](Chemistry) (2) · [Electronics](Electronics) (2) · [Nuclear Physics](Nuclear-Physics) (1) · [Quintessic Physics](Quintessic-Physics) (1) · [Quantum Physics](Quantum-Physics) (2) · [Relativity & Cosmology](Relativity-and-Cosmology) (1) · [Rocketry](Rocketry) (1) · [Materials Science](Materials-Science) (1) · [Genetics](Genetics) (1) · [Space Engineering](Space-Engineering) (1) · [Energy Systems](Energy-Systems) (1)

<sub>The numbers count prerequisite links between this focus and the other. [How to read the tables](Mechanical-Grounding#notation-in-the-unlocks-column).</sub>

## Overview

| ID | Breakthrough | Tier | Era | Prerequisites |
|---|---|---|---|---|
| [OP01](#op01--glassmaking) | Glassmaking | CORE | Ancient | [F02](Fire#f02--kiln-construction "Kiln Construction · CORE · Primitive") (Kiln Construction) + ([F03](Fire#f03--charcoal-production "Charcoal Production · CORE · Primitive") (Charcoal Production — potash from wood ash) or Desert/coast tile in territory) |
| [OP02](#op02--lens-grinding) | Lens Grinding | CORE | Medieval | [OP01](#op01--glassmaking "Glassmaking · CORE · Ancient") + [MA01](Mathematics#ma01--geometry "Geometry · CORE · Ancient") (Geometry) |
| [OP03](#op03--telescope) | Telescope | CORE | Early Modern | [OP02](#op02--lens-grinding "Lens Grinding · CORE · Medieval") |
| [OP07](#op07--laser) | Laser | CORE | Atomic | [OP02](#op02--lens-grinding "Lens Grinding · CORE · Medieval") + ([QP02](Quantum-Physics#qp02--quantum-mechanics-formalism "Quantum Mechanics Formalism · CORE · Atomic") Quantum Mechanics, or [QM-E03](Quintessic-Physics#qm-e03--resonant-state-computing "Resonant-State Computing · CORE · Atomic") Resonant-State Computing) |
| [OP08](#op08--spectroscopy) | Spectroscopy | CORE | Modern | [OP03](#op03--telescope "Telescope · CORE · Early Modern") + [CH06](Chemistry#ch06--periodic-table "Periodic Table · CORE · Modern") (Periodic Table) |
| [OP09](#op09--ibn-al-haythams-optics) | Ibn al-Haytham's Optics | RARE | Medieval | [OP01](#op01--glassmaking "Glassmaking · CORE · Ancient") + [PH01](Philosophy-and-the-Arts#ph01--formal-logic "Formal Logic · CORE · Classical") (Formal Logic) |
| [OP10](#op10--semaphore) | Semaphore | STANDARD | Early Modern | [OP03](#op03--telescope "Telescope · CORE · Early Modern") (Telescope) + [SO04](Social-Organization#so04--writing "Writing · CORE · Ancient") |

## Prerequisite map

```mermaid
flowchart LR
  n_OP01["OP01 Glassmaking"]:::CORE
  n_OP02["OP02 Lens Grinding"]:::CORE
  n_OP03["OP03 Telescope"]:::CORE
  n_OP08["OP08 Spectroscopy"]:::CORE
  n_OP10["OP10 Semaphore"]:::STANDARD
  n_OP07["OP07 Laser"]:::CORE
  n_OP09["OP09 Ibn al-Haytham's Optics"]:::RARE
  n_OP01 --> n_OP02
  n_OP02 --> n_OP03
  n_OP02 --> n_OP07
  n_OP03 --> n_OP08
  n_OP01 --> n_OP09
  n_OP03 --> n_OP10
  classDef CORE fill:#dbeafe,stroke:#1d4ed8,color:#0b1b3b
  classDef STANDARD fill:#f1f5f9,stroke:#64748b,color:#0f172a
  classDef UNCOMMON fill:#dcfce7,stroke:#15803d,color:#052e16
  classDef RARE fill:#fef3c7,stroke:#b45309,color:#3b2005
  classDef UNIQUE fill:#fae8ff,stroke:#a21caf,color:#3b0a3f
```

<sub>Prerequisites within this focus. Box colour is the tier (blue CORE, grey STANDARD, green UNCOMMON, amber RARE, purple UNIQUE); dotted arrows are alternatives (“or”); a line can pass behind another box, so follow it from its start. 6 of these 7 breakthroughs also need breakthroughs from other foci, which the overview above lists.</sub>

## Breakthroughs

### OP01 · Glassmaking

- **Tier:** CORE · **Era:** Ancient
- **Prerequisites:** [F02](Fire#f02--kiln-construction "Kiln Construction · CORE · Primitive") (Kiln Construction) + ([F03](Fire#f03--charcoal-production "Charcoal Production · CORE · Primitive") (Charcoal Production — potash from wood ash) or Desert/coast tile in territory)
- **Unlocks:** ⟨[+15]% Production when constructing [Lighthouse] buildings [in all cities]⟩ — glass for the lantern. Two traditions: soda glass, fluxed with natron or the ash of salt-loving plants from desert and shore (Egypt, Rome, Venice); and potash glass, fluxed with wood ash, the forest glass of inland Europe (Theophilus, c. 1120: two parts beechwood ash to one of sand washed from a river), later Bohemian crystal. The silica is everywhere: river sand, crushed quartz pebbles, sandstone (Civ V has no Sand resource).
- **Notes:** Inland China made glass with lead and barium (Warring States).
- **Leads to:** [FA09 Greenhouse Cultivation](Farming#fa09--greenhouse-cultivation "Greenhouse Cultivation · UNCOMMON · Early Modern"), [SF13 Submarine](Seafaring#sf13--submarine "Submarine · STANDARD · Modern"), [OP02 Lens Grinding](#op02--lens-grinding "Lens Grinding · CORE · Medieval"), [OP09 Ibn al-Haytham's Optics](#op09--ibn-al-haythams-optics "Ibn al-Haytham's Optics · RARE · Medieval"), [EN01 Vacuum Tube](Electronics#en01--vacuum-tube "Vacuum Tube · CORE · Modern"), [SE01 Life Support Systems](Space-Engineering#se01--life-support-systems "Life Support Systems · STANDARD · Atomic")

### OP02 · Lens Grinding

- **Tier:** CORE · **Era:** Medieval
- **Prerequisites:** [OP01](#op01--glassmaking "Glassmaking · CORE · Ancient") + [MA01](Mathematics#ma01--geometry "Geometry · CORE · Ancient") (Geometry)
- **Unlocks:** ⟨[+1 Science] from every [Scientist]⟩ — spectacles double a scholar's working life. ⟨[+1 Culture] from every [Artist]⟩ — the projected image, traced (Camera Obscura, merged here in v3.101: the same lenses, the same era).
- **Leads to:** [OP03 Telescope](#op03--telescope "Telescope · CORE · Early Modern"), [OP07 Laser](#op07--laser "Laser · CORE · Atomic"), [EN11 Radio](Electronics#en11--radio "Radio · STANDARD · Modern")

### OP03 · Telescope

- **Tier:** CORE · **Era:** Early Modern
- **Prerequisites:** [OP02](#op02--lens-grinding "Lens Grinding · CORE · Medieval")
- **Unlocks:** **Observatory**; ⟨[+1] Sight &lt;for [Water] units>⟩ (spotting). ⟨[-25]% enemy spy effectiveness [in all cities]⟩ (`<when espionage is enabled>` — forensics): the same lens-makers made both, Janssen around 1590 (Microscope, merged here in v3.105). Unlocks the Germ Theory path ([MD05](Medicine#md05--germ-theory "Germ Theory · CORE · Modern")).
- **Leads to:** [MD05 Germ Theory](Medicine#md05--germ-theory "Germ Theory · CORE · Modern"), [MD20 Phage Therapy](Medicine#md20--phage-therapy "Phage Therapy · STANDARD · Modern"), [CH14 Photochemistry](Chemistry#ch14--photochemistry "Photochemistry · UNCOMMON · Modern"), [OP08 Spectroscopy](#op08--spectroscopy "Spectroscopy · CORE · Modern"), [OP10 Semaphore](#op10--semaphore "Semaphore · STANDARD · Early Modern"), [QP01 Wave-Particle Duality](Quantum-Physics#qp01--wave-particle-duality "Wave-Particle Duality · CORE · Modern"), [GN02 DNA Structure](Genetics#gn02--dna-structure "DNA Structure · STANDARD · Atomic")

### OP07 · Laser

- **Tier:** CORE · **Era:** Atomic
- **Prerequisites:** [OP02](#op02--lens-grinding "Lens Grinding · CORE · Medieval") + ([QP02](Quantum-Physics#qp02--quantum-mechanics-formalism "Quantum Mechanics Formalism · CORE · Atomic") Quantum Mechanics, or [QM-E03](Quintessic-Physics#qm-e03--resonant-state-computing "Resonant-State Computing · CORE · Atomic") Resonant-State Computing)
- **Unlocks:** Coherent light — a *phenomenon*, dual-framed by account. *Atomic:* stimulated emission (quantum). *Elemental:* a resonant cavity forces the aether / fire-phase into a single pure mode — a "Resonant Ray" (Substance) / "Harmonic Ray" (Process), drawing on [QM-E03](Quintessic-Physics#qm-e03--resonant-state-computing "Resonant-State Computing · CORE · Atomic"). Either way: ⟨[+10]% Strength &lt;for [Ranged] units>⟩ (laser targeting).
- **Notes:** Light forced into a single voice — whether by quantum leap or by resonance.
- **Leads to:** [QP07 Quantum Entanglement Mastery](Quantum-Physics#qp07--quantum-entanglement-mastery "Quantum Entanglement Mastery · CORE · Space"), [RC03 Gravitational Waves Detection](Relativity-and-Cosmology#rc03--gravitational-waves-detection "Gravitational Waves Detection · STANDARD · Atomic"), [RK11 Solar Sail](Rocketry#rk11--solar-sail "Solar Sail · UNCOMMON · Space"), [MS03 Metamaterials](Materials-Science#ms03--metamaterials "Metamaterials · UNCOMMON · Atomic"), [ES11 Beamed Power](Energy-Systems#es11--beamed-power "Beamed Power · UNCOMMON · Space")

### OP08 · Spectroscopy

- **Tier:** CORE · **Era:** Modern
- **Prerequisites:** [OP03](#op03--telescope "Telescope · CORE · Early Modern") + [CH06](Chemistry#ch06--periodic-table "Periodic Table · CORE · Modern") (Periodic Table)
- **Unlocks:** ⟨[+1 Gold] from [Mine] tiles [in all cities]⟩ — ore composition read without sampling. Prerequisite for Radioactivity ([NP01](Nuclear-Physics#np01--radioactivity "Radioactivity · CORE · Modern")) and Limiting Fineness ([QM-E14](Quintessic-Physics#qm-e14--limiting-fineness "Limiting Fineness · CORE · Modern")).
- **Leads to:** [CH28 Helium Extraction](Chemistry#ch28--helium-extraction "Helium Extraction · UNCOMMON · Modern"), [NP01 Radioactivity](Nuclear-Physics#np01--radioactivity "Radioactivity · CORE · Modern"), [QM-E14 Limiting Fineness](Quintessic-Physics#qm-e14--limiting-fineness "Limiting Fineness · CORE · Modern")

### OP09 · Ibn al-Haytham's Optics

- **Tier:** RARE · **Era:** Medieval
- **Prerequisites:** [OP01](#op01--glassmaking "Glassmaking · CORE · Ancient") + [PH01](Philosophy-and-the-Arts#ph01--formal-logic "Formal Logic · CORE · Classical") (Formal Logic)
- **Unlocks:** **Optics Academy**ⁿ [35/0; Scientist ×1]; +15% Insight to Optics; *reveals* the Scientific Method ([PH04](Philosophy-and-the-Arts#ph04--scientific-method "Scientific Method · CORE · Early Modern")) as a concept.
- **Notes:** Islamic Golden Age. A purely intellectual breakthrough — reclassified as RARE rather than UNIQUE since it has no environmental basis.

### OP10 · Semaphore

- **Tier:** STANDARD · **Era:** Early Modern
- **Prerequisites:** [OP03](#op03--telescope "Telescope · CORE · Early Modern") (Telescope) + [SO04](Social-Organization#so04--writing "Writing · CORE · Ancient")
- **Unlocks:** **Semaphore Tower**ⁿ [improvement on Hill; 5 turns; ⟨[+2] Sight⟩; ⟨Gives a defensive bonus of [15]%⟩] — a message across a province in an afternoon.
- **Notes:** Relocated from the former Communications focus.
