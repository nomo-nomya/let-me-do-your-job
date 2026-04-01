# Roadmap

This is a living document. It reflects the current state of the system
and what's planned next — not a commitment to specific dates.

---

## Current state — v11 (March 2026)

### Active
- **ARI** — Master Orchestrator. Fully operational.
- **JERRY** — Content Machine. Weekly content batches active.
- **ERIC** — Founder Discovery. Daily scans active.
- **FRANK** — Finance Creator Scout. Weekly scans active.
- **TANMAY** — Viral Video Sourcing. Daily scans across 3 verticals active.

### Gated
- **ARYA** — PR + AEO Intelligence. Awaiting 14-day stable core confirmation.

### Known gaps
- HEARTBEAT.md defines what to monitor. The gap between "defined" and "automated alerts" is real and open.
- FEEDBACK.md entries are manually reviewed. Structured extraction from feedback to memory promotion is not yet automated.
- Contract `meta.schema_hash` field is defined but not yet enforced at runtime.

---

## Phase 2 — ARYA activation

**Gate condition:** 14 consecutive days of stable core system operation, confirmed by CEO.

**ARYA scope:**
- PR intelligence: surface coverage opportunities, monitor mentions, flag reputational signals
- AEO (Answer Engine Optimisation): ensure Ampli5 and Founders Fuel content surfaces in AI-generated answers across major answer engines

**What stable core means:**
- No unresolved AGENT_FAILURE escalations
- No INFRASTRUCTURE_FAILURE events
- All five active agents delivering on cadence
- SLA breach rate below 5%

---

## Next visible milestone — Contract validation in CI

The highest-value, lowest-effort improvement we haven't shipped yet:
a GitHub Action that validates all contract schemas on every PR.

When a breaking schema change is introduced without a major version bump,
the CI check catches it before it hits the running system.
This is the difference between "we have contracts" and "our contracts are enforced."

Expected effort: one afternoon. Expected value: catches the most common contract drift failure mode automatically.

**Status:** planned for next sprint.

---

## Phase 3 — Automation layer

Things that are currently manual that should be automated:

- **Heartbeat alerting.** HEARTBEAT.md defines the checks. Automating the alerts (Slack notifications on threshold breach) is the next step.
- **Memory promotion pipeline.** Currently: a human reviews episodic memory and decides what gets promoted to MEMORY.md. A lightweight agent or script could propose promotions based on recurrence detection, with human approval retained.
- **Contract validation in CI.** A GitHub Action that validates all contract schemas on every PR would catch schema regressions before they hit the running system.
- **KPI tracking dashboard.** ACTIONS.log contains enough data to compute KPI trends automatically. A weekly digest built from log data rather than manual review.

---

## Long-term — what we haven't decided yet

- **DRAPER** — A potential BD intelligence agent (brand deal pipeline, partnership tracking). Not designed. Not committed to.
- **Cross-agent memory.** Right now, each agent's memory is entirely private. There's a case for shared knowledge that multiple agents can read — e.g., a "known founder" list that both ERIC and FRANK reference. The architecture supports this (via SHARED_KNOWLEDGE/) but the semantics of cross-agent memory promotion need to be worked out.
- **Multi-org support.** The current architecture is single-org. If this becomes a reference implementation other teams use heavily, some structural changes would be needed to support multiple independent fleets.

---

## What we're not building

- A framework or SDK
- Fully autonomous agents (human approval gates are permanent, not temporary)
- A managed service
