# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project State

Demand generation analytics project for PPC campaign management on Google Ads. Serves SMB employment legislation services across Canadian provinces. Hybrid business model (marketing generates qualified leads → sales-led close). ~$20k CAD AOV, ~9-day sales cycle, ~$10-11k/day ad spend across 17 campaigns.

## Conversion Tracking Architecture

- **Primary bidding signal:** Delacon call tracking (offline conversion import, manual CSV upload next-day, ~649 leads/day) — responsible for 80% of leads and 70% of revenue
- **Secondary (observational):** Salesforce OCI (automated API integration, "pitched" → meeting booked → closed won), web form leads, Google forwarding calls
- **Key risk:** 100% of Smart Bidding primary signal depends on Delacon. Removing it would cause ~56% conversion volume drop and double CPA ($861 → $1,931), confirmed via structured A/B experiment (p<0.001)
- **GCLID match rate:** ~80% with Delacon, drops to 30-50% without — severely impairing call conversion tracking

## Related Skill: grill-me-demand-gen

A CMO-level demand generation diagnostic partner. Invoke via `/grill-me-demand-gen` or trigger phrases like "grill me on demand gen", "pressure test my strategy", "analyze this marketing situation".

**Use for:** attribution/tracking analysis, budget reallocation, channel strategy, lead quality or funnel efficiency problems, CRM/automation integration issues, demand gen builds or restructures, pipeline economics.

**Do NOT use for:** general marketing Q&A, copywriting, content creation, campaign execution, or platform how-to questions.

## Key Decisions & Insights

### Delacon Removal Experiment (confirmed Q2 2026)
- **Decision required:** Remove Delacon call tracking to fix page-load speed and phone routing delays, and eliminate manual next-day OCI CSV uploads. Risk: losing the primary Smart Bidding signal.
- **Experiment result:** ~55% conversion drop, 122% CPA increase, confirmed across two pause periods with recovery validation (p<0.001, Cohen's d=6.9). See `docs/delacon-removal-experiment.md`.
- **SF downstream impact:** No significant impact on SF Qualified Leads (p=0.62) or Meeting Booked (p=0.84) — the GA conversion drop is primarily a tracking gap, not real demand destruction.
- **Smart Bidding confidence collapse:** IS Lost to Rank increased 60.6% → 72.2% (+19%, p=0.0003), IS Lost to Budget decreased 28.4% → 17.0% (-40%, p=0.0005) during pauses. Rank/budget ratio nearly doubled (2.1x → 4.3x), proving Delacon removal degrades auction competitiveness beyond the tracking gap.
- **All 17 campaigns <50 conv/month** — below the Smart Bidding statistical floor. Switching to Maximize Conversions with CPA cap should happen *before* any tracking cutover, not after.
- **GCLID match rate drops from 80% to 30-50%** without Delacon — a secondary impact that compounds the volume loss.
- **AB Labour Board** campaign was an outlier (barely affected) — understanding why may reveal a more resilient conversion path.
- **Recommendation options:** (A) lightweight call tracking bridge, (B) structured bidding migration with 2-4 week signal overlap, (C) post-cutover Maximize Conversions switch (riskiest).

## Project Structure

```
docs/                     # Analytical artifacts and reference documents
├── delacon-removal-experiment.md
└── offline-conversion-volume-drop.md
```
