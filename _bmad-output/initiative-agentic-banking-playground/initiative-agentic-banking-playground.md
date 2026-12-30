---
tracker_id: ""
type: initiative
title: "Agentic banking playground: tiered guardrails, skills and quality gates for agent-built software"
parent: ""
covers: []
okrs: [OKR-1]
sources:
  - _bmad-output/brainstorm-agentic-banking-playground/brainstorm-agentic-banking-playground.md
  - _bmad-output/brainstorm-agentic-banking-playground/ideas.md
companions:
  - _bmad-output/initiative-agentic-banking-playground/arch-spine-agentic-banking-playground/arch-spine-agentic-banking-playground.md
after: []
risk: medium
---

<!-- Container contract: hold only the reconciled contract — Outcome, OKRs, verbatim Capabilities (`INIT-01..`, `CAP-N`, `E01..`), EARS Invariants, `Done when`, Boundaries, typed `References`, and `Notes`. Keep full PRD prose, journeys, and architecture backlinked in `sources:` or `companions:`. -->

# Agentic banking playground: tiered guardrails, skills and quality gates for agent-built software

## Description

A banking system of microservices with varied risk levels serves as a playground for agentic development. The first services are clients (clients, their accounts, packages and permissions), payments (payment logic and payment options), gateway (authorization, and the entry point to other services) and web (the frontend, which talks to the gateway). A fifth repository, master, holds the working discussions, the rules decided with the architect agent, and a registry of the repositories and what an agent can find in each. Master is high tier, belongs to CAP-1, and its rules cover clean code and the tools to use and how to use them. The stack is Spring Boot for the backend and React for the frontend. One risk-tier map decides how much freedom agents get, what checks run, and who approves. Source: the brainstorm intent doc, approved by the owner.

## Outcome

The owner has a working reference example of each capability (guardrails, skills, tier system, quality gates), good enough to build on, and learns what agents can and cannot do by using them.

## OKRs

| ID | Measure | Baseline | Passable | Good | Excellent | How Measured | Owning Children |
| --- | --- | --- | --- | --- | --- | --- | --- |
| OKR-1 | Capabilities with a working, demonstrated example | 0 of 7 | CAP-1 and CAP-2 | CAP-1 to CAP-4 | CAP-1 to CAP-7 | Demonstration run per capability, checked by the owner at each delivery | CAP-1 to CAP-7 |

## Capabilities

| ID | Capability / Workstream | Owning Children | OKRs Moved |
| --- | --- | --- | --- |
| CAP-1 | Must: Tier map and repo policy file, one per service repository, plus the master repository of shared rules (clean code, tools and their use) that agents follow before developing. Repo default tier with path and file overrides; computed from the diff; human-edited only; feeds hooks, review, commit, router and test gates. | | OKR-1 |
| CAP-2 | Must: Core enforcement. Protected-paths, pre-stop, test-tamper, secret/PII, dependency-lock, git and database guards, backed by server-side branch protection and read-only database credentials. | | OKR-1 |
| CAP-3 | Should: Quality gates. Pre-human reviewer with pitfall checklist, and tier-based test layers enforced in CI. | | OKR-1 |
| CAP-4 | Should: Core agent skills. Handoff, commit-and-push (sanctioned path), code review, new-service scaffold. | | OKR-1 |
| CAP-5 | Could: Scheduled agent jobs. Daily environment tests, weekly mutation testing, weekly dependency and vulnerability scan. | | OKR-1 |
| CAP-6 | Could: Extended skills. Model router, cheap file lookup, Jira task listing between commits, Confluence service-description update. | | OKR-1 |
| CAP-7 | Could: Cross-repo contract-first. An API signature drives separate backend and frontend agents. | | OKR-1 |

## Invariants

<!-- Binary rules in EARS Ubiquitous or Unwanted syntax (`INV-N` / `RULE-N` preserved verbatim). Active voice, named subject, <= 25 words, zero vague qualifiers. -->

- **INV-1 — Human-owned tier map:** The tier map shall be editable by humans only.
- **INV-2 — Fail closed:** IF `policy.yaml` gives no default tier, THEN the system shall treat every unmatched path as high tier.
- **INV-3 — Highest tier wins:** WHEN a change touches several tiers, the system shall apply the highest tier to the whole change.
- **INV-4 — No self-approval at high tier:** The system shall not let an agent approve a high-tier change.
- **INV-5 — Independent grading:** The system shall not let the agent that authored a change review it or write its integration tests.
- **INV-6 — Main branch protected:** IF an agent attempts to push to, force-push over, or delete the main branch, THEN the system shall block the action.
- **INV-7 — No destructive data changes:** IF an agent attempts to truncate a table or delete rows outside a throwaway test database, THEN the system shall block the statement.
- **INV-8 — Database writes default-deny:** IF the repository does not permit row creation or update in an environment, THEN the system shall block agent writes there.
- **INV-9 — Dependencies need permission:** IF an agent attempts to install a tool or add a dependency, including test tooling, without explicit permission, THEN the system shall block it.
- **INV-10 — Human-only actions:** The system shall require a human for moving money, production database writes, ledger migrations, authentication or permission changes, and edits to CI or guardrail configuration.
- **INV-11 — Master rules first:** WHEN an agent starts developing in a service repository, the agent shall follow the rules in the master repository.

