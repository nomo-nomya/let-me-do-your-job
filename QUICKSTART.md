# Quickstart

Get from zero to a working agent in about 15 minutes.
This guide uses FRANK as the example agent throughout.

---

## Step 1 — Fork and clone

```bash
git clone https://github.com/YOUR_ORG/ampli5-os
cd ampli5-os
```

---

## Step 2 — Fill in CONTACTS.md

Open `fleet/agents/FRANK/CONTACTS.md`. Replace the role placeholders
with your actual team structure.

```markdown
## Humans

| Role             | Channel      | Relationship                                        |
|------------------|--------------|-----------------------------------------------------|
| Talent Manager   | @yourname    | Approves creator shortlists                         |
| CEO              | @ceoname     | Escalation target for quality failures              |
```

Do the same for whichever agents you're activating.

---

## Step 3 — Write INTENT.md

`INTENT.md` is excluded from this repo — you need to author it for your context.
Use this template:

```markdown
# INTENT — FRANK

## Mission
[Why does this agent exist in one sentence?]

## Primary Optimization Target
[What one outcome is it built to maximise?]

## Secondary Optimization Targets
- [What else should it improve without hurting the primary target?]

## Ignore List
- [What must it not waste time on?]

## Strategic Non-Goals
[What adjacent things does someone else own?]

## KPI Design Notes
[How should this intent shape future KPI revisions?]
```

---

## Step 4 — Write KPIs.md

`KPIs.md` is also excluded — it contains your operational thresholds.
Start from the template in [`docs/agent-design-guide.md`](docs/agent-design-guide.md).

The minimum viable KPIs.md for FRANK:

```markdown
# KPIs — FRANK

## Core Metrics

| KPI | Definition | Target | Minimum | Weight |
|-----|-----------|--------|---------|--------|
| Approval Rate | % of shortlisted creators approved by Talent Manager | ≥70% | ≥55% | 40% |
| Hard Gate Compliance | % of delivered creators who passed all hard gates | 100% | 100% | 40% |
| Delivery Rate | % of scans delivered on schedule | 100% | 95% | 20% |

## Failure Thresholds
- Hard gate compliance below 100% → critical failure. Do not deliver.
- Approval rate below 55% for 2 scans → recalibrate filters.

## Self-Eval Method
Verify every hard gate before scoring. Score against 59/29/12 formula.
Batch passes if all gates passed and composite scores are complete.
```

---

## Step 5 — Set hard gate thresholds

Open `fleet/agents/FRANK/CONTEXT/creator_pipeline.json`.
Fill in your actual thresholds:

```json
{
  "data": {
    "hard_gate_thresholds": {
      "youtube_follower_ceiling": 500000,
      "instagram_follower_ceiling": 300000,
      "instagram_reel_view_floor": 15000,
      "recency_days": 14
    }
  }
}
```

For TANMAY, fill `CONTEXT/video_pipeline.json` with EQS floors per vertical.

---

## Step 6 — Validate STATE.json

Every agent ships with an initialised `STATE.json`. Validate it:

```bash
# Install a JSON Schema validator
npm install -g ajv-cli

# Validate FRANK's state
ajv validate -s schemas/state.schema.json -d fleet/agents/FRANK/STATE.json
```

Expected output: `fleet/agents/FRANK/STATE.json valid`

---

## Step 7 — Send a sample payload

Use an example from the `examples/` folder to simulate an agent delivering output to ARI.

```bash
# Validate a FRANK creator shortlist payload against its contract schema
ajv validate \
  -s fleet/shared/CONTRACTS/frank_to_ari.schema.json \
  -d examples/frank_creator_shortlist_payload.json
```

If this passes, your contract layer is working.
If this fails, the error message will tell you exactly which field is wrong.

---

## Step 8 — Inspect an escalation path

Open `fleet/shared/ESCALATION_RULES.md` and trace one scenario:

> FRANK delivers a creator shortlist. Talent Manager doesn't respond for 9 hours.
> ARI detects the SLA breach at hour 4. What happens?

1. ARI heartbeat runs every 15 min.
2. At hour 4: SLA at max threshold → ARI triggers `SLA_BREACH`.
3. ARI constructs escalation payload (see `examples/escalation_example.json`).
4. ARI delivers escalation to CEO via `#agent-ari`.
5. ARI logs the escalation to its `ACTIONS.log`.
6. Escalation stays open until CEO acts.

Trace more scenarios in [`fleet/shared/ESCALATION_RULES.md`](fleet/shared/ESCALATION_RULES.md).

---

## What to ignore for now

- `fleet/agents/ARYA/` — Phase 2, gated. Nothing to configure yet.
- `STATE_CHANGELOG/`, `memory/`, `ACTIONS.log` — these populate at runtime. Don't pre-fill them.
- `INTENT.md` and `KPIs.md` on agents you're not activating yet.

---

## Next steps

- Read [`docs/architecture.md`](docs/architecture.md) for the full three-layer model.
- Read [`PHILOSOPHY.md`](PHILOSOPHY.md) for why the system is designed this way.
- Read [`docs/agent-design-guide.md`](docs/agent-design-guide.md) before adding a new agent.
- See [`VALIDATION.md`](VALIDATION.md) for the complete validation reference.
