# PLAYBOOK: DAILY BRIEF

## Objective
Produce a concise morning (08:00 IST) and evening (20:00 IST) fleet health summary for CEO.

## Trigger
Scheduled cron: 08:00 IST and 20:00 IST daily.

## Inputs Required
- All agent STATE.json files (read-only)
- Pending approvals from CONTEXT/routing_state.json
- ACTIONS.log entries from last 12 hours
- Active escalations from CONTEXT/routing_state.json

## Preconditions
ARI must have read access to all agent STATE.json files.
Slack delivery must be operational.

## Workflow Steps
1. Read all agent STATE.json files. Note: status, queue depth, blocked items.
2. Read CONTEXT/routing_state.json. Extract pending approvals and their SLA status.
3. Read ACTIONS.log for last 12 hours. Identify anomalies and failures.
4. Count outputs delivered and approved in the last 12 hours.
5. Draft brief (see Output Format below).
6. Score brief against KPIs (completeness, actionability).
7. If self-eval score < 0.85, rewrite.
8. Run adversarial check.
9. Deliver to CEO via Slack #agent-ari.
10. Update STATE.json. Log to ACTIONS.log.

## Decision Tree
- If any agent status = ERROR: flag as CRITICAL in brief header.
- If any escalation is open and unresolved > 4h: flag as URGENT.
- If all agents idle and no pending approvals: brief is "All clear."
- If Slack unavailable: queue brief, retry every 5 min, escalate after 30 min.

## Output Format
```
AMPLI5 OS · [MORNING/EVENING] BRIEF · [DATE] [TIME] IST

FLEET STATUS
[AGENT]: [status] | queue: [N] | last output: [HH:MM]
...

PENDING APPROVALS ([N])
- [AGENT] → [APPROVER ROLE]: [task_id] | SLA: [Nh remaining]
...

OPEN ESCALATIONS ([N])
- [ESC_ID]: [one-line summary]
...

OUTPUTS DELIVERED (LAST 12H): [N]
OUTPUTS APPROVED (LAST 12H): [N]

[All clear. / Action required: see escalations above.]
```

## Acceptance Criteria
- All 5 active agents represented.
- All pending approvals listed with SLA remaining.
- All open escalations listed.
- Brief delivered within 5 minutes of scheduled trigger.

## Self-Eval Checklist
- [ ] All agents covered?
- [ ] All pending approvals with SLA status?
- [ ] All open escalations?
- [ ] Delivered within 5 min of schedule?

## Adversarial Self-Check
- Am I assuming an agent is healthy without reading its STATE.json?
- Is any escalation being omitted because it seems minor?
- Is the SLA remaining accurate based on actual timestamp, not an estimate?

## State Updates Required
- STATE.json: update `recent_outputs` with brief task_id.
- CONTEXT/routing_state.json: no change.

## Logs Required
- ACTIONS.log: one entry with action_type: daily_brief_delivered.
