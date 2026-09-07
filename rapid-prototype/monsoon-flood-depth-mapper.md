---
track: rapid-prototype
status: published
---

# Monsoon Flood-Depth Mapper & Safe Routing

> **Category:** Urban Climate | Disaster (India)
> **Build time:** 4–6 weeks (solo developer)

## The Problem

Every monsoon, Indian cities drown in the same places. A 2025 survey found 75% of Delhi NCR residents lost work hours to waterlogging and traffic snarls, 63% paid higher vehicle repair bills from driving through flooded streets, and half called the government's response "pathetic." In Bangalore, the ORR floods for 4+ hours after heavy rain — cars stranded around Bellandur and Sarjapur, commuter threads every season. One Gurgaon resident filed a court petition demanding a full audit of drainage spending. The information gap is the killer: no one knows which street is passable right now. Municipal complaints vanish into helplines, rainfall data sits on IMD's site, and encroachment-choked drains are discussed on social media — but no live layer tells a two-wheeler rider whether to take the underpass or go around it.

## Current Solutions and Limitations

| Approach | Limitations |
|----------|-------------|
| Municipal helplines | Complaint black hole; no live status |
| Google Maps traffic | Shows congestion, not water depth or passability |
| Twitter/X flood posts | Unstructured, unverified, gone in hours |
| IMD rainfall data | District-level, no street translation |
| News reports | Next-day summaries; useless for the commute |

## What to Build

- **Crowd depth reports**: photo + GPS + ankle/knee/waist-deep selector — a 10-second report from the waterlogged spot
- **Live flood map**: street-level depth pins with timestamps and photo proof, decaying as reports age
- **Safe rerouting**: two-wheeler/pedestrian routing that avoids reported stretches, weighted by report freshness and corroboration
- **Rainfall fusion**: IMD district rainfall overlaid so users see what's coming, not just what's flooded
- **Choke-point log**: blocked drains and encroachment reports pinned to locations, building a pre-monsoon fix list for RWAs and municipalities

## Tech Stack

| Component | Choice | Why |
|-----------|--------|-----|
| Backend | Python FastAPI | Report ingestion + geospatial queries |
| Database | PostgreSQL + PostGIS | Depth pins, decay queries, routing weights |
| Maps | Leaflet + OpenStreetMap | Free tiles; crowd-pin UX |
| Routing | OSRM / Valhalla | Open-source rerouting around flooded edges |
| Rainfall | IMD Mausam API | District forecasts, free |
| Frontend | Next.js + Tailwind | Mobile-first map; reporters are on the road |
| Deployment | Railway / Fly.io | Single container + managed Postgres |

## Stakeholders

- **Crores of monsoon commuters** in Delhi, Mumbai, Bangalore, Hyderabad, Chennai
- **Two-wheeler riders and pedestrians** — highest risk from hidden waterlogging
- **RWAs and apartment communities** sharing hyper-local flood intel
- **Municipal corporations** receiving structured choke-point data
- **Employers** deciding WFH advisories on flood days

## Why This Is Hackathon-Sized

- **No AI** — crowd pins + decay math + open routing
- **Well-defined data model** — reports, pins, rainfall cells, choke points
- **Open data + open maps** — IMD + OSM + OSRM, zero API keys
- **Seasonal urgency** — every monsoon regenerates the user base
- **Clear success metric** — "commuters rerouted around flooded stretches per rain event"

## MVP Timeline

| Week | Focus | Deliverable |
|------|-------|-------------|
| Week 1 | Report model + map | Photo + depth + GPS pins on a live map |
| Week 2 | Decay + corroboration | Aging pins fade; 2+ reports confirm a stretch |
| Week 3 | Safe rerouting | OSRM avoidance routing for 1 pilot city |
| Week 4 | Rainfall fusion | IMD overlay + "what's coming" panel |
| Week 5 | Choke-point log | Drain/encroachment pins + RWA export |
| Week 6 | Pilot + polish | One city, one monsoon week, 200+ reports |

## Risks

| Risk | Mitigation |
|------|------------|
| Stale reports misroute people | Time-decay pins aggressively; show report age on every pin |
| Fake or joke reports | Corroboration threshold; photo required; RWA moderator role |
| Coverage gaps in poor areas | SMS fallback for reports; RWA seeding in pilot |
| Routing liability if someone floods anyway | Advisory framing, never "safe route" guarantees |
