# PROJECT ORACLE
## Global Anomalous Event Forecasting System
Institute of Computational Irregularities™ | 2026-12-09 | Rev 0.1 | Proposed research

### Objective
Predict the location and time of future reported anomalous sightings worldwide, not the existence or movements of supernatural or extraterrestrial entities.

Scope: UFO/UAP, apparitions, cryptids, unexplained lights, sounds and atmospheric phenomena. Include oceans where observations permit.

### Hypotheses
Historical report intensity, observation opportunity, environmental conditions and cultural factors may improve forecasts beyond population-only and historical-rate baselines. Publicity may induce temporal clustering. Null results are valid outcomes.

### Data
Investigate publicly available sighting archives, population grids, weather, cloud cover, light pollution, lunar phase, meteor showers, aircraft and satellite activity, seismic and geomagnetic data, tourism, building age, folklore and media coverage. Record provenance, event and publication dates, coordinate uncertainty, duplicates, licensing and geographic coverage. Do not publish private witness addresses. Missing reports are not proof of absence. Sources and access remain unverified.

### Method
Start with a coarse global equal-area grid, refining toward nominal 5 km cells where data support it. Use UTC and local-time covariates. Estimate daily and seven-day report intensity by category with kernel density estimation and spatial Poisson or negative-binomial models; compare more complex models only after baselines. For a Poisson intensity lambda, probability of at least one report is 1-exp(-lambda). Estimate the distribution of the next report location separately, conditional on a report occurring. Account for reporting delays, language, access, population and observation effort; avoid future-data leakage.

### Validation
Use chronological holdouts and spatially blocked tests. Compare historical rates, population-only and uniform baselines using log loss, Brier score, calibration and count deviance as appropriate. Publish uncertainty and coverage masks. Preregister evaluation before fitting final models. No claim of predictive skill until validated.

### Milestones
- M0: inventory and license audit of candidate datasets.
- M1: reproducible ingestion, geocoding and deduplication.
- M2: baseline forecasts and held-out evaluation.
- M3: covariate models and distributed computing benchmarks on available Institute hardware.
- M4: global probability maps and public forecast dashboard if validation supports release.

### Relationship to PHANTOM
PHANTOM investigates physical plausibility; ORACLE investigates reported observations statistically.

### Operational status
No expenditure authorized; no data collected or model trained. Extraterrestrial cooperation: not established. Ghost cooperation: similarly disappointing. Castle acquisition: pending.
