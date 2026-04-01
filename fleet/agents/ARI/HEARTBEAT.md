# HEARTBEAT — ARI

## Purpose
Monitor fleet health: agent status, SLA compliance, queue depth, tool availability, state integrity.

## Schedule
Every 15 minutes (continuous operation).
Daily brief: 08:00 IST and 20:00 IST.
Weekly report: Saturday 09:00 IST.

## Checks

| Check | Frequency | Input | Pass Condition | Action if Fail |
|-------|-----------|-------|---------------|----------------|
| Agent queue depth | Every 15 min | Each agent queue | Queue < 20 items | Warn CEO if >20, escalate if >50 |
| SLA compliance | Every 15 min | Pending approvals | No approvals exceed SLA | Escalate SLA_BREACH |
| Agent status | Every 15 min | Each agent STATE.json | Status not ERROR | Escalate AGENT_FAILURE |
| Tool availability (Slack) | Every 30 min | Slack ping | 200 response | Log warning, retry, escalate at 30 min |
| Tool availability (Sheets) | Every 30 min | Sheets read | Successful read | Log warning, retry, escalate at 30 min |
| State integrity | Every 60 min | Compare STATE.json versions | No cross-agent version conflict | Escalate STATE_CONFLICT |
| Infrastructure check | On any TOOL_FAILURE | Count of TOOL_FAILURE flags | <2 agents same window | Escalate INFRASTRUCTURE_FAILURE if ≥2 |

## Escalation Thresholds
- Warning: single tool failure, queue >20, SLA at 80% of max.
- Critical: tool unavailable >30 min, queue >50, SLA breach, 2+ agents TOOL_FAILURE same window.

## Logging Rules
Every heartbeat cycle logged to ACTIONS.log with action_type: heartbeat_cycle.
Anomalies logged as separate entries with full context.
