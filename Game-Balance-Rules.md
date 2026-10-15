<sub>Design document §6</sub>

## World Truths

Each game generates a set of World Truths at creation ([Section 5](World-Truths)). Breakthroughs are absent from a game in two ways: the **Removal Truths** (historically called Removal Flags) delete them, and the **foundational axes** leave no room for the branches belonging to the values a world did not draw; the frontier axes, and the rival theories a decisive experiment settles, leave breakthroughs present but decide whether they *validate* or *dead-end* ([Section 1.2](Breakthrough-Tiers#how-it-feels-to-the-player) sets out all three). Removal Truths and the RARE-easing **Enabling Truths** (Enabling Flags) are summarised here; the Foundational and Frontier axes are detailed in [Section 5](World-Truths).

**Removal Truths** remove specific breakthroughs. Their key interaction is with Competing Solutions: an alternative whose primary is removed loses its detour margin, takes the primary's tier and can never be locked out — it becomes the way.

- **[GUNPOWDER_ABSENT](Worked-Example-Worlds#the-no-gunpowder-world)**: ~15% of games. [WA10](Warfare#wa10--gunpowder "Gunpowder · CORE · Medieval") (Gunpowder) and all gunpowder-dependent breakthroughs removed. No UNCOMMON alternative — the alternative weapons (crossbow, pneumatic, railgun) are entirely different branches.
- **[FOSSIL_FUELS_ABSENT](Worked-Example-Worlds#the-no-fossil-fuels-world)**: ~10% of games. [MI06](Mining#mi06--coal-discovery "Coal Discovery · CORE · Medieval") (Coal) and [MI07](Mining#mi07--petroleum-discovery "Petroleum Discovery · CORE · Early Modern") (Petroleum) are removed, and with them Petrochemistry ([CH09](Chemistry#ch09--petrochemistry "Petrochemistry · STANDARD · Modern")), which needs Petroleum. The Blast Furnace ([ME08](Metallurgy#me08--blast-furnace "Blast Furnace · CORE · Medieval")) and the Internal Combustion Engine ([MC09](Mechanics#mc09--internal-combustion-engine "Internal Combustion Engine · CORE · Modern")) open without them — by charcoal and by distilled alcohol — and their Charcoal Kilns and Distillery Fuel Depots make the Coal and Oil, which the Coal and Oil Power Plants then burn. Bio-Organic Synthesis ([CH09-W](Chemistry#ch09-w--bio-organic-synthesis "Bio-Organic Synthesis · STANDARD · Modern")) can never be locked out there, its primary being absent, which makes it the primary chemistry path; the Biomass and Bio-Fuel Plants remain Competing Solutions, as in every world.

Note that fusion is **not** a Removal Truth in the current model: it is governed by the Frontier axis **[FQ2](World-Truths#truth-axes "FQ2: Fusion Practicality") (Fusion Practicality)**, whose *Impossible* value (~25% of games) reproduces the old [FUSION_ABSENT](Worked-Example-Worlds#the-no-fusion-world) experience — [NP04](Nuclear-Physics#np04--nuclear-fusion "Nuclear Fusion · STANDARD · Atomic") and its dependents never validate, and the deep fission chain ([NP-F01](Nuclear-Physics#np-f01--advanced-fuel-cycles "Advanced Fuel Cycles · STANDARD · Atomic")+) can never be obsoleted. The *Marginal* value (~15%) is a softer outcome the old flag couldn't express: fusion works but underperforms, keeping deep fission competitive. Legacy "[FUSION_ABSENT](Worked-Example-Worlds#the-no-fusion-world)" references elsewhere in the document denote the FQ2-Impossible world.

**Enabling Truths** don't remove anything. Instead, they make certain RARE gateway breakthroughs significantly easier to discover — effectively lowering them to UNCOMMON difficulty while set.

- **[AEOLIPILE_VIABLE](Worked-Example-Worlds#the-early-steam-world)**: ~15% of games. [MC07](Mechanics#mc07--heros-aeolipile-early-steam "Hero's Aeolipile (Early Steam) · RARE · Classical") (Hero's Aeolipile) treated as UNCOMMON difficulty instead of RARE. Early steam becomes a realistic possibility in the Classical era.
- **[ENHANCED_SPRINGS](Worked-Example-Worlds#the-enhanced-springs-world)**: ~15% of games. [MC15](Mechanics#mc15--mainspring-energy-storage "Mainspring Energy Storage · RARE · Medieval") (Mainspring Energy Storage) treated as UNCOMMON difficulty instead of RARE. The entire Clockwork path becomes dramatically more viable.
- **[ANTIKYTHERA_TRADITION](Worked-Example-Worlds#the-antikythera-tradition)**: ~20% of games. [O10](Observation#o10--antikythera-style-mechanism "Antikythera-Style Mechanism · RARE · Classical") (Antikythera-Style Mechanism) treated as UNCOMMON difficulty instead of RARE. The analog computation chain becomes accessible.

Truths combine: ~2% chance of Enhanced Springs + No Fossil Fuels ("clockpunk"), ~3% chance of Antikythera + Enhanced Springs ("mechanical computing"), etc. All twelve axes ([Section 5](World-Truths)) are sampled together, subject to master-axis derivation and constraint-checking. FTL method selection ([FQ1](World-Truths#truth-axes "FQ1: FTL Method")) is *not* independent of the other axes: it is sampled after the Matter axis ([FQ9](Foundational-Questions "FQ9: Matter")), from the five methods valid for that world (D atomic-only, F elemental-only), and then derives the frontier truths as Principle 3 ([Section 5](World-Truths#the-six-anti-explosion-principles)) describes.

## Guaranteed Path Integrity

1. At least one complete path from Primitive to Interstellar using only CORE breakthroughs, regardless of which World Truths are set. No terrain condition stands on it (v3.117–v3.118): its only environmental conditions are iron in territory, which trade or conquest can supply ([§1.2](Discovery-Mechanics)), and a city of five (Specialization of Labor)
2. Exactly one FTL method viable per game, its build and prove rows always CORE or STANDARD *in that world*. Six methods exist; Tunnelling is atomic-only and Plenum elemental-only (a matter-axis mirror pair), so each world offers five candidates. World creation draws the viable method and the world's conditions by [§4](FTL-Endgame)'s *[Generation Rules](FTL-Endgame#generation-rules)*, whose guarantee keeps the viable method's build and prove rows reachable whatever the world's other truths; the universal methods' atomic rows resolve to their Quintessic equivalents per *[FTL in Elemental Worlds](FTL-in-Elemental-Worlds)* ([§4](FTL-Endgame)). Power for the brute-force methods (W9) is always reachable: three [ES06](Energy-Systems#es06--nuclear-fission-plant "Nuclear Fission Plant · CORE · Atomic") Nuclear Fission Plants (CORE) match one advanced fission plant, as do [ES14](Energy-Systems#es14--advanced-fission "Advanced Fission · STANDARD · Space") Advanced Fission or [ES08](Energy-Systems#es08--fusion-reactor "Fusion Reactor · STANDARD · Space") Fusion alone; in elemental worlds, [ES15](Energy-Systems#es15--quintessic-power-plant "Quintessic Power Plant · STANDARD · Atomic") Quintessic Plants or [QM-E05](Quintessic-Physics#qm-e05--re-tempering-reactor "Re-Tempering Reactor · STANDARD · Space") (Re-Tempering Reactor).
3. At least one energy path to Space-era power levels — the Nuclear Fission Plant ([ES06](Energy-Systems#es06--nuclear-fission-plant "Nuclear Fission Plant · CORE · Atomic"), CORE) in Corpuscular worlds, the Quintessic Power Plant ([ES15](Energy-Systems#es15--quintessic-power-plant "Quintessic Power Plant · STANDARD · Atomic")) fed by Bound-Energy Release ([QM-E02](Quintessic-Physics#qm-e02--bound-energy-release "Bound-Energy Release · CORE · Atomic"), CORE) in Elemental worlds
4. Writing ([SO04](Social-Organization#so04--writing "Writing · CORE · Ancient")) or alternative ([SO09](Social-Organization#so09--quipunon-written-recording "Quipu/Non-Written Recording · UNIQUE · Ancient")) always available
5. At least one metal (copper or iron) always available via [S04](Stonework#s04--ore-identification "Ore Identification · CORE · Primitive") + [F04](Fire#f04--smelting-discovery "Smelting Discovery · CORE · Primitive"). Strategic resource trading allows access without local deposits.
6. Scientific Method ([PH04](Philosophy-and-the-Arts#ph04--scientific-method "Scientific Method · CORE · Early Modern")) always available
7. At least one ranged weapon path reaches Modern era (crossbow is STANDARD and always discoverable)
8. Mass iron/steel production always achievable: the Blast Furnace ([ME08](Metallurgy#me08--blast-furnace "Blast Furnace · CORE · Medieval")) is CORE and opens with either fuel, Coal Discovery or Charcoal Production, and with either mill, the Water Mill or the Windmill, so it exists in every world and needs no river. Where there are no coal seams, its Charcoal Kilns make Coal from worked fuel tiles — Forest, Jungle or Peat Cutting — and trade can supply the rest ([§1.2](Discovery-Mechanics#strategic-resource-access)).
9. Vehicles/motorisation always achievable: the Internal Combustion Engine ([MC09](Mechanics#mc09--internal-combustion-engine "Internal Combustion Engine · CORE · Modern")) is CORE and opens with either fuel — petroleum, or distilled alcohol — so it exists in every world. Where there are no wells, its Distillery Fuel Depots make Oil from worked Farms, and trade can supply the rest ([§1.2](Discovery-Mechanics#strategic-resource-access)).
10. Polymer/materials science path always reachable ([CH09-W](Chemistry#ch09-w--bio-organic-synthesis "Bio-Organic Synthesis · STANDARD · Modern") bio-organic synthesis, a STANDARD Competing Solution; in [FOSSIL_FUELS_ABSENT](Worked-Example-Worlds#the-no-fossil-fuels-world) worlds its primary is absent, so it has no detour margin and can never be locked out). Its prerequisites are CORE and STANDARD only: Mycological Knowledge speeds it but is not required.
11. **World Truth sampling is constraint-checked**: after axes are sampled ([Section 5](World-Truths)), the generator verifies rules 1–10 hold; violating combinations are re-sampled. The FTL master axis derives dependent truths so contradictory worlds cannot exist.
12. **Victory is never dice-locked**: every breakthrough required for the viable FTL method is CORE or STANDARD, all of which can be Revealed through theory or proximity, and any Revealed breakthrough with Discovered prerequisites can be completed deterministically as a Grand Endeavour ([Section 1.5](Grand-Endeavours)), whether or not its idea has occurred. A STANDARD idea the victory waits on comes back by itself if its moment passes (rediscovery on demand, [§1.2](Discovery-Mechanics#ideas-and-their-moment), v3.120). A player who pursues victory methodically cannot be stopped by chance — only slowed by it.

## Knowledge Diffusion

See [Section 1.2](Discovery-Mechanics) for full details. Summary:
- After the Printing Press: CORE and STANDARD breakthroughs held by half a civilisation's contacts arrive free 10 turns later
- After the Internet: 5 turns, UNCOMMON included; RARE never diffuse, and what the old roll bonuses become is proposed, not decided ([§1.2](Discovery-Mechanics#in-brief))
- UNIQUE breakthroughs are always exempt from diffusion

## The "Almost Discovered" Mechanic

When a breakthrough under study passes four-fifths of its meter: "*Your scholars report promising developments in [Focus Area]...*" (the focus, never the breakthrough: meters stay hidden).

## Technology Trading & Espionage

- **Trading**: Breakthrough can be traded between civs. Recipient gains 75% effectiveness until they accumulate matching Insight through their own research (representing full local understanding).
- **Espionage**: Stolen breakthroughs operate at 50% effectiveness.
- **Reverse Engineering**: Chance from captured units/cities.
- **UNIQUE breakthroughs**: Cannot be traded or stolen. The special buildings, units, and abilities from UNIQUEs are exclusive to the discovering civilisation. Other civs can see the effects but cannot replicate them. This is the primary mechanism for civilisation differentiation in the mid-to-late game.
- **Strategic Resources**: Active trade agreements importing a resource count as "in territory" for prerequisite purposes. Losing the agreement means losing access.

## Competing Solutions Reference

Every Competing Solutions group ([§1.2](Competing-Solutions)). Each alternative is STANDARD with a detour margin of ×1.5 while its primary exists in this world; discovering the primary first locks the alternative out for that civilisation.

| Goal | Primary | Alternative | If the primary arrives later |
|---|---|---|---|
| Spanning a roof | Arch Construction ([CO03](Construction#co03--arch-construction "Arch Construction · CORE · Ancient")) | Corbel Arch/Vault ([CO05](Construction#co05--corbel-archvault "Corbel Arch/Vault · STANDARD · Ancient")) | superseded |
| Mounted shock troops | Cavalry Tactics ([WA07](Warfare#wa07--cavalry-tactics "Cavalry Tactics · STANDARD · Ancient")) | Chariot Warfare ([WA08](Warfare#wa08--chariot-warfare "Chariot Warfare · STANDARD · Ancient")) | superseded |
| Bulk inland transport | Railway Network ([CO23](Construction#co23--railway-network "Railway Network · CORE · Early Modern")) | Industrial Canal Network ([WM11](Water-Management#wm11--industrial-canal-network "Industrial Canal Network · STANDARD · Early Modern")) | superseded |
| A prime mover from fire | Steam Engine ([MC08](Mechanics#mc08--steam-engine "Steam Engine · CORE · Early Modern")) | Atmospheric Engine ([TH14](Thermodynamics#th14--atmospheric-engine "Atmospheric Engine · STANDARD · Medieval")) | superseded — no new Engine Houses; existing ones keep pumping until converted into a Steam Works |
| Industrial chemistry | Petrochemistry ([CH09](Chemistry#ch09--petrochemistry "Petrochemistry · STANDARD · Modern")) | Bio-Organic Synthesis ([CH09-W](Chemistry#ch09-w--bio-organic-synthesis "Bio-Organic Synthesis · STANDARD · Modern")) | persists — it needs no Oil |
| Thermal power | Coal Power Plant ([ES03](Energy-Systems#es03--coal-power-plant "Coal Power Plant · STANDARD · Modern")) | Biomass Power Plant ([ES03-W](Energy-Systems#es03-w--biomass-power-plant "Biomass Power Plant · STANDARD · Modern")) | persists — it needs no Coal and makes no smoke |
| Flexible power | Oil Power Plant ([ES05](Energy-Systems#es05--oil-power-plant "Oil Power Plant · STANDARD · Modern")) | Alcohol/Biogas Power Plant ([ES05-W](Energy-Systems#es05-w--alcoholbiogas-power-plant "Alcohol/Biogas Power Plant · STANDARD · Modern")) | persists — it needs no Oil |
| Power beyond basic fission | Nuclear Fusion ([NP04](Nuclear-Physics#np04--nuclear-fusion "Nuclear Fusion · STANDARD · Atomic")) | Advanced Fuel Cycles ([NP-F01](Nuclear-Physics#np-f01--advanced-fuel-cycles "Advanced Fuel Cycles · STANDARD · Atomic")) | persists — the deep fission chain it opens keeps its micro-reactors and endurance |
| The endgame plant | Fusion Reactor ([ES08](Energy-Systems#es08--fusion-reactor "Fusion Reactor · STANDARD · Space")) | Advanced Fission ([ES14](Energy-Systems#es14--advanced-fission "Advanced Fission · STANDARD · Space")) | persists — it is part of the deep fission chain |
| Fission fuel | Nuclear Fission Plant ([ES06](Energy-Systems#es06--nuclear-fission-plant "Nuclear Fission Plant · CORE · Atomic")) | Thorium Reactor ([NP08](Nuclear-Physics#np08--thorium-reactor "Thorium Reactor · STANDARD · Atomic")) | persists — it needs no Uranium and cannot melt down |
| A compact prime mover | Internal Combustion Engine ([MC09](Mechanics#mc09--internal-combustion-engine "Internal Combustion Engine · CORE · Modern")) | Stirling Engine Mastery ([TH08](Thermodynamics#th08--stirling-engine-mastery "Stirling Engine Mastery · STANDARD · Early Modern")) | persists — it burns anything |
| Calculation | Programmable Computer ([CP01](Computing#cp01--programmable-computer "Programmable Computer · CORE · Atomic")) | Analog Computing Mastery ([CP13](Computing#cp13--analog-computing-mastery "Analog Computing Mastery · STANDARD · Modern")) | superseded — but the perceptron road it opens persists |
| Machine intelligence | Artificial Intelligence (Narrow) ([CP07](Computing#cp07--artificial-intelligence-narrow "Artificial Intelligence (Narrow) · STANDARD · Atomic")) | Perceptron Machines ([CP14](Computing#cp14--perceptron-machines "Perceptron Machines · STANDARD · Atomic")) | persists — a city chooses a Perceptron Laboratory or an AI Lab |
| Treating infection | Antibiotics ([MD06](Medicine#md06--antibiotics "Antibiotics · STANDARD · Atomic")) | Phage Therapy ([MD20](Medicine#md20--phage-therapy "Phage Therapy · STANDARD · Modern")) | persists — a city chooses a Phage Institute or a Medical Lab |
| Electrification | Power Grid ([EL07](Electricity#el07--power-grid "Power Grid · CORE · Modern")) | Direct-Current Stations ([EL14](Electricity#el14--direct-current-stations "Direct-Current Stations · STANDARD · Modern")) | persists — it works where the network does not reach |
| Fixed nitrogen for the fields | Catalysis ([CH12](Chemistry#ch12--catalysis "Catalysis · STANDARD · Modern")) | Nitrate Fertiliser ([FA16](Farming#fa16--nitrate-fertiliser "Nitrate Fertiliser · STANDARD · Early Modern")) | superseded |

### Interaction with World Truths

When a Removal Truth removes the primary, a foundational axis forecloses it, or a frontier axis dead-ends it (Nuclear Fusion in an FQ2-Impossible world), the alternative loses its margin, takes the primary's tier and can never be locked out — a dead-ended breakthrough locks out nothing. This is the core mechanism of the alternative industrial and energy paths: they add no breakthroughs; they *protect* existing ones from obsolescence.

## Dual-Path Discovery

Some breakthroughs can be discovered through multiple Focus Areas (noted on each breakthrough). These are discovered only once — whichever focus completes the study first claims it. This means a civilization investing in Farming might accidentally discover Catalysis ([CH12](Chemistry#ch12--catalysis "Catalysis · STANDARD · Modern")) before a rival's [Chemistry](Chemistry) focus does.

Every dual path, as recorded on the focus pages:

| Breakthrough | Home focus | Also reachable through |
|---|---|---|
| [CH08 Explosives (non-gunpowder)](Chemistry#ch08--explosives-non-gunpowder "Explosives (non-gunpowder) · STANDARD · Modern") | [Chemistry](Chemistry) | [Mining](Mining) |
| [CH12 Catalysis](Chemistry#ch12--catalysis "Catalysis · STANDARD · Modern") | [Chemistry](Chemistry) | [Farming](Farming) |
| [EL12 Room Temperature Superconductor](Electricity#el12--room-temperature-superconductor "Room Temperature Superconductor · RARE · Atomic") | [Electricity](Electricity) | [Electronics](Electronics), [Materials Science](Materials-Science) |
| [ES03-W Biomass Power Plant](Energy-Systems#es03-w--biomass-power-plant "Biomass Power Plant · STANDARD · Modern") | [Energy Systems](Energy-Systems) | [Farming](Farming) |
| [ES13 Biomass/Biogas](Energy-Systems#es13--biomassbiogas "Biomass/Biogas · STANDARD · Modern") | [Energy Systems](Energy-Systems) | [Farming](Farming), [Chemistry](Chemistry) |
| [F06 Greek Fire](Fire#f06--greek-fire "Greek Fire · UNCOMMON · Classical") | [Fire](Fire) | [Seafaring](Seafaring), [Warfare](Warfare) |
| [FA03 Selective Breeding](Farming#fa03--selective-breeding "Selective Breeding · STANDARD · Ancient") | [Farming](Farming) | [Animal Husbandry](Animal-Husbandry) |
| [GN08 Bio-Computing](Genetics#gn08--bio-computing "Bio-Computing · RARE · Atomic") | [Genetics](Genetics) | [Computing](Computing) |
| [GN09 Massively Parallel Bio-Processing](Genetics#gn09--massively-parallel-bio-processing "Massively Parallel Bio-Processing · STANDARD · Atomic") | [Genetics](Genetics) | [Computing](Computing) |
| [GN11 Organic Neural Architecture](Genetics#gn11--organic-neural-architecture "Organic Neural Architecture · STANDARD · Space") | [Genetics](Genetics) | [Computing](Computing) |
| [GN14 Animate Intelligence](Genetics#gn14--animate-intelligence "Animate Intelligence · UNCOMMON · Space") | [Genetics](Genetics) | [Computing](Computing) |
| [MC04 Windmill](Mechanics#mc04--windmill "Windmill · CORE · Medieval") | [Mechanics](Mechanics) | [Energy Systems](Energy-Systems) |
| [MC09 Internal Combustion Engine](Mechanics#mc09--internal-combustion-engine "Internal Combustion Engine · CORE · Modern") | [Mechanics](Mechanics) | [Chemistry](Chemistry) |
| [MD-V01 Vital Essence Medicine](Medicine#md-v01--vital-essence-medicine "Vital Essence Medicine · STANDARD · Atomic") | [Medicine](Medicine) | [Genetics](Genetics) |
| [MD04 Vaccination](Medicine#md04--vaccination "Vaccination · STANDARD · Early Modern") | [Medicine](Medicine) | [Animal Husbandry](Animal-Husbandry) |
| [MI13 Wood Gas Production](Mining#mi13--wood-gas-production "Wood Gas Production · STANDARD · Early Modern") | [Mining](Mining) | [Chemistry](Chemistry) |
| [O15 Mechanical Weather Predictor](Observation#o15--mechanical-weather-predictor "Mechanical Weather Predictor · STANDARD · Early Modern") | [Observation](Observation) | [Mechanics](Mechanics) |
| [SF15 Ekranoplan](Seafaring#sf15--ekranoplan "Ekranoplan · RARE · Atomic") | [Seafaring](Seafaring) | [Aeronautics](Aeronautics) |
| [TH08 Stirling Engine Mastery](Thermodynamics#th08--stirling-engine-mastery "Stirling Engine Mastery · STANDARD · Early Modern") | [Thermodynamics](Thermodynamics) | [Mechanics](Mechanics), [Energy Systems](Energy-Systems) |
| [TR16 Phase Exchange](Trade#tr16--phase-exchange "Phase Exchange · UNCOMMON · Modern") | [Trade](Trade) | [Chemistry](Chemistry) |
| [WA10 Gunpowder](Warfare#wa10--gunpowder "Gunpowder · CORE · Medieval") | [Warfare](Warfare) | [Chemistry](Chemistry) |
| [WM05 Water Mill](Water-Management#wm05--water-mill "Water Mill · CORE · Classical") | [Water Management](Water-Management) | [Energy Systems](Energy-Systems) |
