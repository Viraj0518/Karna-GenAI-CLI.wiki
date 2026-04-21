# Architecture

Nellie is a streaming tool-use agent with five clearly separated layers: the **agent loop** drives iteration, the **provider layer** abstracts the LLM API, **tools** are the agent's effectors, **sessions** persist conversation state to SQLite, and **memory/compaction** keep the context window from blowing up. This page walks through each in the order the code runs. Four **driver surfaces** wrap the same agent loop for different consumers — TUI (interactive), REST + SSE (HTTP clients), MCP (tool-server), and ACP (peer agents) — see the [Subsystems](./Subsystems) page and the dedicated [[REST-API]], [[ACP-Server]], [[Recipes]], and [[MCP-Memory]] pages for the new wrappers.

## System-wide view

The full architecture at a glance — every major component, grouped by layer:

```mermaid
flowchart TB
    subgraph CLI["CLI Layer"]
        entry["nellie (typer)"]
        repl["Rich TUI / REPL"]
        slash["Slash Commands"]
    end

    subgraph Agent["Agent Loop"]
        loop["agent_loop / agent_loop_sync"]
        compact["Auto-Compaction"]
        circuit["Circuit Breaker"]
        loopdet["Loop Detection"]
    end

    subgraph Provider["Provider Layer"]
        router["Provider Router"]
        or["OpenRouter"]
        anth["Anthropic"]
        oai["OpenAI"]
        az["Azure"]
        loc["Local/Ollama"]
        vert["Vertex AI"]
        bed["Bedrock"]
        fo["Failover / MoA"]
        cache["Prompt Cache"]
    end

    subgraph Tools["Tool Execution"]
        dispatch["Parallel/Sequential Dispatch"]
        bash["bash"]
        read["read"]
        write["write"]
        edit["edit"]
        grep["grep"]
        glob["glob"]
        git["git"]
        ws["web_search"]
        wf["web_fetch"]
        browser["browser"]
        db["db"]
        nb["notebook"]
        mon["monitor"]
        task["task"]
        mcp["MCP"]
        comms["comms"]
    end

    subgraph Context["Context Injection"]
        ctx["ContextManager"]
        karna_md["KARNA.md"]
        memory["Memory System"]
        skills["Skills"]
    end

    subgraph Safety["Safety &amp; Permissions"]
        perm["PermissionManager<br/>ALLOW / ASK / DENY"]
        guards["Security Guards<br/>path · SSRF · scrub"]
        hooks["Hook Dispatcher<br/>Pre/Post ToolUse"]
    end

    entry --> repl
    repl --> slash
    repl --> loop
    loop --> router
    router --> or & anth & oai & az & loc & vert & bed & fo
    router --> cache
    loop --> dispatch
    dispatch --> bash & read & write & edit & grep & glob & git & ws & wf & browser & db & nb & mon & task & mcp & comms
    loop --> compact
    compact --> circuit
    loop --> loopdet
    loop --> ctx
    ctx --> karna_md & memory & skills
    dispatch --> perm
    dispatch --> guards
    loop --> hooks

    classDef surface fill:#3C73BD,stroke:#1a4780,color:#fff
    classDef core fill:#5A8FCC,stroke:#3C73BD,color:#fff
    classDef subsys fill:#E8EEF5,stroke:#5A8FCC,color:#333
```

## Turn-by-turn sequence

What actually happens when the user hits Enter on a prompt:

```mermaid
sequenceDiagram
    participant U as User
    participant REPL as TUI / REPL
    participant CTX as ContextManager
    participant AL as Agent Loop
    participant P as Provider
    participant LLM as LLM API
    participant TE as Tool Executor
    participant T as Tool

    U->>REPL: Types prompt
    REPL->>CTX: Assemble context
    CTX->>CTX: Load KARNA.md + CLAUDE.md
    CTX->>CTX: Inject memories
    CTX->>CTX: Inject active skills
    REPL->>AL: Start agent_loop(conversation, tools)

    loop Until no tool_calls or max_iterations
        AL->>AL: Check auto-compaction trigger
        AL->>P: Stream messages + tool defs
        P->>LLM: API call (with retry/backoff)
        LLM-->>P: Stream events
        P-->>AL: StreamEvent (text deltas, tool calls)
        AL-->>REPL: Forward text deltas (live render)

        alt Model requests tool calls
            AL->>AL: Detect tool loops
            AL->>TE: Execute tool calls
            TE->>TE: Partition parallel vs sequential

            par Read-only tools (parallel)
                TE->>T: grep, glob, read, web_fetch
            end

            loop Sequential tools (one at a time)
                TE->>TE: Permission check (ALLOW/ASK/DENY)
                TE->>TE: Safety check (path, SSRF, secrets)
                TE->>T: bash, write, edit, db
            end

            T-->>TE: Tool results
            TE-->>AL: Append to conversation
        end
    end

    AL-->>REPL: Final assistant message
    REPL->>REPL: Auto-extract memories
    REPL-->>U: Render response
```

