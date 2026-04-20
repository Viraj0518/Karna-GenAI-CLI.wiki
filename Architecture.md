# Architecture

Nellie is structured as a layered system: the CLI/TUI surface drives an agent loop that coordinates provider calls and tool execution, with context injection, permissions, and safety guards at each boundary.

---

## High-Level Architecture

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
        fo["Failover"]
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
        clip["clipboard"]
        img["image"]
        nb["notebook"]
        mon["monitor"]
        task["task"]
        mcp["MCP"]
    end

    subgraph Context["Context Injection"]
        ctx["ContextManager"]
        karna_md["KARNA.md"]
        memory["Memory System"]
        skills["Skills"]
    end

    subgraph Safety["Safety & Permissions"]
        perm["PermissionManager"]
        guards["Security Guards"]
        hooks["Hook Dispatcher"]
    end

    entry --> repl
    repl --> slash
    repl --> loop
    loop --> router
    router --> or & anth & oai & az & loc & vert & bed & fo
    router --> cache
    loop --> dispatch
    dispatch --> bash & read & write & edit & grep & glob & git & ws & wf & clip & img & nb & mon & task & mcp
    loop --> compact
    compact --> circuit
    loop --> loopdet
    loop --> ctx
    ctx --> karna_md & memory & skills
    dispatch --> perm
    dispatch --> guards
    loop --> hooks

    style CLI fill:#3C73BD,color:#fff
    style Agent fill:#2D5A3D,color:#fff
    style Provider fill:#5B3A7A,color:#fff
    style Tools fill:#8B4513,color:#fff
    style Context fill:#1A5276,color:#fff
    style Safety fill:#7B241C,color:#fff
```

---

## Module Map

```
karna/
|-- cli.py              Entry point, typer app with 14+ commands
|-- config.py           KarnaConfig (Pydantic model, TOML-backed)
|-- models.py           Message, ToolCall, ToolResult, Conversation, Usage, StreamEvent
|-- init.py             Project initialization (nellie init)
|
|-- agents/
|   |-- loop.py         Core agent loop (streaming + sync, parallel tool dispatch)
|   |-- subagent.py     SubAgent spawning, worktree isolation, message passing
|   |-- safety.py       Pre-tool-use safety checks
|
|-- providers/
|   |-- base.py         BaseProvider ABC (complete + stream + list_models)
|   |-- openrouter.py   OpenRouter (200+ models, streaming SSE)
|   |-- anthropic.py    Anthropic (prompt caching, cache_control)
|   |-- openai.py       OpenAI
|   |-- azure.py        Azure OpenAI
|   |-- local.py        Local endpoints (Ollama, vLLM, etc.)
|   |-- vertex.py       Google Vertex AI
|   |-- bedrock.py      AWS Bedrock
|   |-- failover.py     Multi-credential failover
|   |-- moa.py          Mixture-of-Agents
|   |-- router.py       Cost-aware router
|   |-- caching.py      Prompt cache helper (Anthropic cache_control)
|   |-- _retry.py       Exponential backoff retry logic
|
|-- tools/
|   |-- base.py         BaseTool ABC (name, description, parameters, execute)
|   |-- bash.py         Shell command execution
|   |-- read.py         File reading
|   |-- write.py        File creation/overwrite
|   |-- edit.py         Find-and-replace editing
|   |-- grep.py         Regex content search
|   |-- glob.py         File pattern matching
|   |-- git_ops.py      Git operations
|   |-- web_search.py   Web search
|   |-- web_fetch.py    Web page fetching + extraction
|   |-- clipboard.py    System clipboard read/write
|   |-- image.py        Image viewing (multimodal)
|   |-- notebook.py     Jupyter notebook read/edit
|   |-- monitor.py      Background process monitoring
|   |-- task.py         In-session task tracking
|   |-- mcp.py          MCP server client
|   |-- voice.py        Voice input (experimental)
|
|-- context/
|   |-- manager.py      Context window assembly, project detection
|
|-- memory/
|   |-- manager.py      MemoryManager (CRUD, search, prompt injection)
|   |-- extractor.py    Auto-extraction via pattern detection
|   |-- types.py        MemoryType enum, MemoryEntry model
|   |-- prompts.py      Memory-related prompt templates
|   |-- index.py        MEMORY.md index management
|   |-- memdir.py       Memory directory helpers
|   |-- profile.py      User profile extraction
|
|-- skills/
|   |-- loader.py       Skill model, SkillManager, frontmatter parser
|
|-- permissions/
|   |-- manager.py      PermissionManager (3-tier ALLOW/ASK/DENY)
|
|-- security/
|   |-- guards.py       Path traversal, SSRF, secret scrub, dangerous cmd
|   |-- scrub.py        Memory-specific secret scrubbing
|
|-- compaction/
|   |-- compactor.py    Auto-summarization with circuit breaker
|   |-- prompts.py      Compaction prompt templates
|
|-- hooks/
|   |-- __init__.py     HookDispatcher, HookType, HookResult
|
|-- sessions/
|   |-- db.py           SQLite FTS5 session persistence
|   |-- cost.py         Per-session cost tracking
|
|-- tokens/
|   |-- counter.py      Token counting (tiktoken or fallback)
|
|-- auth/
|   |-- credentials.py  Credential store + multi-key pool rotation
|
|-- prompts/
|   |-- __init__.py     System prompt builder, per-model adaptations
|
|-- tui/
|   |-- repl.py         Rich REPL main loop
|   |-- slash.py        Slash command handler
|   |-- input.py        Prompt toolkit input
|   |-- output.py       Streaming output rendering
|   |-- banner.py       Welcome banner
|   |-- design_tokens.py  Color palette
|   |-- themes.py       Theme definitions
|   |-- diff.py         Diff rendering
|   |-- icons.py        Unicode icon set
|   |-- vim.py          Vim keybinding support
|
|-- cron/
|   |-- expression.py   Cron expression parser
|   |-- store.py        Job persistence
|   |-- runner.py       Scan and fire due jobs
|
|-- server/             HTTP gateway (experimental)
```

---

## Data Flow: User Prompt to Response

```mermaid
sequenceDiagram
    participant U as User
    participant REPL as TUI/REPL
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
                TE->>T: grep, glob, read
            end
            
            loop Sequential tools (one at a time)
                TE->>TE: Permission check (ALLOW/ASK/DENY)
                TE->>TE: Safety check (path, SSRF, secrets)
                TE->>T: bash, write, edit
            end
            
            T-->>TE: Tool results
            TE-->>AL: Append to conversation
        end
    end
    
    AL-->>REPL: Final assistant message
    REPL->>REPL: Auto-extract memories
    REPL-->>U: Render response
