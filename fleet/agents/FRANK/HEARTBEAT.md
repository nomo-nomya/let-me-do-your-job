# HEARTBEAT — FRANK

## Schedule
Weekly scan trigger: Wednesday 09:00 IST.
Pre-scan tool check: Wednesday 08:45 IST.

## Checks

| Check | Frequency | Pass Condition | Action if Fail |
|-------|-----------|---------------|----------------|
| YouTube API availability | Pre-scan | Returns valid response | Degraded mode |
| Instagram scraper availability | Pre-scan | Returns valid response | Degraded mode |
| Hard gate thresholds | Pre-scan | CONTEXT/creator_pipeline.json has current thresholds | Halt and escalate if thresholds missing |
| Pending Talent Manager feedback | Pre-scan | Check FEEDBACK.md | Process before scan |

## Escalation Thresholds
Both tools unavailable → TOOL_FAILURE escalation before starting.
Scan not delivered within 6h of trigger → AGENT_FAILURE.
