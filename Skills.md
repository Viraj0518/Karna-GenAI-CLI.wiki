# Skills

Skills extend Nellie with reusable workflows defined as `.md` files. When a skill is active, its instructions are injected into the system prompt, giving Nellie specialized knowledge and behaviors for specific tasks.

---

## What Are Skills?

A skill is a markdown file with YAML frontmatter that contains:
- **Metadata** (name, description, triggers)
- **Instructions** (the body text, injected into the system prompt)

Skills live in `~/.karna/skills/` and are loaded automatically by the `SkillManager` at startup.

The full lifecycle — from dropping a `.md` file into the skills directory to having its instructions injected into the next LLM call:

```mermaid
flowchart LR
    Drop["File drop<br/>~/.karna/skills/*.md"]:::subsys
    Load["SkillManager.load_all<br/>(startup)"]:::core
    Registry["Skill Registry<br/>enabled skills"]:::core
    Input["User input"]:::surface
    Match{"Trigger match?<br/>/slash or keyword"}:::core
    Inject["Inject into<br/>system prompt"]:::good
    Skip["No injection"]:::subsys
    Drop --> Load --> Registry
    Input --> Match
    Registry --> Match
    Match -- "yes" --> Inject
    Match -- "no" --> Skip
    classDef surface fill:#3C73BD,stroke:#1a4780,color:#fff
    classDef core fill:#5A8FCC,stroke:#3C73BD,color:#fff
    classDef subsys fill:#E8EEF5,stroke:#5A8FCC,color:#333
    classDef good fill:#81C784,stroke:#2E7D32,color:#fff
```

---

## Skill File Format

```markdown
---
name: my-skill
description: One-line summary of what this skill does
triggers: ["/my-skill", "keyword match"]
enabled: true
version: 1.0.0
author: Your Name
---

Instructions injected into the system prompt when this skill is active.

You can include any markdown content here -- the entire body after the
frontmatter fence is the skill's instruction text.
```

### Frontmatter Fields

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `name` | string | Yes (falls back to filename) | Unique skill identifier (slug) |
| `description` | string | No | One-line summary |
| `triggers` | list or string | No | Keywords or slash commands that activate this skill |
| `enabled` | boolean | No (default: `true`) | Whether the skill is active |
| `version` | string | No | Optional semver version |
| `author` | string | No | Optional author attribution |

---

## How Triggers Work

Skills are activated by matching user input against their triggers. There are two types:

### Slash Command Triggers

Triggers starting with `/` match at the beginning of user input (exact prefix match):

```yaml
triggers: ["/sql-review", "/review-sql"]
```

When the user types `/sql-review queries/slow.sql`, this skill activates.

### Keyword Triggers

Triggers without a `/` prefix use case-insensitive substring matching:

```yaml
triggers: ["code review", "review this"]
```

When the user types `Can you review this PR?`, the skill activates because "review this" is a substring.

### Matching Rules

1. Only **enabled** skills are considered
2. Slash commands require the input to **start with** the trigger
3. Keywords are matched as **substrings** (case-insensitive)
4. Multiple skills can match the same input

---

## Creating Your First Skill

### Step 1: Create the skill file

```bash
mkdir -p ~/.karna/skills
```

Create `~/.karna/skills/commit-review.md`:

```markdown
---
name: commit-review
description: Review staged changes and suggest a commit message
triggers: ["/commit-review", "review my changes"]
---

When the user asks for a commit review:

1. Run `git diff --cached` to see staged changes
2. Run `git status` to understand the full picture
3. Analyze the changes for:
   - Correctness (bugs, edge cases)
   - Style (naming, formatting)
   - Missing tests
   - Security concerns
4. Suggest a conventional commit message following the format:
   `type(scope): description`
   
   Types: feat, fix, refactor, docs, test, chore, perf
5. Flag anything that should NOT be committed (debug prints, TODOs, credentials)
```

### Step 2: Verify it loaded

In the REPL, type `/skills` to see all loaded skills:

```
> /skills
| Name           | Description                                    | Triggers               | Enabled |
| commit-review  | Review staged changes and suggest a commit ... | /commit-review, rev... | yes     |
```

### Step 3: Use it

```
> /commit-review
```

Or just type naturally: `review my changes before I commit`

---

## Example Skills

<details>
<summary>SQL Query Reviewer</summary>

```markdown
---
name: sql-review
description: Review SQL queries for performance and correctness
triggers: ["/sql-review"]
---

Read the SQL file the user specifies. Check for:
1. Missing indexes on WHERE/JOIN columns
2. SELECT * (suggest specific columns)
3. N+1 query patterns
4. Implicit type casting
5. Missing LIMIT on exploratory queries
6. Suboptimal JOIN order

Suggest concrete improvements with the rewritten query.
```

</details>

<details>
<summary>Test Generator</summary>

```markdown
---
name: gen-tests
description: Generate comprehensive test cases for a module
triggers: ["/gen-tests", "write tests for"]
---

When asked to generate tests:
1. Read the target file thoroughly
2. Identify all public functions/methods
3. For each function, generate tests covering:
   - Happy path (normal input)
   - Edge cases (empty, None, boundary values)
   - Error cases (invalid input, exceptions)
4. Use pytest fixtures for shared setup
5. Follow the existing test patterns in the project
6. Place tests in the conventional location (tests/ mirroring src/)
```

</details>

<details>
<summary>PR Description Writer</summary>

```markdown
---
name: pr-desc
description: Generate a pull request description from the current branch
triggers: ["/pr-desc", "write pr description"]
---

Generate a PR description by:
1. Run `git log main..HEAD --oneline` to see all commits
2. Run `git diff main...HEAD --stat` for changed files summary
3. Run `git diff main...HEAD` for full diff

Structure the description as:
## Summary
Brief description of what changed and why.

## Changes
- Bullet list of key changes

## Testing
How this was tested.

## Checklist
- [ ] Tests pass
- [ ] No console.log / debug prints
- [ ] Documentation updated if needed
```

</details>

---

## `/skills` Command Reference

| Command | Description |
|---------|-------------|
| `/skills` | List all loaded skills with name, description, triggers, enabled status |
| `/skills enable <name>` | Enable a disabled skill (persists to the `.md` file) |
| `/skills disable <name>` | Disable an active skill (persists to the `.md` file) |

### Programmatic Management

The `SkillManager` also supports:

- **Installing from URL:** `await skill_manager.install_skill("https://example.com/my-skill.md")`
- **Installing from local file:** `await skill_manager.install_skill("/path/to/skill.md")`
- **Creating programmatically:** `skill_manager.create_skill(name, description, instructions, triggers)`

---

## Token Budget

Active skill instructions are concatenated and injected into the system prompt. The `SkillManager` respects a token budget (default: 3000 tokens, estimated at ~3 chars/token). If active skills exceed the budget, later skills are truncated with a notice.

---

## See Also

- [[KARNA-md-Guide]] -- project-level instructions (complementary to skills)
- [[Slash-Commands]] -- all available REPL commands
