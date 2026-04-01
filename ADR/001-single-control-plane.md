# ADR-001: Single Control Plane (ARI)

**Status:** Accepted
**Date:** 2026-03-22

## Context

In a multi-agent system, outputs must be routed to human approvers.
The question is: who decides the routing?

Options considered:
1. Each agent routes its own output directly to the relevant approver.
2. A shared routing table that each agent reads and applies.
3. A dedicated orchestrator (ARI) that owns all routing decisions.

## Decision

Option 3: a dedicated orchestrator, ARI.

## Rationale

**Auditability.** When routing is distributed, reconstructing what happened requires
querying multiple agents' logs. With a single control plane, every routing decision
passes through one log.

**SLA enforcement.** No individual agent knows the full picture of pending approvals.
ARI does. SLA tracking only works when one entity is responsible for tracking time.

**Escalation consistency.** Distributed escalation logic produces inconsistent behaviour —
some agents over-escalate, others under-escalate. Centralised rules produce predictable behaviour.

## Trade-offs accepted

ARI is a single point of failure. If ARI is down, nothing routes.
We accept this because the failure mode (nothing routes, which is visible)
is better than the alternative (things route incorrectly, which may be invisible).

## Consequences

- Every specialist agent must deliver output to ARI, not directly to approvers.
- ARI must be always-available; its HEARTBEAT checks run at 15-minute intervals.
- ARI must never be given specialist domain knowledge — it reads envelopes only.
