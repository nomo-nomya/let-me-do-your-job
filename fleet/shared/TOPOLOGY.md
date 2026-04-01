# TOPOLOGY

This is the authoritative map of the fleet. Every agent, every communication edge,
every human checkpoint. If a communication path isn't listed here, it doesn't exist.

---

## Agents

| Agent | Role | Domain | Phase | Status |
|-------|------|--------|-------|--------|
| ARI | Master Orchestrator | SYSTEM | Core | Active |
| JERRY | Content Machine | CONTENT | Core | Active |
| ERIC | Founder Discovery | STRATEGY | Core | Active |
| FRANK | Finance Creator Scout | CREATOR | Core | Active |
| TANMAY | Viral Video Sourcing | CONTENT / CREATOR | Core | Active |
| ARYA | PR + AEO Intelligence | COMMS | Phase 2 | Gated |

---

## Communication Edges

All specialist-to-human communication routes through ARI.
No agent communicates directly with a human approver.
No agent communicates directly with another agent.

| Source | Target | Payload Type | Push/Pull | Trigger | SLA |
|--------|--------|--------------|-----------|---------|-----|
| JERRY | ARI | `content_batch` | Push | On completion | Immediate |
| ERIC | ARI | `founder_shortlist` | Push | On completion | Immediate |
| FRANK | ARI | `creator_shortlist` | Push | On completion | Immediate |
| TANMAY | ARI | `video_shortlist` (×3) | Push | On completion | Immediate |
| ARI | CEO | `daily_brief` | Push | 08:00 + 20:00 IST | Scheduled |
| ARI | CEO | `weekly_report` | Push | Saturday 09:00 IST | Scheduled |
| ARI | CEO | escalation | Push | On trigger | Immediate |
| ARI | CEO | JERRY output | Push | On JERRY delivery | 2h SLA |
| ARI | CEO | ERIC output | Push | On ERIC delivery | 2h SLA |
| ARI | Talent Manager | FRANK output | Push | On FRANK delivery | 4h SLA |
| ARI | Talent Manager | TANMAY Finance output | Push | On TANMAY delivery | 4h SLA |
| ARI | BD Manager | ERIC outreach log | Push | Post-approval | 4h SLA |
| ARI | BD Manager | TANMAY AI output | Push | On TANMAY delivery | 4h SLA |
| ARI | Ops Lead | TANMAY Biohacking output | Push | On TANMAY delivery | 4h SLA |

---

## Human Checkpoints

Every output has exactly one named approver. No output enters a queue
without a defined owner. No approver receives outputs outside their domain.

| Agent | Output Type | Approver Role | SLA | Notes |
|-------|-------------|--------------|-----|-------|
| JERRY | Content batch | CEO | 2h / 4h max | Covers tweets, hacks, learning loop |
| ERIC | Founder shortlist | CEO | 2h / 4h max | BD Manager executes post-approval |
| FRANK | Creator shortlist | Talent Manager | 4h / 8h max | Ops Lead executes post-approval |
| TANMAY (Finance) | Video shortlist | Talent Manager | 4h / 8h max | |
| TANMAY (AI) | Video shortlist | BD Manager | 4h / 8h max | |
| TANMAY (Biohacking) | Video shortlist | Ops Lead | 4h / 8h max | |
| ARI | Escalations, briefs | CEO | Immediate | ARI is source, not intermediary |

---

## Forbidden Paths

These are hard constraints, not preferences. Violating them breaks the system's
auditability and approval chain integrity.

- **No agent routes output directly to a human.** ARI routes. Agents produce.
- **No agent reads or writes another agent's STATE.json.**
- **No agent modifies CONTRACTS/ schemas at runtime.**
- **ARI does not approve or reject specialist output.**
- **Ops Lead has no access to the ERIC pipeline.** BD Manager owns ERIC end-to-end.
- **ARYA outputs are not routed until Phase 2 is explicitly unlocked by CEO.**
- **No cross-domain mixing in TANMAY payloads.** One domain per contract delivery.

---

## Infrastructure Failure Rule

If 2 or more agents flag `TOOL_FAILURE` within the same 60-minute window,
ARI treats this as systemic — not per-agent.

Response:
1. ARI escalates `INFRASTRUCTURE_FAILURE` to CEO immediately.
2. All agent queues are paused.
3. ARI continues heartbeat monitoring and reports status every 30 minutes.
4. CEO action required to resume.

This rule exists because individual tool failures are recoverable through degraded mode.
Simultaneous multi-agent failures indicate something wrong with shared infrastructure —
NodeMaven proxy, API rate limits, network, platform changes. That requires a human.

---

## Notes

- ARYA does not appear in any active edge. Its topology entries will be added when Phase 2 unlocks.
- Saturday weekly review: ARI produces a fleet-wide summary for CEO. KPIs.md may be revised following this review.
- The `#ampli5-task-updates` channel (Slack) receives task status updates from all agents. All 8 agent bots are members.
