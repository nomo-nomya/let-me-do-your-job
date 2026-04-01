# ADR-004: INTENT.md Excluded From Runtime File Precedence

**Status:** Accepted
**Date:** 2026-03-26

## Context

INTENT.md describes each agent's mission and optimisation targets.
The question: should it be loaded at runtime, like SOUL.md and KPIs.md?

## Decision

No. INTENT.md is a calibration tool used quarterly to write better KPIs.
It is not loaded at runtime.

## Rationale

Missions are too abstract to govern execution decisions.
"Build a high-quality creator pipeline" does not tell an agent whether
a creator with 420k followers who posted 16 days ago passes the recency hard gate.
KPIs.md makes that call — with a specific threshold.

An agent that loads INTENT.md at runtime will eventually rationalise a bad output
by appealing to the mission: "this creator might not pass the hard gate,
but including them serves our mission of building a strong pipeline."
That's how guardrails get eroded.

Keeping INTENT.md out of runtime separates two distinct activities:
designing the system (INTENT.md → informs KPIs.md) and running the system (KPIs.md → governs execution).

## Trade-offs accepted

The mission is not available to the agent during execution. This means the agent
cannot use intent to resolve novel situations not covered by KPIs or playbooks.
We accept this trade-off because novel situations that KPIs and playbooks don't cover
should be escalated to a human, not resolved by appeal to an abstract mission.

## Consequences

- INTENT.md is excluded from the runtime file precedence order.
- INTENT.md is excluded from per-cycle context budget allocations.
- INTENT.md is reviewed quarterly (Saturday review) alongside KPIs.md.
