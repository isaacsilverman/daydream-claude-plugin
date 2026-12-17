---
name: qualify-vendor
description: Qualify a third-party vendor by combining Daydream vendor policies and approved exemplars with actual product usage context, then staging grouped assessment drafts for human approval.
---

# Qualify Vendor

Use this skill when onboarding or re-qualifying a third-party vendor or subprocessor in Daydream.

## Workflow

1. **Read Governing Vendor Policy**
   - Use `daydream.search_tools` and `daydream.read_tool` to locate the workspace Vendor Risk Management policy, risk tiering rubric, and required diligence artifacts.
   - Load relevant workspace vendor-diligence playbooks via `skills.load`.

2. **Inspect Approved Exemplars**
   - Use `daydream.read_tool` to review 1 to 2 recently approved vendor records in a comparable risk tier so scope, tier rationale, and mitigation notes match workspace precedent.

3. **Verify Actual Product Usage**
   - Check existing vendor records, cases, and findings in Daydream using `daydream.read_tool`.
   - Inspect local project documentation and architecture notes to confirm how the product actually uses the vendor, what data categories are processed, and whether customer data is involved.

4. **Stage Grouped Proposals and Preview**
   - Use `daydream.call_tool` with a shared `draft_group_id` to stage vendor intake, risk assessment updates, or follow-up diligence tasks.
   - Verify staged items with `draft_groups.get` via `daydream.read_tool` and return a clear summary with the Daydream approval link for human review.
