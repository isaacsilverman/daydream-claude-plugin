# Daydream Compliance Plugin (`daydream`)

Connect Claude Code, Cursor, or Antigravity to your Daydream Compliance workspace in 15 seconds.

This plugin configures the governed streamable-HTTP Daydream MCP server with the `compact` progressive-discovery profile and ships five Bridge-Pattern skills that connect local repository/IaC ground truth to human-reviewed Daydream Approval Bundles.

## 15-Second Setup

### Claude Code

**Option A — Load the plugin directly (includes `.mcp.json` + all 5 skills):**

```bash
claude --plugin-dir ./plugins/daydream-claude-plugin
```

**Option B — Add the MCP server to your user/project config:**

```bash
claude mcp add --transport http daydream https://api.daydream.co/api/v1/mcp/server \
  --header "X-Daydream-MCP-Profile: compact"
```

When prompted in Claude Code, complete the browser OAuth 2.1 login (or configure a workspace API token with `mcp:read` / `mcp:write` scopes via `Authorization: Bearer <token>`).

### Cursor

Add to `.cursor/mcp.json` (project) or `~/.cursor/mcp.json` (global):

```json
{
  "mcpServers": {
    "daydream": {
      "url": "https://api.daydream.co/api/v1/mcp/server",
      "headers": {
        "X-Daydream-MCP-Profile": "compact"
      }
    }
  }
}
```

Reload MCP servers in **Settings → Tools & MCP** and sign in via OAuth 2.1 via your Daydream workspace account.

### Antigravity

Add to your Antigravity `mcp_config.json`:

```json
{
  "mcpServers": {
    "daydream": {
      "serverUrl": "https://api.daydream.co/api/v1/mcp/server",
      "headers": {
        "X-Daydream-MCP-Profile": "compact"
      }
    }
  }
}
```

Authenticate via OAuth 2.1 or pass a scoped workspace API token in `Authorization: Bearer <token>`.

## Why `X-Daydream-MCP-Profile: compact` is an HTTP Header

Daydream uses the `X-Daydream-MCP-Profile: compact` header rather than a query parameter so that the OAuth 2.1 RFC 8707 `resource` URI remains strictly canonical (`https://api.daydream.co/api/v1/mcp/server`).

The `compact` profile exposes progressive-discovery meta-tools instead of dozens of raw schemas, keeping context overhead minimal while preserving full workspace capability:

| Tool | Scope | Permission Profile | Purpose |
| --- | --- | --- | --- |
| `daydream.search_tools` | `mcp:read` | `readOnlyHint: true` | Discover module-enabled tools and compact schemas |
| `daydream.read_tool` | `mcp:read` | `readOnlyHint: true` | Invoke any allowlisted read tool (safe to auto-approve) |
| `daydream.call_tool` | `mcp:write` | Write / stage draft | Stage human-reviewable write proposals (never auto-approves or deletes) |
| `daydream.ask` | `mcp:read` | `readOnlyHint: true` | Read-only compliance Q&A in auditor mode (10 req/min budget) |
| `daydream.propose` | `mcp:write` | Write / stage draft | Agentic proposal staging with approval links (10 req/min budget) |
| `skills.load` / `daydream://skills/*` | `mcp:read` | `readOnlyHint: true` | Load workspace compliance playbooks |

> **Permission hygiene:** You can safely auto-approve `daydream.search_tools` and `daydream.read_tool` in Claude Code for frictionless read access while keeping explicit confirmation on `daydream.call_tool` and `daydream.propose`.

## Included Bridge-Pattern Skills

All five skills follow the same deterministic Bridge Pattern:

1. **Read governing SOP / policy** from Daydream (`daydream.read_tool` / `daydream://skills/*`).
2. **Inspect 1–2 approved exemplars** (`daydream.read_tool`) to match workspace tone, structure, and evidence standards.
3. **Gather ground truth** from your local repository, IaC (Terraform, Kubernetes, GitHub Actions), and knowledge base.
4. **Prefer structured tools** (`daydream.search_tools` + `daydream.read_tool` / `daydream.call_tool`, 120 req/min) over `daydream.ask` / `daydream.propose` (10 req/min).
5. **Stage grouped drafts** under one `draft_group_id` via `daydream.call_tool` (draft-only; never auto-approves or deletes).
6. **Verify via `draft_groups.get`** (`daydream.read_tool`) and return a concise summary with the clickable **Approval Bundle URL**.

| Skill | Path | Use Case |
| --- | --- | --- |
| `fix-soc2-monitors` | `skills/fix-soc2-monitors/SKILL.md` | Triage failing SOC 2 monitors, verify against local IaC/CI, and stage remediation or evidence drafts |
| `qualify-vendor` | `skills/qualify-vendor/SKILL.md` | Run TPDD vendor qualification grounded in codebase usage and stage risk assessment drafts |
| `answer-questionnaire` | `skills/answer-questionnaire/SKILL.md` | Answer customer security questionnaires with policy/code citations and stage response drafts |
| `collect-pbc-evidence` | `skills/collect-pbc-evidence/SKILL.md` | Collect redacted auditor PBC evidence from local configs/CI and stage mapped submissions |
| `audit-policy-drift` | `skills/audit-policy-drift/SKILL.md` | Compare written Daydream policies against repo/IaC reality and stage redlines or remediation drafts |

## CLI Companion

You can invoke the same governed MCP endpoint from any terminal or CI script using the Daydream CLI:

```bash
daydream mcp tools --json
daydream mcp search "soc2 monitors" --json
daydream mcp call draft_groups.get --read-only --args '{"draft_group_id":"<uuid>"}' --json
```

All inline payloads sent via `daydream mcp` are pre-flight scrubbed for AWS keys, GitHub tokens, `sk-...` keys, Bearer tokens, PEM private keys, and sensitive JSON fields before leaving your machine.

## Privacy & Data Handling

- **Privacy Policy:** https://daydream.co/privacy
- **Terms of Service:** https://daydream.co/terms
- **Documentation:** https://daydream.co/agents
- **Support:** isaac@daydream.co
- All MCP traffic is sent exclusively to the declared Daydream MCP server (`https://api.daydream.co/api/v1/mcp/server`) over HTTPS with OAuth 2.1. Writes are draft-only and require human approval in Daydream.
