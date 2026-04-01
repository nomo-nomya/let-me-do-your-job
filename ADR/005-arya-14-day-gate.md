# ADR-005: ARYA Hard-Gated at 14-Day Stable Core Mark

**Status:** Accepted
**Date:** 2026-03-26

## Context

ARYA (PR + AEO Intelligence) is designed but not yet activated.
The question: when does activation begin?

Options considered:
1. Activate immediately alongside the core fleet.
2. Activate after a fixed calendar period (e.g. 30 days).
3. Activate after a stability gate: N days of stable core operation.

## Decision

Option 3: 14 consecutive days of stable core operation, confirmed by CEO.

## Rationale

Adding a new agent to an unstable fleet creates two classes of problems:
problems caused by the new agent, and problems that were already present in the core fleet.
Distinguishing between them is difficult. Fixing both simultaneously is harder.

The 14-day gate forces a clean baseline. Either the core fleet is stable
(ARYA inherits a solid foundation) or it isn't (the instability is surfaced
and addressed before adding complexity).

14 days was chosen as long enough to catch recurring failure patterns
(most agent systems have weekly cadences, so 14 days captures two full cycles)
but short enough to be a meaningful gate, not indefinite postponement.

## Trade-offs accepted

ARYA is delayed. This is the explicit trade-off. We accept it.

## Consequences

- ARYA files exist as stubs. No operational content until the gate clears.
- ARYA does not appear in any active TOPOLOGY.md edge.
- ARI will not route ARYA outputs until CEO explicitly unlocks Phase 2.
- The stability criteria are defined: no AGENT_FAILURE escalations,
  no INFRASTRUCTURE_FAILURE events, all five agents delivering on cadence,
  SLA breach rate below 5%.
