# Project Setup

## Initializing Mailman in a Project

When mailman is first invoked in a project, create the `.mailman/` directory at the project root:

```
.mailman/
  config.yaml
  agents/                 # Optional: custom agent definitions
  sessions/               # Created per-session
```

## config.yaml Format

```yaml
# .mailman/config.yaml

project:
  name: my-project
  description: Brief description of the project

# Commands to validate changes
validation:
  build: npm run build
  lint: npm run lint
  test: npm test
  # Custom validation commands
  typecheck: npx tsc --noEmit

# Project context to include in agent prompts
context:
  # Key files agents should be aware of
  important_files:
    - src/index.ts
    - ARCHITECTURE.md
  # Conventions agents should follow
  conventions:
    - Use functional components with hooks
    - Prefer named exports over default exports
    - Tests go in __tests__/ directories next to source

# Commit strategy
commits:
  strategy: atomic         # atomic (one commit per task) or squash (one commit per session)
  prefix: "feat"           # Conventional commit prefix
  sign: false              # GPG sign commits

# Agent defaults
agents:
  max_parallel: 3          # Max concurrent implementer agents
  researcher_depth: medium # quick, medium, thorough

# Files/directories agents should never modify
protected:
  - .env
  - .env.local
  - package-lock.json
  - node_modules/
```

## Custom Agent Definitions

Place custom agent definitions in `.mailman/agents/`:

```
.mailman/agents/
  api-specialist.md        # New agent: API domain expert
  implementer.md           # Override: custom implementer instructions
```

### Custom Agent Format

Custom agents use the same format as built-in agents (see `resources/agents/`):

```markdown
---
name: api-specialist
extends: implementer       # Optional: inherit from a built-in agent
---

# API Specialist

## Identity
You are an API specialist...

## Capabilities
- Design RESTful endpoints
- ...

## Constraints
- Follow OpenAPI 3.0 spec
- ...
```

If a custom agent has `extends`, it inherits the base agent's capabilities and constraints, with the custom definition taking precedence for any conflicts.

## .gitignore Guidance

Add to `.gitignore`:

```
# Mailman session data (ephemeral, regenerated per session)
.mailman/sessions/
```

Keep in version control:
- `.mailman/config.yaml` - Project configuration, shared across team
- `.mailman/agents/` - Custom agent definitions, shared across team

## Session Directory Structure

Each session creates:

```
.mailman/sessions/<slug>/
  state.yaml                          # Session state (coordinator-owned)
  mailbox/
    researcher/
      inbox/                          # Messages routed to researcher
      outbox/                         # Researcher's published findings
      state/                          # Researcher's working state
      plans/                          # Researcher's approach docs
    architect/
      inbox/
      outbox/
      state/
      plans/
    implementer-T1/                   # One per task
      inbox/
      outbox/
      state/
      plans/
    reviewer/
      inbox/
      outbox/
      state/
      plans/
    tester/
      inbox/
      outbox/
      state/
      plans/
```

### Session Slug

Generated from the task description:
- Lowercase, kebab-case
- Max 40 characters
- Example: `add-rate-limiting`, `refactor-auth-module`
