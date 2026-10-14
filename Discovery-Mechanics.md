<sub>Design document §1.1–1.2</sub>

## Core Concept

Players do not research specific technologies. Instead, they assign research effort to **Focus Areas** — broad fields of inquiry such as *[Fire](Fire)*, *[Farming](Farming)*, or *[Electricity](Electricity)*. Over time, investment in a Focus Area produces **Breakthroughs**: specific discoveries that grant technologies, units, buildings, or abilities. Some Breakthroughs unlock new Focus Areas.

## The Active Focus (single-focus model)

A civilisation directs its research at **one Focus Area at a time** — the *active focus*, which receives the bulk of the civilisation's Insight each turn. Switching focus is a deliberate strategic choice (see the research-screen concept), not a per-turn slider allocation: each turn's commitment matters, and the resulting technology profile is characterfully uneven rather than uniformly broad. The active focus does **not** consume all of a civilisation's Insight, however: a fixed share is always **spread** across every other Focus Area the civilisation currently qualifies for, so unfunded areas still creep forward on their own and serendipitous cross-focus discovery ([Section 1.4](Discovery-States)) remains possible. The active/spread split, and how it changes over the course of the game, is detailed under *[Early-Game Pacing & Insight Routing](#early-game-pacing--insight-routing)* below. A Grand Endeavour ([Section 1.5](Grand-Endeavours)), while active, *is* the civilisation's focus.

## Insight and Discovery

Each turn a Focus Area receives Insight (as the active focus, or through its share of the spread), it accumulates *Insight Points* toward that Focus. Insight is tracked separately per Focus Area. Each Breakthrough has a **minimum Insight threshold** in its Focus Area — the amount needed before it becomes eligible for discovery.

Every turn, a hidden **discovery roll** occurs for every Breakthrough where:
1. The player meets all prerequisites (other breakthroughs, resources, etc.)
2. The player has accumulated enough Insight in the relevant Focus Area to meet the minimum threshold
3. The Focus Area is receiving Insight this turn — either as the active focus (rolls at full strength) or through its share of the spread (rolls at a reduced rate). Because a share is always spread across every qualifying Focus Area, all of them roll every turn; the active focus simply rolls hardest.

If the roll succeeds, the Breakthrough is discovered. Excess Insight above the minimum threshold provides a bonus to the roll, improving the chance of success.

## Early-Game Pacing & Insight Routing

The single-focus model raises two early-game risks: that collecting the many foundational breakthroughs spread across the five starting Focus Areas becomes focus-switching busywork, and that the opening feels slower than the "a discovery every couple of turns" cadence players expect. Three rules address this.

*1. The 80/20 active/spread split (environment-weighted).* The active focus receives most of the civilisation's Insight; the remainder is spread across every other qualifying Focus Area rather than lost. That spread share is **weighted by the civilisation's environmental modifiers** ([Section 1.3](Environmental-Modifiers)), not divided flat: a coastal civilisation's spread tilts toward Seafaring and Trade, a highland civilisation's toward Mining and Observation. This preserves the "your geography shapes your research" character the game wants while making the spread a simple routing rule rather than a separate building-fed system. The spread means you are never *forced* to switch focus to make progress on the foundations — funding one area accelerates it, but neglect is not punished, and every qualifying focus is always rolling (at the reduced spread rate).

Because the spread is divided across *all* currently-qualifying Focus Areas, it thins automatically as the tree fans out: a 20% spread over four early foci is a meaningful ~5% each, but the same 20% over twenty-plus late-game foci is background noise. Research is therefore naturally broad in the opening and naturally concentrated later, with no explicit decay rule required.

