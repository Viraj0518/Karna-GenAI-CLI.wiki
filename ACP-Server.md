# ACP Server

**Agent Client Protocol** (ACP) is JSON-RPC 2.0 over stdio for **agent↔agent** communication. Nellie's ACP server lets a peer agent — another Nellie instance, an IDE plugin, a test harness, an orchestrator — open a session, stream user prompts, and consume tool-use events as notifications.

> **ACP vs. MCP in one line:** MCP is host↔extension (the IDE drives a tool server). ACP is peer↔peer (one agent drives another agent). Nellie ships both, because they solve different problems.

Source: [`karna/acp_server/server.py`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/claude/alpha-nellie-rest-20260420/karna/acp_server/server.py).

## Launch

```bash
nellie acp serve
```

Server name `nellie-acp`, version `0.1.0`, protocol version `2024-11-05` (same handshake string as MCP). Stdin-read runs in a thread executor so the same code works on Windows (ProactorEventLoop can't `connect_read_pipe(sys.stdin)`).

## Client config

Any ACP-speaking client connects with a launch spec like:

```json
{ "command": "nellie", "args": ["acp", "serve"] }
```

The full lifecycle of an ACP session — handshake, session creation, streaming prompt, optional cancel, and shutdown:

```mermaid
sequenceDiagram
    participant Peer as Peer Agent
    participant ACP as nellie acp serve
    participant Loop as Agent Loop

    Peer->>ACP: initialize
    ACP-->>Peer: {protocolVersion, capabilities}
    Peer->>ACP: session/new {workspace, model}
    ACP-->>Peer: {session_id}
    Peer->>ACP: session/prompt {session_id, prompt}
    ACP->>Loop: run turn
    loop while streaming
        Loop-->>ACP: chunk
        ACP--)Peer: session/update (text | tool_call | tool_result)
    end
    opt user aborts
        Peer->>ACP: session/cancel
        ACP--)Peer: session/update (cancelled)
    end
    ACP-->>Peer: {text, halt, errors}
    Peer->>ACP: shutdown
    ACP-->>Peer: {}
```

## Methods

Requests are JSON-RPC 2.0: `{"jsonrpc": "2.0", "id": <n>, "method": "<name>", "params": {...}}`.

| Method | Params | Returns |
|---|---|---|
| `initialize` | — | `{protocolVersion, capabilities: {session: {streaming: true}}, serverInfo: {name, version}}` |
| `session/new` | `{workspace?, model?}` | `{session_id, workspace, model}` |
| `session/list` | — | `{sessions: [{session_id, workspace, model, message_count, active}, ...]}` |
| `session/prompt` | `{session_id, prompt, max_iterations?}` | `{text, halt, errors}` — server streams `session/update` notifications in flight, then returns the final result |
| `session/cancel` | `{session_id}` | `{cancelled: bool}` — cancels in-flight prompt via `asyncio.Task.cancel()` |
| `session/close` | `{session_id}` | `{closed: session_id}` |
| `ping` | — | `{}` |
| `shutdown` / `exit` | — | `{}` — server exits after response |

Errors follow JSON-RPC convention: `-32601` Method not found, `-32602` Invalid params, `-32603` Internal, `-32002` Session-specific conflict (already has active prompt), `-32700` Parse error.

## Notifications

While a `session/prompt` is running, the server emits `session/update` notifications (one-way, no `id`, no response):

```json
{"jsonrpc": "2.0", "method": "session/update",
 "params": {"session_id": "...", "kind": "<kind>", ...}}
```

Notification kinds:

| kind | Extra params | When |
|---|---|---|
| `text` | `delta: string` | Each streamed text chunk from the provider. |
| `tool_call` | `id, name, arguments` | The agent decided to invoke a tool. `arguments` is dict or truncated string (1000 chars). |
| `tool_result` | `id, content, is_error` | Tool finished. `content` capped at 2000 chars. |
| `error` | `text` | Non-fatal agent error. `text` capped at 500 chars. |
| `cancelled` | — | Client called `session/cancel` and the task was killed. |
| `done` | `halt: done|max_iterations|error|empty_reply`, `text` | Terminal frame for the turn. |

## Use cases

- **Multi-agent orchestration.** A coordinator agent opens an ACP session against a specialist Nellie (say, one with just the `db` + `grep` tools) and delegates a subtask. The coordinator streams updates back to its own caller.
- **IDE plugins.** A VS Code extension launches `nellie acp serve` as a child process and drives it in the background; the ACP notifications map cleanly to VSCode's `showMessage` / progress APIs.
- **Test harnesses.** Golden-output regression tests over agent runs: replay a prompt via `session/prompt`, diff the captured notification stream against a snapshot. No network, no flakiness.
- **Claude Desktop** — when running as a peer agent rather than a tool server. (For the tool-server path, see [[MCP-Memory]] and `nellie mcp serve`.)

## Minimal example — raw JSON-RPC over a pipe

```bash
# In one terminal:
coproc NELLIE { nellie acp serve; }

# initialize
echo '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{}}' >&${NELLIE[1]}
read -r line <&${NELLIE[0]}
echo "$line"

# create a session
echo '{"jsonrpc":"2.0","id":2,"method":"session/new","params":{"workspace":"/tmp/demo"}}' >&${NELLIE[1]}
read -r line <&${NELLIE[0]}
SID=$(echo "$line" | jq -r .result.session_id)

# prompt — notifications + final result interleave on stdout
echo "{\"jsonrpc\":\"2.0\",\"id\":3,\"method\":\"session/prompt\",\"params\":{\"session_id\":\"$SID\",\"prompt\":\"list files\"}}" >&${NELLIE[1]}
```

In production you'd use a proper JSON-RPC client library (`jsonrpcclient`, `pylsp-jsonrpc`, an MCP-SDK fork that speaks ACP, etc.) rather than raw pipes — this is just the shape.

## Shared plumbing with REST + MCP

All three driver surfaces use the same `agent_loop`, the same `Conversation` model, and the same tool-instantiation pattern (workspace scopes `write`/`edit` allowed_roots and bash cwd). What differs is transport (HTTP+SSE vs JSON-RPC stdio) and the notification envelope. Fixes to the shared code benefit every surface; transport-specific bugs stay isolated.

## Related

- [[REST-API]] — HTTP+SSE wrapper with the same agent-loop underneath.
- [[Architecture]] — where ACP sits among the four driver surfaces.
- [[Subsystems]] — short blurbs on REST / ACP / Recipes / Memory-MCP side by side.
