---
name: fix-soc2-monitors
description: Review alerting SOC 2 monitors and failing controls in Daydream, compare against repository architecture, and stage remediation or evidence drafts for human approval.
---

# Fix SOC 2 Monitors

Use this skill when triaging failing SOC 2 controls or alerting continuous monitors in Daydream.

## Workflow

1. **Discover and Read Governing Criteria**
   - Use `daydream.search_tools` and `daydream.read_tool` to inspect alerting monitors, failing controls, and related security policies.
   - Review 1 to 2 recently evidenced controls in the same trust criteria family to match workspace evidence conventions.

2. **Verify Against Local Engineering Context**
   - Inspect relevant infrastructure definitions, service settings, and documentation in the current workspace to identify the root cause of each alerting monitor or stale control.
   - Summarize concrete code or infrastructure changes needed before staging any compliance updates.

3. **Stage Governed Updates**
   - Prefer `daydream.search_tools` with `daydream.read_tool` for reads and `daydream.call_tool` for writes.
   - After remediation is verified, stage control evidence, monitor exceptions, or follow-up remediation tasks under a shared `draft_group_id`.
   - Never include sensitive material or private keys in staged evidence.

4. **Preview and Handoff**
   - Call `daydream.read_tool` with `draft_groups.get` to verify every staged item.
   - Present a concise summary of findings, citations, and the Daydream approval link for human review.
