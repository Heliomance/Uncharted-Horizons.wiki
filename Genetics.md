<sub>[Focus Areas](Focus-Areas) · Design document §3</sub>

**Available from:** [MD05](Medicine#md05--germ-theory "Germ Theory · CORE · Modern") (Germ Theory) + [CH07](Chemistry#ch07--organic-chemistry "Organic Chemistry · CORE · Modern") (Organic Chemistry)

*Also reachable in this focus (dual-path; home focus in parentheses): Vital Essence Medicine ([MD-V01](Medicine#md-v01--vital-essence-medicine "Vital Essence Medicine · STANDARD · Atomic"), from [Medicine](Medicine)).*

**13 breakthroughs** — STANDARD 9 · UNCOMMON 3 · RARE 1 — Modern – Space

**Builds on:** [Observation](Observation) (1) · [Farming](Farming) (2) · [Medicine](Medicine) (4) · [Chemistry](Chemistry) (2) · [Optics](Optics) (1) · [Computing](Computing) (6) · [Quantum Physics](Quantum-Physics) (1)

**Leads into:** [Medicine](Medicine) (3) · [Computing](Computing) (3) · [Quantum Physics](Quantum-Physics) (1) · [Space Engineering](Space-Engineering) (2)

<sub>The numbers count prerequisite links between this focus and the other. [How to read the tables](Mechanical-Grounding#notation-in-the-unlocks-column).</sub>

## Overview

| ID | Breakthrough | Tier | Era | Prerequisites |
|---|---|---|---|---|
| [GN02](#gn02--dna-structure) | DNA Structure | STANDARD | Atomic | [MD05](Medicine#md05--germ-theory "Germ Theory · CORE · Modern") (Germ Theory) + [FA03](Farming#fa03--selective-breeding "Selective Breeding · STANDARD · Ancient") (Selective Breeding) + [CH07](Chemistry#ch07--organic-chemistry "Organic Chemistry · CORE · Modern") + [OP03](Optics#op03--telescope "Telescope · CORE · Early Modern") (Telescope — the microscope) |
| [GN03](#gn03--genetic-engineering) | Genetic Engineering | STANDARD | Atomic | [GN02](#gn02--dna-structure "DNA Structure · STANDARD · Atomic") + [CP01](Computing#cp01--programmable-computer "Programmable Computer · CORE · Atomic") (Computer) + [FA03](Farming#fa03--selective-breeding "Selective Breeding · STANDARD · Ancient") (Selective Breeding) |
| [GN04](#gn04--cloning) | Cloning | UNCOMMON | Atomic | [GN02](#gn02--dna-structure "DNA Structure · STANDARD · Atomic") + [MD03](Medicine#md03--anatomy-study "Anatomy Study · CORE · Classical") |
| [GN05](#gn05--synthetic-biology) | Synthetic Biology | STANDARD | Space | [GN03](#gn03--genetic-engineering "Genetic Engineering · STANDARD · Atomic") + [CP07](Computing#cp07--artificial-intelligence-narrow "Artificial Intelligence (Narrow) · STANDARD · Atomic") (AI) |
| [GN06](#gn06--human-genetic-enhancement) | Human Genetic Enhancement | UNCOMMON | Space | [GN03](#gn03--genetic-engineering "Genetic Engineering · STANDARD · Atomic") + [MD11](Medicine#md11--gene-therapy "Gene Therapy · STANDARD · Atomic") |
| [GN07](#gn07--extremophile-engineering) | Extremophile Engineering | STANDARD | Space | [GN05](#gn05--synthetic-biology "Synthetic Biology · STANDARD · Space") + [O12](Observation#o12--atmospheric-science "Atmospheric Science · STANDARD · Modern") (Atmospheric Science) |
| [GN08](#gn08--bio-computing) | Bio-Computing | RARE | Atomic | [GN03](#gn03--genetic-engineering "Genetic Engineering · STANDARD · Atomic") + [CP01](Computing#cp01--programmable-computer "Programmable Computer · CORE · Atomic") (Programmable Computer) |
| [GN09](#gn09--massively-parallel-bio-processing) | Massively Parallel Bio-Processing | STANDARD | Atomic | [GN08](#gn08--bio-computing "Bio-Computing · RARE · Atomic") + [CP08](Computing#cp08--machine-learning "Machine Learning · STANDARD · Atomic") (Machine Learning) |
| [GN10](#gn10--bio-quantum-coherence) | Bio-Quantum Coherence | STANDARD | Space | [GN08](#gn08--bio-computing "Bio-Computing · RARE · Atomic") + [QP02](Quantum-Physics#qp02--quantum-mechanics-formalism "Quantum Mechanics Formalism · CORE · Atomic") (Quantum Mechanics) |
| [GN11](#gn11--organic-neural-architecture) | Organic Neural Architecture | STANDARD | Space | [GN09](#gn09--massively-parallel-bio-processing "Massively Parallel Bio-Processing · STANDARD · Atomic") + [GN05](#gn05--synthetic-biology "Synthetic Biology · STANDARD · Space") (Synthetic Biology) + [CP07](Computing#cp07--artificial-intelligence-narrow "Artificial Intelligence (Narrow) · STANDARD · Atomic") (AI) |
| [GN12](#gn12--vital-essence-isolation) | Vital Essence Isolation | STANDARD | Modern | [CH25](Chemistry#ch25--organic-synthesis-attempt "Organic Synthesis Attempt · CORE · Modern") (Vitalist validated) + [MD03](Medicine#md03--anatomy-study "Anatomy Study · CORE · Classical") (Anatomy) |
| [GN13](#gn13--animating-principle) | Animating Principle | STANDARD | Atomic | [GN12](#gn12--vital-essence-isolation "Vital Essence Isolation · STANDARD · Modern") + [GN02](#gn02--dna-structure "DNA Structure · STANDARD · Atomic") (DNA Structure equivalent) |
| [GN14](#gn14--animate-intelligence) | Animate Intelligence | UNCOMMON | Space | [GN13](#gn13--animating-principle "Animating Principle · STANDARD · Atomic") + [GN11](#gn11--organic-neural-architecture "Organic Neural Architecture · STANDARD · Space") (Organic Neural Architecture) + [CP08](Computing#cp08--machine-learning "Machine Learning · STANDARD · Atomic") (Machine Learning) |

## Prerequisite map

```mermaid
flowchart LR
  n_GN02["GN02 DNA Structure"]:::STANDARD
  n_GN03["GN03 Genetic Engineering"]:::STANDARD
  n_GN05["GN05 Synthetic Biology"]:::STANDARD
  n_GN07["GN07 Extremophile Engineering"]:::STANDARD
  n_GN11["GN11 Organic Neural Architecture"]:::STANDARD
  n_GN14["GN14 Animate Intelligence"]:::UNCOMMON
  n_GN06["GN06 Human Genetic Enhancement"]:::UNCOMMON
  n_GN08["GN08 Bio-Computing"]:::RARE
  n_GN09["GN09 Massively Parallel Bio-Processing"]:::STANDARD
  n_GN10["GN10 Bio-Quantum Coherence"]:::STANDARD
  n_GN04["GN04 Cloning"]:::UNCOMMON
  n_GN13["GN13 Animating Principle"]:::STANDARD
  n_GN12["GN12 Vital Essence Isolation"]:::STANDARD
  n_GN02 --> n_GN03
  n_GN02 --> n_GN04
  n_GN03 --> n_GN05
  n_GN03 --> n_GN06
  n_GN05 --> n_GN07
  n_GN03 --> n_GN08
  n_GN08 --> n_GN09
  n_GN08 --> n_GN10
  n_GN09 --> n_GN11
  n_GN05 --> n_GN11
  n_GN12 --> n_GN13
  n_GN02 --> n_GN13
  n_GN13 --> n_GN14
  n_GN11 --> n_GN14
  classDef CORE fill:#dbeafe,stroke:#1d4ed8,color:#0b1b3b
  classDef STANDARD fill:#f1f5f9,stroke:#64748b,color:#0f172a
  classDef UNCOMMON fill:#dcfce7,stroke:#15803d,color:#052e16
  classDef RARE fill:#fef3c7,stroke:#b45309,color:#3b2005
  classDef UNIQUE fill:#fae8ff,stroke:#a21caf,color:#3b0a3f
```

<sub>Prerequisites within this focus. Box colour is the tier (blue CORE, grey STANDARD, green UNCOMMON, amber RARE, purple UNIQUE); dotted arrows are alternatives (“or”); a line can pass behind another box, so follow it from its start. 12 of these 13 breakthroughs also need breakthroughs from other foci, which the overview above lists.</sub>

## Breakthroughs

### GN02 · DNA Structure

- **Tier:** STANDARD · **Era:** Atomic
- **Prerequisites:** [MD05](Medicine#md05--germ-theory "Germ Theory · CORE · Modern") (Germ Theory) + [FA03](Farming#fa03--selective-breeding "Selective Breeding · STANDARD · Ancient") (Selective Breeding) + [CH07](Chemistry#ch07--organic-chemistry "Organic Chemistry · CORE · Modern") + [OP03](Optics#op03--telescope "Telescope · CORE · Early Modern") (Telescope — the microscope)
- **Unlocks:** ⟨[1] free [Great Scientist] units appear⟩ (a Triggerable — the double helix, and whoever found it); ⟨[-25]% enemy spy effectiveness [in all cities]⟩ (`<when espionage is enabled>` — DNA forensics). The visible payoff the design review asked for. ⟨[+1 Food] from [Pasture] tiles [in all cities]⟩ — breeding by rule, not by luck (Mendelian Genetics, merged here in v3.101).
- **Leads to:** [GN03 Genetic Engineering](#gn03--genetic-engineering "Genetic Engineering · STANDARD · Atomic"), [GN04 Cloning](#gn04--cloning "Cloning · UNCOMMON · Atomic"), [GN13 Animating Principle](#gn13--animating-principle "Animating Principle · STANDARD · Atomic")

### GN03 · Genetic Engineering

- **Tier:** STANDARD · **Era:** Atomic
- **Prerequisites:** [GN02](#gn02--dna-structure "DNA Structure · STANDARD · Atomic") + [CP01](Computing#cp01--programmable-computer "Programmable Computer · CORE · Atomic") (Computer) + [FA03](Farming#fa03--selective-breeding "Selective Breeding · STANDARD · Ancient") (Selective Breeding)
- **Unlocks:** ⟨[+10]% growth [in all cities]⟩ (engineered crops); the bioweapon choice via `Events.json`. ⟨[+15]% growth [in all cities]⟩ — engineered crops that never fail (Genetic Crop Engineering, merged here in v3.104: the two were one idea).
- **Leads to:** [MD11 Gene Therapy](Medicine#md11--gene-therapy "Gene Therapy · STANDARD · Atomic"), [GN05 Synthetic Biology](#gn05--synthetic-biology "Synthetic Biology · STANDARD · Space"), [GN06 Human Genetic Enhancement](#gn06--human-genetic-enhancement "Human Genetic Enhancement · UNCOMMON · Space"), [GN08 Bio-Computing](#gn08--bio-computing "Bio-Computing · RARE · Atomic")

### GN04 · Cloning

- **Tier:** UNCOMMON · **Era:** Atomic
- **Prerequisites:** [GN02](#gn02--dna-structure "DNA Structure · STANDARD · Atomic") + [MD03](Medicine#md03--anatomy-study "Anatomy Study · CORE · Classical")
- **Unlocks:** ⟨[+1 Happiness] [in all cities]⟩ (organs grown to order); ⟨Triggers a [Cloning] event⟩ on discovery — the debate, and a choice.

### GN05 · Synthetic Biology

- **Tier:** STANDARD · **Era:** Space
- **Prerequisites:** [GN03](#gn03--genetic-engineering "Genetic Engineering · STANDARD · Atomic") + [CP07](Computing#cp07--artificial-intelligence-narrow "Artificial Intelligence (Narrow) · STANDARD · Atomic") (AI)
- **Unlocks:** ⟨[+10]% growth [in all cities]⟩ (synthetic food ends famine).
- **Leads to:** [MD21 Engineered Phages](Medicine#md21--engineered-phages "Engineered Phages · STANDARD · Space"), [GN07 Extremophile Engineering](#gn07--extremophile-engineering "Extremophile Engineering · STANDARD · Space"), [GN11 Organic Neural Architecture](#gn11--organic-neural-architecture "Organic Neural Architecture · STANDARD · Space"), [SE05 Closed-Loop Ecology](Space-Engineering#se05--closed-loop-ecology "Closed-Loop Ecology · STANDARD · Space")

### GN06 · Human Genetic Enhancement

- **Tier:** UNCOMMON · **Era:** Space
- **Prerequisites:** [GN03](#gn03--genetic-engineering "Genetic Engineering · STANDARD · Atomic") + [MD11](Medicine#md11--gene-therapy "Gene Therapy · STANDARD · Atomic")
- **Unlocks:** ⟨[+1 Science, +1 Production] from every specialist [in all cities]⟩; the transhuman question via `Events.json`.

### GN07 · Extremophile Engineering

- **Tier:** STANDARD · **Era:** Space
- **Prerequisites:** [GN05](#gn05--synthetic-biology "Synthetic Biology · STANDARD · Space") + [O12](Observation#o12--atmospheric-science "Atmospheric Science · STANDARD · Modern") (Atmospheric Science)
- **Unlocks:** ⟨[+1 Food] from [Desert] tiles [in all cities]⟩; ⟨[+1 Food] from [Tundra] tiles [in all cities]⟩ — organisms that thrive where crops fail. (Converting terrain has no Unciv mechanism.)
- **Leads to:** [SE07 Planetary Engineering Theory](Space-Engineering#se07--planetary-engineering-theory "Planetary Engineering Theory · STANDARD · Space")

### GN08 · Bio-Computing

- **Tier:** RARE · **Era:** Atomic
- **Prerequisites:** [GN03](#gn03--genetic-engineering "Genetic Engineering · STANDARD · Atomic") + [CP01](Computing#cp01--programmable-computer "Programmable Computer · CORE · Atomic") (Programmable Computer)
- **Unlocks:** +15% Insight to [Medicine](Medicine) and [Chemistry](Chemistry). Seed of the Bio-Computing chain. *Also discoverable through [Computing](Computing).* RARE.
- **Leads to:** [GN09 Massively Parallel Bio-Processing](#gn09--massively-parallel-bio-processing "Massively Parallel Bio-Processing · STANDARD · Atomic"), [GN10 Bio-Quantum Coherence](#gn10--bio-quantum-coherence "Bio-Quantum Coherence · STANDARD · Space")

### GN09 · Massively Parallel Bio-Processing

- **Tier:** STANDARD · **Era:** Atomic
- **Prerequisites:** [GN08](#gn08--bio-computing "Bio-Computing · RARE · Atomic") + [CP08](Computing#cp08--machine-learning "Machine Learning · STANDARD · Atomic") (Machine Learning)
- **Unlocks:** **Drug Design Lab**ⁿ [625/3; +2 Happiness, +3 Gold]; ⟨[+1 Gold] from each Trade Route⟩ (logistics optimised). Meets the computing threshold for Artificial General Intelligence ([CP09](Computing#cp09--artificial-general-intelligence "Artificial General Intelligence · UNCOMMON · Space")). *Also discoverable through [Computing](Computing).*
- **Notes:** Protein folding solved in hours instead of centuries.
- **Leads to:** [CP09 Artificial General Intelligence](Computing#cp09--artificial-general-intelligence "Artificial General Intelligence · UNCOMMON · Space"), [GN11 Organic Neural Architecture](#gn11--organic-neural-architecture "Organic Neural Architecture · STANDARD · Space")

### GN10 · Bio-Quantum Coherence

- **Tier:** STANDARD · **Era:** Space
- **Prerequisites:** [GN08](#gn08--bio-computing "Bio-Computing · RARE · Atomic") + [QP02](Quantum-Physics#qp02--quantum-mechanics-formalism "Quantum Mechanics Formalism · CORE · Atomic") (Quantum Mechanics)
- **Unlocks:** ⟨[-25]% enemy spy effectiveness [in all cities]⟩ (`<when espionage is enabled>` — room-temperature quantum sensors) — an alternative route to Quantum Computing ([CP10](Computing#cp10--quantum-computing "Quantum Computing · STANDARD · Space")) and Quantum Communication ([QP14](Quantum-Physics#qp14--quantum-communication "Quantum Communication · STANDARD · Space")), and the host of *macro-scale coherence* where [FQ6](World-Truths#truth-axes "FQ6: Biological Depth") (Biological Depth) makes the biological route real (elsewhere it dead-ends with nothing to report). **Frontier Question [FQ6](World-Truths#truth-axes "FQ6: Biological Depth")** validates here; atomic worlds only.
- **Notes:** Photosynthesis was doing quantum computing before we knew what quantum computing was.
- **Leads to:** [CP10 Quantum Computing](Computing#cp10--quantum-computing "Quantum Computing · STANDARD · Space"), [QP14 Quantum Communication](Quantum-Physics#qp14--quantum-communication "Quantum Communication · STANDARD · Space")

### GN11 · Organic Neural Architecture

- **Tier:** STANDARD · **Era:** Space
- **Prerequisites:** [GN09](#gn09--massively-parallel-bio-processing "Massively Parallel Bio-Processing · STANDARD · Atomic") + [GN05](#gn05--synthetic-biology "Synthetic Biology · STANDARD · Space") (Synthetic Biology) + [CP07](Computing#cp07--artificial-intelligence-narrow "Artificial Intelligence (Narrow) · STANDARD · Atomic") (AI)
- **Unlocks:** ⟨[Great Scientist] is earned [+10]% faster⟩ — grown minds that think alongside their makers. An alternative route to Artificial General Intelligence ([CP09](Computing#cp09--artificial-general-intelligence "Artificial General Intelligence · UNCOMMON · Space")) without the silicon threshold. *Also discoverable through [Computing](Computing).*
- **Notes:** Not simulating neurons — actually growing them.
- **Leads to:** [CP09 Artificial General Intelligence](Computing#cp09--artificial-general-intelligence "Artificial General Intelligence · UNCOMMON · Space"), [GN14 Animate Intelligence](#gn14--animate-intelligence "Animate Intelligence · UNCOMMON · Space")

### GN12 · Vital Essence Isolation

- **Tier:** STANDARD · **Era:** Modern
- **Prerequisites:** [CH25](Chemistry#ch25--organic-synthesis-attempt "Organic Synthesis Attempt · CORE · Modern") (Vitalist validated) + [MD03](Medicine#md03--anatomy-study "Anatomy Study · CORE · Classical") (Anatomy)
- **Unlocks:** **Essence Reservoir**ⁿ [125/1; ⟨[+10]% growth [in this city]⟩] — the force that animates living things, captured. Vitalist worlds only ([FQ11](Foundational-Questions "FQ11: Nature of Life")). Vital Essence is not a map resource: under the resource discipline of [§7.0](Mechanical-Grounding#resource-discipline) its consumers require a Reservoir in the city.
- **Notes:** Only in Vitalist worlds ([FQ11](Foundational-Questions "FQ11: Nature of Life")). Paracelsus was right: life is a substance.
- **Leads to:** [MD-V01 Vital Essence Medicine](Medicine#md-v01--vital-essence-medicine "Vital Essence Medicine · STANDARD · Atomic"), [GN13 Animating Principle](#gn13--animating-principle "Animating Principle · STANDARD · Atomic")

### GN13 · Animating Principle

- **Tier:** STANDARD · **Era:** Atomic
- **Prerequisites:** [GN12](#gn12--vital-essence-isolation "Vital Essence Isolation · STANDARD · Modern") + [GN02](#gn02--dna-structure "DNA Structure · STANDARD · Atomic") (DNA Structure equivalent)
- **Unlocks:** **Vital Automaton**ⁿ [unit, Civilian; cost 90; mv 3; ⟨Can build [Land] improvements on tiles⟩; ⟨[-100]% maintenance costs⟩; ⟨Only available &lt;in cities with a [Essence Reservoir]>⟩] — the homunculus, industrialised: a worker that needs no pay; ⟨[+15]% Great Person generation [in all cities]⟩ (lives lengthened). Vitalist worlds only.
- **Notes:** The deepest vitalist dream: matter made to live.
- **Leads to:** [GN14 Animate Intelligence](#gn14--animate-intelligence "Animate Intelligence · UNCOMMON · Space")

### GN14 · Animate Intelligence

- **Tier:** UNCOMMON · **Era:** Space
- **Prerequisites:** [GN13](#gn13--animating-principle "Animating Principle · STANDARD · Atomic") + [GN11](#gn11--organic-neural-architecture "Organic Neural Architecture · STANDARD · Space") (Organic Neural Architecture) + [CP08](Computing#cp08--machine-learning "Machine Learning · STANDARD · Atomic") (Machine Learning)
- **Unlocks:** ⟨[+15]% [Science] [in all cities]⟩; ⟨Triggers a [Quickening] event⟩ on discovery. Satisfies the Artificial General Intelligence requirement in Vitalist worlds — a grown mind, quickened. UNCOMMON. *Also discoverable through [Computing](Computing).*
- **Notes:** Frankenstein's real question.
