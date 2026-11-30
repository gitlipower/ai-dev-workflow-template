# Tickets: Production-Ready Automated AI Development Workflow

## Summary
This document breaks down the implementation of the Production-Ready Automated AI Development Workflow (`docs/specs/automated-dev-workflow.md`) into 4 vertical tracer-bullet slices in dependency order. All 4 tickets are completed and verified by dual independent read-only subagent reviews (`VERDICT: PASS`).

---

# 01: Core Dual-Track Rules, Anti-Bloat Constraints & Production Spec Template

**What to build:**
Upgrade `AGENTS.md` and `.agents/skills/to-spec/SKILL.md` (and align `.agents/skills/to-tickets/SKILL.md`) so the repository enforces risk-based routing (Full Track vs. Fast Track with auto-escalation), minimal-complete-change constraints, defect isolation, evidence-based `[x]` completion, Human Gate 1 (Spec Freeze) & Human Gate 2 (Commit/Push/Deploy authorization), local path precedence over `.scratch/` / `/setup-matt-pocock-skills`, and production NFR sections (`Security & Permissions`, `Data Migration & Backward Compatibility`, `Observability & Rollback`).

**Blocked by:** None (can start immediately)

**Status:** completed

### Acceptance Criteria
- [x] `AGENTS.md` defines Full Track and Fast Track with explicit auto-escalation triggers (schema/API contract, auth/permissions, data migration, or >3 files).
- [x] `AGENTS.md` enforces minimal complete changes, logging unrelated issues instead of inline fixes, fixing introduced regressions, evidence-based acceptance, and mandatory authorization before `git commit` / `git push` / deploy.
- [x] `AGENTS.md` explicitly states local `docs/specs/` and `docs/tickets/` precedence over Skill defaults and documents optional adapter slots (`ydx-task`, Jira, `CodeGraph`, `ai-memory`).
- [x] `.agents/skills/to-spec/SKILL.md` includes `Security & Permissions`, `Data Migration & Backward Compatibility`, and `Observability & Rollback` sections.
- [x] Existing `CORE_SKILLS`, `ENGINEERING_RULES` (Zero-Trust skill install), and `FIND_SKILLS` sections in `AGENTS.md` remain intact.

---

# 02: Dual Independent Subagent Review & Auto-Fix Orchestration Skill

**What to build:**
Create `.agents/skills/auto-pipeline/SKILL.md` to orchestrate end-to-end single-task execution: targeted verification, dispatching two isolated read-only review subagents in parallel (**Reviewer A**: requirements/edge cases/failure paths; **Reviewer B**: code quality/minimalism/regressions/security), parsing `PASS` / `BLOCKER` verdicts, and running an automated fix-and-reverify loop capped at 3 rounds with a circuit breaker.

**Blocked by:** 01: Core Dual-Track Rules, Anti-Bloat Constraints & Production Spec Template

**Status:** completed

### Acceptance Criteria
- [x] `.agents/skills/auto-pipeline/SKILL.md` defines the complete single-task execution state machine for both Full Track and Fast Track.
- [x] Defines isolated read-only prompt templates and structured `PASS` / `BLOCKER` output contracts for Reviewer A and Reviewer B.
- [x] Enforces the max 3-round auto-fix + targeted re-test + affected-scope re-review loop, halting with a user escalation report if blockers persist after round 3.

---

# 03: Lightweight Persistent Memory (`docs/lessons/`), Automated Acceptance & Delivery Report

**What to build:**
Initialize `docs/lessons/README.md` as the zero-dependency cross-session memory baseline for logging discovered pitfalls and unrelated issues, and add the Automated Acceptance (`browser` subagent for Web/UI, CLI/API smoke check for backend) plus the standardized Delivery & Acceptance Report template to `.agents/skills/auto-pipeline/SKILL.md`.

**Blocked by:** 02: Dual Independent Subagent Review & Auto-Fix Orchestration Skill

**Status:** completed

### Acceptance Criteria
- [x] `docs/lessons/README.md` exists with a concise template for recording unrelated bugs, root causes, and architectural lessons across sessions.
- [x] `.agents/skills/auto-pipeline/SKILL.md` specifies automated acceptance routing (`browser` subagent with screenshot evidence for Web/UI; smoke command exit codes/output for backend/CLI).
- [x] `.agents/skills/auto-pipeline/SKILL.md` includes the standardized Delivery & Acceptance Report template ending with an explicit Human Gate 2 authorization prompt for `Commit / Push / Deploy`.

---

# 04: Workflow Consistency Audit & End-to-End Dry-Run Verification

**What to build:**
Run an independent read-only subagent audit across `AGENTS.md`, `.agents/skills/*/SKILL.md`, `docs/specs/automated-dev-workflow.md`, `docs/tickets/automated-dev-workflow.md`, and `docs/lessons/README.md` to verify zero instruction conflicts, complete gate coverage, and clean portability, then finalize ticket statuses with observed evidence.

**Blocked by:** 03: Lightweight Persistent Memory (`docs/lessons/`), Automated Acceptance & Delivery Report

**Status:** completed

### Acceptance Criteria
- [x] Independent subagent audit confirms no conflicting path/tracker rules or missing production gates across `AGENTS.md` and `.agents/skills/`.
- [x] All tickets in `docs/tickets/automated-dev-workflow.md` updated with observed verification evidence.
