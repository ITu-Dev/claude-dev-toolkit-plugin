---
name: refactor-cycle
description: Refactoring cycle. Architect + analyzer investigate existing code, produce a refactoring artifact, then hand off to dev-cycle for implementation.
---

# Refactoring Cycle

Investigate and refactor: $ARGUMENTS

## Phase 0: INVESTIGATE

### 0a. Analyzer — code audit

Launch **analyzer** to audit target code.

Provide: files/modules to investigate, concerns that triggered refactoring, relevant specs.

```
AUDIT:
Scope: [files examined]
Issues:
1. [structure|logic|types|duplication|coupling|performance] [file:line] — [description]
Patterns: [current patterns, anti-patterns]
Test coverage: [tested vs missing]
```

### 0b. Architect — refactoring design

Launch **architect** with analyzer's AUDIT.

Provide: AUDIT, specs, CLAUDE.md constraints.

```
REFACTORING PLAN:
Goal: [1-line]
Strategy: [rename|extract|restructure|simplify|decouple|rewrite]

Changes:
1. [file] — [what and why]

New files: [file — purpose] or "none"
Delete files: [file — reason] or "none"
API changes: [breaking changes] or "none"
Migration: [steps if breaking]

Constraints: [invariants to preserve]
Risk: [low|medium|high] — [why]
Test impact: [what needs updating]
```

## Phase 1: USER APPROVAL

```
REFACTORING PLAN
Goal: [goal] | Strategy: [strategy] | Risk: [level]
Files affected: [count]

Changes:
[numbered list]

Proceed? (yes / modify / cancel)
```

- Approve → Phase 2
- Modify → update plan, re-confirm
- Cancel → stop

## Phase 2: EXECUTE via dev-cycle

Hand off REFACTORING PLAN to **dev-cycle** skill.

Note to dev-cycle: "This is a refactoring. The REFACTORING PLAN is the architecture — skip Phase 0 (architecture design). Existing tests must pass. Update tests only where API changes require it."

## Phase 3: VERIFY

After dev-cycle completes, launch **analyzer** for final comparison.

Provide: original AUDIT, REFACTORING PLAN, current code state.

```
REFACTORING VERIFICATION:
Issues resolved: [X of Y]
Remaining: [list or "none"]
Regressions: [list or "none"]
API compatibility: [preserved|breaking — details]
```

- Clean → Phase 4
- Regressions → escalate with details

## Phase 4: COMPLETE

Run final verification (tests, type check, build).

```
REFACTORING COMPLETE
Goal: [goal] | Strategy: [strategy]
Issues resolved: [X of Y]
Files modified: [list]
Tests: pass | TypeCheck: pass | Build: pass
Regressions: none
Before → After: [1-line improvement]
```

## Escalation

- High risk → confirm with user before Phase 2
- Regression in Phase 3 → escalate
- Breaking API → escalate for migration approval
- Inherits dev-cycle escalation rules
