---
tracker_id: ""
type: epic
title: "Core agent skills"
parent: "initiative-agentic-banking-playground"
covers: ["CAP-4"]
okrs: ["OKR-1"]
invariants: ["INV-5", "INV-6"]
sources: ["_bmad-output/initiative-agentic-banking-playground/initiative-agentic-banking-playground.md"]
companions: []
after: ["epic-core-enforcement"]
refined: false
risk: medium
---

# Core agent skills

## Description

Reusable skills let an agent hand work over, commit and push through a controlled path, review code, and scaffold a service with the guardrails already wired in.

## Outcome

The owner uses a handoff skill, a commit-and-push skill, a code-review skill and a new-service scaffold, each working.

## OKRs

| ID | Measure | Baseline | Passable | Good | Excellent | How Measured | Owning Stories |
| --- | --- | --- | --- | --- | --- | --- | --- |
| OKR-1 | CAP-4 has a working, demonstrated example | Not demonstrated | Tracer story demonstrated | Every Done when check demonstrated | None set | Demonstration run checked by the owner | To be set at refinement |

## Invariants

- **INV-5 — Independent grading:** The system shall not let the agent that authored a change review it or write its integration tests.
- **INV-6 — Main branch protected:** IF an agent attempts to push to, force-push over, or delete the main branch, THEN the system shall block the action.

## Done when

- The tracer story shows a raw push blocked while the same push through the commit-and-push skill succeeds on a feature branch (INV-6, OKR-1).
- A handoff note lets a fresh agent resume work without rereading the session.
- The review skill returns findings with severity, file and line, and it never reviews a change its own agent authored (INV-5).

## Boundaries

- Non-goal: the model router, file lookup, Jira and Confluence skills belong to epic-extended-skills.

## References

- parent — _bmad-output/initiative-agentic-banking-playground/initiative-agentic-banking-playground.md, sections Capabilities and Invariants (CAP-4)

## Notes

- Assumption: The first story is a tracer: commit-and-push as the sanctioned door.
