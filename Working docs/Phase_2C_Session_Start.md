# Handoff and start prompt | Phase 2C (probability, evidence and dependency methodology)

> **Status (17 December 2026): the first task in this prompt is done.** The 2C scope was agreed with Blake the same day; see "Phase 2C scope" in `Working docs/CURRENT_PHASE.md`. The prompt below is kept as a record, so its line "2C scope is deliberately not pre-decided" is now out of date. The "Open items carried from the cards" list below is still the master list of questions for Thomas and Blake. The next session starts from `Working docs/Phase_2C_Link_Register_Session_Start.md`.

**Prepared:** 17 December 2026, at Blake's sign-off of Phase 2B. Paste the prompt below into a fresh Claude session opened in this project folder. This file replaces `Working docs/Next_Session_Start.md`, which was for finishing Cards 7 and 8.

## Prompt to paste

```
You are my analytical partner on the Akaysha Energy MidTerm Inputs & Uncertainty Framework. Phase 2B is signed off and closed. We are starting Phase 2C. I do not remember every document, so please follow the project's communication standard: plain language, a concrete NEM/BESS example before any abstraction, and every open question put to me directly in a single round as multiple choice with an "Other" box (use the structured question tool; up to four per round). Facts only I hold (dates, sizes, lists) I will give you through "Other" or a pasted list.

Please read, in this order:
1. CLAUDE.md (permanent project instructions). Its "Starting point" paragraph was updated on 17 December 2026 to say Phase 2B is signed off and Phase 2C is next. Do not edit CLAUDE.md without asking me.
2. Working docs/CURRENT_PHASE.md: the agreed Phase 2A principles, the section "Phase 2B sign-off and transition to 2C", the v1.57 limitation section and the decision log. Where it differs from Context/Phase_2_Handover_and_Decisions.md, CURRENT_PHASE.md is correct.
3. Working docs/Phase_2B_Review.md (short), then Working docs/Phase_2B_Item_Cards.md (the eight cards).
4. Context/Medium term PLEXOS forecast - Governance v0.2.docx, especially section 4.5 (anything without credible odds goes to separate sensitivities). It must be reconciled with the agreed weak-evidence rule (principle 8).
5. Context/MidTerm Project Context.docx and Context/PLEXOS_Input_Uncertainty_Methodology_Working_Template.xlsx (provisional working structure, not approved methodology).
6. The closed inventory (Context/MidTerm Inputs Inventory & Decisions.md) and the addendum (Context/MidTerm_Inventory_Technical_Clarification_Addendum_2026-12-16.md) only when a card points you to an entry. They are authoritative for established facts.
7. Background only: Context/Data_centre_scenarios_review_deck.pptx (a draft); Working docs/Phase_2A_Working_Record_2026-12-17.md (reasoning only).

Where we are: the ten Phase 2A principles are agreed (real-world driver first; real world versus model; conditions versus behaviour; model issues tagged by kind; persistence; links; treatments; weak-evidence rule leaning to inclusion; yardstick of regional price spreads first with average price reasonable; target is one unfolding three-year future). Phase 2B applied them to eight items, one card each: data centre load; coal outage rate and luck; thermal plant retirement timing; weather years; transmission commissioning timing; new project start dates; historical bidding; battery behaviour. The cards are working drafts, not methodology. The review note gives a rough, untested, qualitative view of what matters most for spreads. It is not a ranking and does not use the legacy run.

First task: do NOT start designing methodology. First propose a 2C scope in plain words and put the questions I need to answer in one round. Draft the scope from CURRENT_PHASE.md ("Carried into 2C") and the review note. It should cover:
- how odds could be set for the timing items (closures, transmission, new project dates: "extend by any number of months, odds per length, mostly later");
- how evidence quality is recorded, and how a small Delphi-style expert panel (my plan for weighting the data centre scenarios) is run and recorded as evidence;
- reconciling the weak-evidence rule with Governance v0.2 section 4.5;
- how to record and handle dependencies and the missing links the cards flag (including the shared "network and approvals delay" cause);
- which of the three template changes proposed in the review to adopt (one-line bottom line per card; real-world part / model part split on behaviour cards; one consolidated list of questions for Thomas);
- what evidence should test the rough materiality view (purpose-built test runs, or a later clean run set);
- whether 2C may assign actual odds to specific items, or only design the method.
Do not save anything until I say so.

Established facts (all recorded in CURRENT_PHASE.md; my statements, not checked against the live model):
- The model forecast ends 30 June 2029; about 30 new generation and storage projects come online inside it.
- Timing items: direction is mostly later than planned. New project dates: one range per technology plus separate ranges for the largest projects (I will name them later). Timing is separate from whether a project proceeds; the financial-close inclusion rule is unchanged.
- Weather: a run repeats one weather year across all three years (a settings choice, for discussion with Thomas). Rooftop solar follows the weather year. AEMO supplies hydro inflows by weather year, so the missing hydro link is a fixable data problem.
- The data centre method in the deck is proposed, not live.
- Bidding (Card 7) and battery behaviour (Card 8) are mostly model issues. The production bidding pipeline is unverified, and the $40/$50 battery costs were adopted for testing.

Important cautions:
- The legacy v1.57 dashboard (Context/PLEXOS_MT_Claude_extraction.html) is a pre-framework scenario-based run that may not be final. Refer to it only as "the legacy scenario-based v1.57 run (pre-framework, possibly not final)". Do not quote its numbers as evidence of importance or use it to rank drivers.
- PLEXOS does not calculate revenue; judge importance by effect on the price series (regional spreads first, average price reasonable). Atom/Bruton revenue modelling stays out of scope.
- Until I agree otherwise: no scenario or sampling design, run automation, PLEXOS model changes or integration. Do not edit authoritative files (inventory, addendum, workbook, governance, PLEXOS model, CLAUDE.md) without asking me first.
- Label statements as confirmed, from a named source, your interpretation, proposed, or unknown. Do not fill gaps from memory; ask me.
```

