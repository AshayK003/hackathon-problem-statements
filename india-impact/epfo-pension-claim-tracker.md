---
track: india-impact
status: published
---

# EPFO Claim Tracker — Pension & Provident Fund Liberation

> "EPFO promised 2-day auto-claim settlement. Lakhs of claims sit pending for 20+ days, pension rejections run high, and the rejection letter reads like it was written to confuse you. Workers' own retirement money, locked behind cryptic errors."

## The Problem

The Employees' Provident Fund Organisation holds the retirement savings of crores of Indian workers — yet withdrawing your own money is an ordeal. EPFO's public promise of 2-day auto-claim settlement has faltered: lakhs of auto claims stayed pending in the system for over 20 days, and the EPF Officers' Association itself wrote to the Labour Minister flagging glitches in the centralized CITES system and asking for a stronger tech team. Parliament questioned the government on high pension-claim rejection rates and inordinately long settlement times. For a worker who quit a job and needs their PF for an emergency, a "claim rejected: member details mismatch" message with no further explanation is a dead end — no plain-language reason, no fix-it path, no timeline.

## Why Existing Solutions Fail

| Approach | Limitation |
|----------|-----------|
| EPFO member portal | Shows status codes, never explains them in plain language |
| Employer HR / payroll agents | Slow, often unresponsive after exit; agents charge fees |
| EPF grievance (EPFiGMS) | Separate login, separate queue, no tracking linkage to the claim |
| YouTube explainer videos | Generic, outdated after every portal redesign, no personalization |
| CA / PF consultants | Charge Rs 500–2,000 for what should be a self-serve fix |

## What to Build

- **Rejection decoder**: paste the rejection reason → plain-language explanation + exact fix steps ("Your father's name differs between Aadhaar and UAN — update via the joint-declaration flow, here is the form pre-filled")
- **Claim tracker**: all your claims (PF withdrawal, pension, KYC) in one timeline with stage explanations
- **Crowd settlement clock**: anonymized user reports build real median-time estimates per claim type and region — replacing the fictional 2-day promise with observed reality
- **Escalation pack generator**: auto-drafted EPFiGMS grievance + CPGRAMS text + RTI draft when a claim crosses the observed median by 2x
- **KYC pre-check**: verify UAN–Aadhaar–bank–DOB consistency before filing, catching the top rejection causes upfront

**MVP time estimate**: 4–6 weeks

## Stakeholders & Users

- **~7 crore+** EPFO subscribers with UANs
- **Lakhs** of claims pending beyond 20 days at any point
- **Exiting employees** needing PF for emergencies, home loans, job transitions
- **Pensioners** filing Jeevan Pramaan + pension claims annually
- **EPF Officers' Association** — publicly acknowledged the tech backlog

## Data Sources

| Source | Description |
|--------|-------------|
| [EPFO Member Portal](https://www.epfindia.gov.in/) | Claim status endpoints and reason codes to decode |
| [EPFiGMS](https://epfigms.gov.in/) | Grievance workflow to mirror in escalation packs |
| [CPGRAMS](https://pgportal.gov.in/) | Central grievance escalation route |
| [Lok Sabha Q&A](https://sansad.in/) | Parliamentary questions on pension rejection rates |
| Crowd reports | User-submitted timelines powering the settlement clock |

## Key Papers

1. MoneyControl (2026). *EPFO's 2-day claim promise falters, officers raise alarm over 20-day pendency*.
2. BusinessToday (Aug 2026). *PF claim delays: EPFO officers flag CITES glitches*.
3. Lok Sabha Unstarred Q.2680 (Mar 2026). *Issues faced in pension claims* — government response on rejection rates.
4. EPFO Annual Report — Claim settlement volumes and pendency statistics.

## Open Source Adjacencies

- CPGRAMS scraper community tools — Prior art for grievance-status tracking
- UAN helper browser extensions — Unofficial UAN utilities with active users
- Form-wizard OSS (JSON Schema Form) — For the pre-filled declaration forms

## Success Criteria

- [ ] Decoder covers the top 20 rejection reason codes with fix paths
- [ ] KYC pre-check catches name/DOB/bank mismatches before filing
- [ ] Settlement clock has 500+ crowd data points across 5+ states
- [ ] Escalation pack generates a submittable EPFiGMS + CPGRAMS draft in under 2 minutes
- [ ] Zero storage of UAN passwords — tracker works on claim IDs + user-entered updates only

## Skills Needed

- Government portal research (EPFO, EPFiGMS, CPGRAMS workflows)
- React / Next.js for the tracker + decoder UI
- PostgreSQL for crowd timeline aggregation
- Hindi + English plain-language writing (the decoder copy IS the product)
- Privacy-first design — financial identity data handling

## Risks

- EPFO portal redesigns break scraping/assumptions — design around user-entered updates, not deep integration
- Never ask for or store UAN passwords — credential handling would be a legal and security minefield
- Settlement-clock data is self-reported; show sample sizes and confidence, not false precision
- Rejection codes change without notice — decoder needs a community correction flow
