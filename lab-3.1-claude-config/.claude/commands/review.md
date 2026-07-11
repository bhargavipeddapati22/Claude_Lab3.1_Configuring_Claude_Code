---
description: Review current changes against the team checklist
allowed-tools: Bash(git diff:*), Bash(git status:*), Read, Grep
argument-hint: "[optional path or scope to focus on]"
---

Review the current uncommitted changes (focus: $ARGUMENTS) against the NorthPeak
checklist. Run `git diff` to see what changed, then report findings grouped by
severity (blocker / suggestion / nit).

Check for:
1. **Correctness** — does the logic do what the function/docstring claims?
2. **Tests** — is every behaviour change covered by a test in `src/tests/`?
   Flag any new public function without a test.
3. **Input validation** — are bad inputs rejected with a clear `ValueError`?
4. **Style** — type hints and a one-line docstring on public functions; no
   dead code; consistent rounding of money at the boundaries.
5. **reword** —  reword a check.

End with a one-line verdict: "Ready to commit" or "Needs changes: <count>".
Do not edit files — this command only reports.