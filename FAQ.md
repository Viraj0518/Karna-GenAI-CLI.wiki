# FAQ

The first three questions below cover roughly 80% of new-user failures. Use this tree to jump straight to the right one:

```mermaid
flowchart TB
    START["nellie won't start / won't respond"]:::core --> Q1{"Does<br/>'nellie --version'<br/>work?"}
    Q1 -->|No| A1["command not found<br/>check PATH / reinstall"]:::bad
    Q1 -->|Yes| Q2{"Any API key set?<br/>$OPENROUTER_API_KEY"}
    Q2 -->|No| A2["Set env var or<br/>nellie auth login"]:::bad
    Q2 -->|Yes| Q3{"Is the model id<br/>valid?"}
    Q3 -->|No| A3["nellie model set<br/>openrouter:&lt;id&gt;"]:::bad
    Q3 -->|Yes| Q4{"Seeing 429s or<br/>context overflow?"}
    Q4 -->|429| A4["Wait 60s or switch<br/>model"]:::subsys
    Q4 -->|Context| A5["Type /compact in REPL"]:::subsys
    Q4 -->|Neither| OK["Working as expected"]:::good

    classDef surface fill:#3C73BD,stroke:#1a4780,color:#fff
    classDef core fill:#5A8FCC,stroke:#3C73BD,color:#fff
    classDef subsys fill:#E8EEF5,stroke:#5A8FCC,color:#333
    classDef bad fill:#E57373,stroke:#C62828,color:#fff
    classDef good fill:#81C784,stroke:#2E7D32,color:#fff
```

---

## Installation & Setup

### `nellie: command not found`

Make sure Nellie is installed and on your PATH:

```bash
pip install -e .
# If installed in user mode, ensure ~/.local/bin is in your PATH
export PATH="$HOME/.local/bin:$PATH"
```

### `No API key found`

Set your provider's API key as an environment variable:

```bash
export OPENROUTER_API_KEY="sk-or-v1-your-key-here"
```

Or use the credential store:

```bash
nellie auth login openrouter --key sk-or-v1-your-key-here
```

### How do I get a free API key?

1. Go to [openrouter.ai](https://openrouter.ai) and sign up
2. Create a key at [openrouter.ai/keys](https://openrouter.ai/keys)
3. Many models are free (rate-limited to 20 req/min, 200 req/day)

### `Model not found` error

Browse available models at [openrouter.ai/models](https://openrouter.ai/models). Use the full model ID:

```bash
nellie model set openrouter:qwen/qwen3-coder
```

---

## Usage

### How do I switch models mid-conversation?

Use the `/model` slash command:

```
/model openrouter:deepseek/deepseek-chat-v3
```

### Context too long / model refusing to respond

Type `/compact` to summarize older messages and free context space. This preserves the important context while reducing token usage.

### How do I check my spend?

```bash
# From the terminal
nellie cost

# Inside the REPL
/cost
```

### How do I search past conversations?

```bash
nellie history search "that duckdb query"
```

### How do I resume a past session?

```bash
# Resume the most recent session
nellie resume

# Resume a specific session
nellie resume <session-id>
```

### How do I make Nellie remember something?

Nellie auto-extracts memories from your messages using pattern detection. You can also manage memories manually:

```
/memory                     # List all memories
/memory search <query>      # Search memories
/memory show <name>         # View a memory
/memory forget <name>       # Delete a memory
```

### How do I create a custom skill?

Create a `.md` file in `~/.karna/skills/`:

```markdown
---
name: my-skill
description: What it does
triggers: ["/my-skill"]
---

Instructions for the agent when this skill is active.
```

See [[Skills]] for the full guide.

### How do I add an MCP server?

```bash
nellie mcp add my-server npx @my-org/mcp-server
nellie mcp test my-server   # Verify connectivity
nellie mcp list             # List configured servers
```

### How do I run Nellie in Docker?

```bash
docker build -t nellie .
docker run -it \
  -e OPENROUTER_API_KEY=$OPENROUTER_API_KEY \
  -v $(pwd):/workspace \
  nellie
```

---

## Configuration

### Where is the config file?

`~/.karna/config.toml` -- created automatically on first run.

### How do I reset to default config?

Delete or rename the config file:

```bash
mv ~/.karna/config.toml ~/.karna/config.toml.bak
nellie config show  # Recreates with defaults
```

### How do I change the system prompt?

Edit `~/.karna/config.toml`:

```toml
system_prompt = "You are a helpful coding assistant focused on Python."
```

Or use the slash command:

```
/system You are a helpful coding assistant focused on Python.
```

### How do I enable thinking mode?

```bash
nellie think on     # Always use reasoning
nellie think off    # Never use reasoning
nellie think auto   # Auto-detect from model name (default)
```

---

## Security

### Can Nellie access sensitive files?

No. The path traversal guard blocks access to `~/.ssh/`, `~/.aws/`, `~/.karna/credentials/`, `/etc/shadow`, private keys, `.env` files, and more. See [[Security]] for the full list.

### Can Nellie run dangerous commands?

Nellie detects patterns like `rm -rf /`, fork bombs, and `curl | sh`. In safe mode (`safe_mode = true`), these are blocked outright. In standard mode, the user is prompted.

### Does Nellie send telemetry?

No. Zero telemetry. The only network requests are provider API calls, web search/fetch (when you use those tools), and MCP connections (to servers you configure).

### Are my API keys safe?

Yes. Credentials are stored in `~/.karna/credentials/` with mode 0600 (owner-only read/write). The directory is mode 0700. Nellie warns on startup if permissions are too open. The secret scrubber redacts any keys that accidentally appear in conversation.

---

## Troubleshooting

### Rate limited (429 errors)

The agent loop retries with exponential backoff automatically. If using free-tier OpenRouter models, you're limited to 20 req/min and 200 req/day. Solutions:

1. Wait 60 seconds and try again
2. Switch to a different model: `/model openrouter:meta-llama/llama-3.3-70b-instruct`
3. Fund your OpenRouter account ($5) to unlock higher rate limits

### Nellie keeps making the same mistake

1. Be more specific in your prompt
2. Add rules to `KARNA.md` (see [[KARNA-md-Guide]])
3. Nellie auto-learns from corrections -- say "Don't do X, use Y instead" and it will be remembered

### Agent loop hitting max iterations

The default limit is 25 iterations. If the task is genuinely complex, you can restart and break it into smaller steps. If the model is stuck in a loop, Nellie auto-detects after 3 identical tool calls and injects a "try a different approach" nudge.

### Session database issues

The session database is SQLite stored at `~/.karna/sessions.db`. If it becomes corrupted:

```bash
mv ~/.karna/sessions.db ~/.karna/sessions.db.bak
# Nellie creates a fresh database on next run
```

---

## See Also

- [[Getting-Started]] -- full setup guide
- [[Slash-Commands]] -- all REPL commands
- [[Configuration]] -- config.toml reference
- [[Security]] -- security details
