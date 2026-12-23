---
name: git-commit
description: >-
  Use when writing Git commit messages, splitting staged changes into logical
  commits, or reviewing commit history to follow Conventional Commits.
---

# Git Commit

Write short, consistent commit messages that follow this repository's Git
convention.

## Format

```text
<type>[optional scope]: <description>
```

- Lowercase type and description.
- Imperative mood (e.g. `add`, `fix`, `remove`, not `added` or `fixes`).
- No trailing period.
- Under 50 characters on the subject line.

## Allowed Types

- `feat`: new feature or user-facing behavior.
- `fix`: bug fix.
- `docs`: documentation only.
- `style`: formatting, whitespace, or lint-only changes with no logic change.
- `refactor`: code restructuring without changing behavior.
- `perf`: performance improvement.
- `test`: adding or updating tests.
- `ci`: CI/CD workflow or pipeline changes.
- `build`: build system or dependency changes.
- `chore`: maintenance tasks not covered above.
- `revert`: reverting a previous commit.

## Workflow

1. Run `git status` and `git diff --staged` (or `git diff` if nothing is staged).
2. Confirm no secrets, `.env` files, tokens, or unrelated changes are included.
3. Group changes so each commit contains one change type. Merge commits follow
   the same format.
4. Draft the subject line and verify it matches the rules above.
5. Add a short body only when the *why* is not obvious from the diff.
6. Only run `git commit` or `git push` when the user explicitly asks.

## Examples

- `feat(auth): add token refresh handler`
- `fix(api): handle empty search response`
- `docs: replace impeccable with ui-ux-pro-max`
- `refactor: simplify skill loader path`
- `chore: remove unused config template`
