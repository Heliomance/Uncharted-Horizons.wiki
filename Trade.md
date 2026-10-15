<sub>[Focus Areas](Focus-Areas) · Design document §3</sub>

**Available from:** [SO04](Social-Organization#so04--writing "Writing · CORE · Ancient") (Writing) or [SO09](Social-Organization#so09--quipunon-written-recording "Quipu/Non-Written Recording · UNIQUE · Ancient") (Quipu)

**14 breakthroughs** — CORE 1 · STANDARD 6 · UNCOMMON 2 · RARE 1 · UNIQUE 4 — Primitive – Space

**Builds on:** [Foraging](Foraging) (1) · [Social Organization](Social-Organization) (7) · [Animal Husbandry](Animal-Husbandry) (2) · [Metallurgy](Metallurgy) (1) · [Mathematics](Mathematics) (2) · [Mechanics](Mechanics) (1) · [Chemistry](Chemistry) (1) · [Quintessic Physics](Quintessic-Physics) (1) · [Energy Systems](Energy-Systems) (4)

**Leads into:** [Stonework](Stonework) (1) · [Social Organization](Social-Organization) (1) · [Metallurgy](Metallurgy) (1) · [Seafaring](Seafaring) (1) · [Philosophy and the Arts](Philosophy-and-the-Arts) (1) · [Textiles & Materials](Textiles-and-Materials) (1) · [Water Management](Water-Management) (2)

<sub>The numbers count prerequisite links between this focus and the other. [How to read the tables](Mechanical-Grounding#notation-in-the-unlocks-column).</sub>

## Overview

| ID | Breakthrough | Tier | Era | Prerequisites |
|---|---|---|---|---|
| [TR01](#tr01--barter-system) | Barter System | STANDARD | Primitive | [SO01](Social-Organization#so01--basic-counting "Basic Counting · CORE · Primitive") (Basic Counting) |
| [TR02](#tr02--currency) | Currency | CORE | Ancient | [SO04](Social-Organization#so04--writing "Writing · CORE · Ancient") + [ME01](Metallurgy#me01--copper-working "Copper Working · CORE · Primitive") (Copper Working) |
| [TR03](#tr03--caravansary) | Caravansary | STANDARD | Ancient | [TR02](#tr02--currency "Currency · CORE · Ancient") + ([AH02](Animal-Husbandry#ah02--herd-animal-domestication "Herd Animal Domestication · CORE · Primitive") or [AH05](Animal-Husbandry#ah05--camel-domestication "Camel Domestication · UNCOMMON · Ancient")) |
| [TR05](#tr05--letter-of-credit) | Letter of Credit | STANDARD | Medieval | [TR02](#tr02--currency "Currency · CORE · Ancient") + [SO04](Social-Organization#so04--writing "Writing · CORE · Ancient") + [SO11](Social-Organization#so11--banking "Banking · CORE · Medieval") (Banking — the houses that honoured the bill) |
| [TR06](#tr06--joint-stock-company) | Joint Stock Company | STANDARD | Early Modern | [TR05](#tr05--letter-of-credit "Letter of Credit · STANDARD · Medieval") + [SO11](Social-Organization#so11--banking "Banking · CORE · Medieval") (Banking) |
| [TR08](#tr08--cowrie-shell-currency) | Cowrie Shell Currency | UNIQUE | Ancient | [TR01](#tr01--barter-system "Barter System · STANDARD · Primitive") + Coastal location |
| [TR09](#tr09--free-trade-agreements) | Free Trade Agreements | STANDARD | Modern | [TR06](#tr06--joint-stock-company "Joint Stock Company · STANDARD · Early Modern") + [SO06](Social-Organization#so06--codified-law "Codified Law · STANDARD · Ancient") (Codified Law) |
| [TR10](#tr10--futures-market) | Futures Market | UNCOMMON | Modern | [TR05](#tr05--letter-of-credit "Letter of Credit · STANDARD · Medieval") + [MA06](Mathematics#ma06--probability-theory "Probability Theory · STANDARD · Early Modern") (Probability Theory — insurance) + [MA09](Mathematics#ma09--statistics "Statistics · STANDARD · Modern") (Statistics) |
| [TR11](#tr11--caravan-oasis-network) | Caravan Oasis Network | UNIQUE | Ancient | [TR03](#tr03--caravansary "Caravansary · STANDARD · Ancient") (Caravansary) + Desert/arid biome |
| [TR12](#tr12--potlatch-economy) | Potlatch Economy | UNIQUE | Ancient | [TR01](#tr01--barter-system "Barter System · STANDARD · Primitive") + [G01](Foraging#g01--plant-identification "Plant Identification · CORE · Primitive") + Coastal/forest biome |
| [TR14](#tr14--bazaar-economy) | Bazaar Economy | UNIQUE | Classical | [TR01](#tr01--barter-system "Barter System · STANDARD · Primitive") + [SO06](Social-Organization#so06--codified-law "Codified Law · STANDARD · Ancient") (Codified Law) + Desert/arid or Many neighbors biome |
| [TR15](#tr15--post-scarcity-economics) | Post-Scarcity Economics | RARE | Space | [MC12](Mechanics#mc12--robotics "Robotics · STANDARD · Atomic") (Robotics) + ([ES08](Energy-Systems#es08--fusion-reactor "Fusion Reactor · STANDARD · Space") Fusion, or [ES12](Energy-Systems#es12--zero-point-energy "Zero-Point Energy · RARE · Space") Zero-Point, or [ES14](Energy-Systems#es14--advanced-fission "Advanced Fission · STANDARD · Space") Adv. Fission, or [QM-E05](Quintessic-Physics#qm-e05--re-tempering-reactor "Re-Tempering Reactor · STANDARD · Space") Re-Tempering Reactor, or [QM-E07](Energy-Systems#qm-e07--aether-tension-engine "Aether Tension Engine · RARE · Space") Aether Tension Engine) |
| [TR16](#tr16--phase-exchange) | Phase Exchange | UNCOMMON | Modern | [CH22](Chemistry#ch22--five-phase-theory "Five-Phase Theory · STANDARD · Early Modern") (Five-Phase Theory) + [TR05](#tr05--letter-of-credit "Letter of Credit · STANDARD · Medieval") (Letter of Credit) |
| [TR17](#tr17--long-distance-trade) | Long-Distance Trade | STANDARD | Classical | [TR03](#tr03--caravansary "Caravansary · STANDARD · Ancient") (Caravansary) + [TR02](#tr02--currency "Currency · CORE · Ancient") (Currency) |

## Prerequisite map

```mermaid
flowchart LR
  n_TR01["TR01 Barter System"]:::STANDARD
  n_TR08["TR08 Cowrie Shell Currency"]:::UNIQUE
  n_TR12["TR12 Potlatch Economy"]:::UNIQUE
  n_TR14["TR14 Bazaar Economy"]:::UNIQUE
  n_TR02["TR02 Currency"]:::CORE
  n_TR03["TR03 Caravansary"]:::STANDARD
  n_TR11["TR11 Caravan Oasis Network"]:::UNIQUE
  n_TR17["TR17 Long-Distance Trade"]:::STANDARD
  n_TR05["TR05 Letter of Credit"]:::STANDARD
  n_TR06["TR06 Joint Stock Company"]:::STANDARD
  n_TR09["TR09 Free Trade Agreements"]:::STANDARD
  n_TR10["TR10 Futures Market"]:::UNCOMMON
  n_TR16["TR16 Phase Exchange"]:::UNCOMMON
  n_TR15["TR15 Post-Scarcity Economics"]:::RARE
  n_TR02 --> n_TR03
  n_TR02 --> n_TR05
  n_TR05 --> n_TR06
  n_TR01 --> n_TR08
  n_TR06 --> n_TR09
  n_TR05 --> n_TR10
  n_TR03 --> n_TR11
  n_TR01 --> n_TR12
  n_TR01 --> n_TR14
  n_TR05 --> n_TR16
  n_TR03 --> n_TR17
  n_TR02 --> n_TR17
  classDef CORE fill:#dbeafe,stroke:#1d4ed8,color:#0b1b3b
  classDef STANDARD fill:#f1f5f9,stroke:#64748b,color:#0f172a
  classDef UNCOMMON fill:#dcfce7,stroke:#15803d,color:#052e16
  classDef RARE fill:#fef3c7,stroke:#b45309,color:#3b2005
  classDef UNIQUE fill:#fae8ff,stroke:#a21caf,color:#3b0a3f
```

<sub>Prerequisites within this focus. Box colour is the tier (blue CORE, grey STANDARD, green UNCOMMON, amber RARE, purple UNIQUE); dotted arrows are alternatives (“or”); a line can pass behind another box, so follow it from its start. 11 of these 14 breakthroughs also need breakthroughs from other foci, which the overview above lists.</sub>

## Breakthroughs

### TR01 · Barter System

- **Tier:** STANDARD · **Era:** Primitive
- **Prerequisites:** [SO01](Social-Organization#so01--basic-counting "Basic Counting · CORE · Primitive") (Basic Counting)
- **Unlocks:** ⟨[+1 Gold] from each Trade Route⟩ — city connections begin to pay the moment roads exist. The Trade screen (UI).
- **Leads to:** [S10 Obsidian Trade Empire](Stonework#s10--obsidian-trade-empire "Obsidian Trade Empire · UNIQUE · Ancient"), [SF16 Dhow Monsoon Trading](Seafaring#sf16--dhow-monsoon-trading "Dhow Monsoon Trading · UNIQUE · Classical"), [TR08 Cowrie Shell Currency](#tr08--cowrie-shell-currency "Cowrie Shell Currency · UNIQUE · Ancient"), [TR12 Potlatch Economy](#tr12--potlatch-economy "Potlatch Economy · UNIQUE · Ancient"), [TR14 Bazaar Economy](#tr14--bazaar-economy "Bazaar Economy · UNIQUE · Classical"), [TX12 Imperial Dye Mastery](Textiles-and-Materials#tx12--imperial-dye-mastery "Imperial Dye Mastery · UNIQUE · Ancient")

### TR02 · Currency

- **Tier:** CORE · **Era:** Ancient
- **Prerequisites:** [SO04](Social-Organization#so04--writing "Writing · CORE · Ancient") + [ME01](Metallurgy#me01--copper-working "Copper Working · CORE · Primitive") (Copper Working)
- **Unlocks:** **Market** (and the Arabian **Bazaar**). Standard coin, standard price.
- **Leads to:** [SO11 Banking](Social-Organization#so11--banking "Banking · CORE · Medieval"), [ME17 Assaying](Metallurgy#me17--assaying "Assaying · STANDARD · Classical"), [TR03 Caravansary](#tr03--caravansary "Caravansary · STANDARD · Ancient"), [TR05 Letter of Credit](#tr05--letter-of-credit "Letter of Credit · STANDARD · Medieval"), [TR17 Long-Distance Trade](#tr17--long-distance-trade "Long-Distance Trade · STANDARD · Classical")

### TR03 · Caravansary

- **Tier:** STANDARD · **Era:** Ancient
- **Prerequisites:** [TR02](#tr02--currency "Currency · CORE · Ancient") + ([AH02](Animal-Husbandry#ah02--herd-animal-domestication "Herd Animal Domestication · CORE · Primitive") or [AH05](Animal-Husbandry#ah05--camel-domestication "Camel Domestication · UNCOMMON · Ancient"))
- **Unlocks:** **Caravansary**ⁿ [45/1; +1 Gold; ⟨[+1 Gold] from each Trade Route⟩; ⟨[+1 Gold] from [Desert] tiles [in this city]⟩].
- **Leads to:** [TR11 Caravan Oasis Network](#tr11--caravan-oasis-network "Caravan Oasis Network · UNIQUE · Ancient"), [TR17 Long-Distance Trade](#tr17--long-distance-trade "Long-Distance Trade · STANDARD · Classical"), [WM11 Industrial Canal Network](Water-Management#wm11--industrial-canal-network "Industrial Canal Network · STANDARD · Early Modern")

### TR05 · Letter of Credit

- **Tier:** STANDARD · **Era:** Medieval
- **Prerequisites:** [TR02](#tr02--currency "Currency · CORE · Ancient") + [SO04](Social-Organization#so04--writing "Writing · CORE · Ancient") + [SO11](Social-Organization#so11--banking "Banking · CORE · Medieval") (Banking — the houses that honoured the bill)
- **Unlocks:** ⟨[+25]% [Gold] from Trade Routes⟩ — value travels without the coin.
- **Leads to:** [CU07 Renaissance](Philosophy-and-the-Arts#cu07--renaissance "Renaissance · STANDARD · Early Modern"), [TR06 Joint Stock Company](#tr06--joint-stock-company "Joint Stock Company · STANDARD · Early Modern"), [TR10 Futures Market](#tr10--futures-market "Futures Market · UNCOMMON · Modern"), [TR16 Phase Exchange](#tr16--phase-exchange "Phase Exchange · UNCOMMON · Modern")

### TR06 · Joint Stock Company

- **Tier:** STANDARD · **Era:** Early Modern
- **Prerequisites:** [TR05](#tr05--letter-of-credit "Letter of Credit · STANDARD · Medieval") + [SO11](Social-Organization#so11--banking "Banking · CORE · Medieval") (Banking)
- **Unlocks:** **Trading Company**ⁿ [375/3; requires a **Bank** in this city; +3 Gold; Merchant ×2; ⟨[+2 Gold] from each Trade Route⟩].
- **Leads to:** [TR09 Free Trade Agreements](#tr09--free-trade-agreements "Free Trade Agreements · STANDARD · Modern"), [WM11 Industrial Canal Network](Water-Management#wm11--industrial-canal-network "Industrial Canal Network · STANDARD · Early Modern")

### TR08 · Cowrie Shell Currency

- **Tier:** UNIQUE · **Era:** Ancient
- **Prerequisites:** [TR01](#tr01--barter-system "Barter System · STANDARD · Primitive") + Coastal location
- **Unlocks:** **Cowrie Exchange**ⁿ [replaces Market; 100/0; +2 Gold; Gold +25%; Merchant ×1; ⟨[+1 Gold] from [Coast] tiles [in this city]⟩] — satisfies Currency's Copper Working prerequisite. Civ unique: ⟨[+1 Gold] from [Coast] tiles [in all cities]⟩ — money you can pick up on the beach.
- **Notes:** West African/South Asian/Chinese alternative economic path.

### TR09 · Free Trade Agreements

- **Tier:** STANDARD · **Era:** Modern
- **Prerequisites:** [TR06](#tr06--joint-stock-company "Joint Stock Company · STANDARD · Early Modern") + [SO06](Social-Organization#so06--codified-law "Codified Law · STANDARD · Ancient") (Codified Law)
- **Unlocks:** **Stock Exchange**; ⟨Enables Research agreements⟩ (the canonical unique) — treaties that trade knowledge as well as goods.

### TR10 · Futures Market

- **Tier:** UNCOMMON · **Era:** Modern
- **Prerequisites:** [TR05](#tr05--letter-of-credit "Letter of Credit · STANDARD · Medieval") + [MA06](Mathematics#ma06--probability-theory "Probability Theory · STANDARD · Early Modern") (Probability Theory — insurance) + [MA09](Mathematics#ma09--statistics "Statistics · STANDARD · Modern") (Statistics)
- **Unlocks:** **Commodity Exchange**ⁿ [625/3; requires a **Bank** in this city; +4 Gold; ⟨[+1 Gold] from [Strategic resource] tiles [in this city]⟩].

### TR11 · Caravan Oasis Network

- **Tier:** UNIQUE · **Era:** Ancient
- **Prerequisites:** [TR03](#tr03--caravansary "Caravansary · STANDARD · Ancient") (Caravansary) + Desert/arid biome
- **Unlocks:** **Grand Caravanserai**ⁿ [replaces Caravansary; 40/1; +1 Gold; ⟨[+2 Gold] from each Trade Route⟩; ⟨[+1 Food, +1 Gold] from [Oasis] tiles [in this city]⟩]; **Oasis Rest Stop**ⁿ [improvement on Desert; 4 turns; +1 Food, +1 Gold]. Civ unique: ⟨[+1 Gold] from [Desert] tiles [in all cities]⟩ — the empty land is a road with tolls.
- **Notes:** Silk Road, Trans-Saharan trade, Arabian caravanserai.

### TR12 · Potlatch Economy

- **Tier:** UNIQUE · **Era:** Ancient
- **Prerequisites:** [TR01](#tr01--barter-system "Barter System · STANDARD · Primitive") + [G01](Foraging#g01--plant-identification "Plant Identification · CORE · Primitive") + Coastal/forest biome
- **Unlocks:** **Potlatch Hall**ⁿ [replaces Monument; 40/1; +2 Culture, +1 Happiness; Great Merchant points 2]. Civ unique: ⟨[+1] Happiness from each type of luxury resource⟩ — wealth given away comes back as standing.
- **Notes:** Pacific Northwest indigenous economic tradition.

### TR14 · Bazaar Economy

- **Tier:** UNIQUE · **Era:** Classical
- **Prerequisites:** [TR01](#tr01--barter-system "Barter System · STANDARD · Primitive") + [SO06](Social-Organization#so06--codified-law "Codified Law · STANDARD · Ancient") (Codified Law) + Desert/arid or Many neighbors biome
- **Unlocks:** **Souk**ⁿ [replaces Market; 100/0; +2 Gold; Gold +25%; Merchant ×2]. Civ unique: ⟨[+10]% [Gold] from Trade Routes⟩ and ⟨[+1] Happiness from each type of luxury resource⟩ — a market that thrives on variety. (Arabia's Bazaar remains Arabian.)
- **Notes:** Islamic/Persian/Central Asian bazaar culture.

### TR15 · Post-Scarcity Economics

- **Tier:** RARE · **Era:** Space
- **Prerequisites:** [MC12](Mechanics#mc12--robotics "Robotics · STANDARD · Atomic") (Robotics) + ([ES08](Energy-Systems#es08--fusion-reactor "Fusion Reactor · STANDARD · Space") Fusion, or [ES12](Energy-Systems#es12--zero-point-energy "Zero-Point Energy · RARE · Space") Zero-Point, or [ES14](Energy-Systems#es14--advanced-fission "Advanced Fission · STANDARD · Space") Adv. Fission, or [QM-E05](Quintessic-Physics#qm-e05--re-tempering-reactor "Re-Tempering Reactor · STANDARD · Space") Re-Tempering Reactor, or [QM-E07](Energy-Systems#qm-e07--aether-tension-engine "Aether Tension Engine · RARE · Space") Aether Tension Engine)
- **Unlocks:** ⟨[-100]% maintenance cost for [All] buildings [in all cities]⟩; ⟨[+3 Happiness] [in all cities]⟩ — scarcity ends, and with it the bill.
- **Notes:** Speculative endgame.

### TR16 · Phase Exchange

- **Tier:** UNCOMMON · **Era:** Modern
- **Prerequisites:** [CH22](Chemistry#ch22--five-phase-theory "Five-Phase Theory · STANDARD · Early Modern") (Five-Phase Theory) + [TR05](#tr05--letter-of-credit "Letter of Credit · STANDARD · Medieval") (Letter of Credit)
- **Unlocks:** **Phase Exchange**ⁿ [500/3; +3 Gold; ⟨[+2 Gold] from each Trade Route⟩]. *Process only:* routes that complete a cycle pay more; stacks toward Full-Cycle Coupling ([QM-E11](Quintessic-Physics#qm-e11--full-cycle-coupling-the-great-wheel "Full-Cycle Coupling (The Great Wheel) · STANDARD · Modern")). *Also discoverable through [Chemistry](Chemistry).*
- **Notes:** A route that turns the wheel.

### TR17 · Long-Distance Trade

- **Tier:** STANDARD · **Era:** Classical
- **Prerequisites:** [TR03](#tr03--caravansary "Caravansary · STANDARD · Ancient") (Caravansary) + [TR02](#tr02--currency "Currency · CORE · Ancient") (Currency)
- **Unlocks:** **Petra** (world wonder); **Trading post** (improvement) — the routes that cross a continent.
- **Notes:** The Silk Road opens (c. 130 BC).
