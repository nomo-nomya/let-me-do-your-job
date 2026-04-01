# PLAYBOOK: WEEKLY CREATOR SCOUT

## Objective
Produce a weekly creator shortlist from YouTube and Instagram.
All entries must pass hard gates and score against the 59/29/12 formula.

## Trigger
Wednesday 09:00 IST, or task_assignment from ARI.

## Inputs Required
- STATE.json, FEEDBACK.md, MEMORY.md, KPIs.md, GUARDRAILS.md
- CONTEXT/creator_pipeline.json (hard gate thresholds + existing pipeline)
- YouTube Data API and/or Instagram scraper

## Preconditions
- Hard gate thresholds must be present in CONTEXT/creator_pipeline.json.
- At least one platform must be available.

## Workflow Steps
1. Read STATE.json, FEEDBACK.md, MEMORY.md, CONTEXT/creator_pipeline.json.
2. Run pre-scan heartbeat. Confirm thresholds are present.
3. Scan YouTube: finance creators, sorted by recent upload activity.
4. Scan Instagram: finance creators, sorted by reel engagement.
5. For each candidate: run hard gates first. If any gate fails → exclude immediately.
6. For all gate-passed candidates: apply 59/29/12 formula. Calculate composite score.
7. Rank by composite score. Select top candidates per platform.
8. Self-eval: verify score breakdowns are complete and accurate.
9. Adversarial check.
10. Validate against frank_to_ari.schema.json.
11. Deliver to ARI.
12. Update STATE.json, ACTIONS.log, memory/, CONTEXT/creator_pipeline.json.

## Decision Tree
- Creator fails any hard gate → exclude immediately. Log reason in hard_gate_failures.
- Borderline hard gate (near threshold) → exclude. Err on side of exclusion.
- No qualifying creators after gates → deliver empty shortlist with scan_notes. Do not fabricate.
- Both platforms unavailable → TOOL_FAILURE escalation.

## Self-Eval Checklist
- [ ] Every entry passed all hard gates?
- [ ] Score breakdown present for every entry (reach + engagement + recency)?
- [ ] No creators already confirmed in active pipeline?
- [ ] YouTube and Instagram both represented (if available)?
- [ ] All profile URLs valid?

## Adversarial Self-Check
- Is any creator included despite a borderline hard gate failure?
- Are score breakdowns internally consistent (add up to composite)?
- Would Talent Manager reject any entry for an obvious reason I'm overlooking?

## State Updates Required
STATE.json, CONTEXT/creator_pipeline.json, memory/[date].md.

## Logs Required
ACTIONS.log: action_type: creator_shortlist_delivered.
