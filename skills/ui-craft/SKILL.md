---
name: ui-craft
description: UI design and implementation cycle. Designer creates visual spec, crafter builds components, critic reviews quality. Iterates until polished.
---

# UI Craft

Design and build beautiful UI for: $ARGUMENTS

## Phase 0: CODEBASE EXPLORATION

Launch **Explore** subagent to gather integration context.

Collect:
- **Data layer**: stores (interfaces, actions, subscriptions), types, state persistence
- **Business logic**: relevant functions (signatures, returns), config/constants, utilities
- **Existing UI**: design tokens, reusable components (props, usage), route/page components
- **Routing**: route structure, layouts, existing pages

Output: **INTEGRATION CONTEXT**
```
STORES: [name]: { type, actions, subscriptions }
FUNCTIONS: [name]: { params, returns, purpose }
COMPONENTS: [name]: { path, props, slots }
TYPES: [name]: { fields, source }
ROUTE: layout, existing page [yes/no]
```

## Phase 1: INTEGRATION ARCHITECTURE

Launch **architect** to design UI-to-data connections.

Provide: INTEGRATION CONTEXT, task description, CLAUDE.md constraints.

Output: **INTEGRATION SPEC**
```
Component tree: [hierarchy]
Data bindings: [component]: reads [stores], calls [functions], events [dispatched]
Store mutations: [action] → [store method] → [trigger]
New types needed: [list or "none"]
New store actions needed: [list or "none"]
File plan: create [new files], modify [existing files]
```

If new store actions/types needed → highlight to user. Present summary for approval.

## Phase 2: DESIGN

Launch **ui-designer** with task, INTEGRATION CONTEXT, and INTEGRATION SPEC.

Designer MUST respect INTEGRATION SPEC — components match planned data bindings, no invented data sources.

Present summary to user:
```
DESIGN CONCEPT: [name]
Layout: [1-2 lines] | Components: [list] | Data: [stores/functions]
Animations: [list] | States: [count]

Options: 1. Approve  2. Adjust  3. Rethink
```

## Phase 3: BUILD + INTEGRATE

Launch **ui-crafter** with DESIGN SPEC + INTEGRATION SPEC + existing component paths.

Crafter MUST use real imports. No placeholder data, no mock stores, no fake functions. Every import references actual modules, every store subscription uses real store.

After crafter completes, launch **developer** to verify integration:
- All imports resolve
- Store subscriptions match actual shape
- Function calls use correct params/types
- Event handlers wired correctly
- TypeScript types satisfied
- No placeholder/mock data remains

## Phase 4: CRITIQUE + VERIFY (parallel)

Launch **ui-critic** AND type-check/build simultaneously.

**Critic** reviews: visual quality + integration correctness against DESIGN SPEC and INTEGRATION SPEC.

### Results:
- **POLISHED (8+)** + build passes → Phase 5
- **NEEDS_WORK (5-7)** → ui-crafter applies fixes, re-critique (max 3 loops)
- **ROUGH (1-4)** → ui-designer revises spec, rebuild from Phase 3 (max 1 redesign)
- Build fails → developer fixes types/imports first

## Phase 5: USER PREVIEW + COMPLETE

```
UI READY FOR REVIEW
Component: [name] | Files: [list] | Score: [X/10]
Integration: verified | Data: [stores/functions used]
New types/actions: [list or "none"]

Run dev server and check [route].

Options: 1. Ship it  2. Tweak  3. Redo
```

- **Ship it** → run final verification (type check, build, tests). Report complete.
- **Tweak** → ui-crafter applies, developer re-verifies, back to Phase 5 (max 2 rounds)
- **Redo** → back to Phase 2 with feedback

```
UI CRAFT COMPLETE
Component: [name] | Files: [list] | Score: [X/10]
Integration: verified | TypeCheck: pass | Build: pass
Polish iterations: [count]
```

## Escalation

- Max 3 critic-polish loops → present best version
- Max 1 redesign → escalate
- Max 2 user-tweak rounds → suggest /design-debate
- Max 2 build fix attempts → escalate
- New store actions needed → confirm with user first
