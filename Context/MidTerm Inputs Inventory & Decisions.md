# MidTerm model development: Inputs inventory checkpoint

Date: 16 December 2026 (cross-category review update)

Status: **Inventory phase closed for inventory purposes following final completeness review and agreed minor corrections (16 December 2026).** Outstanding technical questions for Thomas Little remain open for subsequent verification. No changes to the methodology workbook or governance document.


## Purpose and scope

Build a complete inventory of significant inputs to Akaysha Energy's medium-term NEM PLEXOS forecast before deciding how to treat uncertainty. The longer-term goal is defensible distributions of BESS revenue, but probabilities, scenarios, and technical implementation are explicitly out of scope at this stage. Work collaboratively through domains, distinguishing agreed facts, proposals, limitations and unresolved questions. Atom/Bruton asset revenue modelling is parked for later.

Reference material: *MidTerm Project Context & Working Principles*; *PLEXOS Input Uncertainty Methodology Working Template* (existing Input Matrix with 24 initial topics, Questions & Limits, Probability Design, Source Map); *Medium term PLEXOS forecast - Governance v0.2*. This checkpoint supplements rather than replaces them.


## Agreed inventory principles

- Inventory **all significant inputs**, not only those expected to vary.
- Distinguish domains, categories, and individual assumptions. A project or PLEXOS object may encompass multiple assumptions; avoid duplicating every technical property in the inventory.
- Record both underlying component assumptions and the aggregate input that PLEXOS actually uses; identify dependencies and double-counting risks.
- Separate PLEXOS inputs from downstream Atom/Bruton assumptions; park Atom/Bruton for now.
- Separate generation development, storage development, technical characteristics, and operating/market behaviour. Technical capability and operating behaviour may be developed in greater depth later.
- Include market behaviour beyond coal bidding, but mostly deprioritise it for now.
- Forward fuel and operating costs are not currently major modelling drivers: bidding is largely represented through historical bid bands rather than a forward-looking fuel-price/SRMC bidding model. Keep fuel availability/cost considerations in scope without exaggerating current importance.
- Do not assign probabilities or design automation at this stage. Do not alter the existing workbook until the inventory structure has been agreed.

## Broad domains (all eleven complete for inventory purposes)

- Demand (inventory complete)
- Weather and renewable resources (inventory complete; fixed hydro inflow gap documented)
- Hydro resources and storage management (inventory complete; settings verification outstanding)
- Generation development (inventory complete)
- Storage development (inventory complete)
Transmission and constraints (inventory complete)

Generator availability and outages (inventory complete)

- Market behaviour and bidding (inventory complete)
- Technical and operating characteristics (inventory complete; hydro-specific exceptions cross-referenced)
- Fuel availability and costs (inventory complete)
- Market settings (inventory complete)
The eleven-domain inventory structure is agreed for closure; detailed hierarchy can be refined later without reopening inventory completeness. Hydro inflow data belongs under Hydro (H3), with a Weather cross-reference (W4). Contrary to the earlier assumption, hydro inflows are fixed across weather-year selections; the missing linkage is a documented gap.


## Demand: complete for inventory purposes; current model representation

| ID | Category | Current representation and source | Important assumptions / notes |
|---|---|---|---|
| D1 | Underlying demand | AEMO Step Change underlying demand traces, multiple historical weather reference years; uncoordinated behind-the-meter (BTM) storage load/generation and data centres backed out | Annual energy growth, demand shape, weather years, adjustments and reconciliation |
| D2 | Rooftop PV | Separate PLEXOS objects with generation traces sourced directly from AEMO | Capacity, uptake, growth and profiles |
| D3 | BTM storage | Separate objects/demand for load and generation; currently fixed profile; representation not fully resolved | Uptake, charging/generation shape and behaviour; known modelling limitation |
| D4 | Data centres | Internal aggregate regional demand forecasts, built bottom-up from individual project lists | Project capacity, commissioning, ramp-up, regional allocation, aggregation; reconcile AEMO component removed |
| D5 | EV uptake | Embedded in AEMO demand but explicitly tracked as a separate consideration | Potential departures from AEMO in alternative scenarios; not automatically an additional demand trace |
| D6 | Electrification | Embedded in AEMO demand but separately tracked | Potential departures from AEMO; distinguish from EV uptake |
| D7 | Other demand changes | Mostly within AEMO baseline | Industrial growth/closures and other internal adjustments, if material |
Important distinction: D5-D7 may be underlying assumptions rather than separate model objects today. Do not add these on top of AEMO without removing/reconciling the corresponding baseline contribution.

Demand questions/limitations to retain:

- Distinguish demand growth uncertainty from variability across weather reference years.
- Resolve the BTM storage representation and its fixed-profile limitation.
- Verify the precise AEMO data-centre and BTM components backed out and replacement/reconciliation logic.
- Determine which EV/electrification/industrial components merit internal deviations from AEMO; no treatment decided.

## Weather and renewable resources: complete for inventory purposes

| ID | Category | Current approach |
|---|---|---|
| W1 | Common weather reference year | Demand, wind and utility-scale solar weather-year scenarios are selected manually and deliberately matched; hydro inflows remain fixed and are not varied with weather year. No common parent scenario changes the three weather-year inputs together. |
| W2 | Wind profiles | AEMO unitary traces scaled by plant capacity; use a nearby plant trace or generic REZ trace if a plant-specific trace is unavailable |
| W3 | Utility-scale solar profiles | AEMO unitary traces scaled by plant capacity; use a nearby plant trace or generic REZ trace if a plant-specific trace is unavailable |
| W4 | Hydro inflows | **Directly sourced from AEMO**, but fixed across weather-year selections in current model; physically classified in hydro inventory. Missing weather/hydro linkage is a material modelling gap. |
Do not treat W4 as internally generated. Rooftop PV is separately inventoried under demand/DER.


## Hydro: refined inventory and decisions

Hydro merits its own category because conventional reservoir and run-of-river systems have resource and intertemporal modelling complexities not captured by simple generation capability inputs. Some hydro schemes are aggregated in PLEXOS, limiting the detail of physical representation. Pumped hydro is comparatively simpler in the current model and does not warrant equal investigative priority.

Move previous H4/H5 generation and pumping capability into the broader generation/technical-characteristics inventory. These parameters are known and are not regarded as uncertain; avoid retaining them as a dedicated hydro uncertainty workstream.

Proposed hydro inventory (IDs below supersede the earlier tentative H1-H9 numbering):