## System-prompt assembly

Before every provider call, the system prompt is rebuilt from seven independent sources so project context, memory, skills, and git state all ride into the model together:

```mermaid
flowchart TB
    BASE["Base system prompt"]:::core
    KMD["KARNA.md content"]:::subsys
    CMD["CLAUDE.md / .cursorrules"]:::subsys
    MEM["Memory index + bodies"]:::subsys
    SKL["Active skill instructions"]:::subsys
    GIT["Git repo state"]:::subsys
    ENV["Environment metadata"]:::subsys

    BASE & KMD & CMD & MEM & SKL & GIT & ENV --> FINAL["Final System Prompt"]:::surface
    FINAL --> PROV["Provider API Call"]:::core

    classDef surface fill:#3C73BD,stroke:#1a4780,color:#fff
    classDef core fill:#5A8FCC,stroke:#3C73BD,color:#fff
    classDef subsys fill:#E8EEF5,stroke:#5A8FCC,color:#333
```

## Agent loop

The heart of the system is [`agent_loop`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/agents/loop.py#L484) in [karna/agents/loop.py](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/agents/loop.py). It's an async generator that yields `StreamEvent`s so the caller (the TUI, the cron runner, a subagent) can consume text deltas and tool calls in real time without waiting for the full turn to finish.

Each iteration: (1) call the provider with the current conversation, (2) stream text + tool-call events to the caller, (3) if the model requested any tools, execute them via [`_execute_tool_calls`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/agents/loop.py#L193) — independent reads run concurrently, tools marked `sequential=True` (bash, write, edit, db) are serialised — and (4) append the results and loop. The loop terminates when the model returns no tool calls or when `max_iterations` (default 25) is hit.

Several robustness behaviours live in this module: transient provider errors retry with jittered backoff ([`_call_provider_with_retry`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/agents/loop.py#L404)), repeated-identical tool calls are detected as a loop ([`_detect_tool_loop`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/agents/loop.py#L347)), context overflow triggers truncation ([`_truncate_messages_to_fit`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/agents/loop.py#L380)), and when a `Compactor` is supplied the loop auto-compacts at 80% of the context window ([`_maybe_auto_compact`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/agents/loop.py#L64)).

Autonomous and parallel variants live next door: [`karna/agents/autonomous.py`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/agents/autonomous.py) for unattended runs, [`karna/agents/parallel.py`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/agents/parallel.py) for fan-out, and [`karna/agents/subagent.py`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/agents/subagent.py) for the spawned-agent path used by the `task` tool.

## Tool dispatch

Tools inherit from [`BaseTool`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tools/base.py#L16) which defines four required class attributes: `name`, `description`, `parameters` (JSON Schema), and `execute()`. The `sequential: bool = False` flag marks tools that must never run concurrently — honoured by the loop's executor.

`BaseTool` knows how to serialise itself to both OpenAI function-call envelopes ([`to_openai_tool`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tools/base.py#L52)) and Anthropic tool-use blocks ([`to_anthropic_tool`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tools/base.py#L67)). The build step in [`_build_tool_defs`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/agents/loop.py#L304) picks the right envelope per provider.

Argument parsing is tolerant: [`_parse_tool_arguments`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/agents/loop.py#L320) repairs malformed JSON where it can rather than propagating the error back to the model. See [Tools Reference](./Tools-Reference) for the full tool list.

The dispatcher splits incoming tool calls by the `sequential` flag and runs the two groups accordingly — independent reads fan out in parallel, mutating tools are serialised behind a lock:

```mermaid
flowchart LR
    CALLS["Tool calls from model"]:::core --> SPLIT{"sequential flag?"}
    SPLIT -->|False<br/>read/grep/glob/web_fetch/...| PAR["Run concurrently<br/>asyncio.gather"]:::good
    SPLIT -->|True<br/>bash/write/edit/db| SEQ["Run one at a time<br/>serialised"]:::bad
    PAR --> MERGE["Merge results in call order"]:::subsys
    SEQ --> MERGE
    MERGE --> APPEND["Append to conversation<br/>loop iterates"]:::core

    classDef surface fill:#3C73BD,stroke:#1a4780,color:#fff
    classDef core fill:#5A8FCC,stroke:#3C73BD,color:#fff
    classDef subsys fill:#E8EEF5,stroke:#5A8FCC,color:#333
    classDef bad fill:#E57373,stroke:#C62828,color:#fff
    classDef good fill:#81C784,stroke:#2E7D32,color:#fff
```

## Provider abstraction

All LLM traffic goes through [`BaseProvider`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/providers/base.py#L112), which defines a streaming `complete()` interface + token accounting. Concrete implementations cover the real-world set: [Anthropic](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/providers/anthropic.py), [OpenAI](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/providers/openai.py), [OpenRouter](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/providers/openrouter.py), [Azure](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/providers/azure.py), [Vertex](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/providers/vertex.py), [Bedrock](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/providers/bedrock.py), and a [local](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/providers/local.py) (Ollama-compatible) backend.

Two wrappers add cross-provider behaviour: [`CostAwareRouterProvider`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/providers/router.py#L53) routes a single logical request to a tiered cascade of providers based on cost and raises [`AllTiersExhaustedError`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/providers/router.py#L49) only when every tier has failed, while [`karna/providers/failover.py`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/providers/failover.py) handles transient outages. Prompt caching (Anthropic `cache_control`) is centralised in [`karna/providers/caching.py`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/providers/caching.py). A Mixture-of-Agents variant lives in [`karna/providers/moa.py`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/providers/moa.py).

Retry/backoff helpers are shared across providers in [`karna/providers/_retry.py`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/providers/_retry.py) — including `Retry-After` header parsing for 429s.

## Session persistence

Conversations survive across runs via SQLite. [`SessionDB`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/sessions/db.py#L26) in [karna/sessions/db.py](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/sessions/db.py) owns schema + indexing, and the store is FTS5-backed so the session picker in the TUI can full-text search across old turns. Each turn is persisted with its provider, model, token counts, and cost.

Cost accounting runs in parallel: [`CostTracker`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/sessions/cost.py#L71) accumulates per-session totals driven by [`compute_cost`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/sessions/cost.py#L43), which looks up current model pricing. The TUI status bar reads from the tracker every render tick.

## Memory

Memory is the cross-session knowledge layer. [`MemoryManager`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/memory/manager.py#L151) in [karna/memory/manager.py](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/memory/manager.py) owns the on-disk layout: a `MEMORY.md` index file plus individual topic files, each with YAML frontmatter parsed by [`_parse_frontmatter`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/memory/manager.py#L40) and staleness-warned by [`_staleness_warning`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/memory/manager.py#L103) when a file sits unread for >7 days.

Two complementary surfaces sit on top. [`UserProfile`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/memory/profile.py#L68) tracks normalised [`Fact`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/memory/profile.py#L35) entries extracted from conversations by the [`MemoryExtractor`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/memory/extractor.py#L136) (rate-limited by [`_RateLimiter`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/memory/extractor.py#L111)). [`Memdir`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/memory/memdir.py#L125) is a maildir-style store for [`Memory`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/memory/memdir.py#L44) entries — useful when you want a linear log of remembered items rather than curated topic files.

## Compaction

When a conversation approaches the context-window budget, [`should_compact`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/compaction/compactor.py#L83) triggers an LLM-driven summary of the oldest messages. [`auto_compact`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/compaction/compactor.py#L123) formats the discarded middle with [`_format_middle`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/compaction/compactor.py#L95), asks a cheap model to summarise, and splices the summary back into the conversation.

The [`Compactor`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/compaction/compactor.py#L215) class bundles this as an injectable dependency of `agent_loop` — so tests can use a fake compactor, and the cron runner can configure a different budget than the interactive REPL. Failures raise [`CompactionError`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/compaction/compactor.py#L52), which the loop catches and degrades to truncation.

## Driver surfaces (wrappers around the agent loop)

The same `agent_loop` is driven by four independent entry points. Each adds session scoping, a transport, and a notification/event envelope appropriate to its consumer.

- **TUI REPL** — `karna/tui/repl.py`, launched by `nellie` (no subcommand). Interactive, human-facing.
- **REST + SSE** — `karna/rest_server/`, launched by `nellie serve`. 10 endpoints (`/health`, `/v1/tools`, session CRUD, `POST /v1/sessions/{id}/messages`, `GET /v1/sessions/{id}/events` SSE). Covered on [[REST-API]].
- **ACP (Agent Client Protocol)** — `karna/acp_server/`, launched by `nellie acp serve`. JSON-RPC 2.0 over stdio for peer agents (another Nellie, an IDE plugin, a test harness). Covered on [[ACP-Server]].
- **MCP (Model Context Protocol)** — `karna/mcp_server/`, launched by `nellie mcp serve`. Exposes a single `nellie_agent` tool to any MCP host (Claude Desktop, Goose, …). A separate **Memory MCP** server (`nellie mcp serve-memory`) exposes Nellie's persistent memory as four tools (`memory_list/get/save/delete`) — see [[MCP-Memory]].

All four wrappers share the tool registry and the `Conversation` model; what differs is the transport and the event envelope. Tools get scoped to a session's `workspace` so concurrent sessions don't clobber each other's write/edit allowed_roots or bash cwd.

The [[Recipes]] page covers the declarative YAML layer that feeds the agent loop without any of these wrappers — `nellie run --recipe <file>` loads a recipe, resolves parameters through Jinja2, filters tools to the recipe's allowlist, and dispatches one turn.
