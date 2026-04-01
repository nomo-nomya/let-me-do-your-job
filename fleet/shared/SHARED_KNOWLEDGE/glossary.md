# GLOSSARY

| Term | Definition |
|------|-----------|
| ARI | Master orchestrator. The single control plane. Routes, tracks SLA, escalates, logs. |
| JERRY | Content Machine. Produces tweets, AI hacks, and the weekly learning loop. |
| ERIC | Founder Discovery engine. Scans X and Product Hunt exclusively. |
| FRANK | Finance Creator Scout. Scores creators using the 59/29/12 formula. |
| TANMAY | Viral Video Sourcing engine. Serves faceless channels across Finance, AI, Biohacking. |
| ARYA | PR and AEO Intelligence. Phase 2 — gated. |
| TARGET_DOMAIN | The routing label on every ARI envelope. Determines approver. |
| Hard Gate | A binary prerequisite filter in FRANK scoring. Fail = immediate exclusion. |
| EQS | Engagement Quality Score. TANMAY's gatekeeper metric. Prioritises resonance over reach. |
| 59/29/12 | FRANK's renormalised scoring formula: 59pts reach / 29pts engagement / 12pts recency. |
| STATE.json | An agent's live operational state. Machine-updated. Version-controlled. |
| STATE_CHANGELOG | Per-agent folder of pre-write STATE.json snapshots. Enables rollback. |
| ACTIONS.log | Per-agent append-only JSONL execution log. |
| Contract | A JSON Schema defining the required envelope and payload for an inter-agent message. |
| Correlation ID | A trace identifier linking related payloads across agents. |
| SLA | Service Level Agreement. Time window within which an approver must act. |
| SLA Breach | An approver exceeds their max SLA. Triggers ARI escalation to CEO. |
| Degraded Mode | An agent continues operating with reduced capability when a tool or dependency fails. |
| Playbook | A structured, step-by-step decision tree for a named workflow. |
| SOUL.md | The agent's identity, tone, decision style, and hard boundaries. |
| INTENT.md | The agent's mission and optimisation targets. Internal use — not an execution-time file. |
| KPIs.md | The agent's performance metrics and eval thresholds. Governs all execution conflicts. |
| GUARDRAILS.md | Absolute prohibitions and approval gates. Highest precedence at runtime. |
| HEARTBEAT.md | Scheduled health checks the agent runs against itself and dependencies. |
| Context Pack | A versioned JSON snapshot of domain-specific data loaded into an agent's context. |
| Phase 2 | The second build phase. Unlocked after 14 days of stable core system operation. |
| Faceless Channel | A social media channel with no on-screen presenter. Content-only format. |
| AEO | Answer Engine Optimisation. Ensuring content surfaces in AI-generated answers. |
