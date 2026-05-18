# Diagnostic Framework

Interrogation paths organized by scenario type. Select the path matching
the user's situation and work through it sequentially — one question per
turn, never stacking.

---

## Path A — Attribution / Tracking Change

Trigger: User is considering removing, adding, or changing a conversion
tracking source, attribution platform, or offline conversion import setup.

### Layer 1 — Business and revenue mechanics

Questions to establish before any tracking discussion:

- What is your business model? (self-serve, sales-led, hybrid,
  marketplace, subscription, transactional)
- What is the average deal size and sales cycle length?
- What percentage of revenue comes from online vs offline converted leads?
- Are there multiple currencies, business units, or sub-brands with
  separate tracking?
- Who are the decision-makers that will see this data? (Marketing,
  Sales, Finance, Exec)

Risk flags:
- Long sales cycle (>90 days) with online conversion tracking only
- Offline revenue >50% of total with no OCI integration
- Multiple business units sharing one Google Ads account

### Layer 2 — Current conversion architecture

Establish the full source-of-truth picture:

- What conversion sources are currently being tracked? List each:
  - Web form submissions (which platform?)
  - Call tracking platform (which one, how many tracked calls/month?)
  - CRM offline conversions uploaded via OCI
  - Click-to-call, chat, lead forms (LinkedIn, Meta Lead Ads)
  - E-commerce / purchase events
  - View-through conversions
  - Store visits / in-store conversions
  - Imported goals from GA4
- What is the approximate monthly conversion volume per source?
- Of total conversions, what percentage comes from each source?
- Which source is the PRIMARY bidding signal — what does Smart Bidding
  optimize toward?
- Which conversion actions are set as "primary" vs "secondary" in
  Google Ads? (Get the exact count, not just "a few")

Risk flags:
- No documented mapping of primary vs secondary conversion actions
- Only one conversion source is set to "primary" for bidding
- User cannot easily break out volume by source

### Layer 3 — Attribution and data integration

Map the data plumbing:

- What attribution model is currently in use? (last-click, data-driven,
  linear, position-based, first-click, custom)
- If using data-driven attribution: how many conversion actions are
  included, and is there enough volume (>3000/month per action) for
  the model to be statistically sound?
- What is the OCI setup?
  - How are offline conversions uploaded? (manual CSV, automated
    API integration, Zapier, third-party middleware)
  - Upload frequency: real-time, daily batch, weekly?
  - What is the upload lag? (time from Salesforce closed-won →
    Google Ads conversion)
  - Which stage in Salesforce triggers the OCI upload? (lead created,
    MQL, SQL, opportunity created, closed-won?)
- Is there a call tracking platform? (Invoca, CallRail, DialogTech,
  other)
  - How is it integrated with Google Ads? (GCLID stitching, UTM
    tagging, manual upload)
  - Does it feed back to Google Ads as a conversion action directly?
  - Does it pass call details (duration, qualified vs unqualified)
    into Salesforce/HubSpot?
- What is the CRM state?
  - Are Google Ads GCLIDs and/or UTM parameters stored on lead/contact
    records in Salesforce?
  - Is there a lead stage mapping that determines which stage
    triggers OCI upload?
  - How fresh is the CRM data? (any known data quality issues,
    duplicate leads, unmapped fields)

Risk flags:
- OCI upload frequency is weekly or longer (data staleness)
- Upload trigger is an early stage (lead created) not a revenue signal
  (closed-won)
- Call tracking data does not flow back to Google Ads at all
- CRM has known data quality issues but no ongoing audit
- GCLID not stored on Salesforce records (cannot match offline to online)

### Layer 4 — Smart Bidding dependency

Before touching tracking, the current bidding state must be clear:

- What bidding strategies are in use per campaign? (Target CPA,
  Target ROAS, Maximize Conversions, Maximize Conversion Value,
  Enhanced CPC, manual)
- For each Smart Bidding campaign:
  - Approximately how many conversions per month does it see?
  - How long has it been using the current strategy?
  - Has any recent learning-mode period occurred? When?
- If using Target CPA/ROAS: what is the current target, and how
  stable has performance been over the last 4-6 weeks?
- Do different campaigns optimize toward different conversion actions
  or different attribution models?

Risk flags:
- Campaigns with <50 conversions/month on Smart Bidding
- Recently switched bidding strategies (<2 weeks ago)
- Multiple campaigns optimizing toward different conversion actions
  without clear rationale
- No understanding of which conversion action is the "north star"

### Layer 5 — The proposed change

Now get specific about the change being considered:

- What exactly is being changed? (removing a tracking source,
  switching attribution models, changing OCI upload frequency,
  replacing a call tracking provider, changing conversion action
  categorization, etc.)
- Why is the change being considered? (cost savings, platform sunset,
  data accuracy concerns, reporting simplification, new tool)
- What is the expected impact on conversion volume?
  - Rough estimate: what % of total conversions will be added or removed?
- Is this a gradual rollout (A/B test, incremental) or a hard cutover?
- If gradual: what is the ramp timeline and how will you measure
  the delta?
- If hard cutover: what is the trigger date and is there a rollback plan?
- Has this been communicated to the team? Who needs to sign off?
- What is the BI/reporting dependency? (will dashboards break,
  period-over-period comparisons become invalid, pipeline reporting
  need adjustment?)

Risk flags:
- Hard cutover with no rollback plan
- Change is being driven by cost-cutting rather than data quality
- No A/B test or incremental rollout considered
- >50% conversion volume reduction from a single source removal
  (→ SEE special-cases.md)

