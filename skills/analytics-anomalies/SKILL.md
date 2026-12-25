---
name: analytics-anomalies
description: "Detect sudden spend spikes, CPA surges, CTR/CVR drops, and tracking blackouts across connected campaigns and isolate root causes."
---

# Spend & Performance Anomaly Detection (Read-Only)

Compare recent daily performance against trailing baselines to isolate spend runaways, conversion drops, or tracking outages.

## Tools Used (Read-Only)
- `list_connected_accounts`, `list_campaigns`
- `pull_google_ads_performance`, `pull_meta_ads_performance`, `pull_linkedin_ads_performance`, `pull_microsoft_ads_performance`, `pull_reddit_ads_performance`
- `get_pixel_health`, `ga4_get_report`, `get_spend_reconciliation`

## Workflow
1. Pull recent window (e.g., last 7 days) vs prior baseline (previous 7 or 28 days) across active campaigns.
2. Flag material swings: spend up >25% without conversion lift, CPA up >30%, CTR down >20%, or conversions dropping to zero while clicks continue.
3. Check `get_pixel_health` and `ga4_get_report` immediately whenever conversions drop to zero — rule out a tracking outage before blaming media performance.
4. Deliver an incident-style summary: What moved, Exact Campaign/Account IDs, Likely Root Cause (media vs tracking vs landing page), and Recommended Next Step.
