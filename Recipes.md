# Recipes

**Recipes** are Nellie's declarative YAML workflow layer — one file bundles instructions + typed parameters + tool allowlist + model pin + optional schedule. Drop it on disk, run `nellie run --recipe <file>`, done. This is the Goose-parity "Recipe Engine" surface.

Source: [`karna/recipes/`](https://github.com/Viraj0518/Karna-GenAI-CLI/tree/claude/alpha-nellie-rest-20260420/karna/recipes).

## Install

```bash
pip install 'karna[recipes]'    # installs pyyaml + jinja2
```

`pyyaml` is also pulled in by `karna[cron]`, so if you already have cron you only need `jinja2`. The runner also works without `jinja2` but falls back to a simple `{{var}}` substitution — no filters, no conditionals.

## Run a recipe

```bash
nellie run --recipe triage.yaml \
           --param ticket_id=CDC-4021 \
           --param priority=high \
           --workspace /tmp/triage
```

`--param key=value` is repeatable. `--workspace` (optional) scopes bash cwd + write/edit allowed_roots. On success the CLI prints the agent's final text; on failure it prints the halt reason + last few errors and exits non-zero.

A recipe flows from CLI input through loading, parameter coercion, Jinja rendering, and sub-recipe expansion before handing off to the agent loop:

```mermaid
flowchart TD
    User[nellie run --recipe + --param ...]:::surface --> Loader[load_recipe YAML]:::core
    Loader --> Coerce[Parameter coercion<br/>string / int / number / bool]:::subsys
    Coerce -->|missing required| Err[ValueError]:::bad
    Coerce --> Subs[Sub-recipe expansion]:::subsys
    Subs --> Render[Jinja2 StrictUndefined<br/>instructions template]:::subsys
    Render --> Allow[Extensions allowlist<br/>filter registered tools]:::subsys
    Allow --> Loop[Agent Loop]:::core
    Loop -->|success| Out[final text]:::good
    Loop -->|halt: max_iterations / error| Fail[non-zero exit]:::bad

    classDef surface fill:#3C73BD,stroke:#1a4780,color:#fff
    classDef core fill:#5A8FCC,stroke:#3C73BD,color:#fff
    classDef subsys fill:#E8EEF5,stroke:#5A8FCC,color:#333
    classDef bad fill:#E57373,stroke:#C62828,color:#fff
    classDef good fill:#81C784,stroke:#2E7D32,color:#fff
```

## YAML schema

```yaml
name: triage_cdc_ticket
description: Summarise an inbound CDC ticket + recommend triage
# (optional) typed parameter schema
parameters:
  - name: ticket_id
    type: string
    required: true
    description: CDC ticket ID
  - name: priority
    type: string
    default: normal
  - name: escalate_count
    type: integer
    default: 3
  - name: notify_owner
    type: boolean
    default: false
# (optional) tool allowlist — names from karna.tools._TOOL_PATHS
# Omit the field to allow every registered tool.
extensions:
  - db
  - web_fetch
# (optional) model pin in provider:model form
model: openrouter:anthropic/claude-haiku-4.5
# (optional) max agent iterations for this run
max_iterations: 20
# (required) Jinja2-templated system/user instructions
instructions: |
  You are triaging ticket {{ ticket_id }} at {{ priority }} priority.
  Read the ticket from the database. Summarise in 3 bullets. If it
  involves vaccine safety, flag for immediate review.
  {% if notify_owner %}After triage, notify the ticket owner.{% endif %}
# (optional) sub-recipes this recipe invokes
sub_recipes:
  - name: lookup_history
    recipe: ./sub/lookup_history.yaml
    inputs:
      ticket_id: "{{ ticket_id }}"
# (optional) cron expression for the scheduler — see [[Configuration]]
schedule: "@daily"
```

### Parameter types

| `type` | Accepted inputs | Coerced to |
|---|---|---|
| `string` | anything | `str(value)` |
| `integer` | int / numeric string | `int(value)` |
| `number` | int / float / numeric string | `float(value)` |
| `boolean` | `true/false`, `1/0`, `yes/no`, `y/n`, `on/off` (case-insensitive) | `bool` |

Required params without a value raise `ValueError` at load time. Unknown params (not declared in `parameters:`) raise `ValueError` — spec-first.

### Extensions (tool allowlist)

`extensions:` accepts either string shorthand or Goose-style mappings:

```yaml
extensions: [bash, read, grep]          # shorthand
# or
extensions:
  - name: db
  - name: web_fetch
```

Empty / omitted list = **all** registered tools allowed. This is a safety net — recipes that write or execute should always pin an allowlist.

## Templating

Instructions render via **Jinja2 with `StrictUndefined`** — a missing parameter is a render-time error, not a silent empty string. Full Jinja2 power is available: `{% if %}`, `{% for %}`, filters (`{{ x | upper }}`), etc.

If Jinja2 isn't installed, the runner falls back to a `{{var}}`-only substitution (no logic). Good enough for simple recipes, not a substitute for the full engine.

## Sub-recipes

The `sub_recipes:` field is parsed into `SubRecipeRef` dataclasses today. The dispatch path — invoking each sub-recipe through the `task` tool as a subagent, with `{{ sub.<name> }}` rebinding for outputs — is **gamma's G1 workstream** (in flight). Sub-recipes still parse cleanly so you can author them now; the runner will start invoking them automatically when G1 lands.

## Scheduling

`schedule:` is parsed but not auto-registered. To run a recipe on a schedule, pair it with `nellie cron add`:

```bash
nellie cron add --name triage-daily \
                --schedule '@daily' \
                --prompt "$(nellie run --recipe triage.yaml --param ticket_id=TODO --dry-run)"
```

Native "recipes as cron jobs" wiring is a follow-up — file an issue if you want it prioritised.

## Programmatic API

```python
from karna.recipes import load_recipe, run_recipe

recipe = load_recipe("triage.yaml")
result = await run_recipe(
    recipe,
    {"ticket_id": "CDC-4021", "priority": "high"},
    workspace="/tmp/triage",
)
print(result["text"], result["halt"], result["errors"])
```

## Related

- [[Architecture]] — recipes feed the same agent loop the REPL / REST / ACP / MCP surfaces drive.
- [[Configuration]] — where the `cron` scheduler slots in for recurring recipe runs.
- [[Subsystems]] — short blurbs on REST / ACP / Recipes / Memory-MCP side by side.
