# Getting Started

The path from zero to a running REPL is four steps — install the package, configure a provider API key, point Nellie at a model, and launch it inside a project directory:

```mermaid
flowchart LR
    INSTALL["pip install -e .<br/>(or install.sh / Docker)"]:::core --> KEY["Export API key<br/>OPENROUTER_API_KEY=..."]:::core
    KEY --> MODEL["nellie model set<br/>openrouter:qwen/qwen3-coder"]:::core
    MODEL --> VERIFY{"nellie config show<br/>looks right?"}
    VERIFY -->|Yes| RUN["cd project && nellie<br/>REPL ready"]:::good
    VERIFY -->|No| FIX["Check PATH,<br/>re-auth, re-set model"]:::bad
    FIX --> VERIFY

    classDef surface fill:#3C73BD,stroke:#1a4780,color:#fff
    classDef core fill:#5A8FCC,stroke:#3C73BD,color:#fff
    classDef subsys fill:#E8EEF5,stroke:#5A8FCC,color:#333
    classDef bad fill:#E57373,stroke:#C62828,color:#fff
    classDef good fill:#81C784,stroke:#2E7D32,color:#fff
```

---

## Prerequisites

- **Python 3.10+** (3.12 recommended)
- **pip** (comes with Python)
- **git** (for project awareness features)

---

## Installation

### Method 1: pip (editable install)

```bash
git clone https://github.com/Viraj0518/Karna-GenAI-CLI.git
cd Karna-GenAI-CLI
pip install -e .
```

Optional extras:

```bash
# Accurate token counting (recommended)
pip install -e ".[tokens]"

# Web search/fetch capabilities
pip install -e ".[web]"

# All optional dependencies
pip install -e ".[all]"
```

### Method 2: One-line installers

**Linux / macOS / WSL:**
```bash
curl -fsSL https://raw.githubusercontent.com/Viraj0518/Karna-GenAI-CLI/main/install.sh | bash
```

**Windows** (cmd.exe or Windows Terminal -- NOT Git Bash):
```powershell
iwr https://raw.githubusercontent.com/Viraj0518/Karna-GenAI-CLI/main/install.ps1 | iex
```

Installer flags: `--version X.Y.Z`, `--force`, `--venv <path>` (sh only), `--dry-run`, `--help`.

Pin a version:
```bash
curl -fsSL https://raw.githubusercontent.com/Viraj0518/Karna-GenAI-CLI/main/install.sh | bash -s -- --version 0.1.2
```

Isolated venv (recommended):
```bash
curl -fsSL https://raw.githubusercontent.com/Viraj0518/Karna-GenAI-CLI/main/install.sh | bash -s -- --venv ~/.nellie-venv
```

### Method 3: Docker

```bash
docker build -t nellie .
docker run -it -e OPENROUTER_API_KEY=$OPENROUTER_API_KEY -v $(pwd):/workspace nellie
```

The Docker image runs as a non-root user (`karna`, uid 1000) with `/workspace` as the working directory.

---

## Configuration

### 1. Get an API key

The fastest way to start is with **OpenRouter** -- one key gives you access to 200+ models, including many free ones.

1. Sign up at [openrouter.ai](https://openrouter.ai)
2. Create a key at [openrouter.ai/keys](https://openrouter.ai/keys)
3. Export it:

```bash
export OPENROUTER_API_KEY="sk-or-v1-your-key-here"
```

Or use `nellie auth login`:

```bash
nellie auth login openrouter --key sk-or-v1-your-key-here
```

### 2. Set your model

```bash
# Best free coding model -- start here
nellie model set openrouter:qwen/qwen3-coder
```

<details>
<summary>Recommended free models</summary>

| Model | Context | Best for |
|-------|---------|----------|
| **Qwen3 Coder 480B** | 262K | Best free coding model -- start here |
| **Qwen3 Next 80B** | 262K | General reasoning |
| **GPT-OSS 120B** | 131K | OpenAI's open-weight model |
| **Nemotron-3 Super 120B** | 262K | NVIDIA, great for large files |
| **DeepSeek R1** | 164K | Deep reasoning |
| **Gemma 4 27B** | 262K | Google, supports images |
| **Llama 3.3 70B** | 66K | Proven GPT-4-level workhorse |

</details>

### 3. Verify

```bash
nellie --version
# nellie 0.1.0

nellie config show
# Shows your active model, provider, and settings
```

---

## First Run

```bash
cd your-project/
nellie
```

You'll enter the interactive REPL. Try these prompts:

1. **Explore:** `Read the README and explain what this project does`
2. **Search:** `Find all Python files that import requests`
3. **Analyze:** `What's the test coverage situation? Run pytest and summarize`
4. **Create:** `Write a utility function that validates email addresses`

Type `/help` to see all slash commands. Type `/exit` or `Ctrl+D` to quit.

---

## KARNA.md Setup for Teams

Initialize project-specific instructions:

```bash
cd your-project/
nellie init
```

This creates a `KARNA.md` file. Edit it to teach Nellie your project's conventions:

```markdown
# KARNA.md

## Stack
Python 3.11, Polars, DuckDB, FastAPI

## Conventions
- Use polars over pandas for new code
- SQL queries in queries/ as .sql files
- Tests mirror source structure

## Don't touch
- config/prod/ (production secrets)
- migrations/ (use alembic)
```

Nellie also reads `CLAUDE.md` and `.cursorrules` if they exist. See [[KARNA-md-Guide]] for the full reference.

---

---

## Beyond the REPL — other ways to run Nellie

The TUI is just one driver for the agent loop. Four more ship in the box:

```bash
# 1. REST + SSE server — any HTTP client can drive Nellie
pip install 'karna[rest]'
nellie serve --host 0.0.0.0 --port 3030
# → see [[REST-API]] for the 10 endpoints + SSE frame shape

# 2. ACP server — peer-to-peer agent↔agent via JSON-RPC stdio
nellie acp serve
# → see [[ACP-Server]] for methods + client examples

# 3. MCP server exposing Nellie's memory as 4 tools
nellie mcp serve-memory
# → see [[MCP-Memory]] for the Claude Desktop config stanza

# 4. Recipes — declarative YAML workflows
pip install 'karna[recipes]'
nellie run --recipe triage.yaml --param ticket_id=CDC-4021
# → see [[Recipes]] for the full YAML schema
```

---

## Next Steps

- [[Tools]] -- learn what tools Nellie has
- [[Slash-Commands]] -- master the REPL commands
- [[Skills]] -- create custom workflows
- [[Memory-System]] -- understand how Nellie learns your preferences
- [[REST-API]] / [[ACP-Server]] / [[Recipes]] / [[MCP-Memory]] -- drive Nellie from outside the TUI
