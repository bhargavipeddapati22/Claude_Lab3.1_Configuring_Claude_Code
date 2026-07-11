---
description: Run the test suite and summarize failures
allowed-tools: Bash(python -m pytest:*), Read
---

Run `python -m pytest -q` from the project root.

- If everything passes, report the count and stop.
- If anything fails, show the failing test names, read the relevant source and
  test files, and explain the most likely cause for each failure in one or two
  sentences. Do not change code unless I ask you to.