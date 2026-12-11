---
name: collect-pbc-evidence
description: Collect and sanitize auditor Provided-By-Client (PBC) evidence from local repo, IaC, and CI/CD configs against Daydream SOPs and exemplars, then stage grouped evidence drafts for human approval.
---

# Collect PBC Evidence (Bridge Pattern)

Use this skill when fulfilling auditor Provided-By-Client (PBC) evidence requests in Daydream using verifiable artifacts from the local repository, IaC, and CI/CD pipelines.

## Tooling & Permission Rules

- **Reads:** Always use `daydream.search_tools` and **`daydream.read_tool`** (`readOnlyHint=True`, safe to auto-approve) for all read calls. Never invoke read tools through `daydream.call_tool`.
- **Writes:** Use **`daydream.call_tool`** strictly for write/proposal calls (`mcp:write`). All evidence submissions are staged as drafts for human review — never auto-approve or delete existing evidence.
- **Rate-limit budget:** Prefer `daydream.search_tools` + `daydream.read_tool` / `daydream.call_tool` (**120 req/min**) over `daydream.ask` / `daydream.propose` (**10 req/min**).
- **Secret hygiene (critical):** Scrub all secrets (`AKIA...`, `ghp_...`, `sk-...`, `Bearer ...`, PEM private keys, passwords, cookies, signing secrets) from every excerpt, config snippet, or command output before staging.

## Step-by-Step Workflow

### 1. Read Governing SOP / Policy
1. Call `daydream.search_tools` with `query: "evidence pbc audit control"` to discover audit request, evidence, and control read tools.
2. Load any workspace Audit / Evidence Collection playbook via `skills.load` or `daydream://skills/*`.
3. Call `daydream.read_tool` to review audit period dates, evidence freshness requirements, sampling criteria, and naming conventions.

### 2. Inspect 1–2 Approved Exemplars
1. Use `daydream.read_tool` to inspect 1–2 previously approved PBC evidence items for the same audit or framework.
2. Match the workspace's exact metadata fields (control ID, observation period, collection timestamp, source system, and reviewer summary).

### 3. Gather Ground Truth from Local Repo / IaC / KB
1. Use `daydream.read_tool` to fetch the open PBC request(s), linked controls, and acceptance criteria.
2. Collect verifiable, in-period ground truth from the local repo/IaC/CI:
   - Configuration-as-code definitions (Terraform, Kubernetes, GitHub Actions, IAM policies, security headers, encryption settings)
   - Git history / PR review enforcement / release tags within the audit window
   - Automated test or security scan configs (SAST, dependency scanning, secret scanning)
3. Verify each collected artifact directly satisfies the auditor's acceptance criteria and falls within the audit period. Flag any artifact that requires a live cloud/IdP screenshot or admin export not available locally.

### 4. Stage Grouped Drafts under One `draft_group_id`
1. Call `daydream.search_tools` with `query: "evidence pbc"` and `include_writes: true` to discover allowlisted evidence staging write tools.
2. Generate one UUID for `draft_group_id` and pass it to every `daydream.call_tool` write call so all PBC evidence drafts appear in one Approval Bundle.
3. Include exact file paths, commit SHAs, audit period coverage, and a short explanation of how each artifact satisfies the control.

### 5. Verify via `draft_groups.get`
1. Call **`daydream.read_tool`** with:
   ```json
   {
     "tool_id": "draft_groups.get",
     "arguments": { "draft_group_id": "<your-draft-group-uuid>" }
   }
   ```
2. Confirm every PBC request is mapped cleanly, audit dates match, and zero raw secrets were included.

### 6. Present Concise Summary + Approval Bundle URL
Return a concise summary with:
- **PBC requests addressed:** Request ID, control mapping, and artifact source.
- **Remaining manual exports:** Any items requiring external SaaS/cloud console exports.
- **Drafts staged:** Count and list of staged evidence items.
- **Approval Bundle URL:** The clickable Daydream approval link from `draft_groups.get`.
