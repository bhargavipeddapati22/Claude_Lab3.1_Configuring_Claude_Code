---
name: changelog-entry
description: >
  Use when the user wants to add or draft a CHANGELOG entry, write release notes,
  or summarize what changed for a version bump. Produces a Keep-a-Changelog style
  entry from the current git changes.
---

# Changelog entry skill

A small, repeatable workflow for turning code changes into a clean changelog
entry. Use it whenever someone asks to "update the changelog", "write release
notes", or "summarize this change for the changelog".

## Steps

1. Look at what changed: run `git diff` (and `git log -n 5 --oneline` for recent
   context). If nothing is staged, use the working-tree diff.
2. Group the changes under these headings, omitting any that are empty:
   - **Added** — new features or public functions
   - **Changed** — behaviour changes to existing features
   - **Fixed** — bug fixes
   - **Removed** — deleted features
3. Write each item as one short, user-facing sentence (what changed and why it
   matters), not an implementation detail.
4. Prepend the entry to `CHANGELOG.md` under a new `## [Unreleased]` section
   (create the file with a standard header if it doesn't exist).

## Format

```
## [Unreleased]

### Added
- <one short, user-facing sentence per new capability>

### Fixed
- <one short, user-facing sentence per bug fix>
```

Keep it concise. One entry per meaningful change; skip noise like formatting-only
edits.