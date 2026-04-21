# Security Model

Nellie's threat model assumes the LLM is an untrusted party: its output can be (a) wrong, (b) adversarially poisoned via prompt injection, or (c) wrong-on-purpose from a misconfigured provider. Every external action the agent takes is therefore gated by a guard. The four core guards live in a single source-of-truth module, [`karna/security/guards.py`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/security/guards.py), so bypassing one in a tool is a visible import-level change.

This page covers the hardening in place on the `dev` branch at commit `97515e1`.

Each attack vector maps to a dedicated guard — compromise requires bypassing both the tool surface and the named function in `karna/security/guards.py`:

```mermaid
flowchart LR
    subgraph Attacks["Attack surface (from LLM output)"]
        direction TB
        A1["Path traversal<br/>../../etc/passwd"]:::bad
        A2["SSRF<br/>http://169.254.169.254"]:::bad
        A3["Secret leakage<br/>sk-…, AKIA…, PEM"]:::bad
        A4["Dangerous command<br/>rm -rf /, curl | sh"]:::bad
        A5["Prompt injection<br/>poisoned tool output"]:::bad
    end

    subgraph Guards["Guards in karna/security/guards.py"]
        direction TB
        G1["is_safe_path<br/>+ allowed_roots"]:::good
        G2["is_safe_url<br/>+ Playwright route hook"]:::good
        G3["scrub_secrets<br/>regex redaction"]:::good
        G4["check_dangerous_command<br/>+ safe_mode block"]:::good
        G5["Permissions + notebook<br/>subprocess sandbox"]:::good
    end

    A1 --> G1
    A2 --> G2
    A3 --> G3
    A4 --> G4
    A5 --> G5

    classDef surface fill:#3C73BD,stroke:#1a4780,color:#fff
    classDef core fill:#5A8FCC,stroke:#3C73BD,color:#fff
    classDef subsys fill:#E8EEF5,stroke:#5A8FCC,color:#333
    classDef bad fill:#E57373,stroke:#C62828,color:#fff
    classDef good fill:#81C784,stroke:#2E7D32,color:#fff
```

## Path-traversal guard

