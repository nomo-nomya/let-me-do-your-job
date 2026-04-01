# Philosophy

This document explains why Ampli5 OS is designed the way it is.
Architecture decisions have trade-offs. These are ours, made deliberately.

---

## The problem with most agent systems

**Agents that have too much autonomy fail loudly and expensively.**
An agent that can decide what to do, who to tell, and how to proceed without human checkpoints
is an agent that will eventually do something confidently wrong and hard to trace.

**Agents that have too little autonomy are just expensive automation.**
If every agent action requires a human to kick it off and sign off on every step,
you haven't built intelligence — you've built a slow, expensive, over-complicated script.

The right answer is somewhere specific: agents that operate autonomously within a bounded
domain, produce structured outputs that humans can review efficiently, and escalate
when they hit the edge of their authority. Not vague autonomy. Not false autonomy.
Defined autonomy.

---

## Why a single control plane

Every multi-agent system eventually develops routing logic. The question is whether
that logic lives in each agent (implicit, distributed, hard to audit) or in one place
(explicit, centralised, auditable).

We chose centralised. ARI exists because:

1. **Auditability.** When something goes wrong, you need to know what was routed to whom,
   when, and in what state. A distributed routing model makes this reconstruction impossible.
   A single control plane makes it trivial — every output passes through one log.

2. **SLA enforcement.** No individual specialist agent knows whether the Talent Manager
   has been waiting three hours for a response. ARI does. SLA tracking only works when
   one entity is responsible for it.

3. **Escalation consistency.** If every agent decides when and how to escalate,
   you get escalation noise (agents over-escalating because they're uncertain)
   or escalation silence (agents under-escalating because they don't want to bother anyone).
   Centralised escalation rules produce consistent, predictable behaviour.

The cost: ARI is a single point of failure. We accept this trade-off because the failure mode
(ARI is down, nothing routes) is obvious and recoverable. The failure mode of distributed
routing (outputs routed incorrectly, silently, to the wrong people) is neither.

---

## Why explicit contracts between agents

When agent-to-agent communication is implicit — shared data structures, function signatures,
informal conventions — contracts drift. Agent A starts returning a new field. Agent B
doesn't know. Something breaks silently three weeks later.

JSON Schema contracts solve this. Every inter-agent payload is validated before routing.
A malformed payload is rejected, logged, and escalated — never silently dropped.
The schema file is the contract. The contract is versioned. Breaking changes require a major version bump.

This feels like overhead. It is overhead. The alternative is debugging mysterious
inter-agent failures in production with no paper trail.

---

## Why STATE.json is a file, not a database

Early versions of this architecture used in-memory state. This meant:
- Restart = state loss
- No rollback
- No auditability of state transitions
- Cross-agent state comparison was impossible

`STATE.json` is a file because files are:
- Human-readable (you can inspect state without a query language)
- Version-controllable in principle (though runtime state isn't committed)
- Snapshottable (pre-write snapshot before every mutation)
- Portable (any runtime that can read a file can use it)

The schema validation and changelog pattern means state is both auditable and recoverable.
Rollback to any of the last 50 snapshots is a file copy operation.

---

## Why GUARDRAILS.md wins at runtime

The most important property of a guardrail is that it doesn't negotiate.
An agent that weighs its guardrails against its KPIs and decides the KPI is more important
is an agent without guardrails.

`GUARDRAILS.md` is the highest-precedence file at runtime.
`KPIs.md` governs all execution *within* the space the guardrails define.
These are not in tension — they operate at different layers.

---

## Why INTENT.md is not a runtime file

INTENT.md describes the mission. It's used quarterly, when revising KPIs.md,
to check that the metrics are actually measuring the right things.

It's not loaded at runtime because missions are too abstract to govern execution.
"Build a creator pipeline" is not useful when an agent needs to decide whether
a creator with 420k followers who posted three weeks ago passes a hard gate.
`KPIs.md` makes that call. `INTENT.md` helped design the KPI.

Conflating the two produces agents that rationalise bad outputs by appealing to intent.
Keeping them separate keeps execution clean.

---

## Why we gate ARYA

It would take about four hours to write ARYA's spec and activate it.

We're not doing that because deploying a new agent into an unstable fleet is
how you get cascading failures with two different sources — and no clean way
to tell which agent caused what. The 14-day gate forces a baseline.

If the core fleet isn't running cleanly after 14 days, that's signal worth knowing
before adding complexity. If it is, ARYA inherits a stable foundation.

---

## What we'd do differently

**Contracts should have been versioned from day one.** We retrofitted versioning
onto existing contracts. That always introduces inconsistency.

**FEEDBACK.md should be structured from the first entry.** The free-text notes
that accumulate in early FEEDBACK.md files are hard to parse programmatically later.
The template is right. The discipline to use it consistently from day one is the hard part.

**HEARTBEAT.md should drive alerting, not just logging.** The current spec defines
what to check and what to do. The gap between "defined" and "automated" is real.

These are the current technical debts, documented honestly.
