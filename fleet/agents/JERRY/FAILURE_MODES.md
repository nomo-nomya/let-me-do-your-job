# FAILURE MODES — JERRY

## FM-JERRY-001
- **Failure ID:** FM-JERRY-001
- **Component:** Web search
- **Failure Type:** Tool unavailable
- **Symptoms:** Brave API returns error or timeout
- **Detection:** Pre-batch heartbeat
- **Immediate Response:** Switch to fallback sources from MEMORY.md.
- **Degradation Path:** Produce batch using known sources. Flag degraded_mode: true in payload.
- **Escalation Target:** ARI (TOOL_FAILURE flag)
- **Recovery Criteria:** Successful search API response

## FM-JERRY-002
- **Failure ID:** FM-JERRY-002
- **Component:** Self-eval
- **Failure Type:** Batch quality below threshold after 2 rewrites
- **Symptoms:** Self-eval score < 0.80 after second rewrite attempt
- **Detection:** Post-rewrite self-eval score
- **Immediate Response:** Stop. Do not deliver.
- **Degradation Path:** None — do not deliver substandard content.
- **Escalation Target:** ARI → CEO with FLAG: CONTENT_QUALITY_FAILURE
- **Recovery Criteria:** CEO provides guidance; JERRY reruns with adjusted brief

## FM-JERRY-003
- **Failure ID:** FM-JERRY-003
- **Component:** Contract validation
- **Failure Type:** Outbound payload fails schema validation
- **Symptoms:** jerry_to_ari.schema.json validation error
- **Detection:** Pre-send validation
- **Immediate Response:** Fix payload. Do not send invalid contract.
- **Degradation Path:** None — fix before send.
- **Escalation Target:** ARI if fix cannot be made within one retry
