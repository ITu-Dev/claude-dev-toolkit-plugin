---
name: design-debate
description: Architecture design through debate. Two architects debate a solution, produce a refined plan for user approval.
---

# Design Debate

Design through structured debate: $ARGUMENTS

## Phase 1: PROPOSAL + CONTEXT (parallel)

Launch **architect-proposer** (run_in_background: true) to design an initial solution. Provide: full topic, specs, CLAUDE.md constraints, existing code structure.

While proposer works, gather codebase context: read relevant files, specs, plan documents.

Wait for PROPOSAL output.

## Phase 2: CHALLENGE

Launch **architect-challenger** with the PROPOSAL + same specs/context.

Wait for CHALLENGE output.

## Phase 3: REVISION

Launch **architect-proposer** with:
- Original PROPOSAL
- Full CHALLENGE output
- Instruction: "Incorporate valid feedback, defend rejected points, flag unresolved items for user."

Wait for REVISED PROPOSAL.

## Phase 4: SYNTHESIZE

Write plan to `docs/feature-plans/{topic-slug}_plan.md`:

```markdown
# Plan: [Topic]
**Status:** draft | **Created:** [date] | **Rounds:** [N]

## Goal
[1-line]

## Solution
Approach: [2-3 sentences]
Modules: [file list with purposes]
Public API: [interfaces, signatures]
Data flow: [input → steps → output]

## Design Decisions
| Decision | Chosen | Alternative | Reasoning |
|----------|--------|-------------|-----------|

## Risks
| Risk | Severity | Mitigation |
|------|----------|------------|

## Open Questions
- [unresolved — option A vs B]

## Next Steps
1. [first step]
```

Present to user:
```
DESIGN PLAN: [topic]
Debate: proposer [approach] vs challenger [verdict]
Resolved: [X accepted, Y rejected]. Open: [count]
Saved: docs/feature-plans/{slug}_plan.md

Options: 1. Approve  2. Adjust  3. Re-debate
```

## Phase 5: USER DECISION

- **Approve** → `PLAN APPROVED. Ready for: /dev-cycle`
- **Adjust** → proposer revises with user input (skip challenger), update plan, re-present
- **Re-debate** → Phase 1 with new constraints

## Escalation

- Max 3 debate rounds → force user decision on open questions
- Fundamental disagreement → present both approaches, user picks
- Too broad → suggest splitting into sub-topic debates
