---
name: analytics-wasted-spend
description: "Identify ad spend that is not converting across search terms, keywords, campaigns, and placements, and output prioritized read-only cut recommendations."
---

# Wasted Ad Spend Audit (Read-Only)

Surface campaigns, ad groups, keywords, search terms, and audiences spending budget without producing conversions, and calculate recoverable monthly spend.

## Tools Used (Read-Only)
- `list_connected_accounts`
- `list_campaigns`
- `pull_google_ads_performance`, `pull_meta_ads_performance`, `pull_linkedin_ads_performance`, `pull_microsoft_ads_performance`, `pull_reddit_ads_performance`
- `run_gaql_query` (read-only Google Ads search term and keyword waste queries)
- `apple_ads_get_keywords`, `apple_ads_get_performance`
- `audit_account_structure`
- `get_ad_readback`

## Workflow
1. Confirm target accounts and lookback window (default: last 30 days, minimum 14 days for statistical signal).
2. Pull campaign-level spend and conversions across connected platforms.
3. For Google Ads accounts, use `run_gaql_query` (SELECT only) to inspect `search_term_view` and `keyword_view` for high-spend, zero-conversion queries and broad-match bleed.
4. Flag waste buckets:
   - Zero-conversion campaigns/ad groups above 2x target CPA
   - Irrelevant search terms needing negative keywords
   - Overlapping targeting or duplicate keywords (`audit_account_structure`)
5. Deliver a ranked **Recoverable Spend Table** with exact entity IDs, wasted spend amount, root cause, and copy-ready changes for the user to apply in Synter or their ad manager. Never claim changes were applied.
