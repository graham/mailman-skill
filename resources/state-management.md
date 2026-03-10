# State Management

## Session-Level State

The coordinator maintains `state.yaml` at the session root:

```
.mailman/sessions/<session>/state.yaml
```

### Schema

```yaml
session:
  slug: add-rate-limiting
  created: 2026-03-09T14:00:00Z
  phase: EXECUTE          # PLAN, CHECKPOINT, EXECUTE, REVIEW, COMPLETE
  status: active          # active, paused, completed, failed

tasks:
  T1:
    title: Add rate limiting middleware
    status: in_progress    # pending, in_progress, completed, blocked, failed
    assigned_to: implementer-T1
    wave: 1
    depends_on: []
    files:
      - src/middleware/rate-limit.ts
      - src/app.ts
  T2:
    title: Add rate limit tests
    status: pending
    assigned_to: null
    wave: 2
    depends_on: [T1]
    files:
      - tests/rate-limit.test.ts

agents:
  researcher:
    status: completed      # idle, active, completed
    seq_range: [1, 99]
  architect:
    status: completed
    seq_range: [100, 199]
  implementer-T1:
    status: active
    seq_range: [200, 299]

waves:
  1:
    status: in_progress
    tasks: [T1, T3, T5]
  2:
    status: pending
    tasks: [T2, T4]
```

### Ownership Rules

Only the **coordinator** writes to session-level `state.yaml`. Agents report status changes through their outbox messages, and the coordinator updates state.yaml accordingly.

## Agent-Level State

Each agent maintains its own state in its `state/` directory:

```
.mailman/sessions/<session>/mailbox/<agent>/state/
```

### Agent State Files

- `current.yaml` - What the agent is currently working on
- `progress.md` - Running log of progress and decisions
- `blockers.md` - Any blockers the agent has encountered (triggers coordinator attention)

### current.yaml Schema

```yaml
agent: implementer-T1
task: T1
status: in_progress
started: 2026-03-09T14:45:00Z
last_updated: 2026-03-09T14:55:00Z
files_modified:
  - src/middleware/rate-limit.ts
next_seq: 203
```

### Who Reads/Writes What

| Location | Writer | Readers |
|----------|--------|---------|
| `state.yaml` (session) | Coordinator only | All agents (read-only) |
| `mailbox/<agent>/inbox/` | Coordinator (routing) | The named agent |
| `mailbox/<agent>/outbox/` | The named agent | Coordinator |
| `mailbox/<agent>/state/` | The named agent | Coordinator, the named agent |
| `mailbox/<agent>/plans/` | The named agent, Coordinator | The named agent |

### State Transitions

```
Session phases:  PLAN -> CHECKPOINT -> EXECUTE -> REVIEW -> COMPLETE

Task statuses:   pending -> in_progress -> completed
                 pending -> blocked -> in_progress -> completed
                 in_progress -> failed

Agent statuses:  idle -> active -> completed
                 active -> idle (between waves)
```

### Recovery

If a session is interrupted:

1. Read `state.yaml` to determine the current phase and task statuses
2. Check each active agent's `state/current.yaml` for their last known state
3. Check outboxes for any unrouted messages
4. Resume from the last consistent state

The coordinator should validate state consistency before resuming -- if an agent's outbox has a completion report but state.yaml still shows the task as in_progress, update state.yaml first.
