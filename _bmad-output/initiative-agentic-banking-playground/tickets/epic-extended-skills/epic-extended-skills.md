---
tracker_id: ""
type: epic
title: "Extended skills"
parent: "initiative-agentic-banking-playground"
covers: ["CAP-6"]
okrs: ["OKR-1"]
invariants: ["INV-9"]
sources: ["_bmad-output/initiative-agentic-banking-playground/initiative-agentic-banking-playground.md"]
companions: []
after: ["epic-core-agent-skills"]
refined: false
risk: medium
---

# Extended skills

## Description

A model router, a cheap file-lookup agent, a Jira task lister and a Confluence updater extend the core skills.

## Outcome

The owner sees each extended skill work, including calls to outside systems.

## OKRs

| ID | Measure | Baseline | Passable | Good | Excellent | How Measured | Owning Stories |
| --- | --- | --- | --- | --- | --- | --- | --- |
| OKR-1 | CAP-6 has a working, demonstrated example | Not demonstrated | Tracer story demonstrated | Every Done when check demonstrated | None set | Demonstration run checked by the owner | To be set at refinement |

## Invariants

- **INV-9 — Dependencies need permission:** IF an agent attempts to install a tool or add a dependency, including test tooling, without explicit permission, THEN the system shall block it.

## Done when

- The tracer story shows the Jira skill list the tasks mentioned between two commit hashes, with HEAD as the default newer end (OKR-1).
- The file-lookup agent returns an answer with file and line citations and cannot change files.
- The Confluence skill drafts a diff for approval and updates only pages the repository permits.
- The router recommends a model for a task and explains why.

## Boundaries

- Non-goal: autonomous model routing before outcome evidence exists.

## References

- parent — _bmad-output/initiative-agentic-banking-playground/initiative-agentic-banking-playground.md, sections Capabilities and Invariants (CAP-6)

## Notes

- Decision: The Jira skill takes older..newer hashes and defaults the newer end to HEAD. Source: user.
- Assumption: The first story is a tracer: one skill calling an outside system, the Jira task list.
- Open question: What outcome evidence promotes the router from advisory to autonomous? Owner: user.
