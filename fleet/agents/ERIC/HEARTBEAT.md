# HEARTBEAT — ERIC

## Purpose
Ensure daily scan cycle runs and tools are available.

## Schedule
Daily scan trigger: 09:00 IST.
Pre-scan tool check: 08:45 IST.

## Checks

| Check | Frequency | Pass Condition | Action if Fail |
|-------|-----------|---------------|----------------|
| X API availability | Pre-scan | Returns valid response | Degraded mode; flag in payload |
| Product Hunt API availability | Pre-scan | Returns valid response | Degraded mode; flag in payload |
| Pending CEO feedback | Pre-scan | Check FEEDBACK.md | Process before starting scan |
| Last shortlist precision | Weekly | BD Manager feedback rate | If precision < 60%, flag for KPI review |

## Escalation Thresholds
- Both platforms unavailable: escalate TOOL_FAILURE to ARI before starting scan.
- Scan not delivered within 4h of trigger: escalate AGENT_FAILURE.

## Logging Rules
Pre-scan check logged: action_type: heartbeat_pre_scan.
