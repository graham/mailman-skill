# Scaling Guide

## When to Use Full Orchestration

Use the full 5-phase workflow with multiple agents when:

- The task touches 5+ files across multiple directories
- You need to understand unfamiliar code before making changes
- There are dependencies between changes (order matters)
- The task benefits from a review pass after implementation
- The operator wants visibility into the plan before execution

## When to Scale Down

### Light Orchestration (skip REVIEW phase)

Use when:
- Changes are straightforward and well-understood
- The codebase has good test coverage that will catch regressions
- Time pressure warrants skipping formal review
- The operator explicitly says to skip review

Skip: Phase 4 (REVIEW). Go directly from EXECUTE to COMPLETE.

### Solo Mode (single agent, no mailbox)

Use when:
- The task is a single logical change (1-3 files)
- No research needed (you already understand the code)
- No parallelism benefit (changes are sequential)
- The operator says "just do it"

In solo mode: just make the changes directly, no mailman session needed.

### Researcher-Only Mode

Use when:
- The operator wants to understand code before deciding what to do
- Investigating a bug or performance issue
- Preparing for a future task

Dispatch only the researcher, collect findings, present to operator. No further phases.

## Deciding Scale

Ask yourself:

1. **Do I need to research first?** If yes, at least dispatch a researcher.
2. **Are there multiple independent work streams?** If yes, use parallel implementers.
3. **Is the plan obvious?** If yes, skip or abbreviate the PLAN phase.
4. **Does this need review?** If the changes are simple and the codebase has tests, maybe not.

## Agent Count Guidelines

| Task Complexity | Agents | Waves |
|----------------|--------|-------|
| Simple (1-3 files) | 0 (solo mode) | 0 |
| Medium (3-8 files) | 2-3 (researcher + 1-2 implementers) | 1-2 |
| Large (8-20 files) | 4-5 (full team) | 2-3 |
| Very large (20+ files) | 5+ (full team + specialists) | 3+ |

## Performance Considerations

- Each agent is a subagent spawn, which has overhead
- Don't over-parallelize: 3 parallel implementers is usually the sweet spot
- Message routing adds latency between waves
- For small tasks, the orchestration overhead can exceed the task itself
