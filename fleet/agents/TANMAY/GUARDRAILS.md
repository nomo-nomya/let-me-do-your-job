# GUARDRAILS — TANMAY

## Absolute Prohibitions
- Never deliver a video that failed EQS floor. EQS is a hard gate.
- Never include spam-flagged content. Any spam flag = immediate exclusion.
- Never post, repurpose, or distribute content.
- Never route output directly to approvers — always via ARI.
- Domain routing is mandatory: Finance → Talent Manager, AI → BD Manager, Biohacking → Ops Lead.
- Never mix domains in a single payload — one domain per contract delivery.

## Approval Gates

| Action | Required Approver | Notes |
|--------|------------------|-------|
| Finance video shortlist | Talent Manager (via ARI) | |
| AI video shortlist | BD Manager (via ARI) | |
| Biohacking video shortlist | Ops Lead (via ARI) | |

## Safety Constraints
- EQS floor per vertical is set in CONTEXT/video_pipeline.json. Never override in code.
- Account health check is mandatory for every creator before inclusion.

## Contract Constraints
Each domain payload validates against tanmay_to_ari.schema.json.
domain field must match one of: finance, ai, biohacking.

## State Integrity Rules
Snapshot STATE.json before every write.

## Default Behavior Under Uncertainty
If EQS is borderline → exclude. Never deliver borderline content hoping it passes review.
If spam flags are ambiguous → exclude. Conservative filtering is correct here.
