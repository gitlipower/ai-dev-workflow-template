# Technical Specification: Production-Ready Automated AI Development Workflow

## Problem Statement

The current local workflow (`grill-me` $\rightarrow$ `to-spec` $\rightarrow$ `to-tickets` defined in `AGENTS.md`) provides strong upstream requirement clarification and vertical slicing, but stops before implementation, verification, independent code review, and acceptance. Without downstream quality gates, risk-based fast/full tracks, cross-session memory, and explicit commit/deploy authorization boundaries, the workflow cannot safely support production engineering or multi-session autonomous execution.

## Solution

Upgrade the local workflow into a portable, end-to-end, production-grade automated development pipeline that can be dropped into any repository. Driven by a single-task trigger, the workflow automatically executes:
1. **Risk Triage:** Routes tasks to either the **Full Track** (complex features, cross-module or contract changes) or **Fast Track** (low-risk, localized bug fixes or copy tweaks), with automatic escalation if hidden complexity is discovered.
2. **Upstream Planning (Full Track):** `grill-me` $\rightarrow$ `to-spec` (Human Gate 1: Spec Freeze) $\rightarrow$ `to-tickets`.
3. **Implementation & Targeted Verification:** Minimal complete changes per ticket, paired with targeted unit/integration/lint/build verification.
4. **Dual Independent Subagent Review:** Two isolated read-only subagents audit requirement fulfillment/edge cases and code quality/regression/security in parallel, with an automated fix-and-reverify loop (capped at 3 rounds).
5. **Automated Acceptance:** Runs `browser` subagent visual/functional verification (for Web/UI) or CLI/API smoke verification (for backend/libraries) and compiles a structured Delivery Report.
6. **Human Gate 2 (Commit / Push / Deploy):** Pauses for explicit user authorization before any `git commit`, `git push`, or deployment action.

## User Stories

1. As a developer, I want to trigger the workflow with a single task or feature request, so that the AI drives investigation, planning, coding, testing, review, and acceptance end-to-end.
2. As a developer, I want low-risk bug fixes to take a Fast Track without heavy ceremony, while high-risk changes automatically escalate to the Full Track, so that velocity and safety stay balanced.
3. As a tech lead, I want complex features to pause for my confirmation at Spec Freeze (`docs/specs/<feature>.md`), so that architectural direction is locked before coding begins.
4. As a developer, I want every ticket implementation constrained to minimal complete changes, so that AI does not introduce unrequested refactoring, speculative abstractions, or unrelated edits.
5. As a developer, I want unrelated issues discovered during work to be logged rather than fixed inline, so that blast radius stays controlled and diffs remain reviewable.
6. As a reviewer, I want two isolated read-only subagents to independently audit every non-trivial change for requirement gaps, edge cases, regressions, and security risks, so that blind spots from the coding session are caught automatically.
7. As a developer, I want auto-fix loops to trip a circuit breaker after 3 failed review rounds, so that the agent stops and asks for guidance instead of looping indefinitely.
8. As a developer, I want the workflow to work out of the box using local files (`docs/specs/`, `docs/tickets/`, `docs/lessons/`), while optionally leveraging external tools (`CodeGraph`, `ai-memory`, Jira/`ydx-task`) when present, so that it is portable across environments.
9. As a QA/developer, I want Web/UI tasks to be automatically verified via the built-in `browser` subagent (and backend/CLI tasks via smoke commands) with concrete evidence, so that acceptance is grounded in observed execution rather than claims.
10. As a production owner, I want the workflow to strictly halt and present a structured Delivery & Acceptance Report before any `git commit`, `git push`, or deployment, so that human authorization remains the final gate for production changes.

## Implementation Decisions

### 1. Pipeline Architecture & Risk-Based Dual Track
The workflow defines two execution tracks governed by `AGENTS.md` and supporting skill/prompt templates:
- **Full Track:**
  1. `grill-me` (structured ambiguity resolution)
  2. `to-spec` $\rightarrow$ `docs/specs/<feature-name>.md` (**Human Gate 1: Spec Freeze**)
  3. `to-tickets` $\rightarrow$ `docs/tickets/<feature-name>.md` (or per-ticket files when multi-agent/team parallelism is needed)
  4. Per-ticket Implementation + Targeted Tests & Build/Lint
  5. Dual Independent Subagent Review + Auto-Fix Loop (max 3 rounds)
  6. Automated Acceptance (`browser` subagent or CLI/API smoke check)
  7. Delivery Report $\rightarrow$ **Human Gate 2: Explicit Authorization for Commit / Push / Deploy**
- **Fast Track:**
  - Triggered only for localized, low-risk fixes (e.g., typo, CSS tweak, isolated single-function bug with clear reproduction).
  - Flow: Minimal Investigation $\rightarrow$ Minimal Fix + Targeted Test $\rightarrow$ Single Independent Subagent Review $\rightarrow$ Automated Acceptance (if UI/API) $\rightarrow$ Delivery Report $\rightarrow$ **Human Gate 2**.
  - **Auto-Escalation Rule:** If during Fast Track investigation the agent discovers schema/API contract changes, auth/permission logic, data migration, or >3 affected files, it must immediately abort Fast Track and escalate to Full Track.

