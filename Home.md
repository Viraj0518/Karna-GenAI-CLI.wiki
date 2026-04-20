# Nellie Wiki

**Nellie** is Karna's internal AI coding agent. It runs in your terminal, connects to any LLM, reads your codebase, writes code, runs commands, manages git, and learns your preferences across sessions. Zero telemetry. Runs locally. Costs pennies.

![Version](https://img.shields.io/badge/version-0.1.0-blue) ![Tests](https://img.shields.io/badge/tests-415%20passing-brightgreen) ![Python](https://img.shields.io/badge/python-3.10%2B-yellow) ![License](https://img.shields.io/badge/license-BSD--3--Clause-lightgrey)

---

## Quick Navigation

| Page | Description |
|------|-------------|
| [[Getting-Started]] | Installation, configuration, first run |
| [[Architecture]] | System design, module map, data flow |
| [[Agent-Loop]] | How the iterative tool-call cycle works |
| [[Tools]] | All 15 built-in tools + MCP integration |
| [[Skills]] | Extend Nellie with `.md` skill files |
| [[Memory-System]] | 4-type persistent memory across sessions |
| [[Providers]] | LLM provider configuration (OpenRouter, Anthropic, OpenAI, ...) |
| [[Subagents]] | Spawn independent agents with worktree isolation |
| [[Security]] | Permission system, path guards, secret scrubbing |
| [[Permissions]] | 3-tier ALLOW/ASK/DENY per-tool control |
| [[KARNA-md-Guide]] | Project-level instructions file |
| [[Configuration]] | config.toml reference, env vars, profiles |
| [[Slash-Commands]] | Complete REPL command reference |
| [[FAQ]] | Common issues and quick answers |

---

## Architecture Overview

```mermaid
graph LR
    A[CLI: nellie] --> B[Rich TUI / REPL]
    B --> C[Agent Loop]
    C --> D[Provider Layer]
    D --> E[LLM API]
    C --> F[Tool Execution]
    F --> G[15 Built-in Tools]
    F --> H[MCP Servers]
    C --> I[Context Manager]
    I --> J[KARNA.md / CLAUDE.md]
    I --> K[Memory System]
    I --> L[Skills]
    C --> M[Permission Check]
    C --> N[Safety Guards]

    style A fill:#3C73BD,color:#fff
    style C fill:#2D5A3D,color:#fff
    style D fill:#5B3A7A,color:#fff
    style F fill:#8B4513,color:#fff
```

---

## Key Features

- **Any model** -- OpenRouter (200+ models), Anthropic, OpenAI, Azure, Vertex AI, Bedrock, local/Ollama
- **15 tools** -- bash, read, write, edit, grep, glob, git, web search, web fetch, clipboard, image, notebook, monitor, task, MCP
- **Parallel tool execution** -- independent reads/greps run concurrently; writes are serialized for safety
- **Zero telemetry** -- nothing phones home, ever
- **Session persistence** -- SQLite-backed with full-text search (FTS5)
- **Cost tracking** -- per-session and cumulative, with budget alerts
- **Memory system** -- learns your preferences across sessions (user, feedback, project, reference)
- **Skills** -- extend Nellie with `.md` skill files for custom workflows
- **3-tier permissions** -- ALLOW/ASK/DENY per tool with regex pattern matching
- **Context compaction** -- auto-summarizes old messages when context fills up
- **Prompt caching** -- Anthropic cache_control headers (10% cost on cache hits)
- **Subagents** -- spawn independent agents with optional git worktree isolation
