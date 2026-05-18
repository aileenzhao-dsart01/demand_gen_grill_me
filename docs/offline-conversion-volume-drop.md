# Significant Offline Conversion Volume Reduction (>50% drop)

**When this applies:** User describes removing a conversion source that represents a large share of total conversions being sent to Google Ads — e.g. removing call tracking, reducing OCI upload frequency, or changing lead qualification criteria upstream.

## What changes in the analysis

Smart Bidding re-learning is not just a risk — it is near-certain if conversion volume drops >30% and campaigns are on tCPA or tROAS. The standard recommendation to "monitor for 2 weeks" is insufficient.

## Override the general recommendation

- If affected campaigns have <50 conversions/month post-change: recommend switching to Maximize Conversions with a CPA cap **before** making the tracking change, not after
- If the removed conversion source was the primary bidding signal: a substitute signal must be identified and seeded before cutover — do not cut over cold
- If Salesforce is the upstream source: audit lead stage mapping before assuming OCI data is clean — SF data quality problems are frequently the root cause of decisions to "remove" call tracking

## Diagnostic questions

- What is the conversion volume breakdown: how many conversions/month are currently coming from call tracking vs other sources?
- What will replace the call tracking signal in Smart Bidding — is there a plan or is the assumption that remaining signals are sufficient?
- Has the Salesforce data quality been audited independently of the call tracking question?

## Real-world case study

See [delacon-removal-experiment.md](./delacon-removal-experiment.md) for a full analysis of a Delacon call tracking removal experiment with quantified results (~55% conversion drop, 122% CPA increase, p<0.001). Key findings:
- Even campaigns below the Smart Bidding volume floor see step-function degradation when the primary signal is removed
- Recovery is reversible and reproducible when the tracking source is restored
- A "recovery period" in the experiment design is essential for establishing causation vs correlation
- One campaign was markedly less affected — investigating such anomalies can reveal more resilient conversion paths
