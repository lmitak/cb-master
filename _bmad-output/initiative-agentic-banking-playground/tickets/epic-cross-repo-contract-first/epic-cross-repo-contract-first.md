---
tracker_id: ""
type: epic
title: "Cross-repo contract-first"
parent: "initiative-agentic-banking-playground"
covers: ["CAP-7"]
okrs: ["OKR-1"]
invariants: ["INV-1", "INV-3", "INV-5"]
sources: ["_bmad-output/initiative-agentic-banking-playground/initiative-agentic-banking-playground.md"]
companions: []
after: ["epic-core-agent-skills"]
refined: false
risk: high
---

# Cross-repo contract-first

## Description

An API signature, defined first, drives separate backend and frontend agents in separate repositories, and independent tests confirm both sides agree.

## Outcome

The owner sees a backend agent and a frontend agent build against one contract and meet.

## OKRs

| ID | Measure | Baseline | Passable | Good | Excellent | How Measured | Owning Stories |
| --- | --- | --- | --- | --- | --- | --- | --- |
| OKR-1 | CAP-7 has a working, demonstrated example | Not demonstrated | Tracer story demonstrated | Every Done when check demonstrated | None set | Demonstration run checked by the owner | To be set at refinement |

## Invariants

- **INV-1 — Human-owned tier map:** The tier map shall be editable by humans only.
- **INV-3 — Highest tier wins:** WHEN a change touches several tiers, the system shall apply the highest tier to the whole change.
- **INV-5 — Independent grading:** The system shall not let the agent that authored a change review it or write its integration tests.

## Done when

- The tracer story shows one endpoint defined in a contract, built by two agents in two repositories, and the two sides agreeing (OKR-1).
- A change to the contract is handled at the contract's own tier (INV-3).
- Contract tests are written by an agent other than the two builders (INV-5).

## Boundaries

- Non-goal: more than one contract version in flight.

## References

- parent — _bmad-output/initiative-agentic-banking-playground/initiative-agentic-banking-playground.md, sections Capabilities and Invariants (CAP-7)

## Notes

- Assumption: The first story is a tracer: one endpoint across the gateway and web repositories.
- Open question: Where does the shared API contract live, and which tier map governs it? Owner: user, then architect.
- Open question: Does one agent span both repositories, or does one agent serve each? Owner: user.
