# Security

## What should never be committed

This is the most important section. Read it before forking.

**Never commit:**

| File / Folder | Why |
|--------------|-----|
| `STATE.json` | Contains live operational state. May include task details, queue contents, recent outputs. |
| `ACTIONS.log` | Append-only execution log. Contains task IDs, input summaries, decision rationale. |
| `STATE_CHANGELOG/` | Pre-write snapshots of STATE.json. Same sensitivity as STATE.json. |
| `memory/YYYY-MM-DD.md` | Raw episodic memory. May contain output summaries and operational context. |
| `MEMORY.md` | Distilled memory. Contains durable facts about your operations. |
| `CONTEXT/*.json` | Domain context packs. May contain pipeline data, thresholds, and operational parameters. |
| `INTENT.md` | Your operational priorities and optimisation targets. |
| `KPIs.md` | Your performance thresholds and operational standards. |
| `CONTACTS.md` | Real names, handles, and contact paths. |
| `artifacts/` | Generated outputs. May contain content, shortlists, or intelligence. |
| `.env` / `*.key` / `*.pem` | Credentials. Obviously. |

The `.gitignore` in this repo blocks all of these by default. Do not remove those entries.

---

## What is safe to commit

The files in this repo that are safe to commit publicly:

- **Governance templates** — `SOUL.md`, `GUARDRAILS.md`, `HEARTBEAT.md`, `FAILURE_MODES.md`, `MEMORY_POLICY.md`, `CONTEXT_BUDGET.md`, `PRIORITY_RULES.md`, `COST_CAPS.md`
- **Playbooks** — `PLAYBOOKS/*.md`
- **Shared rules** — `TOPOLOGY.md`, `ROUTING_RULES.md`, `ESCALATION_RULES.md`, `ROLLBACK_POLICY.md`
- **Contract schemas** — `CONTRACTS/*.schema.json`
- **Global schemas** — `schemas/*.json`
- **Documentation** — `README.md`, `PHILOSOPHY.md`, `docs/`
- **Examples** — `examples/` (these are synthetic — no real operational data)

---

## Credentials

Credentials are never stored in any file in this repo — not even as placeholders.
`TOOLS.md` references credentials by name only: "reference your environment secrets manager."

Use your platform's secrets management:
- Environment variables
- A secrets manager (AWS Secrets Manager, 1Password Secrets Automation, Doppler, etc.)
- Your orchestration platform's credential store (OpenClaw, etc.)

Never put API keys, tokens, cookies, or proxy credentials in any `.md` or `.json` file
in this repo, even behind a comment that says "replace this."

---

## Runtime data sensitivity

### Memory files

`MEMORY.md` and `memory/YYYY-MM-DD.md` accumulate operational context over time.
They may contain:
- Patterns in your BD pipeline
- Creator quality observations
- Founder signal summaries
- CEO feedback patterns

Treat them as internal operational documents. Do not commit them. Do not share them outside your team.

### ACTIONS.log

Every agent action is logged to `ACTIONS.log` in JSONL format.
Each entry includes input summaries, decisions, output summaries, and confidence scores.
This log may contain summarised content from external sources your agents scanned.

Keep it private. Rotate it periodically. Archive rather than delete if you need audit trails.

### STATE.json and STATE_CHANGELOG/

State files contain your queue, active tasks, and recent output summaries.
In a business context, this includes information about which founders you're targeting,
which creators you're evaluating, and what content you're producing.

All of this is internal. None of it should be public.

---

## Reporting a security issue

If you find a security issue in the architecture, schema design, or example files in this repo,
open a private issue or email the maintainers directly rather than filing a public bug report.

We don't have a bug bounty programme. We do take reports seriously.
