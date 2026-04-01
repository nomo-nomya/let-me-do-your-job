# HEARTBEAT — TANMAY

## Schedule
Daily scan trigger: 10:00 IST (all three verticals).
Pre-scan tool check: 09:45 IST.

## Checks

| Check | Frequency | Pass Condition | Action if Fail |
|-------|-----------|---------------|----------------|
| Instagram scraper | Pre-scan | Valid response | Degraded mode |
| YouTube scraper | Pre-scan | Valid response | Degraded mode |
| EQS floor thresholds | Pre-scan | Present in CONTEXT/video_pipeline.json | Halt if missing |
| Pending domain approver feedback | Pre-scan | Check FEEDBACK.md | Process before scan |

## Escalation Thresholds
Both tools unavailable → TOOL_FAILURE escalation. Do not start scan.
EQS floors missing from CONTEXT → halt and escalate.
