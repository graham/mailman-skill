# Mailman

A Claude Code skill for orchestrating complex software tasks through coordinated agents that communicate via disk-based mailboxes.

## What It Does

Mailman breaks large, multi-file tasks into smaller pieces and distributes them across specialized agents. Each agent has a defined role, its own mailbox directory, and communicates with other agents through structured markdown messages. A coordinator (the main Claude session) manages the workflow, routes messages between agents, and handles phase transitions.

This is designed for tasks that are too complex for a single pass -- things like multi-file refactors, feature implementations that require upfront research, or changes with dependencies between components that benefit from parallel execution and structured review.

For simple changes, skip mailman and just make the edit directly.

## How It Works

### The 5-Phase Workflow

| Phase | Purpose | Who's Involved |
|-------|---------|----------------|
| **Plan** | Research the codebase and design the approach | Researcher, Architect |
| **Checkpoint** | Present the plan to the operator for approval | Coordinator |
| **Execute** | Implement changes in parallel waves | Implementer(s), Researcher (on-demand) |
| **Review** | Validate correctness, run tests, critique quality | Reviewer, Tester, Critique, Scribe |
| **Complete** | Commit, archive the session, summarize outcomes | Coordinator |

### Mailbox System

Each agent gets an isolated mailbox directory under the session:

```
.mailman/sessions/<session-slug>/mailbox/<agent>/
  inbox/      # Messages routed to this agent by the coordinator
  outbox/     # Messages this agent publishes
  state/      # Agent's working state (progress, blockers)
  plans/      # Agent's approach documents
```

Messages are markdown files with YAML frontmatter containing routing metadata (`from`, `to`, `seq`, `topic`, `priority`). Agents write to their own outbox; the coordinator reads outboxes and copies messages to the target agent's inbox. Agents never write directly to another agent's mailbox.

Sequence numbers are pre-allocated in ranges per agent (e.g., researcher gets 001-099, architect gets 100-199) to prevent collisions during parallel execution.

### Wave-Based Execution

Tasks are organized into dependency waves. Wave 1 tasks have no dependencies and run in parallel. Wave 2 tasks depend on wave 1, and so on. The coordinator waits for all tasks in a wave to complete before dispatching the next.

### Per-Project Configuration

Projects can customize mailman by creating a `.mailman/` directory at the project root:

```
.mailman/
  config.yaml    # Validation commands, conventions, commit strategy
  agents/        # Custom or overridden agent definitions
```

The config file lets you specify build/lint/test commands, protected files, max parallel agents, and project-specific context that gets included in agent prompts. Custom agents can extend built-in roles or define entirely new ones.

## Agent Roles

### Researcher
Investigates the codebase -- reads files, analyzes patterns, gathers context. Strictly read-only. Publishes findings about project structure, relevant code, and conventions so other agents can work with accurate information.

### Architect
Designs the technical approach. Reads researcher findings, breaks the task into discrete subtasks with IDs (T1, T2, ...), maps dependencies between them, and assigns execution waves. Does not write implementation code.

### Implementer
Writes code. Each implementer instance is assigned a specific task from the architect's plan. Reads its inbox for task specs and context, implements the change, runs validation, and publishes a completion report. Multiple implementers run in parallel across independent tasks.

### Reviewer
Reviews all changes against the plan after implementation. Checks for correctness, consistency, missed requirements, security issues, and convention adherence. Writes issues addressed to specific implementers for the coordinator to route back for fixes.

### Tester
Writes behavioral tests that validate the changes actually work. Focuses on meaningful assertions -- not coverage padding. Reports test results and any bugs discovered back through the mailbox system.

### Critique
Adversarial quality gate. Assumes the code is broken and attempts to prove it by writing temporary test files and analyzing behavior. Uses confidence levels (VERIFIED, HIGH, MEDIUM) and discards anything it can't substantiate. Reports only evidence-backed findings.

### Scribe
Observes the full session and produces durable project documentation. Captures how the system works after changes, what was learned about the codebase, pitfalls for future work, and key decisions with their reasoning. Turns ephemeral session knowledge into permanent project knowledge.

## Scaling

Not every task needs the full workflow. Mailman supports several modes:

- **Full orchestration** -- 5 phases, all agents. Use for large multi-file tasks.
- **Light orchestration** -- Skip the review phase. Use when changes are straightforward and existing tests provide coverage.
- **Researcher-only** -- Just gather information. Use when investigating before deciding what to do.
- **Solo mode** -- No mailman at all. Use for single-file, clear-intent changes.

## Installation

This is a [Claude Code skill](https://docs.anthropic.com/en/docs/claude-code). Place the `mailman/` directory in your skills folder and configure triggers in `skill-rules.json`.