*2. Specialisation of Labour ([SO05](Social-Organization#so05--specialization-of-labor "Specialization of Labor · CORE · Ancient")) unlocks *hard* focus, not focus itself (soft model).* Before [SO05](Social-Organization#so05--specialization-of-labor "Specialization of Labor · CORE · Ancient"), the split is a gentle **50/50** — the civilisation can always lean somewhere, but cannot yet concentrate sharply. Discovering **[SO05](Social-Organization#so05--specialization-of-labor "Specialization of Labor · CORE · Ancient") (Specialisation of Labor)** moves the split to **80/20**, roughly doubling the concentrating power of the active focus. This gives the mechanic a thematic milestone (a society that has not yet specialised its labour cannot direct its inquiry sharply) without ever creating a dead-agency window: even at 50/50, and even against a slow start, the player is always steering. [SO05](Social-Organization#so05--specialization-of-labor "Specialization of Labor · CORE · Ancient") is gated on a population-5 city, which on standard speed lands around **turn 25–40** — after the Primitive-era CORE flurry and just as the tree begins to branch, which is exactly when sharper concentration starts to matter. The gate scales with game speed automatically (Unciv applies the game-speed modifier to city growth), so the timing stays proportional on Quick/Epic/Marathon. *(A "hard" variant — 0/100 spread before [SO05](Social-Organization#so05--specialization-of-labor "Specialization of Labor · CORE · Ancient"), i.e. no ability to prioritise at all until it is discovered — was considered and rejected: with the prioritisation unlock itself un-prioritisable, a slow food start could leave the opening inert. It remains available as a tuning knob if a starker "primitive societies did not direct their research" statement is ever wanted.)*

*3. Front-loaded CORE.* CORE breakthroughs in the Primitive and Ancient eras use low Insight thresholds and high base roll chances, so the foundational scaffolding fills in quickly and in satisfying bursts (several breakthroughs can fire in a single turn, since the roll is per-breakthrough). The intent is an opening that feels *faster* than the base game's tech-every-few-turns, structured as flurries of discovery rather than a single steady drip, with difficulty ramping up as the eras advance.

A **focus queue** UX affordance supports all of the above: the player may pre-set an order of Focus Areas that auto-advances when the active focus stalls (nothing eligible is making progress), so sequencing through the foundations never requires per-turn clicking. Exact roll percentages and threshold values are deliberately left to a tuning pass rather than fixed here.

## Insight Scale & Calibration

Insight is generated on the **same scale as base-game science** — a 1:1 mapping, not a separate currency. A civilisation's per-turn science output (from population, buildings, specialists, trade routes, era scaling) *is* its per-turn Insight, simply routed to Focus Areas via the active/spread split rather than spent on a single chosen technology. This inherits Unciv's already-balanced science curve across the whole game and gives thresholds a ready calibration anchor: the vanilla tech-cost progression (20 / 35 / 55 / 105 / … / 9500 science per era-column) is a sound guide for how thresholds should *grow* across eras, even where early absolute values are deliberately set lower (see front-loading, above).

Two implementation points follow from the 1:1 mapping:

- **Per-focus Insight is stored as a floating-point value, not an integer.** Base Unciv accumulates research toward a single tech in whole numbers (`techsInProgress: HashMap<String, Int>`), which is fine when all science funds one target. Under the spread model a focus may receive a fractional share per turn (20% of a small science total, divided across several foci), which would round to zero and never accumulate under integer storage. Since the accumulation loop is being rewritten regardless, per-focus Insight uses a float so small spread shares still add up over time.
- **The per-city cost modifier is retained, applied to the threshold.** Base Unciv multiplies each tech's cost by `1 + (cities − 1) × techCostPerCityModifier` (`TechManager.costOfTech`) — the vanilla mechanism that stops wide empires out-researching tall ones. Because breakthroughs are gated by a fixed threshold rather than a purchased cost, that balancing effect is lost unless the same multiplier is applied to the **threshold**: a wider empire needs proportionally more accumulated Insight in a focus before a breakthrough becomes eligible. This preserves the vanilla tall-vs-wide balance rather than granting wide play a research advantage. (The vanilla catch-up modifier `getScienceModifier` is *not* carried over — Knowledge Diffusion replaces it.)

A threshold is an **eligibility floor plus a roll**, not a purchase price: time-to-discovery is turns-to-reach-threshold *plus* the expected rolls until success, with excess Insight above the threshold feeding the roll. Both the threshold values and the excess-to-roll-bonus curve are tuning parameters left unfixed here.

*Optional refinement (noted, not adopted):* the per-city penalty could instead be **split** — a larger threshold increase paired with a **bonus to the discovery roll**, representing "more pairs of eyes on the problem." Wide empires would then be slower *on average* than tall ones but more *predictable* in their timing (less dependent on a lucky roll once eligible), while tall empires reach eligibility sooner but ride more variance. It is a pleasing flavour hook, but it adds tuning surface for a second-order effect; the plain threshold multiplier is the recommended default unless playtesting shows a reason to want that trade-off.

## Strategic Resource Access

Breakthroughs that require specific resources (e.g. "iron deposits in territory") can be satisfied by:
1. **Extraction:** The resource exists in your territory and you've built the relevant improvement.
2. **Trade:** You have an active trade agreement importing the resource from another civilisation. Trade-accessed resources count as "in territory" for prerequisite purposes.
3. **Conquest:** You've captured territory containing the resource.

This means a maritime civilisation with no iron mines can still research Iron Smelting if they're importing iron through trade — but at the mercy of their trade partner. Losing the trade agreement means losing access until they secure an alternative source.

*Section 1.2 continues on [Breakthrough Tiers](Breakthrough-Tiers), [Competing Solutions](Competing-Solutions), [Knowledge Diffusion](Knowledge-Diffusion).*
