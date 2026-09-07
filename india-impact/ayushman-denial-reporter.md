---
track: india-impact
status: published
---

# Ayushman Denial Reporter — Cashless Cover That Actually Works

> "41 crore Ayushman cards promise Rs 5 lakh of free treatment. The single biggest category of beneficiary grievances: hospitals demanding cash anyway. The entitlement exists on paper; at the hospital counter it evaporates."

## The Problem

Ayushman Bharat PM-JAY is the world's largest health assurance scheme — over 41 crore cards issued, Rs 5 lakh annual cover per family for secondary and tertiary care. But an analysis of beneficiary grievances shows the highest number of complaints are about empanelled hospitals demanding money for treatment that is supposed to be cashless, pushing out-of-pocket spending back onto the poorest families. A Delhi review found most complaints were payment demands despite the cashless policy, with fraudulent hospitals removed from empanelment. The grievance channels exist (helpline 14555, the CGRMS portal), but they are complaint boxes, not decision tools: a patient choosing a hospital today has no way to know which nearby empanelled hospital actually honors cashless — and which one will ask for cash at the counter.

## Why Existing Solutions Fail

| Approach | Limitation |
|----------|-----------|
| NHA hospital list | Shows empanelment, not behavior — removed-for-fraud hospitals linger in memory |
| 14555 helpline / CGRMS portal | Post-facto complaints; publishes nothing actionable for the next patient |
| Hospital self-declaration | Every hospital claims cashless; counter reality differs |
| Word of mouth | Hyper-local, unverifiable, doesn't travel to migrants seeking care |
| News exposés | Retrospective; name a few hospitals, change nothing systemic |

## What to Build

- **Denial-rate map**: crowd-reported cashless-honored vs cash-demanded outcomes per empanelled hospital, shown before the patient chooses
- **Eligibility checker**: card + family + procedure → covered or not, with the exact package rate the hospital is entitled to (removes the "this isn't covered" lie)
- **One-tap grievance draft**: denial logged → pre-filled 14555 complaint + CGRMS text with hospital, package, amount demanded, timestamp
- **Package-rate card**: patient shows the counter the official rate for their procedure — information symmetry at the exact moment of extortion
- **Fraud-pattern flags**: hospitals with anomalous denial clusters surfaced for NHA/state health agency attention

**MVP time estimate**: 3–5 weeks

## Stakeholders & Users

- **41 crore+** Ayushman card holders
- **~30,000** empanelled hospitals (public + private)
- **Migrant workers** seeking care outside their home district — highest information asymmetry
- **State Health Agencies** and NHA anti-fraud teams
- **14555 helpline** operators receiving structured, evidence-rich complaints

## Data Sources

| Source | Description |
|--------|-------------|
| [NHA Beneficiary Portal](https://beneficiary.nha.gov.in/) | Eligibility check and empanelled hospital directory |
| [PM-JAY hospital list](https://hospitals.pmjay.gov.in/) | Empanelment directory to seed the map |
| [CGRMS grievance portal](https://cgrms.pmjay.gov.in/) | Grievance workflow the one-tap draft targets |
| [14555 helpline](https://nha.gov.in/) | Escalation channel reference |
| Crowd denial reports | The core dataset — honored vs demanded outcomes |

## Key Papers

1. Times of India (2025). *Hospitals asking for money biggest chunk of Ayushman Bharat grievances*.
2. Economic Times (2025). *Hospitals demand cash, poor quality of service; issues surge in grievance system*.
3. News18 (2025). *Where and how to complain if hospital denies treatment* — 41cr cards, 14555 route.
4. NHA anti-fraud reports — Hospital de-empanelment statistics.

## Open Source Adjacencies

- Hospital-review OSS (Practo-style open alternatives) — Rating UX prior art
- myScheme.gov.in — Scheme-eligibility UX patterns to mirror
- OpenStreetMap health-facility layers — Base map for hospital pins

## Success Criteria

- [ ] Eligibility checker resolves covered/not-covered + package rate for top 50 procedures
- [ ] Denial map seeded with NHA hospital directory for 3 pilot districts
- [ ] Grievance draft generates a submittable 14555/CGRMS complaint in under 90 seconds
- [ ] Denial reports include evidence fields (bill photo, amount demanded) with consent + redaction
- [ ] 200+ hospital outcome reports in pilot

## Skills Needed

- NHA portal research (beneficiary flow, package rates, CGRMS)
- React + Leaflet for the denial map
- PostgreSQL + PostGIS for hospital outcome aggregation
- Hindi + regional language support (patients, not administrators, are the users)
- Privacy design — patient identity protection in reports

## Risks

- Hospitals may retaliate against reporting patients — anonymous-by-default reporting with optional identity
- Fake denial reports to smear competitors — require evidence fields, show report counts not verdicts
- Package rates update periodically — version the rate data with effective dates
- Crowd data is thin at launch — seed with de-empanelment news + grievance statistics, label confidence honestly
