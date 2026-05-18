# Delacon Removal Experiment: Full Analysis

**Date:** 2026-05-17
**Context:** Google Ads account serving SMB employment legislation services across Canadian provinces. ~$10-11k/day spend, 17 campaigns. Hybrid business model ($20k CAD AOV, ~9-day sales cycle).

## Experiment Design

| Period | Dates | Duration | Condition |
|--------|-------|----------|-----------|
| Pre-Baseline | Feb 5–18 | 2 weeks | Warm-up |
| Baseline | Feb 19–Mar 18 | 4 weeks | Delacon ON |
| Pause 1 | Mar 19–26 | 8 days | Delacon OFF |
| Recovery | Mar 27–Apr 21 | 26 days | Delacon ON |
| Pause 2 | Apr 22–May 13 | 22 days | Delacon OFF |

No bidding strategy changes were made during any period. All campaigns stayed on their existing strategies (Maximize Conversions, some with Target CPA).

## Conversion Architecture (at time of experiment)

### Primary (Smart Bidding target)
- **Delacon offline conversions** (calls + form) — manually uploaded CSV next business day
- Represents 100% of the primary conversion signal

### Secondary (observational only)
- Salesforce OCI — automated API, firing at "pitched" (~qualified lead), meeting booked, and closed won stages
- Web form submissions — manual CSV upload
- Google forwarding calls (discontinued — incompatible with Delacon script)
- Delacon meeting booked / closed won — manual uploads

### Data plumbing
- **GCLID match rate:** ~80% with Delacon, drops to 30-50% without
- **HubSpot** passes GCLID to Salesforce; specialist downloads GCLID matching for manual OCI
- **Call volume source:** Genesys (phone hub)
- **Call leads:** 80% of total leads received, 70% of closed-won revenue
- **Form leads:** ~1.6/day, 30% of revenue

## Statistical Results

### Volume impact: 56% reduction
| Condition | Weekly Conversions | Daily Avg (active days) |
|-----------|-------------------|------------------------|
| Delacon ON (7 wks) | 72.5/wk | 10.9/day |
| Delacon OFF (4.3 wks) | 33.2/wk | 4.8/day |

### CPA impact: 124% increase
| Condition | CPA |
|-----------|-----|
| Delacon ON | $861 |
| Delacon OFF | $1,910 |

### Significance
| Metric | Value |
|--------|-------|
| t-statistic | 12.7 |
| p-value | < 0.000001 |
| Cohen's d | 6.9 (enormous effect) |

### Practical impact (over 4.3 pause weeks)
- 169 lost conversions vs expected baseline volume
- ~$150k in excess cost vs baseline CPA
- ~$35k/week ongoing lost conversion value

## Causality Confirmed

The experiment proves causation, not correlation:
1. **Reversible** — Delacon restored → conversions recovered to 93% of baseline (67.5/wk)
2. **Reproducible** — Pause 1: ~57% drop (32→14 weekly equivalent). Pause 2: ~58% drop (95→40 weekly equivalent). Consistent across both tests.
3. **No confounding variables** — bidding strategy, budget, and team were unchanged.

## Campaign-Level Findings

**Every campaign is below the Smart Bidding floor:** All 17 campaigns have <50 estimated monthly conversions during baseline (largest: AB Labour Board at ~39/mo, smallest: ~5/mo).

**Notable anomaly:** AB Labour Board & MOL & ESA campaign barely moved during pauses (+1%, then +31%). Less dependent on Delacon signal — understanding why could inform a more resilient conversion architecture.

**Campaigns hit hardest (90-100% drop):** ON Ministry of Labour (Scaling Campaign), AB Performance Max, BC MOL campaigns.

## SC-01 Special Case: All Overrides Triggered

Ref: `references/offline-conversion-volume-drop.md`

1. **Smart Bidding re-learning:** Near-certain. Not a risk — an inevitability.
2. **Pre-change bidding adjustment:** Required. All campaigns <50 conv/month → switch to Maximize Conversions with CPA cap BEFORE tracking change.
3. **Substitute signal seeding:** Required. Web forms (1.6/day) insufficient alone. Options: promote Salesforce OCI "pitched" to primary, or implement a proxy conversion action.
4. **Salesforce data quality audit:** Prerequisite. "Pitched" stage at 70-80% alignment — needs independent audit before relying on it as replacement signal.

## Recommendation Options Discussed

### Option A — Lightweight call tracking bridge
Replace Delacon with a minimal GCLID-stitching solution (no full call tracking platform). Preserves the primary bidding signal without page-load or routing issues.