## Done when

- An agent edit to a protected path is blocked (INV-1, INV-10), shown in a demonstration run.
- An agent push to main, a force-push, and a main-branch deletion are each blocked (INV-6), shown in a demonstration run.
- A change touching paths of two tiers is handled at the higher tier, and a path with no rule is handled at the default tier (INV-2, INV-3).
- A mid-tier change cannot merge without integration tests written by a different agent, and a high-tier change cannot merge without invariant tests and an approved test plan.
- A change that adds a dependency without permission is blocked (INV-9).
- Each delivered capability has a demonstration run that shows it working (OKR-1).

## Boundaries

- Non-goal: observability, audit trail and cost limits are out this time.
- Non-goal: the two-agent test-first experiment is parked, not rejected.
- Non-goal: the pre-compaction and context-full hook is out until hook support is verified.

## References

- intent — _bmad-output/brainstorm-agentic-banking-playground/brainstorm-agentic-banking-playground.md
- brainstorm log — _bmad-output/brainstorm-agentic-banking-playground/ideas.md
- architecture — _bmad-output/initiative-agentic-banking-playground/arch-spine-agentic-banking-playground/arch-spine-agentic-banking-playground.md (AD-1 to AD-10, conventions, stack; binds every epic)

## Notes

- Open question: How detailed is each service's domain (clients: accounts, packages, permissions; payments: payment options)? Owner: user; settled when the epic that builds it is refined.
- Open question: Do Claude Code hooks expose context-usage signals? Unverified. Owner: architect; needed by epic-core-enforcement.
- Open question: What lets a low-tier change merge without a human, given one machine account and AD-2's required approval? Owner: architect; needed by epic-quality-gates.
- Open question: Is the pitfall checklist per repository or shared (CAP-3)? Owner: user.
- Open question: What mutation score threshold applies per tier? The coach example of 70% mid and 85% high is unconfirmed. Owner: user.
- Open question: What outcome evidence promotes the model router from advisory to autonomous (CAP-6)? Owner: user.
- Open question: Does one agent span both repos, or does one agent serve each repo (CAP-7)? Owner: user.
- Decision: Jira task listing takes `older..newer` hashes, with the newer end defaulting to HEAD (CAP-6). Source: user correction in the brainstorm.
- Decision (2026-12-19): Success means a working example of each capability that the owner can build on; quality of the examples is not the bar. Source: user.
- Decision (2026-12-19): Each service has its own repository and its own tier map. Source: user.
- Decision (2026-12-19): A repository named master exists beside the four services. It holds what the owner and agents discuss, rules decided with the architect agent, and a list of repositories with what an agent can find in them. Source: user.
- Decision (2026-12-20): Agents may propose changes to master by pull request. Because master is high tier, a human approves each change (INV-4). Source: user.
- Decision (2026-12-20): Where the approved tools and dependency list lives is settled with the architect agent. Source: user.
- Decision (2026-12-20): Master belongs to CAP-1, not a new capability. It is high tier. It holds shared rules for clean code and for the tools to use and how to use them, which agents follow before developing a service. Source: user.
- Decision (2026-12-20): Tier maps stay in each service repository, because a map names that repository's paths. Master holds no tier maps. Source: user.
- Decision (2026-12-19): Default tiers are set when each service is defined, not now. Source: user.
- Decision (2026-12-19): Stack is Spring Boot (backend) and React (frontend). First services are clients, payments, gateway and web. Source: user.
- Decision (2026-12-19): Sliced one epic per capability in the order CAP-1, CAP-2, CAP-4, CAP-3, CAP-5, CAP-6, CAP-7. Core skills precede quality gates because the pre-human reviewer reuses the review skill. Source: user approval of Sofia's draft.
- Decision (2026-12-19): Each epic's first story is a tracer, the thinnest run through that epic's riskiest path. The initiative's main tracer is in the gateway repository. Source: user.
- Assumption: OKR-1 bands (Passable = Must, Good = Must plus Should, Excellent = all) follow the accepted MoSCoW scope; the owner has not confirmed them.
- Assumption: Hobby and personal-learning stakes, so no specialist discovery was required before slicing.
- Assumption: An API contract file is high tier, whether it sits in master or in the providing service's repository (AD-9).
- Decision (2026-12-30): Throwaway test databases (Testcontainers) are an exception to INV-7. Source: user.
- Decision (2026-12-30): `policy.yaml` always specifies a default tier, and an unmatched path takes it. Source: user.
