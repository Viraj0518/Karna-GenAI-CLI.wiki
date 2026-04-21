# Configuration

Nellie's configuration lives in `~/.karna/config.toml` and is backed by a Pydantic model (`KarnaConfig`). The config is created with defaults on first run and can be edited manually or through CLI commands.

Config resolution walks top-to-bottom — the first layer that defines a value wins, so a CLI flag always overrides an env var, which in turn overrides `config.toml`:

```mermaid
flowchart TD
    CLI["CLI flag<br/>--model, --temperature, …"]:::surface
    Env["Environment variable<br/>OPENROUTER_API_KEY, KARNA_HOME, …"]:::core
    Toml["~/.karna/config.toml<br/>KarnaConfig (Pydantic)"]:::subsys
    Defaults["Built-in defaults<br/>openrouter/auto, temp=0.7, …"]:::subsys
    Effective["Effective config<br/>(per session)"]:::good

    CLI -- "overrides" --> Env
    Env -- "overrides" --> Toml
    Toml -- "overrides" --> Defaults
    Defaults --> Effective
    Toml --> Effective
    Env --> Effective
    CLI --> Effective

    classDef surface fill:#3C73BD,stroke:#1a4780,color:#fff
    classDef core fill:#5A8FCC,stroke:#3C73BD,color:#fff
    classDef subsys fill:#E8EEF5,stroke:#5A8FCC,color:#333
    classDef good fill:#81C784,stroke:#2E7D32,color:#fff
```

---

## config.toml Reference

```toml
# ~/.karna/config.toml

# Active model and provider
active_model = "openrouter/auto"
active_provider = "openrouter"

# System prompt (sent with every conversation)
system_prompt = "You are Nellie, Karna's AI assistant."

# Completion parameters
max_tokens = 4096
temperature = 0.7

# Safety mode: block dangerous bash commands instead of warning
safe_mode = false

# Thinking mode: true=on, false=off (omit for auto-detection)
# thinking_enabled = true
thinking_budget_tokens = 10000
```

### Field Reference

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `active_model` | string | `"openrouter/auto"` | Currently active model identifier |
| `active_provider` | string | `"openrouter"` | Provider name for the active model |
| `system_prompt` | string | `"You are Nellie, Karna's AI assistant."` | Default system prompt |
| `max_tokens` | int (>= 1) | `4096` | Max tokens for completion |
| `temperature` | float (0.0-2.0) | `0.7` | Sampling temperature |
| `safe_mode` | bool | `false` | Block dangerous commands outright |
| `thinking_enabled` | bool or null | `null` (auto) | Extended thinking mode |
| `thinking_budget_tokens` | int (>= 1) | `10000` | Token budget for reasoning |

### Config Validation

The config is validated by Pydantic on load. If `config.toml` contains invalid values, Nellie raises a `ConfigError` with an actionable message:

```
Failed to parse ~/.karna/config.toml: ...
Fix the file or run 'nellie config reset' to restore defaults.
```

---

## Environment Variables

| Variable | Purpose |
|----------|---------|
| `OPENROUTER_API_KEY` | OpenRouter API key |
| `ANTHROPIC_API_KEY` | Anthropic API key |
| `OPENAI_API_KEY` | OpenAI API key |
| `AZURE_OPENAI_API_KEY` | Azure OpenAI API key |
| `AZURE_OPENAI_ENDPOINT` | Azure OpenAI endpoint URL |
| `KARNA_LOCAL_BASE_URL` | Base URL for local provider (Ollama, vLLM) |
| `KARNA_HOME` | Override `~/.karna` directory location |

---

## Credential Storage

Credentials are stored in `~/.karna/credentials/` with strict file permissions:

```
~/.karna/
  config.toml           (mode 0644 -- readable, not secret)
  credentials/          (mode 0700 -- owner only)
    openrouter.token.json   (mode 0600)
    anthropic.token.json    (mode 0600)
```

### Managing Credentials

```bash
# Store a credential
nellie auth login openrouter --key sk-or-v1-...

# List stored providers
nellie auth list

# Remove a credential
nellie auth logout openrouter
```

On startup, Nellie checks permissions and warns if credential files or directories are too open.

---

## Permission Profiles

Nellie ships with three built-in permission profiles:

| Profile | Description |
|---------|-------------|
| **safe** | Conservative -- prompts for bash, write, edit, web_fetch |
| **standard** | Balanced (default) -- read-only auto-approved, web_fetch allowed |
| **yolo** | Everything auto-approved |

See [[Permissions]] for full details on configuring per-tool rules.

---

## Hooks Configuration

Hooks are lifecycle callbacks fired at well-known points in the agent loop:

| Hook Type | When It Fires |
|-----------|---------------|
| `PRE_TOOL_USE` | Before a tool is executed |
| `POST_TOOL_USE` | After a tool completes |
| `SESSION_START` | When a session begins |
| `SESSION_END` | When a session ends |
| `ERROR` | When an error occurs |

Hooks can observe, modify arguments, or block actions. The `HookDispatcher` in `karna/hooks/` manages registration and execution.

---

## Directory Structure

```
~/.karna/
  config.toml            -- Main configuration
  credentials/           -- API key storage (mode 0700)
    openrouter.token.json
    anthropic.token.json
  memory/                -- Persistent memory files
    MEMORY.md            -- Memory index
    user_*.md            -- User-type memories
    feedback_*.md        -- Feedback-type memories
    project_*.md         -- Project-type memories
    reference_*.md       -- Reference-type memories
  skills/                -- Skill .md files
  permissions.toml       -- Persistent permission decisions
  sessions.db            -- SQLite session database (FTS5)
```

---

## CLI Config Commands

```bash
# Show current configuration
nellie config show

# Set model
nellie model set openrouter:qwen/qwen3-coder

# Show current model
nellie model

# Set thinking mode
nellie think on|off|auto

# Show thinking state
nellie think
```

---

## See Also

- [[Providers]] -- provider-specific configuration
- [[Permissions]] -- permission rules and profiles
- [[KARNA-md-Guide]] -- project-level configuration
