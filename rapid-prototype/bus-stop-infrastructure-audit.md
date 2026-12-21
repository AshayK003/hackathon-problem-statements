---
track: rapid-prototype
status: published
---

# Bus Stop Infrastructure Audit

> Riders know which stops have no shade, no light, and no bench. The city's asset register almost never does.

## The Problem

Bus stops are where public transport succeeds or fails for the people who wait in the sun, the rain, and the dark. Yet transit agencies' stop inventories are famously stale: stops exist in the schedule feed that have no pole, no shelter, and no sign; stops riders actually use were never mapped at all. Accessibility audits, shelter-concession contracts, and lighting complaints all end up arguing from anecdote because nobody has a current, ground-truthed inventory.

Crowdsourced map data already holds much of the raw material — OpenStreetMap carries stop nodes, shelters, and benches across most cities — but it goes stale exactly like the official register. What is missing is a lightweight audit loop: give riders and volunteers a 60-second reporting flow for "this stop" (photo + five taps: sign present? shelter? bench? light working? step-free access?) and write the verified result back as structured map tags the whole ecosystem can reuse.

## Current Solutions and Limitations

| Approach | Limitations |
|---|---|
| Agency asset registers | Updated on contract cycles, not on the ground; missing informal stops riders use daily |
| OSM data imported once | Decays immediately; no maintenance loop keeps tags current |
| Complaint hotlines | Complaints filed, never aggregated into an inventory or a fix-list |
| One-off accessibility surveys | Expensive, point-in-time, unpublished raw data |

## What to Build

A **mobile web audit app** (no install) for one stop at a time:

- **Find a stop** — search the map (from OpenStreetMap/Overpass) or scan a QR sticker placed at the stop
- **60-second audit** — photo plus taps: sign present/legible, shelter, seating, lighting working, step-free boarding area, timetable displayed, cleanliness
- **Write-back queue** — verified audits queue as map-tag updates (reviewable diffs) back to OpenStreetMap, and simultaneously as agency fix-list items
- **Coverage map** — city dashboard of audited vs stale vs missing stops; "audit my route" checklists for volunteers
- **Fix tracking** — when an agency repairs a flagged item, a re-audit closes the loop and the fix timestamp is recorded

Pure CRUD + map calls — no AI, no computer vision, no routing engine.

## Tech Stack

| Component | Choice | Why |
|---|---|---|
| Frontend | Next.js (PWA) + Leaflet/OpenStreetMap tiles | Works on cheap Androids; installs nothing |
| Backend | Next.js API routes | One deploy for app + audit-ingest API |
| Database | PostgreSQL (via Supabase or Neon) | Relational stop/audit/fix records; PostGIS ready |
| Map data | OpenStreetMap + Overpass API | Live stop inventory to audit against |
| Deployment | Vercel or Railway | Zero-ops for a single-city pilot |

## Stakeholders

- **Daily bus riders**, especially women, elderly, and disabled passengers dependent on stop quality
- **Transit agencies** needing a defensible stop inventory for shelter/light contracts
- **OSM communities** who gain verified, current stop tags
- **Accessibility auditors and urban NGOs** running citizen audits

## Why This Is Hackathon-Sized

- **CRUD + geolocation** — audits are small structured records; no ML anywhere
- **Live data already exists** — Overpass serves the stop inventory; the app adds the audit loop on top
- **One city, one corridor first** — a single bus route's stops ship in a weekend
- **Immediate public output** — every audit improves a public map the same day

## MVP Timeline

| Week | Focus | Deliverable |
|---|---|---|
| Week 1 | Stop lookup + audit form | Search/nearest stop, photo + tap audit, stored in Postgres |
| Week 2 | Write-back + coverage dashboard | OSM update queue, city coverage map, fix-list export (CSV) |
| Week 3 | Route campaigns + polish | "Audit my route" checklists, re-audit flow for fixes, shareable stop cards |

## Monetization

| Model | Details |
|---|---|
| NGO/city contracts | Audit campaigns for accessibility or shelter-concession monitoring |
| Transit-agency data licensing | Verified stop inventory feeds for agencies whose registers are stale |
| Sponsored audits | Shelter advertisers fund stop-condition audits as brand-safety reporting |

**Target:** One city's full stop inventory audited by volunteers in a single campaign season, then sell the maintenance loop to the agency.

## Long-Term Vision

A continuously verified layer over the world's bus-stop maps: every stop re-audited on a rolling cycle, change detection feeding agencies' maintenance queues automatically, and rider-facing apps showing not just where the bus stops — but whether there's somewhere to stand while waiting.

## Risks

| Risk | Mitigation |
|---|---|
| Low volunteer coverage outside centre-city | Route-based campaigns and university/club partnerships; prioritise high-ridership stops |
| Vandalised or fake audit reports | Photo-required audits, reviewer queue before map write-back, contributor reputation |
| OSM edit conflicts | Queue diffs for human review; never auto-write to the public map |
| Sticker QR codes removed | Search-by-map and GPS-nearest stop as equal first-class entry paths |
