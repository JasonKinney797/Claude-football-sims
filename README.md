# Claude-football-sims
All files needed for Claude football sims: RBVA, Uplayer, youth structures. Also the US Basketball universe.

## Start here (for a new chat with no memory)

Read these in order before setting up or continuing any football sim:

| # | File | What it covers |
|---|---|---|
| 1 | [`guides/01_Workflow_and_File_Format.md`](guides/01_Workflow_and_File_Format.md) | How a campaign runs, who decides what, the season-file format, the chat reply, writing rules |
| 2 | [`guides/02_Realism.md`](guides/02_Realism.md) | Rolls not judgement; ratings; coaches, cast, looks; youth rules; scouting; social media; the wider world |
| 3 | [`guides/03_Models.md`](guides/03_Models.md) | Every model: development (rates, curve, catch-up, ageing, height), teams and matches (tactical integration, execution, goals, opponents, knockouts), approaches, social reach, the world |
| 4 | [`guides/04_Perfect_Players.md`](guides/04_Perfect_Players.md) | What "perfect" means, the guarantee for every position, how the midfielder's guarantee is modelled |
| 5 | [`guides/05_Universe_Facts.md`](guides/05_Universe_Facts.md) | World-building facts that aren't in a rulebook |
| 6 | [`uplayer/Uplayer_Rulebook.md`](uplayer/Uplayer_Rulebook.md) | Uplayer: groups, selection, staff, pillars, Sundays, philosophy, social media |
| 7 | [`guides/06_Basketball.md`](guides/06_Basketball.md) | **Basketball sims only**: level mapping, ratings, the game model, youth formats, rulebook rulings, perfect basketball guarantees, the US Basketball campaign |
| 8 | The structure files below that the campaign uses |

**The rulebooks are the source of truth.** Where a guide and a rulebook differ, the rulebook wins.

## Examples

| File | What it shows |
|---|---|
| [`examples/`](examples/) | Finished season files from earlier campaigns, as a model for new ones. First: **a perfect striker's season** (U11 Provinciaal), with notes on which guide rule each section shows |

## Structure files (current versions)

| File | What it covers |
|---|---|
| [`structure/belgium/Voetbal_Vlaanderen_Youth_Rulebook_v1.7.md`](structure/belgium/Voetbal_Vlaanderen_Youth_Rulebook_v1.7.md) | The Belgian youth structure: levels (Gewestelijk to Elite 1), formats, promotion, Youth Beker, licences, the VV app |
| [`structure/uefa/UEFA_Youth_Framework_Rulebook_v1.5.md`](structure/uefa/UEFA_Youth_Framework_Rulebook_v1.5.md) | The youth structure across all 55 UEFA nations, the Youth Champions/Europa/Conference Leagues, international transfers, **youth national teams with the Youth EURO and Youth World Cup** |
| [`structure/uefa/annexes/`](structure/uefa/annexes/) | Country annexes: **DEU**, **ESP**, **FRA** (v1.0) |
| [`structure/congo/DR_Congo_Youth_Rulebook_v1.3.md`](structure/congo/DR_Congo_Youth_Rulebook_v1.3.md) | The DR Congo youth structure, U11 to U20: Kinshasa's four levels, Elite Katanga, city leagues and provincial championships in every province, zone tournaments and national finals, **and 301 clubs and academies in 22 cities with their histories** (Chapters 11–13), and the street teams of Kimbanseke and Masina (Chapter 14). From 2027-28; whole country 2028-29. Not part of the UEFA Framework |
| [`structure/england/England_Youth_Rulebook_v1.3.md`](structure/england/England_Youth_Rulebook_v1.3.md) | The England youth structure, U12 to U18: District to Academy League 1 as one ladder, a licence open to every club that gives no league place, compensation for every club with a 24-month rule for quick second moves, FA Youth Cup open to every level. **Replaces Annex ENG v1.1 inside the UEFA Framework v1.5**: where they differ, this file wins |
| [`structure/usa/American_Soccer_Club_System_Rulebook.md`](structure/usa/American_Soccer_Club_System_Rulebook.md) | The US football (soccer) structure: one senior pyramid MLS → USL Premier → Championship → League One → AAND → SD1–SD3 with promotion and relegation, women's pyramid, youth levels (MLS NEXT → USL Academy League → AAND Academy League → Youth SD1–SD3), high school and college pyramids, and **Annex USA** to the UEFA Youth Framework. Announced 2023/24, full system from 2026/27, in Europe from 2030/31 |
| [`structure/rbva/RBVA_Rulebook.md`](structure/rbva/RBVA_Rulebook.md) | The RBVA rulebook (consolidated edition). Amended: Art. 10 (5–9 matches a month), Art. 43 (no fee below 1B unless a 1A/1B affiliate) |
| [`structure/rbva/RBVA_Universe_Merged_Annex_v1.2.md`](structure/rbva/RBVA_Universe_Merged_Annex_v1.2.md) | How RBVA fits the youth structure and the UEFA Framework; the scouting model; the development model with the catch-up rule; **the split-schedule match model and the dead-week rule** (v1.2). **The rulebook takes precedence** |
| [`structure/basketball/US_Basketball_Club_System_Rulebook.md`](structure/basketball/US_Basketball_Club_System_Rulebook.md) | The American Basketball Club System (not football). Announced 2022/23, full system from 2026/27 |
| [`structure/basketball/US_Basketball_Structuring_2022-2026.md`](structure/basketball/US_Basketball_Structuring_2022-2026.md) | The rolled structuring from the announcement to 1 July 2026: G League, AAND, academy grades, the first youth season, university clubs, California tier 4. Script in [`structure/basketball/scripts/`](structure/basketball/scripts/) |

Older versions are in [`structure/archive/`](structure/archive/).
