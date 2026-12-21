---
name: handoff
description: >-
  Use before ending a long session, switching agents, or pausing multi-step work
  so the next agent can resume immediately without losing context.
---

# Handoff

Create a concise, complete handoff document that lets a fresh agent resume work
without re-discovering context.

## Required Sections

1. **Goal & Current Progress**: What is being built or fixed, what is done, and
   what is in progress.
2. **Architecture & Key Decisions**: Important design choices and the reasons
   behind them so the next agent does not undo them.
3. **Modified Files**: Repo-relative paths of created, edited, or deleted files
   with a one-line note per file.
4. **Attempted Solutions & Findings**: Approaches tried that failed or hit dead
   ends, with the reason, so they are not repeated.
5. **Unresolved Issues & Risks**: Open bugs, failing checks, blockers, or
   unverified areas.
6. **Prioritized Next Steps**: Ordered checklist starting with the exact next
   action and verification command to run.

## Rules

- Include exact commands, branch names, and file paths.
- Exclude secrets, tokens, or raw `.env` values.
- Keep it scannable; link to files instead of pasting large code blocks.
