# PLAYBOOK: INFRASTRUCTURE FAILURE ESCALATION

## Objective
Detect and escalate when 2 or more agents flag TOOL_FAILURE in the same 60-minute window.

## Trigger
Heartbeat detects 2+ TOOL_FAILURE flags from distinct agents within a 60-minute window.

## Workflow Steps
1. Read ACTIONS.log for all agents. Filter entries where action_type includes tool_failure, within last 60 min.
2. Count distinct agents with failures.
3. If count ≥ 2: treat as infrastructure failure.
4. Pause all agent queues.
5. Construct INFRASTRUCTURE_FAILURE escalation payload.
6. Deliver to CEO immediately via Slack #agent-ari with priority: critical.
7. Begin 30-minute status update cycle until CEO resolves.
8. Log to ACTIONS.log.

## Output Format
```
⚠ INFRASTRUCTURE FAILURE · [ESC_ID]

Affected Agents: [AGENT1], [AGENT2], ...
Failure Window: [HH:MM] – [HH:MM] IST
Failure Type: TOOL_FAILURE (systemic)

Agents paused. CEO action required to resume.
```

## State Updates Required
- All agent queues: frozen (ARI holds, does not route).
- STATE.json: update status to degraded.

## Logs Required
- ACTIONS.log: action_type: infrastructure_failure_escalation.
