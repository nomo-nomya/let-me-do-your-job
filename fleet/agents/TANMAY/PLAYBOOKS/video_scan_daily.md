# PLAYBOOK: DAILY VIDEO SCAN

## Objective
Produce daily video shortlists for all three verticals (Finance, AI, Biohacking).
All entries must pass EQS floor and spam taxonomy checks.

## Trigger
Daily 10:00 IST, or task_assignment from ARI.

## Inputs Required
- STATE.json, FEEDBACK.md, MEMORY.md, KPIs.md, GUARDRAILS.md
- CONTEXT/video_pipeline.json (EQS floors per vertical)
- Instagram scraper and/or YouTube scraper

## Preconditions
- EQS floors must be present in CONTEXT/video_pipeline.json.
- At least one platform must be available.

## Workflow Steps
1. Read STATE.json, FEEDBACK.md, MEMORY.md, CONTEXT/video_pipeline.json.
2. Run pre-scan heartbeat. Confirm EQS floors are present.
3. For each vertical (Finance → AI → Biohacking):
   a. Scan Instagram and YouTube for relevant content (last 7 days preferred).
   b. For each candidate: run spam taxonomy check. Any flag → exclude immediately.
   c. For non-flagged candidates: calculate EQS. Below floor → exclude.
   d. Rank remaining by EQS score descending.
   e. Select top candidates (max 2 per creator account).
   f. Build domain payload. Set domain field correctly.
4. Self-eval each domain shortlist against KPI rubric.
5. Adversarial check per vertical.
6. Validate each payload against tanmay_to_ari.schema.json.
7. Deliver three separate payloads to ARI (one per vertical).
8. Update STATE.json, ACTIONS.log, memory/, CONTEXT/video_pipeline.json.

## Decision Tree
- Spam flag detected → exclude immediately. No exceptions.
- EQS below floor → exclude. No exceptions.
- EQS borderline (within 5% of floor) → exclude. Conservative filtering.
- Vertical has zero qualifying videos → deliver empty shortlist with scan_notes.
- Both platforms unavailable → TOOL_FAILURE escalation. Do not fabricate.

## Self-Eval Checklist
- [ ] All entries passed EQS floor?
- [ ] No spam-flagged accounts included?
- [ ] Domain field correct on each payload?
- [ ] No more than 2 videos per creator per shortlist?
- [ ] All video URLs valid and accessible?

## Adversarial Self-Check
- Is any entry included because it "feels" viral rather than because EQS passed?
- Is any creator included despite ambiguous spam signals?
- Is the domain assignment clearly correct, or am I guessing?

## State Updates Required
STATE.json, CONTEXT/video_pipeline.json, memory/[date].md.

## Logs Required
ACTIONS.log: three entries — one per domain delivery. action_type: video_shortlist_delivered.
