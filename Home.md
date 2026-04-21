# Nellie Wiki

**Nellie** is Karna's internal AI coding agent — the CLI binary lives inside the `karna` Python package. It runs a streaming tool-use loop against any modern LLM provider, ships with 20 built-in tools, persists sessions and memory locally, and exposes a split-pane terminal UI with mid-stream steering.

This wiki tracks the `dev` branch on [Viraj0518/Karna-GenAI-CLI](https://github.com/Viraj0518/Karna-GenAI-CLI). The TUI fixes, security hardening, RAG, multi-agent comms, cron scheduler, and persona templates described here all live on `dev` (and the open PR #44 branch). They are **not** on `main` yet — every link below points at `blob/dev/...` or `tree/dev/...`.

Start with [Getting Started](./Development) if you want to run it, [Architecture](./Architecture) if you want to understand it, or [Tools Reference](./Tools-Reference) if you want to know what it can do.

---

## Pages

| Page | What's inside |
|------|---------------|
| [Architecture](./Architecture) | Agent loop, tool dispatch, provider abstraction, sessions, memory, compaction |
| [Tools Reference](./Tools-Reference) | Every built-in tool (20), with signatures and code links |
| [Security Model](./Security-Model) | Path/SSRF/secret guards, notebook sandboxing, DB DSN rejection, comms caps |
| [Subsystems](./Subsystems) | RAG, multi-agent comms, cron scheduler, persona templates |
| [TUI Guide](./TUI-Guide) | Keybindings, status bar, Esc vs Ctrl-C, queued-message indicator, scroll model |
| [CC Component Library](./CC-Component-Library) | 11-module Rich port of Claude Code's TUI chrome — chat, markdown, diffs, status, spinners, permissions, pickers, search, tasks, input, dialogs |
| [Development](./Development) | Install, test, lint, build, contributing new tools |

---

## See also

- [README](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/README.md) — repo-level overview + install commands
- [LICENSE](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/LICENSE.md) — proprietary license
- [Open pull requests](https://github.com/Viraj0518/Karna-GenAI-CLI/pulls) — including the TUI/security work in PR #44
- [CONTRIBUTING](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/CONTRIBUTING.md) — contributor guidelines
- [CHANGELOG](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/CHANGELOG.md) — release notes
