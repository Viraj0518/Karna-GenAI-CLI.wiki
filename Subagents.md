# Subagents

Subagents are independent agent instances that run with their own conversation context, tools, and optional filesystem isolation. They enable parallel task execution and delegation patterns.

---

## What Are Subagents?

A subagent is a lightweight agent that:
- Has its own `Conversation` (message history)
- Uses a configurable subset of tools
- Can run in the foreground or background
- Optionally operates in a git worktree for filesystem isolation
- Reports results back to the parent agent

Two interfaces are available:
- **`spawn_subagent()`** -- one-shot function, returns final text
- **`SubAgent` class** -- long-running agents with lifecycle management

---

## Spawning Subagents

### One-shot (Foreground)

```python
from karna.agents.subagent import spawn_subagent

result = await spawn_subagent(
    prompt="Refactor the auth module to use async/await",
    parent_config=config,
    parent_provider=provider,
    tools=tools,
    max_iterations=20,
    isolation="none",  # or "worktree"
)
```

### Long-running (Background)

```python
from karna.agents.subagent import SubAgentManager

manager = SubAgentManager()
agent = manager.spawn(
    name="refactor-auth",
    provider=provider,
    tools=tools,
    system_prompt="You are a refactoring specialist.",
    isolation="worktree",
)

# Run in background
task = await agent.run_in_background("Refactor the auth module")

# Check status later
print(agent.status)  # "pending" | "running" | "completed" | "failed"
print(agent.result)  # Final response text
```

---

## Foreground vs Background

| Mode | Method | Behavior |
|------|--------|----------|
| **Foreground** | `agent.run(prompt)` | Blocks until completion, returns result text |
| **Background** | `agent.run_in_background(prompt)` | Returns `asyncio.Task`, runs concurrently |

Background agents are tracked by the `SubAgentManager` and fire completion callbacks when done.

---

## Worktree Isolation

When `isolation="worktree"`, the subagent gets its own git worktree -- an independent checkout of the repository at a separate path. This prevents the subagent's file changes from interfering with the parent agent or your working directory.

### How It Works

```mermaid
flowchart LR
    SPAWN[Spawn with isolation=worktree] --> CHECK{Is parent<br/>in a git repo?}
    CHECK --> |No| FALLBACK[Fallback to isolation=none<br/>(with warning)]
    CHECK --> |Yes| CREATE["git worktree add<br/>/tmp/karna-worktree-{name}-{uuid}<br/>-b subagent/{name}-{uuid}"]
    CREATE --> CHDIR[chdir into worktree]
    CHDIR --> RUN[Run agent loop]
    RUN --> DONE{Completed?}
    DONE --> CHANGES{Has uncommitted<br/>changes?}
    CHANGES --> |Yes| PRESERVE["Preserve worktree<br/>(report branch to parent)"]
    CHANGES --> |No| CLEANUP["git worktree remove<br/>+ delete branch"]
    DONE --> |Failed| FORCE_CLEANUP["Force cleanup<br/>(always remove)"]
```

### Worktree Lifecycle

1. **Creation:** A fresh worktree is created under the system temp directory with a unique branch name (`subagent/{name}-{uuid8}`)
2. **Execution:** The subagent runs with its cwd set to the worktree
3. **Cleanup on success (no changes):** Worktree and branch are removed
4. **Preservation (with changes):** If the worktree has uncommitted or untracked files, it is preserved and the parent is notified of the branch/path
5. **Cleanup on failure:** Force cleanup regardless of changes

Worktree creation is serialized via `asyncio.Lock` to prevent concurrent `git worktree add` calls from racing on the same git index.

---

## Completion Notifications

Subagents support completion callbacks for parent notification:

```python
def on_agent_done(agent):
    print(f"Agent {agent.name} {agent.status}: {agent.result[:100]}")

agent.on_complete(on_agent_done)
```

The `SubAgentManager` auto-registers a callback that:
1. Persists the result (survives context compaction)
2. Queues a notification for the parent

### Draining Notifications

```python
notifications = manager.drain_notifications()
for n in notifications:
    print(f"{n['agent_name']} {n['status']}: {n['summary'][:100]}")
```

Each notification contains: `agent_id`, `agent_name`, `status`, `summary`, and optionally `worktree_path`/`worktree_branch`.

---

## SendMessage -- Continuing Agents

You can send additional messages to completed or running subagents:

```python
# Continue a completed agent with a new task
response = await manager.send_message("refactor-auth", "Now add tests for the refactored code")

# If the agent is still running, the message is queued
response = await manager.send_message("refactor-auth", "Also fix the imports")
# -> "[queued] Message queued for subagent refactor-auth (currently running)."
```

When an agent is **running**, messages are queued in a `deque` and processed after the current loop finishes. When **completed/failed**, the agent's loop is restarted with the new message.

---

## Task Registry

The `SubAgentManager` provides lookup and listing:

```python
# By name
agent = manager.get("refactor-auth")

# By unique ID
agent = manager.get_by_id("a1b2c3d4e5f6")

# List active (pending/running) agents
active = manager.list_active()

# List all agents
all_agents = manager.list_all()

# Get persisted result (survives context compaction)
result = manager.get_result("refactor-auth")
```

### Agent State

Each `SubAgent` exposes:

| Attribute | Description |
|-----------|-------------|
| `name` | Human-readable name |
| `agent_id` | Unique 12-char hex identifier |
| `status` | `"pending"` / `"running"` / `"completed"` / `"failed"` |
| `result` | Final assistant response text |
| `error` | Error message (if failed) |
| `worktree_path` | Path to git worktree (if isolated) |
| `worktree_branch` | Branch name (if isolated) |
| `worktree_preserved` | Whether worktree was kept due to changes |

### Serialization

```python
agent.to_dict()
# {
#   "name": "refactor-auth",
#   "agent_id": "a1b2c3d4e5f6",
#   "status": "completed",
#   "isolation": "worktree",
#   "worktree_path": "/tmp/karna-worktree-refactor-auth-abc12345",
#   "result_preview": "I've refactored the auth module to use...",
#   "worktree_branch": "subagent/refactor-auth-abc12345",
#   "worktree_preserved": true
# }
```

---

## See Also

- [[Agent-Loop]] -- the core loop that subagents run
- [[Tools]] -- tools available to subagents
