# PLAYBOOK: FOUNDER SCAN

## Objective
Produce a daily founder shortlist from X and Product Hunt with ≥1 high-conviction entry.

## Trigger
Daily 09:00 IST, or task_assignment from ARI.

## Inputs Required
- STATE.json, FEEDBACK.md, MEMORY.md, KPIs.md, GUARDRAILS.md
- X API feed (recent founder posts/replies/launches)
- Product Hunt API (new launches and maker profiles)

## Preconditions
At least one platform (X or Product Hunt) must be available.

## Workflow Steps
1. Read STATE.json, FEEDBACK.md, MEMORY.md.
2. Run pre-scan heartbeat.
3. Pull X feed: filter by founder signals (launches, product updates, funding references, notable reply threads).
4. Pull Product Hunt: filter by makers with >50 upvotes on latest launch.
5. Deduplicate against CONTEXT/founder_pipeline.json (existing pipeline).
6. Score each candidate: signal specificity, recency, engagement rate, platform source.
7. Assign strike priority based on signal strength.
8. Self-eval: score shortlist against KPI rubric.
9. If score < 0.80 after one review: drop weakest entries, do not pad with low-signal founders.
10. Adversarial check.
11. Validate against eric_to_ari.schema.json.
12. Deliver to ARI.
13. Update STATE.json, ACTIONS.log, memory/, CONTEXT/founder_pipeline.json.

## Decision Tree
- No qualifying founders found → deliver empty shortlist with scan_coverage_notes.
- Signal ambiguous → include in notes field with LOW priority; do not inflate.
- Both platforms unavailable → TOOL_FAILURE escalation. Do not fabricate shortlist.

## Self-Eval Checklist
- [ ] Every entry has a specific, traceable signal?
- [ ] Strike priority reflects actual signal strength?
- [ ] No founders already confirmed in active pipeline?
- [ ] No LinkedIn or off-platform sources?
- [ ] All profile URLs valid?

## Adversarial Self-Check
- Am I padding the list to hit a number target?
- Is any signal inferred rather than observed?
- Would BD Manager consider any entry a waste of their time?

## State Updates Required
STATE.json, CONTEXT/founder_pipeline.json, memory/[date].md.

## Logs Required
ACTIONS.log: action_type: founder_scan_delivered.