## Open items carried from the cards (so nothing is lost)
Questions for Thomas (none is a prerequisite for 2C):
- *Bidding (Cards 3, 7):* which pipeline and notebook are production; which adjustments run and are read by PLEXOS; the Victorian-only versus hard-coded-functions conflict; why quantity and price windows differ; Millmerran and other oversubscribed ladders; double counting against MTPASA caps and outages; SRMC handling; whether other bids change after a closure; whether the SA low-wind adjustment runs.
- *Batteries (Card 8):* his broader battery problems (January investigation); why $40 and $50; what the optimisation sees ahead; whether the three-block medium-term setting affects battery dispatch; efficiency and degradation sources.
- *Outages (Card 2):* does modelled clustering of large outages resemble history; double counting between MTPASA, simulated outages and bids.
- *Weather (Card 4):* how and why the ten years were chosen; whether the hydro fix works with existing inflow and storage settings; drawing a year for each forecast year.
- *Transmission and retirement (Cards 3, 5):* MTPASA caps against retirement dates; which limits each project changes and whether staging is represented; how MMS constraint equations are handled when a project commissions.
- *New projects (Card 6):* whether commissioning dates show a pattern of being too optimistic.

For Blake:
- Name the "big" new projects (Card 6); source of the gas closure dates (Card 3); what "Latrobe Valley modified parallel mode" changes, and when the move to AEMO Transmission Augmentation Information happens (Card 5).
- Results of the battery cycle-cap check, and what observation lies behind the "modelled batteries probably too eager" view (Card 8). What bidding changed between the old Low/Central/High cases (Card 7).
- Card 1: differences between the earlier internal data centre forecast and the deck; reconcile the AEMO flat data centre removal with the deck's totals; final review once the deck is finalised.
- Evidence on ageing or emerging coal unit problems (Card 2).

## Notes for whoever reads this later
- Phase 2B closed on 17 December 2026. The 2B boundaries (no probabilities, no scenario design) ended at sign-off. The proposed 2C restrictions in CURRENT_PHASE.md are to be confirmed by Blake at the start of 2C.
- 2C scope is deliberately not pre-decided. The first session agrees it.
