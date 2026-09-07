---
track: india-impact
status: published
---

# Senior Fraud Shield — Digital Arrest Defense for the Elderly

> "Fraudsters posing as CBI officers put victims on video calls for days, watching them over their phones until life savings are transferred. Nearly 3 lakh complaints, over Rs 4,000 crore lost in three years — and the prime targets are elderly parents living alone."

## The Problem

India's "digital arrest" scam has become one of the country's most devastating cyber frauds. Callers impersonating CBI, Narcotics, Customs, or TRAI officers accuse the victim of money laundering or a parcel containing drugs, then hold them on continuous video calls — sometimes for days — forbidding contact with family while "verifying" bank accounts. Government data counts 297,727 complaints and over Rs 4,000 crore lost in three years. Senior citizens living apart from their children are the prime targets: a BBC investigation documented a neurologist held under psychological siege for a week, and cybersecurity professionals report finding their own elderly parents withdrawn and tense after such calls.

The enforcement response — CBI searches across 89 locations in 20 states, Supreme Court pressure for a dedicated law — chases criminals whose infrastructure sits largely offshore. Prevention at the family level barely exists: the single most important fact ("there is no such thing as a digital arrest under Indian law") still hasn't reached most households, and there is no tool that turns a panicked moment into a verified check before money moves.

## Why Existing Solutions Fail

| Approach | Limitation |
|----------|-----------|
| 1930 helpline / cybercrime.gov.in | Reactive — used after money is already gone |
| Truecaller / spam tagging | Flags spam, not authority-impersonation scripts victims trust |
| Police awareness campaigns | One-way messaging; doesn't intervene during the call |
| Bank transaction alerts | Fire after the transfer; no family circuit-breaker |
| Family WhatsApp warnings | Forwarded advisories nobody rehearses; forgotten in panic |

## What to Build

- **Duress checklist**: victim (or family member on a parallel call) answers 5 yes/no questions — "Are they on video?", "Did they forbid you from calling family?", "Are they asking for a transfer to 'verify'?" — 3+ yes = scam verdict in plain language
- **Family alert graph**: one tap notifies 2-3 trusted contacts with the caller details and a "call me now, don't let me transfer" flag
- **Scam-drill simulator**: interactive rehearsals of the actual digital-arrest script in Hindi + regional languages so elderly users recognize it before it happens
- **Authority-impersonation explainer**: 60-second audio briefs — no CBI officer arrests over video call, no real agency demands secrecy from family
- **Post-incident pack**: auto-drafted 1930 complaint + bank hold request with the evidence checklist (call recordings, UTR numbers, screenshots)

**MVP time estimate**: 4–6 weeks

## Stakeholders & Users

- **~3 lakh** recorded complainants (actual victim count far higher — most never report)
- **Rs 4,000+ crore** lost over three years
- **Elderly parents** in nuclear-family households across urban and semi-urban India
- **Adult children** living in different cities — the alert-graph users
- **State cyber cells** and the 1930 helpline system

## Data Sources

| Source | Description |
|--------|-------------|
| [cybercrime.gov.in](https://cybercrime.gov.in/) | National cybercrime reporting portal; complaint categories |
| [1930 helpline](https://cybercrime.gov.in/Webform/Crime_ReportAnonymously.aspx) | Financial fraud reporting workflow to mirror |
| [NCRB Crime in India](https://ncrb.gov.in/) | Annual cybercrime statistics for trend baselines |
| [PIB releases](https://pib.gov.in/) | Government advisories on digital-arrest fraud |

## Key Papers

1. ORF (2026). *Digital Arrest Scams and the Limits of Domestic Enforcement*. Observer Research Foundation.
2. News18 / Government data (2026). *297,727 complaints, Rs 4,000cr lost in 3 years*.
3. BBC (2026). *'You are under digital arrest': Inside a scam looting millions from Indians*.
4. The Hindu (Sep 2026). *CBI's nationwide crackdown and the Supreme Court's continuing oversight*.

## Open Source Adjacencies

- Truecaller SDK — Spam-score APIs for the call-screening layer
- Scam-call script corpora — Community-maintained fraud-script datasets for drill content
- KaviKrishi-style IVR builders — Prior art for low-literacy voice interfaces

## Success Criteria

- [ ] Duress checklist reaches a verdict in under 60 seconds
- [ ] Family alert delivers to 3 contacts within 30 seconds of trigger
- [ ] Drill simulator covers the 5 most-used impersonation scripts (CBI, Customs, TRAI, courier-drugs, money-laundering)
- [ ] Hindi + 4 regional languages at launch
- [ ] 500 families complete at least one drill in pilot

## Skills Needed

- Mobile-first web development (React / lightweight PWA — must work on parents' phones)
- Twilio / WhatsApp Business API for family alerts
- Hindi + regional language content design (audio-first for low digital literacy)
- Basic familiarity with cybercrime reporting flow (1930, cybercrime.gov.in)

## Risks

- Panicked users may not open an app mid-scam — drills and family alerts matter more than the checklist itself
- Scam scripts evolve; drill content needs quarterly updates from cyber-cell advisories
- False confidence risk — tool must never claim it can "verify" a caller, only flag scam patterns
- Elderly UX must be ultra-simple: large text, audio-first, no login friction
