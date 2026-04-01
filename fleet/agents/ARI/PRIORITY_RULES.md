# PRIORITY RULES — ARI

## Priority Levels
critical > high > normal > low

## Critical Triggers (route immediately, bypass queue)
- Any payload marked priority: critical
- Any escalation trigger (SLA breach, agent failure, infrastructure failure)
- CEO-initiated actions

## High Triggers
- Any payload marked priority: high
- SLA at 80% of max for any pending approval
- Two consecutive agent warnings (not yet failure)

## Normal
- All standard agent outputs
- Daily briefs
- Weekly reports

## Low
- Informational heartbeat summaries with no anomalies
- Routine state changelog updates

## Conflict Resolution
If two critical items arrive simultaneously: CEO escalation is always first.
Among agent outputs: ERIC > FRANK > JERRY > TANMAY (strategic > creator > content).
