---
tracker_id: ""
type: epic
title: "Scheduled agent jobs"
parent: "initiative-agentic-banking-playground"
covers: ["CAP-5"]
okrs: ["OKR-1"]
invariants: ["INV-5", "INV-7", "INV-8"]
sources: ["_bmad-output/initiative-agentic-banking-playground/initiative-agentic-banking-playground.md"]
companions: []
after: ["epic-quality-gates"]
refined: false
risk: medium
---

# Scheduled agent jobs

## Description

Scheduled agents run daily environment tests, weekly mutation testing and a weekly dependency scan, then triage results into tickets or pull requests.

## Outcome

The owner sees a scheduled agent run, triage a result and open a ticket or pull request.

## OKRs

| ID | Measure | Baseline | Passable | Good | Excellent | How Measured | Owning Stories |
| --- | --- | --- | --- | --- | --- | --- | --- |
| OKR-1 | CAP-5 has a working, demonstrated example | Not demonstrated | Tracer story demonstrated | Every Done when check demonstrated | None set | Demonstration run checked by the owner | To be set at refinement |

## Invariants

- **INV-5 — Independent grading:** The system shall not let the agent that authored a change review it or write its integration tests.
- **INV-7 — No destructive data changes:** IF an agent attempts to truncate a table or delete rows outside a throwaway test database, THEN the system shall block the statement.
- **INV-8 — Database writes default-deny:** IF the repository does not permit row creation or update in an environment, THEN the system shall block agent writes there.

## Done when

- The tracer story shows one scheduled job run, triage one failure and open a ticket (OKR-1).
- Daily environment tests are written by a different agent than the code author and use synthetic data only (INV-5, INV-8).
- Weekly mutation testing produces a pull request that adds tests and never changes production code.
- A dependency scan reports existing vulnerabilities and blocks new ones.

## Boundaries

- Non-goal: auto-fixing high-tier code.

## References

- parent — _bmad-output/initiative-agentic-banking-playground/initiative-agentic-banking-playground.md, sections Capabilities and Invariants (CAP-5)

## Notes

- Assumption: The first story is a tracer: one scheduled job that runs, triages and opens a ticket.
- Open question: What mutation score threshold applies per tier? Owner: user.
