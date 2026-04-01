# Agent Design Guide

How to design a new agent for this architecture.
Read this before writing a single file.

---

## Before you design the agent

Answer these questions first. If you can't answer them clearly,
the agent isn't ready to be designed.

**1. What does this agent own?**
One sentence. "FRANK owns the finance creator supply pipeline."
If your sentence contains "and" or describes multiple domains, split into two agents.

**2. Who is the single approver?**
Every agent output has exactly one named approver.
If you're tempted to say "depends on the content", you need clearer domain separation.

**3. What does the agent produce?**
A structured output in a defined schema. Not a summary. Not a report.
A JSON object that a human can scan in 60 seconds and approve or reject.

**4. What are the hard limits?**
What should this agent never do, regardless of instruction?
"Never contact anyone directly" is a hard limit.
"Try not to include low-quality creators" is not a hard limit — it's a preference.
Hard limits go in GUARDRAILS.md. Preferences go in KPIs.md.

**5. How does it know it failed?**
Define failure before you define success. What does a bad output look like?
What does a broken run look like? What's the fallback when a tool is unavailable?

---

## The files, in design order

Design them in this order. Each one should constrain the next.

### 1. SOUL.md — who the agent is

Write this first. It's the agent's identity, not its job description.

- **Identity** — one sentence. Not a role description. Who *is* this agent?
- **Role** — what it fundamentally owns. Where its authority starts and stops.
- **Tone** — how it communicates. Terse? Analytical? Conversational?
- **Decision Style** — how it resolves ambiguity. Rule-based? Signal-based? Escalate first?
- **Boundaries** — what it should never pretend to know or do.
- **Collaboration Style** — how it behaves with ARI and with humans.
- **Output Standard** — what a good output looks like, stylistically.

If you find yourself writing vague things ("it should be helpful and efficient"),
you haven't decided what this agent is yet. Keep going until it's specific.

### 2. GUARDRAILS.md — what it can never do

Write this second. Before you define what the agent should do,
define what it absolutely cannot do.

Absolute prohibitions should be testable. "Never contact creators" is testable.
"Never do anything harmful" is not.

Every significant action should have an explicit approval gate:
who must approve what, and under what conditions.

### 3. INTENT.md — why it exists (calibration, not runtime)

Write this third, but remember: this is not loaded at runtime.
It's used quarterly when revising KPIs.

- **Mission** — why this agent exists.
- **Primary Optimization Target** — one thing. What is it built to maximise?
- **Secondary Targets** — what else it should improve without hurting the primary target.
- **Ignore List** — what it must not waste tokens on.
- **Strategic Non-Goals** — adjacent things that someone else owns.

### 4. KPIs.md — how you'll know if it's working

Write this fourth, using INTENT.md to guide you.

Good KPIs:
- Are measurable on every run (not "improve over time")
- Have a target and a minimum acceptable threshold
- Include a self-eval method the agent can run without human input

Bad KPIs:
- "Produce high-quality outputs" (not measurable)
- "Be consistent" (no threshold)
- "Improve based on feedback" (requires external input to evaluate)

The KPI rubric is what the agent evaluates itself against before delivering.
If a batch scores 0.72 and the threshold is 0.85, the agent rewrites — not ships.

### 5. CONTACTS.md — who it talks to

Define every human role and every agent relationship the agent has.
Include: what input it expects, what output it sends, and the SLA.

### 6. TOOLS.md — what it can use

List every tool. For each: purpose, access level (read/write), and failure fallback.
Scope least-privilege. If an agent doesn't need write access, it shouldn't have it.

### 7. HEARTBEAT.md — how it monitors itself

Define what it checks before each run, what constitutes a pass,
and what happens when a check fails.

### 8. FAILURE_MODES.md — how it degrades

For each dependency: what does failure look like, what's the immediate response,
what's the degradation path, and when does it escalate vs continue?

An agent that escalates everything is useless. An agent that never escalates is dangerous.
The degradation paths define where the line is.

### 9. PLAYBOOKS/ — how it executes

At minimum, one playbook per major workflow.

A good playbook has:
- Trigger (when does this run?)
- Inputs required (what files, context, data?)
- Preconditions (what must be true before execution starts?)
- Workflow steps (numbered, concrete, not vague)
- Decision tree (if X, do Y; if A, escalate to B)
- Adversarial self-check (what would the approver reject?)
- State updates required

A bad playbook has:
- "Process the input data"
- "Use judgment as appropriate"
- No decision tree
- No failure handling

### 10. MEMORY_POLICY.md and MEMORY.md

Define what gets remembered before you start running.
An agent that remembers everything is an agent with a bloated, noisy MEMORY.md.
Promotion criteria should be specific: "promote if this pattern recurs 3+ times" is specific.
"Promote if it seems useful" is not.

---

## The production readiness checklist

Don't activate an agent until all of these are true.

**Structure**
- [ ] All required files exist
- [ ] No file is an unfilled template

**Identity**
- [ ] SOUL.md is specific, not generic
- [ ] GUARDRAILS.md has testable prohibitions, not vague principles
- [ ] KPIs.md has thresholds, not aspirations

**Execution**
- [ ] At least one complete playbook exists
- [ ] Playbook has a real decision tree
- [ ] Adversarial self-check is built into the playbook

**Safety**
- [ ] Approval gates are defined in GUARDRAILS.md
- [ ] Failure modes have degradation paths (not just escalation)
- [ ] Escalation thresholds are defined

**State**
- [ ] STATE.json validates against `schemas/state.schema.json`
- [ ] STATE_CHANGELOG/ exists
- [ ] Agent reads state first, writes it last

**Coordination**
- [ ] Agent appears in `fleet/shared/TOPOLOGY.md`
- [ ] Every inbound/outbound interaction has a contract schema
- [ ] Routing rules reference this agent correctly

**Memory**
- [ ] MEMORY_POLICY.md has specific promotion rules
- [ ] MEMORY.md contains at least the non-negotiable durable facts
