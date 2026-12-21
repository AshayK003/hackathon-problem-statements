---
track: india-impact
status: published
---

# Soil Health Card Fertilizer Advisory Audit

> The card says what the soil needs. Nobody checks whether the advice, the shop counter, and the soil are telling the same story.

## The Problem

India's Soil Health Card (SHC) programme tests farmers' soils and prints nutrient-specific fertilizer recommendations — N, P, K, sulphur, and micronutrients for the farmer's own plot. In principle it should cut wasteful urea-heavy application and correct deficiencies that labs can measure but farmers cannot see.

In practice the chain breaks in three places: samples are sometimes unrepresentative (a handful of soil from the field corner), recommendations printed on cards don't always match current ICAR/state-agronomist norms for the crop and soil class, and dealer advice at the point of sale — where the purchase actually happens — overrides the card. The result is continued imbalanced fertilization: yield plateaus, soil degradation, and a subsidy bill spent on the wrong nutrients. Nobody audits the whole chain end-to-end for a farmer or a block.

## Why Existing Solutions Fail

| Approach | Limitation |
|----------|------------|
| SHC distribution drives | Cards delivered; comprehension and follow-through unmeasured |
| Laboratory re-testing alone | Catches lab errors, not sampling or recommendation errors |
| Dealer agronomy advice | commercially conflicted; no reference to the farmer's card values |
| Fertilizer sales statistics | State/district aggregates hide plot-level mismatch entirely |

## What to Build

- **Card reader**: scan/upload a Soil Health Card (photo/QR where available) → structured nutrient values per plot
- **Recommendation checker**: recompute the expected fertilizer dose for the plot's crop from ICAR/state norms and flag cards whose printed recommendation diverges — with the norm cited
- **Sampling-quality flags**: implausible values (e.g. zero organic carbon on a cultivated plot, identical values across distant plots from one lab batch) surfaced as data-quality warnings, not accusations
- **Purchase-vs-advice ledger**: farmer logs actual purchases (photo of bill); the tool compares purchased nutrients against the card's recommendation and prices the difference
- **Block dashboard**: anonymised mismatch rates by lab, block, and nutrient — the audit view a district agriculture officer can act on

## Stakeholders & Users

- **Farmers holding Soil Health Cards** deciding what to buy each season
- **District agriculture officers** responsible for lab quality and card credibility
- **Soil-testing laboratories** whose sampling and analysis quality varies
- **Fertilizer policymakers** tracking whether recommendations change field-level nutrient use

## Data Sources

| Source | Description |
|--------|-------------|
| [Soil Health Card (DAC&FW)](https://soilhealth.dac.gov.in/) | Card issuance, lab network, and soil-test reporting under the national programme |

## Key Papers

1. Makadia et al. (2015). *Impact of Soil Health Card on Determinants of Fertilizer Consumption and Fertilizer Use Efficiency*. Economic Affairs.
2. Fertiliser Association of India — annual fertilizer consumption statistics by state and nutrient.

## Open Source Adjacencies

- State agriculture portals' nutrient-norm tables — the reference data the checker encodes
- OCR/document-extraction OSS for card scanning — input pipeline prior art

## Success Criteria

- [ ] Card scan extracts nutrient values correctly on a sample of real cards from at least 2 states
- [ ] Recommendation checker reproduces printed doses for compliant cards and flags divergent ones with cited norms
- [ ] Purchase-vs-advice ledger demonstrated on one season's bills for a pilot farmer group
- [ ] Block dashboard shows lab-level anomaly rates without naming individual farmers

## Skills Needed

- Soil science basics (NPK, OC, pH, EC, micronutrient interpretation)
- ICAR/state fertilizer recommendation norms by crop and soil class
- Document OCR for printed cards and purchase bills
- Privacy-preserving aggregation for block-level reporting

## Risks

- Recommendation norms genuinely vary by state and crop — encode per-state norms with sources, never one national table
- Implausible-value flags must not defame labs: present as data-quality prompts for re-testing, with counts over time
- Card formats differ by state and cycle; the parser needs per-format handling and a manual-entry fallback
- Dealer conflict of interest is structural — the tool informs farmers, it cannot regulate the counter
