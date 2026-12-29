---
tracker_id: ""
type: epic
title: "Quality gates"
parent: "initiative-agentic-banking-playground"
covers: ["CAP-3"]
okrs: ["OKR-1"]
invariants: ["INV-4", "INV-5"]
sources: ["_bmad-output/initiative-agentic-banking-playground/initiative-agentic-banking-playground.md"]
companions: []
after: ["epic-core-agent-skills"]
refined: false
risk: medium
---

# Quality gates

## Description

A pre-human reviewer checks pull requests against a living pitfall checklist, and CI requires the test layers that each tier demands.

## Outcome

The owner sees a pull request stopped for a missing test layer and a reviewer report findings before any human looks.

## OKRs

| ID | Measure | Baseline | Passable | Good | Excellent | How Measured | Owning Stories |
| --- | --- | --- | --- | --- | --- | --- | --- |
| OKR-1 | CAP-3 has a working, demonstrated example | Not demonstrated | Tracer story demonstrated | Every Done when check demonstrated | None set | Demonstration run checked by the owner | To be set at refinement |

## Invariants

- **INV-4 — No self-approval at high tier:** The system shall not let an agent approve a high-tier change.
- **INV-5 — Independent grading:** The system shall not let the agent that authored a change review it or write its integration tests.

## Done when

- The tracer story shows one pull request stopped for a missing required test layer (OKR-1).
- The reviewer reports findings and what it could not judge before a human review (INV-5).
- Mid-tier changes require integration tests written by a different agent, and high-tier changes require invariant tests and an approved test plan.

## Boundaries

- Non-goal: mutation testing and scheduled test runs belong to epic-scheduled-agent-jobs.

## References

- parent — _bmad-output/initiative-agentic-banking-playground/initiative-agentic-banking-playground.md, sections Capabilities and Invariants (CAP-3)

## Notes

- Assumption: The first story is a tracer: one pull request through the reviewer and one tier-based test-layer check.
- Open question: Is the pitfall checklist per repository or shared? Owner: user.
