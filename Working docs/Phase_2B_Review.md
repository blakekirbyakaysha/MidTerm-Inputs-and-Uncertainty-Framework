# Phase 2B combined review | Akaysha MidTerm Inputs & Uncertainty Framework

**Date:** 17 December 2026. **Owner for decisions:** Blake Kirby.
**Status:** Phase 2B signed off by Blake on 17 December 2026; this note closes 2B. Its proposed template changes were not applied and are carried into 2C. It reviews the eight cards in `Working docs/Phase_2B_Item_Cards.md`. It does not change them. Nothing here assigns probabilities or designs scenarios, sampling or automation.

## Purpose
Phase 2B applied the agreed working principles to eight real-world items, one short card each. This note asks two things: does the card template work, and which items look most important for the price series? The price series is what PLEXOS produces, and Akaysha's batteries are dispatched against it separately. Importance is judged by effect on regional price spreads first (the gap between cheap and expensive periods in a region), with average price also needing to be reasonable.

## 1. Does the template work?

**What fit.** The group, persistence, links, PLEXOS touchpoints and model-issue tags worked on all eight cards. The links were the most useful part, because they show how items share causes and where the model treats linked things as independent.

**What strained.**
- Cards 7 (bidding) and 8 (battery behaviour) are mostly model issues, with little real-world item left to treat.
- Many model-issue tags read "unknown, to verify".
- Behaviour cards have no direction evidence like the timing cards ("mostly later than planned").
- Card 1 is long for colleagues who have not followed the project.

**Proposed changes** (not applied; to be applied to the cards only after Blake's approval).
1. Add a one-line "bottom line" at the top of each card.
2. On behaviour cards, split "real-world part" from "model part".
3. Compile every question for Thomas into one list.

**Principles.** The test "would this uncertainty still exist if our model were perfect?" worked. The weak-evidence rule's first step ("can PLEXOS represent the consequences?") worked well on Cards 7 and 8: it sent rebidding, stability-market (FCAS) trade-offs, trader strategy and unit commitment to model issues. The exact wording of the rule, and its reconciliation with Governance v0.2 section 4.5, remain a 2C task.

## 2. First rough, qualitative view of what matters
This is reasoning only and has not been tested. It is **not** taken from the legacy scenario-based v1.57 run (pre-framework, possibly not final). These are loose tiers, not a ranking.

- **Probably moves regional spreads most:** battery start dates and battery behaviour (Cards 6 and 8), bidding (Card 7), and weather (Card 4). Batteries and bids set the midday-to-evening gap directly. Weather is probably the largest source of year-to-year variation the model has. Cards 7 and 8 are mostly checks and disclosure, not odds.
- **Probably moves average price and the regional pattern:** data centre load (Card 1, mainly NSW and VIC), plant retirement timing (Card 3, mainly Yallourn W and the SA gas plants inside the window), and coal outage luck (Card 2).
- **Likely smaller inside three years:** the Gladstone and Eraring closures (they fall in the last months), the June 2029 transmission project, development-stage data centres, and Dry Creek GT (it closes after the model ends). Transmission timing overall is unclear: the unhandled constraint equations may matter more than the dates.
- **Caveat:** Cards 6, 7 and 8 interact. Battery entry, other generators' bids and battery operation together set spreads, and the model treats them separately.
- **How to test the view:** purpose-built test runs, or a later run set that is clean enough, in 2C/2D.

## 3. Next
Blake's sign-off to close 2B, then agreement of the 2C scope (probability, evidence and dependency methodology).
