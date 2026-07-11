# Lab 3.1: Exercises

**Module 3 - Configuring & Customizing Claude Code**

Configuring Claude Code: CLAUDE.md Hierarchy, Commands & Skills

Scenario: Setting Up Claude Code for the NorthPeak Pricing Service

---

## Environment Setup

![alt text](images/Lab3.1_env.png)


## Exercise 1: CLAUDE.md Hierarchy and `@import` (S1)

**Task:** Confirm Claude already knows the imported rules, then add a user-level rule and watch it layer on top of the project rules.

### Step 1 — Read the root memory and its imports

Opened `CLAUDE.md`, then open the two files it imports, `.claude/rules/style.md` and `.claude/rules/testing.md`. Noticed the root file stays short — it is a table of contents that wires modules together:
```
@.claude/rules/style.md
@.claude/rules/testing.md
```

### Step 2 — Ask Claude about a rule it never had to open

> **Prompt:** What are this project's testing rules?

**Expected:** Claude answers from `testing.md` (tests for every behaviour change, sentence-style names, cover the boundary and both sides, `pytest -q` must pass) without you opening the file — because memory was loaded at startup.

**Result:** 

![alt text](images/Lab3.1_ex1_step2.png)


### Step 3 — Add a user-level rule and see the layering

Created your user-level memory `~/.claude/CLAUDE.md` (it applies to every project) with one rule:
```
- Always explain a change in one sentence before editing files.
```
**Result:**

![alt text](images/Lab3.1_ex1_step3.png)

Because user-level memory loads only when Claude Code starts, **restart your Claude Code session** after creating this file so the new rule is picked up. Then ask Claude to make a small edit:

> **Prompt:** Add a loyalty_points helper to src/northpeak/pricing.py.

Watch it follow all three levels: explain first (user rule), keep the function pure and validate inputs (`style.md`), and add a test (`testing.md`).

**Result:**

![alt text](images/Lab3.1_ex1_step3_1.png)

**Verified**
- [Yes] `CLAUDE.md` stays short and `@import`s `style.md` and `testing.md`.
- [Yes] The testing-rules question is answered from the imported file without opening it.
- [Yes] The user-level rule visibly layers on top — Claude explains before editing (user) while still adding a test (project).

### Reflection
**1. Why keep rules in small `@import`ed files instead of pasting everything into one big `CLAUDE.md` — what do you gain in maintenance and reuse?**

***Answer***

- Easier to maintain and update
- Reusable across projects
- Better organization
- Fewer merge conflicts
- Scales as the project grows

**2. Claude answered the testing-rules question without opening `testing.md`. What does that tell you about when project memory is loaded, and why does that matter for every later request?**

***Answer***

It means project memory (including @imported files) is loaded at the start of the session, so those rules are available for all later requests.

**3. A user-level `~/.claude/CLAUDE.md` rule and a project rule could conflict. How does the hierarchy resolve that, and when would you put a rule at the user level vs. the project level?**

***Answer***

- Project-level rules override user-level rules because they are more specific.
- User-level: Personal preferences that apply everywhere.
- Project-level: Repository-specific standards and workflows.

---

## Exercise 2: Slash Commands (S2)

**Task:** Inspect both command files, run them, and edit the review checklist so the command fits your team.

### Step 1 — Read the command files

Open `.claude/commands/test.md` and `.claude/commands/review.md`. In `review.md`, note the read-only `allowed-tools` and the `$ARGUMENTS` placeholder — the command can look but not edit.

### Step 2 — Run `/test`

> **Prompt:** /test

**Expected:** Claude runs `python -m pytest -q` and reports `4 passed`. (If something failed, the command would name the failing tests and explain the likely cause — without changing code.)

**Result**

![alt text](images/Lab3.1_ex2_step2.png)

![alt text](images/Lab3.1_ex2_step2_1.png)

### Step 3 — Make a change, then run `/review`

Make a small change to `src/northpeak/pricing.py` — for example add a new public function `gift_wrap_fee` without a test — then run:

```python
def gift_wrap_fee() -> float:
    """Return the standard gift wrap fee."""
    return 4.99
```

> **Prompt:** /review pricing.py

**Expected:** Claude runs `git diff`, applies the four-point checklist, and groups findings as blocker / suggestion / nit — flagging the missing test (`testing.md`) and the missing type hint/docstring (`style.md`) — ending with a verdict like `Needs changes: 3`. The `pricing.py` argument arrives as `$ARGUMENTS`.

![alt text](images/Lab3.1_ex2_step3.png)

### Step 4 — Make the command your own

Open `review.md` and edit the checklist (add a rule, reword a check). Re-run `/review` and confirm your change takes effect. Because the file is in the repo, your whole team gets the updated checklist.

![alt text](images/Lab3.1_ex2_step4.png)

**Verified**
- [PASS] `/test` reports the pass/fail count from a real pytest run.
- [Yes] `/review` reads the diff and returns findings grouped blocker/suggestion/nit, ending in a one-line verdict.
- [Yes] `/review` never edits files (its `allowed-tools` are read-only).
- [Yes] The command name matches the filename exactly.

### Reflection
**1. The `/review` command lists read-only `allowed-tools` and says "do not edit files." Why scope a command's tools so tightly — what does least privilege buy you here?**

***Answer***

