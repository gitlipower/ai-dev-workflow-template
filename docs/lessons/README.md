# Lessons & Cross-Session Memory (`docs/lessons/`)

This directory serves as the zero-dependency persistent memory baseline across AI sessions. Log recurring pitfalls, root causes, architectural decisions, and **unrelated issues discovered during tasks** (instead of fixing them inline).

If an external memory MCP (such as `ai-memory`) is available in the environment, sync or query it alongside this directory.

## Entry Template

```markdown
## [YYYY-MM-DD] <Short Title>
- **Context / Trigger:** <which feature or ticket surfaced this>
- **Root Cause / Observation:** <concise technical facts>
- **Rule / Mitigation:** <what to check or avoid next time>
- **Follow-up:** <None | Ticket created: ...>
```
