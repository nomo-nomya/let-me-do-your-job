# Examples

Synthetic example payloads for every major contract type and state transition.
These use realistic structure and plausible data — they are not real operational outputs.

Use them to:
- Understand the expected shape of each payload
- Test contract schema validation (`ajv validate -s ... -d ...`)
- See what state looks like before and after a typical agent run
- Understand what an escalation alert looks like

## Files

| File | What it shows |
|------|--------------|
| `frank_creator_shortlist_payload.json` | FRANK delivering a scored creator shortlist to ARI |
| `jerry_content_batch_payload.json` | JERRY delivering a weekly content batch to ARI |
| `ari_task_assignment.json` | ARI assigning a weekly scan task to FRANK |
| `state_before.json` | FRANK's STATE.json before a scan run (task queued) |
| `state_after.json` | FRANK's STATE.json after delivery (awaiting approval) |
| `escalation_example.json` | ARI escalating a confirmed SLA breach (9.5h elapsed / 8h max) to CEO |

| `ari_actions_log.sample.jsonl` | Full ARI log cycle: brief → route → SLA breach → contract violation → evening brief |

## Validate against schemas

```bash
# Validate FRANK payload
ajv validate -s fleet/shared/CONTRACTS/frank_to_ari.schema.json -d examples/frank_creator_shortlist_payload.json

# Validate JERRY payload
ajv validate -s fleet/shared/CONTRACTS/jerry_to_ari.schema.json -d examples/jerry_content_batch_payload.json

# Validate state files
ajv validate -s schemas/state.schema.json -d examples/state_before.json
ajv validate -s schemas/state.schema.json -d examples/state_after.json
```
