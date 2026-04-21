# Permissions

Nellie's permission system controls which tool calls are auto-approved, which require user confirmation, and which are blocked. It supports per-tool defaults, regex argument patterns, session-scoped grants, persistent decisions, and named profiles.

---

## Permission Levels

| Level | Behavior | Use Case |
|-------|----------|----------|
| **ALLOW** | Auto-approved, no prompt | Read-only tools, safe commands |
| **ASK** | User prompted before execution | File-mutating tools, shell commands |
| **DENY** | Unconditionally blocked | Dangerous operations |

The end-to-end path a tool call takes through the permission manager:

```mermaid
flowchart TD
    Call["Tool call requested"]:::surface
    Eval["PermissionManager.check<br/>(rules in order)"]:::core
    Allow["ALLOW<br/>execute immediately"]:::good
    Deny["DENY<br/>block, return error"]:::bad
    Ask["ASK<br/>prompt user"]:::subsys

    Call --> Eval
    Eval -- "match: deny_patterns / session deny / rule=deny" --> Deny
    Eval -- "match: allow_patterns / session allow / rule=allow" --> Allow
    Eval -- "no match or rule=ask" --> Ask

    Ask --> Y["y — allow once"]:::good
    Ask --> YY["Y — allow always<br/>write to ~/.karna/permissions.toml"]:::good
    Ask --> N["n — deny once"]:::bad
    Ask --> NN["N — deny always<br/>session-scoped"]:::bad

    Y --> Exec["Execute tool"]:::good
    YY --> Exec
    Allow --> Exec
    N --> Block["Block this call"]:::bad
    NN --> Block
    Deny --> Block

    classDef surface fill:#3C73BD,stroke:#1a4780,color:#fff
    classDef core fill:#5A8FCC,stroke:#3C73BD,color:#fff
    classDef subsys fill:#E8EEF5,stroke:#5A8FCC,color:#333
    classDef bad fill:#E57373,stroke:#C62828,color:#fff
    classDef good fill:#81C784,stroke:#2E7D32,color:#fff
```

---

## Evaluation Order

When a tool call is checked, the `PermissionManager` evaluates rules in this order (first match wins):

1. **Deny patterns** -- regex rules that match against serialized arguments (e.g., deny bash calls containing `rm -rf /`)
2. **Session denies** -- user previously said "No always" for this tool
3. **Session allows** -- user previously said "always" for this tool
4. **Allow patterns** -- argument-specific overrides (e.g., allow bash calls matching `ls|cat|echo|pwd`)
5. **Per-tool level** -- bare tool name rules from config/profile
6. **Wildcard `*` rule** -- the "default" entry
7. **Fallback: ASK** -- if no rules matched at all

---

## Built-in Profiles

### safe

Conservative profile -- prompts for most operations.

| Tool | Level |
|------|-------|
| default | ASK |
| read | ALLOW |
| grep | ALLOW |
| glob | ALLOW |
| bash | ASK |
| write | ASK |
| edit | ASK |
| web_search | ALLOW |
| web_fetch | ASK |

### standard (default)

Balanced profile -- read-only tools auto-approved, web fetch allowed.

| Tool | Level |
|------|-------|
| default | ASK |
| read | ALLOW |
| grep | ALLOW |
| glob | ALLOW |
| bash | ASK |
| write | ASK |
| edit | ASK |
| web_search | ALLOW |
| web_fetch | ALLOW |

### yolo

Everything auto-approved. Use with caution.

| Tool | Level |
|------|-------|
| default | ALLOW |

---

## User Approval Prompt

When a tool call requires approval (ASK level), the user sees:

```
Permission required
  Tool:  bash
  Args:  pip install requests
Allow? [y]es / [Y]es always / [n]o / [N]o always
```

| Response | Effect |
|----------|--------|
| `y` / `yes` | Allow this call only |
| `Y` / `always` | Allow this call AND persist to `~/.karna/permissions.toml` |
| `n` / `no` (default) | Deny this call only |
| `N` / `never` | Deny this call AND remember for this session |

---

## Persistent Permissions

When the user chooses `Y` (yes always) or `N` (no always), the decision is saved to `~/.karna/permissions.toml`:

```toml
[allow]
bash = true
write = true

[deny]
web_fetch = true
```

These persist across sessions and override profile defaults. They are loaded on startup and merged on top of config-derived rules.

---

## Configuration

### In config.toml

```toml
[permissions]
default = "ask"

[permissions.rules]
read = "allow"
grep = "allow"
glob = "allow"
bash = "ask"
write = "ask"
edit = "ask"

[[permissions.deny_patterns]]
tool = "bash"
pattern = "rm\\s+-rf\\s+/"

[[permissions.allow_patterns]]
tool = "bash"
pattern = "^(ls|cat|echo|pwd|git\\s)"
```

### Deny Patterns

Regex patterns matched against serialized tool arguments. For bash, this is the `command` argument. For other tools, it's all string-valued arguments joined with spaces.

```toml
[[permissions.deny_patterns]]
tool = "bash"
pattern = "rm\\s+(-\\w*[rR]\\w*\\s+|--recursive\\s+)/"

[[permissions.deny_patterns]]
tool = "write"
pattern = "\\.env$"
```

### Allow Patterns

Override ASK-level tools for specific argument patterns:

```toml
[[permissions.allow_patterns]]
tool = "bash"
pattern = "^(ls|cat|head|tail|echo|pwd|git\\s|python\\s-c)"
```

---

## Applying Profiles Programmatically

```python
from karna.permissions import PermissionManager, PROFILES

pm = PermissionManager()
pm.apply_profile("safe")      # Switch to safe profile
pm.apply_profile("standard")  # Switch to standard profile
pm.apply_profile("yolo")      # Allow everything

# Check current profile
print(pm.active_profile_name)  # "standard" or None if custom
```

---

## See Also

- [[Security]] -- path traversal, SSRF, secret scrubbing, dangerous command detection
- [[Configuration]] -- full config.toml reference
- [[Tools]] -- the tools controlled by permissions
