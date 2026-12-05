---
name: peer-review
description: >-
  Use when reviewing code, diffs, pull requests, or design proposals. Combines
  software-design, code-quality, precise-writing, and anti-ai-writing into one
  severity-ordered review.
---

# Peer Review

Review code by applying all four supporting skills in one pass:

1. [software-design](../software-design/SKILL.md): Check complexity, module depth, boundaries, and Ousterhout red flags.
2. [code-quality](../code-quality/SKILL.md): Check correctness, error handling, invariants, and tests.
3. [precise-writing](../precise-writing/SKILL.md): Check code documentation for clarity. Write your review comments using MECE structure and ~80% ASD-STE100 English.
4. [anti-ai-writing](../anti-ai-writing/SKILL.md): Write direct, concrete comments with zero filler praise.

## 1. Review Workflow

1. **State scope**: Summarize in 1 to 2 sentences what the change does and which boundaries it touches.
2. **Audit in priority order**:
   - **Correctness and safety**: Find bugs, data loss, race conditions, silent failures, security gaps, and missing validation.
   - **Design and complexity** ([software-design](../software-design/SKILL.md)): Spot shallow modules, information leakage, temporal decomposition, pass-through layers, and extra config knobs.
   - **Implementation and tests** ([code-quality](../code-quality/SKILL.md)): Spot unclear names, weak error context, dead code, brittle mocks, and untested edge cases.
   - **Comments and docs** ([precise-writing](../precise-writing/SKILL.md)): Flag comments that repeat syntax, vague terms, and undocumented contracts.
3. **Skip noise**: Ignore formatting and lint issues that automated tools catch. Report only findings worth the reader's time.

## 2. Output Format

Use this MECE, severity-ordered structure. Omit empty sections.

1. **Verdict**: State `Approve`, `Approve with minor comments`, or `Request changes`, plus a one-sentence reason.
2. **Blocking**: Bugs, broken invariants, security or data risks, and severe complexity leaks. Must fix before merge.
3. **Design**: Module boundary problems, Ousterhout red flags, and simpler structural alternatives.
4. **Minor**: Optional improvements such as clearer names, missing edge-case tests, or sharper docstrings.

Include three items for every finding:
- Exact location (`file:line` or symbol name).
- Concrete problem and failure mode.
- Specific fix or simpler alternative.
