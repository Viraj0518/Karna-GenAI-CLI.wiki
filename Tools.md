# Tools

Nellie has **15 built-in tools** that the agent uses automatically during conversations. Tools follow the `BaseTool` abstract base class, which defines `name`, `description`, `parameters` (JSON Schema), and an async `execute()` method.

---

## Tool Reference

| # | Tool | Description | Sequential? | Key Features |
|---|------|-------------|:-----------:|--------------|
| 1 | **bash** | Execute shell commands | Yes | Timeout protection (120s default), dangerous command detection |
| 2 | **read** | Read file contents | No | Line range selection, image/PDF support |
| 3 | **write** | Create or overwrite files | Yes | Full file creation, requires prior read for existing files |
| 4 | **edit** | Find-and-replace within files | Yes | Exact string matching, `replace_all` mode |
| 5 | **grep** | Search file contents with regex | No | Ripgrep-powered, context lines, glob filtering, multiple output modes |
| 6 | **glob** | Find files by pattern | No | Standard glob patterns (`**/*.py`), sorted by modification time |
| 7 | **git** | Git operations | Yes | Status, diff, commit, branch, log |
| 8 | **web_search** | Search the web | No | Query-based web search for docs/solutions |
| 9 | **web_fetch** | Fetch and extract web page content | No | URL fetching with content extraction (trafilatura), SSRF protection |
| 10 | **clipboard** | System clipboard read/write | No | Read and write clipboard content |
| 11 | **image** | View images | No | Multimodal model support for image analysis |
| 12 | **notebook** | Jupyter notebook operations | Yes | Read cells, edit cells, view outputs |
| 13 | **monitor** | Watch background processes | No | Stream stdout from long-running commands |
| 14 | **task** | In-session task tracking | No | Create/update/list tasks within a session |
| 15 | **mcp** | MCP server client | No | Connect to Model Context Protocol servers for extended capabilities |

**Sequential** tools (`sequential = True`) never run concurrently -- they are executed one-at-a-time even when the model requests multiple tools in a single turn. This prevents race conditions on shared filesystem state.

**Parallel** tools (`sequential = False`) run concurrently via `asyncio.gather` when multiple are requested in the same turn. Read-only tools (read, grep, glob) are safe to run in parallel.

---

## Tool Execution Flow

```mermaid
flowchart TB
    MODEL[Model Response] --> |Contains tool_calls| RESOLVE[Resolution Phase]
    
    RESOLVE --> |Unknown tool name| ERR1["Error: Unknown tool"]
    RESOLVE --> |Malformed JSON args| ERR2["Error: Parse error<br/>(attempted repair)"]
    RESOLVE --> |Valid| PERM[Permission Check]
    
    PERM --> |DENY| BLOCK["Blocked: Permission denied"]
    PERM --> |ASK| PROMPT[User Prompt]
    PERM --> |ALLOW| SAFETY[Safety Check]
    
    PROMPT --> |Approved| SAFETY
    PROMPT --> |Declined| DECLINE["Blocked: User declined"]
    
    SAFETY --> |Unsafe path/cmd| SAFEBLOCK["Blocked: Safety guard"]
    SAFETY --> |Safe| PARTITION[Partition]
    
    PARTITION --> |sequential=False| PARALLEL["asyncio.gather<br/>(concurrent)"]
    PARTITION --> |sequential=True| SEQUENTIAL["One-at-a-time<br/>(ordered)"]
    
    PARALLEL --> RESULT[Collect Results]
    SEQUENTIAL --> RESULT
    ERR1 --> RESULT
    ERR2 --> RESULT
    BLOCK --> RESULT
    DECLINE --> RESULT
    SAFEBLOCK --> RESULT
    
    RESULT --> ORDER[Return in original order]
    ORDER --> CONV[Append to conversation]
```

---

## How to Add a Custom Tool

1. **Create a new file** in `karna/tools/`:

```python
# karna/tools/my_tool.py
from karna.tools.base import BaseTool

class MyTool(BaseTool):
    name = "my_tool"
    description = "What this tool does"
    sequential = False  # True if it mutates state
    parameters = {
        "type": "object",
        "properties": {
            "query": {
                "type": "string",
                "description": "The input parameter",
            }
        },
        "required": ["query"],
    }

    async def execute(self, query: str = "", **kwargs) -> str:
        # Do your thing
        return f"Result for {query}"
```

2. **Register it** in `karna/tools/__init__.py`:

```python
_TOOL_PATHS: dict[str, tuple[str, str]] = {
    # ... existing tools ...
    "my_tool": ("karna.tools.my_tool", "MyTool"),
}
```

3. The tool is now available to the agent loop automatically.

### BaseTool Interface

Every tool must implement:

| Attribute/Method | Type | Description |
|-----------------|------|-------------|
| `name` | `str` | Unique tool identifier |
| `description` | `str` | What the tool does (shown to the model) |
| `parameters` | `dict` | JSON Schema for the tool's input |
| `sequential` | `bool` | If `True`, never runs in parallel |
| `execute(**kwargs)` | `async -> str` | Run the tool and return textual result |

The base class also provides format converters:
- `to_openai_tool()` -- returns `{"type": "function", "function": {...}}` format
- `to_anthropic_tool()` -- returns `{"name": ..., "input_schema": ...}` format

---

## MCP Tool Integration

Nellie supports [Model Context Protocol (MCP)](https://modelcontextprotocol.io) servers for extending capabilities beyond the built-in tools.

### Adding an MCP Server

```bash
# Add a server
nellie mcp add my-server npx @my-org/mcp-server

# List configured servers
nellie mcp list

# Test connectivity
nellie mcp test my-server

# Remove a server
nellie mcp remove my-server
```

### How MCP Works

1. Nellie launches the MCP server process using the configured command
2. Connects via the MCP protocol and discovers available tools
3. MCP tools are presented to the model alongside built-in tools
4. When the model calls an MCP tool, Nellie routes the call to the appropriate server
5. Results flow back through the normal tool result pipeline

---

## See Also

- [[Agent-Loop]] -- how the agent loop orchestrates tool execution
- [[Security]] -- safety checks applied before tool execution
- [[Permissions]] -- controlling which tools require approval
