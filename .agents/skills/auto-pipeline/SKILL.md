---
name: auto-pipeline
description: End-to-end single-task execution pipeline with risk-based routing (Full/Fast Track), targeted verification, dual independent read-only subagent review (with 3-round circuit breaker), automated acceptance, and explicit human authorization gates.
---

# Auto Pipeline (End-to-End Delivery Workflow)

Execute a single task or feature from intake to verified delivery while preserving strict quality, minimalism, and human-in-the-loop safety gates.

## 1. Risk Triage & Track Selection

Before writing code, classify the task:

- **Full Track** (default for new features, cross-module changes, API/Schema/contract edits, auth/permissions, data migrations, or >3 files):
  1. `grill-me` $\rightarrow$ resolve ambiguities in rounds.
  2. `to-spec` $\rightarrow$ write `docs/specs/<feature-name>.md` (**Human Gate 1: wait for Spec Freeze confirmation**).
  3. `to-tickets` $\rightarrow$ write `docs/tickets/<feature-name>.md` with vertical slices and blocking edges.
  4. Execute one ticket at a time (or frontier tickets in parallel if isolated).
  5. Targeted Verification $\rightarrow$ Dual Subagent Review $\rightarrow$ Automated Acceptance $\rightarrow$ Delivery Report $\rightarrow$ **Human Gate 2**.

- **Fast Track** (only for localized, low-risk fixes such as copy/CSS tweaks or an isolated single-function bug):
  1. Minimal investigation + check `docs/lessons/` for prior pitfalls.
  2. Minimal complete fix + targeted test.
  3. Single Independent Subagent Review (max 3 fix rounds).
  4. Automated Acceptance (if UI/API) $\rightarrow$ Delivery Report $\rightarrow$ **Human Gate 2**.
  - **Auto-Escalation Rule:** If investigation reveals API/Schema contract changes, auth/permission logic, data migration, or >3 affected files, stop Fast Track immediately and escalate to **Full Track**.

## 2. Implementation & Targeted Verification Rules

- **Minimal Complete Change:** Implement only what the current ticket requires. Do not refactor unrelated code or add speculative abstractions.
- **Defect Isolation:** Log unrelated bugs or tech debt in `docs/lessons/README.md` (or a new ticket); do not fix them inline. Any regression introduced by your change must be fixed immediately.
- **Spec Sync:** If implementation forces an interface or architectural deviation, update `docs/specs/<feature-name>.md` to keep it authoritative.
- **Targeted Verification:** Run the relevant unit tests, integration tests, linter, typechecker, and build commands. Record exact exit codes and outputs. Never mark `[x]` without observed passing evidence.

## 3. Dual Independent Subagent Review Protocol (`code-review` + Auto-Fix)

Once targeted verification passes, execute the **two-axis independent review** defined in `.agents/skills/code-review/SKILL.md` (`Standards` + `Spec`), adapted for automated pipeline execution:

- **Diff Scope Resolution:**
  - If a Git repository and fixed-point ref (e.g., `main` or pre-task `HEAD`) exist, anchor the diff with `git diff <fixed-point>...HEAD` (plus uncommitted working-tree changes if any).
  - If the workspace has no Git history yet, pass the explicit list of changed/created files directly.

Dispatch **two isolated `research` (read-only) subagents in parallel** with fresh context windows:

### Reviewer A — Spec & Edge-Case Axis
- Inherit `code-review` **Spec Axis** (missing/partial requirements, unrequested scope creep, wrong implementation vs. `docs/specs/<feature-name>.md` & `docs/tickets/<feature-name>.md`) **plus** boundary conditions, error/failure paths, and backward compatibility.
- Output strictly starting with `VERDICT: PASS` or `VERDICT: BLOCKER` with concrete file/line findings (do not blend scores with Reviewer B).

### Reviewer B — Standards, Security & Minimalism Axis
- Inherit `code-review` **Standards Axis** (`AGENTS.md`, `CODING_STANDARDS.md`/`CONTRIBUTING.md`, and the Fowler Code Smells baseline, where documented repo standards override baseline smells) **plus** security/permission/validation checks, regression risk, and test adequacy.
- Output strictly starting with `VERDICT: PASS` or `VERDICT: BLOCKER` with concrete file/line findings (distinguish hard violations from judgement calls).

*(In Fast Track, a single combined read-only reviewer covering both axes is sufficient.)*

### Auto-Fix Loop & Circuit Breaker
1. If **both** reviewers return `VERDICT: PASS`, proceed to Section 4.
2. If **either** reviewer returns `VERDICT: BLOCKER`:
   - Fix only the reported blockers.
   - Re-run targeted verification tests.
   - Re-dispatch the failing reviewer(s) on the updated diff/affected scope.
3. **Circuit Breaker:** Maximum **3 auto-fix rounds**. If blockers remain after round 3, **halt immediately** and escalate to the user with the unresolved findings.

## 4. Automated Acceptance

- **Web / UI Tasks:** Start the local dev server (or target staging URL) and invoke the `browser` subagent (`Model: "flash"`) to test each UI acceptance criterion end-to-end and capture screenshot evidence.
- **Backend / CLI / Library Tasks:** Run integration or smoke test commands and capture exact exit codes and outputs.

## 5. Delivery Report & Human Gate 2

Present the following structured report and **stop without committing, pushing, or deploying**:

```markdown
## Delivery & Acceptance Report

- **Track:** Full Track / Fast Track
- **Changed Files:** <list>
- **Targeted Verification:** `<command>` -> <exact result>
- **Independent Review:**
  - Reviewer A: PASS / BLOCKER (rounds: N)
  - Reviewer B: PASS / BLOCKER (rounds: N)
- **Automated Acceptance:** <browser screenshot / smoke test result>
- **Logged Unrelated Issues (`docs/lessons/`):** <none or summary>

### Human Gate 2 — Authorization Required
Reply to authorize: `git commit`, `git push`, or deployment.
```

## 6. Fixed Trigger Prompt Template

Copy and paste when starting a new task session:

```text
按 auto-pipeline 执行：
- 任务/单号：<描述需求或粘贴任务内容>
- 轨道：<自动判定 / Full Track / Fast Track>
- 基准分支：<main / HEAD~1 / 无Git>
- 验收命令/地址：<留空则读取 CODING_STANDARDS.md 中的 Project Commands>
```
