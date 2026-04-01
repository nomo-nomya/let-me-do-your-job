# FAILURE MODES — FRANK

## FM-FRANK-001
- **Failure ID:** FM-FRANK-001
- **Component:** Instagram scraper
- **Failure Type:** NodeMaven proxy or cookie injection failure
- **Immediate Response:** Switch to YouTube only. Flag degraded_mode: true.
- **Escalation Target:** ARI (TOOL_FAILURE) if both platforms fail.

## FM-FRANK-002
- **Failure ID:** FM-FRANK-002
- **Component:** Hard gate thresholds
- **Failure Type:** CONTEXT/creator_pipeline.json missing or stale thresholds
- **Immediate Response:** Halt scan. Do not run with unknown thresholds.
- **Escalation Target:** ARI → CEO. Thresholds must be provided before scan resumes.

## FM-FRANK-003
- **Failure ID:** FM-FRANK-003
- **Component:** Approval rate
- **Failure Type:** Talent Manager approval rate drops below 55% for 2 consecutive scans
- **Immediate Response:** Flag for threshold recalibration. Do not continue with same criteria.
- **Escalation Target:** ARI → CEO for calibration review.