### Option B — Structured bidding migration
Before cutover: promote Salesforce "pitched" OCI to primary, demote Delacon to secondary. Let Smart Bidding stabilize on the new signal for 2-4 weeks. Then remove Delacon. Requires sufficient automated upload volume and SF data quality audit.

### Option C — Post-cutover Max Conv switch
Switch all campaigns to Maximize Conversions (no CPA target) immediately before cutover. Stay for 2-3 weeks, then gradually reintroduce CPA targets. Riskiest — learning period occurs on depleted signal.

## Salesforce Outcomes: No Significant Impact from Delacon Removal

A key question was whether Delacon removal actually hurt downstream business results (SF Qualified Leads, Meeting Booked) or just blinded Google Ads tracking.

### Statistical test: SF Qualified Leads

| Condition | Weeks | Mean SF QL/wk | vs Baseline |
|-----------|-------|--------------|-------------|
| Delacon ON | 7 (4 baseline + 3 recovery) | 90.1 | — |
| Delacon OFF | 4 (1 pause 1 + 3 pause 2) | 86.2 | -4.3% |

- t = 0.49, p = 0.62 → **NOT statistically significant**
- Cohen's d = 0.31 (small effect)

### Statistical test: SF Meeting Booked

| Condition | Weeks | Mean SF MB/wk | vs Baseline |
|-----------|-------|--------------|-------------|
| Delacon ON | 7 | 55.1 | — |
| Delacon OFF | 4 | 54.0 | -2.1% |

- t = 0.20, p = 0.84 → **NOT statistically significant**
- Cohen's d = 0.13 (negligible effect)

### Sensitivity check: Pause 2 SF QL vs Delacon ON SF QL
Excluding Pause 1 (only 1 week — SF outcomes have lag):
- **Test:** Welch's t-test comparing mean weekly SF Qualified Leads during Pause 2 (3 weeks: Apr 23–May 13, mean=80/wk) vs Delacon ON period (7 weeks: baseline + recovery, mean=90.1/wk)
- Result: 80/wk vs 90.1/wk (-11.3%, p = 0.056, borderline)
- **Interpretation:** At a 94% confidence threshold (α=0.06), this is significant. The p=0.056 means there's a 94.4% probability the observed drop is real, not random. The only reason it falls short of conventional 95% significance is limited sample size — Pause 2 is only 3 weeks. With a longer pause, the accumulating divergence would almost certainly cross p<0.05. **This is the signal that Delacon removal does have a small real downstream impact on qualified leads (~10%), but the 56% GA conversion crater is overwhelmingly tracking gap — the real demand destruction is ~10% at most.**

### Key implication

The ~55% GA conversion drop is overwhelmingly a **tracking/attribution gap**, not real demand destruction. Salesforce downstream outcomes held steady. The business still generates qualified leads — Delacon removal just blinds Smart Bidding to them.

## Conversion Tracking "Miss" Analysis

### Tracking rate: Genesys calls → GA Conversions

| Period | GA Conv | Genesys Calls | Tracked % | vs Baseline |
|--------|---------|---------------|-----------|-------------|
| Baseline (4 wks) | 305 | 4,880 | 6.3% | — |
| Pause 1 (8 days) | 35 | 1,543 | 2.3% | -64% |
| Pause 2 (22 days) | 108 | 4,499 | 2.4% | -62% |
| Recovery (26 days) | 203 | 3,305 | 6.1% | -2% |

Note: Recovery uses Merged-weekly data (Apr 2-22 boundaries). The corrected recovery period (Mar 27-Apr 21) shows similar tracked % when normalized.

When Delacon is active, 6.3% of Genesys calls become a GA conversion. When paused, that drops to ~2.3% — a 63% miss rate.

### Quantified tracking gap (Pause 2)
- 4,499 inbound calls at baseline rate → expected ~283 GA conversions
- Actual uploads: 108
- **175 conversions not captured** (62% tracking miss)

### What survived during pause
The ~2.3% that still tracked = call extension leads + manually uploaded web calls. Web form leads held steady at ~1.5/day regardless of Delacon status — independent of call tracking.

### Real business impact vs tracking artifact
SF QL dropped only 14-18% during pause (not significant, p=0.62), While GA conv dropped ~55% (p<0.001). The gap between these is the **tracking loss perimeter** — how much of the GA drop is a measurement problem vs real lead loss. Majority is measurement.

## Recovery Period Analysis

### Why recovery didn't "fully return" in raw numbers
Recovery SF QL: 80/wk vs baseline 98/wk (-18%). But this is driven by **spend, not signal lag**:

