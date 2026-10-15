<sub>Design document §2</sub>

| Era | Approximate Real-World Analogue | Threshold |
|---|---|---|
| **Primitive** | Prehistory — Early Bronze Age | Starting era |
| **Ancient** | Bronze Age — Iron Age | 5 Breakthroughs from Ancient+ (provisional) |
| **Classical** | Classical Antiquity — Early Medieval | 3 Breakthroughs from Classical+ (provisional) |
| **Medieval** | Medieval — Early Renaissance | 3 Breakthroughs from Medieval+ (provisional) |
| **Early Modern** | Renaissance — end of the Industrial Revolution (to c. 1840) | 5 Breakthroughs from Early Modern+ (provisional) |
| **Modern** | Industrial Age — Second World War (c. 1840–1945) | 7 Breakthroughs from Modern+ (provisional) |
| **Atomic** | Nuclear and Information Ages (c. 1945–2000) | 6 Breakthroughs from Atomic+ (provisional) |
| **Space** | Near future — orbital and deep space (2000 onwards) | 4 Breakthroughs from Space+ (provisional) |
| **Interstellar** | FTL and Beyond | Endgame |

## Era entry — provisional, a lever for playtesting

A civilisation enters an era when it holds the number of breakthroughs above from that era or later. Entering an era unlocks the policy branches tied to it, applies the era's own uniques (some reach the whole game, such as a spy for every major civilisation once anyone enters a given era), raises Faith purchase prices, and changes embarked units' defence, research agreements' cost and the AI's valuation of cities. The fork's costs, cost scaling and discovery pricing do not depend on it: they follow the era of the row, or the civilisation's development. Base Civ V enters an era with its first technology from it, which suits a dense chain of techs whose leading edge is never far ahead of the rest. Here a single breakthrough can arrive well ahead of its era — through a specialist, or luck — and under that rule a Mathematics specialist would enter the Early Modern to Atomic eras 0.8–1.1 eras early (up to 1.7), firing game-wide triggers early for everyone. The counts are about a tenth of each era's expected discoveries, so a thin era needs fewer: a balanced civilisation then enters within about 0.15 era of its development, the thin Classical era about a third of an era late. They were measured on the rate-model candidate in the discovery workshop, so they depend on the discovery model's pace and must be confirmed once that is chosen. The previous counts (8, 12, 15, 18, 20, 18, 15) dated from the first draft and left entry up to an era behind development.

## Era boundaries

Each era is a span of the Insight curve: a civilisation's development is in an era while its cumulative Insight lies inside the span, and an era's discovery price is its span ÷ its expected discoveries ([§1.2](Discovery-Mechanics#insight-development-and-price)), so each discovery costs the same share of the era. The spans are set so that discoveries come at an even pace — about 0.8 a turn in every era, about 260 in a game — and so that a science victory takes as long as in base Civ V at every skill level: about 262 turns for a strong player, 320 for a good one and 396 for a casual one, against base Civ V's 260, 320 and 400 ([§7](Base-Game-Object-Assignments#era-lengths), Era lengths). Base Civ V's own eras, its tech-column costs, are shown for comparison; the fork's no longer coincide with them.

| Era | Insight span | Ends at | Turns (good player) | Price per discovery | Base Civ V's span |
|---|---|---|---|---|---|
| **Primitive** | 149 | 149 | 30 | 5 | 160 |
| **Ancient** | 572 | 721 | 31 | 14 | 385 |
| **Classical** | 1,538 | 2,259 | 32 | 65 | 1,275 |
| **Medieval** | 4,269 | 6,528 | 37 | 144 | 3,900 |
| **Early Modern** | 17,041 | 23,569 | 52 | 439 | 19,250 |
| **Modern** | 51,592 | 75,161 | 60 | 951 | 41,300 |
| **Atomic** | 68,607 | 143,768 | 49 | 1,369 | 46,000 |
| **Space** | 51,842 | 195,610 | 29 (provisional) | 1,119 (×0.8, v3.112) | 90,200 |

The Space era's span is provisional. The FTL endgame ([§4](FTL-Endgame)) widened the era with the signature fields' pools and, at the span's price, stretched it from the provisional 29 turns to 45–50; v3.112 therefore sets its price per discovery 20% below the span's (1,399 → 1,119), which scales every Space-era row alike — tests, builds, instruments' breakthroughs and pools. Measured on the full design, a good economy then wins near turn 295 and an average one near 380 (see the v3.112 changelog). Era *entry* (above) is separate from these spans and was measured before they were redrawn.

**Breakthroughs by era:** [Primitive (49)](Breakthroughs-by-Era#primitive) · [Ancient (73)](Breakthroughs-by-Era#ancient) · [Classical (43)](Breakthroughs-by-Era#classical) · [Medieval (41)](Breakthroughs-by-Era#medieval) · [Early Modern (49)](Breakthroughs-by-Era#early-modern) · [Modern (81)](Breakthroughs-by-Era#modern) · [Atomic (86)](Breakthroughs-by-Era#atomic) · [Space (122)](Breakthroughs-by-Era#space)
