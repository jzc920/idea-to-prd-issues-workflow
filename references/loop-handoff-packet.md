# Loop Handoff Packet

Use this packet when handing approved issue work to `loop-execution-planner`.

For a multi-issue PRD, hand off the full backlog, not only the first issue. The first issue can be marked as `first_action`, but downstream execution needs the full issue list and dependency graph to plan agents, worktrees, sequencing, and review gates.

```text
objective:
  <one concrete outcome>

source:
  PRD:
  Issue backlog:
  Related docs:

mode:
  source-only | docs-only | read-only | implementation-after-confirmation

main_session:
  role: planner | orchestrator | reviewer | integrator | final_go_no_go
  direct_implementation_allowed: yes | no | only_if_main_only_approved
  reason:
  final_review_gate: code_diff | artifact_review | semantic_review | four_axis_review

allowed:
  <files, modules, systems, or action categories>

forbidden:
  <files, modules, systems, commit/push/deploy/live/provider/hardware/customer actions>

full_issue_backlog:
  - id:
    title:
    objective:
    blocked_by:
    allowed:
    forbidden:
    proof:
    agent_suitability: main-only | worker-suitable | explorer-suitable | reviewer-suitable | no_go_without_more_context

dependency_graph:
  first_action:
  serial_dependencies:
  parallel_after_blockers_clear:
  shared_files_or_contracts:

recommended_execution:
  mode: main-only | orchestrated | goal-mode | strict
  first_action:
  agent_recommendation:
    explorers:
    workers:
    reviewers:
  main_session_must_review:
    - code_diff
    - semantic_contract
    - boundary_scope
    - evidence

first_gate:
  <red-capable command, baseline check, existing test, source audit, or no_go if missing>

expected_loops:
  1. <smallest verifiable first loop>
  2. <next vertical slice>
  3. <validation/review loop>

evidence_required:
  source/test:
  semantic contract:
  real app/runtime proof:
  artifact/dist:
  residual risk:

approval_gates:
  <actions requiring explicit user confirmation>

go_no_go_rule:
  go when:
  no_go when:
```

Do not include broad implementation instructions that conflict with the issue scope. If a safe first gate cannot be named, the packet verdict is `no_go_missing_first_gate`. If multiple issues exist but the packet lacks a full backlog or dependency graph, the packet verdict is `no_go_missing_full_backlog`.
