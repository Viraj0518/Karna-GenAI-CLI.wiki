# Subsystems

Nellie's subsystems break into two groups. The first group (**RAG, comms, cron, persona templates**) lives outside the agent loop and supplies it with context or schedules. The second group (**REST server, ACP server, Recipes, Memory MCP**) wraps the agent loop as a driver surface for external consumers — each has its own page: [[REST-API]], [[ACP-Server]], [[Recipes]], [[MCP-Memory]].

The four context-feeding subsystems all sit parallel to the agent loop — each one injects or schedules, none of them owns the turn:

```mermaid
flowchart TB
    Loop["Agent Loop<br/>(turn → tool → turn)"]:::core

    subgraph Context["Context feeders"]
        direction LR
        RAG["RAG<br/>karna/rag/<br/>top-k chunks → system msg"]:::subsys
        Templates["Persona templates<br/>templates/KARNA*.md<br/>project instructions"]:::subsys
    end

    subgraph Schedulers["Schedulers & channels"]
        direction LR
        Comms["Multi-agent comms<br/>karna/comms/<br/>file-based inbox"]:::subsys
        Cron["Cron scheduler<br/>karna/cron/<br/>fires recipes on schedule"]:::subsys
    end

    RAG -- "inject_rag_context" --> Loop
    Templates -- "system prompt" --> Loop
    Comms -- "send/check/read/reply tool" --> Loop
    Cron -- "scheduled runs" --> Loop

    classDef surface fill:#3C73BD,stroke:#1a4780,color:#fff
    classDef core fill:#5A8FCC,stroke:#3C73BD,color:#fff
    classDef subsys fill:#E8EEF5,stroke:#5A8FCC,color:#333
```

## RAG