[`is_safe_path`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/security/guards.py#L57) decides whether a filesystem path is reachable from the current working directory and isn't sensitive. Sensitive locations are:

- Exact paths: `/etc/shadow`, `/etc/passwd`, `/etc/sudoers`.
- Prefixes: `~/.ssh`, `~/.gnupg`, `~/.aws`, `~/.karna/credentials`, `/etc/ssh`, `/dev`, `/proc`, `/sys`.
- Basename patterns anywhere: `id_rsa`, `id_ed25519`, `*.pem`, `*.key`, `credentials.json`, `service-account.json`, `.env`.

Prefix-matching uses [`Path.is_relative_to`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/security/guards.py#L103) rather than string prefix — this is what makes Windows backslash paths work correctly. Callers supply an optional `allowed_roots` list for stricter sandboxing; when omitted, the resolved path must be under `Path.cwd()`.

Used by [`read`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tools/read.py#L109), [`edit`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tools/edit.py#L36), and [`write`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tools/write.py#L35).

## SSRF guard

[`is_safe_url`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/security/guards.py#L224) rejects URLs that target internal networks — crucial when a model can suggest arbitrary URLs. Blocks:

- Non-HTTP(S) schemes (`file://`, `ftp://`, `gopher://`, …).
- URLs with no hostname.
- Hostnames `localhost`/`localhost.localdomain`.
- Any IP in private/reserved networks — IPv4 (10/8, 172.16/12, 192.168/16, 127/8, 169.254/16 link-local, 0/8) or IPv6 (::1/128, fc00::/7 unique-local, fe80::/10 link-local). The check is delegated to [`_is_private_ip`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/security/guards.py#L213).

The guard runs in three places on every request:

1. Up-front in [`web_fetch`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tools/web_fetch.py#L128) before any network call.
2. Up-front in the [`browser`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tools/browser.py#L181) tool's `navigate` action.
3. **Per-request** inside the Playwright browser via a `page.route("**/*", ...)` hook — see [`_ssrf_route`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tools/browser.py#L103). This catches subresources and redirect targets, so a page that redirects to `http://169.254.169.254/` (AWS metadata) fails at the network boundary, not after the fetch.

## Secret scrubbing

[`scrub_secrets`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/security/guards.py#L168) replaces well-known key shapes with `<REDACTED_SECRET>`. Patterns:

- `sk-…` (OpenAI/generic), `sk-or-v1-…` (OpenRouter), `sk-ant-…` (Anthropic, incl. api03-*)
- GitHub PATs: classic `ghp_…` and fine-grained `github_pat_…`
- Google API keys `AIzaSy…` (39 chars)
- AWS access-key IDs `AKIA…`
- Azure / generic 32-hex keys, but **only** when preceded by a clear header label like `api-key:` or `x-api-key:` — this avoids false positives on git SHAs and MD5 sums.
- PEM private key blocks, `Bearer …` tokens, HuggingFace `hf_…`.

The function is applied wherever external output might surface secrets — most importantly in the database tool's [connect-failure handler](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tools/database.py#L484) where a raw driver exception would otherwise echo the DSN (`postgres://user:password@host/…`) back into the conversation and from there into session storage.

## Dangerous command detection

[`check_dangerous_command`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/security/guards.py#L278) scans a bash command for destructive patterns and returns a human-readable reason string when it matches. The patterns ([`DANGEROUS_PATTERNS`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/security/guards.py#L266)):

- `rm -rf /` (recursive delete of root)
- `dd … of=/dev/…` (direct block-device write)
- `chmod 777 /` on root
- Classic shell fork bomb
- `mkfs.*` (format command)
- Redirects to `/dev/sd*`
- `curl … | sh` / `wget … | sh` (piping a remote script to a shell)

The [`bash`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tools/bash.py#L71) tool calls this before execution: with safe-mode enabled the tool blocks; without safe-mode it warns and runs (so an operator can still e.g. `mkfs` intentionally).

## Notebook sandboxing

The [`notebook`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tools/notebook.py#L194) tool's execute actions — [`_execute_full`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tools/notebook.py#L335) and [`_execute_single`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tools/notebook.py#L356) — run cells through `jupyter nbconvert` or `papermill` in a subprocess. They **do not** fall back to in-process evaluation: if neither backend is installed, the tool returns an error telling the user to `pip install jupyter nbconvert`. This is deliberate — executing model-generated cell source in the host interpreter would give poisoned/hallucinated output the full capability of the agent. See the docstring at [notebook.py#L358](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tools/notebook.py#L358).

## Database tool

The [`db`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tools/database.py#L388) tool has three defence layers.

**Parameterised queries.** The `query` action requires the SQL string and the `params` list to be separate — placeholders (`?` for SQLite, `%s` for Postgres/MySQL) are bound at execution time, never string-interpolated. The validation lives in [`_do_query`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tools/database.py#L514) and the docstring on the schema ([database.py#L403](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tools/database.py#L403)) tells the model explicitly: don't interpolate user input. Read-only mode is on by default and enforced by [`_is_read_only_sql`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tools/database.py#L33).

**DSN private-host rejection.** [`_ssrf_reject_private_host`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tools/database.py#L348) runs inside `_do_connect` before any driver call. It extracts the host from the connection string, probes it with `is_safe_url`, and refuses loopback / RFC-1918 / link-local targets — so a model can't coax the tool into connecting to `postgres://…@localhost/` or the AWS metadata service.

**Credential scrubbing on errors.** Both the `ImportError` and generic-exception branches of `_do_connect` wrap the exception in [`scrub_secrets`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tools/database.py#L484) before returning — so even if a driver echoes back the DSN, password material is replaced before the string leaves the tool.

## Comms body cap

[`CommsTool`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tools/comms.py#L32) caps message bodies at 1 MB — see [`_MAX_MESSAGE_BYTES`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tools/comms.py#L19). The enforcement runs on both [`send`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tools/comms.py#L97) and [`reply`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tools/comms.py#L158) actions. Without this a runaway model could fill the inbox disk before anything else noticed.

## Related

- [`karna/security/scrub.py`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/security/scrub.py) — lower-level scrubbing helpers.
- [`karna/agents/safety.py`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/agents/safety.py) — loop-level safety primitives that used to hold the path lists (now consolidated into `guards.py`).
- [`SECURITY.md`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/SECURITY.md) — repo-level disclosure policy.
