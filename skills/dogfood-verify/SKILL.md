---
name: dogfood-verify
description: >-
  Use after implementing or modifying a UI or end-to-end feature to test the
  running application like a real user via browser or computer-use tools, fix
  discovered issues, and re-verify the same journeys.
---

# Dogfood Verify

A passing build does not prove the product works. Exercise the real app before
calling a task done.

## Steps

1. **Prepare critical user journeys**:
   - List the main user flows affected by the change, including happy paths,
     validation errors, empty states, and edge cases.
2. **Interact as a real user**:
   - Open the running application using the available browser or computer-use
     tool.
   - Walk through every journey step by step. Check layout, responsiveness,
     console errors, network errors, and usability friction.
3. **Log and fix findings**:
   - Record concrete bugs and UX issues with exact reproduction steps.
   - Implement focused fixes for each verified issue.
4. **Re-run the same workflows**:
   - Repeat the full journeys from start to finish after fixing to confirm no
     regressions were introduced.
5. **Report clearly**:
   - Summarize tested journeys, issues found and fixed, and any remaining gaps
     that could not be verified automatically.
