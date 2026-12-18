# MidTerm Inputs Inventory: Technical Clarification Addendum

Append to the closed inventory after the final closure decision. Existing inventory content is unchanged.


## Final inventory closure and five documentation corrections — 16 December 2026

**Decision:** Blake agreed to close the inventory as complete for its intended purpose. No material input domain was missing. This closure does not validate the model, individual input values, or modelling limitations. Earlier provisional status language is historical and superseded by this decision.

| Correction | References | Recorded action |
|---|---|---|
| EC1 | A1-A2, CC-A3 | Distinguish MTPASA capacity deratings from separately simulated partial/full forced outages. |
| EC2 | B2, TH-B1/TH-B3 | Qualify capacity processing in newer bidding tooling and do not assume production use. |
| EC3 | B4, CC-B2 | Cross-reference BESS charging and discharging VOM. |
| EC4 | H6, MW2 | Separate confirmed MT-to-ST guidance from exact hydro decomposition settings. |
| EC5 | Status and historical close-out notes | Record final closure while preserving historical reasoning. |

## Post-closure technical clarifications — Thomas Little responses and Blake's pipeline investigation, 16 December 2026

**Evidence and authority:** TB entries below record (a) Thomas's direct answers, (b) Blake's direct observations from the PLEXOS model, and (c) Blake's reported investigation of notebooks, scripts and saved outputs. The third group is *not* independently verified against the live production model in this document. A script containing an adjustment does not prove it is executed in production. These entries supplement rather than erase historical B, H, A, TC, F, WD and MW entries and TH questions. The inventory remains closed for completeness purposes.

### Thomas's direct responses and Blake's model observations

| ID | Original references | Finding | Evidence/status and implication |
|---|---|---|---|
| TB1 | B6-B7, TH-B6 | Thomas says the Victorian low-wind gas bidding adjustment is the only current adjustment he identifies; other adjustments have been experimented with. | Thomas response. Potential tension with adjustments implemented in investigated scripts (TB4); production execution unverified. |
| TB2 | MW3 | Multi-year runs are continuous when configured as multi-year runs. | Thomas response. This does not by itself verify every storage interannual boundary condition. |
| TB3 | MW4-MW5 | One outage pattern is used, set to pattern 0, which is randomly generated each run. Two otherwise identical runs can have different forced-outage realisations; this is deliberate and permits sensitivity to coal outages for a fixed weather year such as r2019. | Thomas response. Reproducibility requires recording the realised outage pattern or controlling seeds when comparability is required; this is a future consideration, not an agreed implementation change. |
| TB4a | WD5 | Ten weather reference years are used; Thomas says they were selected from experience for interesting periods and deviations. | Thomas response; selection is judgement-based, not established as statistically representative. |
| TB5a | F1, F4, TC2, B2 | Thomas says historical bidding, with adjustments, drives bidding; fuel costs are assumed to be reflected in historical bids rather than independently determining bid behaviour. | Thomas response. Distinguish PLEXOS properties from the historical-bid construction: the investigated script subtracts SRMC to create mark-ups, so exact handling of SRMC within PLEXOS still merits pipeline confirmation. |
| TB9 | H5-H6, MW2 | Blake inspected the model: some hydro objects use Targets and others Shadow Prices for MT-to-ST decomposition; most use Recycle end effects. | Direct model observation. Exact object-level methods, end-effects parameters, penalties and any annual target implications have not been transcribed. |
| TB10 | B4, CC-B2, TH-B7 | The $40/MWh BESS charging and $50/MWh discharging VOM values were not deliberately calibrated; they were adopted for testing. Their optimisation effect and interaction with efficiency remain an open exploration. | Blake's explanation. Do not present the combined $90/MWh as a verified all-in break-even spread. |
| TB11 | TC3 | Thomas reports broader battery-model problems that are not resolved by adjusting cycle limits; he intends to investigate in January. Blake will independently check daily/weekly/annual cycle-limit effectiveness. | Known modelling limitation; no claim that any particular cycle limit is ineffective has been verified. |
| TB12 | TC1 | Blake will investigate MSL, must-run and ramp-rate omissions in linear optimisation. | Open technical verification, not a new inventory category. |

