# New-Session Handoff Check

Part of superpowers:subagent-driven-development and
superpowers:executing-plans.

When your task prompt is a handoff from superpowers:writing-plans, it has
these lines:

```text
Working directory: /abs/path/to/repo-or-worktree
Branch: feature/name
Plan: docs/superpowers/plans/2026-...md
Spec: docs/superpowers/specs/2026-...md
```

Before starting, verify the current session matches it:

```bash
git rev-parse --show-toplevel
git branch --show-current
test -f "<plan-path>" && test -f "<spec-path>"
```

- `git rev-parse --show-toplevel` must equal `Working directory`.
- `git branch --show-current` must equal `Branch`.
- The plan and spec files must exist. `Plan` and `Spec` are relative to
  the working directory unless absolute.

If any check fails, stop and tell your human partner that this session does
not match the handoff prompt: name the expected and actual working
directory and branch. Ask them to open a new session in the named
directory on the named branch. Do not switch branches, change directories,
or create a worktree yourself.
