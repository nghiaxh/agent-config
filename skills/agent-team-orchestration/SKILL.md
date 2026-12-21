---
name: agent-team-orchestration
description: >-
  Use when coordinating multiple agents, running parallel research to compare
  trade-offs, or planning how to split complex work across subagents without
  wasting tokens or creating edit conflicts.
---

# Agent Team Orchestration

Coordinate specialized agents only when parallelism or independent perspectives
beat single-agent execution.

## Steps

1. **Assess task complexity and reasoning budget**:
   - Use minimal reasoning for straightforward edits, renames, or mechanical
     updates.
   - Reserve deeper reasoning for architecture, security, critical trade-offs,
     and complex debugging.
2. **Analyze dependencies before spawning agents**:
   - Build a quick dependency list of subtasks and touched files.
   - Run independent subtasks in parallel; run dependent subtasks or tasks that
     edit the same files sequentially.
   - Skip multi-agent setup if coordination overhead exceeds the time saved.
3. **Assign distinct roles**:
   - Give each agent a clear name, role, responsibility, and boundary (e.g.,
     Architect, Implementer, Reviewer, Verifier).
   - Delegate each subtask to the agent whose scope matches it. Never have the
     same agent implement and blindly rubber-stamp its own work.
4. **Parallel research for hard decisions**:
   - For high-impact technical choices, have multiple agents independently
     research different options.
   - Compare trade-offs across complexity, performance, maintenance cost, and
     fit with the current stack.
   - Synthesize a clear recommendation with sensible defaults.
