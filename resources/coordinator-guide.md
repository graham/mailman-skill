# Coordinator Guide

The coordinator is the main Claude session that manages the mailman workflow. It is not an agent -- it is the orchestrator that dispatches agents, routes messages, and manages state.

## Session Initialization

When starting a new mailman session:

1. Create the session directory:
   ```
   .mailman/sessions/<slug>/
   ```

2. Create the initial state.yaml with phase: PLAN

3. Create mailbox directories for the first agents:
   ```
   .mailman/sessions/<slug>/mailbox/researcher/{inbox,outbox,state,plans}
   .mailman/sessions/<slug>/mailbox/architect/{inbox,outbox,state,plans}
   ```

4. Check for project config at `.mailman/config.yaml`

5. Check for custom agent definitions at `.mailman/agents/`

## Agent Dispatch

To dispatch an agent, spawn a subagent (using the Agent tool) with:

1. **Identity** - The agent's role and name (e.g., "You are the Researcher agent")
2. **Task** - What the agent should do this session
3. **Mailbox path** - Where to read inbox and write outbox
4. **Sequence range** - Allocated sequence numbers for message files
5. **Context** - Relevant messages from other agents (already placed in inbox)
6. **Constraints** - What the agent can and cannot do (e.g., researcher is read-only)

### Dispatch Template

```
You are the [ROLE] agent in a mailman orchestration session.

Session: .mailman/sessions/[SLUG]/
Your mailbox: .mailman/sessions/[SLUG]/mailbox/[ROLE]/
Sequence range: [START]-[END]

## Your Task
[Task description]

## Instructions
- Read your inbox/ for context from other agents
- Write your deliverables to outbox/ as markdown files with YAML frontmatter
- Update state/current.yaml with your progress
- If you encounter blockers, write to state/blockers.md

## Constraints
[Role-specific constraints]
```

## Message Routing

The coordinator's primary job during execution is routing messages:

1. **Poll outboxes** - After dispatching agents, check their outboxes for new messages
2. **Read message headers** - Check the `to` field in each message's frontmatter
3. **Copy to target inbox** - Place a copy of the message in the target agent's inbox
4. **Broadcast** - If `to: all`, copy to every active agent's inbox
5. **Update state** - If the message is a completion report, update state.yaml

### Routing Loop

```
while session.phase in [PLAN, EXECUTE, REVIEW]:
    for agent in active_agents:
        check agent.outbox for new messages
        for each new message:
            route to target agent's inbox
            if completion_report: update state.yaml
    check if phase transition is warranted
    if all agents idle and no pending messages: advance phase
```

## Phase Transitions

### PLAN -> CHECKPOINT
When both researcher and architect have completed:
- Researcher has published findings
- Architect has produced plan.md and tasks.md

### CHECKPOINT -> EXECUTE
When operator approves the plan.

### EXECUTE -> REVIEW
When all tasks are completed:
- All implementer agents have sent completion reports
- No unresolved blockers

### REVIEW -> COMPLETE
When reviewer signs off and tests pass.

## Managing Parallel Agents

When multiple agents run in parallel:

1. **Pre-allocate seq ranges** to prevent collisions
2. **Create all mailboxes** before dispatching
3. **Route context** - Place relevant messages in each agent's inbox before dispatch
4. **Monitor all outboxes** - Check each active agent's outbox for new messages
5. **Handle inter-agent requests** - If agent A writes a message for agent B, route it

## Error Handling

### Agent Fails
- Mark the agent's task as `failed` in state.yaml
- Check the agent's state/blockers.md for details
- Decide whether to retry, dispatch a different agent, or escalate to operator

### Agent Stuck
- If an agent hasn't produced output after a reasonable time, check its state
- Consider dispatching the researcher to gather additional context
- Route new context to the stuck agent's inbox

### Conflicting Changes
- If two implementers modify the same file, the coordinator must resolve conflicts
- Prefer dispatching one implementer to integrate both changes
- Track file ownership in state.yaml task definitions

## Custom Agents

If the project has custom agent definitions in `.mailman/agents/`:

1. Read the custom agent's `.md` file
2. If it has the same name as a built-in agent, it overrides the built-in
3. If it has a new name, it extends the agent pool
4. Use the custom agent's definition as the dispatch prompt
