---
track: rapid-prototype
status: published
---

# Stray-Bite & Sterilization Tracker

> **Category:** Public Safety | Urban Health (India)
> **Build time:** 4–6 weeks (solo developer)

## The Problem

India recorded 47.48 lakh dog-bite cases in 2025 — a rise of 10 lakh — per the National Centre for Disease Control's reply to an RTI query. The Supreme Court ordered the sterilization of all stray dogs in the capital, and the debate since has exposed the core gap: nobody knows where the bites happen, which areas have sterilization coverage, and whether municipal ABC (Animal Birth Control) programs reach the hotspots. Bite victims scramble for rabies PEP (post-exposure prophylaxis) without knowing the nearest stocking center. Municipalities report sterilization numbers upward with no public map. Fear, policy, and data all operate in separate silos while 7.58 crore bites accumulate since 2010.

## Current Solutions and Limitations

| Approach | Limitations |
|----------|-------------|
| Municipal complaint lines | Logged, rarely mapped, never published back |
| News outrage cycles | Spike after an attack, vanish in a week |
| Hospital bite registers | Paper records; no geographic aggregation |
| RWA WhatsApp groups | Warnings without data; feed-vs-cull flame wars |
| ABC program reports | Upward accountability only; no public coverage map |

## What to Build

- **Bite/pack reporting**: GPS-tagged reports of bites, aggressive packs, and unsterilized clusters with photo evidence
- **Hotspot map**: bite density vs ABC sterilization coverage side by side — the accountability view
- **PEP center finder**: nearest rabies vaccine stocking centers (government hospitals, with hours and contact)
- **Sterilization compliance view**: municipal ABC claims plotted against ground reports; gaps highlighted, not accused
- **Coexistence protocol cards**: what to do (and not do) during a pack encounter — bite prevention, not panic fuel

## Tech Stack

| Component | Choice | Why |
|-----------|--------|-----|
| Backend | Python FastAPI | Report ingestion + geospatial aggregation |
| Database | PostgreSQL + PostGIS | Hotspot density + coverage overlay queries |
| Maps | Leaflet + OpenStreetMap | Free tiles; hotspot heat layers |
| Messaging | Twilio WhatsApp | Low-friction reporting from the street |
| Frontend | Next.js + Tailwind, mobile-first | Reporters and victims are on phones |
| Deployment | Railway / Fly.io | Single container + managed Postgres |

## Stakeholders

- **Bite victims** needing immediate PEP guidance
- **Parents and school routes** in high-density stray areas
- **Municipal ABC programs** receiving structured gap data
- **Animal welfare NGOs** (sterilization + vaccination drives)
- ** feeders and RWA committees** mediating feeder–resident conflicts

## Why This Is Hackathon-Sized

- **No AI** — crowd reports + density math + directory
- **Well-defined data model** — reports, hotspots, ABC coverage, PEP centers
- **Anchor data exists** — NCDC bite counts, municipal ABC reports, hospital lists
- **Clear success metric** — "bite-hotspot wards with published coverage data"
- **Policy tailwind** — Supreme Court order keeps institutional attention on the problem

## MVP Timeline

| Week | Focus | Deliverable |
|------|-------|-------------|
| Week 1 | Report model + map | GPS bite/pack reports with photos |
| Week 2 | Hotspot density | Heat layer from corroborated reports |
| Week 3 | PEP finder | Stocking-center directory for pilot city |
| Week 4 | ABC coverage overlay | Municipal claims vs ground-report gaps |
| Week 5 | Protocol cards + WhatsApp | Encounter guidance; WhatsApp reporting |
| Week 6 | Pilot + polish | One city, NGO partner, 300+ reports |

## Risks

| Risk | Mitigation |
|------|------------|
| Polarized feeder-vs-cull wars in reports | Structured fields only (location, count, behavior); no free-text blame; moderation |
| Fake reports to target feeders or areas | Corroboration threshold; photo evidence; show counts, not verdicts |
| Municipal ABC data is patchy | Label coverage confidence honestly; missing data IS the finding |
| Victim privacy | Anonymous-by-default reporting; no victim identity fields |
