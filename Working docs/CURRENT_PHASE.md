# Current Phase | Akaysha MidTerm Inputs & Uncertainty Framework
**As of:** 18 December 2026  
**Active phase:** 2C - Probability, evidence and dependency methodology. **Scope agreed with Blake on 17 December 2026 (see "Phase 2C scope" below); methodology work follows that scope.** Start prompt used: `Working docs/Phase_2C_Session_Start.md`.  
**Status:** Phase 2A principles signed off by Blake on 17 December 2026. **Phase 2B signed off and closed by Blake on 17 December 2026.** All eight item cards are saved in `Working docs/Phase_2B_Item_Cards.md`, and the combined review is in `Working docs/Phase_2B_Review.md`. See "Phase 2B sign-off and transition to 2C" below.  
**Owner for decisions:** Blake Kirby

> **Housekeeping note (17 Dec 2026):** This file was restructured at the point of sign-off. The complete pre-restructure text, including the original proposals, Claude's full assessment and the detailed v1.57 dashboard reading, is preserved unchanged in `Working docs/Phase_2A_Working_Record_2026-12-17.md`. The full decision log is retained below. Where this file and the older record differ, this file prevails.

## Completed baseline
- Phase 1 inventory across eleven domains closed 16 December 2026; no material missing input category identified.
- The technical clarification addendum records later findings and unresolved technical work (bidding pipeline, battery optimisation, thermal characteristics). A correction note (CN1-CN4, 17 Dec 2026) was appended to it: the old Low/Central/High cases bundle coal outage rates, data centre load and bidding.
- Authoritative inventory and addendum must be read in full; this file does not replace them.

## Phase 2A principles (agreed 17 December 2026)
Plain-language summary. Each was agreed by Blake one at a time, then signed off as a set.

**How we sort what we are unsure about**
1. **Start from the real-world driver, then map it to PLEXOS.** The thing that is uncertain is, e.g., "when does this coal unit close", not "the Units property in PLEXOS". For each driver, list every place in PLEXOS it touches, including consequences the model does not currently follow through. *(Signed off with the set; not put to Blake as a separate question.)*
2. **Real world versus model.** Test: *if our model were perfect, would this uncertainty still exist?* Yes: it is about the real world. No: it is a model issue.
3. **Two real-world groups.** (a) *Conditions*: physical and market facts such as weather, demand, closures, commissioning, outage rates. (b) *Behaviour*: how participants bid and operate, recorded as *reacting* to the conditions.
4. **Model issues are tagged by kind:** a mistake or data problem (check and correct); a deliberate simplification (accept and disclose); a settings choice (can test alternatives). Model issues never get probability odds.

**What we record about each real-world item**
5. **Persistence.** Mark each item "re-rolled each year" (e.g. weather, outage luck) or "one fact for the whole three years" (e.g. data centre timing, outage *rate*).
6. **Links.** Record what each item is linked to, and flag links that exist in reality but are missing in the model (e.g. hydro inflows and outage rates do not follow the weather year; transmission and generation dates are not reconciled). No design for handling links yet.

**What we do about each item**
7. **Treatments.** Real-world items are *pinned* to one best estimate (this does not mean we are sure of it), given a *range with odds*, or run as a named *"what if"* reported separately. Model issues are *fixed*, or *compared with history and disclosed*. "Deferred" is a status, not a treatment. Treatment is chosen per forecast release and can change.
8. **Weak-evidence rule, leaning towards inclusion.** First: can PLEXOS represent the consequences? If not, it is a model issue, not a "what if". If yes: use a defensible range with odds where possible, including a deliberately wide range for material items with weak evidence; otherwise a named "what if". Headline results must state what was pinned and what the model cannot represent. (Exact wording to be refined in 2C; must be reconciled with Governance v0.2 section 4.5, which sends anything without credible odds to separate sensitivities.)

**What "matters", and the target**
9. **Yardstick.** PLEXOS does not calculate revenue; the price series is extracted and assets are dispatched against it separately (Atom/Bruton). So importance is judged by effect on the price series: **regional price spreads first; average price must also be reasonable.** Use rough plausible ranges for screening, not probabilities.
10. **Target: one unfolding future** (one consistent three-year path). "Spot year" runs are a separate, deliberate use.

## Phase 2B objective
Apply the principles above to a **short list** of the most significant real-world items, to test that they work in practice and to produce a first, rough view of which items matter. For each item, record in plain words:
- what it is and which group it belongs to (conditions or behaviour);
- persistence (re-rolled each year, or one fact for three years);
- links to other items, including links missing in the model;
- where it touches PLEXOS, and which of those touchpoints the model currently follows through (and any attached model issues, tagged by kind);
- evidence available and its quality, with sources;
- a rough, plausible effect on regional price spreads and average price (qualitative or bounding ranges only);
- a candidate treatment for the next release, with reasons.

