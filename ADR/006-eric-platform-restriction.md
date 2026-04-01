# ADR-006: ERIC Limited to X and Product Hunt

**Status:** Accepted
**Date:** 2026-03-22

## Context

ERIC discovers founders. The question: which platforms should it scan?

Options considered:
1. Broad coverage — X, Product Hunt, LinkedIn, Indie Hackers, GitHub, etc.
2. Medium coverage — X, Product Hunt, LinkedIn.
3. Narrow coverage — X and Product Hunt only.

## Decision

Option 3: X and Product Hunt only.

## Rationale

**Signal concentration.** Founders who are worth outreach tend to be active
on X (real-time discourse, launch announcements, traction signals) and Product Hunt
(structured launch data with upvote and maker profiles). These two platforms
provide concentrated, high-signal founder activity at the right stage.

**Scraping fragility.** LinkedIn scraping is technically fragile and legally ambiguous.
Adding it introduces platform risk (scraping bans, legal exposure) that the current
signal quality doesn't justify.

**Depth over breadth.** Two platforms done well — with consistent scanning,
good signal taxonomy, and clear strike priority criteria — produce better results
than six platforms done shallowly. BD Manager's time is the constraint.
Noise in the pipeline is a cost that falls on them.

## Trade-offs accepted

Some high-signal founders who are not active on X or Product Hunt will be missed.
We accept this. The platforms where signal concentrates are where ERIC scans.
If a founder's signal is primarily on LinkedIn or GitHub, that's a different discovery
problem that a different agent might own in the future.

## Consequences

- ERIC's TOOLS.md includes only X API (read) and Product Hunt API (read).
- ERIC's GUARDRAILS.md prohibits scraping LinkedIn or any non-approved platform.
- ERIC's SOUL.md frames the restriction as a deliberate design choice, not a limitation.
