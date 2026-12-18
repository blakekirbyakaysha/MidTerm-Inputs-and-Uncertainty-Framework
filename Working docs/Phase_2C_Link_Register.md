# Link register, independence rules and the shared "network and approvals delay" | Akaysha MidTerm Inputs & Uncertainty Framework

**Started:** 17 December 2026. **Owner for decisions:** Blake Kirby.
**Status:** working draft for Phase 2C part 4, saved at Blake's instruction. Not agreed methodology. It assigns no odds, designs no sampling or scenarios, and changes no model. Nothing here has been checked against the live PLEXOS model.
**Review so far (Blake, 17 and 18 December 2026):** rows 1 to 11 reviewed and confirmed, with changes made in review (line dependencies traced for major projects only; two earlier rows removed because the design already handles them; a note on row 6 that closure extensions are recorded for disclosure, not modelled as a reaction; data centre timing treated as a whole scenario, not traced by site). Rules A to F and the shared "network and approvals delay" write-up reviewed and confirmed on 18 December, with changes recorded in the text. Still to decide: whether the rules go to the assumptions forum, and in what form.

## What this file is, and why
The eight item cards (`Working docs/Phase_2B_Item_Cards.md`) found that many uncertain items are linked in reality, while the model and Governance v0.2 section 4.4 treat them as independent. This file records those links in one place, gives plain rules for when treating linked items as independent is acceptable, and writes up the one cause that links the most items: network and approvals delay. How linked items would be drawn together is left to the later design phase.

**Example.** HumeLink slips six months. A NSW battery that needs the line exports late (less evening supply), and a NSW coal owner is asked to stay open another winter (more supply). Separately, approvals are slow across the sector, so data centre load arrives later than modelled (lower demand). Three effects, pulling different ways. If each is drawn independently, a run can have HumeLink late while data centre load arrives on schedule, even though slow approvals tend to hold up both.

