# Sumith Singh — Triage Brief

## Identity
Enterprise Account Executive / Sr. Manager - Sales. About 7 years in tech sales (since 2019), about 10 in sales overall. Bengaluru only (IST).

## Target Archetypes

| # | Archetype | What they buy (your proof) |
|---|-----------|----------------------------|
| 1 | **Enterprise Account Executive (AI / SaaS / GenAI)** | Full-cycle enterprise selling; 140% of a ₹8 Cr quota on Inference & Agentic AI at Paytm |
| 2 | **Senior Manager - Enterprise Sales (AI / GenAI)** | Owns Paytm's enterprise AI portfolio quota; cross-functional deal teams |
| 3 | **Strategic Account Executive (SaaS)** | C-suite relationships, multi-stakeholder deals, Fortune 500 SaaS at Radancy |

Analog titles that also count: Account Director, Enterprise Account Manager, Key Account Manager (enterprise tech), Senior AE.

## Proof Points (use exact metrics in matching)
- Paytm: 140% of a ₹8 Cr annual quota; ₹1–4 Cr ACV deals in Inference and Agentic AI
- Radancy: 110–120% of a $1M+ annual target; $80K–$150K ACV deals; India + Singapore
- Radancy: ROI business cases to C-suite improved meeting-to-deal conversion by 35%
- HackerEarth: revived dormant opportunities, +25% active opportunities in two quarters

## Comp Strategy
| Target | Requirement |
|--------|-------------|
| ~₹35,00,000 / year | Bengaluru |

**No hard floor set yet.** Flag roles whose stated comp is clearly below target; do not FAIL on comp alone.

## Location Scoring
- Bengaluru (on-site, hybrid or remote) → **5.0**
- Remote in India, working from Bengaluru → **5.0**
- Requires relocation outside Bengaluru → **1.0**
- High travel (>25%) → **deduct 0.5**

## Hard DQ Criteria — instant FAIL (< 3.0)
- Role requires relocating out of Bengaluru
- Not a sales role (e.g. pure marketing, customer support, engineering)
- Entry-level SDR/BDR roles
- Real estate or non-technology sales

## Quick Scoring Guide

Bands are relative to `triage_threshold` (`config/profile.yml → pipeline.triage_threshold`,
default **3.5**, which is `TRIAGE_PASS_MIN` in `lib/score-action.mjs`), matching the verdict table in `modes/triage.md`. A score at or
above the threshold is PASS. From the Maybe floor (3.0) up to that line is MARGINAL.

| Score | Verdict | What it means |
|-------|---------|---------------|
| ≥ threshold (default 3.5) | **PASS** | Clears the bar — strong archetype + comp + location, gaps bridgeable |
| 3.0 – (threshold − 0.1) | **MARGINAL** | Borderline — shown to user as one line |
| < 3.0 | **FAIL** | Does not clear the bar — filtered |

## Soft Red Flags (−0.5 each, additive)
- SMB-only or inside-sales role (step down from enterprise)
- Territory entirely outside India/APAC
- Non-technology product

## Priority Override List — always return PASS regardless of score
- (none yet)