Following least privilege prevents accidental changes, improves safety, and keeps the command focused on code review only.

**2. `/test` and `/review` are just Markdown files in the repo. What do you gain by checking them in versus each person typing the prompt by hand every time?**

***Answer***

They provide consistent, version-controlled, and reusable prompts so everyone uses the same workflow.

**3. What is `$ARGUMENTS` for in `review.md`, and how does it let one command serve many situations?**s

***Answer***

$ARGUMENTS is a placeholder for user input, allowing the same command to work for different files, branches, PRs, or review requests.

---

## Exercise 3: Skills (S2)

**Task:** Read the skill, then trigger it with a plain-language request and check the entry it writes.

### Step 1 — Read the SKILL.md

Open `.claude/skills/changelog/SKILL.md`. Note the frontmatter `name` and `description` (the trigger), then the numbered steps and the output format. The description names concrete triggers like "update the changelog" and "release notes."

### Step 2 — Make a change to summarize

**Expected:** Make (or keep) a small change — e.g. the `gift_wrap_fee` helper from Exercise 2, or a one-line fix. The skill summarizes what changed, so it needs something in the diff.

Applied the below change to the file at the location lab-3.1-claude-config/src/northpeak/pricing.py

```python
def gift_wrap_fee() -> float:
    """Return the standard gift wrap fee."""
    return 4.99
```

### Step 3 — Trigger the skill by description

Ask in plain language — **do not name the skill**:

> **Prompt:** Update the changelog for this change.

**Expected:** Claude recognizes the request matches the skill's description, follows its steps (look at `git diff`, group under Added/Changed/Fixed/Removed, write user-facing sentences), and prepends a `## [Unreleased]` entry to `CHANGELOG.md` (creating the file if needed).

![alt text](images/Lab3.1_ex3_step3.png)

A correct entry looks like:
```md
## [Unreleased]
### Added
- Optional gift-wrap fee helper for orders.
```

![alt text](images/Lab3.1_ex3_step3_1.png)

**Verified**
- [Yes] Asking "update the changelog" triggers the skill by description (you never name it).
- [Yes] The entry groups changes under Added/Changed/Fixed/Removed, each a short user-facing sentence.
- [Yes] The entry is prepended under `## [Unreleased]` in `CHANGELOG.md`.

### Reflection
**1. A skill is auto-invoked by its description; a slash command is called explicitly by name. When is each the right way to package a piece of work?**

***Answer***

- Skill: For tasks that should run automatically based on context.
- Slash command: For tasks the user explicitly invokes (e.g., /review).

**2. Why does the quality of the description field matter so much for a skill — what happens if it is too narrow, or too broad?**

***Answer***

It determines when the skill is auto-invoked.

- Too narrow: The skill may never trigger.
- Too broad: The skill may trigger unnecessarily.

**3. The `SKILL.md` bakes in judgment ("user-facing sentences," "skip formatting-only edits"). Why encode that in the skill rather than leaving it to each run — how does this connect to why rules live in `CLAUDE.md`?**

***Answer***

It ensures consistent, reusable behavior across runs, just as CLAUDE.md centralizes project rules instead of repeating them in every prompt.

---

### CLAUDE.md & `@import`
```
# CLAUDE.md (project memory, loaded automatically)
## How this file is organized
@.claude/rules/style.md      # inline another file here
@.claude/rules/testing.md

# Hierarchy (more specific wins on conflict):
# ~/.claude/CLAUDE.md   user level (every project)
# ./CLAUDE.md            project level
# @.claude/rules/*       imported modules
```

### Slash command anatomy
```
# file: .claude/commands/review.md -> command: /review
---
description: Review current changes against the checklist
allowed-tools: Bash(git diff:*), Bash(git status:*), Read, Grep   # least privilege
argument-hint: "[optional path or scope]"
---
Review the uncommitted changes (focus: $ARGUMENTS) ...
```

### Skill anatomy
```
# file: .claude/skills/changelog/SKILL.md
---
name: changelog-entry
description: >
  Use when the user wants to add a CHANGELOG entry, write release notes,
  or summarize a change.   # this is the trigger
---
# Steps ... (auto-invoked when a request matches the description)
```

### Config locations & precedence

| What | Where | How it's used |
|---|---|---|
| User memory | `~/.claude/CLAUDE.md` | Loaded for every project (lowest precedence). |
| Project memory | `./CLAUDE.md` | Loaded for this repo; can `@import` modules. |
| Rule modules | `.claude/rules/*.md` | Inlined into memory via `@import`. |
| Slash command | `.claude/commands/<name>.md` | Invoked explicitly as `/<name>`. |
| Skill | `.claude/skills/<name>/SKILL.md` | Auto-invoked when a request matches its description. |

### File inventory

| File | Section | Purpose |
|---|---|---|
| `CLAUDE.md` | S1 | Root project memory; `@import`s the rule modules. |
| `.claude/rules/style.md`, `testing.md` | S1 | Modular style and testing rules, imported into memory. |
| `.claude/commands/test.md`, `review.md` | S2 | The `/test` and `/review` slash commands. |
| `.claude/skills/changelog/SKILL.md` | S2 | The changelog-entry skill (auto-invoked by description). |
| `src/northpeak/`, `src/tests/` | all | The pricing code and its green pytest suite. |


