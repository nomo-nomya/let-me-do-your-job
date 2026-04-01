# Validation

How to validate every structured file in this system.
Run these checks before activating any agent.

---

## Prerequisites

```bash
npm install -g ajv-cli
# or
pip install jsonschema check-jsonschema --break-system-packages
```

---

## Validate STATE.json

Every agent's STATE.json must validate against `schemas/state.schema.json`.

```bash
# Single agent
ajv validate -s schemas/state.schema.json -d fleet/agents/FRANK/STATE.json

# All agents at once
for agent in ARI JERRY ERIC FRANK TANMAY ARYA; do
  echo -n "$agent: "
  ajv validate -s schemas/state.schema.json -d fleet/agents/$agent/STATE.json 2>&1
done
```

**Common failures:**
- `status` not one of the allowed enum values
- Missing required fields (`agent`, `version`, `last_updated`, etc.)
- `active_items` entries missing `task_id` or `stage`

---

## Validate contract schemas

Contract schemas themselves should be valid JSON Schema documents.

```bash
# Check that each contract schema is valid JSON
for f in fleet/shared/CONTRACTS/*.json; do
  python3 -c "import json; json.load(open('$f'))" && echo "$f: valid JSON" || echo "$f: INVALID"
done
```

**Validate a sample payload against a contract:**

```bash
ajv validate \
  -s fleet/shared/CONTRACTS/frank_to_ari.schema.json \
  -d examples/frank_creator_shortlist_payload.json

ajv validate \
  -s fleet/shared/CONTRACTS/jerry_to_ari.schema.json \
  -d examples/jerry_content_batch_payload.json
```

---

## Validate context packs

```bash
ajv validate \
  -s schemas/context_pack.schema.json \
  -d fleet/agents/FRANK/CONTEXT/creator_pipeline.json
```

---

## Validate ACTIONS.log entries

ACTIONS.log is JSONL — one JSON object per line. Validate line by line:

```bash
# Validate each line in FRANK's ACTIONS.log
while IFS= read -r line; do
  [ -z "$line" ] || [[ "$line" == \#* ]] && continue
  echo "$line" | python3 -c "
import sys, json, jsonschema
schema = json.load(open('schemas/actions_log_entry.schema.json'))
try:
    jsonschema.validate(json.loads(sys.stdin.read()), schema)
    print('valid')
except jsonschema.ValidationError as e:
    print(f'INVALID: {e.message}')
"
done < fleet/agents/FRANK/ACTIONS.log
```

---

## Validate rollback metadata

When a rollback occurs, the metadata must match this structure:

```bash
# Validate a rollback record (if you have one)
ajv validate -s schemas/rollback.schema.json -d STATE_CHANGELOG/rollback_record.json
```

---

## Full pre-activation checklist

Run this before activating any agent in production:

```bash
#!/bin/bash
# pre-activation-check.sh

AGENT=$1
if [ -z "$AGENT" ]; then echo "Usage: $0 AGENT_NAME"; exit 1; fi

echo "=== Pre-activation check: $AGENT ==="

# 1. STATE.json valid
echo -n "STATE.json: "
ajv validate -s schemas/state.schema.json -d fleet/agents/$AGENT/STATE.json 2>&1

# 2. All required files exist
REQUIRED="SOUL.md GUARDRAILS.md HEARTBEAT.md FAILURE_MODES.md MEMORY_POLICY.md MEMORY.md CONTEXT_BUDGET.md PRIORITY_RULES.md COST_CAPS.md STATE.json ACTIONS.log"
for f in $REQUIRED; do
  [ -f "fleet/agents/$AGENT/$f" ] && echo "$f: exists" || echo "$f: MISSING"
done

# 3. At least one playbook exists
PLAYBOOK_COUNT=$(find fleet/agents/$AGENT/PLAYBOOKS -name "*.md" | wc -l)
echo "Playbooks: $PLAYBOOK_COUNT found"

# 4. STATE_CHANGELOG directory exists
[ -d "fleet/agents/$AGENT/STATE_CHANGELOG" ] && echo "STATE_CHANGELOG/: exists" || echo "STATE_CHANGELOG/: MISSING"

# 5. Agent appears in TOPOLOGY.md
grep -q "$AGENT" fleet/shared/TOPOLOGY.md && echo "TOPOLOGY.md: agent present" || echo "TOPOLOGY.md: agent NOT FOUND"

echo "=== Done ==="
```

```bash
chmod +x pre-activation-check.sh
./pre-activation-check.sh FRANK
```

---

## Schema registry quick reference

| Schema | Path | Validates |
|--------|------|-----------|
| Agent state | `schemas/state.schema.json` | `fleet/agents/*/STATE.json` |
| Contract envelope | `schemas/contract.schema.json` | All inter-agent payloads |
| Context pack | `schemas/context_pack.schema.json` | `fleet/agents/*/CONTEXT/*.json` |
| Actions log entry | `schemas/actions_log_entry.schema.json` | Each line in `*/ACTIONS.log` |
| FRANK shortlist | `fleet/shared/CONTRACTS/frank_to_ari.schema.json` | FRANK payload |
| JERRY batch | `fleet/shared/CONTRACTS/jerry_to_ari.schema.json` | JERRY payload |
| ERIC shortlist | `fleet/shared/CONTRACTS/eric_to_ari.schema.json` | ERIC payload |
| TANMAY shortlist | `fleet/shared/CONTRACTS/tanmay_to_ari.schema.json` | TANMAY payload |