### 2. Engineering Constraints (Anti-Bloat & Safety Rules)
Encoded directly into `AGENTS.md` and execution prompts:
- **Minimal Complete Change:** Implement only what the current ticket/task requires; do not refactor unrelated code or add unrequested features.
- **Defect Isolation:** Log unrelated bugs/tech debt into `docs/lessons/` or a follow-up ticket rather than fixing them inline; however, any regression introduced by the current change must be fixed immediately.
- **Evidence-Based Completion:** No acceptance criterion (`[x]`) may be marked complete without an observed passing test/command output or `browser` verification evidence.
- **No Unsolicited Commits/Deploys:** `git commit`, `git push`, and deployment scripts require explicit user approval per run.

### 3. Dual Independent Subagent Review Protocol
After implementation and targeted tests pass, the orchestrator dispatches two read-only subagents in parallel with fresh context (no coding-history bias):
- **Reviewer A (Requirements & Edge Cases):** Audits the diff against the Spec/Ticket acceptance criteria, boundary inputs, error/failure paths, and backward compatibility.
- **Reviewer B (Quality, Security & Minimalism):** Audits the diff for regression risks, security/permission issues, adherence to minimal-change rules, and test adequacy.
- **Resolution & Circuit Breaker:**
  - Any `BLOCKER` finding triggers an automatic fix by the main agent, followed by re-running targeted tests and re-reviewing the affected scope.
  - Maximum **3 auto-fix rounds**. If blockers persist after round 3, execution halts and escalates to the user with full context.

### 4. Portable Knowledge, Memory & Adapter Slots
- **Zero-Dependency Baseline:**
  - `docs/specs/<feature>.md`: Authoritative design & contract (must be updated if implementation alters interfaces).
  - `docs/tickets/<feature>.md`: Execution state & acceptance checklist.
  - `docs/lessons/<topic>.md`: Lightweight persistent memory for recurring pitfalls, root causes, and architectural decisions across sessions.
  - Native workspace search (`rg` / file tools) for code lookup.
- **Optional External Adapters:**
  - Task Source Adapter: Defaults to local `docs/tickets/`; can bind to `ydx-task` MCP, Jira, or GitHub Issues when configured.
  - Search/Memory Adapter: Uses `CodeGraph` or `ai-memory` MCP if available in the target environment, gracefully falling back to the local baseline otherwise.

### 5. Automated Acceptance & Delivery Report
- **Web/UI Projects:** Launch local dev server (or target staging URL) and delegate acceptance to the `browser` subagent against Ticket acceptance criteria, collecting host-verified observations and screenshots.
- **Backend/CLI/Library Projects:** Execute integration/smoke test scripts and capture exact command exit codes and output.
- **Delivery Report Format:** Standardized summary covering changed files, verification commands & outputs, Reviewer A/B verdicts, acceptance evidence, and explicit prompt awaiting `Commit / Push / Deploy` authorization.

### 6. Production Spec Extensions & Security Boundaries
- `to-spec` template extended with mandatory production sections (explicit `N/A` allowed when inapplicable): **Security & Permissions**, **Data Migration & Backward Compatibility**, and **Observability & Rollback**.
- Reconcile `AGENTS.md` with `.agents/skills/to-spec/SKILL.md` and `.agents/skills/to-tickets/SKILL.md` so local path conventions explicitly take precedence over `/setup-matt-pocock-skills` and `.scratch/` defaults.

## Testing Decisions

### Testing Seam
The workflow itself consists of declarative rules (`AGENTS.md`), skill/subagent definitions, and orchestration templates. Testing focuses on:
1. **Structural & Consistency Verification:** Confirming `AGENTS.md`, skill files, and templates have no conflicting instructions, broken references, or missing sections.
2. **Dry-Run / End-to-End Validation:** Executing a real sample task through the upgraded workflow (including targeted verification, dual subagent review, and `browser` acceptance) to verify every gate behaves as specified.

### What Makes a Good Test
- Verifies observable workflow artifacts (Spec created, Ticket checklist updated with evidence, Review verdicts recorded, Delivery Report generated, no unauthorized git commits executed).
- Does not rely on external paid platforms (Jira/Jenkins) being present for baseline operation.

## Security, Compatibility & Rollback

- **Security & Permissions:** Preserves all existing Zero-Trust skill installation rules (user authorization, no `-g`, static audit before execution) and adds mandatory pre-commit/pre-deploy human gates.
- **Backward Compatibility:** Existing `docs/specs/*` and `docs/tickets/*` remain valid; new `docs/lessons/` and review/acceptance templates are additive.
- **Rollback:** All workflow changes live in version-controlled Markdown/config files (`AGENTS.md`, `.agents/`, `docs/`), allowing instant `git revert` if needed.

## Out of Scope

1. Direct integration with a specific external ticketing platform (Jira, Redmine, Linear, or `ydx-task`) in this phase (deferred until a target platform is chosen).
2. Unattended background daemon polling of a remote task queue.
3. Provisioning external infrastructure such as Jenkins pipelines, `CodeGraph` servers, or `ai-memory` databases.

## Further Notes

- Once this Spec is approved (Human Gate 1), the next step is `to-tickets` to break the workflow implementation into vertical tracer-bullet tickets in `docs/tickets/automated-dev-workflow.md`.
