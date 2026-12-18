# Phase 2B item cards | Akaysha MidTerm Inputs & Uncertainty Framework

**Started:** 17 December 2026. **Owner for decisions:** Blake Kirby.
**Status:** working draft. Cards here are proposals for Blake's review, not agreed methodology.

## What this file is
Phase 2B tests a set of agreed working principles by applying them to the biggest real-world items that could change the electricity prices PLEXOS produces. Each item gets one short "card". The point is to see whether the principles work in practice and to form a first, rough view of which items matter most. Nothing here assigns probabilities, designs scenarios or changes any model.

## How to read a card
- **Bottom line.** One or two sentences at the top of each card: what the item probably does to prices, how good the evidence is, and what we would do about it. It repeats the card's own content and adds nothing new.
- **Group.** *Condition* means a physical or market fact (weather, demand, closures, new plant). *Behaviour* means how participants bid and operate.
- **Persistence.** *Re-rolled each year* means it can come out differently each of the three years (weather, outage luck). *One fact for three years* means it is a single answer that holds across the whole horizon (for example, when a data centre switches on).
- **Model issue.** A flaw or limit in how our model represents the world, as opposed to uncertainty about the world itself. Tagged as: *mistake or data problem* (check and correct), *deliberate simplification* (accept and disclose), or *settings choice* (can test alternatives).
- **Treatment.** *Pinned* (one best estimate, which does not mean we are sure of it), *range with odds*, or *named "what if"* (run and reported separately). A treatment is chosen per forecast release and can change.
- **Yardstick.** PLEXOS produces a price series, and Akaysha's batteries are dispatched against it separately. So importance is judged by effect on regional price spreads first (the gap between cheap and expensive periods in a region), with average price also needing to be reasonable.
- Labels used throughout: **confirmed** (stated in the closed inventory, addendum or by Blake), **from the draft deck** (reported in the data centre review deck, which is itself a draft and not checked against the model), **my interpretation**, **unknown**.

---

## Card 1: Data centre load

**Bottom line.** Probably material for average prices in NSW and Victoria from FY28 (the second year), with an unclear effect on spreads. Evidence is strong for the existing fleet and weak for projects not yet built. Candidate: a range with odds, run as three coherent scenarios, after first checking how AEMO's flat data centre load is removed from demand.

**Plain description.** The extra electricity that new and growing data centres will draw, region by region, over the next three years. Example: a Sydney campus that switches on 100 MW in one quarter and fills its halls gradually over several years.

**Group.** Real-world condition. Developers' decisions, approvals, grid connections and customer demand decide it, not our model.

**Persistence.** One fact for the whole three years (which projects proceed, when they energise, how fast they fill). It is not re-drawn each year like weather. *(My interpretation; the inventory does not say this directly.)* **Blake confirmed the load profile is the same in every run and does not change with the weather year.**

**Status of the method (Blake, 17 December 2026).** The method in the draft deck is *proposed for discussion and agreement*, and its inputs will be reworked if needed. It is not confirmed as what the current PLEXOS model runs on. What the model uses today is an earlier internal forecast, built bottom-up from individual project lists and added to the demand input (confirmed, inventory item D4). How that earlier forecast differs from the deck is *unknown*.

**What the deck proposes** (from the draft deck). Each project and stage is counted month by month as rated capacity × how hard it runs once mature × a weight for how likely it is to proceed × a start date and a ramp-up. The totals are anchored to AEMO's metered data centre load (NSW and VIC, to September 2026) and compared with the AEMO ESOO 2026 data centre series. The deck proposes three scenarios (low, medium, high). Blake's stated plan is to weight them through a small Delphi-style panel, in which a few people give their weights separately, see the spread, discuss it and revise. That is a question about odds, so it belongs to the later methodology step (2C). Nothing is agreed or assigned here.

**Links to other items.**
- *To AEMO's own demand forecast* (confirmed): AEMO's demand traces already contain some data centre load. Akaysha removes it and puts in its own, so the two must reconcile or demand is double counted.
- *To transmission and connection timing* (from the draft deck, my interpretation for the model): grid works and connection studies hold up start dates. For example, works at one Melbourne campus were reported suspended in 2026. The deck's "low" world is largely "networks and approvals run late". This is the same real-world cause that affects the transmission commissioning item. In the model the two are not reconciled (inventory finding on generation and transmission dates).
- *Within the item* (my interpretation): the deck's nine settings (timing slips, project weights, how hard halls run, ramp speed and so on) are not nine independent unknowns. In reality they tend to move together: a slow, network-constrained world is slow on all of them at once.
- *To weather*: confirmed none in the model (same profile every run). Real cooling load will vary somewhat with temperature, but this is not represented.
- *To the old Low/Central/High cases* (confirmed): those cases changed data centre load together with coal outage rates and bidding, so their results cannot separate out this item.

**Where it touches PLEXOS.**
- It enters as part of each region's adjusted demand trace (confirmed). So the load flows straight into prices.
- It is also taken *out* of AEMO's trace first. Blake explained that AEMO publishes a breakdown of its demand by category, so the data centre part can be pulled out directly. AEMO currently assumes that load is flat, so what is removed is a flat load (confirmed by Blake, 17 December 2026). The closed inventory calls this removal approximate and says a more formal method is under development. I have not yet reconciled those two statements. The deck says nothing about this step.
- *Not followed through (my interpretation):* extra load does not trigger any new generation, because only known projects are included. The network limits use historical stand-ins that may not react to new load in a region.

**Model issues attached.**
1. Removing AEMO's flat data centre component from the demand trace. Subtracting a published category is simple and traceable, but the inventory calls it approximate. Things worth checking (my interpretation): the removed load is flat while the added load ramps up; AEMO's regional split may not match the deck's regional totals; and AEMO's series may not cover the same facilities. Tag: *mistake or data problem* (check and correct), or *deliberate simplification* (accept and disclose) if it proves adequate. No odds.
2. The deck counts each uncertain project as a fraction of its capacity (a 15% weight counts 15% of every such project). Reality delivers some projects fully and some not at all, so the real load is lumpier than the smooth total PLEXOS would see: *deliberate simplification* (accept and disclose). The effect is small inside three years, because projects at the "development" stage barely contribute before about FY30.
3. The earlier internal forecast now in the model has not been compared with the deck's figures: *unknown*.

**Evidence and its quality** (all from the draft deck unless marked).

| Part of the load | Evidence | Quality |
|---|---|---|
| Existing fleet, NSW and VIC | AEMO metered load: 709 MW in Q3 2026 against 714 MW in the model; scenarios identical to September 2026 | Strong |
| Projects under construction | Published stage dates and company filings; some conflicts noted between planning documents and press | Moderate, with timing risk |
| Mature load level for new halls | Judgement with supporting literature; existing halls pinned by metering | Weak to moderate |
| Projects not yet built (development stage) | One weight tied to Oxford Economics' median; the other weights and all start dates are the team's own judgement | Weak |
| QLD, SA, TAS | Not metered; rests on project data | Weak |

**What the draft deck says drives the load** (about one lever at a time, in TWh of data centre demand, *not* in price terms). Inside our three-year horizon, a spread opens from FY28. The main levers are when construction-stage projects energise, how fast the existing halls keep filling, and how hard new halls run. The weights on development-stage projects dominate FY36 (about ±9 TWh) but hardly move FY30 (about ±0.3 TWh), so they matter little for a three-year forecast. For scale, from the deck's totals, FY29 data centre demand is about 8.6 / 11.9 / 15.1 TWh in the low, medium and high scenarios, or roughly 1.0 / 1.4 / 1.7 GW of near-flat load on average. NSW and VIC carry most of it (85% to 93% of FY36).

**Rough effect on prices (qualitative only; no numbers assigned).**
- *Average price:* more load in a region most likely lifts average prices there. Within three years, the difference between low and high is modest in FY27 and widens from FY28. It is likely to be material in NSW and VIC.
- *Regional spreads:* the direction is not obvious. Flat load adds demand at midday and overnight as well as at the evening peak. It could lift the midday low and narrow the spread, or lift the evening peak and widen it. We should not assume "more load means bigger spreads".
- *Importance:* Blake's belief (unverified) is that this is the biggest single driver of the old scenario differences. The deck does not test that, because it measures load and not prices.

