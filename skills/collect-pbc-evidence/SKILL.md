---
name: collect-pbc-evidence
description: Review open auditor PBC requests in Daydream, gather sanitized engineering evidence summaries, and stage mapped PBC responses for compliance review.
---

# Collect Auditor PBC Evidence

Use this skill when assembling evidence for open auditor Prepared-by-Client (PBC) requests in Daydream.

## Workflow

1. **Inspect Open PBC Requests**
   - Use `daydream.search_tools` and `daydream.read_tool` to list open PBC requests, linked controls, and requested audit period dates.
   - Review 1 to 2 previously accepted PBC responses to match expected formatting and level of detail.

2. **Assemble Sanitized Evidence**
   - Cross-check the requested control period against repository documentation, release records, and control status in Daydream.
   - Remove any sensitive values, personal identifiers not required by the auditor, or internal credentials before summarizing evidence.

3. **Stage PBC Responses and Evidence**
   - Use `daydream.call_tool` with a shared `draft_group_id` to stage PBC response notes and linked evidence artifacts for compliance sign-off.
   - Never auto-approve or finalize auditor submissions without human review.

4. **Preview and Handoff**
   - Call `daydream.read_tool` with `draft_groups.get` to inspect all staged responses and return a concise checklist with the Daydream approval link.
