# Mailman Workflow - 5 Phases

## Phase 1: PLAN

Goal: Understand the problem space and design the approach.

### Steps

1. **Initialize session** - Create `.mailman/sessions/<slug>/` with mailbox directories for researcher and architect
2. **Dispatch Researcher** - Spawns with instructions to investigate the codebase and publish findings
3. **Dispatch Architect** - Spawns with the task description and access to researcher's outbox
4. **Researcher publishes findings** - Writes to `outbox/` with codebase structure, relevant files, patterns found
5. **Architect reads findings** - Reads from researcher's outbox (coordinator routes to architect's inbox)
6. **Architect produces plan** - Writes task breakdown, dependency graph, and approach to `outbox/`

### Researcher Deliverables (in outbox/)

- `findings-codebase-structure.md` - Directory layout, key files, entry points
- `findings-relevant-code.md` - Code snippets and patterns relevant to the task
- `findings-conventions.md` - Project conventions, naming patterns, existing patterns to follow

### Architect Deliverables (in outbox/)

- `plan.md` - Overall approach and rationale
- `tasks.md` - Task breakdown with IDs (T1, T2, ...), descriptions, file targets, dependencies
- `dependency-graph.md` - Execution ordering, which tasks can run in parallel

### Completion Criteria

- [ ] Researcher has published at least one findings document
- [ ] Architect has produced plan.md and tasks.md
- [ ] Tasks have clear dependency ordering
- [ ] No circular dependencies in the task graph

## Phase 2: CHECKPOINT

Goal: Get operator approval before executing changes.

### Steps

1. **Coordinator reads architect's outbox** - Collects plan.md and tasks.md
2. **Present to operator** - Show the plan, task breakdown, and ask for approval
3. **Resolve ambiguities** - Operator can ask questions, request changes to the plan
4. **Revise if needed** - Dispatch architect again with operator feedback
5. **Get go-ahead** - Operator confirms the plan

### What to Present

- High-level approach (1-2 paragraphs)
- Task list with estimated scope (small/medium/large per task)
- Files that will be modified or created
- Any assumptions or open questions
- Proposed execution waves (which tasks run in parallel)

### Completion Criteria

- [ ] Operator has seen and approved the plan
- [ ] All open questions resolved
- [ ] Execution waves defined

## Phase 3: EXECUTE

Goal: Implement the plan through coordinated agents.

### Steps

1. **Create implementer mailboxes** - One per parallel task (e.g., `implementer-T1`, `implementer-T3`)
2. **Route context** - Copy relevant researcher findings and architect task specs to each implementer's inbox
3. **Dispatch wave 1** - Launch implementers for tasks with no dependencies
4. **Monitor outboxes** - Watch for completion signals, questions, blockers
5. **Route inter-agent messages** - If implementer-T1 needs info from implementer-T3, coordinator routes it
6. **Dispatch subsequent waves** - When dependencies are met, launch next wave
7. **Handle blockers** - If an implementer is stuck, dispatch researcher for targeted investigation

### Wave Execution

Tasks are grouped into waves based on dependencies:

```
Wave 1: [T1, T3, T5]    # No dependencies
Wave 2: [T2, T4]         # Depend on wave 1 tasks
Wave 3: [T6]             # Depends on wave 2 tasks
```

Each wave runs in parallel. The coordinator waits for all tasks in a wave to complete before starting the next.

### Implementer Communication

Implementers can:
- Read their inbox for task specs and context
- Write to their outbox when done (completion report)
- Write to another agent's inbox via coordinator routing (questions, handoffs)
- Update their state/ directory with progress

### Completion Criteria

- [ ] All tasks completed (completion reports in outboxes)
- [ ] No unresolved blockers
- [ ] All inter-agent messages addressed

## Phase 4: REVIEW

Goal: Validate changes against the plan and ensure quality.

### Steps

1. **Create reviewer and tester mailboxes**
2. **Route context** - Plan, task specs, and all implementer completion reports to reviewer's inbox
3. **Dispatch Reviewer** - Reviews all changed files against the plan
4. **Dispatch Tester** - Writes tests for the changes
5. **Collect issues** - Reviewer writes issues to outbox
6. **Fix loop** - If issues found, route to implementer inbox, dispatch implementer to fix
7. **Run validation** - Execute project's validation commands (from config.yaml)
8. **Re-review if needed** - After fixes, reviewer checks again

### Reviewer Deliverables (in outbox/)

- `review-summary.md` - Overall assessment
- `issues/` - Individual issue files (if any), routed to implementer inboxes

### Tester Deliverables (in outbox/)

- `test-plan.md` - What tests were written and why
- `test-results.md` - Pass/fail results from running tests

### Completion Criteria

- [ ] Reviewer has signed off (no blocking issues)
- [ ] Tests pass
- [ ] Validation commands pass (if configured)

## Phase 5: COMPLETE

Goal: Finalize the session.

### Steps

1. **Commit changes** - Following project's commit strategy (from config.yaml)
2. **Generate summary** - What was done, what changed, any follow-up items
3. **Archive session** - Session directory remains for reference
4. **Present to operator** - Final summary with links to changed files

### Completion Criteria

- [ ] Changes committed
- [ ] Summary presented to operator
- [ ] Session archived
