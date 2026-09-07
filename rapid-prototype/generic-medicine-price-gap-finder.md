---
track: rapid-prototype
status: published
---

# Generic Medicine Price-Gap Finder

> **Category:** Public Health | Health Access (India)
> **Build time:** 3–5 weeks (solo developer)

## The Problem

Medicines account for roughly two-thirds of Indians' out-of-pocket health spending — and for many prescriptions a bioequivalent generic costs a fraction of the branded price. The government's Jan Aushadhi scheme (targeting 25,000 stores by 2027) exists to close this gap, but a Department of Pharmaceuticals study flags doctor apathy and supply-chain bottlenecks, while patients at kendras in Ranchi and Ludhiana report empty shelves and forced purchases at private pharmacies. The core failure is information: at the pharmacy counter, nobody tells the patient that the Rs 180 branded strip has a Rs 35 identical generic, or which nearby Jan Aushadhi kendra stocks it. Doctors prescribe brands, pharmacists dispense what they stock, and the price gap stays invisible.

## Current Solutions and Limitations

| Approach | Limitations |
|----------|-------------|
| Ask the pharmacist | Stocks what has margin; no incentive to suggest cheaper generics |
| 1mg / PharmEasy listings | Show branded prices; generic substitution not the default flow |
| Jan Aushadhi store list | Directory with no price comparison and no stock truth |
| Doctor's prescription | Brand names by habit; no cost discussion |
| Price-comparison blogs | Static articles; can't answer "my prescription, my locality" |

## What to Build

- **Prescription scanner**: photograph a prescription → extract branded drug names + dosages (OCR + drug-name matching)
- **Generic equivalent + savings math**: cheapest bioequivalent generic, branded price vs generic price, exact rupee savings per strip and per month
- **Kendra directory**: nearest Jan Aushadhi stores with contact details and reported stock hints (clearly labeled crowd-reported, never promised)
- **Substitution card**: patient shows the doctor/pharmacist a card — "same molecule, same dose, Rs X cheaper" — shifting the counter conversation
- **Chronic-care tracker**: monthly savings ledger for diabetes, hypertension, thyroid patients on lifetime medication

## Tech Stack

| Component | Choice | Why |
|-----------|--------|-----|
| Backend | Python FastAPI | Drug matching + price math API |
| Drug DB | Open drug-equivalence dataset (seeded) + PMBI product list | Molecule-to-brand mapping |
| OCR | Tesseract / cloud OCR | Prescription text extraction |
| Database | PostgreSQL | Price records, kendra directory, savings ledgers |
| Frontend | React + Tailwind, mobile-first | Counter-side usage on phones |
| Deployment | Railway / Fly.io | Single container deploy |

## Stakeholders

- **Crores of chronic-disease patients** paying lifetime medication costs out of pocket
- **Elderly patients** on fixed incomes with multi-drug prescriptions
- **Jan Aushadhi kendras** gaining footfall from directed demand
- **Doctors open to generic prescribing** who lack a patient-facing tool
- **Health NGOs** running medicine-affordability programs

## Why This Is Hackathon-Sized

- **No AI training** — OCR + lookup tables + arithmetic
- **Well-defined data model** — molecules, brands, prices, kendras, savings
- **Anchor datasets exist** — PMBI product lists, state drug price-comparison publications
- **Clear success metric** — "rupees saved per prescription scanned"
- **Demo-friendly** — scan → savings in under a minute

## MVP Timeline

| Week | Focus | Deliverable |
|------|-------|-------------|
| Week 1 | Drug-equivalence DB | Top 100 molecules mapped to brands + generics |
| Week 2 | Price engine + scanner | OCR prescription input, savings math |
| Week 3 | Kendra directory | Nearest-store finder for 1 pilot city |
| Week 4 | Substitution card + tracker | Shareable card; monthly savings ledger |
| Week 5 | Pilot + polish | 100 prescriptions scanned, savings measured |

## Risks

| Risk | Mitigation |
|------|------------|
| No live stock truth at kendras | Never promise availability — label all stock info crowd-reported with timestamps |
| OCR errors on handwritten prescriptions | Confirm extracted names with the user before pricing; manual entry fallback |
| Bioequivalence disputes | Cite the molecule + IPC standards; frame as information, not medical advice |
| Price data goes stale | Version prices with effective dates; crowd correction flow |
| Not a doctor | Every output labeled as price information, with "consult your doctor before switching" |
