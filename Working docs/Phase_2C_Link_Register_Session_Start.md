# Start prompt | Phase 2C, part 4: link register and the shared "network and approvals delay" cause

**Prepared:** 17 December 2026, at Blake's request. Paste the prompt below into a fresh Claude session opened in this project folder. It follows `Working docs/Phase_2C_Session_Start.md`, whose first task (agreeing the 2C scope) is done.

## Prompt to paste

```
You are my analytical partner on the Akaysha Energy MidTerm Inputs & Uncertainty Framework. We are in Phase 2C (probability, evidence and dependency methodology). The 2C scope was agreed with me on 17 December 2026. This session works on part 4 of that scope: how we record and handle links between uncertain items, including the shared "network and approvals delay" cause. I do not remember every document, so please follow the project's communication standard: plain language, a concrete NEM/BESS example before any abstraction, and every open question put to me directly in a single round as multiple choice with an "Other" box (use the structured question tool; up to four per round, recommended option first). Facts only I hold (dates, sizes, lists) I will give you through "Other" or a pasted list.

Please read, in this order:
1. CLAUDE.md (permanent project instructions). Do not edit it without asking me.
2. Working docs/CURRENT_PHASE.md: the agreed Phase 2A principles (especially 5 persistence, 6 links, 8 weak-evidence rule, 9 yardstick, 10 one unfolding future), the section "Phase 2C scope" with its progress table and restrictions, the v1.57 limitation section and the decision log. Where it differs from Context/Phase_2_Handover_and_Decisions.md, CURRENT_PHASE.md is correct.
3. Working docs/Phase_2B_Item_Cards.md. The "Links to other items" part of each of the eight cards is your raw material. Then Working docs/Phase_2B_Review.md (note its caveat that Cards 6, 7 and 8 interact).
4. Working docs/Phase_2C_Evidence_Record.md and Working docs/Phase_2C_Timing_Odds_Method.md (drafts; for context on grades, evidence records and the shared slip per technology).
5. Context/Medium term PLEXOS forecast - Governance v0.2.docx, especially section 4.4 (unknown future outcomes are sampled independently unless the assumptions forum approves a dependency) and the dependency column of 4.3.1. Also Context/PLEXOS_Input_Uncertainty_Methodology_Working_Template.xlsx, sheets QUESTIONS & LIMITS (Q10, Q17, Q24) and PROBABILITY DESIGN. The workbook is a provisional working structure, not approved methodology.
6. The closed inventory (Context/MidTerm Inputs Inventory & Decisions.md) and the addendum (Context/MidTerm_Inventory_Technical_Clarification_Addendum_2026-12-16.md) only when a card points you to an entry. They are authoritative for established facts.
7. Background only: Context/Data_centre_scenarios_review_deck.pptx (a draft; it is the main evidence that data centre delay and network delay are linked); Working docs/Phase_2A_Working_Record_2026-12-17.md (reasoning only).

What 2C part 4 is for: the cards flag links that exist in reality but not in the model. Examples: if HumeLink is late, NSW data centres and NSW batteries may connect late too, and a coal closure may be extended; hot weather raises both demand and coal outages; a late closure and a late replacement project may move together. Governance v0.2 treats several of these as independent. We want a short, honest record of the links, and plain rules for when treating two items as independent is acceptable and what we must say when we do.

Decided so far (do not reopen without a concrete reason):
- 2C part 4 scope: a link register (which items, why they are linked, how strong, whether the model has the link), the shared network-and-approvals delay recorded as one named cause, and plain rules for when treating items as independent is acceptable (for example when their price effects pull in opposite directions). How linked items are drawn together is left to the later design phase.
- Within a technology, new-project delays share one drawn slip; the largest projects are drawn separately (timing-odds draft).
- The weak-evidence rule leans towards inclusion; Governance 4.5 is to be reconciled by redefining "credible" (separate task, wording not yet drafted).
- Evidence records: one per item with a row per claim; four grades (strong, moderate, weak, unknown); a single person's view is graded weak at most.
- A missing hydro link is a fixable data problem (tag: mistake or data problem), not a probability question. Keep model issues apart from real-world links.

First task: do NOT start building the register. First propose in plain words how it should look and how you would sort links (for example: shared cause, physical link, behaviour reacting to conditions; whether two items' price effects add or offset; how strong; whether the model has the link; how well the link is evidenced), then put the questions I need to answer in one round. After I answer, draft a first-pass register from the eight cards' links, consolidated and de-duplicated, and show it to me in chat. Then draft the plain rules for independence and the write-up of the shared network-and-approvals delay (which items it touches, an example, what the evidence is, how far the model represents it). Show everything in chat first and save only when I say so.

Out of scope for this session: how linked items are drawn together or any sampling or scenario design; assigning real odds; the data centre expert panel procedure (waits for the deck to be finalised); compiling past delay records (a later research task); running anything or changing the PLEXOS model; Atom/Bruton revenue modelling.

Important cautions:
- The legacy v1.57 dashboard (Context/PLEXOS_MT_Claude_extraction.html) is a pre-framework scenario-based run that may not be final. Refer to it only as "the legacy scenario-based v1.57 run (pre-framework, possibly not final)". Do not quote its numbers as evidence of importance or use it to rank drivers.
- PLEXOS does not calculate revenue; judge importance by effect on the price series (regional spreads first, average price reasonable).
- Do not edit authoritative files (inventory, addendum, workbook, governance, PLEXOS model, CLAUDE.md) without asking me first. Do not save anything until I say so.
- Label statements as confirmed, from a named source, your interpretation, proposed, or unknown. Do not fill gaps from memory; ask me.
```

## Notes for whoever reads this later
- Questions held by Blake or for Thomas, carried from the cards, are listed in `Working docs/Phase_2C_Session_Start.md` and in the 2C section of `Working docs/CURRENT_PHASE.md`. None blocks the link register.
- Later tasks recorded in `Working docs/CURRENT_PHASE.md`: compile past delay records (research task); data centre panel procedure (after the deck is final); applying the three template changes to the cards (Blake approves the edit); drafting the Governance 4.5 amendment wording.
