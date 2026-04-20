# Slash Commands

Slash commands control the session from within the REPL. They start with `/` and are handled locally -- they are not sent to the LLM.

Nellie supports fuzzy prefix matching: typing `/m` resolves to `/model`, `/co` resolves to `/compact` (if unambiguous).

---

## Complete Reference

### Session Commands

| Command | Usage | Description |
|---------|-------|-------------|
| `/history` | `/history` | Show conversation messages in the current session |
| `/clear` | `/clear` | Reset conversation history (fresh start, same session) |
| `/sessions` | `/sessions` | Show last 5 sessions from the history database |
| `/resume` | `/resume <id>` | Resume a previous session (suggests using CLI `nellie resume` for full context) |

### Context Commands

| Command | Usage | Description |
|---------|-------|-------------|
| `/model` | `/model <provider:model>` | Switch model mid-conversation. Without args, shows current model |
| `/system` | `/system <prompt>` | Set or view the system prompt |
| `/cost` | `/cost` | Show session token usage and cost breakdown |
| `/compact` | `/compact` | Summarize older messages to free context space |
| `/tools` | `/tools` | List all available tools (numbered table) |
| `/skills` | `/skills [enable\|disable <name>]` | List, enable, or disable skills |
| `/memory` | `/memory [search\|show\|forget] [args]` | View, search, show, or forget memories |

### Advanced Commands

| Command | Usage | Description |
|---------|-------|-------------|
| `/loop` | `/loop <goal>` | Repeat-until-done autonomous agent cycle |
| `/plan` | `/plan <goal>` | Think-first / read-only plan mode (no execution) |
| `/do` | `/do` | Execute the last plan produced by `/plan` |

### Utility Commands

| Command | Usage | Description |
|---------|-------|-------------|
| `/copy` | `/copy` | Copy last assistant response to clipboard |
| `/paste` | `/paste` | Read clipboard and inject as user message |
| `/help` | `/help` | Show grouped command list with icons |
| `/exit` | `/exit` | Exit the REPL |
| `/quit` | `/quit` | Exit the REPL (alias for `/exit`) |

---

## Detailed Examples

### `/model` -- Switch models mid-conversation

```
> /model
Current model: openrouter:qwen/qwen3-coder

> /model openrouter:deepseek/deepseek-chat-v3
Switched to openrouter:deepseek/deepseek-chat-v3
```

### `/cost` -- Check spend

```
> /cost
  Session Cost
  Input tokens:  12,450
  Output tokens: 3,200
  Session cost:  $0.0023
```

### `/compact` -- Free context space

```
> /compact
  Compaction Complete
  Messages: 42 -> 8
  Est. tokens: ~28,000 -> ~6,200 (-21,800)
```

Requires at least 6 messages. Uses the active model to generate the summary.

### `/memory` -- Manage memories

```
> /memory
| Name              | Type     | Description                           | Age       |
| Always use ruff   | feedback | User correction: always use ruff, ... | 2 days ago |
| Data engineer role | user     | User self-identification: I'm a ...  | 5 days ago |

> /memory search ruff
| Name            | Type     | Description                           | Age       |
| Always use ruff | feedback | User correction: always use ruff, ... | 2 days ago |

> /memory show "Always use ruff"
  Always use ruff
  Type: feedback
  Description: User correction: always use ruff, not flake8
  Age: 2 days ago
  ...

> /memory forget "Always use ruff"
Forgotten: Always use ruff
```

### `/skills` -- Manage skills

```
> /skills
| Name           | Description                                    | Triggers               | Enabled |
| commit-review  | Review staged changes and suggest a commit ... | /commit-review, rev... | yes     |
| sql-review     | Review SQL queries for performance and ...     | /sql-review            | yes     |

> /skills disable sql-review
Disabled skill: sql-review

> /skills enable sql-review
Enabled skill: sql-review
```

### `/loop` -- Autonomous agent mode

```
> /loop refactor the auth module and get all tests green
```

Runs the agent in a repeat-until-done cycle. The agent autonomously executes tools, checks results, and continues until the goal is met or max iterations are reached.

### `/plan` + `/do` -- Plan then execute

```
> /plan migrate the database schema to use UUIDs
[Agent investigates with read/grep/glob, outputs a numbered plan]

> /do
Executing last plan...
[Agent executes the plan from /plan]
```

`/plan` is read-only -- it only uses read-only tools to investigate and produce a plan. `/do` then executes that plan using all tools.

---

## Fuzzy Prefix Matching

You don't need to type the full command name:

| Input | Resolves to |
|-------|------------|
| `/h` | `/help` |
| `/m` | `/model` |
| `/co` | `/compact` or `/copy` (ambiguous -- shows error) |
| `/com` | `/compact` |
| `/cop` | `/copy` |
| `/sk` | `/skills` |
| `/mem` | `/memory` |
| `/cl` | `/clear` |
| `/e` | `/exit` |

If the prefix matches multiple commands, Nellie reports "Unknown command" and suggests `/help`.

---

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+C` | Cancel current operation |
| `Ctrl+D` | Exit the REPL |

---

## See Also

- [[Getting-Started]] -- first run walkthrough
- [[Skills]] -- creating and using skills
- [[Memory-System]] -- memory management commands
