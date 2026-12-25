---
name: analytics-tracking-audit
description: "Grade conversion tracking, pixel health, server-side CAPI parity, and GA4 alignment across connected ad accounts without modifying tags or settings."
---

# Conversion Tracking & Pixel Health Audit (Read-Only)

Diagnose broken conversion tracking, double-counting, missing click IDs, low Event Match Quality, and discrepancies between ad platforms and GA4.

## Tools Used (Read-Only)
- `list_connected_accounts`
- `get_pixel_health`
- `get_attribution`, `get_click_attribution`
- `ga4_get_properties`, `ga4_get_conversions`, `ga4_get_report`
- `google_ads_list_custom_goals`
- `run_gaql_query` (SELECT conversion actions and conversion settings)
- `sa360_get_campaign_verification`

## Workflow
1. Verify connected ad accounts and GA4 properties via `list_connected_accounts` and `ga4_get_properties`.
2. Call `get_pixel_health` to inspect pixel firing status, server-side CAPI coverage, deduplication, and signal quality.
3. Compare platform-reported conversions against `ga4_get_conversions` and `get_click_attribution` to spot inflation or silent drops.
4. On Google Ads, check `google_ads_list_custom_goals` and `run_gaql_query` on `conversion_action` to surface secondary-vs-primary goal conflicts or inactive tags.
5. Output a **Tracking Scorecard (Pass / Warning / Broken)** per platform with exact IDs, verified evidence, and prioritized remediation steps for the engineering or analytics owner.
