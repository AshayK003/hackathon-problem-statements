---
track: india-impact
status: published
---

# PMFBY Claim Verification with Satellite Evidence

> The crop failed weeks ago. What the farmer needs is a system that can see it from orbit — and pay before the next sowing.

## The Problem

The Pradhan Mantri Fasal Bima Yojana (PMFBY) insures crores of farmers against crop loss, but claim settlement still leans heavily on manual crop-cutting experiments and local-level yield estimates that arrive late and are easy to dispute: farmers allege under-assessment, insurers allege inflated claims, and both sides argue over a field neither can revisit once the crop is harvested or ploughed under.

Satellite observation changes the evidence base. Vegetation indices, soil-moisture proxies, and weather data can corroborate whether a parcel's crop actually stressed, how severely, and whether the loss pattern matches the claimed peril (drought, excess rain, pest, hail). PMFBY already mandates technology use in claim assessment; the missing piece is an open, farmer-legible verification layer that shows the satellite evidence per parcel — so a farmer can see *why* a claim was valued the way it was, and an insurer can see it too.

## Why Existing Solutions Fail

| Approach | Limitation |
|----------|------------|
| Crop-cutting experiments (CCE) | Sample-based, slow, and contestable after harvest |
| Local yield estimates | Released late; disputes stall payouts across whole blocks |
| Ad-hoc drone/photo evidence | Uneven coverage; no standard method a farmer can inspect |
| Insurer black-box models | Farmers see outcomes, never evidence; trust collapses at claim time |

## What to Build

- **Parcel evidence timeline**: for a survey number / geo-tagged plot, a season timeline of NDVI/EVI, rainfall, and soil-moisture series aligned to crop-growth stages
- **Damage corroboration score**: compare the parcel's trajectory against block-level medians and the claimed peril's signature (e.g. mid-season NDVI collapse for drought); output a graded corroboration with the driving indicators shown
- **Farmer-readable claim card**: one page per parcel — satellite thumbnails at sowing / peak / damage / harvest, the indicators that mattered, and the claim valuation logic in plain language (Hindi + English)
- **Dispute packet generator**: when the evidence and the assessment disagree, auto-builds the representation pack (imagery, indices, weather) for the district grievance process
- **Photo-ground-truthing**: in-season smartphone crop photos (geo-tagged) fused with satellite indices for claims where imagery is ambiguous

## Stakeholders & Users

- **PMFBY-enrolled farmers** disputing or awaiting claim valuation
- **Insurers and TPAs** needing defensible, auditable loss evidence
- **State agriculture departments** conducting crop-cutting and yield estimation
- **CSCs and farmer-producer organisations** helping farmers assemble evidence

## Data Sources

| Source | Description |
|--------|-------------|
| [PMFBY](https://pmfby.gov.in/) | Scheme rules, claim process, and enrolment data |
| [Bhuvan (ISRO)](https://bhuvan.nrsc.gov.in/) | Indian remote-sensing imagery and geo-data services |

## Key Papers

1. Punia et al. (2021). *Crop insurance in India: Status of PMFBY against different crop insurance schemes*. The Pharma Innovation.
2. *Picture-based crop insurance: Using smartphone camera data for claims verification in India* (2025).

## Open Source Adjacencies

- Google Earth Engine — planetary-scale vegetation and weather time-series processing
- Open drone/photo-verification tooling from PMFBY tech pilots — prior art for ground evidence capture

## Success Criteria

- [ ] Evidence timeline renders for any geo-tagged parcel in one pilot district across a full season
- [ ] Corroboration score backtested on at least one historical drought/flood season against settled claims
- [ ] Farmer claim card printable in Hindi and English with imagery dates visible
- [ ] Dispute packet accepted as a complete representation by at least one district grievance cell (pilot)

## Skills Needed

- Remote sensing (NDVI/EVI, Sentinel-2/Landsat, cloud masking)
- PMFBY claim workflow and CCE methodology
- Geospatial parcel handling (survey-number to geometry mapping)
- Bilingual plain-language explanation design

## Risks

- Cloud cover during monsoon damage windows gaps the imagery exactly when it matters — fuse radar (Sentinel-1) where possible
- Satellite stress signals are peril-ambiguous: drought, pest, and nutrient stress look alike — corroboration must stay graded, never binary
- Parcel geometry quality varies by state; unmapped parcels need the photo-verification fallback
- Evidence tools cut both ways: inflated claims also become easier to detect, which must be framed as fairness, not surveillance
