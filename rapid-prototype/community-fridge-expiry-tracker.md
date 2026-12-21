---
track: rapid-prototype
status: published
---

# Community Fridge Expiry & Sharing Tracker

> Surplus food sits in a fridge three streets away from a family skipping dinner. The logistics between them are a paper register and good intentions.

## The Problem

Community fridges — unlocked refrigerators where shops, restaurants, and households leave surplus food for anyone to take — run on goodwill and paper lists. The failure modes are mundane and constant: food expires unnoticed and gets thrown away, donors don't know what's needed or already overstocked, takers can't tell what's fresh, and the volunteers hosting a fridge burn out reconciling a notebook nobody else can read.

Food-redistribution giants operate polished logistics for large donors. The neighbourhood fridge — the most human-scale part of the system — still runs on trust and memory, and its waste and stock-outs are invisible to everyone.

## Current Solutions and Limitations

| Approach | Limitations |
|---|---|
| Paper register in the fridge door | Single copy, out of date, illegible to newcomers |
| WhatsApp/Telegram group posts | Photos scroll away; no expiry discipline; no stock view |
| Shared spreadsheet | Requires accounts and discipline volunteers don't have |
| Large food-redistribution platforms | Built for supermarket-scale donors, not a corner-shop fridge |

## What to Build

A **QR-first web app** (no install, works on any phone camera) for one fridge at a time:

- **Donate in 20 seconds** — add an item: photo, category, quantity, expiry date (most items pre-filled from a small catalogue)
- **Live fridge board** — what's inside right now, sorted by expiry ("use today" first), visible from the QR code on the door
- **Expiry alarms** — hosts get nudged before items expire; expired items auto-flag for removal with a one-tap cleanup flow
- **Needs list** — hosts pin what's wanted (milk, eggs, bread); donors see it before shopping
- **Tally without surveillance** — anonymous in/out counts per day so hosts can report impact without tracking who took what

Pure inventory CRUD with dates — no AI, no recommendation engine.

## Tech Stack

| Component | Choice | Why |
|---|---|---|
| Frontend | Next.js PWA (static-first) | QR entry, instant load on cheap phones |
| Backend | Next.js API routes | One deploy |
| Database | PostgreSQL (via Supabase or Neon) | Item/expiry/host records with relational integrity |
| Notifications | WhatsApp/SMS via Twilio (host alerts only) | Hosts act on alerts where they already are |
| Deployment | Vercel | Zero-ops free tier for a single-fridge pilot |

## Stakeholders

- **Fridge hosts** (cafés, community centres, places of worship) carrying the daily reconciliation burden
- **Food donors** — households and small shops wanting a frictionless drop-off
- **Anyone who needs food** — takers who currently gamble on what's inside
- **Food-surplus networks** (e.g. The Felix Project in the UK) coordinating many small fridges

## Why This Is Hackathon-Sized

- **Inventory CRUD with dates** — items, expiries, and tallies; nothing algorithmic
- **QR is the whole UX** — scan, see board, add or take; no accounts for takers
- **Single-fridge scope** — multi-fridge networks are a Phase 2 concern, explicitly
- **Deployable this weekend** — one real fridge, one QR sticker, real users by Monday

## MVP Timeline

| Week | Focus | Deliverable |
|---|---|---|
| Week 1 | Item register + live board | Donate flow with expiry capture; public fridge page via QR |
| Week 2 | Expiry discipline | "Use today" sorting, host alerts, expired-item cleanup flow |
| Week 3 | Needs list + tallies | Wanted-items pinning; anonymous in/out counters and a host weekly summary |

## Monetization

| Model | Details |
|---|---|
| Host subscription (networks) | Multi-fridge networks pay per fridge for dashboards and reporting |
| CSR food-waste programmes | Retailers sponsor neighbourhood fridge networks against ESG waste targets |
| Municipal cleanliness grants | Cities co-fund fridges as waste-reduction infrastructure |

**Target:** Free for single fridges forever; charge networks (10+ fridges) for coordination tooling.

## Long-Term Vision

A federation of neighbourhood fridges with live stock visible across a city: donors route surplus to wherever the board shows need, hosts coordinate pickups across sites, and the expiry discipline that today lives in one volunteer's head becomes the default behaviour of the network.

## Risks

| Risk | Mitigation |
|---|---|
| Food-safety liability for expired items | Hard expiry flags, auto-removal prompts, clear host-responsibility terms |
| Phone/data inequality for takers | QR board readable without login; printable daily stock sheet for analog fallback |
| Donor spam (junk food dumping) | Host-approved categories per fridge; hide unapproved photos pending host tap |
| Volunteer burnout shifts to the app | Host tasks batched into one daily digest, never real-time interruptions |
