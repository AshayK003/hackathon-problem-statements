---
track: global-south-impact
status: published
---

# River Flood Early Warning for Ungauged Basins

> Most flood deaths happen in basins with no river gauges at all — where official forecasts simply do not exist.

## The Problem

River floods are among the deadliest natural hazards in the developing world, and the communities most exposed to them are usually the least instrumented. National hydrological services operate gauges on major rivers only; thousands of smaller tributary basins that drain through towns and farming districts have no gauge, no rating curve, and therefore no forecast. When monsoon or cyclone rainfall hits an ungauged basin, the first warning is often the water itself.

Satellite precipitation estimates and global rainfall-runoff models now make basin-scale flood prediction possible without local gauges, but the outputs are research products — coarse grids and discharge time series that a district disaster office cannot turn into "which villages, how much water, by when." The gap is not the science; it is the last-mile translation layer that converts model output into block-level inundation maps, lead-time-aware alerts, and evacuation trigger thresholds that local officials trust enough to act on.

## Why Existing Solutions Fail

| Solution | Gap |
|----------|-----|
| National gauge-based forecasting | Covers gauged rivers only; most at-risk tributary basins have no gauges |
| Global flood models (e.g. GloFAS) | Coarse resolution, discharge values, no local inundation or village-level triggers |
| Weather-based SMS alerts | Rain warnings without river response — high false-alarm rates erode trust |
| Research inundation maps | Static hazard maps; no live forecast lead time or update cycle |

## What to Build

- **Basin auto-delineation**: derive catchments from DEM data for any user-drawn or named basin, no gauge required
- **Rainfall-to-discharge forecasting**: run a machine-learning rainfall-runoff model (LSTM-style sequence model) on satellite precipitation (CHIRPS/GPM) to produce 1–5 day discharge forecasts per sub-basin
- **Inundation translation**: convert forecast discharge to street/village-level inundation depth grids using terrain and channel geometry (HAND-style height-above-drainage)
- **Alert thresholds**: per-settlement trigger levels (watch / warning / evacuation) calibrated with historical flood extents, exportable as district action cards
- **Backtesting dashboard**: replay past flood events against the model and show hit/miss/false-alarm statistics before anyone trusts it live

## Stakeholders

- **District disaster management offices** in flood-prone, sparsely gauged regions
- **Basin and irrigation authorities** needing forecasts on ungauged tributaries
- **Humanitarian agencies** (WFP, Red Cross national societies) pre-positioning relief
- **Communities in ungauged floodplains** — the population with no forecast coverage today

## Data Sources

| Source | Description |
|--------|-------------|
| [Global Flood Partnership](https://www.globalfloodpartnership.org/) | Global flood forecasting initiatives, model intercomparison, and member data |
| [FEWS NET](https://fews.net/) | Famine/flood early warning reporting and country hazard monitoring |
| [CHIRPS (UCSB Climate Hazards Center)](https://www.chc.ucsb.edu/data/chirps) | Satellite-gauge blended rainfall estimates for ungauged basins |

## Key Papers

- Nearing et al. (2024) — "Global prediction of extreme floods in ungauged watersheds" — *Nature*. Deep-learning model predicts extreme flood events in ungauged basins days ahead.
- Wing et al. (2018) — "Estimates of present and future flood risk in the conterminous United States" — *Environmental Research Letters*. High-resolution flood-risk mapping methodology at national scale.

## Open Source Adjacencies

- Google Flood Hub — operational ML flood forecasting (proprietary; the bar for usability)
- Global Flood Partnership — coordination and model-evaluation community
- Open-source LSTM rainfall-runoff implementations (e.g. NeuralHydrology) — training scaffolds to adapt

## Success Criteria

- [ ] Backtest on at least 3 historical flood events in ungauged basins with published hit/false-alarm rates
- [ ] End-to-end pipeline from rainfall input to village inundation map in under 30 minutes per basin
- [ ] Alert thresholds configurable per settlement by a non-specialist district officer
- [ ] Forecast skill reported honestly against a gauge-based baseline where gauges exist

## Skills Needed

- Hydrology basics (catchments, rating curves, return periods)
- Sequence modelling (LSTM/transformer rainfall-runoff)
- Geospatial processing (DEM, HAND inundation, raster tiling)
- Dashboard design for low-bandwidth government users

## Risks

- Satellite rainfall errors in convective storms cap forecast skill — communicate uncertainty ranges, never single-value certainty
- Inundation translation is sensitive to DEM quality in flat deltas — flag low-confidence zones explicitly
- False alarms destroy trust faster than missed events — thresholds must be co-calibrated with local officials
- Model trained on gauged basins may not transfer across climates — require per-basin backtest before operational use
