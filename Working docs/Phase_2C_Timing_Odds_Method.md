# Timing-odds method | Akaysha MidTerm Inputs & Uncertainty Framework

**Started:** 17 December 2026. **Owner for decisions:** Blake Kirby.
**Status:** working draft for Phase 2C, saved at Blake's instruction. Not agreed methodology. It designs how odds could be set for timing items. It assigns no real odds. The table in the worked illustration uses made-up numbers and is not an estimate.

## What this file is, and why
Several items in the forecast are really about *when* something happens: when a coal or gas plant closes, when a transmission project starts working, and when a new wind farm, solar farm or battery switches on. For all three, Blake's direction is "mostly later than planned". The cards (3, 5 and 6 in `Working docs/Phase_2B_Item_Cards.md`) propose that the date can be extended by any number of months, with odds for each length. This file sets out how those odds could be written down and where they would come from. It builds on the evidence record in `Working docs/Phase_2C_Evidence_Record.md`.

## Decisions behind this method (Blake, 17 December 2026)
- **Odds are written as a table of length bands** (about three-month bands), not a smooth curve. Reason: plain to read, can be challenged line by line, and works for a panel.
- **New projects: a shared slip per technology.** All projects in one technology slip together by one drawn amount (they share supply chains and connection processes, per Card 6). The largest projects get their own separate draw. Which projects count as "largest" is still to be named by Blake.
- **Bands run only to the end of the current model window,** with a final bucket for "still open, or not yet built, at the model's end". The table is re-cut each release. Governance v0.2 section 4.3.2 already fixes probabilities per release.
- **First evidence is a compiled record of past delays** (announced against actual dates), from records Akaysha already holds and named public sources. Each source goes in the evidence record. Specific past cases are not taken from memory. *Update, 17 December 2026: Blake deferred the compilation itself to a later research task (see the last section).*
- Already agreed earlier: direction is mostly later; early delivery or closure is left out unless evidence changes; timing is separate from whether a project proceeds (the financial-close inclusion rule is unchanged); odds are one fact for the whole three years.

## The method, step by step
1. **Set the clock.** Name the planned date and the months of room before the model ends (30 June 2029 in the current model). Only delays that change what the model sees need detail.
   - Example from Card 3: Yallourn W has about 12 months of room, so a delay of 12 months or more means it never closes inside the model. Eraring has about 2 months, so it effectively has three outcomes: closes on time, closes a little late, or stays open to the end. Osborne has about 18 months.
2. **Pick the shape.** *My interpretation, untested:*
   - *Closures* look like decisions (an owner or government extends the plant), so delays are lumpy and often long.
   - *Construction and transmission* look like slippage, so delays are smoother.
   The band layout can differ between the two.
3. **Step A: chance of any delay.** One number per item. For new projects it is one number per technology, plus one for each of the largest projects.
4. **Step B: if delayed, odds across length bands.** The last band is "still open, or not yet built, at the model's end".
5. **Record the evidence** for each line in an evidence record, with its grade, and flag any range that is wide by design because evidence is weak.

Odds in each table add to one hundred per cent. A single person's view is graded weak at most (evidence record decision).

## Where the odds come from, in order
- **(a) Past delay records.** Announced against actual dates for each category: closures, transmission projects, and each technology. Whether such data exists in usable form is *unknown*.
- **(b) Item-specific signals** that adjust the base rate: construction milestones, owner statements, AEMO status.
- **(c) Judgement,** where neither exists, graded weak at most.

## Worked illustration: Yallourn W (ILLUSTRATION ONLY)
**These are made-up round numbers, chosen only to show the shape of a table. They are not an estimate, are not evidence, and must not be quoted or used.**

| Outcome | Illustrative odds |
|---|---|
| Closes on 1 July 2028 (no delay) | 60% |
| Closes 1 to 3 months late | 10% |
| Closes 4 to 6 months late | 10% |
| Closes 7 to 11 months late | 5% |
| Still open at the model's end (12 months or more) | 15% |

## Not decided here
- **How rows of a table are drawn for each run** (sampling design), which is out of scope until Blake lifts that restriction.
- **The shared "network and approvals delay" cause** that links closures, transmission, new projects and data centre load. It belongs to the link register, which is part of the links work in 2C.
- **Which projects are "largest"** (Blake to name), and the source of the gas closure dates (Blake).
- **Real odds for any item.** These come in a later step, after the evidence record and the history compilation exist.

## Later research task: compile past delay records
Decided by Blake on 17 December 2026: this is a **separate research task for later**, not part of the current 2C work. It will need, from Blake or from research:
- Whether Akaysha holds saved editions of AEMO Generation Information, retirement lists or other records of announced dates, and where.
- Any other past-delay records Blake knows of.
Each source found goes into an evidence record. Until that task is done, delay odds would be graded weak and ranges deliberately wide, and no real odds are assigned.
