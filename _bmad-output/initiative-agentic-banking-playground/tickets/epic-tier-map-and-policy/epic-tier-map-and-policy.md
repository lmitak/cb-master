---
tracker_id: ""
type: epic
title: "Tier map and repo policy file"
parent: "initiative-agentic-banking-playground"
covers: ["CAP-1"]
okrs: ["OKR-1"]
invariants: ["INV-1", "INV-2", "INV-3", "INV-4", "INV-11"]
sources: ["_bmad-output/initiative-agentic-banking-playground/initiative-agentic-banking-playground.md"]
companions: []
after: []
refined: false
risk: medium
---

# Tier map and repo policy file

## Description

A service repository holds a human-owned tier map that classifies every change, and hooks and reviews read it to decide how much freedom an agent has. A high-tier master repository holds the shared rules agents follow before developing.

## Outcome

The owner sees a tier map in the gateway repository classify a change and block an agent edit to a high-tier path.

## OKRs

| ID | Measure | Baseline | Passable | Good | Excellent | How Measured | Owning Stories |
| --- | --- | --- | --- | --- | --- | --- | --- |
| OKR-1 | CAP-1 has a working, demonstrated example | Not demonstrated | Tracer story demonstrated | Every Done when check demonstrated | None set | Demonstration run checked by the owner | To be set at refinement |

## Invariants

- **INV-1 — Human-owned tier map:** The tier map shall be editable by humans only.
- **INV-2 — Fail closed:** IF a path has no tier rule, THEN the system shall treat it as high tier.
- **INV-3 — Highest tier wins:** WHEN a change touches several tiers, the system shall apply the highest tier to the whole change.
- **INV-4 — No self-approval at high tier:** The system shall not let an agent approve a high-tier change.
- **INV-11 — Master rules first:** WHEN an agent starts developing in a service repository, the agent shall follow the rules in the master repository.

## Done when

- The tracer story shows an agent edit to a high-tier path in the gateway repository blocked through the tier map (INV-1, OKR-1).
- A change touching two tiers is handled at the higher tier, and a path with no rule is handled as high tier (INV-2, INV-3).
- A high-tier change is refused agent approval (INV-4).
- The master repository exists in high tier with rules for clean code and for tools and their use, and an agent follows them before developing (INV-11).

## Boundaries

- Non-goal: tier maps for other repositories are not stored in master; each service repository keeps its own.
- Non-goal: guards other than protected paths belong to epic-core-enforcement.
- Non-goal: default tiers per service are decided when each service is defined.

## References

- parent — _bmad-output/initiative-agentic-banking-playground/initiative-agentic-banking-playground.md, sections Capabilities and Invariants (CAP-1)

## Notes

- Decision (2026-12-20): Master is part of this epic, is high tier, and holds shared rules for clean code and tools. Source: user.
- Decision (2026-12-19): The tracer repository is gateway. Source: user.
- Assumption: The first story creates a minimal Spring Boot gateway repository, because no repository exists yet.
- Assumption: The first story is the initiative's tracer: one tier map, one protected-paths hook, one demonstrated block.
- Open question: Are the tier map and the repo policy file one file or two? Owner: architect.