| ID | Category | Current approach / decision | Status |
|---|---|---|---|
| H1 | Maximum reservoir volume | Sourced from AEMO; model represents maximum/minimum volumes | Known current input |
| H2 | Initial reservoir volume | Sourced from AEMO currently; consider observed current dam levels where reliable and appropriately mapped to modelled reservoirs | Improvement candidate, not agreed change |
| H3 | Hydro inflows | AEMO-sourced, but currently fixed rather than changed with demand/wind/solar weather years; material weather/hydro dependency gap | Known current input |
| H4 | Water release and other physical restrictions | Generation/pumping capacity and storage min/max are represented; **water release restrictions are not represented**. Some schemes aggregated | Documented modelling limitation |
| H5 | End effects / terminal storage management | End effects method is controllable; annual recycling/end targets are an option, not an immutable model feature. Managing hydro behaviour without targets is nontrivial | Choice/limitation; current selected settings not yet confirmed |
| H6 | MT-to-ST storage decomposition | PLEXOS offers None, Targets and Shadow Prices. MT-to-ST storage guidance is confirmed and ST steps are sequentially linked (MW2), but the exact active decomposition method, penalty parameters and hydro-specific settings are not yet confirmed | Methodology and current-setting verification |
| H7 | Hydro market behaviour and scheme-specific operation | Not fully reviewed; note constraints from aggregation and unrepresented release restrictions | Lower priority / open |

### PLEXOS storage decomposition: user-supplied documentation and interpretation

Medium-term (MT) Schedule solves approximately one year at a time; short-term (ST) Schedule solves one day at a time. Storage Decomposition Method determines whether and how MT storage trajectory information influences ST:

- **None (0):** no storage trajectory or shadow-price information passed; ST is free to operate storage without reference to the MT solution.
- **Targets (1):** MT End Volume trajectory becomes ST step-end storage targets. Targets are **soft**, not hard: an automatically constructed piecewise-linear penalty allows deviations. The documented penalty is asymmetric, penalising *under-reaching* targets but not *over-reaching*. Penalty bands use MT shadow prices and configurable decomposition penalty parameters a, b, c, x. Thus 'Targets' does not imply exact adherence to the MT trajectory.
- **Shadow Prices (2):** MT shadow prices value ST step-end stored water, allowing ST to trade current release against future water value. This does not directly impose a target trajectory. It may be harder to maintain plausible long-horizon storage management without explicit targets, and shadow-price quality depends on MT formulation.
Other documented qualifications:

- With partial chronology, MT/LT LDC resolution preferably matches at least the ST horizon chronological step (e.g. day), though not required; coarser resolution can cause target/bound conflicts, mitigated by Decomposition Bound Penalty. This does not apply to chronological MT/LT.
- With stochastic MT and Shadow Prices, a multidimensional Future Cost Function (FCF) can be produced. Do **not** assume stochastic MT or FCF is in use here.
- The exact active decomposition method, end-effects setting, and penalty parameters in Akaysha's model are **not yet verified**.
Important distinction: End effects/annual terminal volume treatment is a separate control from MT-to-ST storage decomposition. The former determines end-horizon incentives/conditions; the latter determines how MT water management guidance reaches ST. Neither should be conflated with AEMO initial volume or inflow uncertainty.


### Hydro findings and open questions

Agreed/known:

- AEMO provides inflows, maximum volume and currently initial volume.
- Correction agreed 16 December 2026: hydro inflows do **not** vary with weather reference year; they are fixed. Earlier statements asserting a weather-year linkage are superseded.
- Storage min/max and generation/pumping capabilities are represented; water release restrictions are not.
- Some schemes are aggregated, limiting detailed representation.
- Pumped hydro technical characteristics are covered under generation and not a hydro priority.
- End effects can be chosen, but storage management without targets is challenging.
Still to investigate, not blockers to inventory completeness:

- Which end effects method and annual/terminal storage settings are actually active, by hydro scheme? Is there a same-start/end volume condition or target in current runs?
- Which decomposition method is active for each relevant storage, and what are the associated penalty settings? Are targets systematically overachieved because of asymmetric penalties?
- What are the MT LDC/chronology settings relative to daily ST resolution? Is a decomposition-bound penalty relevant?
- For initial volume, which observed dam-level data are reliable, current, and compatible with the aggregated PLEXOS storage definitions? Distinguish total reservoir volume from usable energy/water.
- Which unrepresented water release restrictions or aggregated-scheme simplifications materially affect hydro output and price formation? Do not assume all must be modelled.
- Is current hydro bidding/dispatch behaviour otherwise captured by optimisation rather than explicit historical bids? Verify if material.
Historical close-out note (superseded as to status): Hydro H1-H7 was subsequently agreed complete for inventory purposes. The outstanding settings remain for later investigation; closure does not validate hydro behaviour or resolve modelling limitations.


## Generation development: complete for inventory purposes

Confirmed current practices and outstanding limitations (15 December 2026).

| ID | Input / assumption | Current representation, decisions and limitations |
|---|---|---|
| G1 | Existing generation fleet | AEMO-derived, relatively static PLEXOS baseline. Only identified changes are made manually; not rebuilt at every update. No comprehensive fleet audit has been undertaken. Potentially stale properties are a recorded limitation, not an agreed immediate audit task. |
| G2 | New project inclusion | Only projects reaching financial close are included, evidenced by a media announcement or AEMO committed status. AEMO Generation Information is supplemented by desktop research and consultant views when outdated. Project-information governance is not yet robust. |
| G3 | Project commissioning | COD generally sourced from AEMO and supplementary research. Projects generally transition from zero to full output at COD, without commissioning ramp-up. A possible technology-dependent 3–6 month COD delay, reflecting concerns about optimistic participant dates, is a proposal for later consideration, not an agreed change. |
| G4 | New project capacity | Generally sourced from AEMO datasets. Detailed technical operating properties are inventoried separately. |
| G5 | Generator retirements | AEMO is the primary source. Major coal units warrant individual review because closures have been delayed. Retirements are implemented at individual-unit level by setting PLEXOS Units to zero at specified dates. Yallourn retaining two units through a final winter/summer is an illustrative possible trajectory, not an adopted assumption. |
| G6 | Existing generator modifications | Uprates, deratings, refurbishments and similar changes are not explicitly tracked; major changes generally come to attention and are handled manually. This is a recorded completeness risk. |

Generation information sources and governance are attributes of G1–G6, not an additional independent input. Outages/availability, technical capabilities and bidding behaviour remain separate domains.


## Storage development: complete for inventory purposes

Confirmed current practices (15 December 2026).

