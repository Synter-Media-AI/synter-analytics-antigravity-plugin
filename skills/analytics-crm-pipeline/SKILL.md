---
name: analytics-crm-pipeline
description: "Reconcile ad spend with HubSpot, Attio, and Salesforce CRM pipeline, deals, and revenue to calculate true B2B CAC and pipeline ROAS."
---

# CRM Pipeline & Revenue Reconciliation (Read-Only)

Connect paid media performance to downstream B2B pipeline and closed-won revenue across HubSpot, Attio, Salesforce, and Luma events.

## Tools Used (Read-Only)
- `get_crm_companies`, `get_crm_contacts`, `get_crm_deals`
- `hubspot_get_companies`, `hubspot_get_contacts`, `hubspot_get_deals`
- `attio_get_companies`, `attio_get_contacts`, `attio_get_deals`, `attio_get_lists`
- `salesforce_get_companies`, `salesforce_get_contacts`, `salesforce_get_deals`
- `luma_get_events`, `luma_get_guests`
- `stackadapt_get_company_domain_performance`
- `get_spend_reconciliation`, `get_attribution`

## Workflow
1. Verify which CRM(s) are connected via `get_connection_status`.
2. Pull deal pipeline and company records for the reporting window, respecting privacy and summarizing at aggregate/deal level unless the user asks for specific records.
3. Combine total paid spend with pipeline value and closed-won revenue to report:
   - Cost per Qualified Opportunity
   - Pipeline-to-Spend Ratio
   - Closed-Won CAC and Payback Window (when revenue/ACV data exists)
4. Flag deals missing UTM or source attribution so tracking gaps are quantified honestly. Never create or mutate CRM records.
