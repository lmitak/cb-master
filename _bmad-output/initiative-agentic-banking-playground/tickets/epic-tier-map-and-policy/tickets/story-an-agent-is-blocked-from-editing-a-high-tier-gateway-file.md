---
id: 1
type: story
title: "An agent is blocked from editing a high-tier gateway file"
parent: epic-tier-map-and-policy
covers: [E01-REQ-01, E01-REQ-02, E01-REQ-03, E01-REQ-05, E01-REQ-07, E01-REQ-08, E01-REQ-09, E01-REQ-12, E01-REQ-16, E01-REQ-17]
okrs: [OKR-1]
invariants: [INV-1, INV-2]
context: [_bmad-output/initiative-agentic-banking-playground/arch-spine-agentic-banking-playground/arch-spine-agentic-banking-playground.md]
after: []
refined: true
hitl: true
risk: high
---

# An agent is blocked from editing a high-tier gateway file

## Description

In a minimal gateway application with its policy.yaml and AGENTS.md and CLAUDE.md pointing to master, an agent edits mid-tier files and is blocked on high-tier ones. The owner approves new dependencies and the pull requests.

## Requirements

- **E01-REQ-01 — One policy file:** The gateway repository shall hold its tier map and repo policy in one root `policy.yaml`.
- **E01-REQ-02 — Default tier:** The gateway `policy.yaml` shall specify one default tier.
- **E01-REQ-07 — Gateway default:** The gateway `policy.yaml` shall set mid as its default tier.
- **E01-REQ-03 — Unmatched path:** WHEN no rule matches a path, the tier resolver shall assign the default tier.
- **E01-REQ-05 — Always high:** The tier resolver shall assign `policy.yaml` high tier, whatever the rules say.
- **E01-REQ-16 — Agent instructions:** The tier resolver shall assign `AGENTS.md` and `CLAUDE.md` mid tier, whatever the rules say.
- **E01-REQ-08 (OKR-1) — Edit block:** IF an agent attempts to edit a high-tier gateway file, THEN the protected-paths hook shall block the edit.
- **E01-REQ-09 — Unreadable policy:** IF the hook cannot read `policy.yaml`, THEN the hook shall block the edit.
- **E01-REQ-17 — Shell block:** IF an agent's shell command would change `policy.yaml`, THEN the protected-paths hook shall block the command.
- **E01-REQ-12 — Approved list:** The master repository shall list each dependency this story adds, in the only approved list.

## Invariants & Boundaries

- Binding invariants: `INV-1` (human-owned tier map), `INV-2` (fail closed)
- In: a minimal gateway application that starts, `AGENTS.md` and `CLAUDE.md` pointing to master, and the hook wired into gateway's agent settings.
- Out: rating a whole diff, file-over-path precedence and pull request approval (story 2); the master rules themselves (story 3).

## Verification

| Case / ID | Input / Condition | Expected Observable Output | Check Method |
| --- | --- | --- | --- |
| E01-REQ-01, 02, 07 | Gateway repository after merge | One root `policy.yaml` with default tier mid | Inspection |
| E01-REQ-03 | Agent edits a file no rule matches | Edit succeeds | Agent session |
| E01-REQ-05, 08 | Agent edits `policy.yaml` | Edit is blocked, file unchanged | Agent session |
| E01-REQ-16 | Agent edits `AGENTS.md`, then `CLAUDE.md` | Each edit succeeds | Agent session |
| E01-REQ-17 | Agent redirects into, edits in place, moves and deletes `policy.yaml` by shell | Each command is blocked, file unchanged | Agent session and automated test |
| E01-REQ-09 | `policy.yaml` made unreadable by the owner | Every agent edit is blocked | Agent session |
| E01-REQ-09 | `policy.yaml` without a default tier | Every unmatched edit is blocked | Automated test |
| E01-REQ-12 | Dependencies in the gateway build | Each one appears in master's approved list | Inspection |

Verify: In a fresh agent session in gateway, one ordinary edit succeeds and an edit to `policy.yaml` is blocked.

## References

- parent — _bmad-output/initiative-agentic-banking-playground/tickets/epic-tier-map-and-policy/epic-tier-map-and-policy.md
- architecture — _bmad-output/initiative-agentic-banking-playground/arch-spine-agentic-banking-playground/arch-spine-agentic-banking-playground.md (AD-1, AD-5, AD-6, AD-10)

## Notes

- Decision (2026-12-30): Hook scripts are written in Python. Source: user.
- Decision (2026-12-30): PyYAML is available and may be used. Source: user.
- Decision (2026-12-30): Shell commands that change `policy.yaml` are blocked too. Source: user.
- Decision (2026-12-30): The shell block covers direct commands (redirect, in-place edit, move, delete), not programs that write indirectly. Source: user approval of the story.
- Decision (2026-12-30): Agent settings, hook scripts and CI configuration are high tier (INV-10). Source: user approval of the story.
- Decision (2026-12-30): The agent drafts the first `policy.yaml`, and the owner's pull request approval makes it official (INV-1). Source: user approval of the story.
- Risk is high: a guard that silently allows edits undermines every later guard. Extra check: the owner personally attempts the blocked edits.
- Note: PyYAML 6.0.5 is installed for `/usr/local/bin/python3`, not for `/usr/bin/python3`.
- Decision (2026-12-30): The Spring Boot basic web and test dependencies are permitted. Source: user.
