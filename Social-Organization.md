<sub>[Focus Areas](Focus-Areas) · Design document §3</sub>

**Available from:** Game Start

**13 breakthroughs** — CORE 7 · STANDARD 3 · UNCOMMON 1 · UNIQUE 2 — Primitive – Early Modern

**Builds on:** [Philosophy and the Arts](Philosophy-and-the-Arts) (2) · [Trade](Trade) (1) · [Mechanics](Mechanics) (1)

**Leads into:** [Fire](Fire) (1) · [Foraging](Foraging) (1) · [Observation](Observation) (2) · [Construction](Construction) (2) · [Warfare](Warfare) (2) · [Mathematics](Mathematics) (2) · [Philosophy and the Arts](Philosophy-and-the-Arts) (9) · [Medicine](Medicine) (3) · [Trade](Trade) (7) · [Mechanics](Mechanics) (2) · [Optics](Optics) (1) · [Electricity](Electricity) (1)

<sub>The numbers count prerequisite links between this focus and the other. [How to read the tables](Mechanical-Grounding#notation-in-the-unlocks-column).</sub>

## Overview

| ID | Breakthrough | Tier | Era | Prerequisites |
|---|---|---|---|---|
| [SO01](#so01--basic-counting) | Basic Counting | CORE | Primitive | None |
| [SO02](#so02--storytelling) | Storytelling | CORE | Primitive | None |
| [SO03](#so03--tribal-law) | Tribal Law | CORE | Primitive | [SO01](#so01--basic-counting "Basic Counting · CORE · Primitive") + [SO02](#so02--storytelling "Storytelling · CORE · Primitive") |
| [SO04](#so04--writing) | Writing | CORE | Ancient | [SO01](#so01--basic-counting "Basic Counting · CORE · Primitive") + [SO02](#so02--storytelling "Storytelling · CORE · Primitive") |
| [SO05](#so05--specialization-of-labor) | Specialization of Labor | CORE | Ancient | [SO03](#so03--tribal-law "Tribal Law · CORE · Primitive") + any city with population ≥ 5 |
| [SO06](#so06--codified-law) | Codified Law | STANDARD | Ancient | [SO04](#so04--writing "Writing · CORE · Ancient") + [SO03](#so03--tribal-law "Tribal Law · CORE · Primitive") |
| [SO08](#so08--census) | Census | STANDARD | Classical | [SO04](#so04--writing "Writing · CORE · Ancient") + [SO01](#so01--basic-counting "Basic Counting · CORE · Primitive") |
| [SO09](#so09--quipunon-written-recording) | Quipu/Non-Written Recording | UNIQUE | Ancient | [SO01](#so01--basic-counting "Basic Counting · CORE · Primitive") (but NOT [SO04](#so04--writing "Writing · CORE · Ancient")) + Mountain/highland biome |
| [SO10](#so10--guilds) | Guilds | STANDARD | Medieval | [SO05](#so05--specialization-of-labor "Specialization of Labor · CORE · Ancient") + [SO06](#so06--codified-law "Codified Law · STANDARD · Ancient") |
| [SO11](#so11--banking) | Banking | CORE | Medieval | [SO04](#so04--writing "Writing · CORE · Ancient") + [TR02](Trade#tr02--currency "Currency · CORE · Ancient") (Currency) |
| [SO13](#so13--meritocratic-civil-service) | Meritocratic Civil Service | UNCOMMON | Classical | [SO06](#so06--codified-law "Codified Law · STANDARD · Ancient") + [SO08](#so08--census "Census · STANDARD · Classical") |
| [SO14](#so14--oral-epic-tradition) | Oral Epic Tradition | UNIQUE | Ancient | [SO02](#so02--storytelling "Storytelling · CORE · Primitive") + [CU03](Philosophy-and-the-Arts#cu03--artistic-tradition "Artistic Tradition · STANDARD · Ancient") (Artistic Tradition) + no [SO04](#so04--writing "Writing · CORE · Ancient") (Writing) yet |
| [SO16](#so16--public-education) | Public Education | CORE | Early Modern | [PH04](Philosophy-and-the-Arts#ph04--scientific-method "Scientific Method · CORE · Early Modern") (Scientific Method) + [MC06](Mechanics#mc06--printing-press "Printing Press · CORE · Medieval") (Printing Press) |

## Prerequisite map

```mermaid
flowchart LR
  n_SO01["SO01 Basic Counting"]:::CORE
  n_SO03["SO03 Tribal Law"]:::CORE
  n_SO05["SO05 Specialization of Labor"]:::CORE
  n_SO10["SO10 Guilds"]:::STANDARD
  n_SO06["SO06 Codified Law"]:::STANDARD
  n_SO13["SO13 Meritocratic Civil Service"]:::UNCOMMON
  n_SO04["SO04 Writing"]:::CORE
  n_SO08["SO08 Census"]:::STANDARD
  n_SO11["SO11 Banking"]:::CORE
  n_SO14["SO14 Oral Epic Tradition"]:::UNIQUE
  n_SO09["SO09 Quipu/Non-Written Recording"]:::UNIQUE
  n_SO02["SO02 Storytelling"]:::CORE
  n_SO16["SO16 Public Education"]:::CORE
  n_SO01 --> n_SO03
  n_SO02 --> n_SO03
  n_SO01 --> n_SO04
  n_SO02 --> n_SO04
  n_SO03 --> n_SO05
  n_SO04 --> n_SO06
  n_SO03 --> n_SO06
  n_SO04 --> n_SO08
  n_SO01 --> n_SO08
  n_SO01 --> n_SO09
  n_SO05 --> n_SO10
  n_SO06 --> n_SO10
  n_SO04 --> n_SO11
  n_SO06 --> n_SO13
  n_SO08 --> n_SO13
  n_SO02 --> n_SO14
  n_SO04 --> n_SO14
  classDef CORE fill:#dbeafe,stroke:#1d4ed8,color:#0b1b3b
  classDef STANDARD fill:#f1f5f9,stroke:#64748b,color:#0f172a
  classDef UNCOMMON fill:#dcfce7,stroke:#15803d,color:#052e16
  classDef RARE fill:#fef3c7,stroke:#b45309,color:#3b2005
  classDef UNIQUE fill:#fae8ff,stroke:#a21caf,color:#3b0a3f
```

<sub>Prerequisites within this focus. Box colour is the tier (blue CORE, grey STANDARD, green UNCOMMON, amber RARE, purple UNIQUE); dotted arrows are alternatives (“or”); a line can pass behind another box, so follow it from its start. 3 of these 13 breakthroughs also need breakthroughs from other foci, which the overview above lists.</sub>

## Breakthroughs

### SO01 · Basic Counting

- **Tier:** CORE · **Era:** Primitive
- **Prerequisites:** None
- **Unlocks:** ⟨[+25]% [Gold] from Trade Routes⟩ (bookkeeping makes city connections pay); the yield display shows exact figures (UI).
- **Leads to:** [O05 Celestial Mathematics](Observation#o05--celestial-mathematics "Celestial Mathematics · CORE · Ancient"), [SO03 Tribal Law](#so03--tribal-law "Tribal Law · CORE · Primitive"), [SO04 Writing](#so04--writing "Writing · CORE · Ancient"), [SO08 Census](#so08--census "Census · STANDARD · Classical"), [SO09 Quipu/Non-Written Recording](#so09--quipunon-written-recording "Quipu/Non-Written Recording · UNIQUE · Ancient"), [MA01 Geometry](Mathematics#ma01--geometry "Geometry · CORE · Ancient"), [TR01 Barter System](Trade#tr01--barter-system "Barter System · STANDARD · Primitive")

### SO02 · Storytelling

- **Tier:** CORE · **Era:** Primitive
- **Prerequisites:** None
- **Unlocks:** **Monument** (and the Ethiopian **Stele**). Culture generation begins.
- **Leads to:** [SO03 Tribal Law](#so03--tribal-law "Tribal Law · CORE · Primitive"), [SO04 Writing](#so04--writing "Writing · CORE · Ancient"), [SO14 Oral Epic Tradition](#so14--oral-epic-tradition "Oral Epic Tradition · UNIQUE · Ancient"), [CU04 Musical Instruments](Philosophy-and-the-Arts#cu04--musical-instruments "Musical Instruments · STANDARD · Primitive"), [CU12 Sacred Dance Tradition](Philosophy-and-the-Arts#cu12--sacred-dance-tradition "Sacred Dance Tradition · UNIQUE · Primitive"), [CU13 Talking Drum Networks](Philosophy-and-the-Arts#cu13--talking-drum-networks "Talking Drum Networks · UNIQUE · Primitive"), [CU03 Artistic Tradition](Philosophy-and-the-Arts#cu03--artistic-tradition "Artistic Tradition · STANDARD · Ancient")

### SO03 · Tribal Law

- **Tier:** CORE · **Era:** Primitive
- **Prerequisites:** [SO01](#so01--basic-counting "Basic Counting · CORE · Primitive") + [SO02](#so02--storytelling "Storytelling · CORE · Primitive")
- **Unlocks:** ⟨[+1 Happiness] [in capital]⟩; ⟨[+1] Unit Supply per city⟩ — a settled people can field and feed a warband. Prerequisite for Formation Fighting ([WA01](Warfare#wa01--formation-fighting "Formation Fighting · CORE · Ancient")).
- **Leads to:** [F05 Signal Fires](Fire#f05--signal-fires "Signal Fires · STANDARD · Ancient"), [SO05 Specialization of Labor](#so05--specialization-of-labor "Specialization of Labor · CORE · Ancient"), [SO06 Codified Law](#so06--codified-law "Codified Law · STANDARD · Ancient"), [CO22 Mound Builder Tradition](Construction#co22--mound-builder-tradition "Mound Builder Tradition · UNIQUE · Ancient"), [WA01 Formation Fighting](Warfare#wa01--formation-fighting "Formation Fighting · CORE · Ancient")

### SO04 · Writing

- **Tier:** CORE · **Era:** Ancient
- **Prerequisites:** [SO01](#so01--basic-counting "Basic Counting · CORE · Primitive") + [SO02](#so02--storytelling "Storytelling · CORE · Primitive")
- **Unlocks:** **Library**; **The Great Library** (world wonder); ⟨Enables establishment of embassies⟩ (the canonical Writing unique); *unlocks* **[Trade](Trade)** focus. Transformative.
- **Notes:** Transformative.
- **Leads to:** [G07 Botanical Classification](Foraging#g07--botanical-classification "Botanical Classification · CORE · Classical"), [O06 Natural Philosophy](Observation#o06--natural-philosophy "Natural Philosophy · CORE · Classical"), [SO06 Codified Law](#so06--codified-law "Codified Law · STANDARD · Ancient"), [SO08 Census](#so08--census "Census · STANDARD · Classical"), [SO11 Banking](#so11--banking "Banking · CORE · Medieval"), [SO14 Oral Epic Tradition](#so14--oral-epic-tradition "Oral Epic Tradition · UNIQUE · Ancient"), [CU05 Theater](Philosophy-and-the-Arts#cu05--theater "Theater · STANDARD · Classical"), [CU06 University](Philosophy-and-the-Arts#cu06--university "University · CORE · Medieval"), [CU14 Historiography](Philosophy-and-the-Arts#cu14--historiography "Historiography · STANDARD · Classical"), [MD03 Anatomy Study](Medicine#md03--anatomy-study "Anatomy Study · CORE · Classical"), [TR02 Currency](Trade#tr02--currency "Currency · CORE · Ancient"), [TR05 Letter of Credit](Trade#tr05--letter-of-credit "Letter of Credit · STANDARD · Medieval"), [MC06 Printing Press](Mechanics#mc06--printing-press "Printing Press · CORE · Medieval"), [OP10 Semaphore](Optics#op10--semaphore "Semaphore · STANDARD · Early Modern"), [EL04 Telegraph](Electricity#el04--telegraph "Telegraph · STANDARD · Early Modern")

### SO05 · Specialization of Labor

- **Tier:** CORE · **Era:** Ancient
- **Prerequisites:** [SO03](#so03--tribal-law "Tribal Law · CORE · Primitive") + any city with population ≥ 5
- **Unlocks:** ⟨[+1 Production] from every specialist [in all cities]⟩. Also switches the research routing from 50/50 to 80/20 ([Section 1.2](Discovery-Mechanics#early-game-pacing--insight-routing)) — a society that has specialised its labour can direct its inquiry.
- **Leads to:** [SO10 Guilds](#so10--guilds "Guilds · STANDARD · Medieval"), [CO08 Modular Construction](Construction#co08--modular-construction "Modular Construction · RARE · Ancient"), [CU02 Monumental Architecture](Philosophy-and-the-Arts#cu02--monumental-architecture "Monumental Architecture · CORE · Ancient"), [MC11 Assembly Line](Mechanics#mc11--assembly-line "Assembly Line · STANDARD · Modern")

### SO06 · Codified Law

- **Tier:** STANDARD · **Era:** Ancient
- **Prerequisites:** [SO04](#so04--writing "Writing · CORE · Ancient") + [SO03](#so03--tribal-law "Tribal Law · CORE · Primitive")
- **Unlocks:** **Courthouse**. Codified law lets annexed cities be governed.
- **Leads to:** [SO10 Guilds](#so10--guilds "Guilds · STANDARD · Medieval"), [SO13 Meritocratic Civil Service](#so13--meritocratic-civil-service "Meritocratic Civil Service · UNCOMMON · Classical"), [CU11 Courtly Love Tradition](Philosophy-and-the-Arts#cu11--courtly-love-tradition "Courtly Love Tradition · UNIQUE · Medieval"), [TR09 Free Trade Agreements](Trade#tr09--free-trade-agreements "Free Trade Agreements · STANDARD · Modern"), [TR14 Bazaar Economy](Trade#tr14--bazaar-economy "Bazaar Economy · UNIQUE · Classical")

### SO08 · Census

- **Tier:** STANDARD · **Era:** Classical
- **Prerequisites:** [SO04](#so04--writing "Writing · CORE · Ancient") + [SO01](#so01--basic-counting "Basic Counting · CORE · Primitive")
- **Unlocks:** ⟨[+1 Gold] per [4] population [in all cities]⟩ — knowing how many there are to tax.
- **Leads to:** [SO13 Meritocratic Civil Service](#so13--meritocratic-civil-service "Meritocratic Civil Service · UNCOMMON · Classical"), [WA26 Professional Army](Warfare#wa26--professional-army "Professional Army · STANDARD · Classical"), [MD02 Quarantine Protocols](Medicine#md02--quarantine-protocols "Quarantine Protocols · STANDARD · Classical"), [MD19 Temperament Engineering](Medicine#md19--temperament-engineering "Temperament Engineering · UNCOMMON · Atomic")

### SO09 · Quipu/Non-Written Recording

- **Tier:** UNIQUE · **Era:** Ancient
- **Prerequisites:** [SO01](#so01--basic-counting "Basic Counting · CORE · Primitive") (but NOT [SO04](#so04--writing "Writing · CORE · Ancient")) + Mountain/highland biome
- **Unlocks:** **Quipu Archive**ⁿ [replaces Library; 75/1; ⟨[+1 Science] per [2] population [in this city]⟩; ⟨[+1 Gold] from each Trade Route⟩]. Civ unique: ⟨[+25]% [Gold] from Trade Routes⟩. *Unlocks* **[Trade](Trade)** focus (the alternative to Writing for this purpose).
- **Notes:** Inca-inspired.

### SO10 · Guilds

- **Tier:** STANDARD · **Era:** Medieval
- **Prerequisites:** [SO05](#so05--specialization-of-labor "Specialization of Labor · CORE · Ancient") + [SO06](#so06--codified-law "Codified Law · STANDARD · Ancient")
- **Unlocks:** **Machu Picchu** (world wonder); **Guild Hall**ⁿ [70/1; Merchant ×1; ⟨[+1 Production] from every specialist [in this city]⟩]; ⟨Enables conversion of city production to [Gold]⟩ (the canonical Guilds unique).

### SO11 · Banking

- **Tier:** CORE · **Era:** Medieval
- **Prerequisites:** [SO04](#so04--writing "Writing · CORE · Ancient") + [TR02](Trade#tr02--currency "Currency · CORE · Ancient") (Currency)
- **Unlocks:** **Bank** (and the Persian **Satrap's Court**), **Coffee House**; **Forbidden Palace** (world wonder); *unlocks* **Economics**-tier trade breakthroughs ([TR06](Trade#tr06--joint-stock-company "Joint Stock Company · STANDARD · Early Modern")). **National Treasury** (national wonder) — every debit matched by a credit: the Medici kept double-entry books (Double-Entry Bookkeeping, merged here in v3.105).
- **Leads to:** [MA06 Probability Theory](Mathematics#ma06--probability-theory "Probability Theory · STANDARD · Early Modern"), [TR05 Letter of Credit](Trade#tr05--letter-of-credit "Letter of Credit · STANDARD · Medieval"), [TR06 Joint Stock Company](Trade#tr06--joint-stock-company "Joint Stock Company · STANDARD · Early Modern")

### SO13 · Meritocratic Civil Service

- **Tier:** UNCOMMON · **Era:** Classical
- **Prerequisites:** [SO06](#so06--codified-law "Codified Law · STANDARD · Ancient") + [SO08](#so08--census "Census · STANDARD · Classical")
- **Unlocks:** **Chichen Itza** (world wonder); **Examination Hall**ⁿ [50/1; ⟨[+1 Production] from every specialist [in this city]⟩; ⟨[-15]% maintenance cost for [All] buildings [in this city]⟩].
- **Notes:** Chinese imperial examination-inspired.

### SO14 · Oral Epic Tradition

- **Tier:** UNIQUE · **Era:** Ancient
- **Prerequisites:** [SO02](#so02--storytelling "Storytelling · CORE · Primitive") + [CU03](Philosophy-and-the-Arts#cu03--artistic-tradition "Artistic Tradition · STANDARD · Ancient") (Artistic Tradition) + no [SO04](#so04--writing "Writing · CORE · Ancient") (Writing) yet
- **Unlocks:** **Bard Council**ⁿ [replaces Amphitheater; 100/2; requires a **Monument** in this city; +3 Culture, +1 Happiness; Artist ×1; Great Artist points 3]. Civ unique: ⟨[+1 Culture] per [2] social policies adopted⟩ — the Epic grows a verse with every turn of your culture.
- **Notes:** Homeric/Vedic/West African griot tradition.

### SO16 · Public Education

- **Tier:** CORE · **Era:** Early Modern
- **Prerequisites:** [PH04](Philosophy-and-the-Arts#ph04--scientific-method "Scientific Method · CORE · Early Modern") (Scientific Method) + [MC06](Mechanics#mc06--printing-press "Printing Press · CORE · Medieval") (Printing Press)
- **Unlocks:** **Public School** — CORE because Unciv's Research Lab requires it. **Constabulary** and **Police Station** (both `<when espionage is enabled>`) — the state that polices its own territory; ⟨[+2] Unit Supply per city⟩ — the nation in arms, fed from cans: Napoleon offered the prize that Appert won in 1810. The nineteenth-century state schooled and conscripted together (Nation-State, merged here in v3.105, with Tinplate/Canning merged into it in v3.100).
- **Notes:** Prussia (1763) onwards.
