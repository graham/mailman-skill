# Message Format

Messages are markdown files with YAML frontmatter stored in agent mailbox directories.

## File Naming

```
<seq>-<topic>.md
```

- `seq`: Zero-padded sequence number (001, 002, ...)
- `topic`: Kebab-case description of the message content

Examples:
- `001-codebase-findings.md`
- `002-task-spec-T1.md`
- `003-question-about-auth.md`
- `004-completion-report.md`

## Frontmatter Schema

```yaml
---
seq: 1
from: researcher
to: architect          # Target agent, or "all" for broadcast
topic: codebase-findings
task: null             # Task ID if task-specific (e.g., "T1")
timestamp: 2026-03-09T14:30:00Z
in_reply_to: null      # Seq number of message being replied to
priority: normal       # normal, urgent
---
```

## Required Fields

| Field | Type | Description |
|-------|------|-------------|
| `seq` | integer | Unique sequence number within the session |
| `from` | string | Agent role that sent the message |
| `to` | string | Target agent role, or "all" |
| `topic` | string | Brief description, used in filename |
| `timestamp` | ISO 8601 | When the message was created |

## Optional Fields

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `task` | string | null | Associated task ID |
| `in_reply_to` | integer | null | Seq of parent message |
| `priority` | string | normal | Message priority |

## Message Body

The body after the frontmatter is free-form markdown. Common patterns:

### Findings Message (Researcher -> Others)

```markdown
---
seq: 1
from: researcher
to: architect
topic: codebase-structure
timestamp: 2026-03-09T14:30:00Z
---

## Project Structure

- `src/` contains the main application code
- `src/api/` has route handlers organized by domain
- ...

## Relevant Files

- `src/api/users.ts` - User CRUD operations
- `src/middleware/auth.ts` - JWT validation
```

### Task Spec (Architect -> Implementer)

```markdown
---
seq: 5
from: architect
to: implementer-T1
topic: task-spec
task: T1
timestamp: 2026-03-09T14:35:00Z
---

## Task T1: Add rate limiting middleware

### Objective
Add rate limiting to the API endpoints.

### Files to Modify
- `src/middleware/rate-limit.ts` (create)
- `src/app.ts` (add middleware)

### Dependencies
None (wave 1)

### Acceptance Criteria
- Rate limit of 100 req/min per IP
- Returns 429 with Retry-After header
```

### Completion Report (Implementer -> Coordinator)

```markdown
---
seq: 12
from: implementer-T1
to: coordinator
topic: completion-report
task: T1
timestamp: 2026-03-09T15:00:00Z
---

## Task T1: Complete

### Changes Made
- Created `src/middleware/rate-limit.ts`
- Modified `src/app.ts` to register middleware

### Notes
- Used sliding window algorithm
- Default limit configurable via env var
```

### Issue Report (Reviewer -> Implementer)

```markdown
---
seq: 20
from: reviewer
to: implementer-T1
topic: issue-missing-error-handler
task: T1
priority: urgent
timestamp: 2026-03-09T15:30:00Z
---

## Issue: Missing error handler for Redis connection failure

The rate limiter uses Redis but doesn't handle connection failures.
If Redis is down, all requests will fail with an unhandled exception.

### Suggested Fix
Add a try/catch in `rate-limit.ts` that falls back to allowing
the request when Redis is unavailable.
```

## Message Routing

The coordinator is responsible for routing messages:

1. Agent writes message to its own `outbox/`
2. Coordinator reads the message
3. Coordinator copies the message to the target agent's `inbox/`
4. For `to: all`, coordinator copies to every active agent's `inbox/`

Agents should only read from their own `inbox/` and write to their own `outbox/`. The coordinator handles all routing between agents.

## Sequence Number Allocation

To prevent collisions when agents run in parallel, the coordinator pre-allocates sequence number ranges:

```
researcher:      001-099
architect:       100-199
implementer-T1:  200-299
implementer-T3:  300-399
reviewer:        400-499
tester:          500-599
coordinator:     900-999
```

Each agent increments within its allocated range. If an agent exhausts its range, the coordinator allocates a new block.
