# Daydream Compliance

Official Daydream Compliance plugin providing governed compliance workflows for SOC 2 monitoring, third-party vendor qualification, security questionnaires, auditor PBC evidence collection, and policy alignment.

## What This Plugin Does

This plugin connects to your Daydream Compliance workspace using OAuth 2.1 sign-in and adds five guided compliance skills:

| Skill | Purpose |
| --- | --- |
| `fix-soc2-monitors` | Review alerting SOC 2 monitors and failing controls, compare with repository infrastructure, and stage remediation or evidence drafts. |
| `qualify-vendor` | Run third-party vendor diligence grounded in workspace policies, approved exemplars, and actual product usage, then stage reviewable assessment drafts. |
| `answer-questionnaire` | Inspect active customer security questionnaires, verify answers against workspace controls and repository architecture, and stage cited draft responses. |
| `collect-pbc-evidence` | Review open auditor PBC requests, assemble sanitized evidence summaries from engineering documentation, and stage mapped responses. |
| `audit-policy-drift` | Compare published workspace policies against current engineering practices and stage reviewable policy redlines or remediation tasks. |

## Safety & Governance

- **Read / Write Separation:** Read operations use read-only tools (`daydream.read_tool` and `daydream.search_tools`). Write operations stage human-reviewable drafts only (`daydream.call_tool`).
- **Human-in-the-Loop Approvals:** No live record is auto-approved, published, or deleted. Every staged change produces a reviewable approval link in Daydream.
- **Workspace Isolation:** Available tools and skills automatically match your authenticated workspace modules and role permissions.

## Privacy & Support

- **Website:** https://daydream.co
- **Documentation:** https://daydream.co/agents
- **Privacy Policy:** https://daydream.co/privacy
- **Terms of Service:** https://daydream.co/terms
- **Support:** isaac@daydream.co

All requests are sent exclusively to the declared Daydream MCP server over HTTPS with OAuth 2.1.
