---
name: dev-feedback-widget
description: >-
  Use when the user asks to add a development-only in-app feedback or bug
  report button to capture screenshots, app state, console logs, and recent user
  actions for faster agent debugging.
---

# Dev Feedback Widget

Build a lightweight, development-only feedback trigger that packages structured
debug context without leaking secrets.

## Requirements

1. **Development-only gate**:
   - Mount the widget only when the app runs in development mode (e.g.,
     `NODE_ENV === "development"` or `import.meta.env.DEV`).
   - Ensure production builds tree-shake or exclude it completely.
2. **Context capture on trigger**:
   - Capture the current viewport screenshot (or DOM snapshot if screenshot API
     is unavailable).
   - Capture relevant application state, current route/URL, and viewport size.
   - Buffer recent console errors/warnings and recent user actions (clicks,
     navigation, failed requests).
3. **Mandatory redaction**:
   - Strip or mask secrets before output: `Authorization` headers, cookies,
     tokens, API keys, passwords, and sensitive form fields.
4. **Structured output**:
   - Generate a copyable or downloadable Markdown/JSON bug report containing:
     summary, reproduction steps, environment info, redacted state, console
     logs, and screenshot reference.
5. **Verification**:
   - Confirm the widget renders in dev, produces a valid redacted report, and is
     absent in production build output.