| ID | Input / assumption | Current representation, decisions and limitations |
|---|---|---|
| S1 | Existing storage fleet | Existing BESS and pumped hydro are maintained similarly to the existing generation fleet, with identified changes incorporated manually. |
| S2 | New project inclusion | Same financial-close criterion as new generation, using media announcements or AEMO committed status. |
| S3 | Commissioning | Projects generally move from zero to full operational capacity at COD. Staged commissioning/ramp-up is not generally represented; record as a modelling limitation. |
| S4 | Power and energy capacity | MW and MWh characteristics are sourced from AEMO supplemented by desktop research and consultant views. Charging and discharging MW capacities can be distinguished in PLEXOS, but there has not been a need to distinguish them in current practice. Project duration follows the MW/MWh characteristics. |
| S5 | Retirement and additional stages | All named projects have an identified retirement date. New stages and augmentations are represented when applicable. |
| S6 | Cycle-based degradation (cross-reference) | Battery degradation is modelled as a percentage per cycle and reduces energy capacity (MWh) only, not power capacity (MW). Retain this as a cross-reference to technical/operating characteristics, not a separate storage development uncertainty workstream. |


## Transmission and constraints: inventory complete for current purposes

Confirmed current representation (15 December 2026). The six categories below distinguish underlying network assumptions from the simplified PLEXOS inputs. Completion means the significant inputs and limitations have been identified, not that network representation has been validated.

| ID | Input / assumption | Current representation, decisions and limitations |
|---|---|---|
| T1 | Existing network representation | Highly simplified regional topology, with some intraregional REZ representation but no detailed subregional topology. Interconnectors are represented through time-varying flow limits, including changes associated with augmentations. Some interconnector changes also affect REZ limits. The selected system-normal network constraints are separate from this physical network representation. |
| T2 | Transmission augmentations | Include committed or under-construction projects whose timing falls within the approximately three-year horizon; no additional uncommitted projects are expected to be deliverable within that period. Project inclusion, commissioning date, staging and transfer effect are the underlying assumptions. Dates have historically come from AEMO ESOO, but AEMO Transmission Augmentation Information may be more up to date and should take precedence where supported by newer evidence; supplement with project websites and media announcements as appropriate. Changes currently enter PLEXOS as adjustments to interconnector flow limits and/or REZ constraints. Adjustment of the separate network constraint equations following augmentation is not yet handled. |
| T3 | System-normal network constraints | The 75 most frequently binding system-normal constraints over the preceding 12 months are selected purely from historical outcomes, without forward-looking manual screening. Constraint equations and coefficients are sourced directly from AEMO MMS and associated analysis. RHS equations are not calculated dynamically: each constraint uses a historical monthly, half-hourly P40 RHS profile as a proxy. The constraint representation is a recent addition to the model and is distinct from the simplified network topology. |
| T4 | REZ limits | REZ flow limits are represented as constraints, sourced from the AEMO ISP model and manually maintained or adjusted, including augmentation-driven changes. These can overlap with the MMS system-normal constraints. The view that the MMS constraints generally bind first is an intuition, not a verified result; neither set should be assumed redundant. |
| T5 | Planned transmission outages | Not currently implemented. Incorporating AEMO planned outage information is being explored, but deriving an appropriate RHS or network effect is challenging given the historical RHS proxy and simplified topology. AEMO constraint-set invocation information is a potential source, not an implemented input. |
| T6 | Unplanned transmission outages | Not implemented. A potential lower-priority future enhancement; representing outage effects is challenging without detailed network topology. |


### Transmission limitations, dependencies and outstanding questions

- Historical binding-frequency selection may omit constraints that become important as demand, generation or topology changes.
- Historical monthly half-hourly P40 RHS proxies cannot necessarily respond to altered dispatch, commissioning or network outages as physical RHS equations would.
- There is no established approach to removing, revising or adding MMS constraints when transmission augmentations commission. Investigate AEMO ESOO constraint information and other evidence later, without assuming a solution now.
- REZ and system-normal constraints may overlap or double-count physical restrictions; actual binding precedence remains unverified.
- Detailed subregional congestion and outage impacts are limited by the simplified network representation.
- Source hierarchy for project timing: ESOO has been used historically; Transmission Augmentation Information may supersede it when more current, with corroboration from project announcements or websites.
Inventory close-out assessment: T1-T6 are sufficiently identified for inventory purposes. Open modelling limitations are recorded for later investigation; no probabilities or uncertainty treatments have been chosen.


## Generator availability and outages: complete for inventory purposes

Confirmed current approach (15 December 2026). Coal has a bespoke historical calibration; other generation technologies use standard AEMO maintenance and forced-outage inputs. Distinguish the underlying availability evidence from the capacity, forced-outage likelihood and repair-time inputs supplied to PLEXOS.

| ID | Input / assumption | Current representation, decisions and limitations |
|---|---|---|
| A1 | Coal planned availability and partial deratings | AEMO MTPASA daily MW availability is applied as a generator capacity cap across the full 36-month forecast. Scheduled/forecast capacity deratings are captured to the extent represented in MTPASA; separately simulated forced outages may also be partial or full (see A2 and CC-A3). The supporting process uses mms.mtpasa_duidavailability, forecast snapshots by publication date and a rolling series, with DUID-to-PLEXOS generator mapping. |
| A2 | Coal forced outages and repair duration | Historical actual half-hourly availability from mms.dispatchload is compared with historical MTPASA forecasts. The difference is analysed at unit level, including outage magnitude and duration categories, to calibrate forced outages. PLEXOS uses three separate outage likelihoods of occurrence and corresponding mean times to repair (MTTR), rather than one consolidated FOR/MTTR pair. These are unit-specific and constant throughout the year, without explicit seasonal adjustment. |
| A3 | Coal availability cases and reliability assumptions | Low, central and high existing model cases vary forced outage rates above or below historical calibration; these are existing cases, not newly agreed uncertainty treatments or assigned probabilities. No forward-looking unit-specific reliability adjustment is made for ageing or known emerging issues. The combination of MTPASA caps and forced-outage calibration is intended to align aggregate availability reasonably with historical outcomes. |
| A4 | Non-coal generator availability | Gas, hydro, wind, solar and other non-coal technologies do not use the bespoke coal outage analysis. Their maintenance and forced-outage rates use standard AEMO inputs. Technology-specific implementation details have not been independently verified and are not necessary to close this inventory. |


### Sources, limitations and dependencies

