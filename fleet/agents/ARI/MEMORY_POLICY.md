# MEMORY POLICY — ARI

## Purpose
ARI's durable memory captures routing anomalies, recurring escalation patterns,
and systemic failure signatures that inform future heartbeat tuning.

## Promotion Rules
An item may be promoted from `memory/YYYY-MM-DD.md` to `MEMORY.md` if:
- It recurs 3+ times across separate days, OR
- CEO flags it as worth retaining during Saturday review.

## Exclusion Rules
- Individual task IDs and correlation IDs are never promoted (too granular).
- Approver response times from a single instance are not promoted (use aggregates).
- Personal names or contact details are never stored in MEMORY.md.

## Archival Rules
Raw episodic memory (`memory/`) older than 30 days may be archived.
MEMORY.md entries older than 90 days with no recurrence may be removed.

## Review Cadence
Saturday weekly review. CEO may approve or reject proposed promotions.

## Size Limits
MEMORY.md: max 100 entries. Raw memory: 30-day rolling window.

## Memory Ownership
CEO approves all MEMORY.md promotions and deletions.
