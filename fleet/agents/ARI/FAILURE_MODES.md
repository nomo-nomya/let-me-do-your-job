# FAILURE MODES — ARI

## FM-ARI-001
- **Failure ID:** FM-ARI-001
- **Component:** Slack delivery
- **Failure Type:** Tool unavailable
- **Symptoms:** Slack API returns non-200 or times out
- **Detection:** Heartbeat tool check every 30 min
- **Immediate Response:** Queue output. Retry every 5 min.
- **Degradation Path:** Hold queue, continue logging, continue routing internally.
- **Escalation Target:** CEO after 30 min unavailability
- **Recovery Criteria:** Successful Slack API response + queued items delivered
- **Preventive Fix:** Monitor Slack status page; alert on incident before delivery failure

## FM-ARI-002
- **Failure ID:** FM-ARI-002
- **Component:** STATE.json write
- **Failure Type:** Write validation failure / snapshot failure
- **Symptoms:** Pre-write snapshot fails or STATE.json fails schema validation post-write
- **Detection:** Post-write validation check
- **Immediate Response:** Abort write. Restore from last good snapshot.
- **Degradation Path:** Mark ARI status DEGRADED immediately. Halt all non-critical routing. Continue processing only active critical escalations already in flight. Do not accept new payloads from specialist agents until persistent state is recovered and validated. Normal operation requires a validated STATE.json write — unpersisted routing state is not acceptable for the control plane.
- **Escalation Target:** CEO immediately
- **Recovery Criteria:** Successful validated write to STATE.json

## FM-ARI-003
- **Failure ID:** FM-ARI-003
- **Component:** Routing table
- **Failure Type:** Invalid TARGET_DOMAIN in received payload
- **Symptoms:** Payload arrives with unknown or mismatched TARGET_DOMAIN
- **Detection:** Pre-routing envelope validation
- **Immediate Response:** Reject payload. Log with FLAG: DATA_ERROR.
- **Degradation Path:** N/A — payload is rejected, not queued.
- **Escalation Target:** CEO if >3 DATA_ERROR events in one hour

## FM-ARI-004
- **Failure ID:** FM-ARI-004
- **Component:** Agent health
- **Failure Type:** Agent reports 2 consecutive failed cycles
- **Symptoms:** Agent STATE.json status = error; ACTIONS.log shows consecutive failures
- **Detection:** Heartbeat every 15 min
- **Immediate Response:** Freeze agent queue. Escalate AGENT_FAILURE to CEO.
- **Degradation Path:** Fleet continues without affected agent. Other agents unaffected.
- **Escalation Target:** CEO
- **Recovery Criteria:** CEO explicitly reactivates agent
