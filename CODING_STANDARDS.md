# Coding Standards (Production Baseline Template)

> **Usage:** Drop this file into the target repository root and fill in the **Project Commands** section. `code-review` (`Standards` axis) automatically reads this file and lets these rules override generic heuristics.

## 1. Project Commands (Fill in per repository)

- **Install:** `<e.g. npm ci / pnpm install / uv sync>`
- **Lint:** `<e.g. npm run lint / ruff check .>`
- **Typecheck:** `<e.g. npm run typecheck / mypy .>`
- **Test:** `<e.g. npm test / pytest>`
- **Build:** `<e.g. npm run build>`
- **Dev Server / Staging URL:** `<e.g. npm run dev -> http://localhost:3000>`

## 2. Correctness, Error Handling & Boundaries

- **Fail Loudly at Boundaries:** Validate external inputs (API payloads, CLI args, env vars, DB results) at module boundaries; never swallow exceptions silently (`catch {}` without logging or rethrowing).
- **Explicit Error Context:** Include actionable context in error messages/logs without leaking secrets, tokens, or PII.
- **Keep Functions Focused:** Prefer shallow nesting, early returns, and single-responsibility helpers over deeply nested conditionals or duplicated logic.
- **No Speculative Abstractions:** Do not add unused parameters, feature flags, or wrapper layers for hypothetical future needs.

## 3. Security & Data Hygiene

- **No Hardcoded Secrets:** Credentials, API keys, and tokens must come from environment variables or a secrets manager.
- **Authorization First:** Enforce authentication/authorization checks on server-side endpoints and data mutations—never rely solely on UI hiding.
- **Parameterized Queries:** Always use parameterized queries or ORM bindings; never concatenate user input into SQL, shell commands, or HTML.

## 4. Testing & Change Discipline

- **Test Observable Behavior:** Assert public interfaces, outputs, and side effects rather than private implementation details.
- **Minimal Complete Diffs:** Keep changes scoped to the active ticket; log unrelated issues in `docs/lessons/` instead of fixing them inline.
- **Comment the Why:** Preserve existing docstrings/comments; add comments only for non-obvious invariants or trade-offs.