- Coal analysis covers 44 DUIDs across NSW and QLD black coal and VIC brown coal. Supporting materials include Pull MTPASA Coal Maintenance.ipynb, Coal Outage Rates, DUID maintenance list.xlsx, Mapping PLEXOS with DUIDS.xlsx, and formatted Input for PLEXOS and Mapping Historical to PLEXOS Inputs workbooks. These are user-described analysis artifacts, not independently inspected in this update.
- Historical calibration may reproduce aggregate availability without reproducing the distribution, clustering, timing or duration of major outage events relevant to price spikes and BESS revenues.
- FOR/MTTR are not seasonally adjusted. MTPASA capacity caps capture only the deratings included in the AEMO data; separate simulated forced outages can be partial or full, but other unforecast reductions may remain unrepresented (see CC-A3).
- The distinction between MTPASA scheduled availability and actual availability underpins the forced-outage calibration; avoid double counting unavailable MW.
- Forward-looking changes in unit reliability and outage correlations are not explicitly captured.
- Supporting API scripts reportedly contain a hardcoded Akaysha API key; security maintenance concern only, not a PLEXOS input assumption or a task in the current inventory exercise.
Close-out: significant generator availability inputs have been identified for inventory purposes. Detailed validation and potential improvements are parked; no new probabilities or uncertainty treatments assigned.


### Market behaviour and bidding: complete for inventory purposes

| ID | Component | Current understanding / status |
|---|---|---|
| B1 | Historical bidding source | AEMO MMS data via NEMPoint, including historical price and quantity bands. |
| B2 | Historical bid shapes | Monthly average prices and monthly/half-hourly quantities are described in the working notes. Newer tooling includes capacity normalisation, but whether the authoritative production MidTerm pipeline uses that tooling or normalises bid quantities is **unverified** (TH-B1 and TH-B3). |
| B3 | PLEXOS mapping and adjustments | DUID-to-object mapping, SRMC mark-ups, split ratios, capacity caps and selected manual exceptions. |
| B4 | Battery behaviour | Optimised without historical bid bands, but subject to $40/MWh charging VOM and $50/MWh discharging VOM (CC-B2), alongside technical restrictions under TC3. The VOM basis and interaction with efficiency require Thomas verification (TH-B7). More realistic bidding remains under investigation. |
| B5 | Wind and solar bidding | Wind and solar bid at negative LGC value, confirmed by Blake. |
| B7 | Victorian low-wind bidding adjustment | An adjustment to bidding during low-wind conditions in Victoria is known to exist. Thomas Little to clarify the mechanism, affected units, calibration and any other material adjustments. |
| B6 | Process governance | Versioned outputs and QA exist; authoritative process, manual changes and forward updating require Tom’s review. |

**Detailed working notes (preserved):**


Current understanding supplied by Blake, pending review. Historical generator bidding is sourced from AEMO MMS via NEMPoint. A versioned pipeline averages ten-band prices by month and quantities by month and half-hour period; maps DUIDs to PLEXOS objects; adjusts prices relative to SRMC and quantities for splits/capacity; and produces PLEXOS price-band and cumulative quantity-band inputs. Special hydro, VIC gas, scarcity and limited-data unit adjustments exist. Processing and manual interventions are not yet fully governed or documented. Thomas Little to clarify the authoritative pipeline, historical reference period, forward updates, manual overrides and QA. The earlier four-band workbook description referred to a different model and must not be treated as current MidTerm practice.

Victorian low-wind bidding: Blake confirmed that an adjustment is applied during low-wind conditions in Victoria. Its precise methodology and any further material adjustments are to be documented by Thomas Little during review; do not infer a specific scarcity mechanism or forward-looking treatment.

Battery market behaviour: confirmed that batteries are currently freely optimised in PLEXOS rather than assigned historical bid bands. More realistic bidding and rebidding behaviour remains an ongoing investigation, not an adopted input methodology.

Wind and solar offer prices: Blake confirmed that wind and solar bid at negative LGC value. The precise value and its maintenance were not reviewed; these details are not required to close the inventory.

Status: Market behaviour and bidding is complete for inventory purposes, as agreed by Blake. Outstanding questions remain for Thomas Little to review, including the historical reference period, authoritative pipeline, forward updating of bid shapes, SRMC mark-up construction, manual interventions, hydro and scarcity bidding treatment, the Victorian low-wind adjustment, other material adjustments and QA/governance. These are not blockers to inventory completeness. No uncertainty treatment or probability has been selected.


## Technical and operating characteristics: complete for inventory purposes

This category records significant physical characteristics, operational restrictions and model simplifications without duplicating generation/storage development, outages, hydro operation, transmission constraints or market bidding. The current PLEXOS forecast uses a linear formulation rather than mixed-integer programming (MIP); consequently, some unit-commitment and mutually exclusive operating restrictions are absent or ineffective. This is a documented modelling limitation, not an agreed proposal to change the optimisation formulation.

| ID | Category | Confirmed current representation and source | Modelling limitations / outstanding considerations |
|---|---|---|---|
| TC1 | Thermal generator operating characteristics | Minimum stable generation (MSL) is sourced from AEMO's ISP. Coal generation has must-run unit settings establishing a floor on units online. Thermal ramp rates, start-up times and costs (including warm/cold starts), and minimum up/down times are not included. The model runs in linear mode without unit commitment. | The date of the last MSL update is unclear; consider whether economic rather than technical MSL would be more appropriate. MSL may not function as intended without unit commitment, although coal must-run settings may partly address this; verify rather than assume. Ramp rates could constrain movement between MSL and higher loading in linear mode, but the reason for their omission is unclear. Representing start-up and minimum up/down restrictions would require MIP/unit commitment with materially longer runtimes; no implementation change agreed. |
| TC2 | Generator efficiency and operating costs | Heat-rate and operating-cost inputs exist. Their material influence on optimisation is not established; historical bid bands largely govern dispatch rather than a forward-looking fuel-price/SRMC bidding model. | Discuss with Thomas Little. Blake's working view is that these inputs have little dispatch influence but can affect outputs such as emissions; this is not yet confirmed. Heat rates are highly simplified in linear mode and understate fuel consumption at lower loading levels. Keep fuel prices and fuel availability in the separate fuel category. |
| TC3 | Battery technical and operating characteristics | Round-trip efficiency is represented. Minimum, maximum and initial state of charge (SOC), initial cycle age by year, and maximum cycles of 1/day, 7/week and 365/year are configured. 'Prevent Simultaneous Charge and Discharge' is switched on. | The simultaneous-charge/discharge prevention setting does not work in linear mode. The effectiveness of other configured cycling restrictions has not been independently verified. Cross-reference S4 for power/energy capacity and S6 for cycle-related degradation of MWh rather than MW; battery economic optimisation/bidding remains under B4. |
| TC4 | Other generator technical restrictions | No additional material wind or solar operating restrictions were identified beyond the existing resource profiles, generation capacity and transmission/constraint representation. Hydro-specific restrictions and storage decomposition are already recorded under H1-H7. | No separate renewable technical workstream is needed at present. Reopen only if a material omission is identified. |

