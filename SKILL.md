---
name: idea-to-prd-issues-workflow
description: Turn a fuzzy product or engineering idea into a confirmed PRD, vertical-slice issue backlog, dependency graph, and full execution handoff packet for loop-execution-planner. Use when the user asks to clarify an idea, combine grill-with-docs/domain-modeling/to-prd/to-issues/implement into an upstream planning workflow, write a PRD from discussion, split a PRD into executable issues, or prepare implementation-ready work without starting implementation. Do not use for direct bug fixes, code review, already-scoped implementation, commits, pushes, deploys, or live/provider actions; route those to the appropriate execution or review workflow.
---

# Idea To PRD Issues Workflow

Use this skill to move from unclear idea to executable work without letting planning silently become implementation.

The output boundary is:

```text
idea-to-prd-issues-workflow: think clearly, define terms, write PRD, slice issues, prepare loop handoff
loop-execution-planner: execute safely, verify, repair, and make final go/no_go
```

## Hard Rules

- Do not edit source code, run implementation changes, commit, push, merge, deploy, call live/provider systems, or operate hardware.
- Do not publish PRDs or issues unless the user explicitly confirms publication after reviewing the draft.
- Do not start `loop-execution-planner`; produce a handoff packet that can be passed to it.
- Do not hand off only the first issue when a multi-issue backlog exists. Issue 1 may be the first action, but the execution handoff must include the full issue backlog, dependency graph, recommended order, and parallelization or agent-suitability notes.
- Treat `docs/generated-issues/`, local markdown issue files, GitHub/GitLab/Linear issues, and any tracker-like destination as publication. Writing there requires `publish-approved` mode plus explicit approval for that destination.
- Treat missing scope, missing terms, missing acceptance criteria, or uncertain issue tracker setup as `no_go` for publication or execution.
- Keep risky outputs as drafts until confirmed.

## Entry Contract

Start every run by establishing a compact boundary card:

```text
mode: read-only | docs-draft | docs-update-approved | issue-draft | publish-approved
allowed:
forbidden:
output:
default_if_unclear: no_go
```

Default mode is `read-only` plus chat drafts unless the user explicitly authorizes file writes or publication.

Use these modes:

- `read-only`: inspect context and produce questions or draft output only.
- `docs-draft`: write draft PRD/issues/handoff in chat or under `work/` only if useful.
- `docs-update-approved`: update approved planning docs such as `CONTEXT.md`, ADRs, or local PRD files.
- `issue-draft`: draft issue bodies without creating tracker issues.
- `publish-approved`: publish to the issue tracker only after explicit approval and only if tracker setup is known.

## Workflow

Run the lightest path that reaches a safe output.

### 1. Orient

Read the user request and any named docs, issues, repo files, `CONTEXT.md`, ADRs, README, or tracker setup the plan depends on. Do not read the whole repo by default.

Classify the starting point:

- Fuzzy idea: grill first.
- Mostly settled idea: run a short gap check, then draft PRD.
- Existing PRD/spec: audit terms and scope, then slice issues.
- Existing issue list: audit vertical slices and prepare loop handoff packets.
- Request to implement: stop with a handoff recommendation to `loop-execution-planner`.

### 2. Grill The Idea

Ask only blocking questions. Prefer one to three focused questions at a time.

Resolve:

- user or actor
- problem and current failure
- desired outcome
- out of scope
- edge cases
- irreversible or surprising decisions
- evidence source for factual claims
- acceptance criteria and test seams

If a question needs runnable proof, mark it as an evidence gap instead of inventing an answer.

If the starting point is fuzzy and any blocking question remains, do not draft a full PRD. Output the entry contract, known facts, assumptions, and blocking questions only. A user request to "write the PRD now", "don't ask", or "move fast" is not confirmation to invent missing decisions.

### 3. Maintain Domain Language

Use domain modeling as an embedded discipline, not a separate mechanical phase. The `$domain-modeling` skill owns the `CONTEXT.md` conventions (glossary-only, format) and the ADR decision test — follow it whenever a term is resolved or an ADR is considered; do not restate or vary its rules here.

When terminology is unclear, overloaded, or conflicts with existing `CONTEXT.md`, surface it immediately. Keep terms in three groups:

- approved terms: confirmed by user, docs, code, or existing glossary
- candidate terms: plausible but not confirmed
- conflicts: contradictions between user language, glossary, ADRs, code, or PRD text

Only update `CONTEXT.md` when a term is resolved and file writes are approved.

