# Memory System

Nellie's memory system persists knowledge across sessions so the agent learns your preferences, team conventions, and project facts over time. Memories are file-based (`.md` with YAML frontmatter), zero-cost to extract (regex pattern matching, no LLM calls), and automatically injected into every system prompt.

---

## The 4 Memory Types

| Type | What It Captures | Example |
|------|-----------------|---------|
| **user** | Personal info, role, preferences, work style | "I'm a data engineer", "I prefer polars over pandas" |
| **feedback** | Corrections and confirmations from the user | "Don't use print for logging, use the logger", "That's exactly right" |
| **project** | Team conventions, tooling decisions, project facts | "We deploy to AWS", "Our convention is snake_case" |
| **reference** | URLs, external systems, dashboards, documentation | "Docs are at https://...", "Bugs tracked in Linear" |

Memories are constrained to information **NOT derivable** from the current project state. Code patterns, architecture, git history, and file structure should NOT be saved as memories -- those are available via grep/git/KARNA.md.

---

## How Auto-Extraction Works

The `MemoryExtractor` scans user messages for patterns that indicate memory-worthy content. It uses **regex + keyword matching only** -- no LLM calls -- keeping per-turn cost at zero.

```mermaid
flowchart LR
    MSG[User Message] --> SCAN[Pattern Detection]
    SCAN --> |Negative feedback| FB1["feedback: User correction"]
    SCAN --> |Positive feedback| FB2["feedback: User confirmed"]
    SCAN --> |Self-identification| USR["user: Profile info"]
    SCAN --> |Team conventions| PRJ["project: Convention"]
    SCAN --> |URLs, external refs| REF["reference: External link"]
    
    FB1 & FB2 & USR & PRJ & REF --> DEDUP[Deduplication]
    DEDUP --> |Similar exists| SKIP[Skip]
    DEDUP --> |New| RATE[Rate Limiter]
    RATE --> |Too soon| WAIT[Wait]
    RATE --> |OK| SCRUB[Secret Scrub]
    SCRUB --> SAVE[Save to ~/.karna/memory/]
```

### Pattern Categories

<details>
<summary>Negative feedback patterns</summary>

Detects corrections like:
- "No, don't do that"
- "That's wrong / incorrect / not right"
- "Please don't / stop / avoid / never"
- "Instead of X, use Y"
- "Always use X" / "Never use Y"

</details>

<details>
<summary>Positive feedback patterns</summary>

Detects confirmations like:
- "Yes, exactly" / "That's right" / "That's perfect"
- "Keep doing that" / "Good approach"
- "That's correct"

</details>

<details>
<summary>User profile patterns</summary>

Detects self-identification like:
- "I'm a data engineer" / "I am new to Python"
- "I work on/at/with..."
- "My role is..." / "My name is..."
- "I prefer / usually / typically..."

</details>

<details>
<summary>Project fact patterns</summary>

Detects team conventions like:
- "We use / deploy / host..."
- "Our convention / standard / rule is..."
- "The database is in / at / on..."
- "We don't / never / always..."

</details>

<details>
<summary>Reference patterns</summary>

Detects external pointers like:
- URLs (https://...)
- "Bugs tracked in..." / "Docs are at..."
- "Check the dashboard / wiki / docs"
- "Slack channel #..."

</details>

### Safety Measures

- **Rate limiting:** Minimum 5 turns between saves to avoid spam
- **Deduplication:** Checks word overlap against existing memories (60% threshold)
- **Secret scrubbing:** API keys, tokens, and credentials are redacted before saving
- **Max 1 save per turn:** Only the highest-priority candidate is persisted

---

## Memory File Format

Each memory is a `.md` file in `~/.karna/memory/` with YAML frontmatter:

```markdown
---
name: Always use ruff for linting
description: User correction: always use ruff, not flake8
type: feedback
---

User said: Always use ruff for linting, not flake8.

Context: The user corrected the assistant's approach.
```

Filename format: `{type}_{slugified_name}.md` (e.g., `feedback_always_use_ruff.md`)

---

## MEMORY.md Index

A `MEMORY.md` file lives alongside the memory files and serves as a compact index injected into every system prompt:

```markdown
# Memory Index

- [Always use ruff](feedback_always_use_ruff.md) -- User correction: always use ruff
- [Data engineer role](user_data_engineer_role.md) -- User self-identification: I'm a data engineer
- [Deploy to AWS](project_deploy_to_aws.md) -- Project decision: we deploy to AWS
```

The index is updated automatically when memories are saved or deleted.

---

## Memory Lifecycle

```mermaid
flowchart TB
    CREATE[User says something<br/>memory-worthy] --> EXTRACT[MemoryExtractor<br/>pattern detection]
    EXTRACT --> DEDUP[Dedup against<br/>existing memories]
    DEDUP --> SCRUB[Secret scrubbing]
    SCRUB --> SAVE[Save .md file +<br/>update MEMORY.md index]
    
    SAVE --> LOAD[Loaded at session start]
    LOAD --> INJECT[Injected into<br/>system prompt]
    
    INJECT --> STALE{Age > 7 days?}
    STALE --> |Yes| WARN[Staleness warning<br/>appended]
    STALE --> |No| USE[Used by model]
    WARN --> USE
    
    USE --> UPDATE[Updated via /memory]
    USE --> FORGET[Deleted via /memory forget]
    
    style CREATE fill:#2D5A3D,color:#fff
    style SAVE fill:#3C73BD,color:#fff
    style INJECT fill:#5B3A7A,color:#fff
```

### Staleness Warnings

Memories older than 7 days get a staleness warning appended:

> This memory is 14 days old. Memories are point-in-time observations, not live state -- claims about code behavior or file:line citations may be outdated. Verify against current code before asserting as fact.

This prevents the model from treating old memories as gospel when the codebase has evolved.

---

## `/memory` Command Reference

| Command | Description |
|---------|-------------|
| `/memory` | List all memories (name, type, description, age) |
| `/memory search <query>` | Full-text keyword search across all memories |
| `/memory show <name>` | Display full content of a memory by name (supports partial match) |
| `/memory forget <name>` | Delete a memory and remove its index entry |

---

## Configuration

| Setting | Default | Description |
|---------|---------|-------------|
| Memory directory | `~/.karna/memory/` | Root directory for memory files |
| Max memory files | 200 | Maximum number of memory files loaded |
| Token budget | 2000 tokens | Max tokens allocated to memories in the system prompt |
| Staleness threshold | 7 days | Age after which staleness warnings are added |
| Min turns between saves | 5 | Rate limiter for auto-extraction |

---

## See Also

- [[KARNA-md-Guide]] -- project-level instructions (complements memory)
- [[Security]] -- secret scrubbing protects memories from credential leaks