### Historical bidding pipeline investigation (Blake's reported code and saved-output inspection)

| ID | Original references | Observation from investigated files | Verification boundary / consequence |
|---|---|---|---|
| BP1 | B1-B3, TH-B1 | Two parallel pipelines exist: a full-fleet pipeline in `PLEXOS MidTerm Mark-Up` (`Create MidTerm PLEXOS Bids.ipynb`, mapping notebooks including `v1.39` and `DUID PLEXOS Mapping UPDATED.ipynb`, and `helper_functions.py`); and a separately designed per-category tool in `Understanding Bidding/02 Integrating into PLEXOS`. | Blake treated the full-fleet pipeline as current for the investigation, **not confirmed as the authoritative production pipeline**. |
| BP2 | B1-B2 | Full-fleet quantity input uses CY2025, 1 Jan 2025 to 1 Jan 2026, from `mms.bidperoffer_d` via NEMPoint; all 12 months appear in the saved output. Prices in the latest notebook use 1 Jul–1 Nov 2026; the v1.39 copy uses Jul–Aug 2026. Other months copy each DUID's mean of available months. | Different quantity and price reference windows may encode different market conditions. Notebook version and production deployment must be confirmed. |
| BP3 | B2, TH-B1 | `BANDAVAIL1–10` 5-minute values are averaged to half-hours, then Month × Period (48) by DUID; mapping uses Ratio and static Max Capacity. Quantities are trimmed from band 10 down, cumulated and expanded daily (29 February dropped); nine bands are explicitly written, with band 10 implicit. | This describes the inspected full-fleet code, not necessarily production. Mapping capacity dated 12 Jun 2026 is static. |
| BP4 | B2-B3, F1 | `PRICEBAND1–10` is averaged monthly by DUID; SRMC is subtracted to yield mark-ups over SRMC. v1.39 replicates a 2025 quantity profile through 2026–2029. | Need to reconcile the script's SRMC subtraction with Thomas's statement that fuel costs do not independently influence bidding and verify actual PLEXOS bid/markup interpretation. |
| BP5 | B3, B6-B7, TH-B6 | Investigated hard-coded functions include `move_capacity_to_SRMC` (non-baseload thermal), `adjust_hydro_bidding` (fixed hydro price points), `move_gas_bidding` (about 30% of gas to band 10), `adjust_coal_bidding` (coal offers above $1,000 moved to bands at/below $500), and manual HUNTER1/2 handling due to thin data. | Presence in code **does not establish current production execution**; conflicts in appearance, not yet proven in practice, with Thomas's 'only Victorian low-wind' response. |
| BP6 | B7, TH-B6 | `adjust_gas_for_wind` moves 50% of Victorian gas to approximately $75 but writes a separate `vic_gas_adjusted.csv`; `adjust_SA_generators_for_wind` is defined but not called in `run_adjustment_functions`. Scarcity analysis (04) and bid classifier (05) are not wired into this investigated pipeline. | Whether the Victorian output file is actually consumed by PLEXOS is unverified. |
| BP7 | B2, CC-A3, TH-B1-TH-B3 | Full-fleet quantities are trimmed to static mapping Max Capacity, **not availability-normalised**. `MAXAVAIL` and `PASAAVAILABILITY` are queried but unused; MAXAVAIL clipping is commented out in notebook cell 10. The separate category tool expresses quantities as percentages of capacity; an experimental NSW black-coal classifier filters/scales using MAXAVAIL but does not feed PLEXOS. | Do not conflate static-capacity trimming, category-tool percentage normalisation and outage-availability normalisation. |
| BP8 | A1-A3, B2, CC-A3, TH-B2 | In saved CY2025 v1.39 averages, coal summed ladders are generally 100–112% of mapping capacity; no coal unit has a month below 95%. Only one of 171 DUIDs (BOLIVPS1, 80.5%) dips below 90% in any month. MTPASA is not referenced in the investigated bid pipeline. | Supports *no obvious historical outage double-counting through average bid MW*, but does not prove absence at 5-minute level or in the live model. MTPASA and forced outages remain separate PLEXOS treatments. |
| BP9 | B2-B3 | Millmerran MPP_1/2 saved ladders sum to approximately 400% of the mapped 426 MW capacity. Highest-band-first trimming retains lower-priced bands and may make offers artificially cheap; similar effects may occur for other oversubscribed units. | **Specific potential data-processing issue requiring validation**, not a confirmed production price bias. Check mapping, raw offers and resulting production ladders. |
| BP10 | B3, G3, S3, TH-B4-TH-B5 | Full-fleet mapping contains 14 thermal/hydro categories, no wind/solar/BESS historical bands; one historical quantity profile is reused in future years. No explicit coal-retirement or generation-mix adjustment is implemented in inspected scripts. | Model object in/out dates may determine bid applicability, but this was not checked. No conclusion about live PLEXOS model beyond investigated code. |

