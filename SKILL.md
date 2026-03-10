---
name: mailman
description: Orchestrate complex software projects through coordinated agents with disk-based message passing. Successor to gorch with inter-agent communication, persistent state, specialized roles, and per-project customization.
---

# Mailman - Coordinated Agent Orchestration

Mailman breaks complex software tasks into coordinated work across specialized agents that communicate through disk-based mailboxes. Each agent has its own mailbox with inbox, outbox, state, and plans directories.

## When to Use Mailman

Use mailman when a task requires:
- Multiple files changed with dependencies between them
- Research before implementation (unfamiliar codebase, unclear requirements)
- Parallel work streams that need coordination
- Quality validation beyond "it compiles"

For simple changes (single file, clear intent), just do the work directly. See `resources/scaling.md` for guidance.

## Quick Start

1. User describes a complex task
2. Coordinator initializes `.mailman/` in the project root (see `resources/project-setup.md`)
3. Execute the 5-phase workflow below
4. Each agent reads from its inbox, writes to its outbox, maintains its own state

## The 5 Phases

| Phase | What Happens | Agents Involved |
|-------|-------------|-----------------|
| **PLAN** | Research codebase, design approach, decompose into tasks | Researcher, Architect |
| **CHECKPOINT** | Present plan to operator, resolve ambiguities, get approval | Coordinator only |
| **EXECUTE** | Wave-based parallel implementation with inter-agent messaging | Implementer(s), Researcher (on-demand) |
| **REVIEW** | Validate changes against plan, check quality, run tests, document learnings | Reviewer, Tester, Critique, Scribe |
| **COMPLETE** | Commit, archive session, summarize outcomes | Coordinator only |

See `resources/workflow.md` for detailed phase checklists.

## Agent Roles

### Architect
Designs the technical approach, breaks work into tasks with dependency graphs, defines interfaces between components. Outputs task definitions and dependency ordering.

See `resources/agents/architect.md`

### Researcher
Investigates the codebase, reads documentation, gathers context. Strictly read-only -- never modifies files. Publishes findings to its outbox for other agents to consume.

See `resources/agents/researcher.md`

### Implementer
Writes code based on task assignments. Reads its inbox for context from other agents, task specs from plans. Can request clarification by writing to the researcher's inbox.

See `resources/agents/implementer.md`

### Reviewer
Reviews all changes against the plan and original intent. Checks for correctness, consistency, and adherence to project conventions. Writes issues to the implementer's inbox.

See `resources/agents/reviewer.md`

### Tester
Writes behavioral tests that validate real correctness. Focuses on meaningful assertions, not trivial coverage padding. Writes test results and findings to its outbox.

See `resources/agents/tester.md`

### Critique
Adversarial quality gate that assumes code is broken and tries to prove it. Writes temporary tests to verify suspected issues, only reports findings backed by evidence. Uses confidence levels (VERIFIED, HIGH, MEDIUM) and discards anything it can't substantiate.

See `resources/agents/critique.md`

### Scribe
Observes the full session and produces durable project documentation -- how the system works after changes, learnings about the codebase and dependencies, pitfalls for future work, and key decisions with their reasoning. Turns ephemeral session knowledge into permanent project knowledge.

See `resources/agents/scribe.md`

## Per-Agent Mailbox Structure

Each agent gets its own mailbox directory under the session:

```
.mailman/sessions/<session>/mailbox/<agent>/
  inbox/      # Messages addressed to this agent
  outbox/     # Messages this agent has sent
  state/      # Agent's working state (current task, progress, blockers)
  plans/      # Agent's task plans and approach docs
```

Messages are markdown files with YAML frontmatter. See `resources/message-format.md` for the full spec.

### Addressing

- Write to a specific agent: drop a file in their `inbox/`
- Broadcast to all: write to every agent's `inbox/`
- The coordinator monitors all outboxes and routes messages as needed

## Session State

The coordinator maintains a session-level `state.yaml` tracking overall progress, phase, and task status. Individual agents maintain their own state in their `state/` directory.

See `resources/state-management.md`

## Per-Project Customization

Projects can define custom agents and configuration in `.mailman/`:

```
.mailman/
  config.yaml           # Project settings, validation commands, context
  agents/               # Custom agent definitions (override or extend built-in)
```

See `resources/project-setup.md`

## Coordinator Responsibilities

The coordinator (the main Claude session) is responsible for:
- Initializing the session and mailbox directories
- Dispatching agents (spawning subagents with appropriate context)
- Monitoring outboxes and routing messages between agents
- Managing phase transitions
- Presenting checkpoints to the operator

See `resources/coordinator-guide.md`

## Resource Map

| Resource | Purpose |
|----------|---------|
| `resources/workflow.md` | Detailed 5-phase workflow with checklists |
| `resources/message-format.md` | Message spec, addressing, threading |
| `resources/state-management.md` | state.yaml schema, ownership rules |
| `resources/coordinator-guide.md` | Session management, dispatch, monitoring |
| `resources/project-setup.md` | .mailman/ init, config.yaml format |
| `resources/scaling.md` | When to use full vs light orchestration |
| `resources/agents/architect.md` | Architect agent definition |
| `resources/agents/researcher.md` | Researcher agent definition |
| `resources/agents/implementer.md` | Implementer agent definition |
| `resources/agents/reviewer.md` | Reviewer agent definition |
| `resources/agents/tester.md` | Tester agent definition |
| `resources/agents/critique.md` | Adversarial code quality agent definition |
| `resources/agents/scribe.md` | Documentation and learnings agent definition |
