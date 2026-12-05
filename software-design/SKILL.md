---
name: software-design
description: >-
  Use when designing software architecture, module interfaces, or non-trivial
  changes. Applies John Ousterhout's "A Philosophy of Software Design" to cut
  complexity and keep code simple.
---

# Software Design Principles

Design software to minimize complexity. This guide summarizes John Ousterhout's *A Philosophy of Software Design*.

## 1. Complexity Model

Complexity is any structural property that makes a system hard to understand or modify.

### Root Causes
- **Dependencies**: Changing one module forces changes in another module.
- **Obscurity**: Important facts are not visible when you read the code.

### Symptoms
- **Change amplification**: One small requirement forces edits in many files.
- **Cognitive load**: A reader must hold too many facts to make one safe edit.
- **Unknown unknowns**: A reader cannot tell which files must change or which invariants apply.

Complexity grows incrementally from small shortcuts, not from one large mistake.

## 2. Engineering Mindset

- **Tactical programming**: Optimize only for making the current feature work fast. Each shortcut adds complexity that slows future work.
- **Strategic programming**: Treat working code as the minimum bar. Spend 10% to 20% of your time improving interfaces, names, and structure.

## 3. Design Rules

### Build Deep Modules
Every module has an interface (cost to callers) and an implementation (value delivered).
- **Deep module**: Expose a small, simple interface that hides complex work.
- **Shallow module**: Expose an interface almost as complex as its implementation. Delete shallow wrappers and tiny single-use classes.

### Hide Information Inside One Module
- Keep each design decision (file format, schema, cache policy, network protocol) inside one module.
- Eliminate **information leakage**, where two or more modules share knowledge of the same decision.
- Reject **temporal decomposition**. Do not split modules by execution order (read, parse, validate, write) if they share the same data format. Group code by the knowledge it owns.

### Prefer Somewhat General-Purpose Interfaces
- Design module interfaces to solve a slightly broader class of problems than today's exact call site.
- Keep the implementation specific to current needs, while keeping the interface general and small.

### Give Each Layer a Different Abstraction
- Every layer in a call stack must provide a new abstraction.
- Remove **pass-through methods** that only forward arguments to another function with a similar signature.
- Remove **pass-through variables** threaded through intermediate functions solely for one deep callee.

### Pull Complexity Downward
- Most modules have more callers than implementers. Absorb edge cases inside the module so callers stay simple.
- Compute defaults automatically instead of adding configuration parameters.

### Merge or Split Deliberately
- **Merge** code when modules share information, when merging simplifies the interface, or when merging removes duplication.
- **Split** code to separate general-purpose logic from special-purpose logic. Split when an independent subtask has a simpler interface than inline code.
- Do not split a function solely because of line count. One linear 60-line function is clearer than five 12-line **conjoined functions** that you must read together.

### Reduce the Error Surface
Exceptions add branches that rarely run and often hide bugs. Handle errors in this priority order:
1. **Define errors out of existence**: Change semantics so the edge case is valid (for example, deleting a missing key does nothing).
2. **Mask errors**: Catch and recover at a low layer so callers never see the failure.
3. **Aggregate errors**: Catch many error types in one boundary handler instead of repeating handlers across callers.
4. **Crash immediately**: Abort on unrecoverable errors (corrupted state, out of memory) instead of writing fragile recovery code.

### Design Twice
- Sketch at least two structurally different designs before writing code.
- Compare their interfaces, hidden decisions, edge cases, and failure modes.
- Select the deeper design, or combine the strongest parts of both.

### Write Clear Comments and Names
- **Interface comments**: State the contract (inputs, outputs, units, side effects, preconditions). Hide implementation details.
- **Implementation comments**: Explain *why* the code works this way and state hidden invariants. Never repeat syntax.
- **Write interface comments first**: If you cannot describe an interface in a few plain sentences, redesign it.
- **Names**: Pick one precise, consistent name for each concept across the entire codebase.
- **Obviousness**: The reader judges whether code is obvious, not the author.

## 4. Red Flags Checklist

Stop and redesign when you find any of these problems:

- [ ] **Shallow module**: The interface is nearly as complex as the implementation.
- [ ] **Information leakage**: Two modules depend on the same hidden decision.
- [ ] **Temporal decomposition**: Modules split by execution order instead of owned knowledge.
- [ ] **Overexposure**: Callers must learn rare options to perform common tasks.
- [ ] **Pass-through method or variable**: A layer forwards calls or arguments without adding abstraction.
- [ ] **Special-general mixture**: Special-case hacks live inside general-purpose code.
- [ ] **Conjoined functions**: You cannot understand one function without reading another.
- [ ] **Repetition**: The same rule or logic appears in multiple places.
- [ ] **Vague or hard-to-pick name**: You cannot name a symbol clearly in a few words.
- [ ] **Low-value comment**: A comment repeats the code or exposes private implementation details.

## 5. Design Procedure

1. State the problem boundary, core invariants, and explicit exclusions.
2. Sketch two structurally different designs and compare their public interfaces.
3. Audit the chosen design against the Red Flags Checklist.
4. Write the minimal public interfaces and failure semantics before writing implementation code.