[`karna/rag/`](https://github.com/Viraj0518/Karna-GenAI-CLI/tree/dev/karna/rag) is a local knowledge-store subsystem built around a [`KnowledgeStore`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/rag/store.py#L362) that embeds and retrieves document chunks. It supports two backends: a zero-dependency JSON-on-disk store ([`_JSONBackend`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/rag/store.py#L162)) and a Chroma-based vector store ([`_ChromaBackend`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/rag/store.py#L267), opt-in via `pip install karna[rag]`). Embeddings come from either a TF-IDF fallback ([`TFIDFEmbedder`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/rag/embedder.py#L57)) or sentence-transformers ([`SentenceTransformerEmbedder`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/rag/embedder.py#L136)); [`get_embedder`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/rag/embedder.py#L166) picks the best one available. The chunker ([`chunk_text`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/rag/chunker.py#L60), [`chunk_file`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/rag/chunker.py#L165)) splits on paragraph boundaries with line-number metadata so retrieved chunks can link back to source. [`inject_rag_context`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/rag/context.py#L87) is the agent-loop hook that prepends top-k matches as system context before each turn.

## Multi-agent comms

[`karna/comms/`](https://github.com/Viraj0518/Karna-GenAI-CLI/tree/dev/karna/comms) is the file-based inbox used by the `comms` tool to let agents send messages to each other. [`AgentInbox`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/comms/inbox.py#L43) owns per-agent directories under a comms root, and messages are serialised as [`AgentMessage`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/comms/message.py#L25) dataclasses with `from`/`to`/`subject`/`body`/timestamps. Agent names are validated by [`_validate_agent_name`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/comms/inbox.py#L34) to prevent path-traversal via the inbox directory. The LLM-facing surface is the [`comms` tool](./Tools-Reference#comms--inter-agent-messaging) with `send`/`check`/`read`/`reply` actions and a 1 MB body cap.

## Cron scheduler

[`karna/cron/`](https://github.com/Viraj0518/Karna-GenAI-CLI/tree/dev/karna/cron) is the scheduled-job subsystem. [`CronScheduler`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/cron/scheduler.py#L36) ties together storage, execution, and the daemon loop; storage comes in two flavours, a TOML-backed [`CronStore`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/cron/store.py#L60) for the canonical index and a YAML-per-job [`YAMLJobStore`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/cron/jobs.py#L32) for human-editable job files. Cron expression parsing lives in [`parse_expression`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/cron/expression.py#L161) / [`CronSpec`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/cron/expression.py#L69), with [`next_fire_time`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/cron/expression.py#L194) doing the walk to the next match. The daemon ([`run_daemon`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/cron/daemon.py#L30)) polls via [`scan_and_fire`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/cron/runner.py#L94), which calls [`run_job`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/cron/runner.py#L68) on each due [`CronJob`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/cron/store.py#L28). Requires the `karna[cron]` extra (croniter + pyyaml).

## Persona templates

[`templates/`](https://github.com/Viraj0518/Karna-GenAI-CLI/tree/dev/templates) ships five seed personas that users drop in as `KARNA.md` at the root of a project to specialise Nellie's behaviour for a domain. The files are plain markdown instruction sets — pick the closest one, copy it, tweak it.

- [KARNA.md](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/templates/KARNA.md) — the generic baseline persona.
- [KARNA-engineering.md](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/templates/KARNA-engineering.md) — software-engineering focus: tests-first, commit hygiene, refactoring discipline.
- [KARNA-research.md](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/templates/KARNA-research.md) — research/notebook/paper-reading focus.
- [KARNA-data-science.md](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/templates/KARNA-data-science.md) — DS workflow: reproducibility, notebooks, pandas conventions.
- [KARNA-bd.md](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/templates/KARNA-bd.md) — business-development persona.
- [KARNA-health-comms.md](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/templates/KARNA-health-comms.md) — health communications persona.

## REST + SSE server

[`karna/rest_server/`](https://github.com/Viraj0518/Karna-GenAI-CLI/tree/claude/alpha-nellie-rest-20260420/karna/rest_server) wraps the agent loop as a FastAPI app so any HTTP client can drive Nellie — desktop apps, web UIs, CI jobs. Launched by `nellie serve`. Sessions are in-memory per-process; each owns its own `Conversation` plus an `asyncio.Queue` of events that the `/v1/sessions/{id}/events` SSE endpoint drains. Workspace scoping flows through to the tools (bash cwd, write/edit allowed_roots). Optional extra: `pip install 'karna[rest]'`. See [[REST-API]] for the endpoint contract, SSE frame shape, and a client example.

## ACP server (Agent Client Protocol)

[`karna/acp_server/`](https://github.com/Viraj0518/Karna-GenAI-CLI/tree/claude/alpha-nellie-rest-20260420/karna/acp_server) is a JSON-RPC 2.0 server over stdio for **agent↔agent** conversation. Distinct from MCP (host↔extension); ACP lets a peer agent open a session and stream user prompts through Nellie while receiving `session/update` notifications in real time. Launched by `nellie acp serve`. Windows stdin reads hand off to a thread executor (ProactorEventLoop can't `connect_read_pipe(sys.stdin)`). See [[ACP-Server]] for methods, notification kinds, and integration recipes.

## Recipe engine

[`karna/recipes/`](https://github.com/Viraj0518/Karna-GenAI-CLI/tree/claude/alpha-nellie-rest-20260420/karna/recipes) is the declarative YAML layer. A recipe bundles instructions + typed parameter schema + tool allowlist + model pin + optional schedule. Jinja2 with `StrictUndefined` catches missing variables at render time, with a `{{var}}`-only fallback when Jinja2 isn't installed. Launched by `nellie run --recipe <path> --param k=v …`. See [[Recipes]] for the YAML schema and sub-recipe plumbing.

## Memory MCP server

[`karna/mcp_server/memory_server.py`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/6533f80/karna/mcp_server/memory_server.py) (commit `6533f80` on `claude/gamma-nellie-surfaces-20260420`) exposes Nellie's persistent memory as four MCP tools: `memory_list`, `memory_get`, `memory_save`, `memory_delete`. Launched by `nellie mcp serve-memory`. See [[MCP-Memory]] for tool definitions and a Claude Desktop config stanza. **Note:** gamma's G4 follow-up commit `1e2f353` inadvertently reverted this module; recovery is scheduled before the gamma branch merges into `dev`.
