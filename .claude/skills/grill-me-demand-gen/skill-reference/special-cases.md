# Special Cases

Reusable lookup table for argument overrides. Before finalizing any
analysis, check active session arguments against this table. If a
trigger condition matches, inject the override logic explicitly to the
user — never silently adjust the recommendation.

## Override lookup table

| ID | Trigger condition | Override logic | Source path |
|----|-------------------|----------------|-------------|
| SC-01 | Offline conversion volume reduction >50% (e.g. removing call tracking, reducing OCI upload frequency, changing upstream lead qualification criteria) | See SC-01 block below | Path A |
| SC-02 | *Reserved* | | |
| SC-03 | *Reserved* | | |
| SC-04 | *Reserved* | | |
| SC-05 | *Reserved* | | |

---

## SC-01 — >50% offline conversion volume reduction

### Trigger

A significant reduction (>50%) in offline conversions uploaded back to
Google Ads (or equivalent ad platform) — or a reduction that leaves
affected campaigns with materially fewer bidding signals. Common causes:

- Removing or replacing a call tracking platform
- Reducing OCI upload frequency from real-time/daily to weekly
- Changing upstream lead qualification criteria that reduces the
  number of leads reaching the OCI trigger stage
- Removing a specific conversion action that was the primary
  Smart Bidding signal

### Override logic

If triggered, apply ALL of the following adjustments to the standard
Path A analysis:

**1. Smart Bidding re-learning certainty:**
Standard guidance — "monitor for 2 weeks to watch for re-learning"
is insufficient. Re-learning is near-certain, not just a risk.
When >50% of the conversion signal disappears from Smart Bidding's
optimization target, the model does not adjust gradually — it
degrains, loses signal-to-noise ratio, and enters a fundamentally
different optimization regime. Expect 2-4 weeks of degraded
performance minimum, potentially longer if volume drops below
the model floor.

**2. Pre-change bidding strategy adjustment:**
If affected campaigns will have <50 conversions/month post-change:
recommend switching to Maximize Conversions with a CPA cap BEFORE
the tracking change, not after. Rationale: with <50 conversions/month,
Target CPA cannot maintain statistical significance. Switching after
the change means the learning period occurs on a depleted signal
set. Switching before lets the model stabilize on the existing
signal volume, then absorb the change as a shift in optimization
input rather than a simultaneous optimization target + input change.

**3. Substitute signal seeding:**
If the removed source was the primary bidding signal for any
campaign, a substitute signal must be seeded before cutover —
never cut over cold. Options:
- Promote a secondary conversion action to primary status and let
  Smart Bidding accumulate data on it for at least 2 weeks before
  the change
- Implement a proxy conversion action (e.g. form submission instead
  of call tracking) and let it build volume
- Use GA4 imported conversions or enhanced conversions as a bridge
  signal
"Just use Maximize Clicks for 2 weeks" is not an adequate substitute
signal strategy — it disconnects the entire bidding system from
conversion value.

**4. Salesforce data quality audit prerequisite:**
If Salesforce is upstream of the OCI or call tracking integration,
audit Salesforce lead stage mapping quality independently before
assuming the call tracking removal is the root problem. Common
issues that look like a call tracking problem but are actually
Salesforce problems:
- Lead records created without GCLID / UTM parameters (broken
  web-to-lead mapping)
- Opportunity stage mappings drift after Salesforce admin changes
- Lead conversion process does not properly carry campaign
  attribution to contacts/opportunities
- Duplicate lead records inflate volume but not quality

### Additional diagnostic questions to inject

When SC-01 is triggered, add these to Layer 2-3 of Path A:

- "Give me the conversion volume breakdown by source for the last
  90 days. Specifically: web forms, call tracking uploads, OCI
  uploads, and any other secondary sources."
- "What specifically will replace the call tracking signal in
  Smart Bidding's optimization? Be specific about the conversion
  action name and whether it's currently set to primary or secondary."
- "When was the last time you audited Salesforce lead stage mapping?
  Who made changes to it in the last 6 months?"
- "What % of your total monthly conversions come from each source?"
- "If we removed call tracking conversions today, which campaigns
  would lose the most signal? Bucket them by current monthly
  conversion volume."
- "Is the call tracking GCLID stitching working correctly? Do you
  have a way to measure the match rate between call tracking
  records and Google Ads clicked GCLIDs?"

---

## Adding a new special case

To add a new special case, add a row to the lookup table and a
corresponding block below following the SC-0N numbering. Each block
must include:

1. **Trigger** — precise condition (preferably quantifiable)
2. **Override logic** — specific adjustments to the standard analysis
3. **Additional diagnostic questions** — injected into the relevant
   path layers
