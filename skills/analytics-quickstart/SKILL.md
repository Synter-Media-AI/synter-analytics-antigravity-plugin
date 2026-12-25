---
name: analytics-quickstart
description: "Sign in to Synter Marketing Analytics via browser OAuth, verify connected ad and analytics accounts, and run a first read-only cross-channel snapshot."
---

# Synter Marketing Analytics Quickstart

Verify authentication, list every connected ad platform, web analytics property, and CRM, and deliver a clean first 7-day or 30-day spend and conversion snapshot.

## Tools Used (Read-Only)
- `get_workspaces`
- `get_connection_status`
- `list_connected_accounts`
- `verify_platform_accounts`
- `get_connect_link` (generates a browser connect link if a platform is not yet connected)

## Workflow
1. Call `get_workspaces` and `get_connection_status` to confirm the active workspace and connected platforms.
2. Call `list_connected_accounts` to get exact Platform, Account Name, and Account ID values.
3. If no ad accounts or analytics properties are connected yet, call `get_connect_link` for the platforms the user wants to inspect and share the browser link (`https://synterai.com/settings/credentials`).
4. Once accounts are verified, offer the top next read-only analyses:
   - `/analytics-report` for a 30-day cross-channel spend, CPA, and ROAS scorecard
   - `/analytics-tracking-audit` for pixel, CAPI, and GA4 conversion-tracking diagnostics
   - `/analytics-wasted-spend` for non-converting keywords, search terms, and campaign waste
   - `/analytics-ai-visibility` for brand visibility and citations across AI search engines

## Read-Only Guardrail
This skill never creates, edits, pauses, or modifies any account. All sign-in happens in the browser via OAuth 2.1 with PKCE.
