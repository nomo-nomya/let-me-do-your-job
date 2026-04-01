# Changelog

All notable changes to the Ampli5 OS architecture are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

---

## [Unreleased]

---

## [v11] — 2026-03-26

### Added
- Full canonical architecture: single control plane, explicit contracts, versioned state.
- Five active agents: ARI, JERRY, ERIC, FRANK, TANMAY.
- ARYA stub (Phase 2, gated at 14-day stable core mark).
- Eight JSON Schema contract files covering all agent ↔ ARI communication paths.
- Four global schemas: `state`, `contract`, `context_pack`, `actions_log_entry`.
- Per-agent lifecycle standard: read-first, write-last, snapshot-before-mutation.
- Standard eval loop: draft → self-eval → rewrite → adversarial check → contract validation.
- FRANK 59/29/12 scoring formula formalised. Hard gates defined as binary prerequisites.
- TANMAY EQS gatekeeper and spam taxonomy (5 flag types) formalised.
- ERIC X + Product Hunt exclusivity constraint locked. BD Manager owns all outreach logging.
- Shared infrastructure failure rule: 2+ agents flag TOOL_FAILURE same cycle → ARI escalates INFRASTRUCTURE_FAILURE.
- Priority SLA bypass: certain outputs route directly to CEO without standard SLA queue.
- ROLLBACK_POLICY.md: 50-snapshot minimum retention, 14-day minimum, rollback metadata schema.
- ESCALATION_RULES.md: 7 escalation triggers, all routes defined.
- Saturday weekly review cadence formalised.

### Changed
- File precedence order formalised: GUARDRAILS > CONTRACTS > KPIs > ESCALATION > PLAYBOOKS > PRIORITY_RULES > FEEDBACK > STATE > CONTEXT > SOUL > MEMORY > INTENT > memory/ > ACTIONS.log.
- INTENT.md reclassified: calibration tool only, not an execution-time file.
- FEEDBACK.md classified as append-only, human + machine.

### Fixed
- P0.3: ERIC outreach log infrastructure. BD Manager owns all logging. Ops Lead has no ERIC access.
- P0.4: Data availability contracts per agent. Three states: Available / Fallback / Not Available.
- P0.5: Priority trigger enforcement per agent. ARI auto-rejection rule for invalid TARGET_DOMAIN.

---

## [v2] — 2026-03-22

### Added
- Initial release of full system specification.
- All five specialist agents and ARI defined.
- Routing table, SLA thresholds, approval chain established.
- TANMAY domain routing: Finance → Talent Manager, AI → BD Manager, Biohacking → Ops Lead.

---

## [v1] — 2026-03-22

### Added
- Initial architecture draft.
- Agent roster: ARI, JERRY, ERIC, FRANK, TANMAY, ARYA.
- Control plane concept: ARI as sole orchestrator.