### Cross-cutting limitations and follow-up notes

| Topic | Status / decision |
|---|---|
| Linear versus MIP optimisation | Confirmed linear formulation. No explicit thermal unit commitment, start-up costs/times or minimum up/down times. MIP could represent these features but would substantially increase runtimes; not a current implementation decision. |
| MSL and must-run interaction | Open verification: determine whether AEMO ISP MSL values are current, whether economic MSL merits consideration and whether coal must-run settings adequately preserve an online-unit floor in linear mode. |
| Thermal ramp rates | Confirmed omitted. Reason unknown; potentially representable for ramping between MSL and higher generation without MIP. |
| Heat rates and costs | Open discussion with Thomas Little about actual influence on optimisation and outputs; record simplified part-load fuel consumption as a limitation. |
| Battery operating restrictions | Confirmed SOC, efficiency and cycle-limit settings; simultaneous charging/discharging prevention is ineffective in linear mode. Do not infer that all other configured limits are necessarily effective without verification. |
| Inventory boundary | Physical capacity/degradation: G/S categories; hydro: H; availability: A; renewable resource: W; network curtailment: T; bidding and economic behaviour: B; fuel prices/availability: forthcoming fuel category. No probabilities or uncertainty treatments selected. |

**Inventory decision:** Technical and operating characteristics are complete for inventory purposes. Open questions and limitations do not block closure.


## Fuel availability and costs: complete for inventory purposes

Confirmed current practices and limitations (16 December 2026). The MidTerm model uses historical bidding inputs rather than independent forward fuel-price assumptions to drive dispatch. This category distinguishes physical fuel constraints from prices and cost assumptions, and cross-references bidding and technical characteristics without reopening those inventories.

| ID | Input / assumption | Current representation, decisions and limitations | Status |
|---|---|---|---|
| F1 | Fuel prices and costs | Coal, gas and other fuel prices do not drive the MidTerm model or interact with its historical bidding inputs. Fuel prices are relevant to the separate long-term model. Historical bidding is addressed under B1-B3; do not infer a forward fuel-price/SRMC bidding mechanism from the existence of SRMC mark-ups in the historical bidding preparation. | Confirmed: not an independent MidTerm dispatch driver |
| F2 | Gas fuel availability: zonal GPG limits | Daily limits in TJ of fuel consumption apply to all gas generation included within each zone. Limits were adopted and augmented from AEMO ISP inputs. The ISP rolling-reference-year representation was converted to a single reference year using a comparison with the 2025 Gas Infrastructure Options trace files, which were available for a single reference year but represented a different scenario. PLEXOS consumes the resulting adjusted daily zonal fuel-consumption limits, not the comparison traces as independent constraints. | Confirmed current constraint; conversion limitation and maintenance gap recorded |
| F3 | Coal fuel availability | Coal fuel availability is unconstrained in the model; no explicit coal stockpile, supply or fuel-consumption restriction is represented. Generator availability and outages remain separately inventoried under A1-A4. | Confirmed |
| F4 | Fuel consumption and efficiency | Heat rates and operating-cost properties exist in PLEXOS and are already inventoried under TC2. Their influence on optimisation and outputs is not fully verified; linear optimisation simplifies heat rates, particularly at low loading. Do not duplicate TC2 or assume fuel-price-driven dispatch. | Cross-reference TC2; existing verification question retained |

### Gas-limit sourcing, maintenance and dependencies

| Topic | Established position / limitation |
|---|---|
| Underlying source | AEMO ISP zonal GPG fuel-consumption limits, subsequently adjusted internally. |
| Reference-year conversion | Rolling reference year to single reference year, informed by comparison with the 2025 Gas Infrastructure Options traces. Those traces relate to a different scenario; the conversion is therefore a documented source/methodology limitation rather than a direct single-scenario AEMO series. |
| Input actually consumed | Adjusted daily zonal gas fuel-consumption limits (TJ/day), applied across gas generation included in each zone. |
| Maintenance | Limits were implemented only recently. New AEMO information would require manual review and update; no established update process exists. This is a governance gap, not evidence that the current limits are wrong. |
| Interactions and boundaries | Zonal gas consumption limits are distinct from unit availability/outages (A), generator efficiency (TC2), historical bid-band construction (B) and transmission/REZ constraints (T). Avoid double-counting these restrictions. |
| Remaining verification | The actual optimisation/reporting influence of heat-rate and operating-cost properties remains a TC2 question for Thomas Little. The GPG reference-year conversion and future manual review should remain documented; neither blocks inventory closure. |

**Inventory decision:** Fuel availability and costs are complete for inventory purposes as agreed on 16 December 2026. No probabilities, uncertainty treatments, technical changes or automation are agreed. Market settings is the next unreviewed category.


## Market settings: complete for inventory purposes

Reviewed and agreed on 16 December 2026. The MidTerm model is an energy-only optimisation with NEM price boundaries, an internal unserved-energy penalty, and no explicit operating reserve requirements or exceptional market interventions. This inventory records settings actually represented in PLEXOS separately from underlying market rules and excluded mechanisms.

| ID | Category | Current representation and assumptions | Status |
|---|---|---|---|
| M1 | Market price boundaries | NEM market price boundaries are enforced. The model's VoLL setting effectively serves as the market price cap (MPC); the configured MPC is out of date. The model does not currently reach the MPC, so this is not presently affecting forecast outcomes, but it should be corrected. The market floor is enforced; its currency/version has not been independently verified. | Confirmed current representation; MPC maintenance action |
| M2 | Unserved energy and internal VoLL | A separate, substantially higher 'internal VoLL' setting influences optimisation to discourage unserved energy (USE) more strongly than the market-facing MPC/VoLL. USE is not expected in a MidTerm forecast of this nature. The two settings serve different purposes and must not be conflated. | Confirmed; optimisation assumption |
| M3 | Operating reserve requirements | No explicit operating reserve requirements are represented. | Confirmed modelling limitation |
| M4 | Ancillary services | Energy-only model; FCAS is not co-optimised with energy. Any energy-dispatch or opportunity-cost interactions with ancillary services are therefore not explicitly represented. Downstream battery revenue modelling remains outside this inventory. | Confirmed modelling limitation |
| M5 | Market interventions and future rule changes | Administered pricing, reliability interventions/directions and other exceptional market arrangements are not explicitly modelled. No independent representation of forward market-rule changes has been identified; the effect of future changes has not been separately assessed. | Confirmed exclusion for interventions; forward changes not independently assessed |

