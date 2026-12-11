---
name: qualify-vendor
description: Qualify a third-party vendor (TPDD) by combining Daydream Vendor Risk Management SOPs and approved exemplars with local codebase/IaC integration ground truth, then staging grouped assessment drafts for human approval.
---

# Qualify Vendor (Bridge Pattern)

Use this skill when onboarding or re-qualifying a third-party vendor/subprocessor in Daydream using actual dependency, data-flow, and infrastructure evidence from the local repository.

## Tooling & Permission Rules

- **Reads:** Always use `daydream.search_tools` and **`daydream.read_tool`** (`readOnlyHint=True`, safe to auto-approve) for all read calls. Never invoke read tools through `daydream.call_tool`.
- **Writes:** Use **`daydream.call_tool`** strictly for write/proposal calls (`mcp:write`). All writes stage drafts only — never auto-approve or delete records.
- **Rate-limit budget:** Prefer `daydream.search_tools` + `daydream.read_tool` / `daydream.call_tool` (**120 req/min**) over `daydream.ask` / `daydream.propose` (**10 req/min**).
- **Secret hygiene:** Never include API keys, webhook secrets, OAuth client secrets, Bearer tokens, or private keys discovered in local `.env` or config files when staging Daydream drafts.

## Step-by-Step Workflow

### 1. Read Governing SOP / Policy
1. Call `daydream.search_tools` with `query: "vendor policy tpdd risk"` to discover vendor, entity, and policy read tools.
2. Load any workspace TPDD / Vendor Risk Management playbook via `skills.load` or `daydream://skills/*`.
3. Call `daydream.read_tool` to read the Vendor Risk Management Policy (risk tiering rubric, required artifacts such as SOC 2 Type II / DPA / pen test, and approval thresholds).

### 2. Inspect 1–2 Approved Exemplars
1. Use `daydream.read_tool` to inspect 1–2 approved vendor profiles and completed risk assessments in a similar risk tier.
2. Match the workspace's exact risk-tier criteria, data-classification tags, and mitigation note format.

### 3. Gather Ground Truth from Local Repo / IaC / KB
1. Use `daydream.read_tool` to check if the vendor entity already exists in Daydream, along with any prior assessments, documents, or open findings (pass `entity_id` where supported).
2. Inspect the local repository and IaC to establish exact usage:
   - Package manifests (`package.json`, `pyproject.toml`, `requirements*.txt`, `go.mod`, Terraform providers)
   - Outbound API integrations, webhooks, and SDK call sites (what data fields are transmitted — PII, PHI, financial, telemetry, or none)
   - Authentication mechanism (SSO/SAML, OAuth, scoped API key, IAM role), network egress, and data retention configs
3. Identify any missing vendor diligence artifacts (e.g., current SOC 2 report, signed DPA, subprocessor list, security questionnaire) required by the SOP for the derived risk tier.

### 4. Stage Grouped Drafts under One `draft_group_id`
1. Call `daydream.search_tools` with `query: "vendor entity risk"` and `include_writes: true` to discover allowlisted write tools.
2. Generate one UUID for `draft_group_id` and reuse it across every `daydream.call_tool` write call (vendor profile updates, risk tier / inherent & residual risk assessment, follow-up diligence requests, or compensating controls).
3. Cite exact repo file paths and policy sections in every staged rationale.

### 5. Verify via `draft_groups.get`
1. Call **`daydream.read_tool`** with:
   ```json
   {
     "tool_id": "draft_groups.get",
     "arguments": { "draft_group_id": "<your-draft-group-uuid>" }
   }
   ```
2. Verify all staged vendor drafts, risk scores, data categories, and links before presenting them.

### 6. Present Concise Summary + Approval Bundle URL
Return a concise summary with:
- **Vendor & derived risk tier:** Rationale tied to the governing VRM policy.
- **Observed codebase/IaC footprint:** Exact files, data types sent, and auth posture.
- **Missing diligence artifacts:** Concrete gaps required before final approval.
- **Drafts staged:** Count and summary of each staged proposal.
- **Approval Bundle URL:** The clickable Daydream approval link from `draft_groups.get`.
