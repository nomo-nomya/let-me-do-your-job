<div align="center">

# Let Me Do Your Job

**A production agent operating system.**\
Single control plane. Explicit contracts. File-based state. Rollback and escalation by design.

[![License: MIT](https://img.shields.io/badge/License-MIT-000000.svg?style=flat-square)](LICENSE)
[![Agents](https://img.shields.io/badge/5_active_agents-brightgreen?style=flat-square)]()
[![Architecture](https://img.shields.io/badge/single_control_plane-purple?style=flat-square)](fleet/shared/TOPOLOGY.md)
[![Phase 2](https://img.shields.io/badge/ARYA-gated_%E2%80%94_14_day_lock-gray?style=flat-square)](fleet/agents/ARYA)

</div>

---

Most agent setups fail in four places: routing without ownership, contracts that drift, state that vanishes on restart, and no escalation path when something breaks.

This repo is the operating system built to solve those four problems — running in production across two products, open-sourced as a complete reference.

**What you get:**
- A single control plane (ARI) that owns all routing, SLA tracking, and escalation
- Explicit JSON Schema contracts between every agent pair, validated before routing
- File-based state (`STATE.json`) — versioned, snapshotted before every write, schema-validated
- Human approval gates built into the architecture, not bolted on after
- Complete governance files, playbooks, failure modes, and rollback policy for every agent

Not a framework. Not a demo. A running system.

Let Me Do Your Job runs two products:

- **Ampli5** — influencer distribution. Creator supply pipeline, brand deal BD, campaign execution.
- **Founders Fuel** — founder community and media brand. Content engine, faceless channels, macro intelligence.

Five agents are active. One is gated. ARI orchestrates all of them. No agent talks to a human directly. No human talks to an agent directly. Everything flows through the control plane.

---

## Why it's built this way

The standard approach to multi-agent systems fails in three places:

**1. Agents that route themselves.** When agents decide who to notify, you get inconsistent approval paths, skipped reviews, and no audit trail. We solved this with a single orchestrator — ARI — that owns every routing decision. Agents produce outputs. ARI delivers them.

**2. Schemas that live in code.** When contracts between agents are implicit (matching function signatures, shared class definitions), they break silently and are impossible to audit. We solved this with explicit JSON Schema files for every inter-agent communication, versioned and validated before any payload is routed.

**3. State that lives in memory.** When an agent's current state is only known to the running process, a restart means starting over. We solved this with `STATE.json` — a versioned, snapshotted, schema-validated file that every agent reads first and writes last. Every write is preceded by a changelog snapshot. Rollback is always possible.

These aren't theoretical preferences. They're lessons from running agents in production and watching the failure modes.

---

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                         ARI                             │
│                  Master Orchestrator                    │
│                                                         │
│  routes · tracks SLA · escalates · logs · briefs        │
│  never interprets payload · never does specialist work  │
└────────────────────────┬────────────────────────────────┘
                         │  every output flows through here
        ┌────────────────┼────────────────┐
        │                │                │
   ┌────▼────┐     ┌─────▼─────┐   ┌─────▼─────┐
   │  JERRY  │     │   ERIC    │   │   FRANK   │
   │ Content │     │  Founder  │   │  Creator  │
   │ Machine │     │ Discovery │   │   Scout   │
   └────┬────┘     └─────┬─────┘   └─────┬─────┘
        │                │               │
        │         ┌──────▼──────┐        │
        │         │   TANMAY    │        │
        │         │    Video    │        │
        │         │  Sourcing   │        │
        │         └──────┬──────┘        │
        │                │               │
        └────────────────▼───────────────┘
                         │
         ┌───────────────┼───────────────┐
         ▼               ▼               ▼
        CEO        Talent Manager    BD Mgr / Ops
   (Content +      (Creator +       (Founders +
    Strategy)     Finance video)   AI/Bio video)

  ┌ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┐
        ARYA  ·  Phase 2
   │   PR + AEO Intelligence      │
    ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─
        locked until 14-day
        stable core confirmed
```

---

## The fleet

### ARI — Master Orchestrator

ARI is the control plane. It owns routing, SLA enforcement, escalation, state management, daily briefing, and weekly fleet health reporting. It does none of the specialist work. It reads envelopes — the metadata wrapper around every agent output. The payload inside is for humans.

If ARI is degraded, the fleet is degraded. It's designed to never be the bottleneck — its job is mechanical, not creative.

### JERRY — Content Machine

JERRY produces weekly content batches for Founders Fuel: topical tweets, AI productivity hacks, and a weekly learning loop (concept → stakes → one action). Every piece is source-attributed. Every batch is self-evaluated against a quality rubric before it ships. JERRY doesn't publish — it packages.

The bar for a passing batch is a self-eval score ≥ 0.85. Below that after two rewrites, it escalates rather than ships substandard work.

### ERIC — Founder Discovery

ERIC scans X and Product Hunt — exclusively — for high-signal founders worth outreach. The constraint is intentional: depth over breadth. Two platforms, done well, beat ten platforms done poorly.

Every shortlist entry requires a specific, traceable signal. Inference doesn't count. "Seems active" doesn't count. ERIC never contacts anyone — that's BD Manager's job after CEO approval.

### FRANK — Finance Creator Scout

FRANK scores finance creators on YouTube and Instagram using a fixed formula: **59 points for reach, 29 for engagement, 12 for recency**. Hard gates (follower ceilings, reel view floors, content recency) are binary prerequisites — not scoring components. A creator who fails a gate is out regardless of their composite score.

The formula doesn't bend. That's the point.

### TANMAY — Viral Video Sourcing

TANMAY sources content for Ampli5's faceless distribution channels across Finance, AI, and Biohacking. The Engagement Quality Score (EQS) is the gatekeeper — it weights engagement quality (not volume) against a spam taxonomy that flags bot activity, comment pods, and follow-gating.

Three domain streams, three separate approvers. No cross-domain routing. Each vertical has its own quality bar.

### ARYA — PR + AEO Intelligence *(Phase 2)*

All files exist. None are populated. ARYA builds after 14 consecutive days of stable core system operation, confirmed by CEO. The gate is hard because bolting on a new agent before the core is stable is how you get a fleet that's unstable everywhere.

---

## How an agent works

Every agent follows the same lifecycle on every run:

**Read first (in this order):**
```
STATE.json → FEEDBACK.md → SOUL.md → KPIs.md → GUARDRAILS.md
→ PRIORITY_RULES.md → relevant PLAYBOOK → relevant CONTEXT/ pack
→ relevant CONTRACTS/*.json (if sending or receiving inter-agent payloads)
```

**Produce output:**
```
draft → self-eval against KPIs → rewrite if below threshold
→ adversarial self-check → contract validation → decide:
  handle autonomously / delegate / escalate / deliver
```

**Write last (in this order):**
```
STATE_CHANGELOG/[timestamp].json first (snapshot before mutation)
→ STATE.json → ACTIONS.log → memory/[date].md
```

State is always read first. Always written last. Always snapshotted before mutation. This is not optional.

---

## File precedence at runtime

When files conflict, this order wins. No exceptions.

```
1.  GUARDRAILS.md           absolute prohibitions
2.  CONTRACTS/*.json        schema validation
3.  KPIs.md                 governs all execution conflicts
4.  ESCALATION_RULES.md
5.  PLAYBOOKS/
6.  PRIORITY_RULES.md
7.  FEEDBACK.md
8.  STATE.json
9.  CONTEXT/
10. SOUL.md
11. MEMORY.md
12. INTENT.md               calibration tool, not runtime logic
13. memory/                 raw episodic record
14. ACTIONS.log             diagnostic only
```

`INTENT.md` is worth calling out specifically: it's a quarterly tool for writing better KPIs. It is not loaded at runtime. Agents that treat INTENT.md as a runtime decision guide are misusing it.

---

## Contracts

Every inter-agent payload is validated against a JSON Schema before ARI routes it. Malformed payloads are rejected, logged, and escalated — never silently dropped.

Required envelope fields on every payload:

```json
{
  "contract_version": "1.0.0",
  "source_agent": "FRANK",
  "target_agent": "ARI",
  "payload_type": "creator_shortlist",
  "timestamp": "2026-03-31T09:00:00Z",
  "task_id": "FRANK_TASK_20260331_001",
  "correlation_id": "CORR_20260331_a1b2c3d4",
  "priority": "normal",
  "requires_ack": true,
  "payload": { ... },
  "meta": {
    "confidence": 0.91,
    "staleness_seconds": 0,
    "schema_hash": "sha256:..."
  }
}
```

Eight contract schemas cover every agent-to-ARI and ARI-to-agent communication path. See [`fleet/shared/CONTRACTS/`](fleet/shared/CONTRACTS).

---

## Repo structure

```
let-me-do-your-job/
├── README.md
├── PHILOSOPHY.md             why the system is designed this way
├── CONTRIBUTING.md           how to fork, extend, and adapt
├── CHANGELOG.md              version history
├── Let_Me_Do_Your_Job_Fleet.pdf  one-page visual fleet reference
│
├── schemas/                  global JSON schemas
│   ├── state.schema.json
│   ├── contract.schema.json
│   ├── context_pack.schema.json
│   └── actions_log_entry.schema.json
│
├── docs/
│   ├── architecture.md       deep-dive on design decisions
│   ├── contracts.md          how inter-agent contracts work
│   ├── state-model.md        STATE.json lifecycle and rollback
│   └── agent-design-guide.md how to design a new agent
│
└── fleet/
    ├── shared/
    │   ├── TOPOLOGY.md
    │   ├── ROUTING_RULES.md
    │   ├── ESCALATION_RULES.md
    │   ├── ROLLBACK_POLICY.md
    │   ├── CONTRACTS.md
    │   ├── CONTRACTS/          8 JSON Schema contract files
    │   └── SHARED_KNOWLEDGE/   glossary, org map, conventions
    │
    └── agents/
        └── [AGENT]/            ARI · JERRY · ERIC · FRANK · TANMAY · ARYA
            ├── SOUL.md         identity and hard limits
            ├── INTENT.md       mission (calibration, not runtime)
            ├── KPIs.md         metrics and eval thresholds
            ├── GUARDRAILS.md   absolute prohibitions
            ├── CONTACTS.md     human + agent contact map
            ├── TOOLS.md        allowed tools and fallbacks
            ├── HEARTBEAT.md    scheduled health checks
            ├── FAILURE_MODES.md degradation taxonomy
            ├── MEMORY_POLICY.md what gets remembered and why
            ├── MEMORY.md       durable distilled memory
            ├── CONTEXT_BUDGET.md token limits per cycle
            ├── PRIORITY_RULES.md priority levels and conflicts
            ├── COST_CAPS.md    daily and per-run token budgets
            ├── STATE.json      live operational state
            ├── ACTIONS.log     append-only JSONL execution log
            ├── STATE_CHANGELOG/ pre-write snapshots
            ├── memory/         episodic memory (date-indexed)
            ├── CONTEXT/        domain-specific context packs
            ├── PLAYBOOKS/      step-by-step decision trees
            └── artifacts/      optional generated outputs
```

---

## What this is not

**It's not a framework.** There's no SDK, no pip install, no abstraction layer. It's a set of files with a defined structure and a set of rules about how agents should read and write them. You bring your own runtime.

**It's not autonomous.** Every agent output requires human approval before it's acted on. The agents reduce the cost of good decisions — they don't replace the decisions.

**It's not finished.** ARYA is gated. Several playbooks are stubs. `INTENT.md` and `KPIs.md` are excluded from the public repo and need to be authored for your context. This is a working reference, not a turnkey product.

---

## Getting started

**1. Understand the architecture first.** Read [`docs/architecture.md`](docs/architecture.md) and [`fleet/shared/TOPOLOGY.md`](fleet/shared/TOPOLOGY.md) before touching any agent files.

**2. Fork and configure.** Update [`fleet/shared/SHARED_KNOWLEDGE/org_map.md`](fleet/shared/SHARED_KNOWLEDGE/org_map.md) with your team structure. Write `CONTACTS.md` for each agent with real role holders.

**3. Author the private files.** `INTENT.md` and `KPIs.md` are intentionally excluded from this repo (they contain your operational thresholds and priorities). Write them from the templates in [`docs/agent-design-guide.md`](docs/agent-design-guide.md).

**4. Set hard gate thresholds.** For FRANK: populate `CONTEXT/creator_pipeline.json` with follower ceilings and reel view floors. For TANMAY: populate `CONTEXT/video_pipeline.json` with EQS floors per vertical.

**5. Validate schemas.** Before going live, validate your `STATE.json` files against `schemas/state.schema.json`. Validate a sample contract payload against the relevant contract schema.

**6. Never commit runtime state.** The `.gitignore` blocks `STATE.json`, `ACTIONS.log`, `STATE_CHANGELOG/`, `memory/`, and `CONTEXT/`. Keep it that way.

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

The short version: open an issue before opening a PR, follow the file classification rules in the architecture, and don't add abstractions that make the system harder to audit.

---

## License

MIT. See [LICENSE](LICENSE).

---

<div align="center">
<sub>Built for Ampli5 and Founders Fuel · Open-sourced as a reference architecture</sub>
</div>