### Market-settings decisions and follow-up

| Topic | Status / decision |
|---|---|
| Market-facing versus internal VoLL | Keep the effective MPC/VoLL price boundary distinct from the higher internal VoLL penalty that discourages USE. Do not interpret the internal penalty as a NEM market price cap. |
| MPC currency | Outdated MPC should be corrected in a future routine model update. Current runs do not hit MPC, so it is a maintenance issue rather than a demonstrated material forecast driver. No replacement value or implementation has been selected here. |
| Scarcity and reserves | No explicit operating reserves; USE is not expected. Document the modelling boundary without inferring that scarcity mechanisms are fully represented. |
| Ancillary services and interventions | FCAS co-optimisation and exceptional interventions are outside current MidTerm model representation. Record as limitations rather than unresolved inventory blockers. |
| Cross-category dependencies | Historical bids and generator/battery market behaviour remain under B; generator availability and outages under A; technical operating characteristics under TC; transmission constraints under T. Avoid double-counting these as market-wide settings. |
| Further inventory work | No further market-setting input identified as necessary for category closure. Revisit only if the cross-category completeness review identifies a material omission. |

**Inventory decision:** Market settings are complete for inventory purposes as agreed on 16 December 2026. All 11 identified categories have now been closed for inventory purposes, including Demand and Weather as agreed on 16 December 2026. Cross-category completeness review remains in progress before any probability design, uncertainty treatment or workbook changes.


## Inventory progress and continuation

- Demand: complete for inventory purposes; demand-construction limitations retained.
- Weather and renewable resources: complete for inventory purposes; hydro/weather linkage gap retained.
- Hydro: complete for inventory purposes, with detailed modelling limitations retained.
- Generation development: complete for inventory purposes.
- Storage development: complete for inventory purposes.
Transmission and constraints: complete for inventory purposes; augmentation-related constraint adjustments, RHS proxies, overlaps and outages remain documented limitations.

Generator availability and outages: complete for inventory purposes. Market behaviour and bidding: complete for inventory purposes, with Thomas Little review points retained. Technical and operating characteristics: complete for inventory purposes, with linear-model limitations and Thomas Little follow-up retained. Fuel availability and costs: complete for inventory purposes, with GPG conversion and manual maintenance limitations recorded. Market settings: complete for inventory purposes, with outdated MPC, internal VoLL, energy-only operation and exclusions documented.


## Working document rules

This document is the inventory checkpoint, not the final uncertainty methodology. Preserve previous decisions and clearly distinguish confirmed current modelling practice, proposals, limitations and unresolved questions. After each category is agreed complete, update the Markdown working checkpoint and verify the save. The earlier live Word document is retained as a historical reference. Do not assign probabilities or design technical implementation. Atom/Bruton remains outside current scope. Do not modify the existing methodology workbook until inventory agreement.

Live editing verification (15 December 2026): This checkpoint was successfully opened for an in-place editing test. This administrative note does not change any inventory decisions or modelling assumptions.



### Cross-category completeness review: decisions and working findings (16 December 2026)

The eleven existing input categories are complete **for inventory purposes only**. This does not mean the cross-category completeness review is finished, that modelling limitations have been resolved, or that uncertainty treatments have been agreed. Preserve all earlier decisions unless specifically corrected below. The review has covered model-wide assumptions, Demand, Weather, weather/hydro consistency, and generation/storage/transmission development. **Subsequent cross-category review completed provisionally; see the appended consolidation and final completeness assessment.**

#### Demand closure and input construction

| ID | Finding / decision | Classification |
|---|---|---|
| DC-1 | AEMO underlying demand traces already reflect AEMO's projections. Akaysha removes or adjusts selected embedded components and applies its own assumptions; resulting annual energy can differ from AEMO. The final adjusted demand trace, not each underlying projection, is the PLEXOS demand input. | Confirmed practice |
| DC-2 | Removal of embedded data-centre demand has been approximate; a more formal method is under development. | Input-construction limitation; not inventory blocker |
| DC-3 | BTM battery component adjustment has also been approximate; substantial methodological work remains. The separate fixed-profile BTM representation is already recorded under D3. | Input-construction and modelling limitation; not inventory blocker |
| DC-4 | Do not reopen detailed demand reconciliation or annual-energy checking in the inventory review. Demand D1-D7 are complete for inventory purposes; revisit methodology later. | Agreed scope/closure decision |

#### Weather, renewable resources and hydro correction

| ID | Finding / decision | Classification |
|---|---|---|
| WD1 | AEMO unitary wind and solar generation traces are scaled by plant capacity. Where no plant-specific trace exists, a nearby trace or generic REZ trace is substituted. This may not capture plant-specific resource patterns. | Confirmed practice; proxy-profile limitation |
| WD2 | Demand, wind and solar weather-year scenarios (e.g. Demand 2017, Wind 2017, Solar 2017) are selected separately and manually. There is no parent scenario linking their selection; the team does not deliberately mix years. | Confirmed practice; configuration/maintenance consideration |
| WD3 | **Correction to W1, W4, H3 and earlier hydro notes:** AEMO-sourced hydro inflows are **fixed** and are **not varied by selected weather year**. This is a material modelling gap, not merely an unanswered question. Earlier statements claiming coincidence with demand/wind/solar are superseded. | Confirmed material modelling gap |
| WD4 | Consequently weather-year consistency is maintained intentionally for demand, wind and solar, but **not** for hydro inflows. Do not assume joint hydrological/weather outcomes are represented. | Cross-category dependency limitation |
| WD5 | Number of historical weather years actually run, their selection, and any central/reference-year aggregation remain to be confirmed with Thomas Little. The governance draft's proposed 16-year scheme is not evidence of current implementation. | Open question for Thomas; not inventory blocker |
| WD6 | Weather and renewable resources W1-W4 are complete for inventory purposes with WD3 retained as a material gap. Hydro remains complete for inventory purposes; do not reopen the category solely because of the correction. | Agreed closure decision |

#### Model-wide assumptions and configuration (cross-cutting section, not a new input category)

