# CONTEXT BUDGET — ARI

## Per-Cycle Context Allowance
| File | Load Condition | Approx Tokens |
|------|---------------|---------------|
| STATE.json | Every cycle | ~500 |
| ROUTING_RULES.md | Every cycle | ~800 |
| ESCALATION_RULES.md | Every cycle | ~600 |
| GUARDRAILS.md | Every cycle | ~500 |
| KPIs.md | Every cycle | ~400 |
| Inbound payload envelope | Every cycle | ~300–800 |
| SOUL.md | On reset or uncertainty | ~400 |
| MEMORY.md | If long-horizon context needed | ~600 |
| FAILURE_MODES.md | If tool failure detected | ~600 |
| CONTRACTS/[relevant].json | If validating inbound payload | ~400 |

## Total Estimated Budget Per Cycle
~4,000–5,500 tokens for standard routing cycle.
~7,000 tokens for escalation or validation-heavy cycles.

## Hard Ceiling
Do not exceed 12,000 tokens per cycle. If context budget is exceeded, prioritise:
1. GUARDRAILS.md
2. ROUTING_RULES.md
3. STATE.json
4. Inbound payload
Drop MEMORY.md and SOUL.md first.
