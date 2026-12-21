---
track: us-civic-tech
status: published
---

# Eviction Record Sealing Screener

> An eviction filing you won can still cost you the next apartment. Sealing law exists — but almost nobody can tell if it applies to them.

## The Problem

Tenant-screening companies report eviction filings — not just judgments — to landlords, and a filing that was dismissed, settled, or won by the tenant can follow a renter for years, surfacing in background checks long after the case closed. Research on eviction and poverty shows filings themselves destabilise housing and employment, even when the tenant prevails.

A growing number of states now allow eviction records to be sealed or automatically restricted after a set period or favourable outcome. Legal-aid organisations endorse the policy; the bottleneck is discovery. A renter typically cannot tell whether their record is sealed, sealable, or still being reported — that takes court-records literacy, knowledge of a patchwork of state statutes, and often a lawyer. The screener is the missing first step: answer "does my record qualify, in which court, under which statute, and what do I file next."

## Why Existing Solutions Fail

| Solution | Gap |
|----------|-----|
| Court record portals | Show cases; never say whether sealing applies or what to file |
| Tenant-screening reports | The harm itself — sold to landlords, written for compliance not the tenant |
| Legal-aid intake | Excellent help, rationed by capacity; most people never reach it |
| Expungement guides (static PDFs) | State-specific, outdated, and silent on eligibility timelines |

## What to Build

- **Record intake**: user enters the case (court, county, filing year, outcome) from their paperwork or screening report
- **Eligibility engine**: state statute rules encoded as data — waiting periods, eligible dispositions, automatic vs petition-based sealing — returning a clear yes / not-yet / no with the controlling statute cited
- **Filing packet generator**: pre-filled forms for the record's jurisdiction, plus a checklist of supporting documents and filing fees/waivers
- **Screening-report checker**: upload a tenant-screening report and flag records that a court has sealed but a screener still reports — with the dispute language for the screener's process
- **Deadline calendar**: the date the record becomes eligible (or auto-seals), with reminders

## Stakeholders

- **Renters with eviction filings** (including dismissed and settled cases) applying for housing
- **Legal-aid and tenant-union advisors** triaging sealing cases at scale
- **Courts** whose sealing orders are undermined by stale screening data
- **Housing navigators** in shelters and reentry programs

## Data Sources

| Source | Description |
|--------|-------------|
| [Eviction Lab](https://evictionlab.org/) | National eviction rates and court-records research infrastructure |
| [Census SIPP](https://www.census.gov/programs-surveys/sipp.html) | Household housing and income dynamics for impact estimation |

## Key Papers

- Collinson et al. (2022) — "Eviction and Poverty in American Cities" — *NBER Working Paper 30382*. Causal evidence that eviction filings themselves worsen economic outcomes.
- Freedman (2024) — "Eviction Sealing: A Lifeline in the Fight for Housing Justice" — *SSRN*. Legal analysis of sealing statutes and their housing-access effects.

## Open Source Adjacencies

- Eviction Lab datasets and methodology — the research infrastructure this tool operationalises
- Court-form automation projects (e.g. Docassemble-based legal aid tools) — form-generation patterns to reuse

## Success Criteria

- [ ] Eligibility rules encoded for at least 3 states with statute citations and effective dates
- [ ] Screening-report checker flags a sealed-but-reported record in a worked example
- [ ] Filing packet generates a correct, submittable form set for one pilot jurisdiction
- [ ] Clear "not legal advice" framing with a warm hand-off to legal aid when the case is contested

## Skills Needed

- Legal research across state sealing statutes (and keeping them current)
- Rules-engine design for eligibility logic
- Document parsing for screening reports
- Trauma-informed, plain-language UX

## Risks

- Wrong eligibility guidance causes real harm — conservative answers with statute citations, never guesses
- Statutes change frequently; every rule needs an effective-date and review-by date
- Court records access varies by jurisdiction and portal terms — design for user-provided records, not scraping
- Sealing a record doesn't bind every screener instantly; set expectations on dispute timelines
