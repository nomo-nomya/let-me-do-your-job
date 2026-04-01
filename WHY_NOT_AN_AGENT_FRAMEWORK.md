# Why this is not an agent framework

The README says "not a framework." This document explains what that means
and why we think it matters.

---

## What a framework gives you

Agent frameworks — LangGraph, CrewAI, AutoGen, and others — give you:

- **Abstractions** over LLM calls (retry logic, streaming, tool use)
- **Orchestration primitives** (sequential chains, parallel fan-out, conditional branching)
- **Memory interfaces** (vector stores, conversation history, session management)
- **Tool integration** (web search, code execution, API calls)

These are genuinely useful. We use tools that provide some of these things.

---

## What a framework doesn't give you

A framework doesn't tell you:

- **Who approves each output** and what happens if they don't respond
- **What to do when a tool is unavailable** — specifically, which tools, which fallbacks
- **How state survives a restart** — not in principle, but in your specific system
- **What "done" means** for each agent — the acceptance criteria for a completed run
- **When to escalate vs handle autonomously** — the decision boundary
- **What the audit trail looks like** — who did what, when, with what confidence
- **How to roll back** — specifically, which snapshot, triggered by what condition

Frameworks solve the *how to call the LLM* problem.
They don't solve the *how to run a reliable operation* problem.

The gap between those two things is where most agent projects fail.

---

## The failure modes we've seen

**Autonomous agents with no approval gates** make decisions that are hard to trace
and harder to correct. An agent that can act without human review can also act *wrongly*
without human review. Speed is not worth that trade-off when the outputs affect real relationships.

**Implicit schemas between agents** break silently. When Agent A's output format changes
because a prompt was updated, Agent B starts receiving malformed input. Without explicit
contract validation, this failure is invisible until a human notices something wrong — which
might be days later, after many cycles have run on bad data.

**Stateless agents** restart from zero. An agent that doesn't persist state between runs
can't detect that it's been stuck in the same failure mode for three cycles. It can't tell
ARI that it's degraded. It can't distinguish between "I haven't started this task" and
"I completed this task yesterday and it's awaiting approval."

**Prompt bundles dressed as systems** work in demos and fail at scale. A collection
of prompts with no routing rules, no escalation logic, no state model, and no contracts
is not an operating system — it's a set of experiments. We've seen impressive demos
that can't run reliably for a week without human babysitting.

---

## What we did instead

**Files over abstractions.** Every piece of agent configuration is a readable file.
You can audit the system by reading files, not by reading framework source code
or reverse-engineering state from vector store embeddings.

**Explicit contracts over implicit conventions.** Every inter-agent communication
is validated against a JSON Schema before routing. The schema is the contract.
The contract is versioned. Breaking changes require a deliberate version bump.

**Structured state over in-memory state.** `STATE.json` is versioned, snapshotted
before every write, and validated against a schema. Rollback is a file copy.
Audit is a grep.

**Single control plane over distributed routing.** ARI owns all routing decisions.
This means one place to look when something routes incorrectly. One place to track SLA.
One place for escalation logic. The cost (ARI is a single point of failure)
is worth the benefit (complete, auditable routing history).

**Human checkpoints as a design constraint, not an afterthought.**
Every agent output has exactly one named human approver. This is not a fallback
for when the agent is uncertain — it's the normal flow. Agents reduce the cost of decisions.
They don't replace the decisions.

---

## When you should use a framework instead

If you're:
- Prototyping something quickly
- Building a personal productivity tool with no approval chain
- Running a single-agent workflow with no inter-agent communication
- Exploring what LLMs can do before committing to an architecture

...a framework is probably the right choice. They're good at what they do.

This architecture is designed for a different problem:
running a multi-agent system reliably, in production, with real business consequences,
over an extended period of time.

If that's your problem, this might be the right starting point.
If it's not your problem yet, it probably will be eventually.