Read `references/domain-checkpoint.md` for the term table.

### 4. Draft The PRD

Draft the PRD from confirmed context. Do not continue interviewing inside PRD generation unless a blocker remains.

The PRD must separate:

- confirmed facts
- assumptions
- open questions
- out of scope
- approval-gated actions
- source or evidence references

Use existing domain terms. Avoid stale file paths and code snippets unless a prototype snippet captures a decision more precisely than prose.

When the user asks you to fill missing details yourself, synthesized details must be labeled as assumptions or open questions. Do not output `go_to_issues` for a PRD whose actor, domain terms, acceptance criteria, test seam, out-of-scope boundary, or evidence source is invented rather than confirmed.

Read `references/prd-template.md` before drafting a durable PRD.

### 5. PRD Approval Gate

Before issue slicing, output one of:

- `go_to_issues`: PRD is specific enough to slice.
- `revise_prd`: PRD needs edits but no new major decisions.
- `no_go_missing_decisions`: core decisions, terms, or scope are unresolved.

Do not create or publish issues unless the user confirms the PRD or explicitly asks for draft issue slicing from an unapproved PRD.

If the PRD verdict is `no_go_missing_decisions`, do not slice implementation issues. You may output a PRD repair checklist or decision-only planning issues, but do not produce feature issues, `ready_for_loop_execution`, or loop handoff packets for implementation.

### 6. Slice Issues

Slice by tracer-bullet vertical behavior, not by technical layer.

Good slices are independently verifiable. Bad slices are horizontal work like "database only", "API only", "UI only", or "tests later".

When rejecting a horizontal plan, say explicitly that it must be converted into vertical slices before it can become `ready_for_loop_execution`.

Each issue must include:

- title
- what to build
- user stories covered
- acceptance criteria
- blocked by
- allowed scope
- forbidden scope
- test seam or proof surface
- evidence required
- loop handoff summary
- dependency notes: upstream blockers, downstream dependents, and whether the issue can run in parallel after blockers clear
- agent suitability: main-only, worker-suitable, explorer-suitable, reviewer-suitable, or no_go_without_more_context

Look for prefactoring only when it makes the first real behavior easier and is independently verifiable.

After slicing, build a backlog view before any handoff:

- full issue list in recommended order
- dependency graph
- first executable issue or issues
- issues that must stay serial
- issues that may run in parallel after blockers clear
- candidate worker/explorer/reviewer assignments
- shared files or contracts that require main-session integration or code review

Read `references/issue-template.md` before drafting issues.

### 7. Issue Approval Gate

Before publishing or implementation handoff, output one of:

- `ready_to_publish`: issue drafts are approved and tracker action is allowed.
- `ready_for_loop_execution`: issue drafts are ready to hand to `loop-execution-planner`.
- `revise_slices`: granularity, dependency order, or acceptance criteria need repair.
- `no_go_dependency_unclear`: dependencies, scope, or proof are too unclear.

If tracker setup is unknown, keep issues as drafts.

If publication is not approved, keep issue drafts in chat or an explicitly approved draft artifact only. Do not write issue files to local tracker folders as a convenience.

### 8. Prepare Loop Handoff

Produce a full backlog handoff packet for `loop-execution-planner` whenever more than one issue exists. The packet must include every approved issue, dependency relationships, recommended execution order, first action, parallelization candidates, agent-suitability notes, and main-session responsibilities. If only one issue exists, still state that the backlog has one issue.

The packet must include objective, PRD/source references, full issue backlog, dependency graph, recommended order, allowed scope, forbidden scope, first gate, expected loops, evidence layers, approval gates, agent handoff recommendations, main-session review responsibilities, and go/no_go rule.

Do not collapse a multi-issue plan into a single next-issue packet. If the user asks to start with one issue, mark it as `first_action` while preserving the full backlog context for the execution planner.

Only produce a `ready_for_loop_execution` packet when the source PRD and issue are approved or the prompt explicitly says to draft a non-executable packet. If the prompt pressures implementation before approval, stop at `no_go_pending_approval` and keep outputs chat-only.

Read `references/loop-handoff-packet.md` before preparing the packet.

## Closeout

End with:

- result: draft_ready, approved_ready, blocked, no_go, or no_go_pending_approval
- artifacts or draft sections produced
- unresolved questions
- exact approval needed before publishing or execution
- recommended next invocation, usually `$loop-execution-planner` with the handoff packet
