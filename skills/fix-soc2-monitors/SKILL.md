---
name: fix-soc2-monitors
description: Triage failing SOC 2 continuous monitors, verify real posture against local repo/IaC/CI ground truth, and stage grouped remediation or evidence drafts in Daydream for human approval.
---

# Fix SOC 2 Monitors (Bridge Pattern)

Use this skill when investigating or remediating failing SOC 2 continuous monitors in Daydream using ground truth from the local repository, IaC, and CI/CD configuration.

## Tooling & Permission Rules

- **Reads:** Always use `daydream.search_tools` and **`daydream.read_tool`** (`readOnlyHint=True`, safe to auto-approve) for all read calls. Never invoke read tools through `daydream.call_tool`.
- **Writes:** Use **`daydream.call_tool`** strictly for write/proposal calls (`mcp:write`). All Daydream writes stage drafts only — never auto-approve or delete records.
- **Rate-limit budget:** Prefer `daydream.search_tools` + `daydream.read_tool` / `daydream.call_tool` (**120 req/min**) over `daydream.ask` / `daydream.propose` (**10 req/min**). Reserve `daydream.ask` only for unstructured synthesis when direct tools do not suffice.
- **Secret hygiene:** Never send raw credentials, AWS keys (`AKIA...`), GitHub tokens (`ghp_...`), API keys (`sk-...`), Bearer tokens, or private keys in tool arguments. Cite file paths, resource IDs, and sanitized configuration values.

## Step-by-Step Workflow

### 1. Read Governing SOP / Policy
1. Call `daydream.search_tools` with `query: "policy monitor soc2"` to discover the enabled policy, control, and monitor read tools.
2. Check workspace playbooks via `skills.load` or `daydream://skills/*` if a SOC 2 monitoring/remediation SOP is published.
3. Call `daydream.read_tool` to fetch the governing SOC 2 monitoring, remediation SLA, and exception policies so every proposed action conforms to workspace rules.

### 2. Inspect 1–2 Approved Exemplars
1. Use `daydream.read_tool` to fetch 1–2 recently resolved or approved monitor remediations / exception records in the same workspace.
2. Mirror their exact structure, evidence citation format, owner assignment style, and tone.

### 3. Gather Ground Truth from Local Repo / IaC / KB
1. Use `daydream.read_tool` to fetch the failing monitor(s), linked SOC 2 criteria/controls, and failure details.
2. Inspect the local repository and IaC to verify actual state:
   - Terraform / CloudFormation / Pulumi (IAM, S3 encryption, CloudTrail, KMS, RDS backups, VPC security groups)
   - CI/CD workflows (`.github/workflows/*`, branch protection, SAST/SCA, dependency scanning)
   - Application configs, Dockerfiles, Kubernetes manifests, and runbooks
3. Classify each failing monitor:
   - **Real configuration drift** — identify the exact file/line and prepare or apply the local IaC/config fix if requested.
   - **Stale or missing evidence** — locate the sanitized configuration proof in the repo.
   - **Scoped exception required** — document compensating controls and expiration window per the governing SOP.

### 4. Stage Grouped Drafts under One `draft_group_id`
1. Discover write tools via `daydream.search_tools` with `include_writes: true` (e.g., monitor remediation, evidence attachment, or exception draft tools).
2. Generate one UUID for `draft_group_id` and pass the same `draft_group_id` to **every** `daydream.call_tool` write call so all related proposals group into a single atomic Approval Bundle.
3. If continuing an existing Daydream review thread, pass `conversation_id` as well.
4. Keep every staged artifact grounded in exact file paths, commit/PR references, and control IDs.

### 5. Verify via `draft_groups.get`
1. Call **`daydream.read_tool`** with:
   ```json
   {
     "tool_id": "draft_groups.get",
     "arguments": { "draft_group_id": "<your-draft-group-uuid>" }
   }
   ```
2. Confirm all expected drafts are present, accurate, secret-free, and linked to the right monitors/controls.

### 6. Present Concise Summary + Approval Bundle URL
Return a crisp, scannable report containing:
- **Monitors triaged:** ID, control mapping, and classification (`real drift` / `stale evidence` / `exception`).
- **Ground truth checked:** Local files, IaC resources, or commits verified.
- **Drafts staged:** Count and title of each staged item inside the draft group.
- **Open items / blockers:** Anything requiring manual engineering or admin follow-up.
- **Approval Bundle URL:** The clickable Daydream approval link returned by `draft_groups.get` so a reviewer can approve in one click.
