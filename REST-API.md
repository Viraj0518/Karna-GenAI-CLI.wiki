# REST API

Nellie ships a FastAPI + SSE wrapper around the agent loop. Any HTTP client — desktop apps, web UIs, CI runners, other agents — can spin up a session and stream tool-use events in real time. Source: [`karna/rest_server/`](https://github.com/Viraj0518/Karna-GenAI-CLI/tree/claude/alpha-nellie-rest-20260420/karna/rest_server).

## Launch

```bash
pip install 'karna[rest]'      # installs fastapi + uvicorn
nellie serve --host 0.0.0.0 --port 3030
# Interactive OpenAPI: http://127.0.0.1:3030/docs
```

Defaults bind `127.0.0.1:3030`. Override with `--host` / `--port`.

End-to-end path from an HTTP client through the agent loop and back out over SSE:

```mermaid
flowchart LR
    Client[HTTP Client]:::surface -->|POST /v1/sessions| REST[FastAPI Server]:::core
    Client -->|POST /messages| REST
    Client -.->|GET /events SSE| REST
    REST --> Loop[Agent Loop]:::core
    Loop --> Provider[LLM Provider]:::subsys
    Loop --> Dispatch[Tool Dispatch]:::subsys
    Dispatch --> Tools[(read / write / bash / ...)]:::subsys
    Provider --> Loop
    Dispatch --> Loop
    Loop -->|text / tool_call / tool_result / done| Queue[SSE Queue]:::core
    Queue -.->|data: json| Client

    classDef surface fill:#3C73BD,stroke:#1a4780,color:#fff
    classDef core fill:#5A8FCC,stroke:#3C73BD,color:#fff
    classDef subsys fill:#E8EEF5,stroke:#5A8FCC,color:#333
```

## Endpoints

| Method | Path | Purpose |
|---|---|---|
| GET | `/health` | Liveness probe. Returns `{"status": "ok", "server": "nellie-rest", "version": "0.1.0"}`. |
| GET | `/v1/tools` | List every registered tool with its class path and description. |
| POST | `/v1/sessions` | Create a session. Body: `{workspace?, model?, system_instructions?}`. Returns `{id, workspace, model, created_at}`. |
| GET | `/v1/sessions` | List all sessions (in-memory, per-process). |
| GET | `/v1/sessions/{id}` | Get one session's messages + metadata. |
| DELETE | `/v1/sessions/{id}` | Close + release the session. |
| POST | `/v1/sessions/{id}/messages` | Send a user prompt; runs one agent turn and returns `{text, halt, errors, event_count}`. |
| GET | `/v1/sessions/{id}/events` | **SSE stream** of live agent events for the session. |
| *(implicit)* | `POST /v1/sessions/{id}/cancel` | The in-turn cancel path is wired via `asyncio.Task.cancel()` from the session manager; the current surface cancels by closing the session. |

## SSE event envelope

The `/v1/sessions/{id}/events` stream emits `data: <json>\n\n` frames plus a 15-second `: heartbeat` comment so idle clients don't get dropped by reverse proxies. Event kinds:

| kind | Additional fields | When |
|---|---|---|
| `text` | `delta: string` | Each text chunk streamed from the provider. |
| `tool_call` | `id`, `name`, `arguments` | When the agent decides to invoke a tool. `arguments` is the parsed dict if possible, else a string (1000-char cap). |
| `tool_result` | `id`, `content`, `is_error` | After a tool finishes. `content` capped at 2000 chars. |
| `error` | `text` | Non-fatal errors from the agent loop. `text` capped at 500 chars. |
| `done` | `halt: done|max_iterations|error|empty_reply`, `text` | Terminal frame for the turn. |

## Example — Python client

```python
import httpx, json

BASE = "http://127.0.0.1:3030"

# 1. Create session scoped to a workspace
with httpx.Client() as client:
    r = client.post(f"{BASE}/v1/sessions", json={"workspace": "/tmp/demo"})
    sid = r.json()["id"]

    # 2. Start streaming events (in a separate thread/task in real code)
    #    stream = httpx.stream("GET", f"{BASE}/v1/sessions/{sid}/events")

    # 3. Send the first user message
    r = client.post(
        f"{BASE}/v1/sessions/{sid}/messages",
        json={"content": "List the files in this workspace", "max_iterations": 10},
        timeout=None,
    )
    print(r.json())  # → {"text": "...", "halt": "done", "errors": [], "event_count": 4}

    # 4. Close when done
    client.delete(f"{BASE}/v1/sessions/{sid}")
```

## Example — curl + SSE

```bash
# Terminal 1: start the server
nellie serve

# Terminal 2: create a session and subscribe to its events
SID=$(curl -s -X POST http://127.0.0.1:3030/v1/sessions \
          -H 'content-type: application/json' -d '{}' | jq -r .id)

curl -N http://127.0.0.1:3030/v1/sessions/$SID/events &

# Terminal 3: send a message
curl -X POST http://127.0.0.1:3030/v1/sessions/$SID/messages \
     -H 'content-type: application/json' \
     -d '{"content": "What is 2+2?"}'
```

## OpenAPI

FastAPI auto-publishes the full schema at `/openapi.json` and a Swagger UI at `/docs`. Point any OpenAPI codegen (`openapi-generator`, `@openapitools/openapi-generator-cli`, `datamodel-codegen`, …) at it to produce a typed client in any language.

## Tool isolation per session

When a session specifies a `workspace`, tool instances are scoped to it:

- `write` and `edit` tools run with `allowed_roots=[Path(workspace)]`
- `bash` runs with `cwd=workspace`
- Concurrent sessions can touch different workspaces without colliding

The same pattern is shared by the [[ACP-Server]] so behaviour is consistent across transports.

## Design notes

- **In-memory session state.** Survives restart via the `Conversation` persistence in `SessionDB` only if the caller explicitly resumes a session ID — otherwise REST sessions are per-process. Future work pins REST sessions to the SQLite store.
- **Back-pressure by drop.** The SSE `asyncio.Queue` drops the oldest event if the client is slow rather than stalling the agent. A determined consumer should call `/events` before `/messages`.
- **No auth by default.** This is a dev-focused surface — put it behind your own auth layer (reverse proxy, OAuth sidecar) before exposing it publicly.

## Related

- [[ACP-Server]] — the JSON-RPC over stdio sibling, for agent↔agent.
- [[Architecture]] — where REST sits among the four driver surfaces.
- [[Subsystems]] — short blurbs on REST / ACP / Recipes / Memory-MCP side by side.
