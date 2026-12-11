---
name: audit-policy-drift
description: Compare written Daydream compliance policies against actual local repository, IaC, and CI/CD implementation to detect drift, then stage grouped policy redlines or remediation drafts for human approval.
---

# Audit Policy Drift (Bridge Pattern)

Use this skill when verifying that written Daydream policies accurately reflect production engineering reality (or vice versa) and staging policy updates, exceptions, or remediation tasks.

## Tooling & Permission Rules

- **Reads:** Always use `daydream.search_tools` and **`daydream.read_tool`** (`readOnlyHint=True`, safe to auto-approve) for all read calls. Never invoke read tools through `daydream.call_tool`.
- **Writes:** Use **`daydream.call_tool`** strictly for write/proposal calls (`mcp:write`). All policy redlines, exceptions, and tasks are staged as drafts only — never auto-approve or delete records.
- **Rate-limit budget:** Prefer `daydream.search_tools` + `daydream.read_tool` / `daydream.call_tool` (**120 req/min**) over `daydream.ask` / `daydream.propose` (**10 req/min**).
- **Secret hygiene:** Never include raw credentials, tokens, or private keys when citing repository configurations in staged drift findings.

## Step-by-Step Workflow

### 1. Read Governing SOP / Policy
1. Call `daydream.search_tools` with `query: "policy control exception task"` to discover policy, control, and remediation read tools.
2. Load any workspace Policy Governance / Change Management playbook via `skills.load` or `daydream://skills/*`.
3. Call `daydream.read_tool` to fetch the target Daydream policy (or policies) and extract concrete, testable requirements (e.g., retention periods, encryption algorithms, MFA/SSO enforcement, branch protection, RBAC, logging, backup cadence, vulnerability SLAs).

### 2. Inspect 1–2 Approved Exemplars
1. Use `daydream.read_tool` to inspect 1–2 recently approved policy revisions, drift findings, or remediation tasks.
2. Mirror their redline precision, evidence citation style, and severity classification.

### 3. Gather Ground Truth from Local Repo / IaC / KB
1. Audit each extracted policy requirement against actual local code, IaC, and CI/CD configurations:
   - Auth/RBAC middleware, session/token TTLs, MFA enforcement
   - Terraform / cloud configs for encryption, backups, log retention, and network boundaries
   - CI/CD gates (required reviews, SAST/SCA, secret scanning, deployment approvals)
   - Incident response / data retention jobs and cron schedules
2. Classify every requirement with concrete file/line citations:
   - **Aligned:** Implementation matches written policy.
   - **Code drift (fix engineering):** Implementation falls short of a mandatory control or regulatory requirement.
   - **Policy drift (update policy):** Engineering follows a safe, intentional practice that differs from outdated policy wording (e.g., stricter TTL, different tool name, updated architecture).
   - **Unverifiable locally:** Requires runtime/cloud inspection outside this repository.

### 4. Stage Grouped Drafts under One `draft_group_id`
1. Call `daydream.search_tools` with `query: "policy task exception"` and `include_writes: true` to discover allowlisted write tools.
2. Generate one UUID for `draft_group_id` and pass it to every `daydream.call_tool` write call (policy revision drafts for policy drift, remediation task drafts for code drift, or scoped exception drafts where appropriate).
3. Include side-by-side "Policy states vs. Repo shows" citations in every staged proposal.

### 5. Verify via `draft_groups.get`
1. Call **`daydream.read_tool`** with:
   ```json
   {
     "tool_id": "draft_groups.get",
     "arguments": { "draft_group_id": "<your-draft-group-uuid>" }
   }
   ```
2. Confirm every staged redline and remediation task is accurate, deduplicated, and properly linked.

### 6. Present Concise Summary + Approval Bundle URL
Return a concise summary with:
- **Policies audited:** Policy names/IDs and number of requirements checked.
- **Drift breakdown:** Counts of `aligned`, `code drift`, `policy drift`, and `unverifiable locally`, with file/line citations for each non-aligned item.
- **Drafts staged:** List of staged policy redlines, tasks, or exceptions.
- **Approval Bundle URL:** The clickable Daydream approval link from `draft_groups.get`.
