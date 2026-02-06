---
name: quick-fix
description: Fast bug fix pipeline. Analyzer diagnoses, developer fixes, tester verifies. For single-file bugs and obvious fixes — skips architecture/review overhead.
---

# Quick Fix

Fast fix for: $ARGUMENTS

Use for: single-file bugs, obvious fixes, test failures with clear cause. For complex multi-file issues use /dev-cycle instead.

## Phase 1: DIAGNOSE

Launch **analyzer** with the bug report / failing test / error description.

Provide: error output, relevant file paths, reproduction steps if available.

Wait for ANALYSIS + FIX SPEC.

If analyzer identifies multiple root causes or structural issues → recommend /dev-cycle instead and stop.

## Phase 2: FIX

Launch **developer** with analyzer's FIX SPEC.

Developer applies the fix. Single focused change only.

## Phase 3: VERIFY

Launch **tester** to run existing tests + write a regression test for the fix.

### Results:
- **All pass** → report complete
- **Fail** → one more analyze-fix-test iteration (max 1 retry)
- **Still fails** → escalate to user, recommend /dev-cycle

```
QUICK FIX COMPLETE
Bug: [1-line]
Root cause: [file:line]
Fix: [what changed]
Tests: [X passed, 0 failed]
Regression test: [added/updated]
```

## Escalation

- Multiple root causes → recommend /dev-cycle
- Fix touches >2 files → recommend /dev-cycle
- Max 1 retry → escalate to user
