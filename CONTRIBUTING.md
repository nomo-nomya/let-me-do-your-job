# Contributing

Thanks for looking at this. A few things to know before you open a PR.

---

## What kind of contributions are useful

**Improvements to governance files** — clearer guardrails language,
better-structured playbook decision trees, tighter KPI rubrics.
If you've run agents in production and have corrections, that's valuable.

**New agent specs** — if you're adapting this architecture for a different domain
and want to contribute your agent design, open an issue first and describe
what the agent does, what domain it operates in, and what the approval chain looks like.

**Schema improvements** — corrections to the JSON Schema files,
additional validation rules, better error messages for common malformed payloads.

**Documentation** — if you can explain a concept more clearly than the current version, open a PR. Clarity beats completeness.

---

## What we're not looking for

**Framework abstractions.** The point of this architecture is that it's auditable
without an SDK. We won't add abstraction layers that make it harder to read the system
by inspecting files.

**Autonomy expansions.** PRs that reduce human checkpoints or remove approval gates
will be rejected. The human-in-the-loop constraints are deliberate and non-negotiable.

**Agent-to-agent direct routing.** No agent should communicate with another agent
without going through ARI. This constraint is architectural, not stylistic.

---

## Process

1. **Open an issue first** for anything non-trivial.
   Describe the problem, your proposed solution, and the trade-offs.

2. **One concern per PR.** Don't bundle unrelated changes.

3. **Follow the file classification rules** in [`docs/architecture.md`](docs/architecture.md).
   Stable files change rarely. Dynamic files change often. Know which one you're editing.

4. **Don't commit runtime state.** `STATE.json`, `ACTIONS.log`, `CONTEXT/` files,
   and `memory/` are runtime artefacts. They should never appear in a PR.

5. **Update the CHANGELOG.** Add an entry under `[Unreleased]` describing what changed.

---

## Forking for your own system

If you're building your own agent OS on top of this architecture:

1. Fork the repo.
2. Write `INTENT.md` and `KPIs.md` for each agent you're activating
   (they're excluded from this repo — you need to author them for your context).
3. Update `CONTACTS.md` in each agent folder with your actual team.
4. Set operational thresholds in each agent's `CONTEXT/` pack
   (hard gate values, EQS floors, etc.).
5. Update `fleet/shared/SHARED_KNOWLEDGE/org_map.md` with your org structure.
6. Validate your `STATE.json` files against `schemas/state.schema.json`
   before going live.

The architecture is designed to be forked. The governance files are designed
to be authored, not copied. Copying another team's KPIs without thinking about
whether they measure the right things for your context is a good way to
optimise for the wrong outcomes.
