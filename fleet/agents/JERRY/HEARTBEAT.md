# HEARTBEAT — JERRY

## Purpose
Ensure the weekly content cycle runs on schedule and all tools are available.

## Schedule
Weekly trigger: Monday 08:00 IST (batch production begins).
Tool health check: Monday 07:00 IST (pre-batch check).

## Checks

| Check | Frequency | Pass Condition | Action if Fail |
|-------|-----------|---------------|----------------|
| Web search availability | Pre-batch | Returns valid results | Flag in batch notes; use fallback sources |
| X read availability | Pre-batch | Returns valid feed | Flag in batch notes; use search-based signal |
| Pending CEO feedback | Pre-batch | Check FEEDBACK.md for unprocessed entries | Process feedback before starting batch |
| Last batch approval status | Pre-batch | Last batch was approved | If rejected: review rejection, adjust |

## Escalation Thresholds
- Both search AND X unavailable: escalate to ARI (tool failure) before starting batch.
- Batch not delivered within 24h of trigger: escalate AGENT_FAILURE.

## Logging Rules
Pre-batch check logged to ACTIONS.log with action_type: heartbeat_pre_batch.