**Candidate treatment for the next release** (a candidate only; no odds assigned here).
- Treat the load as one linked trajectory (one "world"), not nine separate unknowns.
- Under the agreed weak-evidence rule, PLEXOS can represent the consequences, so the leaning is a range with odds. Where evidence is weak (development-stage projects, QLD, SA, TAS), the range would be deliberately wide, though those parts matter little inside three years.
- Check the AEMO component removal first (understood now as direct subtraction of AEMO's published flat data centre load), since this model issue sits underneath any range.
- The fallback is a named "what if" for the high AI build-out world, run and reported separately.
- Blake's stated plan is a small Delphi-style panel to weight the three scenarios. How odds are set, and how panel judgement is recorded as evidence, is for the later methodology step (2C). It is not decided here.

**Open questions for this card.**
- What differs between the earlier internal forecast now in the model and the deck's proposed method? *(Blake / data centre team)*
- Does AEMO's flat data centre removal line up with the deck's regional totals, and is it still "approximate" as the inventory says? *(Blake)*
- When the deck is finalised, update this card.

---

## Card 2: Coal outage rate and outage luck

**Bottom line.** The rate is well evidenced from history. Outage luck (which units trip, and when) is probably the bigger worry for spreads inside a single run (untested). Candidate: keep the luck random and record it. Research how outage rates change with plant age and with weather, for example by tying the model's hot-day timeslices to higher outage rates. Until that evidence exists, give the forward-looking rate a wide range.

**Plain description.** Coal units break down. Two separate things are uncertain:
- **The rate.** How often a given unit trips and how long it takes to repair. This is calibrated from history, unit by unit.
- **The luck.** Which units happen to trip, and when, in any one future. Example: a cold, windless week in Victoria. If two brown coal units trip together, evening prices spike. If none do, the same week is quiet.

Planned maintenance is a separate, fixed input taken from AEMO's published schedule (MTPASA). It is not part of this card, except where it touches the model.

**Group.** Real-world condition.

**Persistence.** The two parts differ:
- *The rate:* one fact for the whole three years. Each unit has its own constant rate, with no seasonal adjustment and no allowance for ageing (confirmed).
- *The luck:* re-rolled throughout the run. The model draws one random outage pattern per run, and Thomas says that is deliberate (confirmed). My interpretation is that this makes the luck vary across the three years inside a run.

**Links to other items.**
- *To weather* (confirmed missing in the model): outage rates do not change with the weather year. In reality, hot spells and extreme demand raise the chance of trips, so bad weather and bad outage luck tend to arrive together. The model treats them as independent, which probably understates the worst price days.
- *Between units* (confirmed limitation): the model doesn't capture correlation between units, such as shared fuel or cooling problems, or clustering of outages. Its outages are calibrated to match aggregate availability, but not necessarily the timing or clustering of large events, and those drive price spikes.
- *To coal retirement timing* (my interpretation): units near closure may be run harder or maintained less. The model makes no forward-looking adjustment for ageing or known emerging issues (confirmed).
- *To historical bidding* (confirmed, unverified): historical bids already reflect past outages. Blake's pipeline check found no obvious double counting in average bid MW. It does not rule out double counting at 5-minute level or in the live model.
- *To the old Low/Central/High cases* (confirmed): those cases changed outage rates together with data centre load and bidding, so their results can't isolate this item.

**Where it touches PLEXOS, and what is followed through.**
- *Followed through:* the MTPASA daily availability cap on each coal unit, and three separate forced-outage likelihoods with repair times per unit (partial and full outages). This covers 44 coal units across NSW, QLD and VIC. Non-coal technologies use standard AEMO inputs.
- *Followed through:* one random outage pattern per run, not fixed by a seed. Two otherwise identical runs can give different results.
- *Not followed through:* seasonality, ageing, weather dependence, correlation between units, and the clustering and timing of big outages.

**Model issues attached** (tagged by kind).
1. Calibration matches aggregate availability but may not reproduce clustering and duration of major events: *deliberate simplification* (accept and disclose). Blake (18 December 2026): the model can't reproduce clustered large outages without a very large number of outage draws, so this is a disclosed limitation, like a market-disruption event.
2. Constant rates, with no seasonal adjustment: *deliberate simplification* (compare with history and disclose).
3. No seed, so a run can't be repeated exactly. The realised pattern is not recorded: *settings choice* (can test alternatives). Thomas notes recording the pattern or controlling seeds is a future consideration.
4. Possible double counting of unavailable capacity between the MTPASA cap, the simulated outages and historical bids: *unknown*, a check for Thomas.

**Evidence and its quality.**

| Part | Evidence | Quality |
|---|---|---|
| Historical average rate per unit | Actual half-hourly availability compared with historical MTPASA forecasts, 44 coal units | Strong in principle, but the inputs are user-described and I haven't inspected the notebooks |
| Planned availability | AEMO MTPASA | Strong, and a known source |
| Forward-looking change in reliability (ageing, emerging issues) | None recorded | Weak |
| Link between weather and outages | None recorded | Unknown |
| Clustering of large events | Not tested against the model | Unknown |

**Rough effect on prices (qualitative only; no numbers assigned).**
- *Average price:* more or longer coal outages most likely raise prices in NSW, QLD and VIC, which have the coal fleet. This is an interpretation, not tested.
- *Regional spreads:* more outages most likely lift evening and overnight prices more than midday lows, so spreads probably widen. Batteries could damp this, and I haven't judged the net effect.
- *The luck is probably the larger worry inside one run.* A few big outages at the wrong moment can move a whole year's spread in a region. The legacy scenario-based v1.57 run (pre-framework, possibly not final) hints that repeat runs of the same weather year can differ materially from outage luck alone. That is unverified, and no numbers from it are quoted here.
- *The rate* matters through its range. The old cases moved it, but bundled with other inputs, so we don't know how much.

**Candidate treatment for the next release** (a candidate only; no odds assigned).
- *Rate:* leaning towards a range with odds. The historical evidence is strong, so the range is about forward-looking drift (ageing, emerging issues). That part has weak evidence, so the range there would be deliberately wide.
- *Luck:* already represented by the model's randomness. The candidate treatment is to keep it random, record the realised pattern, and disclose that clustered large outages are not reproduced.
- *Weather link:* record it as a missing link and don't design a fix yet. Whether PLEXOS can represent a weather-dependent outage rate is a question to check. Blake (18 December 2026): the model has hot-day timeslices that could be tied to higher outage rates.
- *Age and weather research:* research how outage rates change with plant age and with weather, to inform the forward-looking range (Blake, 18 December 2026).
- *Planned availability:* pin to the latest MTPASA.

**Open questions for this card.**
- How different are results between two runs that differ only in outage luck, compared with a change in the rate? *(Answerable later with purpose-built test runs. Not a prerequisite.)*
- Does the modelled clustering of large outages resemble history? Answered 18 December 2026: not reproducible without a very large number of draws, so it is a disclosed limitation.
- Is there double counting between MTPASA caps, simulated outages and bids? *(Thomas)*
- Is there any known evidence on ageing or emerging unit problems that should move the rate? *(Blake)*

---

## Card 3: Thermal plant retirement timing (coal and gas)

**Bottom line.** Late closures matter most for Yallourn W and the four South Australian gas plants, which close inside the model window. Gladstone and Eraring close so near the end that an extension barely changes the forecast. Candidate: an extension in months with odds for each length, mostly later than planned. Evidence on how likely and how long is weak, and views on a Yallourn W extension are likely to differ, so it may need a panel decision.

**Plain description.** The date each large thermal plant permanently closes. Example: Yallourn W closes on 1 July 2028, at the start of winter, taking 1,600 MW of Victorian supply out. If its owner kept it open through another winter, the evening supply would stay in the market for months longer. The closed inventory notes that major coal closures have been delayed before.

**Group.** Real-world condition.

**Persistence.** One fact for the whole three years. Each plant has a single closing date, and an extension is also one decision. *(My interpretation.)*

**What is in the model today** (Blake, 17 December 2026). The model ends on 30 June 2029. Coal dates are AEMO's published dates for all three plants (Blake). Sizes for the gas plants were given by Blake. I have not checked any of these against the live model.

| Plant | State | Closes | Size | Months closed before the model ends |
|---|---|---|---|---|
| Osborne (gas) | SA | 31 December 2027 | 180 MW | 18 |
| Port Lincoln GT (gas) | SA | 1 January 2028 | 50 MW | 18 |
| Snuggery (gas) | SA | 1 January 2028 | 84 MW | 18 |
| Torrens Island B (gas) | SA | 30 June 2028 | 600 MW | 12 |
| Yallourn W (coal) | VIC | 1 July 2028 | 1,600 MW | 12 |
| Gladstone (coal) | QLD | 31 March 2029 | 1,680 MW | 3 |
| Eraring (coal) | NSW | 30 April 2029 | 2,880 MW | 2 |
| Dry Creek GT (gas) | SA | 31 December 2029 | 156 MW | none: closes after the model ends |

Points that stand out:
- *The gas closures come first.* Four SA gas plants (914 MW in total) close between December 2027 and June 2028, mostly in FY28, the second year. All three coal closures land in year three, which Governance v0.2 calls the "directional" year, not a primary decision year.
- *Gladstone and Eraring close only just before the model ends.* An extension of three months for Gladstone, or two for Eraring, moves their closures outside the model window altogether. So an extension changes the result materially for Yallourn W and the early SA gas plants, and only slightly for those two.
- *Dry Creek GT closes after the window.* It has no effect on the forecast unless the horizon moves later or its closure is brought forward. It is kept on the card, marked outside the window (Blake's choice).
- *The gas closures are all in South Australia.* SA is a small region where gas plants often set the evening price. *(My interpretation. I have not judged the size of the effect.)*

**Links to other items.**
- *To coal outage rate* (my interpretation): plants near the end of life may fail more often or be maintained less, and a long breakdown can turn into an early closure. The model makes no adjustment for ageing (confirmed on Card 2).
- *To new generation, storage and transmission dates* (confirmed): the model doesn't reconcile them. A late closure and a late replacement could be linked in reality, and the model treats them as independent. For SA this includes batteries and interconnector timing.
- *To demand, including data centre load* (my interpretation): tighter supply or higher demand makes owners and governments more likely to extend a closure. This links to Card 1.
- *To how other generators bid* (confirmed as unverified): the inspected bidding scripts make no adjustment for retirements, and one historical year's bid shape is reused in the future. So when a plant closes, other generators' bids don't change to reflect a tighter market. This is a behaviour reacting to a condition that the model doesn't capture.
- *To SA low-wind bidding* (confirmed in the addendum, production use unverified): a low-wind bidding adjustment for SA generators is defined in the bidding scripts but is not called in the inspected pipeline. If SA gas is closing and its bidding isn't adjusted in low-wind periods, the model may understate SA evening prices. This is a possible behaviour link, not a confirmed gap.

**Where it touches PLEXOS, and what is followed through.**
- *Followed through:* each retirement is set at individual-unit level by setting the unit's count to zero at the date (confirmed for coal in the inventory). Capacity disappears from that date. I have assumed gas plants are handled the same way, and this is unconfirmed.
- *Answered (Blake, 18 December 2026):* the retirement date, set by setting the unit count to zero, overrides the MTPASA availability cap.
- *Not followed through:* any wind-down before closure (the unit goes from full to zero), mothballing, and any response by other bidders.

**Model issues attached** (tagged by kind).
1. Other generators' bids unchanged after a closure: *unknown*, to check with Thomas. It may be a *deliberate simplification* (accept and disclose) if confirmed. Repo analysis (unverified, 18 December 2026): nothing in the pipeline responds to closures.
2. A unit goes from full to zero at one date: *deliberate simplification* (accept and disclose).
3. The process for reviewing major units' dates by hand isn't documented: a process gap, not a model issue.

**Evidence and its quality.**

| Part | Evidence | Quality |
|---|---|---|
| Announced coal closure dates | AEMO's published dates for all three (Blake); owner or government announcements may differ | Moderate. Closures have been delayed before |
| Gas closure dates | Provided by Blake; source not stated | Unknown |
| Likelihood and length of an extension | None recorded | Weak |
| Likelihood of an earlier closure | None recorded; Blake sees the risk as mostly later than announced, with earlier closure a small tail | Weak |

**Rough effect on prices (qualitative only; no numbers assigned).**
- *Average price:* a closure lifts average prices in its region from the closing date. A delay does the opposite.
- *Regional spreads:* evening and overnight prices most likely rise more than midday lows, so spreads probably widen in the affected region. More batteries could offset some of this, and I haven't judged the net effect.
- *South Australia:* 914 MW of gas closes by mid-2028 in a small region. This could matter for SA evening prices and spreads in FY28 and FY29. It is the earliest closure group on the card.
- *Yallourn W:* a 1,600 MW Victorian closure at the start of winter affects the whole of year three.
- *Gladstone and Eraring:* they are larger in total (4,560 MW), but they only close for the last two to three months, so their effect on the forecast is small. They matter more if the horizon extends past June 2029.
- The legacy scenario-based v1.57 run (pre-framework, possibly not final) raised the question of whether a step-up in later-year prices follows a drop in coal availability. That is unverified, and no numbers from it are used here.

**Candidate treatment for the next release** (a candidate only; no odds assigned).
- Treat each retirement, coal or gas, as a date that can be extended by any number of months, with a probability attached to each extension length (Blake's preference). Odds are set in the later methodology step (2C), not here.
- Extension is the main direction. Earlier closure is a small tail and is left out unless evidence changes.
- The ranges matter most for Yallourn W and the four SA gas plants that close inside the window. Gladstone and Eraring matter little for the forecast because they close so late. Dry Creek GT has no effect inside the window.
- *Bids after closure and SA low-wind bidding:* check with Thomas first. They sit underneath any retirement treatment.
- *Link to replacement projects:* record it as a missing link and don't design a fix.
- *Yallourn W:* views on an extension are likely to differ, so it may need a panel decision (Blake, 18 December 2026). The agreed panel procedure covers only the data centre scenario weights, so this would widen it.

**Open questions for this card.**
- Is the SA low-wind bidding adjustment applied in production? It is defined but not called in the inspected code (repo analysis, unverified). The Victorian one is live (Blake, 18 December 2026). *(Thomas)*
- How do MTPASA availability caps line up with retirement dates? Answered, see above.
- What is the source of the gas closure dates (AEMO or owner statements)? *(Blake)*

---

## Card 4: Weather years (including the missing hydro link)

**Bottom line.** Weather is probably one of the largest sources of variation in the model today. Two things to settle: use the matching hydro inflows for each weather year (a data problem), and decide with Thomas whether to draw a weather year for each forecast year instead of repeating one for all three. Candidate: a range with odds.

**Plain description.** The weather in each forecast year decides how much wind and sun there is and how high demand goes. Example: a cold, windless week in Victoria in July pushes demand up just as wind output drops, so evening prices spike. A mild, windy week does the opposite. We can't know which kind of weather each future year brings.

**Group.** Real-world condition.

**Persistence.** *Re-rolled each year.* Next year's weather doesn't depend on this year's (agreed principle). **The model does it differently.** A run uses the *same* weather year for all three forecast years (confirmed, Blake). So the model repeats one year three times, when real life would draw a new year each time.

**What is in the model today** (confirmed unless marked).
- Demand, wind, utility-scale solar and rooftop solar follow the chosen historical weather year (rooftop solar confirmed by Blake, 17 December 2026). Demand, wind and utility solar are matched by hand. There is no parent setting that switches them together.
- Ten weather years are used as the standard set. Thomas says they were chosen from experience because they were "interesting periods and deviations". That doesn't establish them as statistically representative.
- Hydro inflows are fixed and do not change with the weather year. This is a material gap. AEMO supplies inflow data by weather year (Blake), so the data exists and the model does not use the matching year.
- Outage rates don't change with the weather year (Card 2).
- Data centre load is a fixed profile (Card 1), and behind-the-meter batteries use a fixed profile.
- An older governance draft proposed 16 weather years and an El Niño–Southern Oscillation (ENSO) state. That is not current practice.

**Links to other items.**
- *To hydro inflows* (confirmed missing): in reality a dry, hot year means low inflows. The model pairs any weather year with the same inflows, so it can't produce a dry hot year with low hydro, or a wet year with high hydro.
- *To coal and other outage rates* (confirmed missing): hot spells raise the chance of trips (Card 2).
- *To thermal ratings* (confirmed, "may be incomplete"): MTPASA ratings and the AEMO traces carry some temperature effects, but weather-dependence for thermal plant is not fully captured.
- *To data centre load* (confirmed missing): real cooling load varies with temperature, but the profile is fixed (Card 1).
- *To gas limits* (confirmed): converted to a single reference year, so no weather-year link.

**Where it touches PLEXOS, and what is followed through.**
- *Followed through:* demand, wind, utility solar and rooftop solar traces for the chosen year.
- *Not followed through:* hydro inflows, outage rates, data centre load, a different year for each forecast year, ENSO state, and any link between weather and the other items above.

**Model issues attached** (tagged by kind).
1. One weather year repeated across all three forecast years: *settings choice* (can test alternatives). Whether to draw a different year for each forecast year is open, for discussion with Thomas.
2. Hydro inflows fixed across weather years: *mistake or data problem* (check and correct), because AEMO supplies inflows by weather year.
3. Ten judgement-chosen years: *settings choice*. Representativeness is not established.

**Evidence and its quality.**

| Part | Evidence | Quality |
|---|---|---|
| Wind, solar and demand traces for each historical year | AEMO reference-year traces | Strong data |
| Hydro inflows by weather year | AEMO supplies them by year (Blake), but the model doesn't use them | Strong data, not used |
| Which ten years are used | Thomas's judgement: periods "interesting" or unusual | Weak as a sample of the weather range |
| Likelihood of each weather year | None recorded | Unknown |
| Weather–outage and weather–data-centre links | None recorded | Unknown |
| Whether history reflects the future climate | None recorded | Unknown |

**Rough effect on prices (qualitative only; no numbers assigned).**
- *Spreads and average price:* weather is probably one of the largest sources of variation the model has today. The Project Context document says demand and renewable traces account for much of the variation between simulations. A windy, mild year and a still, hot year can differ a lot in evening and overnight prices, and in how often prices spike.
- *Repeating one year three times* likely exaggerates how long a good or bad run lasts. Three bad years in a row is rarer than one bad year, so the model's results for three-year totals may be too wide or too narrow, depending on the question. *(My interpretation, not tested.)*
- *Missing hydro link:* the inflows may be too high or too low for the chosen weather year. In a dry year the model likely understates prices in hydro-heavy regions such as Tasmania, and in Victoria and NSW through Snowy. *(My interpretation, not tested.)*
- With one run per weather year, weather effects and outage luck can't be separated in the legacy scenario-based v1.57 run (pre-framework, possibly not final). No numbers from it are used here.

**Candidate treatment for the next release** (a candidate only; no odds assigned).
- *Weather:* a range with odds, with a weather year drawn for each forecast year (Blake's choice). The choice is flagged for discussion with Thomas. How to draw years and how to weight them is for the later methodology step (2C). Not decided here.
- *Hydro link:* fix it by matching inflows to the weather year, since AEMO supplies the data by year.
- *Ten-year set:* compare it with the longer weather history and disclose how it was chosen.
- *Other missing links* (outage rates, data centre load): record them and don't design a fix.

**Open questions for this card.**
- How and why were the ten years chosen, and where is that written down? Answered: chosen from experience as having the most interesting periods and deviations, with no further justification (Thomas, as relayed by Blake, 18 December 2026; addendum TB4a).
- Should the ENSO state be recorded as part of the weather-year choice? *(for the later methodology step)*
- Does the hydro fix work cleanly with the existing inflow inputs and the storage settings (end effects, decomposition)? Answered (Blake, 18 December 2026): yes, it would work cleanly.

---

## Card 5: Transmission commissioning timing

**Bottom line.** A late project most likely raises prices in the region it relieves, with an unclear effect on spreads. It matters mainly for HumeLink and the first Victorian project, and little for the Moorabool project, which is in service for about a month. Check how the model handles its constraint equations after a project commissions before choosing a timing range. Candidate: an extension in months with odds, mostly later.

**Plain description.** The date a new transmission line or upgrade starts carrying more power. Example: HumeLink enters service six months late. For those months the NSW network can't move power as the model assumes, so evening prices in NSW stay higher than the model shows. Governance v0.2 also names VNI West and the Western Renewables Link as key projects whose timing is uncertain. Blake confirms they are important but currently fall outside the model horizon.

**Group.** Real-world condition.

**Persistence.** One fact for the whole three years. A project is either on time or late, and a delay is a single event. *(My interpretation.)*

**What is in the model today** (confirmed in the closed inventory unless marked).
- Only committed or under-construction projects whose timing falls inside the horizon are included. No uncommitted projects are expected to be deliverable within three years.
- A project enters PLEXOS as a change to interconnector flow limits and/or to the renewable energy zone (REZ) limits, at its commissioning date.
- Separate network constraint equations (the 75 most frequently binding system-normal constraints, chosen from the last 12 months) are *not* adjusted when a project commissions.
- Dates currently come from the AEMO ESOO/ISP (Blake, 17 December 2026). Blake intends to move to AEMO's Transmission Augmentation Information, and to supplement it with project announcements when AEMO's sources are out of date. This is a stated intention, not yet done.

**Projects in the model today** (Blake, 17 December 2026). Regions confirmed by Blake. The model ends on 30 June 2029. Month counts are approximate, because the day in each month is not known.

| Project | Commissions | Region | Months in service before the model ends (about) |
|---|---|---|---|
| HumeLink | December 2027 | NSW | 19 |
| Western Victoria Reinforcement Program: Geelong to Keilor cut-in to Deer Park | May 2028 | VIC | 14 |
| Latrobe Valley modified parallel mode | July 2028 | VIC | 12 |
| Central-West Orana REZ Network Infrastructure Project | December 2028 | NSW | 7 |
| Western Victoria Reinforcement Program: Geelong to Moorabool interplant replacement | June 2029 | VIC | 1 or less |

What the list shows:
- *None of them looks like a new interconnector between regions* (my interpretation, not confirmed). They are upgrades inside NSW and VIC, so they most likely enter PLEXOS as REZ limit changes or flow changes inside a region. I don't know which limits each project changes.
- *Timing risk is uneven.* HumeLink and the first Victorian project are in service for over a year of the window. The Moorabool project commissions in the last month, so an extension of even a few weeks takes it out of the window altogether, and it has almost no effect on the forecast.
- *"Latrobe Valley modified parallel mode"* sounds like a change to how existing lines are operated, not a new line. I don't know what it changes, and the card doesn't describe its effect.
- *VNI West and the Western Renewables Link are outside the horizon* (Blake). They are not in the model, and an extension would only push them further out.

**Links to other items.**
- *To generation and storage start dates* (confirmed, not reconciled): HumeLink and Central-West Orana exist to carry renewable and storage output. The model doesn't check that those projects' dates agree with the line's date, so a plant could run at full output while its line is still late.
- *To data centre load* (my interpretation): NSW and VIC hold most of the data centre load (the draft deck puts it at 85% to 93% of FY36 demand), and network works hold up data centre connections (Card 1). A late project and late data centre load may move together.
- *To plant retirement* (my interpretation): some closures depend on new transmission replacing the supply, and a delayed line could add to the case for extending a closure (Card 3).
- *To the network constraint equations* (confirmed): REZ limits and the MMS system-normal constraints can overlap, and neither set should be assumed redundant. Which binds first is an intuition, not a verified result.

**Where it touches PLEXOS, and what is followed through.**
- *Followed through:* time-varying interconnector flow limits, and REZ limits, changed at the commissioning date.
- *Not followed through:* revision of the network constraint equations after a project commissions (no established approach), constraint right-hand sides that respond to new dispatch (the model uses a fixed historical P40 monthly profile), planned and unplanned transmission outages, and local or sub-regional congestion.
- *Unknown:* whether staged commissioning and partial transfer effects are represented.

**Model issues attached** (tagged by kind).
1. Network constraint equations not revised when a project commissions: *mistake or data problem* (check and correct), a proposed tag. A constraint left in place after the project it relates to has changed may bind when it shouldn't.
2. The 75 constraints are picked from history, so constraints that become important later may be missing: *deliberate simplification* (accept and disclose).
3. Historical P40 right-hand sides: *deliberate simplification* (accept and disclose).
4. Overlap between REZ limits and MMS constraints, which may double count a restriction: *unknown*, to verify.

**Evidence and its quality.**

| Part | Evidence | Quality |
|---|---|---|
| Whether a project is committed | AEMO ESOO/ISP, project announcements | Moderate to strong |
| Commissioning date | ESOO/ISP today. Transmission Augmentation Information is more current | Moderate, and weaker until the move to the newer source is made |
| How likely a delay is, and how long | None recorded in the documents | Weak |
| Effect of a project on interconnector and REZ limits | AEMO ISP model, manually maintained | Moderate |

**Rough effect on prices (qualitative only; no numbers assigned).**
- *Average price:* a late project most likely raises prices in the region it relieves. The effect is probably largest for HumeLink (NSW) and the early Victorian project.
- *Regional spreads:* the direction is unclear. A late project can keep a region short of supply at the evening peak, which widens its spread, or trap surplus midday energy, which deepens the midday low. We should not assume it narrows or widens spreads without testing.
- *Size:* I haven't judged it. It depends on how much transfer capability each project adds and on how much it matters in the final year.

**Candidate treatment for the next release** (a candidate only; no odds assigned).
- Direction is mostly later than planned (Blake). Earlier delivery is a small tail, and is left out unless evidence changes.
- Each date can be extended by any number of months, with a probability for each length, the same as plant closures (Blake's choice). Odds are set in the later methodology step (2C). Not decided here.
- The ranges matter most for HumeLink and the early Victorian project. The Moorabool project matters little, and VNI West and the Western Renewables Link are outside the window.
- *Constraint equations:* the model doesn't revise them after a project commissions, and there is no established approach (inventory). Any fix sits underneath any timing range.
- *Link to generation and storage dates:* record it as a missing link and don't design a fix.

**Open questions for this card.**
- Which interconnector or REZ limits does each project change in the model, and does the model represent staged commissioning? Not needed for the framework now (Blake, 18 December 2026). It is detail for the design phase, when the timing ranges are built.
- What does "Latrobe Valley modified parallel mode" change? *(Blake)*
- How are the MMS constraint equations handled when a project commissions? Answered: not handled today, and there is no established approach (inventory, T2).
- When does the move to AEMO's Transmission Augmentation Information happen? *(Blake)*

---

## Card 6: New project start dates (generation and storage)

**Bottom line.** Battery start dates are probably the biggest driver of regional spreads of any item so far (untested): more and earlier batteries narrow spreads. Candidate: one delay range per technology plus separate ranges for the biggest projects (to be named), mostly later than planned. Evidence on delays is weak.

**Plain description.** The date a new wind farm, solar farm, battery or other plant starts operating in the model. Example: a large battery in Victoria is due in March 2028 and actually switches on in September. For those six months the model has more evening capacity than the market does, which pushes modelled prices down and narrows modelled spreads. Governance v0.2 names Snowy 2.0 as a key project with uncertain timing. Whether it falls inside the model horizon is not stated here.

**Group.** Real-world condition.

**Persistence.** One fact for the whole three years. A project is on time or late, and a delay is a single event. *(My interpretation.)*

**What is in the model today** (confirmed in the closed inventory unless marked).
- *Which projects.* Only projects that have reached financial close are included, shown by a media announcement or AEMO committed status. Akaysha does not make independent calls on whether committed projects will proceed. This inclusion rule stays.
- *How many.* Around 30 new generation and storage projects come online inside the horizon (Blake, 17 December 2026). They are not listed here, because this card is about the framework and approach. A project is named only where it matters.
- *Dates.* The commissioning date generally comes from AEMO Generation Information, supplemented by desktop research and consultant views where AEMO is out of date. Project-information governance is not yet robust.
- *Start-up.* A project goes from zero to full output at its commissioning date, with no staged ramp-up.
- *Size.* MW and MWh come from AEMO, supplemented by research and consultant views.
- *Reliability.* New plants inherit the maintenance and forced-outage assumptions of an equivalent existing technology (Card 2).
- *Possible change, not agreed.* A technology-dependent delay of three to six months, reflecting concern that participants' dates are optimistic, has been proposed for later consideration.

**Links to other items.**
- *To transmission commissioning* (confirmed, not reconciled): plants often depend on a line being finished (Card 5, for example HumeLink and Central-West Orana). The model doesn't check that the two dates agree. A project could run at full output while its line is still late.
- *To other plants' bids and to battery behaviour* (my interpretation): this is the real feedback that matters most for Akaysha. Every battery that starts earlier compresses spreads for every other battery. An earlier or later start for the whole battery fleet shifts the spread, and the model has no way to show that effect except through the dates themselves.
- *To weather* (confirmed): new wind and solar output follows the chosen weather year (Card 4), so a late wind farm and a bad wind year are separate uncertainties.
- *To plant retirement* (my interpretation): new supply replaces retiring plant. If new projects are late while a closure isn't, the system gets tighter than the model shows (Card 3).
- *To project economics* (confirmed): once a project is added, the model doesn't revisit whether it is still commercially viable or whether curtailment would make it so.
- *Within a technology* (my interpretation): delays for projects of the same kind probably move together, because they share supply chains and connection processes.

**Where it touches PLEXOS, and what is followed through.**
- *Followed through:* the plant appears at its commissioning date, at full capacity.
- *Not followed through:* staged commissioning and ramp-up, any link to the transmission date, and any reassessment of whether the project still makes economic sense.

**Model issues attached** (tagged by kind).
1. Zero to full at the commissioning date, with no ramp-up: *deliberate simplification* (accept and disclose).
2. No systematic reconciliation with transmission dates: *mistake or data problem* (check and correct), a proposed tag.
3. Project-information governance not robust: a process gap, not a model issue.
4. Whether commissioning dates are systematically too optimistic: *unknown*. The concern is recorded, but nothing in the documents shows how large it is.

**Evidence and its quality.**

| Part | Evidence | Quality |
|---|---|---|
| Whether a project is committed | Media announcement or AEMO committed status | Moderate to strong |
| Commissioning date | AEMO Generation Information, desktop research, consultant views | Moderate, with a recorded concern that dates are optimistic |
| How likely a delay is, and how long | A recorded concern only. No data in the documents | Weak |
| Capacity | AEMO, research and consultant views | Moderate |

**Rough effect on prices (qualitative only; no numbers assigned).**
- *Regional spreads:* for batteries, probably the largest driver of any item so far. More batteries starting earlier narrow the spread between the midday low and evening peak, and later starts do the opposite. I haven't judged how large, and I haven't tested it.
- *Average price:* earlier renewable projects lower average prices and deepen the midday low. A late wind or solar farm does the opposite. Direction for a late battery is less clear.
- *Size:* it depends on how many projects fall inside the horizon and how late they run. About 30 projects are involved, but I don't know their sizes.

**Candidate treatment for the next release** (a candidate only; no odds assigned).
- Direction is mostly later than planned (Blake). Early delivery is a small tail, and is left out unless evidence changes.
- *A technology block plus separate big projects* (Blake's choice). One range for each technology (for example, "all batteries three to six months late"), with a probability for each length. Each of the largest projects gets its own separate range. Odds are set in the later methodology step (2C). Not decided here.
- *Which projects count as big* is to be named later (Blake). The card leaves the rule open.
- *Difference from closures and transmission.* Those use a per-date extension. Projects are grouped by technology because delays within a technology probably move together.
- *Timing is separate from viability.* This treats *when* a project starts. It doesn't judge *whether* it proceeds, so the financial-close rule is unchanged.
- *Missing links:* the block approach doesn't capture links across technologies or to transmission dates. Record them as missing and don't design a fix.

**Open questions for this card.**
- Which projects count as "big" and get their own range? *(Blake, to be named later)*
- Is the three to six month delay a reasonable starting range for each technology? *(for the later methodology step)*
- Do commissioning dates in the model show a pattern of being too optimistic compared with past outcomes? An area of research, not a question: covered by the later "compile past delay records" task (Blake, 18 December 2026).

---

## Card 7: Historical bidding and its pipeline

**Bottom line.** Mostly a model issue, not a real-world item. First find out which bidding pipeline is live, then fix faults or disclose them. Bids probably shape spreads strongly, but nothing is known about how real bidding will change. A named "what if" on tighter-market bidding only if evidence is found.

**Plain description.** Every generator offers its output to the market in up to ten price bands. The model does not work out bids from fuel costs. It takes how generators actually bid in the past, averages that, and replays it into 2027–2029. *Illustration only:* a Victorian gas plant has often offered a third of its capacity at a very high price on still evenings. The model replays that habit. If two coal units have closed by 2028 and the plant would now bid even higher, the model cannot know.

**Group.** Real-world behaviour: how participants offer, reacting to market conditions. Separately, the *process* that turns history into model inputs has model issues (below).

**Real-world part and model part.**
- *Real-world part (what generators will actually do).* How offers change as the market changes: after a closure, with more batteries, in a low-wind evening. Nothing is recorded on how bids moved after past closures, so evidence is unknown, and the direction of any drift is unclear (Blake). Candidate: a named "what if" on tighter-market bidding, moving to a range with odds only if evidence from past closures is found.
- *Model part (how our model replays history).* Which bidding pipeline is live; quantities from one year and prices from a few months; averaging that blurs rare high offers; oversubscribed bid ladders such as Millmerran; possible double counting against outages; the running-cost netting (deliberate, so bids are purely historical); and the undocumented process. Tags are on the "Model issues attached" list below. No odds. Candidate: check and fix, or compare with history and disclose. This comes first.

**Persistence.** *One fact for the three years* (Blake's choice, 17 December 2026). The model reuses one historical profile for every future year (confirmed in the inspected scripts; production use unverified). Real behaviour could drift as the market changes. How bids react to closures and new supply is recorded as a link to the other cards, not as separate random draws each year.

**What is in the model today.**
- *Source* (confirmed, Blake): AEMO market data via NEMPoint, price and quantity bands.
- *Role* (Thomas's response): historical bidding with adjustments drives bidding. Fuel costs are assumed to be inside the historical bids. Forward fuel prices do not drive dispatch (confirmed, F1).
- *Wind and solar* (confirmed, Blake): bid at the negative value of their LGCs, not from history.
- *Batteries* (confirmed): no historical bids. They are optimised (Card 8).
- *How the bids are built* (Blake's reported reading of the code; **not verified as production**):
  - Two pipelines exist. Blake treated the "full-fleet" one as current. It is **not confirmed as the production pipeline**.
  - Quantities come from calendar 2025. Prices in the latest notebook come from July to November 2026 (the v1.39 copy uses July to August 2026). Other months copy each unit's average.
  - Bids are averaged by month and half-hour, mapped to PLEXOS units, and trimmed to a fixed capacity figure dated 12 June 2026.
  - SRMC (a unit's estimated running cost) is subtracted to give a mark-up.
  - One 2025 quantity profile is repeated through 2026–2029.
  - Only 14 thermal and hydro categories have bands. There is none for wind, solar or batteries.
  - Quantities are not adjusted for outages. Availability data is fetched but unused.
- *Adjustments* (conflicting accounts):
  - Thomas says the Victorian low-wind gas adjustment is the only current one (others were experiments).
  - The code also has hard-coded changes for non-baseload thermal, hydro, gas and coal.
  - The Victorian low-wind adjustment is live (Blake, 18 December 2026). The repo analysis (unverified) reports that it writes a separate file and adds the moved quantity twice, giving offered MW of 1.42 to 1.50 times nameplate in that file. Whether that reaches the model is a check for Blake.
  - An SA low-wind adjustment is defined but never called (repo analysis, unverified).
  - The repo analysis (unverified) says the fixed adjustments do run in the inspected code. The gas redistribution has no category filter, so it also runs on hydro and coal rows.

**Links to other items.**
- *Plant retirement (Card 3):* when a plant closes, other bids do not change (inspected code, unverified). Missing link.
- *New wind, solar and batteries (Card 6):* the bid shape is not adjusted as the mix changes (TH-B4, open). Missing link. More evening battery supply would probably change how gas and hydro bid (my interpretation).
- *Weather (Card 4):* the same bids apply in every weather year, apart from the Victorian low-wind adjustment. Blake knows of no other weather-linked adjustment (not an audit).
- *Outages (Card 2):* historical bids already contain past outages. The average check found no obvious double counting. It does not rule out double counting at 5-minute level or in the live model.
- *Demand and data centres (Card 1), transmission (Card 5):* tighter or congested markets probably change bids. None of this is represented (my interpretation).
- *Gas limits:* these do not change gas bids and have not been seen to bind. If they did, scarcity pricing would need rethinking.
- *Old Low/Central/High cases:* bidding changed together with outage rates and load. What exactly changed in bidding is *unknown*.

**Where it touches PLEXOS, and what is followed through.**
- *Followed through:* a price band and a cumulative quantity band for each generator, varying by month and half-hour.
- *Not followed through:* any response to closures, new plant, weather (beyond the Victorian case), congestion or fuel scarcity. Also year-to-year drift, and rebidding within a day.

**Model issues attached** (tagged by kind).
1. Which pipeline and notebook version is production, and which adjustments run: *unknown* (a check for Blake: which files the PLEXOS data-file objects point to, and whether their hashes match the notebook folders).
2. Quantities from one year, prices from a few months: *settings choice* (can test alternatives) if intended, *mistake or data problem* if not. *Unknown.*
3. Replaying one profile with no response to conditions: *deliberate simplification* (accept and disclose). This tag is my proposal.
4. Averaging 5-minute bids to month-by-half-hour averages likely blurs rare high-price offers into mild averages (my interpretation): *deliberate simplification*. Compare with history.
5. Millmerran's saved ladders sum to about four times its capacity. Trimming from the top band may make offers look cheap. Other oversubscribed units may be the same: *mistake or data problem* (check and correct). Unverified. Blake (18 December 2026) sees the ladders as fine in the data. Not verified.
6. Running cost is subtracted from the bids, then PLEXOS adds its own back, so the two net out and bids are purely historical (Blake, 18 December 2026): *deliberate simplification* (accept and disclose). Whether fuel prices should influence offers is a design question for consideration (see the Thomas list).
7. Possible double counting of unavailable capacity against the MTPASA caps and simulated outages: *unknown*. Repo analysis (unverified): quantities are not normalised and outage periods are not excluded. Blake notes generators use `MAXAVAIL` and the sum of their bid bands inconsistently. A check.
8. SA low-wind adjustment defined but not called (repo analysis, unverified): *unknown*. The Victorian adjustment is live (Blake). A *mistake or data problem* if the SA one was meant to apply, or if the reported double-add is real.
9. The process and manual overrides are not documented: a process gap, not a model issue.
10. Technical versus economic minimum stable load for coal: *unknown*, an area of investigation (Blake, 18 December 2026). The versioned notebooks contain a coal MSL fix and "economic" coal files, and the newest root files have none.

**Evidence and its quality.**

| Part | Evidence | Quality |
|---|---|---|
| What generators actually offered | AEMO market data (NEMPoint) | Strong data |
| Whether one year of quantities and a few months of prices represent 2027–29 | Reference windows from the inspected notebooks | Weak to moderate (my interpretation) |
| Which pipeline and adjustments are live | Blake's code reading, Thomas's statement | Mostly unverified. The Victorian adjustment is live (Blake, 18 December 2026), and the two accounts conflict on the rest |
| How bids change when the market tightens | None recorded | Unknown |
| Average bid MW against capacity | Blake's check of saved outputs | Moderate for averages only |

**Rough effect on prices (qualitative only; no numbers assigned).**
- *Average price:* higher offers lift average prices in a region, lower offers cut them. If oversubscribed units like Millmerran are offered too cheaply, modelled QLD prices could be too low (my interpretation, untested).
- *Regional spreads:* bids shape how high the evening peaks go and how deep the midday lows are. If averaged history understates tight-evening offers, modelled spreads could be too narrow. Batteries are optimised against these prices, so the effect passes straight to them. *Untested.*
- *Victoria:* the only explicit behavioural adjustment is Victorian gas in low wind, so VIC evenings are most exposed to whether it is live.
- *Direction of any drift in real bidding over 2027–29:* unclear (Blake's answer). The card assumes no direction.
- *Importance:* unknown. The legacy scenario-based v1.57 run (pre-framework, possibly not final) bundled bidding with outage rates and load, so it cannot separate it.

**Candidate treatment for the next release** (a candidate only; no odds assigned). Blake chose a two-part approach on 17 December 2026.
- *Model issues first.* Identify the production pipeline, check the oversubscribed ladders, check double counting (including how generators use `MAXAVAIL` and the sum of bid bands), and confirm which adjustments run. Fix, or compare with history and disclose.
- *Fuel prices and offers.* Whether fuel prices should influence offers is a design question for consideration (see the Thomas list).
- *Reference window.* Test an alternative historical period and disclose the choice.
- *Real-world behaviour change.* PLEXOS can represent it, because bid bands are inputs. Under the weak-evidence rule the candidate is a named "what if" (for example tighter-market bidding), moving to a range with odds only if evidence of how bids changed after past closures can be found.
- *Missing links* (closures, new supply, weather): record them and don't design a fix.

**Open questions.** See "Questions for Thomas (one list)" at the end of this file. Still for Thomas: why quantities come from 2025 and prices from July to October 2026. Checks for Blake: which pipeline is live, the Victorian double-add, and `MAXAVAIL` against bid bands. Answered on 18 December 2026: the Victorian adjustment is live; running cost is netted out (bids purely historical); Millmerran looks fine in the data (not verified).

---

## Card 8: Battery behaviour and how PLEXOS represents it

**Bottom line.** Mostly a model issue. How PLEXOS operates batteries probably matters for spreads more than any other behaviour item, and whether the settings are right is unverified. First Blake's cycle-cap check and Thomas's January investigation, then test alternative operating costs and disclose. A real-world "what if" only once there is evidence.

**Plain description.** In the model, batteries are not given historical bid bands. PLEXOS decides when each battery charges and discharges, within a set of costs and limits. Real batteries are run by traders who bid, rebid and also sell grid-stability services (FCAS). *Illustration only:* a 4-hour battery in South Australia. The model charges it in the cheapest hours and discharges it in the dearest, subject to its settings. A real owner might hold charge back for a spike that doesn't come, or sell it to the stability market instead. The prices the model produces depend heavily on how battery behaviour is set up. Akaysha's own batteries are later dispatched against that price series.

**Group.** Real-world behaviour: how the battery fleet will actually be operated. It is mixed with model issues, because most of what the model does today comes from settings and a linear-model limit, not from observed behaviour.

**Real-world part and model part.**
- *Real-world part (how the real battery fleet will be run).* Trader strategy, rebidding and the trade-off with stability-market (FCAS) earnings. Nothing is recorded on how real batteries behave, so evidence is unknown. Blake's view that modelled batteries are probably more eager than real ones is recorded as a belief, untested. Candidate: a named "what if" only once there is evidence to build it on.
- *Model part (how PLEXOS runs batteries today).* The $40 and $50 testing costs, cycle caps whose effect is unverified, the simultaneous charge and discharge setting that doesn't work in a linear model, no rebidding or FCAS, degradation applied to MWh only, Thomas's broader battery problems, and the optimisation's look-ahead (four hours into the next day, each day run in one step). Tags are on the "Model issues attached" list below. No odds. Candidate: Blake's cycle-cap check and Thomas's January investigation first, then test alternative operating costs and disclose.

**Persistence.** *One fact for the three years* for the operating style (my interpretation; Blake did not object). The *amount* of battery capacity grows over the horizon (Card 6), so the effect on prices grows even if the style stays fixed.

**What is in the model today.**
- *Same treatment for all* (confirmed, CC-B2): existing and new batteries are optimised without historical bid bands, and treated the same.
- *Operating costs* (confirmed; Blake's explanation): the model charges $40/MWh to charge and $50/MWh to discharge. These were **adopted for testing, not calibrated**. Their effect, and how they interact with efficiency, is unverified. The combined $90 is not a verified break-even spread.
- *Limits* (confirmed, TC3): round-trip efficiency, minimum, maximum and starting charge, starting cycle age by year, and cycle caps of 1 a day, 7 a week and 365 a year. The effectiveness of the cycle caps has **not been verified**. Blake will check it.
- *Simultaneous charge and discharge* (confirmed, TC3): the "prevent" setting is switched on but does not work, because the model is linear.
- *Linear model* (confirmed): there is no unit commitment.
- *Thomas* (TB11): he reports broader battery-model problems that cycle caps don't fix, and plans to investigate in January. What the problems are is *unknown*.
- *Degradation* (confirmed, S6): a percentage per cycle reduces energy capacity (MWh) only, not power (MW). The value and its source are *unknown*.
- *Capacity* (confirmed, S4, CC-TC1): MW and MWh are project-specific. Charging and discharging MW can differ in PLEXOS, but there has been no need so far. Other technical properties and outage assumptions come from an equivalent technology.
- *No stability market* (confirmed, M4): FCAS is not co-optimised with energy. Any trade-off between the two is not represented.
- *More realistic bidding and rebidding* (B4): under investigation, not adopted.
- *Behind-the-meter batteries* are a separate item (D3, a fixed profile with approximate removal from AEMO demand). They are outside this card.

**Links to other items.**
- *To new project start dates (Card 6):* every battery that starts earlier shares the same spread with the others. In the model they behave as one fleet with identical goals (my interpretation).
- *To historical bidding (Card 7):* other generators' bids are replayed from a past year, so they do not react to batteries. Missing link.
- *To weather (Card 4):* batteries follow whatever prices the weather year produces. No separate link in the model.
- *To outages (Card 2):* batteries inherit an equivalent technology's outage assumptions. Whether that suits them is *unknown*.
- *To FCAS (M4):* real battery energy behaviour is shaped by stability-market earnings. Missing link.
- *To old Low/Central/High cases:* unknown whether battery settings changed between them.

**Where it touches PLEXOS, and what is followed through.**
- *Followed through:* capacity, efficiency, charge limits, VOM costs, cycle caps (effectiveness unverified) and degradation of MWh.
- *Not followed through:* any real trader behaviour such as rebidding, strategy or FCAS trade-offs. Also unit commitment, and the simultaneous charge/discharge prevention.
- *Answered in part (Blake, 18 December 2026):* the model looks four hours into the next day only, and each day is run in one step. My interpretation is that batteries see the whole day's prices plus four hours, which could make them more eager (untested). This is an area of investigation.

**Model issues attached** (tagged by kind).
1. $40 and $50 adopted for testing: *settings choice* (can test alternatives). They probably decide how big a spread must be before a battery will cycle (my interpretation).
2. Cycle caps not verified: *unknown*. It becomes a *mistake or data problem* if they don't work. Blake to check.
3. Simultaneous charge/discharge prevention doesn't work in linear mode: *deliberate simplification* (accept and disclose). Effect unknown.
4. Free optimisation with no rebidding or strategy: *deliberate simplification* (accept and disclose). This tag is my proposal.
5. No FCAS: *deliberate simplification* (accept and disclose).
6. Degradation reduces MWh only: *deliberate simplification* (accept and disclose).
7. Thomas's broader battery problems: *unknown*, pending his January investigation.
8. Efficiency values inherited or project-specific: *unknown*.

**Evidence and its quality.**

| Part | Evidence | Quality |
|---|---|---|
| Settings now in the model | Blake's confirmation and model inspection | Moderate: confirmed settings, unverified effects |
| VOM values | Adopted for testing, not calibrated | Weak |
| Cycle caps | Not verified | Unknown |
| How real batteries behave | None recorded in the documents | Unknown |
| Degradation and efficiency values | Source not stated | Unknown |

**Rough effect on prices (qualitative only; no numbers assigned).**
- *Regional spreads:* this probably matters more than any other behaviour item. Batteries directly shrink the gap between the midday low and the evening peak. **Blake's view (untested): modelled batteries are probably more eager than real ones, so modelled spreads are probably too narrow.** Forces the other way: the $40 and $50 costs and the cycle caps make modelled batteries more reluctant, and, separately, the model's look-ahead (four hours into the next day, each day run in one step) may make batteries more eager (my interpretation, untested). A spread that is too narrow here would carry into the later revenue step (out of scope).
- *Average price:* a smaller effect. Moving energy from midday to evening mostly reshapes the day.
- *Importance:* unknown. The legacy scenario-based v1.57 run (pre-framework, possibly not final) cannot isolate it.

**Candidate treatment for the next release** (a candidate only; no odds assigned). Blake chose "mostly model issue" on 17 December 2026.
- *Parts PLEXOS can't represent* (rebidding, trader strategy, FCAS trade-offs, unit commitment) are model issues, disclosed. Under the weak-evidence rule they are not "what ifs".
- *Operating costs.* A settings choice (Blake's choice): replace the testing values with a justified basis once Thomas explains, or run at alternative values and disclose. Calibration to history was offered and not chosen.
- *Order:* Thomas's January investigation and Blake's cycle-cap check come first, because they sit underneath everything else.
- *Look-ahead.* Investigate how the within-day look-ahead affects battery dispatch and modelled spreads (Blake, 18 December 2026).
- *Real-world part.* A named "what if" on real battery behaviour only once there is evidence to build it on.

**Open questions.** *To Thomas:* see "Questions for Thomas (one list)" (his broader battery problems; why $40 and $50). *Areas of investigation (Blake):* the look-ahead; whether the three-block medium-term setting affects battery dispatch. *To Blake:* cycle-cap check results; what observation lies behind the view that modelled batteries are too eager.

---

## Card 9: Demand level (annual energy by region)

**Bottom line.** Probably material for average prices in every region, because the model builds no new supply if demand comes in higher or lower than forecast. The effect on spreads is unclear and depends on which hours of the day the demand change lands in. Today the model carries one AEMO-based level with no range, and that level was never checked against recent actual demand. Candidate: first compare it with actuals, then use a range with odds, kept separate from weather.

**Plain description.** How much electricity each region uses in a year, before any question of when in the day it is used. Example: NSW's adjusted demand for the second forecast year is 3% above or below what actually happens. That could come from a large industrial load closing, slower electric vehicle (EV) uptake, or a weak economy.

**Group.** Real-world condition. *(My interpretation.)* Part of the uncertainty is the market and the economy. Part is how well AEMO's forecast predicts them.

**Persistence.** One fact for the three years. It is a single path that holds, not something re-rolled each year like weather. *(My interpretation.)*

**What the model does today** (confirmed, inventory D1 and DC-1).
- Demand starts from AEMO's Step Change demand traces, one per historical weather year.
- Akaysha backs out the behind-the-meter (BTM) batteries and the data centres AEMO assumed, and puts in its own data centre load.
- The adjusted trace is what PLEXOS uses. Its annual energy can differ from AEMO's.
- EV uptake, electrification and most other demand changes sit inside AEMO's baseline (inventory D5 to D7). They are not separate inputs.
- The inventory did not check the adjusted annual energy and deferred it to this methodology work (DC-4).
- The working template lists "underlying annual energy and growth" as not separately identified, and flags the missing growth uncertainty as a critical open gap (I03, Q02). Those ratings are provisional.

**Links to other items.**
- *Weather (Card 4)* (confirmed): each trace carries a year's weather and a level together. A level uncertainty shifts the whole set. It must stay separate from the weather-year spread or the same variation is counted twice.
- *Data centres (Card 1)*: they are part of the level. The AEMO piece removed and the Akaysha piece added must net sensibly.
- *Shape and consumer energy resources (CER) (Card 10, to come)*: a level change also moves shape if it is applied by scaling the whole trace. How to apply it is an open design point (workbook "scale/rebuild").
- *New project timing (Card 6)* (my interpretation): lower demand makes extra batteries bite harder on spreads, so the two interact.
- *EV and electrification* (confirmed): embedded in AEMO. If we vary them, we must remove the matching baseline piece, or we double count.

**Where it touches PLEXOS.** It flows straight into the demand trace. The forecast includes known projects only and no economic build (confirmed, project context). So if demand differs, no extra supply responds. *(My interpretation: this makes average prices more sensitive to level than a real market would be over a longer horizon.)*

**Model issues attached.**
1. The adjusted trace's annual energy has not been compared with AEMO's own or with recent actual demand by region (*unknown*). If it is off, that is a *mistake or data problem* (correct it). No odds.
2. The removal of AEMO's embedded pieces is approximate (inventory DC-2, DC-3). This is shared with Cards 1 and 10. Tag: *deliberate simplification* if it proves adequate.
3. Using Step Change as the central view is a *settings choice*. AEMO publishes other scenarios, which could be a named "what if".

**Evidence and its quality.**

| Part | Evidence | Quality |
|---|---|---|
| Recent actual demand by region | AEMO published history | Strong, but not yet compared with the model |
| AEMO's forward path | Published and documented | Moderate. How accurate AEMO's past forecasts were is *unknown* |
| EV and electrification departures | Nothing recorded in our sources | Unknown |
| Industrial closures and large loads | Case by case, project intelligence | Weak to moderate |
| An Akaysha view on growth | The template names "internal market view" as a source. I could not find it recorded anywhere else. | Unknown |

**Rough effect on prices** (qualitative only, no numbers assigned).
- *Average price:* higher demand most likely lifts it in that region and lower demand lowers it. Probably material in every region. *(Untested.)*
- *Regional spreads:* unclear. Governance says low demand affects negative-price frequency, curtailment and spreads. If the change lands mostly at midday, it could widen the spread. If it lands in the evening, it could narrow it. Flat industrial load does neither cleanly.
- *Importance:* Blake's view is that demand level and shape together are probably the largest influence on spreads (untested). This card covers level only. The shape part sits on Card 10.

**Candidate treatment** (a candidate only, no odds assigned).
- Check model issue 1 first: compare the adjusted trace's energy with recent actuals by region.
- Then a range with odds on annual energy per region, as one linked path. The centre is AEMO's level. The width comes from evidence on past forecast error, if we can find it, and is wide where we can't.
- Hold weather separate.
- Fallback: named "what if" cases for a large industrial closure or a different AEMO scenario.
- How odds are set belongs to the later methodology step.

**Open questions for this card.**
- Which probability-of-exceedance (POE) level do the traces represent? Governance names 10/50/90, but the inventory doesn't say. Workbook Q01 asks whether POE is about peaks, weather shape or annual demand. *(Blake or Thomas)*
- Does Akaysha hold its own view on demand growth, or is AEMO the central view? *(Blake)*
- Research task: compare AEMO's past annual-energy forecasts with outcomes, by region. *(Later)*

---

## Card 11: Hydro starting levels and storage handling

**Bottom line.** Mostly a model issue, plus one measurable fact: how full the dams are at the forecast start. The model returns the dams to that starting level at the end of every year (Recycle). So the starting level is imposed three times, not once, and the model can't run the dams down or fill them over three years. Hydro also uses historical bids, and how those interact with the year-long water plan is not understood. Candidates: pin the starting level to the best measured figure, and test a 3-year plan in place of year-by-year plans. Investigate the bid interaction before choosing a treatment. Snowy 2.0 is outside the horizon today, but it is very important for later releases. Inflows by weather year are covered on Card 4.

**Plain description.** Two things.
- *Starting level:* how much water the hydro dams hold on day one.
- *Water handling:* the model's rules for using that water over the horizon.

Example: Tasmania's dams start 30% fuller than the model assumes. Hydro can then run harder in the early months, which pushes prices down in Tasmania and probably in Victoria. Because the model forces the dams back to the starting level at the end of each year (see below), the model's extra water would be used up within the year.

**Group.** The starting level is a real-world condition: a measurable fact on the forecast date. The water-handling rules are model representation, not a market uncertainty. How operators really choose when to release water is behaviour, and it interacts with the bids (see below).

**Persistence.**
- *In the model:* the starting level repeats at each year boundary, so a wrong starting level can distort all three years. *(Confirmed Recycle behaviour, Blake, 18 December 2026; the consequence is my interpretation.)*
- *In reality:* the effect should fade as inflows and releases overwrite it. The model can't show that.
- The inflow side (a multi-year dry spell) is also cut off for the same reason. See Card 4.

**What the model does today.**
- AEMO supplies the maximum volume and the initial volume. The inventory calls AEMO's initial volume "an improvement candidate, not an agreed change" (H2, confirmed).
- Maximum and minimum storage are represented. Water release restrictions are not, and some schemes are merged into one object (H4, confirmed).
- Blake saw in the model that most hydro objects use a "Recycle" end effect. Some objects use Targets and others use Shadow Prices to pass the year-long water plan to the daily runs (confirmed, Blake's direct observation, 16 December 2026). Object-level details and penalty settings have not been written down.
- Recycle forces the end volume to equal the start volume at each year boundary (confirmed, Blake, 18 December 2026). The medium-term (MT) plan is run one year at a time today.
- *Potential fix (Blake):* run one 3-year MT plan instead. This is an idea to test, not agreed. The run-time cost is unknown, and so is whether it changes the end-of-horizon setting.
- Hydro bidding is applied (confirmed, Blake, 18 December 2026). How the bids interact with the MT targets and decomposition is not understood. This is an area of investigation. It also does not match the inventory's assumption that hydro is dispatched by optimisation rather than by historical bids.
- In plain words: "end effects" is what the model assumes about water left at the end of the horizon. "Decomposition" is how the year-long water plan guides the day-by-day runs. They are two separate settings.
- Inflows are fixed and do not follow the weather year (confirmed). This is Card 4's issue.

**Links to other items.**
- *Weather and inflows (Card 4)* (confirmed): a dry year with the usual inflows leaves the dams fuller than reality. A wrong starting level and wrong inflows compound each other.
- *New projects, including batteries (Card 6)* (my interpretation): hydro and batteries compete for the same evening hours. More batteries leave hydro less to do.
- *Bidding (Card 7):* two things may decide when hydro releases: the water values and targets from the year-long plan, and the historical bid prices. Whether they agree, or one overrides the other, is unknown. *(My interpretation. A concern, not a finding.)* Card 7 still says hydro bidding is unverified. It has not been updated.
- *Snowy 2.0 (Card 6, workbook I22):* its timing is outside the horizon in the current model, so it adds no uncertainty to today's runs. Blake rates it very important. It should not be modelled as a standalone pumped hydro. Its operation interacts with the broader hydro scheme. This is an area of investigation for when it enters a horizon.
- The inventory's "pumped hydro is simpler, not a priority" statement covers existing pumped hydro. Snowy 2.0 is the exception, on Blake's point.

**Where it touches PLEXOS.** The starting volume and the end and decomposition settings feed the model's water plan for each year. That plan sets how much hydro generates, and when.

**Model issues attached.**
1. *How current is AEMO's initial volume at the forecast start?* Unknown. If it is stale, that is a *mistake or data problem*. Observed levels may be better, but they must be mapped to the model's merged storages, and "total volume" differs from "usable water" (H2).
2. *Recycle repeats the starting level every year.* A *settings choice*, now confirmed. Candidate fix: a 3-year MT plan. Which end-effect and decomposition each scheme uses is still to be written down. The documented Targets penalty is asymmetric, so targets may be systematically overshot.
3. *Unmodelled release restrictions and merged schemes.* A *deliberate simplification*. Accept and disclose unless an effect on prices is shown.
4. *Hydro bids against water values.* An *area of investigation*, not yet understood.
5. *Snowy 2.0 as part of the broader scheme.* A *deliberate simplification*, but only once it enters the horizon. Treat it as a design question until then.

**Evidence and its quality.**

| Part | Evidence | Quality |
|---|---|---|
| Observed dam levels | Sources not yet investigated | Unknown. Added to the research list |
| AEMO initial volume | Current model input | Known input, currency unknown |
| Active water settings | Partly seen in the model (Blake) | Partial, untranscribed |
| Effect on prices | Nothing tested | Unknown |

**Rough effect on prices** (qualitative only, no numbers assigned).
- *Average price:* a fuller start likely lowers prices in the hydro regions and an emptier start raises them. Because the starting level is repeated each year in the model, the effect may not fade as it would in reality. *(My interpretation, untested.)*
- *Regional spreads:* hydro puts water into high-price hours, so more water probably flattens evening peaks and narrows spreads. *(My interpretation.)* How the water is managed over the year may matter as much as the starting level.
- *Importance:* the workbook rates hydro "High" and logs it as an open gap (I18, Q13). Those ratings are provisional.

**Candidate treatment** (a candidate only, no odds assigned).
- Verify the active settings per scheme (Blake). Recycle is now confirmed.
- Test a 3-year MT plan against year-by-year plans, once the bid and target interaction is understood.
- Pin the starting level to the best measured figure, since it is a fact on the day. Source and mapping depend on the research task below.
- Inflows come from Card 4's fix.
- Disclose the unmodelled release restrictions and merged schemes.
- A named "what if" on low and high starting storage is the fallback.

**Open questions for this card.**
- How do hydro bids interact with the MT targets and decomposition? *(Area of investigation, Blake.)*
- *Research task:* find sources for observed dam levels and how they map to the model's storages. This is not yet investigated.
- How long does a 3-year MT run take, and does it change the end-of-horizon setting? *(Later, if the fix is pursued.)*

---

## Questions for Thomas (one list)

**Purpose.** One place for the questions the item cards put to Thomas, so he can answer them together. Compiled on 18 December 2026 and trimmed after Blake's review the same day. Some answers come from an unverified LLM analysis of the bidding repo (reported by Blake, 18 December), marked "repo analysis". Questions answered, or better treated as checks or research, are listed at the end and are not for Thomas.

**Questions** (Cards 2, 4, 7 and 8)
1. *Is it intended that quantities come from 2025 and prices from July to October 2026?* A 2025 quantity at a given band may be paired with a 2026 price at that band, which matters if a unit restructured its ladder. Two units (TORRB1 and WKIEWA2) have quantities but no prices and are silently dropped. (Card 7)
2. *Hot-day timeslices and outage rates.* How are the model's hot-day timeslices defined, and could forced-outage rates be tied to them? New on 18 December 2026, raised by Blake, not yet put to Thomas. (Card 2)
3. *What are the "broader battery-model problems"?* The addendum (TB11) records Thomas's response on 16 December that there are problems cycle limits don't fix, to be investigated in January. What are they, and how do they affect dispatch? (Card 8)
4. *Why $40 to charge and $50 to discharge?* What are the basis and units, and how do they interact with round-trip efficiency? They were adopted for testing, not calibrated. (Card 8)

**For discussion, not questions of fact**
5. *Should each forecast year draw its own weather year,* instead of one year repeated three times? This is Blake's choice, flagged for discussion. (Card 4)
6. *Should fuel prices influence offers?* Today offers are purely historical. The forward running cost is backed out of the bids, so PLEXOS adding it back nets out, and the fuel price path has no effect on offers. Real-world gas generators do re-price when gas moves. For illustration only: at a heat rate of 10 GJ per MWh, a $3 per GJ rise adds about $30 per MWh to a gas unit's running cost. (Card 7)

**Checks for Blake, not Thomas**
- Which files do the PLEXOS data-file objects point to, and do their hashes match the notebook folders? This settles which bidding pipeline is live. The repo analysis found that the root price inputs (November) and root bid-band outputs (June) come from different runs.
- The Victorian low-wind adjustment is live. The repo analysis reports it adds the moved quantity twice. Is that real, and does it reach the model?
- Generators use `MAXAVAIL` and the sum of their bid bands inconsistently to signal availability (Blake). Check how each generator uses them, since this decides whether averaged bids carry past outages.
- Is the running cost subtracted from the bids taken from the PLEXOS inputs in every forecast year, or is it one static value? The netting is exact only if it follows the model's path.
- The cycle-cap check, as already planned.

**Areas of investigation, not questions** (Blake, 18 December 2026)
- *Battery look-ahead.* The model looks four hours into the next day only, and each day is run in one step. My interpretation is that batteries see the whole day's prices, which could make them more eager and narrow modelled spreads. Untested. (Card 8)
- *Minimum stable load.* Technical versus economic MSL for coal. The inventory raises it and the addendum has Blake investigating it. The versioned notebooks contain a coal MSL fix and "economic" coal files, and the newest root files have none. (Cards 2 and 7)
- *Outage rate against plant age and weather.* Research whether forced-outage rates rise with age or hot weather. (Card 2)
- *Past delays.* Whether commissioning dates run too optimistic is covered by the later "compile past delay records" research task. (Cards 3, 5 and 6)

**Answered, or decided, since compiled**
- *Clustered coal outages:* the model can't reproduce them without a very large number of outage draws, so they are a disclosed limitation (Blake).
- *Victorian low-wind gas adjustment:* live (Blake, confirmed).
- *Running cost in the bids:* the figure comes from the PLEXOS inputs, and the forward running cost is backed out of the bids so it nets out. Bids are purely historical (Blake). The inventory's fuel statement stands.
- *Ten weather years:* chosen from experience as having the most interesting periods and deviations, with no further justification (Thomas, as relayed by Blake). Recorded in the addendum (TB4a).
- *Hydro matched to weather year:* it would work cleanly (Blake).
- *Retirement dates against availability caps:* the unit-set-to-zero date overrides the cap (Blake).
- *Constraint equations after a project commissions:* not handled today (inventory, T2).
- *Millmerran ladders:* Blake sees them as fine in the data. Not verified.
- *Closures and new supply changing other bids:* nothing responds, on the repo analysis. Unverified, and it depends on which pipeline is live.
- *Bids normalised, outage periods excluded:* no to both, on the repo analysis (unverified).
