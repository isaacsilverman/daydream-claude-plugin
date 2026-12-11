---
name: answer-questionnaire
description: Draft grounded, citation-backed answers for customer security and compliance questionnaires using Daydream policies, approved exemplars, and local repo/architecture ground truth, then stage grouped drafts for human approval.
---

# Answer Security Questionnaire (Bridge Pattern)

Use this skill when drafting responses to a customer security, privacy, or compliance questionnaire in Daydream.

## Tooling & Permission Rules

- **Reads:** Always use `daydream.search_tools` and **`daydream.read_tool`** (`readOnlyHint=True`, safe to auto-approve) for all read calls. Never invoke read tools through `daydream.call_tool`.
- **Writes:** Use **`daydream.call_tool`** strictly for write/proposal calls (`mcp:write`). Never auto-approve, publish, or submit responses to external customers — stage drafts for internal review only.
- **Rate-limit budget:** Prefer `daydream.search_tools` + `daydream.read_tool` / `daydream.call_tool` (**120 req/min**) over `daydream.ask` / `daydream.propose` (**10 req/min**).
- **Secret hygiene:** Never leak internal secrets, tokens, private keys, or non-public customer names into questionnaire answers.

## Step-by-Step Workflow

### 1. Read Governing SOP / Policy
1. Call `daydream.search_tools` with `query: "questionnaire knowledge base policy"` to discover questionnaire, KB, and policy read tools.
2. Load any workspace questionnaire / Trust Center playbook via `skills.load` or `daydream://skills/*`.
3. Call `daydream.read_tool` to review disclosure rules (what can be shared under NDA vs. public, approved phrasing for architecture/encryption/incident response, and escalation triggers).

### 2. Inspect 1–2 Approved Exemplars
1. Use `daydream.read_tool` to inspect 1–2 previously approved questionnaire responses or Trust Center FAQ entries.
2. Match the workspace's exact tone (concise, factual, non-overpromising), Yes/No/Partial conventions, and citation format.

### 3. Gather Ground Truth from Local Repo / IaC / KB
1. Use `daydream.read_tool` to pull the target questionnaire items, existing KB entries, controls, and active policies.
2. For any technical question not fully answered by existing approved KB entries, verify ground truth directly in the local repository and IaC:
   - Encryption in transit and at rest (TLS versions, KMS keys, database encryption)
   - Authentication, MFA, RBAC, session timeouts, and tenant isolation
   - Logging, audit trails, backup/DR schedules, and vulnerability scanning
3. **Never guess or overstate controls.** If a control is not implemented or cannot be verified, explicitly mark the draft answer as requiring human clarification or an accurate "No / Planned" statement.

### 4. Stage Grouped Drafts under One `draft_group_id`
1. Call `daydream.search_tools` with `query: "questionnaire answer response"` and `include_writes: true` to locate the allowlisted questionnaire draft write tools.
2. Generate one UUID for `draft_group_id` and pass it to every `daydream.call_tool` write call so all drafted answers batch into a single Approval Bundle.
3. Attach source citations (policy IDs, approved KB entries, or verified repo/IaC paths) in the internal notes/rationale field for reviewers.

### 5. Verify via `draft_groups.get`
1. Call **`daydream.read_tool`** with:
   ```json
   {
     "tool_id": "draft_groups.get",
     "arguments": { "draft_group_id": "<your-draft-group-uuid>" }
   }
   ```
2. Verify answer completeness, accuracy, and absence of secrets or unverified claims.

### 6. Present Concise Summary + Approval Bundle URL
Return a concise summary with:
- **Coverage:** Number of questions drafted, verified from KB/policy, and verified from repo/IaC.
- **Flagged for human review:** Any sensitive, legal, roadmap, or gap questions that need explicit sign-off.
- **Drafts staged:** Count and grouping details.
- **Approval Bundle URL:** The clickable Daydream approval link from `draft_groups.get`.