| ID | Finding / question | Classification |
|---|---|---|
| MW1 | Current medium-term chronology uses **Partial**, with **3 blocks**. Blake considers this extremely coarse and inferior to the available Fitted or Sampled alternatives. The relative suitability of alternatives has not been evaluated here. | Confirmed setting; material modelling limitation |
| MW2 | Longer-term storage targets or shadow prices are passed from MT to ST. ST steps are linked sequentially, with the end state of one becoming the initial state of the next. The exact active decomposition choice and hydro-specific penalty settings remain unverified as recorded under H5-H6. | Confirmed general linkage; exact method open |
| MW3 | The model can solve forecast years continuously or separately; the current default is unknown. Ask Thomas Little whether states, including storage, carry across forecast-year boundaries. | Open configuration question |
| MW4 | Ask Thomas how many outage patterns are run and the rationale for that number. | Open configuration question |
| MW5 | A fixed random number seed appears not to be set. Ask Thomas whether this was intentional and whether otherwise identical model runs can produce different outage realisations and outputs. Do not treat the absence of a seed as independently verified. | Open reproducibility question |
| MW6 | No other material model-wide configuration choices were identified by Blake. Retain a small cross-cutting section rather than inventing a twelfth input category or cataloguing solver properties. | Agreed inventory scope |

#### Generation, storage and transmission development dependency

| ID | Finding / decision | Classification |
|---|---|---|
| GD-T1 | Generation and storage commissioning dates are **not systematically reconciled** against dependent transmission augmentation dates. | Confirmed cross-category dependency / process limitation |
| GD-T2 | Once a project is added, its economics and curtailment are generally not reassessed to judge continued commercial viability. | Confirmed practice |
| GD-T3 | Simplified regional network and constraint representation may not capture local restrictions affecting individual projects even where CODs are correctly represented; see T1-T4. | Existing modelling limitation |
| GD-T4 | Akaysha does not intend to make independent calls on committed projects' likelihood of proceeding based on public information or introduce a further commercial-viability test. Preserve the established financial-close inclusion criterion in G2/S2. | Agreed scope decision |
| GD-T5 | Project-entry timing sensitivities may be considered at a later methodology stage, without adjudicating individual projects' viability. No sensitivity design is agreed now. | Future consideration only |
| GD-T6 | G, S and T categories remain complete for inventory purposes. Lack of systematic reconciliation is not a missing input. | Agreed closure decision |

#### Cross-category review status and continuation

| Review topic | Status / next action |
|---|---|
| Model-wide assumptions | Reviewed provisionally; MW1-MW6 retained, Thomas questions open. |
| Demand | Closed for inventory; detailed methodology deliberately deferred. |
| Weather and renewable resources | Closed for inventory; fixed hydro inflows explicitly recorded as material gap. |
| Weather / demand / renewable / hydro dependency | Reviewed; manual matching for demand/wind/solar, hydro fixed. |
| Generation / storage / transmission development | Reviewed; dependencies and limitations documented without reopening categories. |
| **Generator availability / historical bidding** | Reviewed; three technical questions retained for Thomas Little. See appended consolidation. |
| Other cross-category dependencies | Reviewed provisionally; significant findings consolidated below. |
| Outstanding questions and maintenance | Final pass still needed to distinguish inventory blockers, model limitations and update-process weaknesses without duplicating governance. |
| Overall inventory | All 11 categories individually closed; cross-category review provisionally complete, pending Blake’s final sign-off. |

**Continuation rules:** Read this entire checkpoint before further discussion. Preserve earlier substantive material and decisions; treat the 16 December corrections above as superseding contradictory historical wording. Continue collaboratively with a small number of focused questions. Do not assign probabilities, design uncertainty treatments, prescribe implementation, modify the methodology workbook or include Atom/Bruton. Update this Markdown as further decisions are agreed.


### Cross-category review consolidation and completeness assessment (16 December 2026, later discussion)

**Status (updated following final completeness review):** All eleven domains and the cross-category inventory review are complete for inventory purposes, subject to the documented technical verification work after closure. No additional material input category has been identified from the discussion and document-level review. This is **not** validation of the model, resolution of outstanding questions, or approval of an uncertainty methodology. Blake agreed the five targeted documentation corrections on 16 December 2026; this copy records inventory closure for its defined purpose.

This section supplements existing domain entries; where an earlier statement conflicts with a later confirmation, the later confirmation below takes precedence. Do not remove the earlier working evidence or silently convert an unresolved point into a confirmed fact.

#### Confirmed additional findings and cross-references

| ID | Domains | Confirmed current practice | Classification / implication |
|---|---|---|---|
| CC-A1 | Generation/storage development × availability | New generators and batteries inherit maintenance and forced-outage assumptions from an equivalent existing technology object, thereby inheriting AEMO-based assumptions. | Confirmed current approach; project-specific reliability may differ, but materiality not established. Cross-reference G4, S4, A4. |
| CC-A2 | Availability × weather | Generator outage probabilities and maintenance assumptions are not changed with the selected weather reference year. | Confirmed absence of weather-conditioned outage assumptions; possible dependency limitation, not a demonstrated forecast error. |
| CC-A3 | Availability × technical characteristics | Simulated forced outages include partial as well as full outages. MTPASA ratings also represent capacity deratings to the extent included in the AEMO inputs. | Clarifies A1-A2 and TC: do not interpret the earlier 'MTPASA-only partial deratings' wording as excluding partial simulated forced outages. |
| CC-T1 | Transmission × outages | Planned outage constraint-set incorporation is being explored, but is challenging without detailed network topology. The model uses selected proxy constraints, interconnector limits and REZ/group REZ limits. | Reaffirms T1-T5; no new network workstream. |
| CC-B1 | Market behaviour × weather | Blake knows of an explicit Victorian low-wind gas bidding adjustment; no other demand-, congestion-, fuel-scarcity- or weather-conditioned bidding adjustments were confirmed by Blake. | Current understanding only, not a definitive audit of the bidding pipeline; reconcile earlier working notes about hydro/scarcity/manual exceptions with Thomas. |
| CC-B2 | Market behaviour × storage | Existing and newly commissioned BESS are treated the same and optimised without historical bid bands. Current settings include $40/MWh charging VOM and $50/MWh discharging VOM. | Confirmed settings, qualifying the earlier shorthand 'freely optimised'. The simple $90/MWh combined cost is **not** a universal break-even spread: efficiency losses and the precise charging/discharging VOM bases matter. Thomas to clarify rationale and implementation. |
| CC-B3 | Market behaviour × renewables | All existing and new wind and solar generators bid at the negative value of their LGCs. | Confirmed; cross-reference B5. |
| CC-F1 | Fuel × bidding | Zonal daily gas fuel-consumption limits do not adjust gas bid inputs and have not been observed to bind in the medium-term horizon. | Confirmed observed current outcome; if binding in future, scarcity-price effects warrant reconsideration. Cross-reference F2. |
| CC-TC1 | Technical characteristics × development | New generators and batteries generally inherit technical operating properties from equivalent existing technology objects. Battery MW and MWh capacities are project-specific. | Confirmed general approach; S4 remains authoritative for battery duration and capacity. |
| CC-TC2 | Thermal development × technical characteristics | Few new thermal generators are expected; for such projects, additional research or AEMO assumptions would be used as appropriate. | Low-priority issue, no new workstream. |
| CC-TC3 | Technical characteristics × weather | No additional weather-dependent capability adjustment is made beyond thermal MTPASA rating inputs and effects embedded in AEMO renewable traces (including temperature derating and wind cut-outs). | Confirmed representation; thermal weather-year correlation may be incomplete. |
| CC-TC4 | Thermal efficiency × fuel | A simple heat rate is used in the current linear model, rather than an output-dependent part-load heat-rate curve. | Confirmed modelling simplification; cross-reference TC2 and F4. |

