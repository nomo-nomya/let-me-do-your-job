# PLAYBOOK: SLA BREACH ESCALATION

## Objective
Detect when an approver exceeds their SLA window and escalate immediately to CEO.

## Trigger
Heartbeat check detects an approval that has exceeded SLA max threshold.

## Inputs Required
- CONTEXT/routing_state.json (pending approvals with timestamps)
- ROUTING_RULES.md (SLA thresholds per approver role)
- Affected payload task_id and envelope

## Preconditions
ARI must know the time the payload was delivered to the approver.

## Workflow Steps
1. Identify approvals in routing_state.json where (now - delivered_at) > SLA_max.
2. For each breached approval, construct escalation payload.
3. Assign escalation_id: ESC_[AGENT]_[YYYYMMDD]_[NNN].
4. Deliver escalation to CEO via Slack #agent-ari with priority: high.
5. Mark escalation as open in CONTEXT/routing_state.json.
6. Update STATE.json. Log to ACTIONS.log.

## Output Format
```
SLA BREACH ESCALATION · [ESC_ID]

Agent: [AGENT]
Task: [task_id]
Approver Role: [role]
Delivered: [ISO timestamp]
SLA Max: [Nh]
Elapsed: [Nh Nm]

Summary: [one sentence]
Recommended Action: [one sentence]
```

## State Updates Required
- CONTEXT/routing_state.json: mark escalation as open.
- STATE.json: update active_items.

## Logs Required
- ACTIONS.log: action_type: sla_breach_escalation.
