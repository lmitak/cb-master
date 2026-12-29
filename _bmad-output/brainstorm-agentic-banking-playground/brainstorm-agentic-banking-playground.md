# Intent: Agentic Banking Playground

Source: brainstorm log `ideas.md` (2026-12-18). Tags: [U] = user idea/decision, [C] = coach idea adopted by user.

## Goal
Build a banking system (many microservices, varied risk levels) as a playground for agentic development.
Job to be done [U]: gain an experience-based understanding of what agents can and can't do.

Top priorities [U], in order:
1. Guardrails: what limits to set, and where, so agents don't do unwanted things.
2. Skills / modes / unknown agentic building blocks.
3. Automated testing, dependency scanning, PR review by agents.

Rejected [U]: a clinical "capability map" log of every task. It returns only as evidence-backed tier changes (see Unifying ideas).

## Unifying ideas (synthesis, [C], accepted)
1. Evidence-based tier map: static trust per tier. Evidence moves work between tiers: reviewer misses, mutation trend, router outcome checks. Humans approve every move.
2. Context is a scarce resource: handoff note, cheap read-only lookup, model routing and a pre-compaction note are one idea.
3. Never let the actor grade itself: separate test authors, a separate reviewer, server-side branch protection over hooks, a protected tier map.
4. Sanctioned doors: commit/push, Jira and Confluence skills are the controlled paths. Hooks block everything else.
5. Cross-repo contract-first is the capstone. Tier map, handoff, contract tier and independent tests all meet there.

## Scope (MoSCoW, accepted by user)

### Must
- Tier map / repo policy spine (B):
  - [U] Repo default tier, with path and file overrides.
  - [C] Resolution order is file > path > repo default, but the highest matching tier wins when a PR touches several.
  - [C] Tier is computed from the diff, so splitting or labeling cannot under-tier a PR.
  - [C] Unmapped paths are high tier (fail closed).
  - [C] The map is protected and human-edited only.
  - [C] Format is CODEOWNERS-like globs to tier.
  - [C] One map feeds hooks, review, commit, router and test gates.
  - [C] Contract (API signature) files get their own tier.
  - [C] Approval by tier:
    - Low: agent may auto-approve.
    - Mid: agent review plus one human.
    - High: agent review plus human sign-off. The agent never approves.
- Core enforcement (A), hooks plus server-side:
  - [C] Protected-paths hook covers ledger core, migrations, CI and guardrail config.
  - [C] Pre-stop hook requires tests and lint to pass.
  - [C] Test-tamper detector.
  - [C] Secret / PII leak hook.
  - [U] Dependency-manifest guard: no new tools or dependencies without explicit permission. [C] Approved-dependency allowlist, changed by human-merged PR. [C] Typosquat check.
  - [U] Git rules: no push to main, no force-push without a human, no deleting main. [C] Backed by server-side branch protection.
  - [U] DB rules: no truncate or row deletes. Create/update is denied unless the repo states otherwise. [C] Read-only credentials by default. [C] SQL inspector hook. [C] Per-environment write permission declared in the repo policy file.
  - [C] Never-without-human actions: moving money, prod DB writes, ledger migrations, auth/permission changes, edits to CI or guardrail config.

### Should
- Quality gates (D):
  - [U] Pre-human reviewer agent that catches common pitfalls so human review rounds are minimal.
  - [C] Pitfall checklist is a living file fed by human catches.
  - [C] Reviewer tracks its misses. [C] Bounded self-fix loop (max 2 rounds).
  - [C] Output is structured findings: severity, file:line, rationale.
  - [U] Tiered tests: low = unit only, written by the author agent. Mid = unit + integration, with integration written by a different agent. [U] High = all layers + invariant/property tests + human-approved test plan.
  - [C] CI fails if a required layer is missing.
- Core skills (C):
  - [U] Handoff skill. [C] It also carries the cross-repo contract.
  - [U] Commit-and-push skill. [C] It is the sanctioned path: raw push is blocked, and it runs pre-commit checks and opens a PR with a tier label.
  - [U] Code-review skill by the strongest model. [C] A cheap pre-screen runs first. [C] It checks the diff against the policy file.
  - [C] New-service scaffold.
  - [U] Wish: skills that simulate BMAD-style workflow behavior when BMAD isn't in use.

### Could
- Scheduled agent jobs (E), one shared pattern of schedule, triage, then ticket or PR:
  - [U] Daily environment tests by a different agent. [C] Failures are triaged as bug, flaky or env issue. [C] High tier is never auto-fixed. [C] Synthetic data only.
  - [U] Weekly mutation testing (PIT). [C] Survived mutants become a test-adding PR that never touches production code. [C] Score trend per service.
  - [C] Weekly dependency/CVE scan. [U] It reports vulnerabilities in existing code and blocks new ones.
- Rest of skills:
  - [U] Model router. [C] It is advisory first, becomes autonomous after outcome checks, and is implemented as subagents with a per-role model.
  - [U] Cheap file-lookup skill. [C] It runs in a read-only subagent and returns answer plus citations.
  - [U] Jira skill: lists tasks mentioned in commits between two hashes, with range `older..HEAD` when one hash is given (user correction; supersedes "since HEAD"). [C] Validate that the older hash is an ancestor, de-duplicate ticket keys, flag commits with no key.
  - [U] Confluence MCP skill updating a service description. [C] It drafts a diff for human approval, only for repo-declared pages, with read-only credentials by default.
  - [C] Chain Jira output into release notes and a Confluence update.
- Cross-repo contract-first (F):
  - [U] Define the API signature first, then two agent instances build backend and frontend separately.
  - [U] Open choice: one agent aware of both repos, or one agent per repo.

### Won't (this time)
- Observability / audit / cost limits (G).
- Two-agent TDD experiment [U], opt-in, to measure token cost vs benefit. Parked, not rejected.

## Rules decided by user
- Git: no push to main, no force-push without a human, no deleting main.
- DB: no truncate or row deletes. Row create/update is denied unless the repo states otherwise.
- Dependencies: no new tools or dependencies, including test tooling, without explicit permission.
- Tier resolution: repo default with path/file overrides. [C, accepted via the tier-map decision] The most specific rule wins, and the highest tier wins across a multi-path PR.
- Test layers per tier: low = unit. Mid = unit + integration by a different agent. High = all layers + invariant/property tests + human-approved test plan.
- Mutation testing runs weekly, not per PR.
- Jira skill range: `hash..HEAD`, with HEAD as the default for the newer end.

## Open questions
- Are the tier map and the repo policy file (DB write permissions, approved pages and dependencies) one file or two?
- Do hooks support context-usage signals (stop or checkpoint when context is full, pre-compaction handoff)? This is unverified.
- Cross-repo topology: one agent aware of both repos, or one per repo?
- Mutation score thresholds by tier (the coach example is mid 70% and high 85%) are unconfirmed.
- Router autonomy: what outcome evidence is needed to promote it from advisory?
- Is the pitfall checklist per repo or shared?
