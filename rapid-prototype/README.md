# ⚡ Rapid Prototypes

**20 non-AI ideas** that can be built solo in 2-6 weeks — zero AI, zero computer vision, maximum impact.

---

## Why This Track

Not every real-world problem needs AI. Some of the highest-impact tools are **pure data engineering, CRUD, maps, messaging, and workflow logic** — perfectly scoped for weekend hackathons, solo development, or first-time open-source contributors.

Each of these solves a pressing problem for **millions of underserved users** using technology that already works reliably.

## The Problems

| # | Problem | Type | Build Time | Difficulty | Impact |
|---|---------|------|-----------|------------|--------|
| 01 | [Village Grain Bank Manager](village-grain-bank-manager.md) | WhatsApp + CRUD + Inventory | 2-3 weeks | ★☆☆☆☆ | 500M+ smallholder farmers |
| 02 | [Medicine Stock Visibility](medicine-stock-visibility.md) | WhatsApp/SMS + Inventory | 2-4 weeks | ★☆☆☆☆ | 100K+ rural clinics |
| 03 | [Infrastructure Defect Reporter](infrastructure-defect-reporter.md) | Maps + Workflow + Escalation | 3-4 weeks | ★★☆☆☆ | 500+ city governments |
| 04 | [Procurement Data Quality Monitor](procurement-data-quality-monitor.md) | Data Pipeline + Dashboard | 3-4 weeks | ★★☆☆☆ | 50+ country transparency |
| 05 | [Informal Worker Skills Passport](informal-worker-skills-passport.md) | Offline Mobile + QR + Verification | 4-6 weeks | ★★★☆☆ | 15-20M informal workers |
| 06 | [School Resource Transparency Map](school-resource-transparency-map.md) | Offline Forms + Maps + Dashboards | 4-6 weeks | ★★★☆☆ | 100K+ schools tracked |
| **07** | [Annapurna — PDS Tracker](annapurna-pds-tracker.md) | WhatsApp + Maps + API Integration | 4-6 weeks | ★★★☆☆ | 800M PDS beneficiaries |
| **08** | [RathLink — Waste Worker Platform](rathlink-waste-worker-platform.md) | QR + Offline Mobile + Ledger | 4-6 weeks | ★★★☆☆ | 1.5M informal waste workers |
| **09** | [BhuLekh — Land Records App](bhulekh-land-records-app.md) | API Search + Maps + Documents | 3-4 weeks | ★★☆☆☆ | 200M+ landholding households |
| **10** | [Setu — Government Form Assistant](setu-government-form-assistant.md) | Form Engine + DigiLocker + Workflow | 3-4 weeks | ★★☆☆☆ | 1.4B Indian citizens |
| **11** | [JalSathi — Water Testing Network](jalsathi-water-testing-network.md) | Maps + SMS + Crowdsourcing | 4-6 weeks | ★★★☆☆ | 100M+ exposed to contaminated water |
| **12** | [Emergency Alert Mesh Network](emergency-alert-mesh-network.md) | LoRa + ESP32 + Solar | 4-6 weeks | ★★★☆☆ | Disaster-prone rural districts |
| **13** | [Blood Availability & Donor Network](blood-availability-donor-network.md) | WhatsApp + e-RaktKosh | 4-6 weeks | ★★★☆☆ | 14-15M units needed/yr |
| **14** | [Farm-Gate Price Discovery Board](farm-gate-price-discovery-board.md) | SMS + Twilio + CRUD | 3-4 weeks | ★★☆☆☆ | 146M farm holdings |
| **15** | [Rental Deposit & Tenancy Assistant](rental-deposit-tenancy-assistant.md) | CRUD + Photo Evidence + Doc Gen | 3-4 weeks | ★★☆☆☆ | ₹1.26L Cr locked deposits |
| **16** | [Flood-Depth Mapper & Safe Routing](monsoon-flood-depth-mapper.md) | Maps + Crowdsource + IMD | 4-6 weeks | ★★★☆☆ | Crores of monsoon commuters |
| **17** | [Generic Medicine Price-Gap Finder](generic-medicine-price-gap-finder.md) | OCR + Price Engine + Directory | 3-5 weeks | ★★☆☆☆ | Crores paying OOP for medicines |
| **18** | [E-Waste Pickup with EPR Trail](household-ewaste-pickup-epr.md) | Booking + Marketplace + Ledger | 4-6 weeks | ★★★☆☆ | $1.5B informal recycling chain |
| **19** | [Stray-Bite & Sterilization Tracker](stray-bite-sterilization-tracker.md) | Maps + Crowdsource + PEP Finder | 4-6 weeks | ★★★☆☆ | 47L+ bite cases/yr |
| **20** | [Power-Cut Compensation Claimer](powercut-compensation-claimer.md) | Outage Log + Claim Gen | 2-4 weeks | ★★☆☆☆ | Crores of DISCOM consumers |
| **21** | [Bus Stop Infrastructure Audit](bus-stop-infrastructure-audit.md) | Maps + Crowdsource + OSM | 3-4 weeks | ★★☆☆☆ | Daily bus riders in every city |
| **22** | [Community Fridge Expiry & Sharing Tracker](community-fridge-expiry-tracker.md) | QR + Inventory + Expiry Alerts | 2-3 weeks | ★☆☆☆☆ | Neighbourhoods with community fridges |

## Quick Start

| Time Available | Pick This |
|---------------|-----------|
| **24-48 hour hackathon** | [Village Grain Bank Manager](village-grain-bank-manager.md) or [Medicine Stock Visibility](medicine-stock-visibility.md) |
| **Weekend + follow-up** | [Infrastructure Defect Reporter](infrastructure-defect-reporter.md) or [Procurement Data Quality Monitor](procurement-data-quality-monitor.md) |
| **4-6 week sprint** | [Informal Worker Skills Passport](informal-worker-skills-passport.md) or [School Resource Transparency Map](school-resource-transparency-map.md) |
| **India civic sprint** | [BhuLekh](bhulekh-land-records-app.md) (3-4w) or [Setu](setu-government-form-assistant.md) (3-4w) — state API integration |

## Tech Stack Patterns

Most of these use the same proven stack:
- **Backend:** Node.js / Python + PostgreSQL + Supabase
- **Messaging:** Twilio WhatsApp Business API + SMS
- **Mobile:** React Native (offline-first with SQLite)
- **Maps:** Mapbox / Leaflet
- **Auth:** Supabase Auth or simple phone-based

## Why No AI?

These problems are intentionally AI-free:
1. **Lower barrier to entry** — Pure engineering, no ML expertise needed
2. **More reliable** — Deterministic systems for life-critical inventory/health data
3. **Faster to ship** — No model training, no data collection pipeline
4. **Offline-first** — Runs where internet is unreliable
5. **Rapidly prototypeable** — Cursor/Claude can scaffold the entire app in one session

## Monetization Patterns

All follow **open-core models**:
- **Free** — For end-users (farmers, workers, citizens)
- **Paid** — B2G (governments), B2B (NGOs, ethical employers)
- **Range** — $10-200K/year per entity
