# Tools Reference

Nellie ships 20 built-in tools. Every one is a subclass of [`BaseTool`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tools/base.py#L16) and self-describes via JSON Schema — the agent loop converts each to OpenAI function-call or Anthropic tool-use format at dispatch time.

Several tools depend on optional `pip install karna[<extra>]` groups. These are called out per-tool below.

The 20 tools cluster into seven categories; every call flows through the same dispatch path with safety guards layered in:

```mermaid
flowchart LR
    Agent[Agent Loop]:::core --> Dispatch[Tool Dispatch + Safety Guards]:::core
    Dispatch --> FS[Filesystem<br/>read / write / edit]:::subsys
    Dispatch --> Search[Search<br/>grep / glob]:::subsys
    Dispatch --> Exec[Execution<br/>bash / git / monitor / notebook]:::subsys
    Dispatch --> Web[Web<br/>web_search / web_fetch / browser]:::subsys
    Dispatch --> Data[Data<br/>db / document / image]:::subsys
    Dispatch --> Meta[Meta<br/>task / mcp / comms]:::subsys
    Dispatch --> IO[I/O<br/>clipboard / voice]:::subsys

    classDef core fill:#5A8FCC,stroke:#3C73BD,color:#fff
    classDef subsys fill:#E8EEF5,stroke:#5A8FCC,color:#333
```

---

## Filesystem

### `read` — read a file with line numbers
Returns a `cat -n`-style view of a file, honouring optional `offset` and `limit` for partial reads. Binary files are detected and skipped. Rejects reads of credential files, `~/.ssh`, and other sensitive paths via `is_safe_path()`.
**Code:** [karna/tools/read.py](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tools/read.py#L109)

### `write` — overwrite or create a file
Writes `content` to `file_path`. Creates parent directories if needed and overwrites existing files. Marked `sequential` so it never runs concurrently with other writes.
**Code:** [karna/tools/write.py](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tools/write.py#L35)

### `edit` — exact-string replacement in a file
Replaces `old_string` with `new_string` in `file_path`. `old_string` must be unique unless `replace_all: true`. Same path-safety guard as `read`. Marked `sequential`.
**Code:** [karna/tools/edit.py](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tools/edit.py#L36)

### `glob` — find files by glob pattern
Returns paths matching a glob like `**/*.py`, sorted by modification time (newest first).
**Code:** [karna/tools/glob.py](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tools/glob.py#L28)

### `grep` — regex search across files
Uses ripgrep when available, falls back to `grep -rn`. Supports glob filters, case-insensitive mode, and match-count mode.
**Code:** [karna/tools/grep.py](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tools/grep.py#L36)

---

## Execution

### `bash` — run a shell command
Executes a bash command and returns stdout/stderr; working directory persists across calls. `run_in_background: true` spawns the process detached and returns a task ID. Dangerous patterns (`rm -rf /`, `curl | sh`, `mkfs.*`, fork bombs, …) are detected via [`check_dangerous_command`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/security/guards.py#L278) and blocked when safe-mode is on. Marked `sequential`.
**Code:** [karna/tools/bash.py](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tools/bash.py#L71)

### `monitor` — stream events from a background process
Launches a shell command and streams each stdout line back as a notification. Returns immediately with a monitor ID. With `persistent: true` the monitor survives across agent turns until explicitly cancelled.
**Code:** [karna/tools/monitor.py](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tools/monitor.py#L43)

### `notebook` — read/edit/execute Jupyter notebooks
Actions: `read`, `edit`, `add`, `execute`, `create`. Executes cells via `jupyter nbconvert` or `papermill` in a subprocess. **Refuses in-process evaluation** — poisoned model output can't run with the user's capability. See [Security Model](./Security-Model#notebook-sandboxing).
**Code:** [karna/tools/notebook.py](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tools/notebook.py#L194)

### `git` — git operations with safety checks
Wraps common git operations (status, diff, log, add, commit, branch, …) with argument validation. Prefer this over running git via `bash` because the wrapper blocks destructive flags (e.g. `--force`) behind an explicit opt-in.
**Code:** [karna/tools/git_ops.py](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tools/git_ops.py#L95)

---

## Web

### `web_search` — search the web
Returns titles, URLs, and snippets from DuckDuckGo (default), Brave Search, or a user-configured SearXNG instance. No telemetry.
**Code:** [karna/tools/web_search.py](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tools/web_search.py#L205)

### `web_fetch` — fetch and extract readable text
Downloads a URL and extracts readable text (via trafilatura when installed). SSRF-guarded — private IPs, loopback, and non-HTTP(S) schemes are refused. Caps response body at 1 MB and output at `max_length` chars.
**Code:** [karna/tools/web_fetch.py](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tools/web_fetch.py#L352)
**Extras:** `karna[web]` for trafilatura-based extraction.

### `browser` — headless Playwright browser
Navigate, click, type, screenshot, and extract from real web pages. Each in-browser request (including subresources + redirects) runs through the SSRF guard via a `page.route("**/*", …)` hook, so a page trying to fetch `http://169.254.169.254/` fails fast.
**Code:** [karna/tools/browser.py](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tools/browser.py#L42)
**Extras:** `karna[browser]` for Playwright.

---

## Data

### `db` — database connector
Actions: `connect`, `tables`, `schema`, `query`. Supports SQLite (built-in), PostgreSQL, and MySQL. Queries must use placeholders + the `params` array — do not interpolate values into the SQL string. Read-only by default. Connection strings targeting private/metadata hosts are rejected up front; credentials in error strings are scrubbed. Marked `sequential`.
**Code:** [karna/tools/database.py](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tools/database.py#L388)
**Extras:** `karna[db]` for Postgres (`psycopg2-binary`) and MySQL (`pymysql`). SQLite works without extras.

### `document` — read PDF/Word/PowerPoint/Excel
Extracts text from PDF, DOCX, PPTX, and XLSX files.
**Code:** [karna/tools/document.py](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tools/document.py#L264)
**Extras:** `karna[docs]` for pdfplumber, python-docx, python-pptx, openpyxl.

### `image` — attach an image for vision models
Loads an image from disk (or URL) and includes it in the conversation as an image block for vision-capable providers.
**Code:** [karna/tools/image.py](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tools/image.py#L39)

---

## Agent / orchestration

### `task` — spawn and manage subagents
Actions: `create`, `send_message`, `stop`. `create` spawns a subagent with its own conversation context and filtered tool subset; foreground mode awaits the result, background mode returns an agent ID and notifies on completion.
**Code:** [karna/tools/task.py](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tools/task.py#L92)

### `comms` — inter-agent messaging
Actions: `send`, `check`, `read`, `reply`. File-based inbox (see [Subsystems](./Subsystems#multi-agent-comms)). Message bodies are capped at 1 MB so a runaway model can't fill disk.
**Code:** [karna/tools/comms.py](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tools/comms.py#L32)

### `mcp` — call tools from MCP servers
Connect to and use tools from any Model Context Protocol server. Reuses the MCP client configured elsewhere in the package.
**Code:** [karna/tools/mcp.py](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tools/mcp.py#L282)

---

## I/O

### `clipboard` — system clipboard access
Read from or write to the system clipboard. Useful for passing content between Nellie and another app.
**Code:** [karna/tools/clipboard.py](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tools/clipboard.py#L119)

### `voice` — text-to-speech and speech-to-text
`action: speak` synthesises the `text` parameter; `action: listen` captures microphone audio and returns the transcription.
**Code:** [karna/tools/voice.py](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tools/voice.py#L51)

---

## Adding a new tool

Subclass [`BaseTool`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tools/base.py#L16), set `name`/`description`/`parameters`, implement `async def execute(self, **kwargs) -> str`, and register the tool in [`_load_tool_names`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tui/repl.py#L375) (or wherever your entrypoint builds its tool list). Set `sequential = True` if the tool mutates shared state. See [Development](./Development#contributing-new-tools) for the full walk-through.
