# Nellie Wiki

**Nellie** is Karna's internal AI coding agent — the CLI binary lives inside the `karna` Python package. It runs a streaming tool-use loop against any modern LLM provider, ships with 20 built-in tools, persists sessions and memory locally, and exposes a split-pane terminal UI with mid-stream steering.

This wiki tracks the `dev` branch on [Viraj0518/Karna-GenAI-CLI](https://github.com/Viraj0518/Karna-GenAI-CLI). The TUI fixes, security hardening, RAG, multi-agent comms, cron scheduler, and persona templates described here all live on `dev` (and the open PR #44 branch). They are **not** on `main` yet — every link below points at `blob/dev/...` or `tree/dev/...`.

Start with [Getting Started](./Development) if you want to run it, [Architecture](./Architecture) if you want to understand it, or [Tools Reference](./Tools-Reference) if you want to know what it can do.

At a glance, the same agent loop sits behind five independent surfaces, and every surface shares the tool registry, session store, and provider layer:

```mermaid
flowchart TB
    TUI["TUI REPL<br/>nellie"]:::surface
    REST["REST + SSE<br/>nellie serve"]:::surface
    ACP["ACP server<br/>nellie acp serve"]:::surface
    MCP["MCP server<br/>nellie mcp serve"]:::surface
    REC["Recipes<br/>nellie run --recipe"]:::surface

    LOOP["agent_loop<br/>karna/agents/loop.py"]:::core

    TOOLS["20 built-in tools"]:::subsys
    SESS["Sessions (SQLite + FTS5)"]:::subsys
    MEM["Memory + RAG"]:::subsys
    PROV["Provider layer<br/>Anthropic / OpenAI / OpenRouter /<br/>Azure / Vertex / Bedrock / Local"]:::subsys
    ROUTER["Cost-aware router<br/>+ failover"]:::subsys

    TUI --> LOOP
    REST --> LOOP
    ACP --> LOOP
    MCP --> LOOP
    REC --> LOOP

    LOOP --> TOOLS
    LOOP --> SESS
    LOOP --> MEM
    LOOP --> ROUTER
    ROUTER --> PROV

    classDef surface fill:#3C73BD,stroke:#1a4780,color:#fff
    classDef core fill:#5A8FCC,stroke:#3C73BD,color:#fff
    classDef subsys fill:#E8EEF5,stroke:#5A8FCC,color:#333
    classDef bad fill:#E57373,stroke:#C62828,color:#fff
    classDef good fill:#81C784,stroke:#2E7D32,color:#fff
```

---

## Pages

| Page | What's inside |
|------|---------------|
| [Architecture](./Architecture) | Agent loop, tool dispatch, provider abstraction, sessions, memory, compaction |
| [Tools Reference](./Tools-Reference) | Every built-in tool (20), with signatures and code links |
| [Security Model](./Security-Model) | Path/SSRF/secret guards, notebook sandboxing, DB DSN rejection, comms caps |
| [Subsystems](./Subsystems) | RAG, multi-agent comms, cron scheduler, persona templates |
| [TUI Guide](./TUI-Guide) | Keybindings, status bar, Esc vs Ctrl-C, queued-message indicator, scroll model |
| [TUI Component Library](./TUI-Components) | 11-module Rich port of Rich-based TUI chrome — chat, markdown, diffs, status, spinners, permissions, pickers, search, tasks, input, dialogs |
| [Development](./Development) | Install, test, lint, build, contributing new tools |

---

## See also

- [README](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/README.md) — repo-level overview + install commands
- [LICENSE](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/LICENSE.md) — proprietary license
- [Open pull requests](https://github.com/Viraj0518/Karna-GenAI-CLI/pulls) — including the TUI/security work in PR #44
- [CONTRIBUTING](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/CONTRIBUTING.md) — contributor guidelines
- [CHANGELOG](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/CHANGELOG.md) — release notes
