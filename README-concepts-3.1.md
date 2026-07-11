# Lab 3.1: Concepts

**Module 3 — Configuring & Customizing Claude Code**
Configuring Claude Code: CLAUDE.md Hierarchy, Commands & Skills
Scenario: Setting Up Claude Code for the NorthPeak Pricing Service

---

## Exercise 1 — CLAUDE.md Hierarchy and `@import` (S1)

`CLAUDE.md` is project memory Claude Code reads automatically when you work in the folder. Rather than one giant file, this team keeps small rule files in `.claude/rules/` and pulls them in with `@import`. Claude Code merges memory from several levels — user-level `~/.claude/CLAUDE.md` (every project), the project `CLAUDE.md`, and any `@import`ed modules — with the more specific level taking precedence on conflicts.

```
@.claude/rules/style.md
@.claude/rules/testing.md
```

**Why keep rules in small `@import`ed files instead of one giant `CLAUDE.md`?** The root file stays a short table of contents that wires modules together — easier to maintain, and each module can be edited (or reused) independently.

**Why does the layering matter?** Because memory is loaded once at startup, Claude answers a question about testing rules from `testing.md` without ever opening the file mid-conversation — that's what makes memory different from an ad hoc file read. Adding a rule at `~/.claude/CLAUDE.md` (user level) layers on top of the project's rules: on conflict, the more specific level wins, so a project rule generally overrides a personal preference, while a personal habit like "explain before editing" can still coexist alongside project rules that don't contradict it.

---

## Exercise 2 — Slash Commands (S2)

A custom slash command is just a Markdown file in `.claude/commands/` — the filename is the command name (so `test.md` becomes `/test`). YAML frontmatter configures it: `description` (shown in the menu), `allowed-tools` (the only tools it may use), and `argument-hint`. The token `$ARGUMENTS` injects whatever the user typed after the command.

**Why scope a command's `allowed-tools` so tightly?** `/review` lists read-only tools and explicitly says "do not edit files" — least privilege means a review command literally cannot change code while "reviewing" it, no matter what it's asked to do.

**Why check commands into the repo instead of each person typing the prompt by hand?** The command name matches the filename exactly, so `/test` and `/review` become shared, versioned, one-word actions — editing `review.md` updates the checklist for the whole team at once.

**What is `$ARGUMENTS` for?** It lets one command file serve many situations — `/review pricing.py` and `/review` (whole diff) are the same command, with `$ARGUMENTS` carrying whatever scope the user supplied.

---

## Exercise 3 — Skills (S2)

A skill is a folder with a `SKILL.md` whose frontmatter `description` tells Claude *when* to use it. Unlike a slash command, a skill is auto-invoked — Claude reaches for it when a request matches the description, so you never call it by name. This repo ships a changelog-entry skill that turns code changes into a Keep-a-Changelog entry.

**When is a skill the right package, versus a slash command?** A skill is for a multi-step workflow you want triggered by *intent* ("update the changelog," "write release notes") rather than by an explicit command name — the person doesn't need to know the skill exists, just describe what they want.

**Why does the description field matter so much?** Too narrow, and a real request ("summarize what changed for the release notes") won't match and the skill never fires. Too broad, and it fires when it shouldn't. The description is the entire trigger mechanism — there's no other way to invoke it.

**Why encode judgment ("user-facing sentences," "skip formatting-only edits") in the skill rather than leave it to each run?** Same reason rules live in `CLAUDE.md` instead of being re-explained each time: baking judgment into the packaged workflow makes the output consistent across people and repeatable, rather than depending on whoever happens to be typing the request that day.

---

## Common Mistakes

| Mistake | Why it matters and what to do instead |
|---|---|
| Pasting all rules into one huge `CLAUDE.md`. | Hard to maintain and easy to ignore. Keep rules small in `.claude/rules/` and `@import` them; edit the module, not the index. |
| Starting Claude Code from the wrong folder. | If you don't start from the project root, it won't find this `CLAUDE.md` or `.claude/`. Open the folder, then start Claude Code there. |
| Giving a command broad tools "just in case." | A review command with edit tools can change code while "reviewing." Scope `allowed-tools` to exactly what the command needs. |
| Naming a command file to mismatch the command. | The filename IS the command name. `review.md` is `/review`; renaming the file renames the command. |
| Vague skill description. | If the description doesn't name real triggers, the skill never fires (or fires wrongly). Describe concrete phrases that should invoke it. |

---

## Questions and Answers

**1. Where does project memory live, how does `@import` work, and what are the three levels of the memory hierarchy?**

***Answer***

- Project memory lives in the project's CLAUDE.md file.
- @import lets one CLAUDE.md include rules from another file, avoiding duplication.
- The three memory levels are:
    - User memory (global: ~/.claude/CLAUDE.md)
    - Project memory (repository CLAUDE.md)
    - Directory/path memory (nested CLAUDE.md files for specific folders)


**2. How is a slash command defined, and what determines its name? Name the three frontmatter fields used in this lab.**

***Answer***

- A slash command is defined as a Markdown file in the commands directory.
- Its filename determines the command name (e.g., review.md → /review).
- The three frontmatter fields used were:
    - description
    - allowed-tools
    - argument-hint


**3. Why scope a command's `allowed-tools`, and what does `$ARGUMENTS` do?**

***Answer***

- allowed-tools restricts the command to only the tools it needs, improving safety and predictability.
- $ARGUMENTS inserts the arguments supplied by the user when invoking the slash command.


**4. What makes a skill fire? How is that different from invoking a slash command?**

***Answer***

- A skill is triggered automatically when the user's request matches its description.
- A slash command runs only when the user explicitly invokes it (e.g., /review).

**5. Across all three, what is the common payoff of putting configuration in the repo?**

***Answer***

Repository-based configuration makes behavior consistent, version-controlled, shareable with the team, and automatically available to everyone working on the project.

---

## Config Locations & Precedence

| What | Where | How it's used |
|---|---|---|
| User memory | `~/.claude/CLAUDE.md` | Loaded for every project (lowest precedence). |
| Project memory | `./CLAUDE.md` | Loaded for this repo; can `@import` modules. |
| Rule modules | `.claude/rules/*.md` | Inlined into memory via `@import`. |
| Slash command | `.claude/commands/<name>.md` | Invoked explicitly as `/<name>`. |
| Skill | `.claude/skills/<name>/SKILL.md` | Auto-invoked when a request matches its description. |

---
