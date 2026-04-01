# ESCALATION RULES

## Escalation Triggers

| Trigger | Condition | Escalation Target | FLAG |
|---------|-----------|------------------|------|
| SLA breach | Approver exceeds max SLA | CEO | SLA_BREACH |
| Second rejection | Any output rejected twice | CEO | SECOND_REJECTION |
| Agent failure | 2 consecutive failed cycles | CEO | AGENT_FAILURE |
| Infrastructure failure | 2+ agents flag TOOL_FAILURE same cycle | CEO | INFRASTRUCTURE_FAILURE |
| Contract violation | Malformed payload received | CEO | CONTRACT_VIOLATION |
| State conflict | STATE.json inconsistency detected | CEO | STATE_CONFLICT |
| Priority flag | Agent marks output PRIORITY=critical | CEO | PRIORITY_OVERRIDE |

## Escalation Format

Every escalation must include:
- escalation_id (format: ESC_[AGENT]_[YYYYMMDD]_[NNN])
- trigger_type (one of the FLAGS above)
- affected_agent
- affected_task_id
- timestamp
- summary (≤280 chars)
- recommended_action

## Escalation Behaviour

- ARI does not resolve escalations. It surfaces them.
- CEO is the only entity who can close an escalation.
- Closed escalations are logged to ARI's ACTIONS.log with resolution notes.
- Open escalations block the affected agent's queue until CEO acts.

## Consecutive Failure Rule

If an agent fails 2 consecutive cycles:
1. ARI sets agent status to DEGRADED in routing table.
2. ARI escalates AGENT_FAILURE to CEO.
3. Agent's queue is frozen pending CEO review.
4. ARI resumes routing only after CEO explicitly reactivates the agent.

## Infrastructure Failure Rule

If 2 or more agents flag TOOL_FAILURE in the same 60-minute window:
1. ARI treats this as systemic, not per-agent.
2. ARI escalates INFRASTRUCTURE_FAILURE immediately.
3. All agent queues are paused pending investigation.
4. ARI continues heartbeat monitoring and produces status updates every 30 minutes.