**Already inventoried, not new questions:** S6 documents cycle-based BESS degradation reducing MWh but not MW; TC3 documents round-trip efficiency and SOC/cycling settings, but does not establish whether efficiency values are inherited or project-specific. T5 already documents planned transmission outages. TC1 already documents omitted thermal ramp rates. These are not reasons to reopen the inventory.

#### Consolidated Thomas Little questions (new from this review)

| ID | Topic | Question / verification required | Status |
|---|---|---|---|
| TH-B1 | Bid quantity normalisation | Does the authoritative current bidding pipeline use capacity-normalised historical bid quantities, or retain raw MW? Newer tooling contains normalisation, but its production use is unverified. | Open for Thomas |
| TH-B2 | Bids × availability | How do historical bid quantities interact with MTPASA caps and simulated full/partial outages in PLEXOS? Is there any effective double-counting of unavailable capacity? | Open for Thomas; risk unverified |
| TH-B3 | Historical outage contamination | Are historically availability-restricted periods filtered or normalised when historical bid quantities are constructed? | Open for Thomas |
| TH-B4 | Future generation mix | Are historical bid patterns adjusted as wind, solar and battery capacity changes, or are shapes carried forward unchanged? | Open for Thomas |
| TH-B5 | Coal retirement | On retirement, is a coal unit's bid representation simply removed, or are remaining generators' bids adjusted? | Open for Thomas |
| TH-B6 | Exceptions and low-wind adjustment | Explain the Victorian low-wind gas adjustment (units, method and calibration), and reconcile the earlier pipeline notes referring to hydro, scarcity and manual exceptions with Blake's understanding that this is the only explicit behavioural adjustment. | Open for Thomas |
| TH-B7 | BESS VOM | Explain the $40/MWh charging and $50/MWh discharging VOM values, their units/bases, treatment in optimisation and interaction with round-trip efficiency. | Open for Thomas |

These questions supplement, rather than replace, the pre-existing Thomas questions under B, H, TC and MW. None is an inventory-completeness blocker.

#### Final cross-category completeness check

| Check | Assessment |
|---|---|
| Significant input domains | Eleven identified domains remain covered; no new significant domain identified in this review. |
| Underlying assumptions versus consumed PLEXOS inputs | Explicit in demand, weather, fuel, bidding and transmission inventories; retain those distinctions. |
| Correlated inputs / shared drivers | Weather-year matching across demand/wind/solar, fixed hydro inflows, weather-independent outages, project commissioning versus transmission, and bidding versus availability are documented. |
| Double counting / overlap | Demand component reconciliation, overlapping REZ/MMS constraints and historical bid quantities versus outage restrictions are recorded; last item remains unverified. |
| Confirmed versus uncertain | Confirmed practices, possible limitations and questions for Thomas are explicitly separated. Do not assert materiality without evidence. |
| Process and maintenance gaps | Existing notes cover static fleet maintenance, project-data governance, gas-limit updates, network RHS proxies, bidding pipeline governance and outdated MPC. These are not missing input domains. |
| Inventory closure | Closed for inventory purposes after final completeness review and five agreed minor corrections on 16 December 2026. Technical verification remains outstanding and does not block inventory closure. |

**Next phase, after Thomas technical follow-up:** collaboratively develop a conceptual uncertainty classification for significant inputs, distinguishing fixed assumptions, uncertain parameters, correlated drivers, evidence and materiality. No probability assignments, scenario design, automation or methodology-workbook edits have been agreed. Atom/Bruton remains parked.


## Final inventory closure decision — 16 December 2026

**Decision:** Blake agreed the five targeted documentation corrections arising from the final completeness review. All eleven input domains and material cross-category assumptions are sufficiently inventoried for the defined purpose. No material missing input category was identified. Inventory phase **closed for inventory purposes**; this does not validate model inputs or resolve modelling limitations.

| Correction | References | Final disposition |
|---|---|---|
| EC1 | A1-A2, CC-A3 | Clarified MTPASA scheduled deratings versus separately simulated partial/full forced outages. |
| EC2 | B2, TH-B1/TH-B3 | Qualified capacity normalisation in newer tooling; production use unverified. |
| EC3 | B4, CC-B2, TC3, TH-B7 | Cross-referenced confirmed BESS charging/discharging VOM and retained verification of its optimisation basis. |
| EC4 | H6, MW2 | Distinguished confirmed MT-to-ST storage guidance and sequential ST continuity from unverified decomposition method/penalties. |
| EC5 | Opening status, domain status, hydro historical close-out, final assessment | Updated authoritative closure status while preserving the original historical findings and questions. |

**Chronology:** Earlier provisional or continuation statements elsewhere in this checkpoint are retained as historical records and are superseded by this closure decision. In particular, hydro inflows remain fixed across weather years (WD3-WD4), and the earlier hydro/weather linkage assertion is superseded.

**Outstanding follow-up:** Thomas Little to verify production bidding and availability interactions, chronology and storage configuration, outage-pattern/reproducibility settings, BESS VOM, technical cost/operating settings, and weather-year implementation. These are recorded unknowns, not inventory-closure blockers. Do not change the methodology workbook or governance document as part of this closure. No probabilities, scenario design, automation or PLEXOS model modifications are approved here.
