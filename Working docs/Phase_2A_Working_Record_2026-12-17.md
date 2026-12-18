# Current Phase | Akaysha MidTerm Inputs & Uncertainty Framework
**As of:** 17 December 2026  
**Active phase:** 2A - Conceptual Uncertainty Classification  
**Status:** In progress. On 17 December 2026 Blake agreed seven classification principles question by question (see the "Claude's independent assessment" section and the decision log). Not yet done: Blake's sign-off of the whole set and a decision to move to 2B. The original "Proposals on the table" below are the starting point and are superseded where the decision log says so.  
**Owner for decisions:** Blake Kirby

## Completed baseline
- Phase 1 inventory across eleven domains formally closed 16 December 2026; no material missing input category identified.
- Technical clarification addendum subsequently records findings and unresolved work, notably bidding pipeline, battery optimisation and thermal characteristics.
- Authoritative inventory and addendum must be read in full; this file does not replace them.

## Current objective
Agree a concise classification of significant uncertainty sources and how those sources relate to possible forecast treatments. Establish the conceptual boundary between real-world market outcomes, market behaviour, estimation uncertainty, model representation and configuration. Identify how underlying drivers map to multiple PLEXOS properties and how dependencies are recognised.

## Proposals on the table (NOT agreed)
- Three source groups: A future market conditions; B market/participant behaviour; C model representation/configuration.
- Separate treatment labels: fixed assumption; probabilistic candidate; sensitivity/stress test; model limitation/improvement; deferred/excluded.
- Cross-cutting attributes: variability versus knowledge/estimation uncertainty, dependencies, materiality, evidence quality, model readiness.
- Preliminary screen for materiality and feasibility before detailed probability design.
Claude should independently critique these, not endorse them by default.

## Phase 2A boundaries
- Do not assign probabilities, distributions or weights.
- Do not design scenarios, sampling algorithms, run automation or technical architecture.
- Do not populate the full inventory classification matrix.
- Do not modify the authoritative inventory, addendum, methodology workbook, governance or PLEXOS model without approval.
- Keep Atom/Bruton revenue modelling out of this phase.
- Technical investigations can proceed separately; do not make them prerequisites to conceptual progress.

## Questions for agreement
1. Is the three-group source structure sufficiently clear, and how should overlaps be represented?
2. Should the primary unit be the underlying uncertain driver, with a mapping to PLEXOS inputs?
3. When should a material but weakly evidenced uncertainty be treated as a sensitivity, limitation or probabilistic candidate?

## Suggested next interaction
Read all authoritative sources and `Phase_2_Handover_and_Decisions.md`. Critically assess the proposals using a few examples (coal retirement, weather years, data centre demand, transmission commissioning, historical bidding, battery optimisation). Identify substantive improvements, then agree principles with Blake. Do not generate a complete methodology.

## Candidate subsequent work
2B apply classifications to material drivers; initial materiality/feasibility screen; 2C probability/evidence/dependencies; 2D prioritisation; then forecast design, implementation, validation, analytics and eventual BESS revenue integration. Sequence subject to agreement.

## Claude's independent assessment, 17 December 2026 (points 1-7 now agreed by Blake, one at a time; see decision log)
In plain words. Full reasoning is in the chat of that date; this is the short record so other windows start from the same place. Where Blake changed a point, the decision log wording prevails (notably point 7: lean towards including material items with weak evidence, using deliberately wide ranges).

**What seems sound in the proposals**
- Keep "what we are unsure about" separate from "what we do about it". Pinning a number does not mean we are sure of it.
- Start from the real-world thing that is uncertain (e.g. when a coal unit closes), then list every place in PLEXOS it touches.
- Spreading of uncertainty across several inputs, weak evidence and readiness of the model are *qualities of an item*, not extra categories of source.
- Do not force weakly evidenced items into probability ranges.

