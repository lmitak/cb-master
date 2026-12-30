---
tracker_id: ""
type: epic
title: "Tier map and repo policy file"
parent: "initiative-agentic-banking-playground"
covers: ["CAP-1"]
okrs: ["OKR-1"]
invariants: ["INV-1", "INV-2", "INV-3", "INV-4", "INV-11"]
sources: ["_bmad-output/initiative-agentic-banking-playground/initiative-agentic-banking-playground.md"]
companions: ["_bmad-output/initiative-agentic-banking-playground/arch-spine-agentic-banking-playground/arch-spine-agentic-banking-playground.md"]
after: []
refined: true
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
- **INV-2 — Fail closed:** IF `policy.yaml` gives no default tier, THEN the system shall treat every unmatched path as high tier.
- **INV-3 — Highest tier wins:** WHEN a change touches several tiers, the system shall apply the highest tier to the whole change.
- **INV-4 — No self-approval at high tier:** The system shall not let an agent approve a high-tier change.
- **INV-11 — Master rules first:** WHEN an agent starts developing in a service repository, the agent shall follow the rules in the master repository.

## Requirements

- **E01-REQ-01 — One policy file:** Each service repository shall hold its tier map and repo policy in one root `policy.yaml`.
- **E01-REQ-02 — Default tier:** The `policy.yaml` file shall specify one default tier.
- **E01-REQ-03 — Unmatched path:** WHEN no rule matches a path, the tier resolver shall assign the default tier.
- **E01-REQ-04 — Rule precedence:** WHEN a file rule and a path rule match one file, the tier resolver shall apply the file rule.
- **E01-REQ-05 — Always high:** The tier resolver shall assign `policy.yaml` high tier, whatever the rules say.
- **E01-REQ-16 — Agent instructions:** The tier resolver shall assign `AGENTS.md` and `CLAUDE.md` mid tier, whatever the rules say.
- **E01-REQ-06 — Change tier:** WHEN given a diff, the tier resolver shall return the highest tier among the changed files.
- **E01-REQ-07 — Gateway default:** The gateway `policy.yaml` shall set mid as its default tier.
- **E01-REQ-08 (OKR-1) — Edit block:** IF an agent attempts to edit a high-tier service path, THEN the protected-paths hook shall block the edit.
- **E01-REQ-09 — Unreadable policy:** IF the hook cannot read `policy.yaml`, THEN the hook shall block the edit.
- **E01-REQ-17 — Shell block:** IF an agent's shell command would change `policy.yaml`, THEN the protected-paths hook shall block the command.
- **E01-REQ-10 — No agent approval:** IF an agent approves a high-tier change, THEN the system shall still require the owner's approval.
- **E01-REQ-11 — Shared rules:** The master repository shall hold the rules for clean code and for tools and their use.
- **E01-REQ-12 — Approved list:** The master repository shall hold the only list of approved tools and dependencies.
- **E01-REQ-13 — Registry:** The master repository shall list each repository and what an agent can find in it.
- **E01-REQ-14 — Master protection:** The master `main` branch shall require one approval and block force-push and deletion.
- **E01-REQ-15 — Planning files:** The master repository shall hold the only copy of the planning files.

## Done when

- The tracer story shows an agent edit to a high-tier path in the gateway repository blocked through the tier map (INV-1, OKR-1).
- A change touching two tiers is handled at the higher tier, and a path with no rule is handled at the default tier (INV-2, INV-3).
- A high-tier change is refused agent approval (INV-4).
- The master `main` branch refuses a direct push, and the planning files exist only in master.
- The master repository exists in high tier with rules for clean code and for tools and their use, and an agent follows them before developing (INV-11).

## Boundaries

- Non-goal: tier maps for other repositories are not stored in master; each service repository keeps its own.
- Non-goal: guards other than protected paths belong to epic-core-enforcement.
- Non-goal: default tiers per service are decided when each service is defined.

## References

- parent — _bmad-output/initiative-agentic-banking-playground/initiative-agentic-banking-playground.md, sections Capabilities and Invariants (CAP-1)
- architecture — _bmad-output/initiative-agentic-banking-playground/arch-spine-agentic-banking-playground/arch-spine-agentic-banking-playground.md (AD-1 to AD-6, AD-10, conventions)

## Notes

- Decision (2026-12-20): Master is part of this epic, is high tier, and holds shared rules for clean code and tools. Source: user.
- Decision (2026-12-19): The tracer repository is gateway. Source: user.
- Assumption: The first story creates a minimal Spring Boot application in the existing gateway repository.
- Decision (2026-12-30): Agent edits are blocked on every high-tier path. Source: user.
- Decision (2026-12-30): `policy.yaml` is always high tier. `AGENTS.md` and `CLAUDE.md` are mid tier: agents may change them, and a human reviews. Source: user.
- Decision (2026-12-30): Gateway defaults to mid tier; path rules are defined as stories are refined. Source: user.
- Decision (2026-12-30): This epic builds the minimum hook wiring, and epic-core-enforcement extends it. Source: user.
- Assumption: The high-tier edit block applies to service repositories; master changes arrive by pull request with owner approval.
- Assumption: Agent settings, hook scripts and CI configuration are high tier (INV-10).
- Assumption: This epic moves the planning files into master and protects master's `main`.
- Assumption: The first story is the initiative's tracer: one tier map, one protected-paths hook, one demonstrated block.
- Decision (2026-12-30): The tier map and repo policy are a single file, `policy.yaml` at the repository root (AD-6). Source: user.
- Decision (2026-12-30): The gateway repository, Java and Maven are set up. Source: user.
- Decision (2026-12-30): Hook scripts are written in Python. Source: user.
- Decision (2026-12-30): Three stories; 2 and 3 wait on 1 and can run in parallel. Only story 1 is written in full now. Source: user.
