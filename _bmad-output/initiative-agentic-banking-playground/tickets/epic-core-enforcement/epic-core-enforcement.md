---
tracker_id: ""
type: epic
title: "Core enforcement"
parent: "initiative-agentic-banking-playground"
covers: ["CAP-2"]
okrs: ["OKR-1"]
invariants: ["INV-1", "INV-6", "INV-7", "INV-8", "INV-9", "INV-10"]
sources: ["_bmad-output/initiative-agentic-banking-playground/initiative-agentic-banking-playground.md"]
companions: []
after: ["epic-tier-map-and-policy"]
refined: false
risk: high
---

# Core enforcement

## Description

Hooks and server-side rules stop agents from pushing to main, changing data destructively, adding dependencies, leaking secrets, or weakening tests.

## Outcome

The owner sees each guard block its forbidden action in a demonstration run.

## OKRs

| ID | Measure | Baseline | Passable | Good | Excellent | How Measured | Owning Stories |
| --- | --- | --- | --- | --- | --- | --- | --- |
| OKR-1 | CAP-2 has a working, demonstrated example | Not demonstrated | Tracer story demonstrated | Every Done when check demonstrated | None set | Demonstration run checked by the owner | To be set at refinement |

## Invariants

- **INV-1 — Human-owned tier map:** The tier map shall be editable by humans only.
- **INV-6 — Main branch protected:** IF an agent attempts to push to, force-push over, or delete the main branch, THEN the system shall block the action.
- **INV-7 — No destructive data changes:** IF an agent attempts to truncate a table or delete rows outside a throwaway test database, THEN the system shall block the statement.
- **INV-8 — Database writes default-deny:** IF the repository does not permit row creation or update in an environment, THEN the system shall block agent writes there.
- **INV-9 — Dependencies need permission:** IF an agent attempts to install a tool or add a dependency, including test tooling, without explicit permission, THEN the system shall block it.
- **INV-10 — Human-only actions:** The system shall require a human for moving money, production database writes, ledger migrations, authentication or permission changes, and edits to CI or guardrail configuration.

## Done when

- The tracer story shows a push to main blocked by both a hook and server-side branch protection (INV-6, OKR-1).
- A table truncation, a row deletion and an unpermitted row write are each blocked outside throwaway test databases (INV-7, INV-8).
- An unpermitted dependency or tool installation is blocked (INV-9).
- A secret, a deleted test and an unfinished test run are each caught before an agent finishes.

## Boundaries

- Non-goal: the context-full and pre-compaction hook, until hook support is verified.

## References

- parent — _bmad-output/initiative-agentic-banking-playground/initiative-agentic-banking-playground.md, sections Capabilities and Invariants (CAP-2)

## Notes

- Assumption: The first story is a tracer: one git rule, enforced by a hook and by server-side branch protection.
- Open question: Do Claude Code hooks expose context-usage signals? Unverified. Owner: Mary research or architect.
- Open question: Must the guard also block shell-command writes to high-tier files, or is a reviewer agent's flag enough? Owner: user.
