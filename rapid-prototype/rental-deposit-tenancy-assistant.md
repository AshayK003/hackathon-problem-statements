---
track: rapid-prototype
status: published
---

# Rental Deposit & Tenancy Rights Assistant

> **Category:** Housing | Legal-Tech (India)
> **Build time:** 3–4 weeks (solo developer)

## The Problem

In Bangalore, rental deposits routinely run 6–10 months' rent — against 1–2 months in Delhi. Across six metros, an estimated Rs 1.26 lakh crore of tenants' money sits locked with property owners. And when tenants vacate, getting it back is a lottery: vague "damage" deductions, delayed payments, landlords who stop responding. Deposit disputes are among the most common tenant complaints in India, playing out daily across rental forums — one Bangalore thread asking "has anyone actually got their full deposit back?" drew city-wide debate. The Model Tenancy Act exists as a template, but state adoption is patchy and tenants don't know which rules protect them. The money is large, the law is unclear to ordinary people, and the evidence (flat condition at move-in) is never recorded.

## Current Solutions and Limitations

| Approach | Limitations |
|----------|-------------|
| Verbal negotiation with landlord | No paper trail; deductions invented at move-out |
| Broker mediation | Broker sides with whoever pays next — usually the landlord |
| Legal notice via lawyer | Rs 5,000+ for a notice over a Rs 50,000 dispute; slow courts |
| Reddit / tenant forums | Advice, not evidence or enforceable documents |
| Nothing (majority) | No move-in record, no deduction challenge, money lost quietly |

## What to Build

- **Move-in evidence log**: timestamped photos + condition checklist per room, hashed and stored — the record that wins disputes
- **Deposit ledger**: amount paid, mode, receipts, agreement copy — one file per tenancy
- **Deduction challenger**: landlord claims Rs 15,000 for painting → tool replies with state norms (painting is normal wear in most tenancy rules) + a counter-letter draft
- **Demand-letter generator**: legal-notice-grade deposit recovery letter citing the applicable state rent Act provisions
- **City norm board**: crowd-reported deposit multiples and deduction patterns by city and locality

## Tech Stack

| Component | Choice | Why |
|-----------|--------|-----|
| Backend | Python FastAPI | Lightweight CRUD + document generation |
| Database | PostgreSQL | Tenancy records + crowd norm aggregation |
| File storage | S3-compatible / local | Photo evidence with hash integrity |
| Document gen | ReportLab / docx templates | Demand letters as PDF/DOCX |
| Frontend | Next.js + Tailwind | Tenant dashboard + evidence upload |
| Deployment | Railway / Fly.io | Cheap single-container deploy |

## Stakeholders

- **Crores of urban tenants** across metros and Tier-2 cities
- **Rs 1.26 lakh crore** locked as security deposits (6 metros)
- **State rent authorities** (where constituted) receiving structured complaints
- **Legal-aid clinics** handling low-value deposit disputes
- **Tenant communities** (apartment groups, Reddit city subs)

## Why This Is Hackathon-Sized

- **No AI** — CRUD + photo storage + document templates + a rules table
- **Well-defined data model** — tenancies, evidence items, deductions, letters
- **Law is static text** — state rent Acts change rarely; encode once
- **Clear success metric** — "rupees of deposit recovered that would have been lost"
- **Demo-friendly** — move-in log to demand letter in a 2-minute flow

## MVP Timeline

| Week | Focus | Deliverable |
|------|-------|-------------|
| Week 1 | Tenancy + evidence model | Move-in photo log with hash timestamps |
| Week 2 | Deduction challenger | Rules table for 5 major states + counter-letter drafts |
| Week 3 | Demand-letter generator | PDF/DOCX legal-grade letters |
| Week 4 | City norm board + polish | Crowd deposit multiples; pilot with 20 tenants |

## Risks

| Risk | Mitigation |
|------|------------|
| State rent laws vary and change | Version rules per state with effective dates; community correction flow |
| Photo evidence challenged as doctored | Hash at capture time; store original EXIF; honest disclaimer, not legal guarantee |
| Landlords ignore letters | Escalation path: rent authority complaint draft + legal-aid referral |
| Tool is not a lawyer | Every output labeled as self-help documentation, not legal advice |
