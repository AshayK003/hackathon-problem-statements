---
track: rapid-prototype
status: published
---

# Household E-Waste Doorstep Pickup with EPR Trail

> **Category:** Environment | Circular Economy (India)
> **Build time:** 4–6 weeks (solo developer)

## The Problem

India's e-waste recycling industry is worth $1.5 billion — and over 90% of it runs through the informal sector, where workers dismantle devices with bare hands, breathing toxic fumes and suffering daily cuts and infections for meagre pay. Meanwhile the other end of the chain is broken too: households hoard dead phones, chargers, and appliances because disposing of them responsibly takes effort — the kabadiwala pays little for electronics and the formal recycler is unreachable. The E-Waste Management Rules (2022) put Extended Producer Responsibility on brands, but the consumer-to-formal-recycler pipeline barely exists. Toxic waste flows to the most vulnerable hands because the convenient option and the safe option are different options.

## Current Solutions and Limitations

| Approach | Limitations |
|----------|-------------|
| Kabadiwala sale | Pays scrap rates; e-waste joins the informal toxic chain |
| Brand take-back programs | Buried in support pages; pickup rarely offered |
| Municipal collection drives | Annual, publicity-led, negligible coverage |
| NGO e-waste camps | City-specific, event-based, no continuity |
| Hoarding at home | The default — drawers of dead electronics everywhere |

## What to Build

- **Doorstep pickup booking**: list dead electronics → scheduled pickup by an authorized recycler in your area
- **Authorized recycler directory**: CPCB-registered recyclers by city with accepted item categories and safe-handling scores
- **EPR credit trail**: each pickup logged against the brand's EPR obligation — brands see verified collection volumes
- **Fair-price estimator**: transparent per-category payouts so households aren't lowballed and informal diversion loses its margin
- **Bulk drives**: RWAs and offices schedule collection camps; leaderboard across societies

## Tech Stack

| Component | Choice | Why |
|-----------|--------|-----|
| Backend | Python FastAPI | Booking + marketplace + ledger |
| Database | PostgreSQL | Pickups, recyclers, EPR ledger entries |
| Maps | Leaflet + OpenStreetMap | Recycler coverage + pickup zones |
| Messaging | Twilio WhatsApp + SMS | Pickup confirmations on the channel users have |
| Frontend | Next.js + Tailwind | Booking flow + recycler directory |
| Deployment | Railway / Fly.io | Single container deploy |

## Stakeholders

- **Urban households** hoarding dead electronics in drawers
- **CPCB-authorized recyclers** starved of formal feedstock
- **Brands with EPR targets** needing verified collection volumes
- **Informal e-waste workers** — formalization pipeline, not displacement
- **RWAs and corporate offices** running bulk collection drives

## Why This Is Hackathon-Sized

- **No AI** — booking + directory + ledger workflows
- **Well-defined data model** — items, pickups, recyclers, EPR entries
- **Anchor registry exists** — CPCB authorized-recycler lists seed the directory
- **Proven adjacent pattern** — kabadiwala booking apps validate the UX; this adds the formal layer
- **Clear success metric** — "kg of e-waste diverted from informal to authorized channels"

## MVP Timeline

| Week | Focus | Deliverable |
|------|-------|-------------|
| Week 1 | Recycler directory | Seeded CPCB list for 1 pilot city + coverage map |
| Week 2 | Booking flow | Item listing → slot → WhatsApp confirmation |
| Week 3 | Pickup + payout loop | Recycler app view; payout estimator |
| Week 4 | EPR ledger | Per-brand collection volumes + verification fields |
| Week 5 | Bulk drives | RWA camp scheduling + leaderboard |
| Week 6 | Pilot + polish | 2 recyclers, 100 pickups, diversion weighed |

## Risks

| Risk | Mitigation |
|------|------------|
| Recycler coverage thin outside metros | Start single-city; static directory honestly shows gaps |
| Households expect kabadiwala cash | Fair-price estimator sets expectations; frame payout + convenience + safety |
| EPR ledger gaming (fake volumes) | Pickup evidence (photos, weights); recycler authorization checks |
| Informal worker displacement concerns | Partner model: onboard kabadiwalas as collection agents for formal channel |
