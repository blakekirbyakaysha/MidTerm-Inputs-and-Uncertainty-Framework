# Handoff | Phase 2C, after part 4 (link register)
**Date:** 18 December 2026. **Branch:** main. **Latest commit:** 1da51cd (pushed to the private GitHub repo `blakekirbyakaysha/MidTerm-Inputs-and-Uncertainty-Framework`). **Owner for decisions:** Blake Kirby.

## Goal
Phase 2C: decide how we set odds, record evidence and handle links for items with weak evidence, as the first piece of work responding to Governance v0.2. Part 4 (link register, independence rules, shared "network and approvals delay" write-up) is now fully reviewed by Blake. No odds, sampling, runs or model changes in 2C.

## Done
- **Part 4 review finished (18 Dec).** Rows 1 to 11, independence rules A to F and the shared-delay write-up all confirmed in `Working docs/Phase_2C_Link_Register.md` (still a draft, not agreed methodology).
- `Working docs/CURRENT_PHASE.md`: part 4 progress row updated and six decision-log rows added (all dated 2026-12-18), shown to Blake and applied on his approval, then checked in the saved file.
- Git set up and pushed: one commit, 20 files. Blake confirmed the repo is private.

## Uncommitted / in progress
- This `HANDOFF.md` (rewritten, not committed). Everything else is committed and pushed.
- Nothing mid-run. Stale, untouched: `Working docs/Phase_2C_Link_Register_Session_Start.md` (still describes part 4 as the next task; edit only if Blake asks).

## Decisions and rejected options (18 Dec, all Blake's)
- Closure extensions are recorded for disclosure, not modelled as a reaction inside runs (date is fixed before a run; real decisions rest on non-public factors; government can also intervene). Drawn up front as a range.
- Data centre timing is a whole-scenario item, not traced by site or line (load is not built site by site; most connect to distribution). Policy (e.g. bring-your-own-energy) interacts with delayed supply; needs more thought, not designed. Rejected: matching data centres to transmission projects one by one.
- "Transmission projects run late" is an industry-accepted view, graded weak until the past-delay record is compiled. How late is a judgement per project (size, complexity, cost, status).
- Moving transmission dates to AEMO Transmission Augmentation Information plus desktop research is a proposal for the model design, not decided. Network delay is a separate layer from the general 3 to 6 month slip (inventory G3).
- Row 7 (outages near closure) can be tested against past NEM coal closures.
- Rules A to F stayed as drafted. Rule C: Claude's suggested extra sentence on "unknown" pairs was not adopted.
- Earlier, still standing: independence stays the default (Governance 4.4 unedited); governance document is not edited.

## Open question for Blake (not yet decided, do not act on it)
Blake is **not convinced we should draft Governance 4.5 amendment wording yet, or ever** (part 3). His view: the governance document is an initial direction and this work is the first response to it. Once this process is complete, a **separate document** may be drafted that considers the inputs framework more fully. This challenges the 17 Dec decision that Claude drafts a proposed amendment (direction "redefine credible" was agreed; wording never drafted). `CURRENT_PHASE.md` still says the amendment is to be drafted. Do not change it until Blake confirms.

## Not started
1. Part 3 (weak-evidence rule vs Governance 4.5): scope to be re-confirmed (see above).
2. Part 5: template changes on the cards (bottom line, real-world/model split on Cards 7 and 8, one question list for Thomas). Show the exact edit to Blake first.
3. Part 6: write down the question each materiality test would answer (runs nothing).
4. Data centre expert panel procedure (waits for the deck). Past-delay research (later task). Whether the independence rules go to the assumptions forum, and in what form.

## Next step
**Ask Blake to confirm the next steps before doing anything.** Put it as one plain-language question: which of part 3 (re-scoped to a possible separate inputs-framework document, or held), part 5 or part 6 comes next. Recommend nothing is started until he answers.

## Gotchas
- **Pace:** one small step and one question per message, at human speed; plain language, concrete NEM/BESS example first. Reply format that works: "fine as it is" or a change in his words.
- **Do not edit** CLAUDE.md, inventory, addendum, workbook, governance or the PLEXOS model. Show any CURRENT_PHASE.md edit first, apply on approval, then verify the saved file.
- **Never** quote numbers from the legacy v1.57 run; call it "the legacy scenario-based v1.57 run (pre-framework, possibly not final)".
- Git: identity is set for this repo only (Blake Kirby, work email). `gh` is not installed. In Windows PowerShell 5.1, `Set-Content -Encoding utf8` adds a BOM, so write commit messages with .NET and pass `git commit -F file`. LF/CRLF warnings are harmless.
- Writing into a path containing `&` works; the folder is `MidTerm Inputs & Uncertainty Framework`.
- Facts only Blake holds, none blocking: which new projects count as "major"; source of the gas closure dates; what "Latrobe Valley modified parallel mode" changes; when the move to Transmission Augmentation Information happens; the finalised data centre deck.
- `HANDOFF.md` is tracked in git; commit it only if Blake wants.