## Decisions behind this draft (Blake, 17 December 2026)
- Closure extension is recorded as a **response to prevailing market conditions**, which other delays can influence. It is not recorded as something the shared delay hits directly. *(Blake's words: "in general a closure delay is due to prevailing market conditions which can be influenced by other delays". Recording it as a response is my reading.)*
- How closely items move together is described in **four plain words** (closely, partly, barely, unknown), separate from the evidence grade.
- **Every pair gets an add / offset / unclear note** on price effects, from the cards' qualitative readings, labelled as interpretation. No numbers.
- **Independence stays the default** (Governance 4.4 unchanged). A written independence statement is required for material linked pairs treated as independent.
- Already agreed earlier: model issues are kept apart from real-world links; one shared slip per technology for new projects; four evidence grades; a single person's view is weak at most.
- **Scope of line-dependency tracing:** only the major projects are traced to the transmission line they depend on (Blake, 17 December 2026: tracing all ~30 new projects would be too much to handle). The other projects are covered by their technology's shared slip, and the lack of a traced link to a late line is disclosed as a limit. Which projects count as major is still to be named by Blake.

Labels: **confirmed** (closed inventory, addendum or Blake), **deck** (the draft data centre deck, not checked), **my read** (interpretation), **unknown**. Grades are proposed.

## 1. Link register (11 rows)
How to read the columns. **Kind:** shared cause, knock-on, behaviour reacting to conditions, or a link inside one item. **Moves together:** closely, partly, barely or unknown. **Price effect:** whether the two items' effects on prices add or offset, or are unclear (my read, qualitative). **Model has it?** whether the link exists in the model today.

| # | What moves with what | Kind | Moves together | Price effect | Model has it? | Evidence |
|---|---|---|---|---|---|---|
| 1 | Data centre timing, transmission dates and new project dates, all pushed late by network and approvals delay (Cards 1, 5, 6) | Shared cause | Closely for new generation waiting on the same line or connection (row 5). For data centres, a whole-scenario link, not traced by site or line; otherwise unknown | Mixed. Late data centres lower demand, late supply raises prices. Spreads unclear | **No** | Weak |
| 2 | Weather, demand, wind, utility solar, rooftop solar (Card 4) | Shared cause | Closely | One package, so not applicable | **Yes** (matched by hand; one year repeated for all three) | Strong |
| 3 | Weather and thermal plant outages and heat ratings (Cards 4, 2) | Shared cause | Partly | **Add.** Hot, high-demand days also bring more trips, so evening spikes get worse | **No** for outages. Partly for ratings | Unknown |
| 4 | Weather and data centre cooling load (Cards 4, 1) | Shared cause | Barely (probably small) | Add | **No** | Unknown |
| 5 | Late transmission, so new plant on that line can't deliver (Cards 5, 6) | Knock-on | Closely for plant tied to a specific line; none for the rest | Add on average price (less supply gets through). Spreads unclear | **No.** Dates aren't checked against each other (confirmed) | Moderate that the dependency exists. Traced to a line for major projects only; other projects rely on the shared slip per technology |
| 6 | Market conditions, so a closure is extended (Card 3, influenced by Cards 1, 2, 5, 6) | Knock-on (a decision responding to conditions) | Partly | **Offset.** Staying open adds the supply whose shortage prompted it | **No.** Closure dates are fixed. Link recorded for disclosure only, not to be modelled as a reaction within runs (see note under row 6 below) | Weak |
| 7 | Plant near closure, so more outages or an early closure (Cards 3, 2) | Knock-on | Unknown | Unclear | **No** (no ageing adjustment, confirmed) | Weak |
| 8 | Market conditions (closures, new supply, data centre load, congestion), so other generators' bids change (Cards 3, 6, 1, 5 to 7) | Behaviour reacting | Unknown | Add when the market tightens. Unclear when it loosens | **No** (inspected scripts; production use unverified) | Unknown |
| 9 | Battery start dates, other generators' bids and battery operation, together setting spreads (Cards 6, 7, 8) | Behaviour reacting, plus shared price effect | Closely | Mostly **add** on spreads: more and earlier batteries, and more eager operation, both narrow spreads. Bids may push the other way | **Partly.** All batteries sit in one model and share the price (my read). Missing: trader reaction and stability-market (FCAS) trade-offs | Weak |
| 10 | Weather and bids (Cards 4, 7) | Behaviour reacting | Partly (Victoria only known) | Add. Low wind with higher bids gives sharper evening spikes | **Partly.** Victorian low-wind gas adjustment only, confirmed live (Blake, 18 December 2026). The SA version is defined but not called (repo analysis, unverified) | Weak |
| 11 | Coal units' outages cluster, for example shared fuel or cooling problems (Card 2) | Within one item | Partly | Add. Clustered trips spike prices more than independent ones | **No** (confirmed) | Unknown |

**Why each row exists, and sources**
- **1:** Cards 1, 5, 6 link all three (my read). Deck: Jemena works at NEXTDC M3 (Melbourne, confirmed by Blake) reported suspended, and an AEMO figure on connection-stage projects dropping out (quoted in the deck, not checked). Confirmed: generation and transmission dates are not reconciled (inventory GD-T1). **Note (Blake, 18 December 2026):** data centre load isn't built site by site, and most data centres connect to the distribution network, not the transmission lines traced here. Matching data centres to transmission projects one by one would be heavy manual work and isn't practical. The data centre side is captured as a whole scenario (the deck's low, medium and high worlds). How that scenario is drawn alongside the other delays is for the design phase. Data centre timing also depends on more than the grid, including policy. For example, if data centres are required to bring their own energy and that energy is delayed by transmission or approvals, data centre load would grow more slowly. That is a second link, from late supply to late data centre load. It needs more thought and is recorded here, not designed.
- **2:** Confirmed. Inventory WD2: demand, wind and solar years are picked separately by hand.
- **3:** Confirmed that outage rates ignore weather (inventory CC-A2). Governance v0.2 sections 4.3.1 and 4.4 already *expect* this link, so the draft governance and the model disagree here. Whether PLEXOS can represent a weather-dependent outage rate is an open check (Card 2).
- **4:** Card 1. The profile is fixed (confirmed); the size of the effect is my read.
- **5:** Plants often need a line finished (Card 6; confirmed under GD-T1). A model fix is also needed, see list B.
- **6:** Blake's view, 17 December 2026. The inventory notes major closures have been delayed before (G5). Card 3 notes a late closure and a late replacement may move together. **Note (Blake, 18 December 2026):** this link is recorded to explain why a closure range exists and to support disclosure. It is not meant to be modelled as a reaction inside runs. A closure date is fixed before a run starts, so reacting to a run's own prices would mean run, assess, change and rerun, which is not practical across many runs. The real decision also depends on non-public factors, such as the state of the plant and the owner's contract positions. An extension can also come from government intervention in response to reliability and affordability risks. The extension would instead be drawn up front as its own range, as in the timing-odds draft.
- **7:** Card 2 (confirmed: no ageing adjustment). The effect on closure is my read. **Note (Blake, 18 December 2026):** this can be tested against the history of past end-of-life coal closures in the NEM (did outage rates rise before closure?). If done, the evidence grade could move off weak.
- **8:** Card 3 (bids unchanged after a closure, inspected scripts) and Card 7 (no evidence on how bids change when the market tightens).
- **9:** The 2B review caveat that Cards 6, 7 and 8 interact. Card 8 records Blake's untested view that modelled batteries are probably more eager than real ones.
- **10:** Inventory CC-B1 (Blake's understanding, not an audit); Card 3 for the SA adjustment. **Update (Blake, 18 December 2026):** the Victorian adjustment is confirmed live.
- **11:** Confirmed limitation (Card 2).

**Links inside one item that the design already handles (not register rows)**
- *Data centre settings (timing, fill speed, load level) move together* (Card 1; deck). Each low, medium or high scenario is one coherent world, and the demand goes into the model as one input per scenario (Blake, 17 December 2026). Nothing is missing.
- *Projects of one technology slip together* (Card 6). The timing-odds draft already uses one shared slip per technology.

**B. Model fixes, kept out of the register (pointers only)**
- Hydro inflows are fixed across weather years (mistake or data problem; inventory WD3).
- Generation and transmission dates are not checked against each other. This is the checking half of row 5; Card 6 proposes the same tag.
- Data centre load removed from AEMO's trace versus the deck's totals (Card 1).
- Possible double counting of outages against historical bids and MTPASA caps (Cards 2 and 7, unverified).
- Network constraint equations not revised after a project commissions, and REZ/MMS overlap (Card 5).
- One weather year repeated three times (settings choice; Card 4).

**C. Checked and judged independent for now**
- New wind and solar start dates against the weather year (Card 6): a late wind farm and a windy year have no common cause.
- Gas fuel limits against gas bids (inventory CC-F1): the limits have not been seen to bind.

**D. Noticed beyond the eight cards**
- Bidding regime against fuel price: Governance v0.2 section 4.3.1 asks for a review. Fuel prices don't drive the model (inventory F1).
- Three-year coherence (workbook Q24): items that are one fact for three years hold across the years by definition. Re-rolled items (weather, outage luck) are a design-phase question.
- The old Low/Central/High cases moved outage rates, data centre load and bidding together by construction. That is a past set-up, not a finding about the real world.

## 2. Plain rules for treating linked items as independent (draft)
**Starting point.** Governance 4.4 stays as it is: unknown future outcomes are drawn independently unless the assumptions forum approves a dependency. These rules say when that is acceptable and what must be written down. They are for Blake to take to the forum; the governance document is not edited.

**An independence statement is required** for any pair with a register row where closeness is "closely" or "partly" and both items are drawn with ranges. It has four lines: the pair; the reason from rule A; which way the results are probably biased (range too wide, too narrow, or unknown); the link's evidence grade.

**A. Independence is acceptable if at least one of these holds, stated in the statement:**
1. **Effects offset.** They pull the same measure in opposite directions in the same region, so independence gives a range wider than the truth. Example: a late closure and a late replacement project. An offset on average price does not count for spreads; each measure is judged separately.
2. **The effect is small inside the model window.** Example: the Moorabool transmission project (about one month in service), Dry Creek GT (closes after the model ends), development-stage data centres before about FY30.
3. **There is no common cause.** The link is "barely" or none. Example: a late wind farm and a windy year.
4. **The pair is already tied together another way.** Example: one shared slip per technology, or one weather year driving demand, wind and solar.
5. **The link works only through something PLEXOS cannot represent.** Example: traders' rebidding. It is then a model issue, disclosed, not drawn.

**B. Independence is not acceptable without a forum decision** when the link is close or partial, both items are material, and the effects add or are unclear on spreads or average price. The forum then picks one of three routes: approve a dependency (how it is drawn is for the design phase), pin one of the two items, or approve an independence statement with the disclosure in rule D.

**C. "We don't know" is not "independent".** If the link is unknown, the row says so, and the pair is judged only on its effects and size. A weak link grade alone never justifies independence.

**D. Disclosure.** Every headline result lists the pairs treated as independent where the link is close or partial and the effects add or are unclear, with the likely bias. For example: "Treated as independent: late new supply and late data centre load. They tend to slip together, and their price effects are unclear, so the range shown may be too wide or too narrow."

**E. A missing link that is a fixable data problem** (the hydro case) is a fix, not an independence question.

**F. Re-check each release,** together with the evidence records.

**Worked example (illustration only).** Slow approvals hold up new NSW supply and NSW data centre load together (a sector-wide link, assumed partly linked, my read). Both are material. Their effects on NSW average price roughly offset (my read: lower demand against less supply), so rule A1 could hold on that measure. Their effects on spreads are unclear, so rule B applies and the pair goes to the forum.

**Caveats.** Rule A1 rests on standard reasoning about combined ranges (my read, not tested on our data). If the effects are unclear for most pairs, rule B will catch most of the register, which may be the honest result but makes rule B heavy.

## 3. The shared "network and approvals delay" cause (draft write-up)
**What it is, in plain words.** Grid works, connection studies and planning or network-access approvals take longer than planned. When that happens, several things that depend on the same grid slip together.

**What it touches directly.**
- Data centre timing (Card 1), as a whole-scenario effect, not traced by site. It also depends on more than the grid, including policy (see the note under row 1).
- Transmission commissioning dates (Card 5).
- New generation and storage start dates, mainly projects waiting on a specific line or connection (Card 6).

All three are "one fact for the whole three years" (agreed principle 5). If the slip happens, it holds through the horizon.

**What it touches indirectly.** It is one of several things that tighten the market. A tight market can lead to closure extensions (row 6) and to changed bidding (row 8). Those are responses to conditions, not part of the cause. Weather, coal outage luck and battery operating style are not touched by it.

**Example (illustration only).** HumeLink (December 2027, confirmed by Blake) enters service six months late. A NSW battery that needs the line exports late, so evening supply is lower than modelled. A NSW coal owner is asked to stay open another winter, so supply is higher. In the same slow-approvals world, data centres also connect later than planned (mostly to the distribution network, not this line), so demand is lower than modelled. The data centre part is captured as a whole scenario, not matched to HumeLink.

**Evidence** (proposed grades)

| Claim | Source and label | Grade |
|---|---|---|
| Network and approvals delay is one reason data centre load could arrive later than planned (sector-wide, not traced to lines or sites) | Deck: Jemena works at NEXTDC M3 (Melbourne, confirmed by Blake) reported suspended; an AEMO figure on connection-stage projects dropping out, quoted in the deck and not checked | Weak (draft deck, unchecked) |
| Generation start depends on its line | Inventory GD-T1 (confirmed). Which projects are tied to which line is to be traced for major projects only | Moderate |
| Transmission projects run late | Industry-accepted view (Blake, 18 December 2026), not yet documented. No record in the project documents (Card 5). Can be researched from past delay records (the later research task). How late any one project runs will be a judgement call (size, complexity, cost, status) | Weak until the record is compiled |
| Closures are extended in response to market conditions, by owners or by government intervention | Blake's view (18 December 2026): owners decide, but government can also intervene in response to reliability and affordability risks. The inventory notes past closure delays (G5) | Weak |
| How closely all of these slip together | Nothing recorded | Unknown |

Under the proposed (not yet confirmed) overall-grade rule in `Phase_2C_Evidence_Record.md`, the cause as a whole grades **unknown**, because the "how closely" claim has no evidence. The deck's low world bundles this cause with weaker tenant demand, slower fill rates and tighter approvals policy, so it cannot separate network delay from demand weakness.

**How far the model represents it: not at all as a linked cause.**
- Each date is set separately: transmission dates from the ESOO/ISP today, with a proposed move to AEMO's Transmission Augmentation Information plus desktop research, to be agreed as part of the model design (Blake, 18 December 2026); new project dates from AEMO Generation Information plus research; closure dates from AEMO. Nothing in the model connects them. The participants who submit information to AEMO have their own views on their dependencies and slippage risks, which may shape the dates they submit (my read, not checked).
- Generation and transmission dates are not reconciled (inventory GD-T1).
- A possible technology-dependent 3 to 6 month delay to start dates (inventory G3) is a proposal for later consideration, not adopted. Its stated reason is optimistic participant dates in general, not network delay specifically. Blake's view (18 December 2026): the network-delay piece is a separate layer to consider, on top of that general slip.
- Data centre load comes from an earlier internal forecast, not the deck's method.

**Net price effect: unknown.** The pieces point different ways: late data centres lower prices, late supply raises them, an extension lowers them. A test question to write down, not run: "If everything slips together, do results differ from independent slips by more than the gap between low and high on any one item?"

**Gaps.** Which major projects depend on which line (Blake; the list of major projects is still to be named). Past delay records (the later research task). The finalised data centre deck. How policy (for example, a requirement for data centres to bring their own energy) interacts with delayed supply and data centre growth: needs more thought, not designed here.

## Not decided here
- How linked items are drawn together (design phase). Any odds. The data centre expert panel. Governance 4.5 amendment wording (no longer planned; see the 18 December 2026 decision log).
- Whether the rules in section 2 go to the assumptions forum, and in what form (Blake).
