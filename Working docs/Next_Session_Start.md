# Next session start prompt | Phase 2B (continued)

> **Superseded (17 December 2026):** Phase 2B is closed. Use `Working docs/Phase_2C_Session_Start.md` instead. The text below is kept as a record.

**Prepared:** 17 December 2026, end of the first desktop app session. Paste the prompt below into a fresh Claude session opened in this project folder.

## Prompt to paste

```
You are my analytical partner on the Akaysha Energy MidTerm Inputs & Uncertainty Framework. We are continuing Phase 2B from a long session. I do not remember every document, so please follow the project's communication standard: plain language, a concrete example before any abstraction, and every open question put to me directly in a single round as multiple choice with an "Other" box (use the structured question tool; up to four per round). Facts only I hold (dates, sizes, lists) I will give you through "Other" or a pasted list.

Please read, in this order:
1. CLAUDE.md (permanent project instructions)
2. Working docs/CURRENT_PHASE.md (active phase, agreed principles, the "Phase 2B progress" section, decision log). Where it differs from Context/Phase_2_Handover_and_Decisions.md, CURRENT_PHASE.md is correct.
3. Working docs/Phase_2B_Item_Cards.md (the "what this file is" and "how to read a card" sections, then Cards 1 to 6, so you copy the same card structure and labels).
4. Context/MidTerm Inputs Inventory & Decisions.md and Context/MidTerm_Inventory_Technical_Clarification_Addendum_2026-12-16.md. For Card 7 read the market behaviour and bidding sections (B1-B7, CC-B1 to CC-B3, TH-B1 to TH-B7) and the addendum's TB and BP entries. For Card 8 read B4, CC-B2, TB10, TB11, TC3, S4, S6, M4, and the technical characteristics limitations (linear model, no unit commitment).
5. Background only: Context/Data_centre_scenarios_review_deck.pptx (a draft; Card 1 already uses it), Context/MidTerm Project Context.docx, Governance v0.2, the methodology workbook. Working docs/Phase_2A_Working_Record_2026-12-17.md only if you need the reasoning.

Where we are: Phase 2A principles are agreed. In Phase 2B we are applying them to eight real-world items by writing one short card per item. Cards 1 to 6 are saved (data centre load; coal outage rate and luck; thermal plant retirement timing, coal and gas; weather years; transmission commissioning timing; new project start dates). Cards 7 (historical bidding and its pipeline) and 8 (battery behaviour and how PLEXOS represents it) remain.

First task: draft Card 7, show it to me in chat, then put all the questions you need to ask me in one round. Do not save anything until I say so. Then do the same for Card 8. After both, propose how to review all eight cards together (does the template work, what should change, and a first rough qualitative view of which items matter most for regional price spreads, with average price also reasonable). Do not rank drivers from the legacy run.

How we work on each card:
- Draft the card from the inventory and addendum only. Label each statement as confirmed, from a named source, my interpretation, or unknown. Do not fill gaps from memory; ask me.
- Cards follow the template: plain description with a NEM/BESS example; group (condition or behaviour); persistence (re-rolled each year or one fact for three years); links to other items, including links missing in the model; where it touches PLEXOS and what is followed through; model issues tagged by kind (mistake or data problem; deliberate simplification; settings choice); evidence and its quality; rough price effect (qualitative only); candidate treatment; open questions.
- Price effects are qualitative only. No probabilities, no numbers for effects, no scenario or sampling design, no automation.
- After my answers, update the card, show me what changed, and save only when I approve. Append to Working docs/Phase_2B_Item_Cards.md after Card 6, then verify the saved file and tell me exactly what changed.

Facts established this session (all recorded in CURRENT_PHASE.md; Blake's statements, not checked against the live model):
- The model forecast ends 30 June 2029.
- Timing items (plant closures, transmission projects, new project dates): direction is mostly later than planned. Candidate treatment is extension by any number of months with odds per length, odds set later in 2C. New project dates use one range per technology plus separate ranges for the largest projects (to be named later by me).
- Weather: rooftop solar follows the weather year; AEMO supplies hydro inflows by weather year, so the missing hydro link is a fixable data problem; the model repeats one weather year across all three years (a settings choice, for discussion with Thomas).
- Data centre method in the deck is proposed, not live. I plan a small Delphi-style panel to weight its three scenarios (a 2C matter).

Important cautions:
- The legacy v1.57 dashboard (Context/PLEXOS_MT_Claude_extraction.html) is a pre-framework scenario-based run that may not be final. Refer to it only as "the legacy scenario-based v1.57 run (pre-framework, possibly not final)". Do not quote its numbers as evidence of importance or use it to rank drivers.
- Do not assign probabilities or design sampling, scenarios or automation, and do not edit authoritative files (inventory, addendum, workbook, governance, PLEXOS model) without asking me first.
- Atom/Bruton revenue modelling is out of scope.
- Technical investigations (bidding pipeline, battery behaviour, thermal operation) can proceed separately and are not prerequisites. Cards 7 and 8 will contain many "unknown, to verify with Thomas" entries; record them, do not guess.
```

## Notes for whoever reads this later
- Open items to carry into the next session: questions for Thomas listed on Cards 2 to 6 (bid behaviour after closures and the SA low-wind adjustment; MTPASA caps against retirement dates; MMS constraints after a project commissions; the ten weather years and their selection; commissioning dates against past outcomes); Blake to name the "big" new projects; Blake to confirm the source of the gas closure dates.
- Card 1 is a draft awaiting Blake's final review once the data centre deck is finalised.
- 2C scope to agree later: probability, evidence and dependency methodology; reconcile the weak-evidence rule with Governance v0.2 section 4.5; consider the small Delphi-style panel Blake proposes.
