# Handoff | Phase 2C part 4 (link register)
**Date:** 17 December 2026. **Not a git repository** (no branch or commit). **Owner for decisions:** Blake Kirby.

## Goal
Phase 2C part 4: a short, honest record of links between uncertain items, plain rules for when treating linked items as independent is acceptable, and a write-up of the shared "network and approvals delay" cause. How linked items are drawn together is left to the design phase. No odds, sampling, model changes or Atom/Bruton work.

## Done (all saved, all drafts)
- `Working docs/Phase_2C_Link_Register.md`: 11-row link register; lists of model fixes, links judged independent and off-card links; independence rules A to F; shared-delay write-up with evidence table. A "Review so far" line records what Blake has confirmed.
- `Working docs/CURRENT_PHASE.md`: part 4 progress row (now "11-row") and three decision-log rows added, with Blake's approval. Re-read and confirmed.
- **Row-by-row review with Blake, finished.** Rows 1 to 11 all confirmed as drafted. Changes made in review: line dependencies traced for major projects only; old rows 12 and 13 removed (already handled by design) and replaced by a short note.
- **Confirmed earlier, in the draft's review line:** row 6 (closure extension is a response to market conditions), rule B (right level of caution), row 9 (weak is right).

## Uncommitted / in progress
Nothing in progress. Not a git repo; all edits are saved to disk.
- Unreviewed in detail: rules A, C, D, E, F and the shared-delay write-up (section 3 of the draft). The draft's "Review so far" line still says only three points are confirmed. It should be updated once rows 1 to 11 are noted as reviewed.
- `Working docs/Phase_2C_Link_Register_Session_Start.md` still describes this work as the next task (stale; not edited).

## Decisions and rejected options
- Closure extension = a response to prevailing market conditions (Blake's words), not something the shared delay hits directly.
- Closeness in four plain words (closely, partly, barely, unknown). Rejected: numbers (invented precision).
- Every pair gets add / offset / unclear. Independence stays the Governance 4.4 default, plus a written independence statement for material linked pairs. Rejected for now: flipping the default.
- Line dependencies traced for major projects only; tracing all ~30 projects is too much (Blake). Other projects use the shared slip per technology. The list of "major" projects is still for Blake to name.
- Links inside one item that the design already handles (data centre settings; same-technology slips) are not register rows.
- Governance 4.4 and the governance document are not edited. The rules are for Blake to take to the assumptions forum, in some form still to be decided.

## Not started
1. Review rule A (five situations where independence is acceptable), then C, D, E, F, then the shared-delay write-up.
2. Update the draft's "Review so far" line (rows 1 to 11 confirmed), and the decision log if Blake wants.
3. Mark the stale session-start file as done (only if Blake asks).
4. Later 2C work: Governance 4.5 wording (part 3), template changes (part 5, needs Blake's approval of the edit), materiality test questions (part 6). Data centre panel waits for the deck. Past delay records are a later research task.

## Next step
Review **rule A** with Blake, one of its five situations at a time, with a concrete NEM/BESS example for each. Reply format that works: "fine as it is" or a change in his own words.

## Gotchas
- **Pace:** Blake wants one small step at a time, at human speed, one question per message. Do not batch rows or questions.
- **Tone:** plain language, example first, self-contained questions. Blake said a row was not worth highlighting when it wasn't a real gap; don't flag things that the design already handles.
- **Do not edit** CLAUDE.md, inventory, addendum, workbook, governance or the PLEXOS model without asking. Show any edit to CURRENT_PHASE.md first and apply it only on approval.
- **Never** quote numbers from the legacy v1.57 run; refer to it only as "the legacy scenario-based v1.57 run (pre-framework, possibly not final)".
- Writing with the Write tool into a path with `&` works; the folder name is `MidTerm Inputs & Uncertainty Framework`.
- Facts only Blake holds, none blocking: which new projects count as "major"; source of the gas closure dates; what "Latrobe Valley modified parallel mode" changes.
