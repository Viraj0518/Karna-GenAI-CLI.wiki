# Security

Nellie implements defense-in-depth with multiple security layers: a 3-tier permission system, pre-execution safety checks, path traversal guards, SSRF protection, secret scrubbing, and dangerous command detection.

---

## Permission System (3 Tiers)

Every tool call passes through the `PermissionManager` before execution:

| Tier | Behavior | Example |
|------|----------|---------|
| **ALLOW** | Auto-approved, no prompt | `read`, `grep`, `glob` |
| **ASK** | User prompted for approval | `bash`, `write`, `edit` |
| **DENY** | Unconditionally blocked | Custom deny rules |

See [[Permissions]] for full configuration details.

---

## Pre-Execution Safety Checks

Before any tool runs, `pre_tool_check()` in `karna/agents/safety.py` validates the call. The check runs **after** permission approval but **before** execution:

```mermaid
flowchart LR
    CALL[Tool Call] --> PERM[Permission Check]
    PERM --> |DENY| BLOCK1[Blocked]
    PERM --> |ASK| PROMPT[User Prompt]
    PROMPT --> |No| BLOCK2[Blocked]
    PROMPT --> |Yes| SAFETY[Safety Check]
    PERM --> |ALLOW| SAFETY
    SAFETY --> |Unsafe| BLOCK3[Blocked]
    SAFETY --> |Safe| EXEC[Execute Tool]
```

---

## Path Traversal Protection

The `is_safe_path()` function in `karna/security/guards.py` prevents tools from accessing sensitive locations.

### Blocked Paths

**Exact paths:**
- `/etc/shadow`
- `/etc/passwd`
- `/etc/sudoers`

**Directory prefixes** (resolved via `Path.is_relative_to`, not string prefix -- Windows-safe):
- `~/.ssh/`
- `~/.gnupg/`
- `~/.aws/`
- `~/.karna/credentials/`
- `/etc/ssh/`
- `/dev/`
- `/proc/`
- `/sys/`

**Filename patterns** (blocked anywhere on disk):
- `*.pem`
- `*.key`
- `id_rsa`, `id_ed25519`
- `credentials.json`
- `service-account.json`
- `.env`

### Containment

By default, resolved paths must be under `Path.cwd()`. An optional `allowed_roots` parameter can widen this.

---

## SSRF Protection

The `is_safe_url()` function prevents the `web_fetch` tool from accessing internal networks:

### Blocked

- **Private IPv4:** 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16, 127.0.0.0/8, 169.254.0.0/16, 0.0.0.0/8
- **Private IPv6:** ::1/128, fc00::/7, fe80::/10
- **Hostnames:** `localhost`, `localhost.localdomain`
- **Schemes:** anything other than `http://` and `https://`
- **URLs without a hostname**

### Allowed

- Any public HTTPS URL
- Any public HTTP URL (logged as a warning)

---

## Secret Scrubbing

The `scrub_secrets()` function detects and redacts credentials from text before they can leak into conversation history, memories, or compaction summaries.

### Detected Patterns

| Pattern | Example | Replacement |
|---------|---------|-------------|
| OpenAI keys | `sk-abc123...` | `<REDACTED_SECRET>` |
| OpenRouter keys | `sk-or-v1-abc...` | `<REDACTED_SECRET>` |
| Anthropic keys | `sk-ant-api03-...` | `<REDACTED_SECRET>` |
| GitHub PATs (classic) | `ghp_abc123...` | `<REDACTED_SECRET>` |
| GitHub PATs (fine-grained) | `github_pat_abc...` | `<REDACTED_SECRET>` |
| Google API keys | `AIzaSy...` | `<REDACTED_SECRET>` |
| AWS access key IDs | `AKIA...` | `<REDACTED_SECRET>` |
| Azure API keys | `api-key: abc123...` | `api-key: <REDACTED_SECRET>` |
| PEM private keys | `-----BEGIN PRIVATE KEY-----` | `<REDACTED_SECRET>` |
| Bearer tokens | `Bearer abc123...` | `Bearer <REDACTED_SECRET>` |
| HuggingFace tokens | `hf_abc123...` | `<REDACTED_SECRET>` |

### Where Scrubbing Happens

1. **Memory saves:** Content is scrubbed before writing to `~/.karna/memory/`
2. **Compaction:** Middle zone is scrubbed before sending to the LLM for summarization
3. **Memory updates:** Scrubbed on every update

---

## Dangerous Command Detection

The `check_dangerous_command()` function scans bash commands for destructive patterns:

| Pattern | What It Catches |
|---------|----------------|
| `rm -rf /` | Recursive delete of root filesystem |
| `dd ... of=/dev/` | Direct write to block device |
| `chmod 777 /` | Setting 777 on root filesystem |
| `:(){ :\|:& };:` | Fork bomb |
| `mkfs.*` | Filesystem format commands |
| `> /dev/sd*` | Redirect to block device |
| `curl ... \| sh` | Piping remote script to shell |
| `wget ... \| sh` | Piping remote script to shell |

When detected:
- In **safe mode** (`safe_mode = true`), the command is blocked outright
- In **standard mode**, the user is warned and prompted for confirmation

---

## Credential Storage Security

| Path | Mode | Purpose |
|------|------|---------|
| `~/.karna/config.toml` | 0644 | Non-secret configuration |
| `~/.karna/credentials/` | 0700 | Credential directory (owner-only) |
| `~/.karna/credentials/*.token.json` | 0600 | Individual credential files (owner-only) |

On startup, `_check_permissions()` warns if credential files or directories have overly permissive modes.

---

## Privacy

Nellie sends **no telemetry**, **no analytics**, and **no usage data** anywhere. The only network requests are:

1. Provider API calls (to the user-configured LLM provider)
2. Web search/fetch (only when the user explicitly uses those tools)
3. MCP connections (only to user-configured MCP servers)

---

## See Also

- [[Permissions]] -- detailed permission configuration
- [[Configuration]] -- config.toml reference including safe_mode