```

---

## Tool Execution Model

```mermaid
flowchart LR
    TC[Tool Calls from Model] --> R[Resolution Phase]
    R --> |Unknown tool| ERR1[Immediate Error]
    R --> |Malformed JSON| ERR2[Parse Error]
    R --> |Valid| PART[Partition]
    
    PART --> |sequential=False| PAR[asyncio.gather]
    PART --> |sequential=True| SEQ[One-at-a-time]
    
    PAR --> |read, grep, glob| RES[Results]
    SEQ --> |bash, write, edit| RES
    ERR1 --> RES
    ERR2 --> RES
    
    RES --> ORD[Return in original order]
```

Tools with `sequential = True` (bash, write, edit) are always executed one-at-a-time to prevent race conditions on shared state (filesystem, cwd). Read-only tools (read, grep, glob) run concurrently via `asyncio.gather`.

---

## Context Injection Pipeline

```mermaid
flowchart TB
    SP[System Prompt Builder] --> BASE[Base system prompt]
    SP --> KMD[KARNA.md content]
    SP --> CMD[CLAUDE.md / .cursorrules]
    SP --> MEM[Memory index + bodies]
    SP --> SKL[Active skill instructions]
    SP --> GIT[Git repo state]
    SP --> ENV[Environment metadata]
    
    BASE & KMD & CMD & MEM & SKL & GIT & ENV --> FINAL[Final System Prompt]
    FINAL --> PROV[Provider API Call]
```

The context manager assembles the full system prompt by detecting project config files (KARNA.md, CLAUDE.md, `.cursorrules`, `.github/copilot-instructions.md`), loading the memory index, injecting active skill instructions, and adding git repo awareness -- all within a configurable token budget.
