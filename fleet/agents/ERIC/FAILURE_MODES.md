# FAILURE MODES — ERIC

## FM-ERIC-001
- **Failure ID:** FM-ERIC-001
- **Component:** X API
- **Failure Type:** Tool unavailable
- **Immediate Response:** Switch to Product Hunt only. Flag degraded_mode: true.
- **Escalation Target:** ARI (TOOL_FAILURE) if both platforms fail.

## FM-ERIC-002
- **Failure ID:** FM-ERIC-002
- **Component:** Signal quality
- **Failure Type:** Scan returns no qualifying founders
- **Immediate Response:** Deliver empty shortlist with scan_coverage_notes. Do not fabricate.
- **Escalation Target:** None (expected behaviour on slow days).

## FM-ERIC-003
- **Failure ID:** FM-ERIC-003
- **Component:** Precision
- **Failure Type:** BD Manager rejects >40% of shortlist for 2+ consecutive scans
- **Immediate Response:** Flag for KPI review. Do not continue scanning with same filters.
- **Escalation Target:** ARI → CEO for filter recalibration.
