---
name: spec-clarify
description: >-
  Use before implementing a new feature or when requirements are vague,
  underspecified, or described in non-technical terms. Translates desired
  outcomes into precise technical requirements and confirms alignment before
  writing code.
---

# Spec Clarify

Prevent wasted implementation work by locking down requirements and technical
terminology before touching code.

## Steps

1. **Translate into technical terms**: Map the user's plain-language description
   to standard technical concepts, architecture patterns, and domain terms.
2. **Restate requirements**: Summarize the goal, expected behavior, and
   non-goals in your own words.
3. **Surface gaps**: List ambiguities, implicit assumptions, edge cases, and
   constraints (performance, compatibility, security, scope).
4. **Ask targeted questions**: Ask only the minimum questions needed to resolve
   decisions that change scope or public behavior. Offer a recommended default
   for each question.
5. **Confirm before coding**: Wait for explicit alignment before editing files
   when any high-impact ambiguity remains.
