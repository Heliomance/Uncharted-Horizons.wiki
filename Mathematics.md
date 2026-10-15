<sub>[Focus Areas](Focus-Areas) · Design document §3</sub>

**Available from:** [O05](Observation#o05--celestial-mathematics "Celestial Mathematics · CORE · Ancient") (Celestial Mathematics) or [SO01](Social-Organization#so01--basic-counting "Basic Counting · CORE · Primitive") (Counting) + [SO04](Social-Organization#so04--writing "Writing · CORE · Ancient") (Writing)

**20 breakthroughs** — CORE 6 · STANDARD 11 · UNCOMMON 2 · UNIQUE 1 — Ancient – Space

**Builds on:** [Observation](Observation) (2) · [Social Organization](Social-Organization) (2) · [Philosophy and the Arts](Philosophy-and-the-Arts) (3) · [Computing](Computing) (4)

**Leads into:** [Observation](Observation) (2) · [Construction](Construction) (4) · [Warfare](Warfare) (2) · [Philosophy and the Arts](Philosophy-and-the-Arts) (3) · [Trade](Trade) (2) · [Mechanics](Mechanics) (3) · [Thermodynamics](Thermodynamics) (2) · [Chemistry](Chemistry) (1) · [Optics](Optics) (1) · [Electricity](Electricity) (2) · [Computing](Computing) (6) · [Nuclear Physics](Nuclear-Physics) (1) · [Quintessic Physics](Quintessic-Physics) (4) · [Quantum Physics](Quantum-Physics) (6) · [Relativity & Cosmology](Relativity-and-Cosmology) (2) · [Rocketry](Rocketry) (1) · [Aeronautics](Aeronautics) (2)

<sub>The numbers count prerequisite links between this focus and the other. [How to read the tables](Mechanical-Grounding#notation-in-the-unlocks-column).</sub>

## Overview

| ID | Breakthrough | Tier | Era | Prerequisites |
|---|---|---|---|---|
| [MA01](#ma01--geometry) | Geometry | CORE | Ancient | [SO01](Social-Organization#so01--basic-counting "Basic Counting · CORE · Primitive") + [O05](Observation#o05--celestial-mathematics "Celestial Mathematics · CORE · Ancient") |
| [MA03](#ma03--basic-algebra) | Basic Algebra | CORE | Classical | [MA01](#ma01--geometry "Geometry · CORE · Ancient") (Geometry — place value) |
| [MA05](#ma05--calculus) | Calculus | CORE | Early Modern | [MA03](#ma03--basic-algebra "Basic Algebra · CORE · Classical") + [O06](Observation#o06--natural-philosophy "Natural Philosophy · CORE · Classical") (Natural Philosophy) + [PH04](Philosophy-and-the-Arts#ph04--scientific-method "Scientific Method · CORE · Early Modern") (Scientific Method — the new mechanics it was made for) |
| [MA06](#ma06--probability-theory) | Probability Theory | STANDARD | Early Modern | [MA03](#ma03--basic-algebra "Basic Algebra · CORE · Classical") + [SO11](Social-Organization#so11--banking "Banking · CORE · Medieval") (Banking — insurance and the merchant's risk) |
| [MA07](#ma07--binary-mathematics) | Binary Mathematics | CORE | Early Modern | [MA01](#ma01--geometry "Geometry · CORE · Ancient") (Geometry — place value) + [PH01](Philosophy-and-the-Arts#ph01--formal-logic "Formal Logic · CORE · Classical") (Formal Logic) |
| [MA08](#ma08--non-euclidean-geometry) | Non-Euclidean Geometry | CORE | Early Modern | [MA01](#ma01--geometry "Geometry · CORE · Ancient") + [MA05](#ma05--calculus "Calculus · CORE · Early Modern") |
| [MA09](#ma09--statistics) | Statistics | STANDARD | Modern | [MA06](#ma06--probability-theory "Probability Theory · STANDARD · Early Modern") |
| [MA11](#ma11--fractal-mathematics) | Fractal Mathematics | UNCOMMON | Atomic | [MA05](#ma05--calculus "Calculus · CORE · Early Modern") + [MA08](#ma08--non-euclidean-geometry "Non-Euclidean Geometry · CORE · Early Modern") + [CP01](Computing#cp01--programmable-computer "Programmable Computer · CORE · Atomic") (Programmable Computer — Mandelbrot's plots) |
| [MA12](#ma12--mayan-vigesimal-mathematics) | Mayan Vigesimal Mathematics | UNIQUE | Ancient | [MA01](#ma01--geometry "Geometry · CORE · Ancient") (Geometry — place value) + Tropical/jungle biome |
| [MA13](#ma13--topology) | Topology | CORE | Modern | [MA08](#ma08--non-euclidean-geometry "Non-Euclidean Geometry · CORE · Early Modern") + [MA03](#ma03--basic-algebra "Basic Algebra · CORE · Classical") (Basic Algebra) + [PH01](Philosophy-and-the-Arts#ph01--formal-logic "Formal Logic · CORE · Classical") (Formal Logic) |
| [MA14](#ma14--chaos-theory) | Chaos Theory | UNCOMMON | Atomic | [MA05](#ma05--calculus "Calculus · CORE · Early Modern") + [MA09](#ma09--statistics "Statistics · STANDARD · Modern") + [CP01](Computing#cp01--programmable-computer "Programmable Computer · CORE · Atomic") (Computer) |
| [MA15](#ma15--optimisation-theory) | Optimisation Theory | STANDARD | Space | [MA13](#ma13--topology "Topology · CORE · Modern") + [MA09](#ma09--statistics "Statistics · STANDARD · Modern") + [CP01](Computing#cp01--programmable-computer "Programmable Computer · CORE · Atomic") (Programmable Computer — linear programming ran on computers) — **cost ×2.5** |
| [MA19](#ma19--higher-dimensional-geometry) | Higher-Dimensional Geometry | STANDARD | Space | [MA15](#ma15--optimisation-theory "Optimisation Theory · STANDARD · Space") + [MA13](#ma13--topology "Topology · CORE · Modern") |
| [MA16](#ma16--operations-research) | Operations Research | STANDARD | Space | [MA15](#ma15--optimisation-theory "Optimisation Theory · STANDARD · Space") — **cost ×2.5** |
| [MA17](#ma17--lifecycle-engineering) | Lifecycle Engineering | STANDARD | Space | [MA15](#ma15--optimisation-theory "Optimisation Theory · STANDARD · Space") — **cost ×2.5** |
| [MA18](#ma18--logistics-optimisation) | Logistics Optimisation | STANDARD | Space | [MA15](#ma15--optimisation-theory "Optimisation Theory · STANDARD · Space") — **cost ×2.5** |
| [MA22](#ma22--auction-theory) | Auction Theory | STANDARD | Space | [MA15](#ma15--optimisation-theory "Optimisation Theory · STANDARD · Space") — **cost ×2.5** |
| [MA23](#ma23--post-quantum-cryptography) | Post-Quantum Cryptography | STANDARD | Space | [MA15](#ma15--optimisation-theory "Optimisation Theory · STANDARD · Space") + [MA07](#ma07--binary-mathematics "Binary Mathematics · CORE · Early Modern") — **cost ×2.5** |
| [MA20](#ma20--computational-proof) | Computational Proof | STANDARD | Space | [MA15](#ma15--optimisation-theory "Optimisation Theory · STANDARD · Space") + [CP01](Computing#cp01--programmable-computer "Programmable Computer · CORE · Atomic") — **cost ×2.5** |
| [MA21](#ma21--automated-mathematics) | Automated Mathematics | STANDARD | Space | [MA20](#ma20--computational-proof "Computational Proof · STANDARD · Space") + [MA19](#ma19--higher-dimensional-geometry "Higher-Dimensional Geometry · STANDARD · Space") — **cost ×4** |

## Prerequisite map

```mermaid
flowchart LR
  n_MA01["MA01 Geometry"]:::CORE
  n_MA03["MA03 Basic Algebra"]:::CORE
  n_MA05["MA05 Calculus"]:::CORE
  n_MA08["MA08 Non-Euclidean Geometry"]:::CORE
  n_MA11["MA11 Fractal Mathematics"]:::UNCOMMON
  n_MA13["MA13 Topology"]:::CORE
  n_MA15["MA15 Optimisation Theory"]:::STANDARD
  n_MA19["MA19 Higher-Dimensional Geometry"]:::STANDARD
  n_MA21["MA21 Automated Mathematics"]:::STANDARD
  n_MA16["MA16 Operations Research"]:::STANDARD
  n_MA17["MA17 Lifecycle Engineering"]:::STANDARD
  n_MA18["MA18 Logistics Optimisation"]:::STANDARD
  n_MA22["MA22 Auction Theory"]:::STANDARD
  n_MA23["MA23 Post-Quantum Cryptography"]:::STANDARD
  n_MA20["MA20 Computational Proof"]:::STANDARD
  n_MA14["MA14 Chaos Theory"]:::UNCOMMON
  n_MA06["MA06 Probability Theory"]:::STANDARD
  n_MA09["MA09 Statistics"]:::STANDARD
  n_MA07["MA07 Binary Mathematics"]:::CORE
  n_MA12["MA12 Mayan Vigesimal Mathematics"]:::UNIQUE
  n_MA01 --> n_MA03
  n_MA03 --> n_MA05
  n_MA03 --> n_MA06
  n_MA01 --> n_MA07
  n_MA01 --> n_MA08
  n_MA05 --> n_MA08
  n_MA06 --> n_MA09
  n_MA05 --> n_MA11
  n_MA08 --> n_MA11
  n_MA01 --> n_MA12
  n_MA08 --> n_MA13
  n_MA03 --> n_MA13
  n_MA05 --> n_MA14
  n_MA09 --> n_MA14
  n_MA13 --> n_MA15
  n_MA09 --> n_MA15
  n_MA15 --> n_MA19
  n_MA13 --> n_MA19
  n_MA15 --> n_MA16
  n_MA15 --> n_MA17
  n_MA15 --> n_MA18
  n_MA15 --> n_MA22
  n_MA15 --> n_MA23
  n_MA07 --> n_MA23
  n_MA15 --> n_MA20
  n_MA20 --> n_MA21
  n_MA19 --> n_MA21
  classDef CORE fill:#dbeafe,stroke:#1d4ed8,color:#0b1b3b
  classDef STANDARD fill:#f1f5f9,stroke:#64748b,color:#0f172a
  classDef UNCOMMON fill:#dcfce7,stroke:#15803d,color:#052e16
  classDef RARE fill:#fef3c7,stroke:#b45309,color:#3b2005
  classDef UNIQUE fill:#fae8ff,stroke:#a21caf,color:#3b0a3f
```

<sub>Prerequisites within this focus. Box colour is the tier (blue CORE, grey STANDARD, green UNCOMMON, amber RARE, purple UNIQUE); dotted arrows are alternatives (“or”); a line can pass behind another box, so follow it from its start. 9 of these 20 breakthroughs also need breakthroughs from other foci, which the overview above lists.</sub>

## Breakthroughs

### MA01 · Geometry

- **Tier:** CORE · **Era:** Ancient
- **Prerequisites:** [SO01](Social-Organization#so01--basic-counting "Basic Counting · CORE · Primitive") + [O05](Observation#o05--celestial-mathematics "Celestial Mathematics · CORE · Ancient")
- **Unlocks:** ⟨[-25]% construction time for [All] improvements⟩ — surveyed land is improved faster. Prerequisite for the Arch ([CO03](Construction#co03--arch-construction "Arch Construction · CORE · Ancient")) and Mechanics. ⟨[+1 Gold] from all [Market] buildings⟩ — place value keeps the market's accounts: arithmetic and geometry together, as in Babylon and Alexandria (Zero and Place Value, merged here in v3.102).
- **Leads to:** [CO03 Arch Construction](Construction#co03--arch-construction "Arch Construction · CORE · Ancient"), [CO20 Earthquake Mastery](Construction#co20--earthquake-mastery "Earthquake Mastery · UNIQUE · Classical"), [WA11 Trebuchet](Warfare#wa11--trebuchet "Trebuchet · STANDARD · Medieval"), [MA03 Basic Algebra](#ma03--basic-algebra "Basic Algebra · CORE · Classical"), [MA07 Binary Mathematics](#ma07--binary-mathematics "Binary Mathematics · CORE · Early Modern"), [MA08 Non-Euclidean Geometry](#ma08--non-euclidean-geometry "Non-Euclidean Geometry · CORE · Early Modern"), [MA12 Mayan Vigesimal Mathematics](#ma12--mayan-vigesimal-mathematics "Mayan Vigesimal Mathematics · UNIQUE · Ancient"), [MC03 Gearing](Mechanics#mc03--gearing "Gearing · CORE · Classical"), [OP02 Lens Grinding](Optics#op02--lens-grinding "Lens Grinding · CORE · Medieval"), [AE07 Stealth Technology](Aeronautics#ae07--stealth-technology "Stealth Technology · UNCOMMON · Atomic")

### MA03 · Basic Algebra

- **Tier:** CORE · **Era:** Classical
- **Prerequisites:** [MA01](#ma01--geometry "Geometry · CORE · Ancient") (Geometry — place value)
- **Unlocks:** ⟨[+5]% Production when constructing [All] buildings [in all cities]⟩ — engineering by calculation. ⟨[+10]% Strength &lt;for [Siege] units>⟩ (artillery by angle); ⟨[+1 Culture] from all [World Wonder] buildings⟩ (proportion in stone) — algebra and trigonometry, the mathematics of Alexandria and Baghdad (Trigonometry, merged here in v3.105).
- **Leads to:** [CO06 Flying Buttress](Construction#co06--flying-buttress "Flying Buttress · STANDARD · Medieval"), [CO13 Geodesic Structures](Construction#co13--geodesic-structures "Geodesic Structures · UNCOMMON · Atomic"), [MA05 Calculus](#ma05--calculus "Calculus · CORE · Early Modern"), [MA06 Probability Theory](#ma06--probability-theory "Probability Theory · STANDARD · Early Modern"), [MA13 Topology](#ma13--topology "Topology · CORE · Modern"), [TH10 Mechanical Equivalent of Heat](Thermodynamics#th10--mechanical-equivalent-of-heat "Mechanical Equivalent of Heat · CORE · Early Modern"), [CH06 Periodic Table](Chemistry#ch06--periodic-table "Periodic Table · CORE · Modern"), [AE03 Heavier-Than-Air Flight](Aeronautics#ae03--heavier-than-air-flight "Heavier-Than-Air Flight · CORE · Modern")

### MA05 · Calculus

- **Tier:** CORE · **Era:** Early Modern
- **Prerequisites:** [MA03](#ma03--basic-algebra "Basic Algebra · CORE · Classical") + [O06](Observation#o06--natural-philosophy "Natural Philosophy · CORE · Classical") (Natural Philosophy) + [PH04](Philosophy-and-the-Arts#ph04--scientific-method "Scientific Method · CORE · Early Modern") (Scientific Method — the new mechanics it was made for)
- **Unlocks:** *Unlocks* **[Mechanics](Mechanics)** focus (advanced); ⟨[+1] Range &lt;for [Siege] units>⟩ (trajectories solved); +15% Insight to the physical foci.
- **Leads to:** [O12 Atmospheric Science](Observation#o12--atmospheric-science "Atmospheric Science · STANDARD · Modern"), [O15 Mechanical Weather Predictor](Observation#o15--mechanical-weather-predictor "Mechanical Weather Predictor · STANDARD · Early Modern"), [WA19 Railgun Concept](Warfare#wa19--railgun-concept "Railgun Concept · RARE · Modern"), [MA08 Non-Euclidean Geometry](#ma08--non-euclidean-geometry "Non-Euclidean Geometry · CORE · Early Modern"), [MA11 Fractal Mathematics](#ma11--fractal-mathematics "Fractal Mathematics · UNCOMMON · Atomic"), [MA14 Chaos Theory](#ma14--chaos-theory "Chaos Theory · UNCOMMON · Atomic"), [TH05 Carnot Efficiency](Thermodynamics#th05--carnot-efficiency "Carnot Efficiency · STANDARD · Early Modern"), [EL03 Electromagnetism](Electricity#el03--electromagnetism "Electromagnetism · CORE · Early Modern"), [EL09 Wireless Transmission](Electricity#el09--wireless-transmission "Wireless Transmission · STANDARD · Modern"), [CP13 Analog Computing Mastery](Computing#cp13--analog-computing-mastery "Analog Computing Mastery · STANDARD · Modern"), [NP02 Atomic Model](Nuclear-Physics#np02--atomic-model "Atomic Model · CORE · Modern"), [QM-E01 Fundamental Matter Theory](Quintessic-Physics#qm-e01--fundamental-matter-theory "Fundamental Matter Theory · CORE · Modern"), [QP02 Quantum Mechanics Formalism](Quantum-Physics#qp02--quantum-mechanics-formalism "Quantum Mechanics Formalism · CORE · Atomic"), [RK04 Orbital Mechanics](Rocketry#rk04--orbital-mechanics "Orbital Mechanics · CORE · Atomic")

### MA06 · Probability Theory

- **Tier:** STANDARD · **Era:** Early Modern
- **Prerequisites:** [MA03](#ma03--basic-algebra "Basic Algebra · CORE · Classical") + [SO11](Social-Organization#so11--banking "Banking · CORE · Medieval") (Banking — insurance and the merchant's risk)
- **Unlocks:** ⟨[+1 Gold] from all [Bank] buildings⟩ — insurance priced by probability. ⟨[+10]% [Gold] [in all cities]⟩ — risk, priced and pooled (Insurance, merged here in v3.101).
- **Leads to:** [MA09 Statistics](#ma09--statistics "Statistics · STANDARD · Modern"), [TR10 Futures Market](Trade#tr10--futures-market "Futures Market · UNCOMMON · Modern")

### MA07 · Binary Mathematics

- **Tier:** CORE · **Era:** Early Modern
- **Prerequisites:** [MA01](#ma01--geometry "Geometry · CORE · Ancient") (Geometry — place value) + [PH01](Philosophy-and-the-Arts#ph01--formal-logic "Formal Logic · CORE · Classical") (Formal Logic)
- **Unlocks:** **Cipher Office**ⁿ [60/0; ⟨[+25]% spy effectiveness [in this city]⟩ (`<when espionage is enabled>`)]. Prerequisite for Computing.
- **Leads to:** [MA23 Post-Quantum Cryptography](#ma23--post-quantum-cryptography "Post-Quantum Cryptography · STANDARD · Space"), [PH10 Information Theory](Philosophy-and-the-Arts#ph10--information-theory "Information Theory · CORE · Atomic"), [MC14 Babbage Mechanical Computer](Mechanics#mc14--babbage-mechanical-computer "Babbage Mechanical Computer · RARE · Early Modern"), [MC18 Clockwork Analytical Engine](Mechanics#mc18--clockwork-analytical-engine "Clockwork Analytical Engine · STANDARD · Early Modern"), [CP01 Programmable Computer](Computing#cp01--programmable-computer "Programmable Computer · CORE · Atomic")

### MA08 · Non-Euclidean Geometry

- **Tier:** CORE · **Era:** Early Modern
- **Prerequisites:** [MA01](#ma01--geometry "Geometry · CORE · Ancient") + [MA05](#ma05--calculus "Calculus · CORE · Early Modern")
- **Unlocks:** ⟨[+10]% [Gold] from Trade Routes⟩ — accurate maps, shortest paths. Prerequisite for Relativity.
- **Leads to:** [MA11 Fractal Mathematics](#ma11--fractal-mathematics "Fractal Mathematics · UNCOMMON · Atomic"), [MA13 Topology](#ma13--topology "Topology · CORE · Modern"), [QM-E04 Unified Field Theory (Elemental)](Quintessic-Physics#qm-e04--unified-field-theory-elemental "Unified Field Theory (Elemental) · CORE · Atomic"), [QP10 Loop Quantum Gravity](Quantum-Physics#qp10--loop-quantum-gravity "Loop Quantum Gravity · STANDARD · Space"), [RC01 Special Relativity](Relativity-and-Cosmology#rc01--special-relativity "Special Relativity · CORE · Modern"), [RC02 General Relativity](Relativity-and-Cosmology#rc02--general-relativity "General Relativity · CORE · Modern")

### MA09 · Statistics

- **Tier:** STANDARD · **Era:** Modern
- **Prerequisites:** [MA06](#ma06--probability-theory "Probability Theory · STANDARD · Early Modern")
- **Unlocks:** ⟨[+5]% [Production] [in all cities]⟩ — quality control.
- **Leads to:** [MA14 Chaos Theory](#ma14--chaos-theory "Chaos Theory · UNCOMMON · Atomic"), [MA15 Optimisation Theory](#ma15--optimisation-theory "Optimisation Theory · STANDARD · Space"), [PH11 Systems Thinking](Philosophy-and-the-Arts#ph11--systems-thinking "Systems Thinking · UNCOMMON · Atomic"), [TR10 Futures Market](Trade#tr10--futures-market "Futures Market · UNCOMMON · Modern"), [CP07 Artificial Intelligence (Narrow)](Computing#cp07--artificial-intelligence-narrow "Artificial Intelligence (Narrow) · STANDARD · Atomic"), [CP08 Machine Learning](Computing#cp08--machine-learning "Machine Learning · STANDARD · Atomic"), [CP14 Perceptron Machines](Computing#cp14--perceptron-machines "Perceptron Machines · STANDARD · Atomic")

### MA11 · Fractal Mathematics

- **Tier:** UNCOMMON · **Era:** Atomic
- **Prerequisites:** [MA05](#ma05--calculus "Calculus · CORE · Early Modern") + [MA08](#ma08--non-euclidean-geometry "Non-Euclidean Geometry · CORE · Early Modern") + [CP01](Computing#cp01--programmable-computer "Programmable Computer · CORE · Atomic") (Programmable Computer — Mandelbrot's plots)
- **Unlocks:** ⟨[+1 Science] from [Mine] tiles [in all cities]⟩ — terrain read as mathematics.

### MA12 · Mayan Vigesimal Mathematics

- **Tier:** UNIQUE · **Era:** Ancient
- **Prerequisites:** [MA01](#ma01--geometry "Geometry · CORE · Ancient") (Geometry — place value) + Tropical/jungle biome
- **Unlocks:** **Long Count Observatory**ⁿ [55/1; +2 Science, +1 Faith; +10% Insight to [Observation](Observation)]. Civ unique: ⟨[+1 Science] from [Jungle] tiles [in all cities]⟩ — the calendar is kept in the canopy.
- **Notes:** Mesoamerican-inspired.

### MA13 · Topology

- **Tier:** CORE · **Era:** Modern
- **Prerequisites:** [MA08](#ma08--non-euclidean-geometry "Non-Euclidean Geometry · CORE · Early Modern") + [MA03](#ma03--basic-algebra "Basic Algebra · CORE · Classical") (Basic Algebra) + [PH01](Philosophy-and-the-Arts#ph01--formal-logic "Formal Logic · CORE · Classical") (Formal Logic)
- **Unlocks:** ⟨[+1 Gold, +1 Production] from each Trade Route⟩ — the network optimised. ⟨[-10]% maintenance cost for [All] buildings [in all cities]⟩ — administration by set and rule: Cantor and Poincaré, the new mathematics of the same decades (Set Theory / Formal Logic, merged here in v3.103).
- **Leads to:** [MA15 Optimisation Theory](#ma15--optimisation-theory "Optimisation Theory · STANDARD · Space"), [MA19 Higher-Dimensional Geometry](#ma19--higher-dimensional-geometry "Higher-Dimensional Geometry · STANDARD · Space"), [CP06 Cryptography](Computing#cp06--cryptography "Cryptography · STANDARD · Atomic"), [QM-E12 Higher Strata Theory](Quintessic-Physics#qm-e12--higher-strata-theory "Higher Strata Theory · STANDARD · Space"), [QM-E27 Plenum Gravitation](Quintessic-Physics#qm-e27--plenum-gravitation "Plenum Gravitation · CORE · Space"), [QP02 Quantum Mechanics Formalism](Quantum-Physics#qp02--quantum-mechanics-formalism "Quantum Mechanics Formalism · CORE · Atomic"), [QP05 Quantum Field Theory](Quantum-Physics#qp05--quantum-field-theory "Quantum Field Theory · CORE · Atomic"), [QP09 String Theory Validation](Quantum-Physics#qp09--string-theory-validation "String Theory Validation · STANDARD · Space"), [QP13 Hidden Variable Discovery](Quantum-Physics#qp13--hidden-variable-discovery "Hidden Variable Discovery · RARE · Space")

### MA14 · Chaos Theory

- **Tier:** UNCOMMON · **Era:** Atomic
- **Prerequisites:** [MA05](#ma05--calculus "Calculus · CORE · Early Modern") + [MA09](#ma09--statistics "Statistics · STANDARD · Modern") + [CP01](Computing#cp01--programmable-computer "Programmable Computer · CORE · Atomic") (Computer)
- **Unlocks:** ⟨[+5]% growth [in all cities]⟩ (long-range forecasting for the fields); ⟨[+10]% to Flank Attack bonuses⟩ (positioning solved).
- **Leads to:** [PH11 Systems Thinking](Philosophy-and-the-Arts#ph11--systems-thinking "Systems Thinking · UNCOMMON · Atomic")

### MA15 · Optimisation Theory

- **Tier:** STANDARD · **Era:** Space
- **Prerequisites:** [MA13](#ma13--topology "Topology · CORE · Modern") + [MA09](#ma09--statistics "Statistics · STANDARD · Modern") + [CP01](Computing#cp01--programmable-computer "Programmable Computer · CORE · Atomic") (Programmable Computer — linear programming ran on computers) — **cost ×2.5**
- **Unlocks:** ⟨[-15]% maintenance cost for [All] buildings [in all cities]⟩, on top of [MA13](#ma13--topology "Topology · CORE · Modern")'s −10%.
- **Notes:** W18 — Entry: opens the pool.
- **Leads to:** [MA19 Higher-Dimensional Geometry](#ma19--higher-dimensional-geometry "Higher-Dimensional Geometry · STANDARD · Space"), [MA16 Operations Research](#ma16--operations-research "Operations Research · STANDARD · Space"), [MA17 Lifecycle Engineering](#ma17--lifecycle-engineering "Lifecycle Engineering · STANDARD · Space"), [MA18 Logistics Optimisation](#ma18--logistics-optimisation "Logistics Optimisation · STANDARD · Space"), [MA22 Auction Theory](#ma22--auction-theory "Auction Theory · STANDARD · Space"), [MA23 Post-Quantum Cryptography](#ma23--post-quantum-cryptography "Post-Quantum Cryptography · STANDARD · Space"), [MA20 Computational Proof](#ma20--computational-proof "Computational Proof · STANDARD · Space")

### MA19 · Higher-Dimensional Geometry

- **Tier:** STANDARD · **Era:** Space
- **Prerequisites:** [MA15](#ma15--optimisation-theory "Optimisation Theory · STANDARD · Space") + [MA13](#ma13--topology "Topology · CORE · Modern")
- **Unlocks:** ⟨[+10]% [Science] [in all cities]⟩.
- **Notes:** W18 — Pool; Hyperspace engineering (both ontologies; the geometry of the strata in elemental worlds).
- **Leads to:** [MA21 Automated Mathematics](#ma21--automated-mathematics "Automated Mathematics · STANDARD · Space")

### MA16 · Operations Research

- **Tier:** STANDARD · **Era:** Space
- **Prerequisites:** [MA15](#ma15--optimisation-theory "Optimisation Theory · STANDARD · Space") — **cost ×2.5**
- **Unlocks:** ⟨[-25]% maintenance costs⟩ (unit upkeep; to confirm against Unciv).
- **Notes:** W18 — Pool.

### MA17 · Lifecycle Engineering

- **Tier:** STANDARD · **Era:** Space
- **Prerequisites:** [MA15](#ma15--optimisation-theory "Optimisation Theory · STANDARD · Space") — **cost ×2.5**
- **Unlocks:** ⟨[-33]% Gold cost of upgrading⟩ — retrofits planned from the start.
- **Notes:** W18 — Pool.

### MA18 · Logistics Optimisation

- **Tier:** STANDARD · **Era:** Space
- **Prerequisites:** [MA15](#ma15--optimisation-theory "Optimisation Theory · STANDARD · Space") — **cost ×2.5**
- **Unlocks:** ⟨[+1] Movement &lt;for [Civilian] units>⟩.
- **Notes:** W18 — Pool.

### MA22 · Auction Theory

- **Tier:** STANDARD · **Era:** Space
- **Prerequisites:** [MA15](#ma15--optimisation-theory "Optimisation Theory · STANDARD · Space") — **cost ×2.5**
- **Unlocks:** ⟨[Gold] cost of purchasing items in cities [-15]%⟩.
- **Notes:** W18 — Pool.

### MA23 · Post-Quantum Cryptography

- **Tier:** STANDARD · **Era:** Space
- **Prerequisites:** [MA15](#ma15--optimisation-theory "Optimisation Theory · STANDARD · Space") + [MA07](#ma07--binary-mathematics "Binary Mathematics · CORE · Early Modern") — **cost ×2.5**
- **Unlocks:** ⟨[+5]% [Gold] [in all cities]⟩ (secure finance); ⟨[-25]% enemy spy effectiveness [in all cities] &lt;when espionage is enabled>⟩.
- **Notes:** W18 — Pool.

### MA20 · Computational Proof

- **Tier:** STANDARD · **Era:** Space
- **Prerequisites:** [MA15](#ma15--optimisation-theory "Optimisation Theory · STANDARD · Space") + [CP01](Computing#cp01--programmable-computer "Programmable Computer · CORE · Atomic") — **cost ×2.5**
- **Unlocks:** ⟨[-10]% Science cost of researching new Technologies⟩.
- **Notes:** W18 — First step of capstone A.
- **Leads to:** [MA21 Automated Mathematics](#ma21--automated-mathematics "Automated Mathematics · STANDARD · Space")

### MA21 · Automated Mathematics

- **Tier:** STANDARD · **Era:** Space
- **Prerequisites:** [MA20](#ma20--computational-proof "Computational Proof · STANDARD · Space") + [MA19](#ma19--higher-dimensional-geometry "Higher-Dimensional Geometry · STANDARD · Space") — **cost ×4**
- **Unlocks:** ⟨[-15]% Science cost of researching new Technologies⟩, ⟨[+10]% [Science] [in all cities]⟩.
- **Notes:** W18 — Capstone A.
