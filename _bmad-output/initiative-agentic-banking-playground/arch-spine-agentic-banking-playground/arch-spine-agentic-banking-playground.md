---
title: "Agentic banking playground: project structure and agent rules"
template: arch-spine
label: "Architecture Spine"
version: 1.0.0
category: delivery
status: final
created: "2026-12-20"
updated: "2026-12-20"
sources:
  - ../initiative-agentic-banking-playground.md
  - ../tickets/tickets.toml
  - ../../brainstorm-agentic-banking-playground/brainstorm-agentic-banking-playground.md
---

# Agentic banking playground: project structure and agent rules

## Table of Contents

- [Context and inherited invariants](#context-and-inherited-invariants): parent, what was already settled
- [Design paradigm and boundaries](#design-paradigm-and-boundaries): services and who calls whom
- [AI and probabilistic boundaries](#ai-and-probabilistic-boundaries): what agents may decide
- [Invariants and decisions](#invariants-and-decisions): AD-1 to AD-10
- [Consistency conventions](#consistency-conventions): tiers, approvals, coding and test rules
- [Stack](#stack): versions
- [Structural seed and operations](#structural-seed-and-operations): folders, environments
- [Contract index](#contract-index): where API contracts live
- [Capability map](#capability-map): epic to location
- [Explicitly deferred decisions](#explicitly-deferred-decisions): what waits, and until when
- [Open questions](#open-questions): unsettled points

## Context and inherited invariants

- Parent: [initiative](../initiative-agentic-banking-playground.md). Success is a working example of each capability (OKR-1: Passable is CAP-1 and CAP-2, Good is CAP-1 to CAP-4). Stakes are hobby and learning.
- Binding invariants: INV-1 to INV-11, from [the initiative](../initiative-agentic-banking-playground.md#invariants).
- Settled: one repository each for `clients`, `payments`, `gateway` and `web`, plus a high-tier `master` repository for shared rules and the repository registry.
- Settled: Spring Boot backend, React frontend. Each service repository holds its own tier map.
- Current state (2026-12-20): no service code and no git repository exist.
- Decided (2026-12-20): this project writes its own agent rules; the owner removes the unrelated `CLAUDE.md` above the workspace.
- Decided (2026-12-20): the owner will install Maven and Podman (permission under INV-9).

## Design paradigm and boundaries

Independent REST services, one repository and one database each, with contracts written before code.

```mermaid
flowchart LR
  web --> gateway
  gateway --> clients
  gateway --> payments
  payments --> clients
  clients --> cdb[(clients DB)]
  payments --> pdb[(payments DB)]
```

*Arrows show who calls whom. [ASSUMPTION: `payments` calls `clients` directly, not through `gateway`.]*

| Service | Owns |
|---|---|
| `clients` | Clients, accounts, packages, permissions |
| `payments` | Payment logic and payment options |
| `gateway` | Authorization and the entry point for `web` |
| `web` | Frontend; calls `gateway` only |

No telemetry this time (initiative non-goal). A demonstration run per capability measures OKR-1.

## AI and probabilistic boundaries

- Deterministic code (hooks, CI, the GitHub ruleset) decides what is blocked. An agent's judgment never unblocks a guard.
- Agent review is advisory at mid and high tier; the owner approves (INV-4).
- IF a guard cannot read `policy.yaml`, THEN the guard shall block the action. [ASSUMPTION]
- Spend caps and agent cost limits are out this time (initiative non-goal). The review skill makes at most 2 self-fix rounds.

## Invariants and decisions

### AD-1 — Sibling repositories read master directly

- **Binds:** all
- **Prevents:** each repository keeping its own drifting copy of the shared rules.
- **Rule:** All repositories sit side by side in one workspace folder. Each service `CLAUDE.md` shall reference the rules in `../master`. A CI or cloud run shall check out `master` beside the service.
- **Why:** Simplest option with no stale copies. Revisit (shared plugin) if hooks need copying, or skill copies drift.

### AD-2 — Public GitHub repositories on the free plan

- **Binds:** all
- **Prevents:** a repository whose `main` has only local protection (INV-6).
- **Rule:** Every repository shall be a public GitHub repository with a server-side ruleset on `main` that requires a pull request with one approval and blocks force-push and deletion. No repository shall hold secrets or real personal data.
- **Why:** The owner chose public repositories for learning; GitHub Free offers rulesets on public repositories.

### AD-3 — Agents use a separate machine account

- **Binds:** all
- **Prevents:** an agent approving its own work or removing `main` protection (INV-4, INV-6).
- **Rule:** Agents shall act on GitHub only through one machine account with write access and no admin rights. After setting up the repositories, the owner shall remove their personal GitHub login from this computer's `git` and `gh`. The owner approves pull requests in the browser.
- **Why:** An agent running as the owner's macOS user can use any credential stored there.

### AD-4 — `ai-test` is the workspace and `master` holds the planning files

- **Binds:** all
- **Prevents:** repositories placed where the `../master` reference fails, and two copies of the planning files.
- **Rule:** `ai-test` shall be the workspace folder, not a repository, holding `master`, `gateway`, `clients`, `payments` and `web`. `master` shall hold `_bmad-output`, without the brainstorming session.

### AD-5 — One approved tools and dependencies list, in `master`

- **Binds:** all
- **Prevents:** services approving different tools, or an agent approving its own dependency (INV-9).
- **Rule:** `master` shall hold the only list of approved tools and dependencies. The list shall change only through a pull request that the owner approves.

### AD-6 — One `policy.yaml` per service holds tiers and permissions

- **Binds:** all
- **Prevents:** guards reading different files, and an unprotected second settings file.
- **Rule:** Each service repository shall keep its tier map and repo policy in one `policy.yaml` at the repository root. Only a human shall edit the file (INV-1).

### AD-7 — Package by feature in every backend service

- **Binds:** all
- **Prevents:** services structured differently, and one feature's tier spread across many path rules.
- **Rule:** Each backend service shall group code by feature, with controller, service, repository and model inside the feature. The base package shall be `dev.playground.bank.<service>`. [ASSUMPTION: A feature calls another feature only through its service classes.]

### AD-8 — Each service owns its own PostgreSQL database

- **Binds:** all backend services
- **Prevents:** one service depending on another's tables, and mixed migration tools.
- **Rule:** Each backend service that stores data shall have its own PostgreSQL database. No service shall read or write another service's database. Each service shall change its schema only through Liquibase migrations.

### AD-9 — REST APIs described in OpenAPI, one contract file per API

- **Binds:** all
- **Prevents:** two copies of one contract, and builders guessing where a contract is.
- **Rule:** Services shall talk over REST, with each API described in OpenAPI before its code. The contract shall live in `master/contracts/` by default; the providing service's repository is allowed. The repository registry in `master` shall record the one location of each contract. [ASSUMPTION: A contract file is high tier in either location.]
- **Why:** The owner prefers `master` but does not want to enforce it.

### AD-10 — Shared guards in `master`, skills in each repository

- **Binds:** all
- **Prevents:** services enforcing different guards, and agents looking for skills in different places.
- **Rule:** Each repository shall keep its own agent skills. [ASSUMPTION: `master` shall hold the only copy of hook scripts, and each service's agent settings shall point to them.] Only a human shall edit those settings (INV-10).
- **Why:** The owner chose separate skills per repository. Copies of a common skill, such as commit-and-push, can drift.

## Consistency conventions

Process rules, carried over from the brainstorming session:

| Concern | Convention |
|---|---|
| Tier resolution | Computed from the diff. For one file, a file rule beats a path rule, which beats the repository default. INV-2 and INV-3 apply. API contract files get their own tier. |
| Approval: low | An agent may auto-approve. |
| Approval: mid | Agent review plus one human. |
| Approval: high | Agent review plus human sign-off. An agent never approves (INV-4). |
| Tests: low | Unit tests by the author agent. |
| Tests: mid | Unit tests, plus integration tests by a different agent. |
| Tests: high | All layers, invariant or property tests, and a human-approved test plan. |
| Mutation testing | Weekly, not per pull request. |
| Dependencies | Approved list changes only by a human-merged pull request. Check new names for typosquats. |
| Database | Read-only credentials by default. A hook inspects SQL. |
| Commit and push | The skill is the only push path: it runs pre-commit checks and opens a pull request with a tier label. |
| Review | Findings give severity, file and line, and reason. At most 2 self-fix rounds. |

Developer agent rules for backend services, held in `master`:

| Concern | Convention |
|---|---|
| Java style | No `var`, no wildcard imports, lines of at most 200 characters. |
| Injection | Constructor injection only, except in tests. |
| Data types | Records for hand-written DTOs and value objects; classes for JPA entities. Generated OpenAPI models are exempt. |
| Lombok | Used for entities and constructors. |
| Money | `BigDecimal` with a currency, never `double`. |
| Errors | Problem Details in every service. |
| Persistence | Services use JPA to reach the database. |
| Database names | snake_case. |
| SQL | Keywords in ALL CAPS, including SQL and JPQL written in JPA classes. |
| Migrations | Liquibase XML changelogs. [ASSUMPTION: XML is the format meant by "Liquibase's own".] |
| OpenAPI | OpenAPI Generator produces models, API clients and the server interfaces that controllers implement. No hand-written equivalents. |
| Tests | Given-when-then, AssertJ, PostgreSQL through Testcontainers, synthetic data. |
| Throwaway databases | Testcontainers databases are not an environment under INV-7 and INV-8, so tests may write and clean up rows. |
| Object under test | Named `tested`. |
| Test method names | `testedMethod_context_result`. |
| Nested tests | WHEN one method has more than 3 tests and the class has several public methods, group them in a `@Nested` class named after the method. Names inside are `context_result` or `context_subcontext_result`. |
| Git | Feature branches and Conventional Commits. |
| Enforcement | A formatter and linter check every rule they can. |

## Stack

| Name | Version |
|---|---|
| Java | 25 (LTS), owner approved 2026-12-20; not yet installed |
| Spring Boot | 4.2.x (4.2.1 current on 2026-12-20; supports Java 17 to 27) |
| Maven | 3.6.3 or later; owner installs |
| Podman | owner installs |
| `gh` (GitHub CLI) | owner installs; signed in as the machine account only |
| PostgreSQL | runs in Podman; version pinned when the first service is created |
| Liquibase | version managed by Spring Boot |
| Lombok | version managed by Spring Boot; goes on the approved list |
| OpenAPI Generator | goes on the approved list; version pinned when first used |

## Structural seed and operations

```
ai-test/                  workspace, not a repository
  master/
    CLAUDE.md             shared rules
    REPOSITORIES.md       registry of repositories and contract locations
    approved-dependencies.yaml
    contracts/            OpenAPI files
    hooks/                shared guard scripts
    _bmad-output/         planning files
  gateway/
    CLAUDE.md             points to ../master
    policy.yaml           tier map and permissions
    .claude/skills/       this repository's skills
    src/main/java/dev/playground/bank/gateway/<feature>/
  clients/  payments/     same shape as gateway
  web/
```

[ASSUMPTION: The file and folder names inside `master` are proposals.]

- Environments: [ASSUMPTION: local (Podman) and CI only; no deployed environment yet.]
- Cost: GitHub free plan and local tools.
- Verification before merge: the tier's test layers and approval.
- Data model: deferred with each service's domain detail.

## Contract index

No contract exists yet. `master/REPOSITORIES.md` will record the one location of each (AD-9). The first is the `gateway` and `web` endpoint of CAP-7, unless an earlier story needs one.

## Capability map

| Capability | Where | Governed by |
|---|---|---|
| CAP-1 Tier map and policy | `master`, each `policy.yaml` | AD-1, AD-4, AD-5, AD-6 |
| CAP-2 Core enforcement | `master/hooks`, GitHub rulesets | AD-2, AD-3, AD-10 |
| CAP-3 Quality gates | CI in each repository | AD-1, AD-3; test and approval conventions |
| CAP-4 Core skills | each repository's skills | AD-7, AD-10 |
| CAP-5 Scheduled jobs | Deferred | AD-3 |
| CAP-6 Extended skills | each repository's skills | AD-5, AD-10 |
| CAP-7 Contract-first | `master/contracts`, `gateway`, `web` | AD-9 |

## Explicitly deferred decisions

| Deferred | Owner | Revisit when |
|---|---|---|
| Moving `_bmad-output` into `master`, including the BMad output folder setting | E01 | `master` is created |
| Checking that Claude Code loads `../master` rules from a service repository | E01 | First story |
| How a service's settings run hook scripts in `master` | E02 | That epic is refined |
| Formatter and linter choice | E01 | First service is created |
| Authorization mechanism in `gateway` | No epic yet | First protected endpoint |
| Service domain detail and data model | The epic that builds it | That epic is refined |
| Where scheduled jobs run | E05 | E05 is refined |
| React rules for `web` | E07 | `web` is created |
| Kafka | No epic yet | A first event-driven use is named |

## Open questions

- What lets a low-tier change merge without a human, given one machine account and AD-2's required approval? Owner: architect. Needed by E04.
- Do Claude Code hooks expose context-usage signals? Unverified. Owner: architect. Needed by E02.
- Is the pitfall checklist per repository or shared? Owner: user. Needed by E04.
- What mutation score applies per tier? Owner: user. Needed by E05.
- What evidence makes the model router autonomous? Owner: user. Needed by E06.
- One agent across repositories, or one per repository? Owner: user. Needed by E07.
