---
name: calm-debug
description: >-
  Use when investigating a non-trivial bug, when a previous fix caused a
  regression, or when an issue repeats across multiple failed attempts. Enforces
  root-cause analysis and minimal, verified fixes.
---

# Calm Debug

Stop reactive patching. Diagnose first, isolate the fix, and verify against the
original requirements.

## Steps

1. **Freeze edits**: Do not modify code yet.
2. **Explain current state and root cause**:
   - State what happened, why the current approach or code behaves this way,
     what assumptions were made, and what limitations exist.
   - Trace the root cause with concrete evidence (logs, stack trace, or code
     path) and note possible alternatives.
3. **Recovery protocol (when the bug repeated)**:
   - Explain specifically why previous fix attempts failed.
   - Narrow the scope to the exact failing behavior.
   - Preserve all unaffected functionality and avoid unrelated refactors.
4. **Apply minimal fix and verify**:
   - Implement the smallest change that fixes the root cause.
   - Re-run reproduction steps and relevant checks against the original
     requirements before reporting completion.
5. **Fresh perspective escape hatch**:
   - If two focused attempts still miss the mark, summarize findings cleanly and
     hand off the investigation to a fresh agent or new session.
