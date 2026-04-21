# Memory MCP Server

Nellie exposes its persistent memory system as an **MCP server** — four tools that any MCP-speaking host (Claude Desktop, Goose, Cursor's MCP integration, …) can call without running a full agent loop. Use this when you want Claude Desktop (or any other assistant) to read and write Nellie's memory files directly.

Source: [`karna/mcp_server/memory_server.py`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/6533f80/karna/mcp_server/memory_server.py) at commit `6533f80` on `claude/gamma-nellie-surfaces-20260420`. Nineteen protocol + tool-level tests in [`tests/test_memory_mcp.py`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/6533f80/tests/test_memory_mcp.py).

> **Status note:** gamma's follow-up commit `1e2f353` on the same branch inadvertently reverted `memory_server.py`, the `nellie mcp serve-memory` CLI command, and the `docs/mcp_servers.md` doc. The file + wiring are being recovered before the gamma branch merges into `dev`. Until recovery lands, pin to `6533f80` or wait for the fix. Everything below describes the shipped surface.

How an external MCP host reaches into Nellie's on-disk memory store via the four tools:

```mermaid
flowchart LR
    CD[Claude Desktop]:::surface -->|stdio JSON-RPC| MCP
    Cursor[Cursor / Goose / Zed]:::surface -->|stdio JSON-RPC| MCP
    MCP[nellie mcp serve-memory]:::core --> List[memory_list]:::subsys
    MCP --> Get[memory_get]:::subsys
    MCP --> Save[memory_save]:::subsys
    MCP --> Del[memory_delete]:::subsys
    List --> Index[(MEMORY.md index)]:::subsys
    Get --> Store
    Save --> Store
    Del --> Store
    Store[(~/.karna/memory/<type>/*.md)]:::subsys
    Store -.->|shared with| TUI[Nellie TUI / Agent]:::core

    classDef surface fill:#3C73BD,stroke:#1a4780,color:#fff
    classDef core fill:#5A8FCC,stroke:#3C73BD,color:#fff
    classDef subsys fill:#E8EEF5,stroke:#5A8FCC,color:#333
```

## Launch

```bash
nellie mcp serve-memory
```

JSON-RPC 2.0 over stdio — same transport as the agent-loop MCP server (`nellie mcp serve`), just with a different tool surface.

## Tools

| Tool | Purpose | Parameters |
|---|---|---|
| `memory_list` | List every memory entry. | `type?: user|feedback|project|reference` filter. |
| `memory_get` | Read one memory file's content + metadata. | `name: string` (memory title) |
| `memory_save` | Create or update a memory entry. | `name, description, type, content` |
| `memory_delete` | Remove a memory entry. | `name: string` |

All four use the same on-disk layout as Nellie's native memory system: `~/.karna/memory/<type>/<name>.md` with YAML frontmatter + the `MEMORY.md` index auto-updated on each write. See [[Memory-System]] for the full schema.

## Claude Desktop config

Add to `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS) or `%APPDATA%\Claude\claude_desktop_config.json` (Windows):

```json
{
  "mcpServers": {
    "nellie-memory": {
      "command": "nellie",
      "args": ["mcp", "serve-memory"]
    }
  }
}
```

Restart Claude Desktop. The four tools show up under the hammer menu, scoped to your local `~/.karna/memory/`. Claude can now read across your Nellie-curated memory and write new entries back into the same store the TUI uses.

## Other MCP hosts

Any host that speaks MCP stdio works the same way — `{command: "nellie", args: ["mcp", "serve-memory"]}`. Cursor, Continue, Goose, zed-industries/zed, MCP-SDK test harnesses, bespoke clients — all identical wiring.

## Relationship to `nellie mcp serve`

| Command | What it exposes | When to use |
|---|---|---|
| `nellie mcp serve` | One tool: `nellie_agent` — spawns a full agent-loop turn | You want to delegate a whole task to Nellie from Claude Desktop. |
| `nellie mcp serve-memory` | Four tools: list / get / save / delete on memory entries | You want Claude Desktop to browse and update Nellie's memory directly. |

Both are pure MCP (host↔extension). For **agent↔agent** peer conversation instead, see [[ACP-Server]].

## Related

- [[Memory-System]] — the native memory layer these tools wrap.
- [[Subsystems]] — where Memory-MCP fits among the other driver surfaces.
- [[Architecture]] — where MCP sits in Nellie's wrapper landscape.
