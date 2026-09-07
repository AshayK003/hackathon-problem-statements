---
track: rapid-prototype
status: published
---

# Power-Cut Compensation Claimer

> **Category:** Energy | Consumer Rights (India)
> **Build time:** 2–4 weeks (solo developer)

## The Problem

Indian law already pays you for power cuts — almost nobody knows. Under the Electricity (Rights of Consumers) Rules 2020 and state Standards of Performance regulations, DISCOMs owe consumers Rs 50–200 per fault per hour for outages beyond prescribed limits, claimable through the Consumer Grievance Redressal Forum (CGRF) route. Economic Times literally ran it as a "hack of the day." Yet claiming requires knowing the rule exists, logging the outage with evidence, citing the right state SoP clause, and navigating the CGRF — so the right goes unexercised at scale while DISCOMs face zero financial feedback for poor reliability. Summer outages in Tier-2 cities run for hours daily; the compensation mechanism designed to discipline that performance sits idle for lack of a front door.

## Current Solutions and Limitations

| Approach | Limitations |
|----------|-------------|
| DISCOM complaint lines | Log the fault; never mention compensation |
| CGRF filing (manual) | Paper-era process; consumers don't know it exists |
| Social media outrage | No structured handoff to any forum |
| RTI on outage records | Slow, expert-only, retrospective |
| Tolerance (majority) | Buy an inverter; the right dies unclaimed |

## What to Build

- **Outage log**: one-tap logging with timestamp, duration, and feeder/area auto-tag — builds the evidence record over weeks
- **Compensation calculator**: state SoP rate table × your logged outages = "your DISCOM owes you Rs X"
- **Claim-letter generator**: CGRF-ready complaint citing the exact state clause, with your outage log attached as annexure
- **DISCOM reliability board**: crowd-logged outage hours per DISCOM/area — public performance data where none exists
- **Escalation pack**: CGRF → Ombudsman step-up drafts when the DISCOM ignores the claim

## Tech Stack

| Component | Choice | Why |
|-----------|--------|-----|
| Backend | Python FastAPI | Outage log + calculator + letter gen |
| Database | PostgreSQL | Logs, SoP rate tables, DISCOM aggregates |
| Document gen | ReportLab / docx templates | CGRF complaints as PDF |
| Messaging | SMS / WhatsApp | Outage logging must work during power cuts (phone networks survive) |
| Frontend | Lightweight Next.js | Mobile-first; loggers are on phones in the dark |
| Deployment | Railway / Fly.io | Single container deploy |

## Stakeholders

- **Crores of DISCOM consumers** in outage-prone Tier-2/3 cities and rural feeders
- **Small businesses** losing refrigeration, machinery hours, and billing time
- **CGRF forums** receiving structured, evidence-backed complaints
- **State Electricity Regulatory Commissions** seeing crowd reliability data
- **Consumer rights NGOs** running awareness + clinic programs

## Why This Is Hackathon-Sized

- **No AI** — logging + rate tables + document templates
- **Well-defined data model** — outages, SoP rates, claims, DISCOM aggregates
- **Rules are static text** — SoP regulations change rarely; encode per state once
- **Honest framing available** — rights-awareness tool first, payout tool second
- **Clear success metric** — "claims filed and rupees credited that would never have been claimed"

## MVP Timeline

| Week | Focus | Deliverable |
|------|-------|-------------|
| Week 1 | Outage log + SMS | Timestamped logging with area tags |
| Week 2 | SoP rate tables (5 states) + calculator | "DISCOM owes you Rs X" |
| Week 3 | CGRF claim generator | Clause-cited PDF complaints |
| Week 4 | Reliability board + pilot | DISCOM outage leaderboard; 100 users logging |

## Risks

| Risk | Mitigation |
|------|------------|
| DISCOMs rarely pay out | Frame as rights-awareness + escalation pressure, never guaranteed money |
| SoP rates and CGRF jurisdictions vary by state | Version per state with source links; expand state by state |
| Outage logs are self-reported | Corroboration via area clustering; show sample sizes |
| Users log hoping for windfalls | Calculator shows realistic small amounts upfront — honesty over hype |
