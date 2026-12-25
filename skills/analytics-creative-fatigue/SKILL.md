---
name: analytics-creative-fatigue
description: "Diagnose ad creative fatigue from rising frequency, falling CTR, and rising CPM/CPA across paid social and display campaigns."
---

# Creative Fatigue Diagnostics (Read-Only)

Identify tiring ads before CPA spikes by comparing creative-level CTR, frequency, CPM, and conversion trends over time.

## Tools Used (Read-Only)
- `list_creative_assets`
- `get_ad_readback`
- `pull_meta_ads_performance`, `pull_linkedin_ads_performance`, `pull_reddit_ads_performance`, `taboola_get_performance`, `stackadapt_get_campaigns`
- `angstrom_verify_output`

## Workflow
1. Pull multi-period performance (e.g., last 7 days vs prior 14–28 days) and asset metadata (`list_creative_assets`, `get_ad_readback`).
2. Flag ads showing classic fatigue: rising frequency (>3.5–4.0 on prospecting), CTR declining >20% from peak, or CPM/CPA drifting steadily upward.
3. Separate healthy winners from fatigued creatives and provide concrete refresh hypotheses (new hook, format swap, audience expansion) without editing any live ads.
