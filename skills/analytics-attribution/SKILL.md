---
name: analytics-attribution
description: "Analyze cross-channel attribution, click paths, spend reconciliation, and incrementality to show which channels truly drive conversions and revenue."
---

# Attribution, Funnel & Incrementality Analysis (Read-Only)

Compare platform self-reported conversions against unified cross-channel attribution, click-level tracking, and incrementality measurements.

## Tools Used (Read-Only)
- `get_attribution`
- `get_click_attribution`
- `measure_incrementality`
- `get_spend_reconciliation`
- `ga4_get_report`, `ga4_get_conversions`
- `get_product_analytics`, `get_commerce_records`

## Workflow
1. Pull unified attribution via `get_attribution` and click-level detail via `get_click_attribution` for the requested window.
2. Call `measure_incrementality` where available to separate incremental lift from branded-search or retargeting over-claiming.
3. Reconcile platform spend and conversions against GA4 (`ga4_get_report`) and downstream commerce/product analytics (`get_commerce_records`, `get_product_analytics`).
4. Explicitly state the attribution model, lookback window, and why platform-attributed revenue is not identical to incremental profit.
5. Summarize channel efficiency rankings, funnel drop-off stages, and recommended budget reallocation tests (read-only advice only).
