---
name: analytics-report
description: "Build a read-only cross-channel paid media performance report with spend, clicks, conversions, CPA, ROAS, and a blended total across connected ad platforms and GA4."
---

# Cross-Channel Marketing Report (Read-Only)

Produce an accurate, reconciled performance report across all connected ad platforms (Google Ads, Meta, LinkedIn, Microsoft Ads, Reddit, Apple Ads, StackAdapt, SA360, Taboola, eBay Ads, Demandbase, Impact) alongside GA4 and attribution truth.

## Tools Used (Read-Only)
- `list_connected_accounts`
- `list_campaigns`
- `pull_google_ads_performance`, `pull_meta_ads_performance`, `pull_linkedin_ads_performance`, `pull_microsoft_ads_performance`, `pull_reddit_ads_performance`
- `apple_ads_get_performance`, `stackadapt_get_campaigns`, `taboola_get_performance`, `ebay_ads_get_performance`, `demandbase_get_performance`, `impact_get_performance`, `sa360_get_campaigns`
- `get_spend_reconciliation`, `get_attribution`, `ga4_get_report`

## Workflow
1. Confirm the date range (default: last 30 complete days) and verify connected accounts with `list_connected_accounts`.
2. Pull live performance for every connected platform. If a platform fails or returns no data, mark it explicitly as unavailable or stale rather than zero.
3. Call `get_spend_reconciliation` when reconciling spend across channels.
4. Compute blended totals from raw sums:
   - Blended CPA = Total Spend / Total Conversions
   - Blended ROAS = Total Revenue / Total Spend
   - Blended CTR = Total Clicks / Total Impressions
5. Present:
   - **Channel Summary Table**: Platform, Account ID, Spend, Impressions, Clicks, CTR, Conversions, CPA, Revenue, ROAS.
   - **Blended Total Row** with currency, date window, and attribution caveat.
   - **Top 3 Movers & Proposed Actions** (clearly framed as recommendations — this connector never writes).
