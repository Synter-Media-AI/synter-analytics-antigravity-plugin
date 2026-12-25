# Security Policy

Please report suspected vulnerabilities privately to [security@synterai.com](mailto:security@synterai.com) (or [joel@synterai.com](mailto:joel@synterai.com)). Do not open a public issue for security reports.

Include the affected file, endpoint, or behavior, reproduction steps, and logs with any tokens or personal data removed.

## Read-only isolation

This plugin connects exclusively to Synter's dedicated read-only MCP endpoint (`https://mcp.synterai.com/mcp/directory`), which issues OAuth tokens scoped strictly to `tools:read` and enforces a server-side allowlist of read-only analytics and audit tools. No write tools are registered or callable through this endpoint.

## Authentication and credentials

Authentication uses browser-based OAuth 2.1 with PKCE (S256) and Dynamic Client Registration. Never commit tokens, API keys, ad-platform credentials, or customer data to this repository.
