# Issue Template

Use this template when slicing a PRD into implementation-ready issues.

## Issue Slice

### Title

`<verb-led vertical behavior>`

### What To Build

Describe one narrow end-to-end behavior. Do not describe a layer-only task unless the task itself is genuinely layer-only.

### User Stories Covered

- PRD story `<n>`: `<summary>`

### Acceptance Criteria

- [ ] `<observable behavior>`
- [ ] `<edge case or boundary>`
- [ ] `<proof expectation>`

### Blocked By

- `None - can start immediately`
- or `<issue/reference>`

### Dependency Notes

- Upstream blockers:
- Downstream dependents:
- Serial or parallel:
- Can run in parallel after:

### Scope

Allowed:

- `<module, surface, or doc area>`

Forbidden:

- source areas outside this slice
- unrelated refactors
- commit, push, merge, deploy unless separately approved
- live/provider/customer-impacting actions unless separately approved

### Test Seam / Proof Surface

- Primary seam:
- Required command or proof:
- Broader validation:

### Evidence Required

- source/test:
- semantic contract:
- runtime or artifact proof:
- residual risk:

### Agent Suitability

- main-only | worker-suitable | explorer-suitable | reviewer-suitable | no_go_without_more_context
- Reason:
- Suggested owner:
- Shared files or contracts requiring main-session integration:

### Loop Handoff Summary

State the objective, first gate, expected loops, agent recommendation, main-session review responsibility, and go/no_go rule for `loop-execution-planner`.
