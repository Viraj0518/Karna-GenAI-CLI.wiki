# Development

How to get a local Nellie checkout running, tested, and extended.

## Setup

Requires Python 3.10+. Clone the repo and install in editable mode from [pyproject.toml](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/pyproject.toml):

```bash
git clone https://github.com/Viraj0518/Karna-GenAI-CLI.git
cd Karna-GenAI-CLI
git checkout dev
pip install -e ".[dev]"
```

The `dev` extra pulls in pytest, pytest-asyncio, ruff, and pre-commit. Binary entry point is `nellie` (defined in [`[project.scripts]`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/pyproject.toml#L42)).

## Optional extras

The subsystems that depend on external libraries are gated behind extras, so a minimal install stays light. From [pyproject.toml](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/pyproject.toml#L24):

| Extra | Pulls in | Enables |
|-------|----------|---------|
| `tokens` | `tiktoken` | Accurate token counting for OpenAI-family models |
| `web` | `trafilatura` | Readable-text extraction in [`web_fetch`](./Tools-Reference#web_fetch--fetch-and-extract-readable-text) |
| `browser` | `playwright` | The [`browser`](./Tools-Reference#browser--headless-playwright-browser) tool |
| `docs` | `pdfplumber`, `python-docx`, `python-pptx`, `openpyxl` | The [`document`](./Tools-Reference#document--read-pdfwordpowerpointexcel) tool |
| `db` | `psycopg2-binary`, `pymysql` | Postgres + MySQL in the [`db`](./Tools-Reference#db--database-connector) tool |
| `cron` | `croniter`, `pyyaml` | The [cron scheduler](./Subsystems#cron-scheduler) |
| `rag` | `chromadb` | Chroma backend for the [RAG subsystem](./Subsystems#rag) |
| `vertex` | `google-auth` | Vertex AI provider |
| `bedrock` | `boto3` | AWS Bedrock provider |
| `all` | everything above | One-liner: `pip install "karna[all]"` |

## Running

```bash
nellie                # start the REPL
nellie --help         # flags
```

See [TUI Guide](./TUI-Guide) for keybindings and mid-stream steering.

## Tests

```bash
pytest tests/
```

The test suite uses `pytest-asyncio` and lives alongside the package at [tests/](https://github.com/Viraj0518/Karna-GenAI-CLI/tree/dev/tests). The config is in [pyproject.toml](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/pyproject.toml#L55).

## Lint

```bash
ruff check karna/
ruff format karna/
```

Ruff is configured in [pyproject.toml](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/pyproject.toml#L45): line length 120, target `py310`, `E`/`F`/`I`/`W` rule groups. `karna/memory/prompts.py` is exempt from `E501` because the prompt strings are deliberately long.

Pre-commit hooks install via `pre-commit install` once the dev extras are in place.

## Build

```bash
python -m build
```

Produces wheels in `dist/`. The build config is minimal — setuptools, package discovery in [[tool.setuptools.packages.find]](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/pyproject.toml#L58) includes `karna*` and excludes `research*`, `tests*`, `docs*`.

## Contribution paths

Three common kinds of extension share the same shape — subclass, register, test — but hit different files in the tree:

```mermaid
flowchart TB
    START["New contribution"]:::core --> KIND{"What kind?"}

    KIND -->|New tool| T1["Subclass BaseTool<br/>karna/tools/base.py"]:::subsys
    T1 --> T2["Add security guards<br/>(path / url / command)"]:::subsys
    T2 --> T3["Register in tool-loading path<br/>karna/tui/repl.py"]:::subsys

    KIND -->|New provider| P1["Subclass BaseProvider<br/>karna/providers/base.py"]:::subsys
    P1 --> P2["Implement streaming complete()<br/>+ tool envelope"]:::subsys
    P2 --> P3["Register in provider factory"]:::subsys

    KIND -->|New skill| S1["Create .md under<br/>~/.karna/skills/"]:::subsys
    S1 --> S2["YAML frontmatter:<br/>name / description / triggers"]:::subsys
    S2 --> S3["Body = instructions"]:::subsys

    T3 --> TEST["pytest tests/<br/>ruff check karna/"]:::good
    P3 --> TEST
    S3 --> TEST
    TEST --> PR["Open PR against dev"]:::good

    classDef surface fill:#3C73BD,stroke:#1a4780,color:#fff
    classDef core fill:#5A8FCC,stroke:#3C73BD,color:#fff
    classDef subsys fill:#E8EEF5,stroke:#5A8FCC,color:#333
    classDef bad fill:#E57373,stroke:#C62828,color:#fff
    classDef good fill:#81C784,stroke:#2E7D32,color:#fff
```

## Contributing new tools

Every tool is a subclass of [`BaseTool`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tools/base.py#L16). The minimum:

```python
from karna.tools.base import BaseTool

class MyTool(BaseTool):
    name = "my_tool"
    description = "One-line what-it-does for the LLM."
    sequential = False  # set True if the tool mutates shared state
    parameters = {
        "type": "object",
        "properties": {
            "arg": {"type": "string", "description": "what it is"},
        },
        "required": ["arg"],
    }

    async def execute(self, **kwargs) -> str:
        arg = kwargs["arg"]
        # ... do the work ...
        return "result as a plain string"
```

Check ins:

1. **Security.** If the tool touches the filesystem, call [`is_safe_path`](./Security-Model#path-traversal-guard). If it makes outbound requests, call [`is_safe_url`](./Security-Model#ssrf-guard). If it accepts shell commands, call [`check_dangerous_command`](./Security-Model#dangerous-command-detection). If it echoes external output, route error strings through [`scrub_secrets`](./Security-Model#secret-scrubbing).
2. **`sequential` flag.** Set to `True` for anything that mutates shared state (files, DB rows, the clipboard, a long-running process). See `BaseTool.sequential` in [base.py#L32](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tools/base.py#L32).
3. **Error handling.** Return errors as strings starting with `[error] ` — don't raise. The loop catches raised exceptions, but returned error strings produce better recovery paths for the model.
4. **Register it.** Add the tool to whichever bootstrap list is building the agent's `tools` list — typically the REPL's tool-loading path, which is visible via [`_load_tool_names`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tui/repl.py#L375).
5. **Test it.** Add a test under `tests/` — use `pytest-asyncio` for the `execute` method.

## Repo layout shortcut

- [`karna/agents/`](https://github.com/Viraj0518/Karna-GenAI-CLI/tree/dev/karna/agents) — loop, safety, subagent, parallel, autonomous, plan
- [`karna/providers/`](https://github.com/Viraj0518/Karna-GenAI-CLI/tree/dev/karna/providers) — provider abstractions (see [Architecture](./Architecture#provider-abstraction))
- [`karna/tools/`](https://github.com/Viraj0518/Karna-GenAI-CLI/tree/dev/karna/tools) — the 20 built-in tools
- [`karna/security/`](https://github.com/Viraj0518/Karna-GenAI-CLI/tree/dev/karna/security) — path/url/secret/command guards
- [`karna/sessions/`](https://github.com/Viraj0518/Karna-GenAI-CLI/tree/dev/karna/sessions) — SQLite session store + cost tracker
- [`karna/memory/`](https://github.com/Viraj0518/Karna-GenAI-CLI/tree/dev/karna/memory) — cross-session knowledge
- [`karna/compaction/`](https://github.com/Viraj0518/Karna-GenAI-CLI/tree/dev/karna/compaction) — auto-summary of old messages
- [`karna/rag/`](https://github.com/Viraj0518/Karna-GenAI-CLI/tree/dev/karna/rag), [`karna/comms/`](https://github.com/Viraj0518/Karna-GenAI-CLI/tree/dev/karna/comms), [`karna/cron/`](https://github.com/Viraj0518/Karna-GenAI-CLI/tree/dev/karna/cron) — new subsystems ([Subsystems](./Subsystems))
- [`karna/tui/`](https://github.com/Viraj0518/Karna-GenAI-CLI/tree/dev/karna/tui) — prompt_toolkit REPL ([TUI Guide](./TUI-Guide))