**Suggested starting list (for Blake to adjust):** data centre load; coal retirement timing; coal outage rate and outage luck; weather years (including the missing hydro link); transmission commissioning timing; historical bidding and its pipeline; battery behaviour and how PLEXOS represents it.

## Phase 2B progress (as at end of first desktop session, 17 December 2026)
**Item list (agreed):** the seven items on the starting list plus new project start dates (eight). Retirement timing was widened to cover coal and gas plant.

| # | Card | Status |
|---|---|---|
| 1 | Data centre load | Saved (draft for Blake's review) |
| 2 | Coal outage rate and outage luck | Saved |
| 3 | Thermal plant retirement timing (coal and gas) | Saved |
| 4 | Weather years (including the missing hydro link) | Saved |
| 5 | Transmission commissioning timing | Saved |
| 6 | New project start dates (generation and storage) | Saved |
| 7 | Historical bidding and its pipeline | Saved |
| 8 | Battery behaviour and how PLEXOS represents it | Saved |

**How the cards are made.** Each card is shown to Blake in chat first and saved only after his OK. All open questions go to Blake directly, in one round, as multiple choice with an "Other" box. Facts only Blake holds (dates, sizes, project lists) come in through "Other" or a pasted list. Price effects are qualitative only; no probabilities or numbers are assigned.

**Patterns seen so far (for the later methodology step, not decisions).**
- Timing items (plant closures, transmission projects, new project dates) share one candidate treatment: the date can be extended by any number of months, with a probability for each length. Blake's direction for all three is "mostly later than planned". New project dates use one range per technology plus separate ranges for the largest projects; the "big" projects are to be named later by Blake.
- Several items share one underlying cause (network and approvals delay): data centre load, transmission timing, new project dates and plant retirement. The cards record this as a link and do not design a fix.
- The model today repeats one weather year across all three forecast years. Weather is re-rolled each year in reality. Blake and Thomas have not yet agreed whether to change that.
- Card 6 suggests the timing of battery entry may be a large driver of regional spreads, and Card 4 suggests weather is the largest source of variation the model has today. Both are reasoning only and untested. Neither is a ranking of drivers, and no ranking has been made.
- Behaviour items (Cards 7 and 8) are mostly model issues. Rebidding, stability-market (FCAS) trade-offs, trader strategy and unit commitment cannot be represented in PLEXOS, so they are disclosed, not given a "what if". A real-world "what if" on bidding or battery behaviour waits for evidence.
- Cards 6, 7 and 8 interact: battery entry, other generators' bids and battery operation together set spreads, and the model treats them separately.

**Next steps (proposed, for Blake to agree).**
1. ~~Draft Cards 7 and 8.~~ Done and saved (17 December 2026).
2. ~~Review all eight cards together.~~ Done: `Working docs/Phase_2B_Review.md`.
3. ~~Blake's sign-off to close 2B~~ Done (17 December 2026). Next: agree the 2C scope (probability, evidence and dependency methodology). 2C must reconcile the weak-evidence rule with Governance v0.2 section 4.5, and consider the small Delphi-style panel Blake proposes for weighting data centre scenarios.

## Phase 2B sign-off and transition to 2C (17 December 2026)
**Sign-off.** Blake signed off Phase 2B on 17 December 2026 and asked for a handoff to a fresh session to begin 2C. Cards 1 to 8 and the combined review note are the 2B outputs. The cards remain working drafts of an item-by-item view, not agreed methodology. Card 1 still awaits Blake's final review once the data centre deck is finalised.

**Carried into 2C (not decided in 2B).**
- *Template changes proposed in the review, not applied:* a one-line "bottom line" at the top of each card; a "real-world part / model part" split on behaviour cards; one consolidated list of questions for Thomas.
- *Rough qualitative tiers of what matters for regional spreads* (review note, section 2): reasoning only, untested, not a ranking, not taken from the legacy run. Testing them needs purpose-built runs or a clean later run set; the evidence source for materiality is still open.
- *Probability and evidence:* how odds are set for timing extensions (closures, transmission, new project dates), including the "mostly later" direction; how the planned Delphi-style panel for data centre scenarios is run and recorded as evidence; reconcile the weak-evidence rule with Governance v0.2 section 4.5.
- *Dependencies:* how to handle the links the cards flag as missing in the model (weather with hydro, outages and data centre load; transmission with generation dates; bids with closures and new supply; the shared "network and approvals delay" cause).
- *Open for Thomas (not prerequisites):* whether to draw a weather year for each forecast year; the production bidding pipeline and executed adjustments; battery problems (his January investigation) and the cycle-cap check (Blake); MTPASA caps against retirement dates; constraint equations after a project commissions. The full list is on the cards' "open questions" lines and in the 2C start prompt.
- *Facts Blake still holds:* which new projects count as "big"; the source of the gas closure dates; what "Latrobe Valley modified parallel mode" changes; when the move to AEMO Transmission Augmentation Information happens.

**Active restrictions for 2C (first proposed by Claude; confirmed by Blake in his 2C start prompt on 17 December 2026; the current statement is under "Phase 2C scope" below).** The 2B boundaries below ended at sign-off and are not carried over automatically. Until Blake agrees otherwise: no scenario or sampling design, run automation, PLEXOS model changes or PLEXOS integration (these are later workstreams); no edits to the inventory, addendum, workbook, governance or PLEXOS model without Blake's approval; Atom/Bruton revenue modelling stays out of scope; the legacy v1.57 caution below still applies. *Settled 17 December 2026:* 2C does not assign real odds to specific items; it designs the method and shows one labelled illustration (see "Phase 2C scope", part 1).

**Note on CLAUDE.md.** Its "Starting point" paragraph said Phase 2B was next. With Blake's approval (17 December 2026) it was updated to say Phase 2B is signed off and Phase 2C is next, with its scope agreed at the start.

## Phase 2C scope (agreed 17 December 2026)
**In one line.** 2C decides how we set odds, record evidence and handle links for the items where evidence is weak. It tests that method on one labelled worked example and puts no real odds on any item. It designs no scenarios or sampling, runs nothing and changes no model.

**Reading done before proposing the scope.** CLAUDE.md, this file, the 2B review and eight cards, Governance v0.2, the Project Context, and the methodology workbook (sheets START HERE, QUESTIONS & LIMITS, PROBABILITY DESIGN). Not read at this point: the inventory, addendum, data centre deck, 2A working record, and the workbook's INPUT MATRIX and SOURCE MAP sheets.

**What Governance v0.2 says that matters for 2C** (confirmed from the document).
- Section 4.5: anything that "cannot credibly be given a probability" becomes a named sensitivity test, reported outside the weighted results and the budget. The agreed weak-evidence rule (principle 8) leans the other way, so the two must be reconciled.
- Section 4.3.2: expert-judgement probabilities must record the evidence used, the alternatives considered, the participants and the approver.
- Section 4.4: data centre load, bidding regime and project timing are treated as independent unless the assumptions forum approves a dependency. The cards found they are linked.
- Section 4.2 fixes coal retirements and network upgrades, while the cards propose ranges for them. The workbook already flags this (Q08, Q09, Q10, Q12).

**The six parts of 2C, and what was decided.**
1. **Odds for timing items** (closures, transmission, new project dates). Proposed shape: first "how likely is any delay?", then "if late, how many months, and how likely is each length?", with direction mostly later. Evidence base: the record of past delays, compiled from a named source (not from memory). *Decided:* 2C designs the method and shows it once on a single item (for example Yallourn W) with made-up round numbers marked "illustration, not an estimate", kept in a working file. No real odds in 2C; they come in a later step once the evidence record and panel exist.
2. **Evidence quality and the expert panel.** Short evidence record per item: source, date, what it shows and does not show, and a four-level grade (strong, moderate, weak, unknown). *Decided:* the panel procedure is written for the three data centre scenario weights only (participants, rounds, separate weights, spread, revisions, approver, meeting Governance 4.3.2). Other weak-evidence items use Blake's own judgement, recorded in the same evidence record. The panel waits for the deck to be finalised. Can be widened later if Blake asks.
3. **Weak-evidence rule against Governance 4.5.** *Decided:* redefine "credible". An item goes into the weighted results with a deliberately wide, clearly labelled range if PLEXOS can represent it, it is material, and we can state a direction and defensible outer limits. Items with no defensible limits (for example a policy shock or a change in market conduct) stay as named sensitivities under 4.5. ~~Claude drafts this as a proposed amendment for Blake to take to the assumptions forum.~~ *(Superseded 18 December 2026: no amendment wording will be drafted. The rule is applied as our working rule inside the framework, and headline results state where it differs from Governance 4.5. Instead, a separate document is planned, to share the thinking from this work with colleagues once the process is complete. See decision log.)* The governance document is not edited.
4. **Links and the shared "network and approvals delay" cause.** *Decided:* a link register (which items, why, how strong, whether the model has the link), the shared cause recorded as one named cause, and plain rules for when treating items as independent is acceptable (for example when their price effects pull in opposite directions). How linked items are drawn together is left to the later design phase.
5. **Template changes proposed in the 2B review.** *Default adopted (Blake did not object):* all three: a one-line bottom line per card; a "real-world part / model part" split on the behaviour cards only (Cards 7 and 8); one consolidated list of questions for Thomas. Nothing is applied to the cards until Blake approves the actual edit.
6. **Testing the rough materiality view.** *Default adopted (Blake did not object):* 2C runs nothing. It writes down the question each test would answer (for example, whether the same weather year with different outage luck differs more than a change in the outage rate). Purpose-built runs versus a later clean run set is decided in forecast design.

**Restrictions in force for 2C** (from Blake's 2C start prompt, 17 December 2026). No scenario or sampling design, run automation, PLEXOS model changes or integration. No edits to the inventory, addendum, workbook, governance, PLEXOS model or CLAUDE.md without Blake's approval. Atom/Bruton revenue modelling out of scope. The legacy v1.57 caution still applies.

**Still open or held by Blake** (carried from 2B, none blocks 2C): which new projects count as "big"; source of the gas closure dates; what "Latrobe Valley modified parallel mode" changes; when the move to AEMO Transmission Augmentation Information happens; the questions for Thomas listed in `Working docs/Phase_2C_Session_Start.md`.

**2C progress and later tasks** (as at 17 December 2026).

| Part of 2C | State |
|---|---|
| Evidence record (part 2) | Draft saved: `Working docs/Phase_2C_Evidence_Record.md`. Overall-grade rule still proposed |
| Timing odds (part 1) | Draft method saved: `Working docs/Phase_2C_Timing_Odds_Method.md`. No real odds |
| Weak-evidence rule against Governance 4.5 (part 3) | Direction agreed (redefine "credible"). From 18 December 2026 no amendment wording will be drafted: the rule stays as our working rule and headline results state where it differs from 4.5. A separate document to share the framework thinking with colleagues is planned for after this process is complete; its scope and timing are not yet agreed |
| Links and shared "network and approvals delay" cause (part 4) | Draft saved and reviewed by Blake on 17 and 18 December 2026: rows 1 to 11, independence rules A to F and the shared-delay write-up all confirmed. `Working docs/Phase_2C_Link_Register.md`. Still a draft, not agreed methodology. Rules not yet taken to the assumptions forum |
| Data centre expert panel procedure (part 2) | Not started. Waits for the data centre deck to be finalised |
| Template changes (part 5) | Applied to the cards on 18 December 2026 with Blake's approval: a one-line bottom line on all eight cards; a real-world part and model part split on Cards 7 and 8; one list of questions for Thomas at the end of the cards file. Updates to Cards 2 to 8 for the answers received on 18 December were applied the same day with Blake's approval |
| Materiality test questions (part 6) | Not started. Writes down the question each test would answer; runs nothing |
| **Compile past delay records** | **Later research task (Blake, 17 December 2026), separate from 2C.** Needs to know what records Akaysha holds (for example saved editions of AEMO Generation Information). Until done, delay odds are graded weak and ranges deliberately wide |
| **Item-list gap: four new cards** | Agreed 18 December 2026. The 2B item list was never checked against the Project Context, Governance v0.2, the workbook or the inventory, and demand and hydro had no card. Four cards to add (fuel prices added later the same day): *demand shape and consumer energy resources* (rooftop solar, behind-the-meter and non-scheduled batteries, peak and probability of exceedance); *demand level* (underlying growth, EVs, electrification, industry); *hydro* (starting dam levels and storage handling); *fuel prices* (the fuel price assumptions, why they don't currently move offers, and the evidence for a range). Not yet drafted. Each is shown to Blake before saving. Policy changes, network outages, medium-term time resolution and the lack of unit commitment go on a disclosure list, not cards. Where that list lives is not yet agreed. The 2B review's rough tiers (weather first for spreads) are to be revised after the cards |

## Phase 2B boundaries (applied while 2B was active; ended at sign-off)
- Do not assign probabilities, distributions or weights.
- Do not design scenarios, sampling algorithms, run automation or technical architecture.
- Do not populate the full inventory classification matrix; keep to the short list.
- Do not modify the authoritative inventory, addendum, methodology workbook, governance or PLEXOS model without Blake's approval.
- Keep Atom/Bruton revenue modelling out of scope (the price series is the PLEXOS-stage output).
- Technical investigations (bidding pipeline, battery behaviour, thermal operation, Tasmanian anomaly) can proceed separately; do not make them prerequisites.
- Follow the communication standard in CLAUDE.md: plain language, example first, all open questions in one round as multiple choice with an "Other" box.

## Limitation of the v1.57 dashboard as evidence (Blake, 17 December 2026)
`Context/PLEXOS_MT_Claude_extraction.html` shows results from a **legacy, scenario-based modelling run (v1.57) made before the framework we are now developing, and it may not be a final run.** We must not lean heavily on it, and must be careful how we refer to it.
- **Why it is limited:** the Low/Central/High cases bundle several inputs (coal outage rates, data centre load, bidding), so differences cannot be attributed to any one driver; each run uses one outage pattern and one weather year for all three years; sample sizes are small (about 8-13 runs per case, fewer reaching FY28-29); different cases use different weather years; it shows more than the standard ten weather years.
- **How to refer to it:** always as "the legacy scenario-based v1.57 run (pre-framework, possibly not final)". Do not quote its numbers in shared material as evidence of how important a driver is, or to rank drivers.
- **What it can be used for:** showing what kind of evidence exists; sanity checks on whether a driver's plausible effect is the right order of magnitude; and raising questions to check. Questions it raised, none verified: whether repeat runs of the same weather year differ materially through outage randomness alone; why FY29 prices step up as coal availability falls (retirement timing?); why some Low-case Tasmanian runs show extreme average prices (possible model or hydro issue).
- The detailed numerical reading made on 17 Dec is kept only in the working record file, labelled as unchecked.
- **Open:** what evidence should inform the 2B materiality view instead (e.g. historical market data, expert judgement, purpose-built test runs later, or a later run set that is clean enough).

## Open points
- **Weather-year combinations.** Should one unfolding future use a different weather year each year, drawn at random, instead of one year repeated three times? For discussion with Thomas; not decided.
- **"Hot" scenario** on the dashboard: not yet explained; low priority.
- **Which ingredient drives the old scenario differences** (outage rates, data centre load or bidding)? Blake believes load, which is unverified. Unbundling them is a reason for the stochastic design.
- **Reconcile the weak-evidence rule with Governance v0.2** (2C). *Direction agreed 17 December 2026 (redefine "credible"); proposed amendment wording still to be drafted.* *Superseded 18 December 2026: no amendment wording will be drafted. A separate sharing document is planned instead (see decision log).*
- **Evidence source for 2B materiality** (see above). *Still open; for forecast design. 2C only writes down what each test would answer.*

## Candidate subsequent work
2C probability, evidence and dependency methodology; 2D prioritisation and a manageable initial scope; then forecast design, PLEXOS integration, validation, analytics and eventual BESS revenue integration. Sequence subject to agreement.

## Decision log
| Date | Decision | Status |
|---|---|---|
| 2026-12-16 | Close Phase 1 inventory as complete for its intended purpose | Agreed |
| 2026-12-17 | Three-category source framework and separate treatment categories | Proposed; superseded by the agreed principles of 2026-12-17 below |
| 2026-12-17 | Move project-wide development into Claude; keep current phase restrictions separate from permanent instructions | Agreed migration direction |
| 2026-12-17 | Communication standard: plain language, concrete examples, self-contained questions and outputs for readers who have not worked on the framework. Recorded in CLAUDE.md | Agreed (Blake's instruction) |
| 2026-12-17 | Claude's independent assessment of the Phase 2A proposals recorded in the working record | Proposed; points 1-7 subsequently agreed (rows below) |
| 2026-12-17 | Blake confirms prior PLEXOS runs exist and can be supplied as context for the materiality screen | Recorded; superseded by next row |
| 2026-12-17 | Yardstick for importance at PLEXOS stage: regional price spreads first, average price must be reasonable. Revenue is calculated downstream (Atom/Bruton) against the extracted price series. Recorded in CLAUDE.md | Agreed (Blake's answer) |
| 2026-12-17 | Target is one unfolding future; "spot year" runs are a separate deliberate use | Agreed (Blake's answer) |
| 2026-12-17 | v1.57 summary dashboard received (Context folder). Claude's reading recorded in the working record as unchecked observations | Recorded |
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
| 2026-12-17 | Phase 2A principles signed off as a set (see "Phase 2A principles" above) | Agreed (Blake) |
| 2026-12-17 | Phase 2B (apply principles to a short list of significant real-world items) is the next phase and begins in the Claude desktop app session | Agreed (Blake's instruction, as understood by Claude; Blake to correct if not intended) |
| 2026-12-17 | v1.57 dashboard is legacy, pre-framework, possibly not final run: do not lean heavily on it; refer to it carefully (see limitation section) | Agreed (Blake) |
| 2026-12-17 | Move working sessions to the Claude desktop app; start-up prompt `Working docs/Desktop_App_Session_Start.md` prepared | Agreed (Blake's instruction) |
| 2026-12-17 | CURRENT_PHASE.md restructured; full pre-restructure text kept as `Working docs/Phase_2A_Working_Record_2026-12-17.md` | Recorded |
| 2026-12-17 | Phase 2B set-up: starting list kept and new project start dates added (eight items); data centre load is the pilot item; one-page item cards saved in `Working docs/Phase_2B_Item_Cards.md` (each shown to Blake before saving); first-pass materiality view is qualitative only (no numeric ranges). Answers the open point on evidence for the 2B materiality view for now | Agreed (Blake's answers, desktop app session) |
| 2026-12-17 | Data centre deck (`Context/Data_centre_scenarios_review_deck.pptx`, draft) received. Its project-by-project method with low/medium/high scenarios is *proposed for discussion and agreement*, inputs to be reworked if needed. The model today uses an earlier internal forecast (differences unknown). Blake plans a small Delphi-style panel to weight the three scenarios; this belongs to 2C | Recorded (Blake) |
| 2026-12-17 | Data centre load: AEMO publishes a demand breakdown by category, so its data centre component (a flat load) is pulled out directly. Data centre load is the same profile in every run and does not follow the weather year. The inventory calls the removal "approximate"; the two statements are not yet reconciled | Confirmed practice (Blake); reconciliation open |
| 2026-12-17 | The model forecast ends 30 June 2029 | Confirmed (Blake) |
| 2026-12-17 | Retirements in the model: Yallourn W 1 Jul 2028 (1,600 MW), Gladstone 31 Mar 2029 (1,680 MW), Eraring 30 Apr 2029 (2,880 MW), all AEMO published dates; SA gas: Osborne 31 Dec 2027 (180 MW), Port Lincoln GT 1 Jan 2028 (50 MW), Snuggery 1 Jan 2028 (84 MW), Torrens Island B 30 Jun 2028 (600 MW), Dry Creek GT 31 Dec 2029 (156 MW, outside the window). Source of gas dates not stated | Confirmed (Blake); not checked against the model |
| 2026-12-17 | Timing items (retirements, transmission projects, new project dates): direction is mostly later than planned. Candidate treatment is an extension by any number of months with a probability for each length; odds set in 2C. New project dates: one range per technology plus separate ranges for the largest projects (to be named later by Blake). Timing is separate from whether a project proceeds; the financial-close inclusion rule is unchanged | Agreed as candidate treatment (Blake's answers); no odds assigned |
| 2026-12-17 | Weather: rooftop solar follows the weather year; AEMO supplies hydro inflows by weather year, so the missing hydro link is a fixable data problem (tag: mistake or data problem). "Same weather year repeated three times" is tagged a settings choice. Candidate: draw a year for each forecast year, flagged for discussion with Thomas | Agreed (Blake's answers) |
| 2026-12-17 | Transmission projects in the model: HumeLink Dec 2027 (NSW), Western Victoria Reinforcement Program Geelong to Keilor cut-in to Deer Park May 2028 (VIC), Latrobe Valley modified parallel mode Jul 2028 (VIC), Central-West Orana REZ Network Infrastructure Project Dec 2028 (NSW), Western Victoria Reinforcement Program Geelong to Moorabool interplant replacement Jun 2029 (VIC). Dates currently from ESOO/ISP; Blake intends to move to AEMO Transmission Augmentation Information. VNI West and the Western Renewables Link are outside the horizon | Confirmed (Blake) |
| 2026-12-17 | About 30 new generation and storage projects come online inside the horizon; the cards do not list them | Confirmed (Blake) |
| 2026-12-17 | Phase 2B Cards 1 to 6 saved in `Working docs/Phase_2B_Item_Cards.md`. Cards 7 (historical bidding) and 8 (battery behaviour) remain. Next-session start prompt saved as `Working docs/Next_Session_Start.md` | Recorded |
| 2026-12-17 | Phase 2B Cards 7 and 8 saved. Card 7 (bidding): two-part treatment (faults in replaying history are model issues, fixed or compared with history and disclosed; real behaviour change is a named "what if" only if evidence is found); bidding style is one fact for the three years; direction of any drift unclear; live pipeline kept as unknown pending Thomas. Card 8 (battery behaviour): mostly a model issue; the $40/$50 VOM costs are a settings choice with alternatives to be tested; Blake's untested view that modelled batteries are probably more eager than real ones (modelled spreads too narrow) is recorded as a belief, not a finding. Combined review drafted in `Working docs/Phase_2B_Review.md` | Agreed as candidate treatment (Blake's answers); no odds assigned. Review awaits Blake's sign-off |
| 2026-12-17 | Phase 2B signed off and closed. Combined review saved as `Working docs/Phase_2B_Review.md`. Transition to 2C (probability, evidence and dependency methodology) begins in a fresh session via `Working docs/Phase_2C_Session_Start.md`; the 2C scope is to be agreed with Blake first. Items carried into 2C and proposed 2C restrictions are recorded under "Phase 2B sign-off and transition to 2C" | Agreed (Blake's instruction) |

| 2026-12-17 | 2C scope agreed (six parts, see "Phase 2C scope"). Odds: method plus one labelled illustrative example; no real odds in 2C | Agreed (Blake's answer) |
| 2026-12-17 | Weak-evidence rule reconciled with Governance 4.5 by redefining "credible": a wide, labelled range is acceptable if PLEXOS can represent the item, it is material, and a direction and defensible outer limits can be stated; otherwise a named 4.5 sensitivity. Claude to draft a proposed amendment; governance not edited | Agreed as direction (Blake's answer); wording to be drafted |
| 2026-12-17 | Dependencies in 2C: link register, shared "network and approvals delay" cause recorded as one named cause, plain rules for when independence is acceptable. Joint-drawing mechanics left to design phase | Agreed (Blake's answer) |
| 2026-12-17 | Expert panel procedure written for data centre scenario weights only; other weak-evidence items use Blake's judgement in the same evidence record | Agreed (Blake's answer) |
| 2026-12-17 | Defaults for 2C parts 5 (adopt all three template changes, behaviour split on Cards 7 and 8 only, applied only with Blake's approval) and 6 (2C runs nothing; writes down what each test would show) | Default adopted; Blake raised no objection |
| 2026-12-17 | 2C scope and decisions saved to this file at Blake's instruction | Recorded |
| 2026-12-17 | Evidence record template and a Yallourn W illustration saved as `Working docs/Phase_2C_Evidence_Record.md`. One record per item with a row per claim; four grades (strong, moderate, weak, unknown); a single person's view is graded weak at most; lives in Working docs, workbook untouched. The rule that an item's overall grade is its weakest relevant claim is proposed, not yet confirmed | Agreed (Blake's answers); overall-grade rule proposed |
| 2026-12-17 | Timing-odds method saved as `Working docs/Phase_2C_Timing_Odds_Method.md`: odds as length bands (about 3 months); shared slip per technology for new projects with the largest projects drawn separately; bands only to the end of the model window, re-cut each release; first evidence is a compiled record of past delays (announced against actual), not memory. No real odds assigned; the Yallourn W table is made-up and labelled illustration only | Agreed (Blake's answers); draft method |
| 2026-12-17 | Compiling past delay records is deferred to a later research task, separate from the current 2C work. Documentation tidied: 2C progress table added under "Phase 2C scope"; stale lines marked in this file, in `Phase_2C_Session_Start.md` and in the timing-odds file. Link register work moves to a fresh session via `Working docs/Phase_2C_Link_Register_Session_Start.md` | Agreed (Blake's instruction) |
| 2026-12-17 | Link register design: links sorted by kind (shared cause, knock-on, behaviour reacting to conditions, link inside one item), closeness in four plain words, add/offset/unclear price effect on every pair (qualitative, my interpretation), model has it yes/partly/no, evidence graded with the four grades. Model fixes kept in a separate pointer list | Agreed (Blake's answers) |
| 2026-12-17 | Closure extension is recorded as a response to prevailing market conditions (which other delays can influence), not as something the shared network and approvals delay hits directly | Agreed (Blake's answer; recording it as a response is Claude's reading) |
| 2026-12-17 | Independence stays the default (Governance 4.4 unchanged). Material linked pairs treated as independent need a written independence statement. Register, rules and shared-delay write-up saved as `Working docs/Phase_2C_Link_Register.md` | Agreed (Blake's answer); draft, not yet reviewed in full. Governance not edited |
| 2026-12-18 | Link register rows 1 to 11 reviewed and confirmed (line dependencies traced for major projects only; two earlier rows removed because the design already handles them) | Agreed (Blake) |
| 2026-12-18 | Independence rules A to F and the shared "network and approvals delay" write-up reviewed and confirmed, with changes recorded in `Working docs/Phase_2C_Link_Register.md` | Agreed (Blake) |
| 2026-12-18 | Closure extensions are recorded for disclosure, not modelled as a reaction within runs: the date is fixed before a run, the real decision depends on non-public factors, and government can also intervene. The extension is drawn up front as its own range | Agreed (Blake's answer) |
| 2026-12-18 | Data centre timing is captured as a whole scenario, not traced by site or line, because load isn't built site by site and most data centres connect to distribution. Policy, such as a bring-your-own-energy requirement, interacts with delayed supply and needs more thought | Agreed (Blake's answers); not designed |
| 2026-12-18 | Row 7 (outages near closure) can be tested against the history of past NEM coal closures | Recorded (Blake) |
| 2026-12-18 | Moving transmission dates to AEMO's Transmission Augmentation Information plus desktop research is a proposal to be agreed in the model design. The network-delay piece is a separate layer from the general 3 to 6 month slip (inventory G3) | Recorded (Blake) |
| 2026-12-18 | Part 3 re-scoped. No Governance 4.5 amendment wording will be drafted in 2C. The agreed rule (redefine "credible") stays as our working rule inside the framework, and headline results state where it differs from 4.5. The governance document is an initial direction and this work is the first response to it. A separate document is planned, once this process is complete, to share the thinking from this work with colleagues and consider the inputs framework more fully. Its scope, audience and timing are not yet agreed. Governance not edited. Supersedes the 2026-12-17 row that said Claude would draft an amendment | Agreed (Blake's answers) |
| 2026-12-18 | Read-only check of the eight cards against the Project Context, Governance v0.2, the workbook and the inventory found demand (level, and shape including consumer energy resources and probability of exceedance) and hydro starting levels and storage handling uncarded. The workbook already logs demand growth (Q02) and hydro (Q13) as open gaps. Three new cards agreed. Blake's view, evidence not yet seen: demand level and shape, particularly consumer energy resources, is probably the largest influence on regional spreads, and behind-the-meter and non-scheduled battery operation is "destroying spreads". Recorded as Blake's view, untested. It replaces the 2B review's weather-first reading as the working hypothesis until tested | Agreed (Blake's answers); evidence on behind-the-meter batteries to come from Blake |
| 2026-12-18 | Fuel price card agreed. Blake first said fuel price assumptions drive offers, then corrected this: offers are purely historical, because the forward running cost taken from PLEXOS inputs is backed out of the bids and nets out when PLEXOS adds it back. The closed inventory's fuel statement stands, and no correction note is needed. Blake reconfirmed the card after the correction. Whether fuel prices should influence offers is a design question for consideration, on the Thomas list | Agreed (Blake's answers) |
| 2026-12-18 | Facts from Blake: the Victorian low-wind gas adjustment is live; the unit-set-to-zero closure date overrides the availability cap; matching hydro inflows to weather years would work cleanly; clustered coal outages can't be reproduced without a very large number of outage draws, so they are a disclosed limitation (a market-disruption-type event); Millmerran ladders look fine in the data (not verified). The battery look-ahead (four hours into the next day, each day run in one step) is an area of investigation | Confirmed (Blake); not checked against the model |
| 2026-12-18 | Part 5 template changes applied to the cards after Blake's review: bottom lines on all eight cards, the real-world and model split on Cards 7 and 8, and one question list for Thomas. Answers from an unverified LLM analysis of the bidding repo are labelled as such in the list | Applied (Blake's approval) |
| 2026-12-18 | Technical versus economic minimum stable load for coal is recorded as an area of investigation. The inventory raises it, and Blake is investigating it per the addendum, but it was on no card or list | Recorded (Blake) |
| 2026-12-18 | Cards 2 to 8 updated for the answers received on 18 December: clustered coal outages recorded as a disclosed limitation; hot-day timeslices and an age and weather research item on Card 2; a Yallourn W extension may need a panel decision (Card 3); the retirement date overrides the availability cap; the Victorian low-wind adjustment is live; running cost is netted out so bids are purely historical; the battery look-ahead is an area of investigation; questions answered or moved to research on Cards 4, 5, 6, 7 and 8. Link register row 10 updated to match | Applied (Blake's approval) |

**Transition rule:** After Blake agrees a phase's principles and authorises transition, update this file to record decisions, open issues, next phase and active restrictions. Never silently rewrite earlier decision history.
