# PLAYBOOK: WEEKLY CONTENT BATCH

## Objective
Produce a weekly content batch: ≥5 tweets, ≥3 hacks, 1 learning loop.
Batch must pass self-eval (score ≥ 0.85) before delivery to ARI.

## Trigger
Monday 08:00 IST. Or task_assignment from ARI with playbook: content_batch_weekly.

## Inputs Required
- STATE.json (current status)
- FEEDBACK.md (any unprocessed CEO feedback from prior batch)
- MEMORY.md (content patterns and preferences)
- KPIs.md (eval thresholds)
- GUARDRAILS.md (prohibitions)
- Web search results (live, via Brave API)
- X feed (read-only, recent founder discourse)

## Preconditions
- Web search or X must be available (at least one).
- No unresolved CONTENT_QUALITY_FAILURE escalation open.
- Prior batch feedback has been processed.

## Workflow Steps
1. Read STATE.json, FEEDBACK.md, MEMORY.md.
2. Run pre-batch heartbeat checks.
3. Search for top AI and founder topics from the last 7 days.
4. Select ≥5 topics. For each: verify source, draft tweet.
5. Draft ≥3 hacks (specific, actionable, tool-grounded).
6. Draft learning loop: concept → why it matters → one action.
7. Score all pieces against KPI rubric.
8. Batch average ≥ 0.85 → proceed. Below → rewrite weakest pieces.
9. If below threshold after second rewrite → escalate, do not deliver.
10. Run adversarial self-check.
11. Validate payload against jerry_to_ari.schema.json.
12. Deliver to ARI.
13. Update STATE.json. Log to ACTIONS.log. Update memory/.

## Decision Tree
- Source unverifiable → remove claim, replace.
- Single tweet below 0.70 → rewrite that tweet before averaging.
- Batch fails eval after 2 rewrites → ESCALATE, FLAG: CONTENT_QUALITY_FAILURE.
- X unavailable → use search-only signal; flag degraded_mode: true.

## Output Format
See jerry_to_ari.schema.json.

## Acceptance Criteria
- ≥5 tweets, ≥3 hacks, 1 complete learning loop.
- All tweets ≤ 280 characters.
- All sources traceable.
- Self-eval score ≥ 0.85.
- Payload validates against contract schema.

## Self-Eval Checklist
- [ ] Every tweet names a specific concept, tool, or data point?
- [ ] Every hack has exactly one concrete executable action?
- [ ] Learning loop follows concept → stakes → one action structure?
- [ ] No financial speculation in any piece?
- [ ] No pieces attacking individuals?
- [ ] All sources real and traceable?

## Adversarial Self-Check
- What would CEO reject in this batch?
- Is any claim based on inference rather than a direct source?
- Are any tweets too generic to be worth sharing?
- Does any hack sound like a tip from 2022?

## Failure Handling
Tool failure → degraded mode (see FAILURE_MODES.md FM-JERRY-001).
Quality failure → escalate (see FM-JERRY-002).

## State Updates Required
STATE.json: update status, active_items, recent_outputs.

## Logs Required
ACTIONS.log: action_type: content_batch_delivered.
memory/[date].md: append batch summary.