**Changes suggested**
1. **Group C is different in kind from A and B.** A and B are uncertainty about the real world. C is a possible flaw in our model of it. Quick test: *if our model were perfect, would this uncertainty still exist?* If yes, it belongs in A or B. If no, it is C. B is worth keeping separate because participants *react* to conditions (they are not independent of A) and past behaviour may not repeat.
2. **Tag C items by what would fix them:** a mistake or data problem (check and correct), a deliberate simplification (e.g. no unit commitment), or a settings choice.
3. **Split the "treatment" list.** For real-world items: pin it / give it a range with odds / run a named "what if". For model items: check and fix, or compare with history and disclose. "Deferred" is a status, not a treatment. A treatment is chosen per forecast release and can change as evidence improves.
4. **Record, for each real-world item, whether it is "re-rolled" each year or "one fact for the whole three years".** Weather is re-rolled. A late data centre or a delayed line stays late. This matters for three-year revenue totals.
5. **Record how items are linked,** including links that exist in reality but are missing in the model (hydro inflows and outage rates are not tied to the weather year; transmission and generation commissioning dates are not reconciled).
6. **Judge "matters" by what an uncertainty does to the price series** (updated after Blake's answer, see below): regional price spreads first, average price second (must be reasonable). Use rough plausible ranges for the screen, not probabilities.
7. **Weak-evidence rule (answers question 3 below).** First ask whether PLEXOS can represent the consequences properly; if not, it is a model limitation, not a "what if". If it can, ask whether a defensible range exists. Range but no defensible odds: "what if". Defensible odds (from history or documented expert judgement): probability candidate. Any headline distribution must say it is conditional on what was pinned and on how the model works.

**Worked examples** (coal closure timing, weather years, data centre demand, transmission timing, historical bidding, battery behaviour) are illustrations only, not a completed classification.

## Answers from Blake, 17 December 2026 (agreed)
- **What "matters" means.** PLEXOS does not project revenue. The price series is extracted and Akaysha's assets are dispatched against it in Atom/Bruton, with asset-specific degradation and round-trip efficiency. So for PLEXOS-stage uncertainties: **regional price spreads are most important; average price outcomes must also be reasonable.** (Also recorded in CLAUDE.md.)
- **One future or year by year.** **One unfolding future** is the right target. "Spot year" runs are sometimes used as a separate, deliberate choice.
- **Outage pattern.** Only one unfixed (randomly drawn each run) outage pattern is used at present. Consistent with the addendum (TB3).

## Evidence available: the v1.57 summary results dashboard
Blake supplied `Context/PLEXOS_MT_Claude_extraction.html` (PLEXOS Mid-Term Outlook v1.57, FY2027-29). It holds monthly regional price, battery-spread, coal-availability, wind/solar and tightness results for individual runs, labelled by weather reference year and by Basecase / Low / High (and Hot) case. **Claude's reading of it (not independently checked against the model; sample sizes are small):**
- **The Low/Central/High bundle moves prices more than weather year does, but we cannot say which ingredient is responsible.** Per Blake (see below), each case changes coal outage rates, data centre load *and* bidding together. For the same weather year, FY27 NSW average price moves roughly $18-28/MWh from Low to High (e.g. r2016: about $47, $58-60, $73). Across weather years inside Basecase alone the NSW range is about $52-62. Four-hour spreads move less, roughly 100 to 140 $/MWh. (High does show about 9% less NSW black-coal availability than Low, but Blake believes data centre load is probably the biggest driver. An earlier version of this note wrongly pointed at outage rates alone; corrected.)
- **Pure outage luck is visible.** Where the same weather year was run twice in Basecase (different random outage draws), FY27 NSW average price differed by up to about $4/MWh (r2015: 53.9 vs 58.1) and the NSW four-hour spread by about $13-15 (r2016: 119 vs 104; r2022: 111 vs 98). With one run per weather year we cannot separate "weather effect" from "outage luck".
- **FY29 looks different from FY27-28.** Fewer runs reach FY28-29 (6 of 12 in Basecase). FY29 coal availability falls (e.g. Victorian brown coal about 3.9 GW to 3.0 GW; Queensland black coal about 6.5 GW to 5.6 GW), and NSW average price rises from about $49-52 (FY28) to about $72-83 (FY29). This looks like retirement-driven, so retirement timing is probably material. To be confirmed.
- **Possible model problem in Tasmania.** In 4 of 8 Low-case runs the FY27 Tasmanian average price is $230-$1,130/MWh (others about $50-56). This looks like a model or hydro behaviour issue, not a market outcome. Worth checking.
- **The case runs use different weather years,** so comparisons across cases are only like-for-like where the same year appears in each (2016, 2018, 2019, 2022; used above).

## Further answers from Blake, 17 December 2026 (confirmed practice)
- **Low / Central / High are bundled scenarios.** They vary coal outage *rates* (the probability of outages; not different outage draws from one distribution), **and also data centre load and bidding.** Blake believes load is most likely the biggest driver of the differences. This is the *old scenario-based set-up* the project is moving away from, towards a stochastic forecast. This corrects the inventory's description of A3, which mentioned only forced outage rates. With Blake's approval, a correction note (CN1-CN4) was appended to the end of the 16 December addendum on 17 December 2026. The closed inventory itself is unchanged.
- **Weather years in a three-year run.** A single run uses the *same* weather year for all three years. Whether to instead sample combinations of weather years (different year each year) is an **open point for discussion**, not a decision.
- **Ten weather years is the standard approach.** The v1.57 dashboard shows more (fourteen different years across the three cases) because that run may not be a final run.
- "Hot" scenario: not yet explained; low priority.

## Open points (plain-language)
- **Weather-year combinations.** Should one unfolding future use a different weather year each year, drawn at random, instead of one year repeated three times? Link: the target is one unfolding future. For discussion; not decided.
- **Which ingredient drives the scenario differences?** Because outage rates, data centre load and bidding change together, the existing runs cannot separate them. This is a reason to unbundle them in the stochastic design. Whether any existing run set varies them separately is unknown.

## Decision log
| Date | Decision | Status |
|---|---|---|
| 2026-12-16 | Close Phase 1 inventory as complete for its intended purpose | Agreed |
| 2026-12-17 | Three-category source framework and separate treatment categories | Proposed; awaiting Blake's review |
| 2026-12-17 | Move project-wide development into Claude; keep current phase restrictions separate from permanent instructions | Agreed migration direction |
| 2026-12-17 | Communication standard: plain language, concrete examples, self-contained questions and outputs for readers who have not worked on the framework. Recorded in CLAUDE.md | Agreed (Blake's instruction) |
| 2026-12-17 | Claude's independent assessment of the Phase 2A proposals recorded above | Proposed; awaiting Blake's review |
| 2026-12-17 | Blake confirms prior PLEXOS runs exist and can be supplied as context for the materiality screen | Recorded; superseded by next row |
| 2026-12-17 | Yardstick for importance at PLEXOS stage: regional price spreads first, average price must be reasonable. Revenue is calculated downstream (Atom/Bruton) against the extracted price series. Recorded in CLAUDE.md | Agreed (Blake's answer) |
| 2026-12-17 | Target is one unfolding future; "spot year" runs are a separate deliberate use | Agreed (Blake's answer) |
| 2026-12-17 | v1.57 summary dashboard received (Context folder). Claude's reading recorded above as unchecked observations | Recorded |
| 2026-12-17 | Low/Central/High cases bundle coal outage rates, data centre load and bidding (old scenario set-up, being moved away from); corrects inventory A3 wording. Correction note CN1-CN4 appended to the addendum with Blake's approval; closed inventory unchanged | Confirmed practice (Blake) |
| 2026-12-17 | A run uses one weather year for all three years; ten weather years is the standard approach | Confirmed practice (Blake) |
| 2026-12-17 | Whether to sample combinations of weather years across the three years | Open for discussion |
| 2026-12-17 | Keep uncertainty about the real world apart from flaws in our model (test: "would it exist if our model were perfect?"). Model issues are checked, fixed or disclosed, not given probability odds. Assessment point 1 | Agreed (Blake, question 1 of 7) |
| 2026-12-17 | Participant behaviour (bidding etc.) is its own real-world group, separate from physical and market conditions, recorded as reacting to those conditions. Assessment point 1 | Agreed (Blake, question 2 of 7) |
| 2026-12-17 | Tag each model issue by kind: mistake or data problem (check and correct), deliberate simplification (accept and disclose), settings choice (can test alternatives). Assessment point 2 | Agreed (Blake, question 3 of 7) |
| 2026-12-17 | Treatments split: real-world items are pinned to one best estimate, given a range with odds, or run as a named "what if"; model issues are fixed, or compared with history and disclosed. "Deferred" is a status, not a treatment. Chosen per forecast release. Assessment point 3 | Agreed (Blake, question 4 of 7) |
| 2026-12-17 | Mark every real-world item as either "re-rolled each year" (e.g. weather, outage luck) or "one fact for the whole three years" (e.g. data centre timing, outage rate). Assessment point 4 | Agreed (Blake, question 5 of 7) |
| 2026-12-17 | Record links between real-world items, and flag links that exist in reality but are missing in the model. No handling design yet. Assessment point 5 | Agreed (Blake, question 6 of 7) |
| 2026-12-17 | Weak-evidence rule adopted, leaning towards inclusion: (1) can PLEXOS represent the consequences? If not, it is a model issue, not a "what if". (2) If yes, use a defensible range with odds where possible, including a deliberately wide range for material items with weak evidence; otherwise a named "what if" reported separately. Headline results must state what was pinned and what the model cannot represent. Assessment point 7 | Agreed (Blake, question 7 of 7). Exact wording of "lean towards including" to be refined in 2C |
| 2026-12-17 | Assessment point 6 (yardstick) was answered earlier: regional price spreads first, average price must be reasonable | Agreed (see above) |

**Transition rule:** After Blake agrees the phase's principles and authorises transition, update this file to record decisions, open issues, next phase and active restrictions. Never silently rewrite earlier decision history.
