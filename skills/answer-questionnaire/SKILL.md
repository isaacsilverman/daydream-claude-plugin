---
name: answer-questionnaire
description: Inspect active customer security questionnaires in Daydream, verify answers against workspace controls and engineering documentation, and stage cited draft responses for human review.
---

# Answer Security Questionnaire

Use this skill when drafting responses to customer security questionnaires, DDQs, or RFPs tracked in Daydream.

## Workflow

1. **Load Questionnaire and Unanswered Items**
   - Use `daydream.search_tools` and `daydream.read_tool` to list active outgoing responses and retrieve unanswered questions.
   - Read company profile facts, published policies, and control status in Daydream via `daydream.read_tool`.

2. **Inspect Approved Precedent**
   - Review 1 to 2 recently completed questionnaires in Daydream to match workspace tone, phrasing, and level of technical detail.

3. **Verify Technical Accuracy**
   - Cross-check each security, privacy, encryption, access-control, and retention question against current architecture documentation and implementation details in the workspace.
   - Flag any gaps or unverified claims explicitly rather than guessing.

4. **Stage Draft Answers and Preview**
   - Use `daydream.call_tool` with `outgoing_responses.propose_answers` (sharing a `draft_group_id` if staging companion tasks) so only unanswered or draft items are populated without modifying human-approved answers.
   - Verify staged items via `draft_groups.get` and present a concise review summary with citations and the Daydream approval link.
