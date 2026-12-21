---
track: us-civic-tech
status: published
---

# SNAP Recertification Navigator — Preventing Benefit Churn

> Most SNAP losses aren't eligibility losses. They're paperwork losses.

## The Problem

The Supplemental Nutrition Assistance Program (SNAP) is the nation's largest food-security program, and one of its biggest failure modes is churn: households lose benefits at recertification not because their circumstances changed, but because a form arrived late, a document wasn't uploaded, or a notice was never understood. States then spend administrative effort re-enrolling the same eligible families weeks later, while households bridge the gap with food pantries and debt.

The recertification burden is well documented in the administrative-burden literature: learning costs (figuring out what's required), compliance costs (producing the documents), and psychological costs (stigma, confusion, fear of errors) all fall hardest on the households with the least slack. A navigator that translates the recertification packet into a personal, dated checklist — and tracks document submission the way tax software tracks a return — attacks churn at exactly the point where eligible families fall off.

## Why Existing Solutions Fail

| Solution | Gap |
|----------|-----|
| State recertification notices | One-size letters; deadlines and required documents buried in dense text |
| County caseworkers | Valuable but caseloads leave no time for proactive chase-down of missing forms |
| Community navigators | Effective but capacity-limited; guidance varies by site and state rules |
| Generic benefits screeners | Check eligibility at entry; almost none manage the recertification cycle |

## What to Build

- **Packet translator**: upload or photograph the household's actual recertification notice → plain-language list of required documents, deadlines, and where each one comes from
- **Document tracker**: per-document status (requested / obtained / submitted / confirmed) with reminders before agency deadlines, not after
- **Household calendar**: recertification dates, interim report dates, and work-requirement reporting dates unified in one timeline per household
- **Submission receipts**: store confirmation numbers and timestamps; generate a "proof of submission" pack the household can show if benefits still lapse
- **Churn-risk prompts**: flag the specific errors that most often trigger denial in that state (missing wage stubs, unreported changes, signature pages) at the moment they're still fixable

## Stakeholders

- **SNAP households** approaching recertification or interim reporting
- **Community-based navigators and legal aid** who currently do this work by hand
- **State/county agencies** paying the administrative cost of churn and re-enrollment
- **Food banks** absorbing the gap when benefits lapse

## Data Sources

| Source | Description |
|--------|-------------|
| [USDA Food and Nutrition Service — SNAP](https://www.fns.usda.gov/snap/supplemental-nutrition-assistance-program) | Program rules, state options, and participation data |
| [Census SIPP](https://www.census.gov/programs-surveys/sipp.html) | Survey of Income and Program Participation — household program dynamics |

## Key Papers

- Homonoff & Somerville (2020) — "Program Recertification Costs: Evidence from SNAP" — *NBER Working Paper 27311*. Recertification timing measurably changes participation and caseworker workload; administrative friction is policy.
- Herd & Moynihan (2018) — "Administrative Burden: Policymaking by Other Means" — *Russell Sage Foundation*. Learning, compliance, and psychological costs as the mechanism behind program attrition.

## Open Source Adjacencies

- Code for America brigades' benefits tools — prior art for plain-language benefits UX
- State benefits portals — the systems this navigator complements, not replaces

## Success Criteria

- [ ] Notice-to-checklist conversion works on real recertification packets from at least 2 states
- [ ] Every required document in a sample packet maps to a concrete source ("where do I get this")
- [ ] Reminder timeline covers interim reports as well as full recertification
- [ ] Zero storage of credentials — works from user-provided notice photos and manual status updates

## Skills Needed

- Benefits-program rules research (state variation is the whole game)
- Document-understanding pipelines (notice parsing)
- Plain-language UX for stressed users on mobile
- Privacy-first handling of financial documents

## Risks

- State rules differ and change constantly — the rule content needs a maintained, dated source per state or the tool misleads
- Never impersonate the agency or auto-submit on a household's behalf without explicit, revocable consent
- Document photos contain sensitive data — on-device processing or encrypted, short-retention storage only
- Over-reminding creates its own burden; cadence must be tunable per household
