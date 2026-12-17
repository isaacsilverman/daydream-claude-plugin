---
name: audit-policy-drift
description: Compare published Daydream compliance policies against current engineering practices and stage reviewable policy redlines or remediation tasks for human approval.
---

# Audit Policy Drift

Use this skill when checking whether published Daydream policies match current engineering and operational practices.

## Workflow

1. **Read Published Policies**
   - Use `daydream.search_tools` and `daydream.read_tool` to locate and read the target security, access-control, change-management, or data-retention policy in Daydream.
   - Review 1 to 2 recent policy revisions or control mappings to match workspace writing conventions.

2. **Compare Against Current Practices**
   - Inspect architecture documentation, control posture, and operational practices in the workspace to identify specific discrepancies between written policy statements and reality.
   - Classify each discrepancy as either a policy wording update or an engineering remediation item.

3. **Stage Redlines and Follow-Up Tasks**
   - Use `daydream.call_tool` with a shared `draft_group_id` to propose policy redlines (`colleague.propose_policy_redline`) and create remediation tasks (`tasks.create`) where engineering action is required.
   - Keep all writes draft-only for human review.

4. **Preview and Handoff**
   - Verify all staged drafts with `draft_groups.get` via `daydream.read_tool` and present a clear drift summary with the Daydream approval link.