### Status of outstanding technical questions after these clarifications

| References | Disposition |
|---|---|
| MW3 | Thomas answered multi-year runs are continuous; detailed boundary-state treatment not separately checked. |
| MW4-MW5 | Thomas answered one random outage pattern (pattern 0), deliberately different between repeated runs. |
| WD5 | Thomas answered ten judgement-selected weather reference years; representativeness not established. |
| F4/TC2 | Historical bids drive bidding per Thomas; SRMC/mark-up processing and exact PLEXOS cost interactions need confirmation where material. |
| H5-H6/MW2 | Mixed Targets/Shadow Prices and predominantly Recycle confirmed by Blake; object-level details remain to be documented. |
| CC-B2/TH-B7 | VOM values confirmed as testing assumptions; optimisation effects remain unverified. |
| TC1/TC3 | Blake to investigate thermal restrictions and battery cycle-limit effectiveness; Thomas acknowledges broader battery issues. |
| TH-B1-TH-B6/B1-B7 | Blake's pipeline inspection substantially narrows questions, but authoritative production pipeline, executed adjustments and bid-ladder anomaly remain unverified. |

**Focused follow-up, not a new inventory review:** (1) identify production bidding pipeline and executed adjustments; (2) validate Millmerran and other oversubscribed bid ladders against raw MMS and actual PLEXOS input; (3) capture object-level hydro decomposition/end-effects configuration if useful; (4) test thermal MSL/must-run and battery cycling behaviour. These are technical investigations, not prerequisites for retaining inventory closure. No uncertainty probabilities, scenarios, model changes or methodology workbook changes are approved by this record.


## Correction note: Low / Central / High cases — 17 December 2026

**Source and status:** Blake Kirby's direct statements on 17 December 2026, made while reviewing the v1.57 summary results dashboard. Confirmed practice as reported by Blake; not independently verified against the model. Earlier text above is unchanged; this note supplements and, where stated, corrects it.

| ID | Original references | Correction / clarification | Implication |
|---|---|---|---|
| CN1 | A3, CC-A3 | The existing Low, Central and High cases are **not only coal forced-outage-rate cases**. Each case varies coal outage *rates* (the probability of outages), **and also data centre load and bidding**, together. They are not different outage patterns drawn from the same distribution. A3's wording, which mentions only forced outage rates, is incomplete. | The cases are bundled scenarios, so differences in results between them cannot be attributed to any single input. Blake believes data centre load is the most likely largest driver; this is a belief, not a verified result. |
| CN2 | A3, TB3 | The Low/Central/High set-up is the older scenario-based approach that the project intends to move away from, towards a stochastic forecast. | The cases are a legacy structure, not an agreed uncertainty treatment. No probabilities attach to them. |
| CN3 | TB3, MW4-MW5 | Only one unfixed outage pattern is used at present (confirms TB3). | Same weather year and case can give different results through outage randomness alone. |
| CN4 | W1, WD2, WD5 | A single run uses the same weather reference year for all three forecast years. Ten weather reference years is the standard approach (confirms TB4a). The v1.57 dashboard shows more than ten years across its cases because that run set may not be final. Whether to sample combinations of weather years across the three years is an **open point for discussion**, not a decision. | Dashboard run lists should not be read as the standard set of weather years. |

**Not changed by this note:** the inventory (closed), any other addendum entry, the methodology workbook, governance, or the PLEXOS model. No probabilities, scenarios or sampling designs are approved by this note.
