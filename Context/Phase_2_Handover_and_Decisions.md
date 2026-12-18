# Akaysha MidTerm Inputs & Uncertainty Framework
## Phase 2 handover and decision record
**Prepared:** 17 December 2026  
**Status:** Migration checkpoint; Phase 2A proposals not approved

## Purpose and scope
Develop a defensible, practical, maintainable probabilistic forecast of NEM electricity prices, eventually informing BESS revenue distributions. The medium-term PLEXOS model has an approximately three-year horizon and includes known projects, not generic economic build. Current focus is conceptual uncertainty classification, not probability assignment, scenarios, sampling, automation or downstream Atom/Bruton revenue modelling.

## Source hierarchy
1. **MidTerm Inputs Inventory & Decisions** (final closed version, 16 December 2026) is authoritative for established model practices, decisions and limitations.
2. **MidTerm Inventory Technical Clarification Addendum, 16 December 2026** supplements and where appropriate corrects the inventory; later explicit corrections prevail.
3. **MidTerm Project Context.docx** records objectives and collaboration preferences.
4. **PLEXOS_Input_Uncertainty_Methodology_Working_Template.xlsx** is an initial, not agreed, structure.
5. **Medium term PLEXOS forecast - Governance v0.2.docx** is broader process context, not a superseding decision record.
Read the actual files. This handover is a navigation aid, not a replacement for the full inventory.

## Established project decisions
- Phase 1 input inventory is formally closed. Eleven domains: demand; weather and renewables; hydro; generation development; storage development; transmission and constraints; availability and outages; bidding and market behaviour; technical characteristics; fuel; market settings. Cross-category dependencies and model-wide configuration are also covered. Do not reopen completeness absent a material omission.
- The objective is a distribution of plausible price outcomes and understanding of drivers, ultimately BESS revenue; separate physical/market uncertainty from model limitations.
- AEMO forecasts and data are the baseline for many inputs, selectively replaced or supplemented by Akaysha analysis and project information.
- Generation and storage development assumptions focus on known committed projects; do not independently re-test commercial viability of each committed project. Commissioning and transmission dependencies are not systematically reconciled.
- Model uses a linear PLEXOS formulation without unit commitment; do not invent start-up or minimum up/down time representation. Ramp rates are currently omitted.
- Historical generator bidding is central. Wind and solar bid at negative LGC value. Known Victorian low-wind bidding adjustment exists; other adjustments and production pipeline require verification against the addendum.
- Battery dispatch is optimised in PLEXOS, not represented as strategic participant bidding. Charging and discharging VOM values are $40/MWh and $50/MWh, adopted for testing; rationale and interactions remain under investigation.
- Demand/wind/solar reference years are manually coordinated; hydro inflows remain fixed across weather years, a known gap. The addendum reports ten selected weather reference years, not the 16 proposed in an older governance draft.
- Transmission representation is simplified, with regional topology, some REZ limits and historical constraint proxies. Adjusting historical constraints for future augmentations and planned outages remains challenging.
- Outstanding technical work, especially bidding pipeline, battery optimisation and thermal operation, proceeds separately and does not block conceptual methodology.

## Phase 2A: proposals discussed but NOT agreed
**Proposed source classification:** (A) future market conditions (coal closures, demand, weather, commissioning); (B) participant/market behaviour (generator bids and adaptation); (C) model representation and configuration (simplified network, hydro linkage, battery optimisation). These may overlap; allow a primary category and secondary issue.

**Proposed treatment classification:** fixed assumption; probabilistic candidate; sensitivity/stress test; model limitation/improvement; excluded/deferred. These are *treatments*, not sources of uncertainty. A fixed assumption need not be certain, and a probabilistic candidate is not approved for inclusion.

**Cross-cutting attributes:** uncertainty mechanism (including natural variability versus estimation uncertainty), dependencies, potential price materiality, evidence quality, and model readiness. Correlation and evidence quality are not separate primary sources.

**Illustrative tests only:** coal retirement timing, weather reference years, data centre demand, transmission augmentation timing, historical bidding, and battery optimisation. Do not treat illustrative labels as a completed classification exercise.

**Proposed principles:** classify underlying real-world drivers before mapping to PLEXOS properties; do not force poorly evidenced material uncertainties into distributions; distinguish uncertainty in market behaviour from uncertainty/error in the pipeline used to represent that behaviour. Consider an initial materiality/feasibility screen before detailed probability methodology.

## Open conceptual decisions
1. Are the three source categories sufficiently coherent and economical? Is a separate distinction between natural variability and knowledge uncertainty needed beyond an attribute?
2. Should the primary unit be the underlying uncertain driver rather than individual PLEXOS properties, with explicit mapping to affected inputs?
3. What threshold of evidence/model fidelity permits inclusion in a probability distribution versus sensitivity, validation or disclosure? How should material but unquantifiable uncertainties be handled?
None of these has been approved by Blake.

## Suggested progression (not binding)
- 2A: agree classification principles and treatments.
- 2B: apply selectively to significant underlying drivers, recording dependencies and evidence needs.
- Initial materiality/feasibility screen before heavy probability design (suggested modification).
- 2C: probability/evidence and dependency methodology.
- 2D: prioritisation and manageable initial scope.
- Later: PLEXOS input integration, computational design, validation, reproducibility and governance.

## Collaboration rules
Work iteratively with Blake as analytical partner. Read source files before claiming model facts. Separate confirmed practice, interpretation, recommendation and unresolved questions. Challenge specific substantive issues without restarting the inventory. Do not assign probabilities or design scenarios/algorithms/automation yet. Do not modify the model, inventory, workbook or governance without explicit approval. Keep responses proportionate and preserve material distinctions. Ask no more than three genuinely necessary questions at a time.

## Migration caution
The handover was prepared from the current conversation and retrieved project history; it does not certify a byte-for-byte export of the five authoritative files. Blake should supply those originals to Claude separately. Do not transfer credentials, private API keys, or unapproved confidential datasets into an external AI environment.
