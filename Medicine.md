<sub>[Focus Areas](Focus-Areas) · Design document §3</sub>

**Available from:** [G03](Foraging#g03--herbal-medicine "Herbal Medicine · CORE · Primitive") (Herbal Medicine) + [SO04](Social-Organization#so04--writing "Writing · CORE · Ancient") (Writing)

**22 breakthroughs** — CORE 3 · STANDARD 12 · UNCOMMON 3 · RARE 2 · UNIQUE 2 — Ancient – Space

**Builds on:** [Foraging](Foraging) (5) · [Observation](Observation) (2) · [Social Organization](Social-Organization) (2) · [Animal Husbandry](Animal-Husbandry) (1) · [Philosophy and the Arts](Philosophy-and-the-Arts) (3) · [Water Management](Water-Management) (1) · [Mechanics](Mechanics) (1) · [Thermodynamics](Thermodynamics) (1) · [Chemistry](Chemistry) (4) · [Optics](Optics) (2) · [Electronics](Electronics) (1) · [Materials Science](Materials-Science) (1) · [Genetics](Genetics) (3)

**Leads into:** [Animal Husbandry](Animal-Husbandry) (1) · [Computing](Computing) (1) · [Genetics](Genetics) (4) · [Space Engineering](Space-Engineering) (1)

<sub>The numbers count prerequisite links between this focus and the other. [How to read the tables](Mechanical-Grounding#notation-in-the-unlocks-column).</sub>

## Overview

| ID | Breakthrough | Tier | Era | Prerequisites |
|---|---|---|---|---|
| [MD01](#md01--surgical-techniques) | Surgical Techniques | STANDARD | Ancient | [G03](Foraging#g03--herbal-medicine "Herbal Medicine · CORE · Primitive") (Herbal Medicine) |
| [MD02](#md02--quarantine-protocols) | Quarantine Protocols | STANDARD | Classical | [MD01](#md01--surgical-techniques "Surgical Techniques · STANDARD · Ancient") + [SO08](Social-Organization#so08--census "Census · STANDARD · Classical") (Census) |
| [MD03](#md03--anatomy-study) | Anatomy Study | CORE | Classical | [O03](Observation#o03--animal-behavior-study "Animal Behavior Study · CORE · Primitive") (Animal Behavior Study) + [G03](Foraging#g03--herbal-medicine "Herbal Medicine · CORE · Primitive") (Herbal Medicine) + [O06](Observation#o06--natural-philosophy "Natural Philosophy · CORE · Classical") (Natural Philosophy — Alcmaeon's and Aristotle's dissections) |
| [MD04](#md04--vaccination) | Vaccination | STANDARD | Early Modern | [MD03](#md03--anatomy-study "Anatomy Study · CORE · Classical") + [AH02](Animal-Husbandry#ah02--herd-animal-domestication "Herd Animal Domestication · CORE · Primitive") (Herd Animal Domestication — the milkmaid observation) + [PH04](Philosophy-and-the-Arts#ph04--scientific-method "Scientific Method · CORE · Early Modern") (Scientific Method — Jenner's trial) |
| [MD05](#md05--germ-theory) | Germ Theory | CORE | Modern | [MD03](#md03--anatomy-study "Anatomy Study · CORE · Classical") + [PH04](Philosophy-and-the-Arts#ph04--scientific-method "Scientific Method · CORE · Early Modern") (Scientific Method) + [OP03](Optics#op03--telescope "Telescope · CORE · Early Modern") (Telescope — the microscope) |
| [MD06](#md06--antibiotics) | Antibiotics | STANDARD | Atomic | [MD05](#md05--germ-theory "Germ Theory · CORE · Modern") (Germ Theory validated) + [CH07](Chemistry#ch07--organic-chemistry "Organic Chemistry · CORE · Modern") (Organic Chemistry) |
| [MD07](#md07--anaesthesia) | Anaesthesia | STANDARD | Modern | [MD01](#md01--surgical-techniques "Surgical Techniques · STANDARD · Ancient") + [CH04](Chemistry#ch04--distillation "Distillation · CORE · Medieval") (Distillation) + [CH05](Chemistry#ch05--oxygen-theory "Oxygen Theory · CORE · Early Modern") (Oxygen Theory — the pneumatic chemists' gases) |
| [MD08](#md08--prosthetics) | Prosthetics | UNCOMMON | Modern | [MD03](#md03--anatomy-study "Anatomy Study · CORE · Classical") + [MC03](Mechanics#mc03--gearing "Gearing · CORE · Classical") (Gearing) |
| [MD09](#md09--trepanation-tradition) | Trepanation Tradition | RARE | Ancient | [MD01](#md01--surgical-techniques "Surgical Techniques · STANDARD · Ancient") |
| [MD10](#md10--traditional-medicine-integration) | Traditional Medicine Integration | UNIQUE | Classical | [G03](Foraging#g03--herbal-medicine "Herbal Medicine · CORE · Primitive") + [MD03](#md03--anatomy-study "Anatomy Study · CORE · Classical") + Diverse biome (3+ terrain types) |
| [MD11](#md11--gene-therapy) | Gene Therapy | STANDARD | Atomic | [GN03](Genetics#gn03--genetic-engineering "Genetic Engineering · STANDARD · Atomic") (Genetic Engineering) + [MASS_MEDICINE](Foundational-Questions#understanding-tokens) token ([MD06](#md06--antibiotics "Antibiotics · STANDARD · Atomic") germ, [MD18](#md18--humoral-pharmacology "Humoral Pharmacology · STANDARD · Modern") humoral, or [MD16](#md16--miasma-engineering "Miasma Engineering · STANDARD · Modern") miasma) |
| [MD12](#md12--cybernetic-enhancement) | Cybernetic Enhancement | RARE | Atomic | [MD08](#md08--prosthetics "Prosthetics · UNCOMMON · Modern") + [EN03](Electronics#en03--integrated-circuit "Integrated Circuit · CORE · Atomic") (Integrated Circuit) + [MS01](Materials-Science#ms01--composite-materials "Composite Materials · CORE · Atomic") (Composites) |
| [MD13](#md13--cryogenic-preservation) | Cryogenic Preservation | UNCOMMON | Space | [MD11](#md11--gene-therapy "Gene Therapy · STANDARD · Atomic") + [TH02](Thermodynamics#th02--refrigeration "Refrigeration · STANDARD · Modern") (Refrigeration — cryogenics) |
| [MD14](#md14--hot-spring-healing-tradition) | Hot Spring Healing Tradition | UNIQUE | Ancient | [G03](Foraging#g03--herbal-medicine "Herbal Medicine · CORE · Primitive") (Herbal Medicine) + Volcanic region or Mountain biome |
| [MD15](#md15--contagion-experiments) | Contagion Experiments | CORE | Early Modern | [MD03](#md03--anatomy-study "Anatomy Study · CORE · Classical") (Anatomy) + [PH04](Philosophy-and-the-Arts#ph04--scientific-method "Scientific Method · CORE · Early Modern") (Scientific Method) |
| [MD16](#md16--miasma-engineering) | Miasma Engineering | STANDARD | Modern | [MD15](#md15--contagion-experiments "Contagion Experiments · CORE · Early Modern") (Miasma validated) + [WM02](Water-Management#wm02--aqueduct "Aqueduct · CORE · Ancient") (Aqueduct) |
| [MD17](#md17--humoral-medicine) | Humoral Medicine | STANDARD | Modern | [MD15](#md15--contagion-experiments "Contagion Experiments · CORE · Early Modern") (Humoral validated) + [G03](Foraging#g03--herbal-medicine "Herbal Medicine · CORE · Primitive") (Herbal Medicine) |
| [MD18](#md18--humoral-pharmacology) | Humoral Pharmacology | STANDARD | Modern | [MD17](#md17--humoral-medicine "Humoral Medicine · STANDARD · Modern") + [CH04](Chemistry#ch04--distillation "Distillation · CORE · Medieval") (Distillation) |
| [MD19](#md19--temperament-engineering) | Temperament Engineering | UNCOMMON | Atomic | [MD18](#md18--humoral-pharmacology "Humoral Pharmacology · STANDARD · Modern") + [SO08](Social-Organization#so08--census "Census · STANDARD · Classical") (Census) |
| [MD20](#md20--phage-therapy) | Phage Therapy | STANDARD | Modern | [MD05](#md05--germ-theory "Germ Theory · CORE · Modern") (Germ Theory validated) + [OP03](Optics#op03--telescope "Telescope · CORE · Early Modern") (Telescope — the microscope) |
| [MD21](#md21--engineered-phages) | Engineered Phages | STANDARD | Space | [MD20](#md20--phage-therapy "Phage Therapy · STANDARD · Modern") + [GN05](Genetics#gn05--synthetic-biology "Synthetic Biology · STANDARD · Space") (Synthetic Biology) |
| [MD-V01](#md-v01--vital-essence-medicine) | Vital Essence Medicine | STANDARD | Atomic | ([MD18](#md18--humoral-pharmacology "Humoral Pharmacology · STANDARD · Modern") or [MD06](#md06--antibiotics "Antibiotics · STANDARD · Atomic") or [MD16](#md16--miasma-engineering "Miasma Engineering · STANDARD · Modern")) + [GN12](Genetics#gn12--vital-essence-isolation "Vital Essence Isolation · STANDARD · Modern") (Vital Essence Isolation) |

## Prerequisite map

```mermaid
flowchart LR
  n_MD01["MD01 Surgical Techniques"]:::STANDARD
  n_MD02["MD02 Quarantine Protocols"]:::STANDARD
  n_MD07["MD07 Anaesthesia"]:::STANDARD
  n_MD09["MD09 Trepanation Tradition"]:::RARE
  n_MD03["MD03 Anatomy Study"]:::CORE
  n_MD04["MD04 Vaccination"]:::STANDARD
  n_MD05["MD05 Germ Theory"]:::CORE
  n_MD06["MD06 Antibiotics"]:::STANDARD
  n_MD11["MD11 Gene Therapy"]:::STANDARD
  n_MD13["MD13 Cryogenic Preservation"]:::UNCOMMON
  n_MD_V01["MD-V01 Vital Essence Medicine"]:::STANDARD
  n_MD20["MD20 Phage Therapy"]:::STANDARD
  n_MD21["MD21 Engineered Phages"]:::STANDARD
  n_MD08["MD08 Prosthetics"]:::UNCOMMON
  n_MD12["MD12 Cybernetic Enhancement"]:::RARE
  n_MD10["MD10 Traditional Medicine Integration"]:::UNIQUE
  n_MD15["MD15 Contagion Experiments"]:::CORE
  n_MD16["MD16 Miasma Engineering"]:::STANDARD
  n_MD17["MD17 Humoral Medicine"]:::STANDARD
  n_MD18["MD18 Humoral Pharmacology"]:::STANDARD
  n_MD19["MD19 Temperament Engineering"]:::UNCOMMON
  n_MD14["MD14 Hot Spring Healing Tradition"]:::UNIQUE
  n_MD01 --> n_MD02
  n_MD03 --> n_MD04
  n_MD03 --> n_MD05
  n_MD05 --> n_MD06
  n_MD01 --> n_MD07
  n_MD03 --> n_MD08
  n_MD01 --> n_MD09
  n_MD03 --> n_MD10
  n_MD06 -.-> n_MD11
  n_MD18 -.-> n_MD11
  n_MD16 -.-> n_MD11
  n_MD08 --> n_MD12
  n_MD11 --> n_MD13
  n_MD03 --> n_MD15
  n_MD15 --> n_MD16
  n_MD15 --> n_MD17
  n_MD17 --> n_MD18
  n_MD18 --> n_MD19
  n_MD05 --> n_MD20
  n_MD20 --> n_MD21
  n_MD18 -.-> n_MD_V01
  n_MD06 -.-> n_MD_V01
  n_MD16 -.-> n_MD_V01
  classDef CORE fill:#dbeafe,stroke:#1d4ed8,color:#0b1b3b
  classDef STANDARD fill:#f1f5f9,stroke:#64748b,color:#0f172a
  classDef UNCOMMON fill:#dcfce7,stroke:#15803d,color:#052e16
  classDef RARE fill:#fef3c7,stroke:#b45309,color:#3b2005
  classDef UNIQUE fill:#fae8ff,stroke:#a21caf,color:#3b0a3f
```

<sub>Prerequisites within this focus. Box colour is the tier (blue CORE, grey STANDARD, green UNCOMMON, amber RARE, purple UNIQUE); dotted arrows are alternatives (“or”); a line can pass behind another box, so follow it from its start. 21 of these 22 breakthroughs also need breakthroughs from other foci, which the overview above lists.</sub>

## Breakthroughs

### MD01 · Surgical Techniques

- **Tier:** STANDARD · **Era:** Ancient
- **Prerequisites:** [G03](Foraging#g03--herbal-medicine "Herbal Medicine · CORE · Primitive") (Herbal Medicine)
- **Unlocks:** **Surgery**ⁿ [20/0; requires a **Herbalist** in this city; ⟨[Military] Units adjacent to this city heal [+10] HP per turn when healing⟩]. (Hospital moves to Germ Theory, [MD05](#md05--germ-theory "Germ Theory · CORE · Modern"), in [§7](Base-Game-Object-Assignments) — its +5 Food is a Modern-era yield.)
- **Notes:** Surgery predates comparative anatomy by millennia — trepanation is Neolithic — so it rests on herbal medicine; the Medicine focus's own route (Herbal Medicine + Writing) keeps it Ancient.
- **Leads to:** [AH11 Veterinary Medicine](Animal-Husbandry#ah11--veterinary-medicine "Veterinary Medicine · STANDARD · Classical"), [MD02 Quarantine Protocols](#md02--quarantine-protocols "Quarantine Protocols · STANDARD · Classical"), [MD07 Anaesthesia](#md07--anaesthesia "Anaesthesia · STANDARD · Modern"), [MD09 Trepanation Tradition](#md09--trepanation-tradition "Trepanation Tradition · RARE · Ancient")

### MD02 · Quarantine Protocols

- **Tier:** STANDARD · **Era:** Classical
- **Prerequisites:** [MD01](#md01--surgical-techniques "Surgical Techniques · STANDARD · Ancient") + [SO08](Social-Organization#so08--census "Census · STANDARD · Classical") (Census)
- **Unlocks:** **Quarantine Station**ⁿ [25/0; ⟨[+10]% growth [in this city]⟩].

### MD03 · Anatomy Study

- **Tier:** CORE · **Era:** Classical
- **Prerequisites:** [O03](Observation#o03--animal-behavior-study "Animal Behavior Study · CORE · Primitive") (Animal Behavior Study) + [G03](Foraging#g03--herbal-medicine "Herbal Medicine · CORE · Primitive") (Herbal Medicine) + [O06](Observation#o06--natural-philosophy "Natural Philosophy · CORE · Classical") (Natural Philosophy — Alcmaeon's and Aristotle's dissections)
- **Unlocks:** **Medical School**ⁿ [50/1; requires a **Library** in this city; Scientist ×1; ⟨[Military] Units adjacent to this city heal [+5] HP per turn when healing⟩]. Foundation of advanced medicine. The body learned by dissection, animal first: Aristotle compared animals, Herophilus dissected human bodies at Alexandria, and Galen's anatomy was largely of apes and pigs (Comparative Anatomy, merged here in v3.116).
- **Leads to:** [MD04 Vaccination](#md04--vaccination "Vaccination · STANDARD · Early Modern"), [MD05 Germ Theory](#md05--germ-theory "Germ Theory · CORE · Modern"), [MD08 Prosthetics](#md08--prosthetics "Prosthetics · UNCOMMON · Modern"), [MD10 Traditional Medicine Integration](#md10--traditional-medicine-integration "Traditional Medicine Integration · UNIQUE · Classical"), [MD15 Contagion Experiments](#md15--contagion-experiments "Contagion Experiments · CORE · Early Modern"), [CP11 Neural Interface](Computing#cp11--neural-interface "Neural Interface · RARE · Atomic"), [GN04 Cloning](Genetics#gn04--cloning "Cloning · UNCOMMON · Atomic"), [GN12 Vital Essence Isolation](Genetics#gn12--vital-essence-isolation "Vital Essence Isolation · STANDARD · Modern")

### MD04 · Vaccination

- **Tier:** STANDARD · **Era:** Early Modern
- **Prerequisites:** [MD03](#md03--anatomy-study "Anatomy Study · CORE · Classical") + [AH02](Animal-Husbandry#ah02--herd-animal-domestication "Herd Animal Domestication · CORE · Primitive") (Herd Animal Domestication — the milkmaid observation) + [PH04](Philosophy-and-the-Arts#ph04--scientific-method "Scientific Method · CORE · Early Modern") (Scientific Method — Jenner's trial)
- **Unlocks:** ⟨[+10]% growth [in all cities]⟩ — the plague years end. *Also discoverable through [Animal Husbandry](Animal-Husbandry) (the milkmaid observation).*

### MD05 · Germ Theory

- **Tier:** CORE · **Era:** Modern
- **Prerequisites:** [MD03](#md03--anatomy-study "Anatomy Study · CORE · Classical") + [PH04](Philosophy-and-the-Arts#ph04--scientific-method "Scientific Method · CORE · Early Modern") (Scientific Method) + [OP03](Optics#op03--telescope "Telescope · CORE · Early Modern") (Telescope — the microscope)
- **Unlocks:** **Hospital**; ⟨[+10]% growth [in all cities]⟩ (sanitation). Grants [DISEASE_THEORY](Foundational-Questions#understanding-tokens) token *if validated*. **Frontier Question [FQ10](Foundational-Questions "FQ10: Disease"):** resolved by [MD15](#md15--contagion-experiments "Contagion Experiments · CORE · Early Modern"). In Germ worlds (~60%) MD05 validates; in Miasma/Humoral worlds it dead-ends and [MD16](#md16--miasma-engineering "Miasma Engineering · STANDARD · Modern")/[MD17](#md17--humoral-medicine "Humoral Medicine · STANDARD · Modern") serve instead.
- **Notes:** In most universes, the microbe is the culprit.
- **Leads to:** [MD06 Antibiotics](#md06--antibiotics "Antibiotics · STANDARD · Atomic"), [MD20 Phage Therapy](#md20--phage-therapy "Phage Therapy · STANDARD · Modern"), [GN02 DNA Structure](Genetics#gn02--dna-structure "DNA Structure · STANDARD · Atomic"), [SE01 Life Support Systems](Space-Engineering#se01--life-support-systems "Life Support Systems · STANDARD · Atomic")

### MD06 · Antibiotics

- **Tier:** STANDARD · **Era:** Atomic
- **Prerequisites:** [MD05](#md05--germ-theory "Germ Theory · CORE · Modern") (Germ Theory validated) + [CH07](Chemistry#ch07--organic-chemistry "Organic Chemistry · CORE · Modern") (Organic Chemistry)
- **Unlocks:** **Medical Lab**; ⟨All newly-trained [Military] units [in all cities] receive the [Medic] promotion⟩. **Germ-exclusive.** Grants [MASS_MEDICINE](Foundational-Questions#understanding-tokens) (germ route). The primary of the infection Competing Solution; Phage Therapy ([MD20](#md20--phage-therapy "Phage Therapy · STANDARD · Modern")) is its alternative. The canonical Medical Lab gains ⟨Remove [Phage Institute] [in this city]⟩ through the ruleset derivation: a city holds one or the other, and switches by building the other.
- **Notes:** The magic bullet — but only if microbes are the enemy.
- **Leads to:** [MD11 Gene Therapy](#md11--gene-therapy "Gene Therapy · STANDARD · Atomic"), [MD-V01 Vital Essence Medicine](#md-v01--vital-essence-medicine "Vital Essence Medicine · STANDARD · Atomic")

### MD07 · Anaesthesia

- **Tier:** STANDARD · **Era:** Modern
- **Prerequisites:** [MD01](#md01--surgical-techniques "Surgical Techniques · STANDARD · Ancient") + [CH04](Chemistry#ch04--distillation "Distillation · CORE · Medieval") (Distillation) + [CH05](Chemistry#ch05--oxygen-theory "Oxygen Theory · CORE · Early Modern") (Oxygen Theory — the pneumatic chemists' gases)
- **Unlocks:** ⟨[+5] HP when healing⟩ — surgery in the field.

### MD08 · Prosthetics

- **Tier:** UNCOMMON · **Era:** Modern
- **Prerequisites:** [MD03](#md03--anatomy-study "Anatomy Study · CORE · Classical") + [MC03](Mechanics#mc03--gearing "Gearing · CORE · Classical") (Gearing)
- **Unlocks:** ⟨All newly-trained [Land] units [in all cities] receive the [Medic] promotion⟩ — the wounded return to the line. Prerequisite for Cybernetic Enhancement ([MD12](#md12--cybernetic-enhancement "Cybernetic Enhancement · RARE · Atomic")).
- **Leads to:** [MD12 Cybernetic Enhancement](#md12--cybernetic-enhancement "Cybernetic Enhancement · RARE · Atomic")

### MD09 · Trepanation Tradition

- **Tier:** RARE · **Era:** Ancient
- **Prerequisites:** [MD01](#md01--surgical-techniques "Surgical Techniques · STANDARD · Ancient")
- **Unlocks:** ⟨[+15]% Great Person generation [in all cities]⟩ (lives lengthened); ⟨[+1 Culture] [in capital]⟩.
- **Notes:** What if early trepanation led to neurosurgical tradition?

### MD10 · Traditional Medicine Integration

- **Tier:** UNIQUE · **Era:** Classical
- **Prerequisites:** [G03](Foraging#g03--herbal-medicine "Herbal Medicine · CORE · Primitive") + [MD03](#md03--anatomy-study "Anatomy Study · CORE · Classical") + Diverse biome (3+ terrain types)
- **Unlocks:** **Apothecary**ⁿ [75/1; +1 Happiness, +1 Gold; ⟨[Military] Units adjacent to this city heal [+10] HP per turn when healing⟩]. Civ unique: ⟨[+1 Happiness] [in all cities]⟩; +25% Insight to Medicine.
- **Notes:** Chinese-inspired.

### MD11 · Gene Therapy

- **Tier:** STANDARD · **Era:** Atomic
- **Prerequisites:** [GN03](Genetics#gn03--genetic-engineering "Genetic Engineering · STANDARD · Atomic") (Genetic Engineering) + [MASS_MEDICINE](Foundational-Questions#understanding-tokens) token ([MD06](#md06--antibiotics "Antibiotics · STANDARD · Atomic") germ, [MD18](#md18--humoral-pharmacology "Humoral Pharmacology · STANDARD · Modern") humoral, or [MD16](#md16--miasma-engineering "Miasma Engineering · STANDARD · Modern") miasma)
- **Unlocks:** ⟨[+25]% Great Person generation [in all cities]⟩ (long lives); the Designer Baby choice via `Events.json`.
- **Leads to:** [MD13 Cryogenic Preservation](#md13--cryogenic-preservation "Cryogenic Preservation · UNCOMMON · Space"), [GN06 Human Genetic Enhancement](Genetics#gn06--human-genetic-enhancement "Human Genetic Enhancement · UNCOMMON · Space")

### MD12 · Cybernetic Enhancement

- **Tier:** RARE · **Era:** Atomic
- **Prerequisites:** [MD08](#md08--prosthetics "Prosthetics · UNCOMMON · Modern") + [EN03](Electronics#en03--integrated-circuit "Integrated Circuit · CORE · Atomic") (Integrated Circuit) + [MS01](Materials-Science#ms01--composite-materials "Composite Materials · CORE · Atomic") (Composites)
- **Unlocks:** All Military units gain the **Augmented**ⁿ promotion (⟨[+10]% Strength⟩); ⟨[+1 Production] from every specialist [in all cities]⟩; augmentation dilemmas via `Events.json`.

### MD13 · Cryogenic Preservation

- **Tier:** UNCOMMON · **Era:** Space
- **Prerequisites:** [MD11](#md11--gene-therapy "Gene Therapy · STANDARD · Atomic") + [TH02](Thermodynamics#th02--refrigeration "Refrigeration · STANDARD · Modern") (Refrigeration — cryogenics)
- **Unlocks:** **Cryo Chamber**ⁿ [190/1; ⟨[+25]% Great Person generation [in this city]⟩].

### MD14 · Hot Spring Healing Tradition

- **Tier:** UNIQUE · **Era:** Ancient
- **Prerequisites:** [G03](Foraging#g03--herbal-medicine "Herbal Medicine · CORE · Primitive") (Herbal Medicine) + Volcanic region or Mountain biome
- **Unlocks:** **Thermal Bath**ⁿ [55/1; +2 Happiness, +1 Culture; ⟨Must be on [Hill]⟩ or ⟨Must have an owned [Volcanic] within [2] tiles⟩]; **Hot Spring**ⁿ [improvement on Hill and Volcanic; 5 turns; +1 Gold, +1 Culture]. Civ unique: ⟨[+1 Happiness] in cities on [Hill] tiles⟩.
- **Notes:** Japanese onsen, Roman thermae, Icelandic hot springs.

### MD15 · Contagion Experiments

- **Tier:** CORE · **Era:** Early Modern
- **Prerequisites:** [MD03](#md03--anatomy-study "Anatomy Study · CORE · Classical") (Anatomy) + [PH04](Philosophy-and-the-Arts#ph04--scientific-method "Scientific Method · CORE · Early Modern") (Scientific Method)
- **Unlocks:** **Contagion Laboratory**ⁿ [national wonder; 200/0; +2 Science; on completion ⟨Triggers a [Contagion Experiments] event⟩ and `Reveals` this world's medicine: Germ Theory ([MD05](#md05--germ-theory "Germ Theory · CORE · Modern"), ~60%), Miasma Engineering ([MD16](#md16--miasma-engineering "Miasma Engineering · STANDARD · Modern"), ~20%) or Humoral Medicine ([MD17](#md17--humoral-medicine "Humoral Medicine · STANDARD · Modern"), ~20%)]. **The decisive experiment for [FQ10](Foundational-Questions "FQ10: Disease")** — the swan-neck flask and controlled exposure. Clear report either way.
- **Notes:** Pasteur's flask. In some worlds the broth stays clear; in others, the air itself sickens, or the body's humours rule.
- **Leads to:** [MD16 Miasma Engineering](#md16--miasma-engineering "Miasma Engineering · STANDARD · Modern"), [MD17 Humoral Medicine](#md17--humoral-medicine "Humoral Medicine · STANDARD · Modern")

### MD16 · Miasma Engineering

- **Tier:** STANDARD · **Era:** Modern
- **Prerequisites:** [MD15](#md15--contagion-experiments "Contagion Experiments · CORE · Early Modern") (Miasma validated) + [WM02](Water-Management#wm02--aqueduct "Aqueduct · CORE · Ancient") (Aqueduct)
- **Unlocks:** **Sanitation Works**ⁿ [500/3; requires an **Aqueduct** in this city; +3 Food; ⟨[25]% Food is carried over after population increases [in this city]⟩ — stores kept sweet in clean air]; ⟨[+1 Food, +1 Production] from [Marsh] tiles [in all cities]⟩ (drained fens); ⟨[+25]% Strength &lt;for [Siege] units> &lt;vs cities> &lt;when attacking>⟩ (miasma bombardment). The miasma world's Hospital and Medical Lab in one, an era before the Germ world's Medical Lab. Only in Miasma worlds. Grants [DISEASE_THEORY](Foundational-Questions#understanding-tokens) and [MASS_MEDICINE](Foundational-Questions#understanding-tokens) (miasma route).
- **Notes:** Only in Miasma worlds ([FQ10](Foundational-Questions "FQ10: Disease")). The sanitationists were right for the wrong reason — except here, it's the right reason.
- **Leads to:** [MD11 Gene Therapy](#md11--gene-therapy "Gene Therapy · STANDARD · Atomic"), [MD-V01 Vital Essence Medicine](#md-v01--vital-essence-medicine "Vital Essence Medicine · STANDARD · Atomic")

### MD17 · Humoral Medicine

- **Tier:** STANDARD · **Era:** Modern
- **Prerequisites:** [MD15](#md15--contagion-experiments "Contagion Experiments · CORE · Early Modern") (Humoral validated) + [G03](Foraging#g03--herbal-medicine "Herbal Medicine · CORE · Primitive") (Herbal Medicine)
- **Unlocks:** **Balancing Clinic**ⁿ [375/2; +2 Food; ⟨[Military] Units adjacent to this city heal [+15] HP per turn when healing⟩] — bloodletting, purging and diet genuinely cure here. Only in Humoral worlds. Grants [DISEASE_THEORY](Foundational-Questions#understanding-tokens).
- **Notes:** Only in Humoral worlds ([FQ10](Foundational-Questions "FQ10: Disease")). Galen was right for two thousand years — here, forever.
- **Leads to:** [MD18 Humoral Pharmacology](#md18--humoral-pharmacology "Humoral Pharmacology · STANDARD · Modern")

### MD18 · Humoral Pharmacology

- **Tier:** STANDARD · **Era:** Modern
- **Prerequisites:** [MD17](#md17--humoral-medicine "Humoral Medicine · STANDARD · Modern") + [CH04](Chemistry#ch04--distillation "Distillation · CORE · Medieval") (Distillation)
- **Unlocks:** **Pharmacopoeia**ⁿ [250/1; requires a **Balancing Clinic** in this city; ⟨[+10]% growth [in this city]⟩; ⟨[20]% Food is carried over after population increases [in this city]⟩]; ⟨[+5]% growth [in all cities]⟩. The humoral answer to antibiotics. Grants [MASS_MEDICINE](Foundational-Questions#understanding-tokens) (humoral route).
- **Notes:** Distilled bile and tincture where another world reaches for penicillin.
- **Leads to:** [MD11 Gene Therapy](#md11--gene-therapy "Gene Therapy · STANDARD · Atomic"), [MD19 Temperament Engineering](#md19--temperament-engineering "Temperament Engineering · UNCOMMON · Atomic"), [MD-V01 Vital Essence Medicine](#md-v01--vital-essence-medicine "Vital Essence Medicine · STANDARD · Atomic")

### MD19 · Temperament Engineering

- **Tier:** UNCOMMON · **Era:** Atomic
- **Prerequisites:** [MD18](#md18--humoral-pharmacology "Humoral Pharmacology · STANDARD · Modern") + [SO08](Social-Organization#so08--census "Census · STANDARD · Classical") (Census)
- **Unlocks:** Four halls, one per city — the **Choleric Hall**ⁿ [125/1; requires a **Balancing Clinic** in this city; ⟨[+15]% Production when constructing [Military] units [in this city]⟩; ⟨Regimen Hall⟩ (tag); ⟨Remove [{Regimen Hall} {non-[Choleric Hall]}] [in this city]⟩], the **Sanguine Hall**ⁿ [375/2; requires a **Balancing Clinic** in this city; +2 Happiness; ⟨[+10]% growth [in this city]⟩; ⟨Regimen Hall⟩ (tag); ⟨Remove [{Regimen Hall} {non-[Sanguine Hall]}] [in this city]⟩], the **Melancholic Hall**ⁿ [125/1; requires a **Balancing Clinic** in this city; ⟨[+25]% Great Person generation [in this city]⟩ — the temperament of genius; ⟨Regimen Hall⟩ (tag); ⟨Remove [{Regimen Hall} {non-[Melancholic Hall]}] [in this city]⟩] and the **Phlegmatic Hall**ⁿ [125/1; requires a **Balancing Clinic** in this city; ⟨[-25]% Unhappiness from [Population] [in this city]⟩; ⟨Regimen Hall⟩ (tag); ⟨Remove [{Regimen Hall} {non-[Phlegmatic Hall]}] [in this city]⟩]. Each retires the others when it is completed, so a city holds one temperament at a time, and changes it by building another. Choose each city's temperament — a governance lever no germ world has.
- **Notes:** The body politic, literally balanced.

### MD20 · Phage Therapy

- **Tier:** STANDARD · **Era:** Modern
- **Prerequisites:** [MD05](#md05--germ-theory "Germ Theory · CORE · Modern") (Germ Theory validated) + [OP03](Optics#op03--telescope "Telescope · CORE · Early Modern") (Telescope — the microscope)
- **Unlocks:** **Phage Institute**ⁿ [250/1; requires a **Hospital** in this city; ⟨[+15]% growth [in this city]⟩; ⟨[15]% Food is carried over after population increases [in this city]⟩; ⟨Remove [Medical Lab] [in this city]⟩] — a library of bacteriophages, each matched to one strain. Grants [MASS_MEDICINE](Foundational-Questions#understanding-tokens) (the phage route). **The trade:** no empire-wide effect — antibiotics are broad, cheap and mass-produced, and that is why they usually win; phages must be matched city by city, and an Institute occupies the slot a Medical Lab would. What phages keep is a future: engineered, they grow stronger ([MD21](#md21--engineered-phages "Engineered Phages · STANDARD · Space")). **Competing Solution** ([§1.2](Competing-Solutions)): the alternative to Antibiotics ([MD06](#md06--antibiotics "Antibiotics · STANDARD · Atomic")), detour margin ×1.5 while Antibiotics exists in this world; if Antibiotics is discovered first this is never developed, and if it arrives later this *persists* — a city chooses between a Phage Institute and a Medical Lab, never both. Germ worlds only ([FQ10](Foundational-Questions "FQ10: Disease")).
- **Notes:** Félix d'Hérelle was treating infections with phages in the 1920s; the Eliava Institute in Tbilisi kept the practice alive after the West chose penicillin, and resistance has brought it back.
- **Leads to:** [MD21 Engineered Phages](#md21--engineered-phages "Engineered Phages · STANDARD · Space")

### MD21 · Engineered Phages

- **Tier:** STANDARD · **Era:** Space
- **Prerequisites:** [MD20](#md20--phage-therapy "Phage Therapy · STANDARD · Modern") + [GN05](Genetics#gn05--synthetic-biology "Synthetic Biology · STANDARD · Space") (Synthetic Biology)
- **Unlocks:** ⟨[+15]% growth [in all cities] &lt;in cities with a [Phage Institute]>⟩ — phages designed rather than found: the Institutes double in worth. The late payoff for the harder road, and only for cities that took it. Germ worlds only.

### MD-V01 · Vital Essence Medicine

- **Tier:** STANDARD · **Era:** Atomic
- **Prerequisites:** ([MD18](#md18--humoral-pharmacology "Humoral Pharmacology · STANDARD · Modern") or [MD06](#md06--antibiotics "Antibiotics · STANDARD · Atomic") or [MD16](#md16--miasma-engineering "Miasma Engineering · STANDARD · Modern")) + [GN12](Genetics#gn12--vital-essence-isolation "Vital Essence Isolation · STANDARD · Modern") (Vital Essence Isolation)
- **Unlocks:** **Essence Clinic**ⁿ [250/1; ⟨[Military] Units adjacent to this city heal [+10] HP per turn when healing⟩; ⟨[+25]% Great Person generation [in this city]⟩]. Only in Vitalist worlds ([FQ11](Foundational-Questions "FQ11: Nature of Life")); layers on any disease paradigm. *Also discoverable through [Genetics](Genetics).*
- **Notes:** Where life itself is a substance, medicine becomes alchemy.