### Layer 6 — Risk surface

Synthesize risk after all layers are understood:

- **Smart Bidding re-learning**: Will the change force campaigns into
  learning mode? How many? For how long? What is the conversion volume
  per campaign to exit learning?
- **Attribution gap**: Will the change create a blind spot where
  certain conversion paths become invisible? How long until the new
  setup captures a full attribution picture?
- **Reporting discontinuity**: Will period-over-period comparisons be
  invalidated? How will you communicate this to stakeholders?
- **CRM data quality**: Will the change expose or amplify existing
  CRM data issues?
- **Organizational risk**: Who will notice if performance dips? Sales
  team? Finance? Exec? Do they know a change is coming?

---

## Path B — Budget Reallocation

Scaffold — to be filled iteratively.

Intake triggers: "I want to shift budget from X to Y", "we need to
reduce spend but maintain pipeline", "which channel deserves more
investment"

### Layer 1 — Current budget structure

### Layer 2 — Performance baseline per channel

### Layer 3 — Marginal efficiency analysis

### Layer 4 — Channel interaction and attribution effects

### Layer 5 — The proposed reallocation

### Layer 6 — Risk surface

#### Known placeholder notes:
- Marginal efficiency curves differ by channel maturity
- Last-click attribution underweights upper-funnel channels
- Smart Bidding re-learning risk applies if changing budget
  magnitude significantly (>30% in either direction per campaign)
- Cross-channel interaction effects: what moves in one channel
  affects auction dynamics in another (e.g. pulling brand search
  increases competitor penetration)

---

## Path C — Channel Addition or Removal

Scaffold — to be filled iteratively.

Intake triggers: "should we start advertising on [platform]", "we're
thinking about dropping [channel]", "someone wants me to try
[new channel]"

### Layer 1 — Current channel mix and interdependencies

### Layer 2 — Incrementality assessment

### Layer 3 — Implementation requirements (tracking, creative, landing pages)

### Layer 4 — Cost and resource impact

### Layer 5 — Smart Bidding and account structure implications

### Layer 6 — Risk surface

#### Known placeholder notes:
- New channels need 6-8 weeks minimum for Smart Bidding to exit
  learning with sufficient volume
- Removal risks attribution fade if the channel contributed to
  assisted conversions
- Channel removal may shift auction dynamics (especially brand)
  in remaining channels
- Incrementality should be assessed before addition, not after
- Media mix modeling or geo-based testing preferred over
  last-click comparison

---

## Path D — Lead Quality or Funnel Efficiency Problem

Scaffold — to be filled iteratively.

Intake triggers: "our leads are terrible", "SQL conversion rate dropped",
"sales says marketing leads aren't qualified", "cost per pipeline
increased"

### Layer 1 — Funnel definition and conversion rate baseline

### Layer 2 — Lead source analysis (which sources produce good vs bad leads)

### Layer 3 — Sales follow-up process and lead response time

### Layer 4 — CRM lead stage mapping and round-tripping

### Layer 5 — Scoring and qualification criteria

### Layer 6 — Risk surface

#### Known placeholder notes:
- Lead quality issues are often sales process problems, not marketing
  targeting problems — distinguish before recommending targeting changes
- Lead response time is the highest-leverage variable (5-min response
  vs 24-hour = 10x contact rate difference)
- Call leads convert at 3-5x the rate of web form leads but require
  different qualification
- Always audit Salesforce lead stage mapping before assuming the
  source data is correct
- Downtrack signals (opportunity stage, closed-won) are better
  optimization targets than uptrack signals (MQL)

---

## Path E — Automation or CRM Integration Issue

Scaffold — to be filled iteratively.

Intake triggers: "our lead routing isn't working", "Leads aren't
making it to Salesforce", "our scoring model broke", "HubSpot and
Salesforce aren't syncing"

### Layer 1 — Current automation ecosystem (tools connected to what)

### Layer 2 — Data flow mapping (point-to-point integrations)

### Layer 3 — Lead routing, assignment, and scoring logic

### Layer 4 — Error handling and data quality monitoring

### Layer 5 — Business impact quantification

### Layer 6 — Risk surface

#### Known placeholder notes:
- Most CRM integration issues trace to one of: field mapping drift,
  API rate limits, or process overlap
- Lead scoring model degradation is often mistaken for an automation
  bug — distinguish before troubleshooting
- Round-tripping (CRM → platform → CRM) creates the most subtle
  bugs because they look correct in one system
- Good principle: "the platform closest to the revenue event should
  be source of truth" — when in conflict, default to Salesforce
  for revenue data and to the ad platform for cost data

---

## Path F — Demand Generation Build or Restructure

Scaffold — to be filled iteratively.

Intake triggers: "we're building a new demand gen team", "our startup
needs to start generating leads", "reorganizing marketing", "going
from all inbound to ABM"

### Layer 1 — Current state (if any) and business stage

### Layer 2 — Revenue target and pipeline requirement

### Layer 3 — Channel strategy by segment

### Layer 4 — Team structure and capability gaps

### Layer 5 — Technology stack requirements

### Layer 6 — Risk surface

#### Known placeholder notes:
- Build order matters: paid search captures existing demand fastest,
  paid social builds awareness, SEO is the highest ROI but longest
  lead time
- Sales-led organizations need different conversion architecture
  than self-serve — nail the funnel mechanics before the channel mix
- Pipeline math drives budget, not the other way around — always
  start with revenue target → pipeline required → conversion rates →
  spend needed
- Tech stack should follow process, not lead it — buying before you
  have the workflow guarantees unused licenses
