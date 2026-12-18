# Evidence record: template and worked example | Akaysha MidTerm Inputs & Uncertainty Framework

**Started:** 17 December 2026. **Owner for decisions:** Blake Kirby.
**Status:** working draft for Phase 2C, saved at Blake's instruction. Not agreed methodology. The worked example is an illustration only, built from Card 3 in `Working docs/Phase_2B_Item_Cards.md`. It has no odds and no outer limits.

## What this file is, and why
Wherever the framework gives a real-world item a range, odds or a named "what if", an evidence record shows what that choice rests on. A colleague who has not worked on the framework should be able to read one record and see what we know, how well we know it, and what we are guessing. The record also supplies what two other pieces of 2C need: the direction and outer limits for the redefined weak-evidence test (Governance v0.2 section 4.5), and the evidence, alternatives, participants and approver that Governance v0.2 section 4.3.2 requires for expert-judgement probabilities.

## Decisions behind this template (Blake, 17 December 2026)
- Lives in this file in Working docs. The methodology workbook and other authoritative files are not touched.
- **One record per item, with one row per claim.** For example, "is Yallourn W delayed at all?" and "how long, if so?" are different claims with different evidence, so they get separate rows and grades.
- **A single person's view** (Blake's, Thomas's or Claude's) is its own evidence type and is graded **weak at most**, unless data or an expert panel backs it. It can still set direction and outer limits.
- **Proposed, not yet confirmed by Blake:** the item's overall grade is the weakest grade among the claims its range depends on, and that grade is shown beside any headline result that uses the item.

## The template

**Record: [item name]**

1. **Item and what is being estimated.** One plain sentence.
2. **Treatment it supports.** Pinned, range with odds, or named "what if" (as defined in the agreed principles).
3. **Bottom line.** One line: the best current view and how confident we are.
4. **Evidence rows**, one per claim. Each row gives:
   - **Claim:** what is being asserted.
   - **Source:** name, date and where to find it.
   - **What it shows, and what it does not show.**
   - **Evidence type:** measured data; published plan or forecast; record of past outcomes; expert panel; a single person's view; or model inspection.
   - **Checked?** One of: checked against the source; reported by a named person but not checked; interpretation.
   - **Grade:**
     - *Strong:* direct, recent data that can be re-checked, from a named source.
     - *Moderate:* relevant but indirect (a plan rather than an outcome), older, from one source only, or with a known conflict.
     - *Weak:* thin evidence: a judgement, an analogy, or a recorded concern without data. A single person's view is weak at most.
     - *Unknown:* nothing recorded, or not yet looked for.
5. **Direction and outer limits.** Which way the item can move, the lowest and highest plausible values, and why those limits. A flag marks any range that is deliberately wide because evidence is weak.
6. **Gaps.** What evidence is missing, what new evidence would change the view, and who holds it.
7. **Judgement record** (only where judgement is used): participants, date, alternatives considered, approver.
8. **Status.** Draft or approved, date, owner, and what replaced it if superseded.
9. **Overall grade.** The weakest grade among the claims the range depends on (proposed rule above).

Labels used in records: **confirmed**, **from a named source**, **my interpretation**, **proposed**, **unknown**. Do not fill a gap from memory: record it under "Gaps".

## Worked example: Yallourn W closing date (illustration only)
Everything below comes from Card 3. The inventory entry has not been re-read, and nothing has been checked against the live model.

**1. Item.** The date the Yallourn W coal power station (Victoria, 1,600 MW) closes, which is 1 July 2028 in the model, and whether it closes later than that.
**2. Treatment it supports.** Candidate only: a range with odds on an extension, by any number of months (Card 3). No odds are assigned here.
**3. Bottom line.** The published date is moderately reliable, but we have almost nothing on whether it will slip or by how much. The delay range would have to be deliberately wide.

**4. Evidence rows**

| Claim | Source | Shows / does not show | Type | Checked? | Grade |
|---|---|---|---|---|---|
| Closing date is 1 July 2028 | AEMO published date, as given by Blake on 17 Dec 2026 | Shows the planned date. Does not show whether the owner or government will change it | Published plan | Reported by Blake, not checked against the model | Moderate (it is a plan, and closures have been delayed before) |
| Chance of any delay | Card 3, which says the closed inventory notes that major coal closures have been delayed before | Shows that delays have happened. Gives no count of past cases, so no rate | Record of past outcomes (anecdotal) | Not re-read in this session | Weak |
| Length of delay, if any | None recorded | n/a | n/a | n/a | Unknown |
| Chance of closing earlier | Blake's view (17 Dec 2026): a small tail, mostly later | Shows direction only. Untested | A single person's view | Reported by Blake | Weak |

**5. Direction and outer limits.** Direction: mostly later than planned (Blake). Outer limits: **not yet set.** They would come from Blake or the expert panel, not from me. Deliberately wide: expected, given the grades.
**6. Gaps.** A list of past NEM closures with announced against actual dates; recent owner and government statements; how often AEMO updates retirement dates. Source and availability of each: unknown.
**7. Judgement record.** None yet.
**8. Status.** Draft illustration, 17 December 2026. Owner for decisions: Blake.
**9. Overall grade.** Unknown, because the delay-length claim has no evidence.

## Not decided here
- The expert panel procedure for data centre scenario weights, which is written separately.
- How the odds for timing items are set, which also builds on this record.
- Which items get a full record first. Candidates are the eight items on the 2B cards.
