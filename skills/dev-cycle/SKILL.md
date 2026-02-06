---
name: dev-cycle
description: Full development cycle with feedback loops. Orchestrates architect → developer → tester → analyzer → reviewer → architect until quality is achieved.
---

# Development Cycle

Execute complete dev cycle for: $ARGUMENTS

## Phase 0: ARCHITECTURE

Launch **architect** to design solution before any code.

Provide: task description, specs/plans, existing code structure, CLAUDE.md constraints.

Architect produces:
```
DESIGN:
Modules: [files to create/modify]
Public API: [interfaces, signatures]
Dependencies: [what imports what]
Data flow: [input → processing → output]
Constraints: [invariants to enforce]
Test strategy: [key scenarios]
```

- APPROVED → Phase 1
- Questions/ambiguity → escalate to user

## Phase 1: IMPLEMENT

Launch **developer** with architect's DESIGN + task description.

Developer MUST follow architect's design. Disagreement → escalate to user.

## Phase 2: TEST + REVIEW (parallel)

Launch **tester** AND **reviewer** simultaneously using Task tool with run_in_background.

**Tester**: write and run tests for implementation. Provide: files changed, spec sections.
**Reviewer**: review code quality. Provide: all created/modified files.

Wait for both results.

### Results handling:
- Tests PASS + APPROVED → Phase 3
- Tests FAIL → Phase 2a (analyze & fix)
- CHANGES_REQUESTED → developer applies fixes, re-run Phase 2
- BLOCKED → escalate to user

### Phase 2a: ANALYZE & FIX (loop, max 3)

1. **analyzer** investigates failures → produces fix specs
2. **developer** applies fixes
3. **tester** re-runs tests
- PASS → back to Phase 2 results handling
- FAIL → repeat (max 3 iterations → escalate)

## Phase 3: ARCHITECTURE VALIDATION

Launch **architect** to validate final implementation against Phase 0 DESIGN.

Check: implementation matches design, no unplanned dependencies, public API correct, constraints enforced.

- APPROVED → Phase 4
- CONCERNS → developer fixes, re-run Phase 2
- BLOCKED → escalate to user

## Phase 4: COMPLETE

Run final verification (type check, tests, build).

```
DEV CYCLE COMPLETE
Task: [description]
Files: [list]
Tests: [X passed, 0 failed]
TypeCheck: pass
Build: pass
Review: APPROVED
Architecture: APPROVED
Iterations: [count]
```

## Escalation

- Max 3 analyze-fix-test loops → escalate
- Max 2 review-fix cycles → escalate
- BLOCKED verdict → immediate escalation
- Build fails after tests pass → escalate
