---
name: code-quality
description: >-
  Use when writing, reviewing, or refactoring code to enforce clarity, strict
  error handling, explicit invariants, and clean diffs.
---

# Code Quality

Write code that a new reader can verify quickly and modify safely.

## 1. Core Standards

- **Simple control flow**: Use flat, direct branches. Return early to avoid deep nesting.
- **Explicit invariants**: Validate untrusted inputs at module boundaries. State preconditions in types or assertions.
- **Strict error handling**: Never swallow errors silently. Include the failing input and context when raising or logging an error.
- **Precise naming**: Use one consistent term per concept. Name booleans and functions after their exact outcome.
- **Useful comments**: State *why* a decision exists and note non-obvious invariants. Never restate what the code already shows.
- **Focused tests**: Test public behavior and boundary conditions. Avoid tests tied to private helpers or internal mock call counts.
- <!-- TODO: Add language-specific rules (Python, TypeScript, Go, etc.) -->

## 2. Pre-Commit Checklist

- [ ] Remove dead code, unused variables, and speculative abstractions.
- [ ] Verify every error path handles or propagates the failure with context.
- [ ] Cover boundary cases and core invariants with deterministic tests.
- [ ] Keep the diff minimal and scoped to one task.
