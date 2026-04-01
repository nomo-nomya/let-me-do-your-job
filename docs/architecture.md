# Architecture Deep Dive

## The three layers

Ampli5 OS has three distinct layers. Understanding which layer you're in
determines which files matter and which rules apply.

### Layer 1 — Command (ARI)

ARI is the only entity in this layer. It routes, tracks, escalates, logs,
and briefs. It has no domain knowledge. It cannot approve or reject content.
It cannot evaluate a creator shortlist or score a founder. It reads envelopes.

The command layer exists to ensure every output reaches the right human
via the right path with the right SLA enforcement. Nothing more.

**Key files:** `TOPOLOGY.md`, `ROUTING_RULES.md`, `ESCALATION_RULES.md`

### Layer 2 — Specialist Intelligence (JERRY, ERIC, FRANK, TANMAY, ARYA)

Each specialist agent owns one domain completely. It sources, evaluates,
scores, and packages its domain output. It does not route, approve, or
interpret outputs from other agents.

The separation is strict: FRANK does not know what JERRY produces.
ERIC does not know what TANMAY produces. Cross-agent pollution
(one agent's logic bleeding into another's) is treated as a bug.

**Key files:** `SOUL.md`, `KPIs.md`, `GUARDRAILS.md`, `PLAYBOOKS/`

### Layer 3 — Human Execution (CEO, Talent Manager, BD Manager, Ops Lead)

Humans approve, reject, and act. They do not route (ARI does that).
They do not instruct agents directly (ARI does that). They receive
structured outputs via Slack, review them, and signal their decision.

The system is designed to protect human attention — each person only sees
outputs in their domain, with the context needed to make a decision.

---

## File classification

Every file in the system is classified along four axes:

| Axis | Values |
|------|--------|
| Stability | Stable (changes rarely) / Dynamic (changes often) |
| Author | Human-authored / Machine-updated / Both |
| Scope | Private (per-agent) / Shared (fleet-wide) |
| Truth type | Source of truth / Derived (audit trail or operational snapshot) |

### Stable, human-authored, source of truth
`SOUL.md` · `INTENT.md` · `GUARDRAILS.md` · `HEARTBEAT.md` · `MEMORY_POLICY.md`
`CONTEXT_BUDGET.md` · `PRIORITY_RULES.md` · `PLAYBOOKS/` · `TOPOLOGY.md`
`ROUTING_RULES.md` · `ESCALATION_RULES.md` · `ROLLBACK_POLICY.md`

These change infrequently and deliberately. Changes here affect how the agent
behaves at a fundamental level. They should be reviewed in Saturday sessions,
not edited in response to a single run's output.

### Dynamic, machine-updated, source of truth
`STATE.json` · `CONTEXT/` · `FEEDBACK.md` (partially)

These change every cycle. `STATE.json` is the most important — it's the live
operational state of the agent. It's versioned, snapshotted, and schema-validated.

### Dynamic, machine-updated, derived
`STATE_CHANGELOG/` · `ACTIONS.log` · `memory/`

These are audit trails and episodic records. They're never the primary source
of truth — they're diagnostic and archival. Don't make decisions based on
these files; make decisions based on the source-of-truth files and use these
for post-hoc analysis.

---

## The contract envelope

Every inter-agent communication uses the same envelope structure:

```
contract_version    which schema version this payload conforms to
source_agent        who sent it
target_agent        who it's addressed to (always ARI for specialist outputs)
payload_type        what kind of content is inside
timestamp           when it was created
task_id             [AGENT]_TASK_[YYYYMMDD]_[NNN]
correlation_id      CORR_[YYYYMMDD]_[UUID4_SHORT] — traces a chain of related payloads
priority            low / normal / high / critical
requires_ack        whether ARI must confirm receipt before proceeding
payload             the actual domain content
meta                confidence, staleness, schema_hash (all optional)
```

The envelope is validated by ARI before routing. A payload that fails
schema validation is rejected with `FLAG: CONTRACT_VIOLATION`, logged,
and escalated. It is never silently dropped and never silently routed.

---

## State machine

Every agent's `STATE.json` tracks tasks through a defined lifecycle:

```
queued → triaged → in_progress → awaiting_input
                              → awaiting_approval
                              → blocked
                              → completed
                              → failed

failed → triaged  (retry path)
completed → archived
cancelled → archived
```

Hard rule: no direct transition from `queued` to `completed`.
Hard rule: `blocked` items must have a `blocker` field populated.
Hard rule: every `STATE.json` write is preceded by a snapshot to
`STATE_CHANGELOG/[ISO_timestamp]_v[N].json`.

If the snapshot write fails, the `STATE.json` write is aborted.
Integrity of the snapshot trail takes precedence over state freshness.

---

## Escalation hierarchy

Escalations flow upward through one path: ARI → CEO.
There is no horizontal escalation (agent-to-agent).
There is no secondary escalation path.

Seven trigger types:

| Trigger | Flag | Escalation to |
|---------|------|---------------|
| Approver exceeds max SLA | SLA_BREACH | CEO |
| Output rejected twice | SECOND_REJECTION | CEO |
| 2 consecutive agent failures | AGENT_FAILURE | CEO |
| 2+ agents TOOL_FAILURE same window | INFRASTRUCTURE_FAILURE | CEO |
| Malformed payload | CONTRACT_VIOLATION | CEO |
| STATE.json inconsistency | STATE_CONFLICT | CEO |
| Agent marks priority: critical | PRIORITY_OVERRIDE | CEO |

All escalation triggers route to CEO. No exceptions.
CEO is the only entity who can close an escalation.

---

## Memory architecture

Two-tier memory per agent:

**Tier 1 — Episodic:** `memory/YYYY-MM-DD.md`
Append-only daily logs. Raw record of what happened.
Retained for 30–60 days depending on agent.
Never edited, never curated, just appended.

**Tier 2 — Durable:** `MEMORY.md`
Distilled patterns, preferences, and constraints.
Promoted from episodic memory via `MEMORY_POLICY.md` rules.
CEO approves promotions for all agents.
Max 60–100 entries depending on agent.

The promotion process is deliberate: not every run produces a memory worth keeping.
The signal-to-noise ratio in `MEMORY.md` is what makes it useful.
An agent that promotes everything from episodic to durable ends up
with a MEMORY.md that's no better than the raw logs.
