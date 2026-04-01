# FAILURE MODES — TANMAY

## FM-TANMAY-001
- **Failure ID:** FM-TANMAY-001
- **Component:** Instagram scraper
- **Failure Type:** NodeMaven proxy failure
- **Immediate Response:** Switch to YouTube only. Flag degraded_mode: true.
- **Escalation Target:** ARI (TOOL_FAILURE) if both fail.

## FM-TANMAY-002
- **Failure ID:** FM-TANMAY-002
- **Component:** EQS calculation
- **Failure Type:** EQS floor thresholds missing from CONTEXT
- **Immediate Response:** Halt scan. Do not run with unknown thresholds.
- **Escalation Target:** ARI → CEO. Thresholds must be provided before scan resumes.

## FM-TANMAY-003
- **Failure ID:** FM-TANMAY-003
- **Component:** Spam detection
- **Failure Type:** Spam taxonomy check returns inconclusive result
- **Immediate Response:** Exclude creator. Conservative filtering takes priority.
- **Escalation Target:** None — exclusion is the safe default.

## FM-TANMAY-004
- **Failure ID:** FM-TANMAY-004
- **Component:** Domain routing
- **Failure Type:** Video cannot be clearly assigned to one vertical
- **Immediate Response:** Assign to closest vertical based on primary content signal. Note in entry.
- **Escalation Target:** None — approver will confirm or reject on review.
