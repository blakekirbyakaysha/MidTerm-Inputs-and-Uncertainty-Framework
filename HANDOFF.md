# Handoff | Phase 2C, end of 18 December 2026 session (resume in the new year)
**Date:** 18 December 2026. **Branch:** main. **Latest commit:** d972890 (pushed to the private GitHub repo `blakekirbyakaysha/MidTerm-Inputs-and-Uncertainty-Framework`). **Owner for decisions:** Blake Kirby.

## Goal
Phase 2C: decide how we set odds, record evidence and handle links for items with weak evidence, as the first response to Governance v0.2. No odds, sampling, runs or model changes in 2C.

## Done
- Committed (d972890 and 1da51cd): link register, rules A to F, shared delay write-up; part 3 re-scoped (no Governance 4.5 amendment; a separate sharing document is planned, scope not agreed); part 5 applied to the cards (bottom lines, real-world/model split on Cards 7 and 8, one Thomas list); 18 Dec decisions logged.
- **Saved this session, NOT committed:** `Working docs/Phase_2B_Item_Cards.md` now has **Card 9 (demand level)** and **Card 11 (hydro starting levels and storage handling)**, between Card 8 and the Thomas list. Verified in the saved file (133 lines added, CRLF consistent). Both are drafts for review, not agreed method.
- Card numbering: Card 10 is reserved for demand shape and consumer energy resources (CER), because Card 9 already points to it.

## Uncommitted / in progress
- `Working docs/Phase_2B_Item_Cards.md` (Cards 9 and 11, above) and this `HANDOFF.md`. Neither is gitignored.
- The CER card (Card 10) exists only as the parked summary below. Never saved.

## Decisions and facts (18 Dec, all Blake's)
- **Still to write:** fuel prices card (suggest Card 12); CER card (Card 10, waits for Blake's analysis). Each shown in chat first, saved only on approval. On a disclosure list, not cards: policy and market-rule changes, network outages, medium-term time resolution (3 blocks), no unit commitment. Where that list lives is not agreed.
- **Fuel prices:** bids are purely historical. Forward running cost is backed out of the bids and PLEXOS adds it back. Do not repeat the earlier misreading. The inventory's fuel statement stands. "Should fuel prices influence offers?" is a Thomas-list discussion item.
- **Hydro (new, saved in Card 11):** Recycle forces end volume = start volume at each year boundary (confirmed). Potential fix: one 3-year MT plan instead of year by year (idea, not agreed). Hydro bidding IS applied, but how it interacts with MT targets and decomposition is unclear: area of investigation. Snowy 2.0 is outside the horizon today but very important; model it with the broader hydro scheme, not as standalone pumped hydro. Observed dam level sources not yet investigated: research list. I withdrew my "starting level effect fades" statement.
- **Demand (Card 9):** pin AEMO level as centre, check adjusted trace energy against recent actuals first, then a range with odds kept separate from weather. Open: which POE level the traces represent; whether Akaysha has its own growth view; AEMO past forecast accuracy (research task).
- **Blake's view, untested:** demand level and shape, especially CER and BTM/non-scheduled batteries, is probably the biggest influence on spreads. Evidence is "Akaysha's own analysis", location not given. The 2B review's weather-first tiers are to be revised after the cards.
- **Clustered coal outages:** disclosed limitation. **Yallourn W extension:** may need a panel decision, not decided.
- **Do not re-ask:** Millmerran ladders; retirement vs availability caps (unit-set-to-zero overrides); ten weather years; hydro-inflow fix works cleanly; constraint equations (not handled); efficiency/degradation sources; limits per transmission project. Victorian low-wind gas adjustment is live. Technical vs economic coal MSL is an area of investigation.
- Repo-analysis claims (LLM reading of the bidding repo) are unverified: label them.

## Parked Card 10 draft (demand shape and CER), key points
- Example: sunny SA spring day, midday grid demand near zero, batteries charge midday and discharge evening, spread narrows. Both condition and behaviour. Uptake and style one fact for three years; sunshine re-rolled.
- Model today (inventory D1 to D3, DC-3): AEMO Step Change traces with uncoordinated BTM storage and data centres backed out; rooftop solar traces by weather year; BTM batteries a fixed profile, removal "approximate", method not fully resolved.
- Model issues: fixed profile; approximate removal; are small non-scheduled batteries represented (unknown).
- Evidence: solar profiles strong; battery uptake weak (Project Context says AEMO differs from observed); real behaviour weak until Blake's analysis is seen.
- Tension: Card 8 says modelled grid batteries may be too eager (spreads too narrow); this card says real spreads may be narrower than modelled. Net unknown.
- Candidate: model issues first, then ask whether PLEXOS can represent price-responsive BTM batteries; if yes a wide range or named what-if, if no disclose. Open: scope of "non-scheduled"; where the analysis lives; how the fixed profile is built (Thomas); whether Governance demand POE belongs here or with weather (workbook Q01).

## Not started (in order)
1. Fuel prices card. Then Card 10 (CER) once Blake's analysis is seen.
2. Small edits needing Blake's approval: add Cards 9 and 11 rows to the `CURRENT_PHASE.md` decision log; update Card 7's hydro-bidding line (now confirmed applied); add the hydro bid/target question to the Thomas list; add hydro settings (end effect and decomposition per scheme) to the Blake checks.
3. Revise `Phase_2B_Review.md` tiers after the cards.
4. Part 6: write the question each materiality test would answer (runs nothing).
5. Later: data centre panel procedure (waits for the deck); Yallourn panel; research list (past delays, AEMO forecast accuracy, observed dam levels; no single list exists yet); assumptions forum for rules A to F; the sharing document; home for the disclosure list. `Phase_2C_Link_Register_Session_Start.md` is stale (leave unless asked).
6. Checks for Blake (not Claude): pipeline files and hashes; Victorian double-add; MAXAVAIL vs bid bands; netting by year; cycle caps; hydro end effect and decomposition per scheme. Facts Blake holds: "big" projects, gas closure date source, Latrobe Valley parallel mode, Transmission Augmentation Information move date, final data centre deck.

## Next step
Read this file, `CLAUDE.md`, and the new Cards 9 and 11 in `Working docs/Phase_2B_Item_Cards.md`. Ask Blake whether to commit the cards file and this handoff (ask before any push). Then draft the fuel prices card in chat. Sources: the inventory's fuel category and workbook fuel rows. Ask Blake ONE question at a time, in plain words.

## Gotchas
- **Pace:** one small step and one question per message, plain language, concrete NEM/BESS example first. Blake replies "fine as it is" or a change. Blake is often low on tokens: keep replies short.
- **Do not edit** CLAUDE.md, inventory, addendum, workbook, governance or the PLEXOS model. Show any edit to other files first, apply on approval, verify the saved file.
- Never quote numbers from the legacy v1.57 run; call it "the legacy scenario-based v1.57 run (pre-framework, possibly not final)".
- Git: identity set for this repo (Blake Kirby). `gh` not installed. Write commit messages to a file and use `git commit -F` (PowerShell 5.1 `Set-Content -Encoding utf8` adds a BOM). LF/CRLF warnings are harmless. Folder name contains `&`; quote paths. Ask before each push.
- Reading .docx/.xlsx: `python -I` with zipfile worked (workbook sheets via sharedStrings). Scratch copies in the scratchpad may be gone.
- The Edit tool saved the cards file with CRLF consistent; check line endings after edits.