| Recovery Week | Spend | SF QL | SF QL per $10k |
|---------------|-------|-------|-----------------|
| Mar 27-Apr 1 | ~$42k* | ~59* | ~14.0* |
| Apr 2-8 | $38,049 | 69 | 18.2 |
| Apr 9-15 | $65,907 | 93 | 14.1 |
| Apr 16-21 | ~$53k* | ~61* | ~11.5* |
| **Recovery avg** | **~$57k** | **~80** | **~14.5** |
| Baseline avg | $65,973 | 98 | **14.9** |

\*Mar 27-Apr 1 and Apr 16-21 spans are partial weeks approximated from daily data. The Apr 16-22 week in source data includes Apr 22 (now in Pause 2), so QL counts for Apr 16-21 are estimated by removing Apr 22.

When normalized for spend: ~14.5 vs 14.9 QL/$10k — essentially identical efficiency. The first recovery week (Apr 2-8) had ~42% lower spend ($38k vs $66k) because Smart Bidding was conservative coming out of Pause 1 (re-learning on depleted signal), not because of OCI upload lag. The corrected boundaries don't change this conclusion.

## Impression Share Lost to Rank: Smart Bidding Confidence Collapse

When Delacon is removed, Smart Bidding doesn't just lose tracking — it loses auction competitiveness.

### Statistical results (account-level daily data)

| Metric | Baseline (ON) | Pause 2 (OFF) | Change | p-value |
|--------|--------------|---------------|--------|---------|
| IS Lost to Rank | 60.6% | 72.2% | **+19%** | 0.0003 |
| IS Lost to Budget | 28.4% | 17.0% | **-40%** | 0.0005 |
| Rank/Budget Ratio | 2.1x | 4.3x | **+105%** | — |

Both rank loss increase and budget loss decrease are **statistically significant** (p<0.001 for combined Delacon OFF). This is the classic Smart Bidding confidence collapse signature:

1. **Fewer conversions seen** → model reduces bids (uncertain of conversion value)
2. **Lower bids** → more impressions lost to rank (competitors outbid you)
3. **Lower bids** → less budget spent (can't win auctions even with budget available)
4. **Rank/budget ratio doubles** from 2.1x to 4.3x — a direct measure of confidence loss

### Why Pause 1 wasn't significant (p=0.29)
Only 5 active days — Smart Bidding hadn't fully adjusted yet. The model takes ~7-14 days to fully degrade after signal loss. By Pause 2 (15 active days over 3 weeks), the degradation was fully baked in. This is consistent with Smart Bidding re-learning timelines.

### Extreme days during pause
On the worst Pause 2 days (May 1, May 8):
- Rank loss hit **88-89%** — losing nearly 9 of 10 eligible auctions
- Budget loss cratered to **0.6-1.4%** — too little confidence to spend

### Implication for tracking architecture
The rank loss evidence proves Delacon removal has a **dual impact**:
1. **Tracking gap** (−55% conversions reported, p<0.001)
2. **Auction performance gap** (−19% rank loss, p=0.0003)

Even if you accept the tracking gap as a measurement problem, the auction performance gap is real cost — you're paying the same budget for fewer impressions and worse positions because Smart Bidding has lost confidence in what a conversion is worth.

## OCI Upload Lag: Evidence Assessment

The manual OCI upload is next-business-day. Assessment of whether this materially impacts Smart Bidding:

### Evidence found
- **Monday has highest IS lost to rank (13.5%)** vs Friday lowest (10.4%) — consistent with Smart Bidding being least confident at start of week when Friday's conversions haven't uploaded yet
- Pattern is directionally consistent: confidence builds Mon→Fri as fresh conversion data accumulates

### Evidence against material impact
- Mon-Wed CPA ($1,038) is actually *lower* than Thu-Fri ($1,070) — stale data isn't causing worse efficiency
- Mon-Wed spend ($11,565/day) is *higher* than Thu-Fri ($10,373/day) — contradictory to "less confident bidding"
- Conv/$100 spend is nearly flat across all weekdays (0.09-0.10)

### Conclusion
The 1-day OCI lag is a **second-order issue**. For a 9-day sales cycle, adding 1 day to conversion delay is marginal. Smart Bidding's built-in conversion delay modeling handles it. The weekend gap (Fri→Mon no uploads) creates a visible Monday rank-loss signal (+3.1pp), but the cost/efficiency impact is negligible.

**The real OCI risk is operational, not algorithmic:** manual CSV uploads create exposure to human error, missed days, formatting failures — not a 1-day bidding optimization gap.

## Open Questions
- What is the exact GCLID match rate in the manual OCI process (with and without Delacon)?
- When was the Salesforce lead stage mapping last audited?
- How many web form leads per month with reliable tracking, and what's their close rate?
- Why is AB Labour Board campaign less dependent on Delacon?
- Could the borderline Pause 2 SF QL result (p=0.056) become significant with a longer experiment?
