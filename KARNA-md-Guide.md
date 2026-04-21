# KARNA.md Guide

`KARNA.md` is the project-level instruction file that teaches Nellie about your specific project. It's the single most impactful thing you can configure -- the better this file, the better Nellie's suggestions.

---

## What Is KARNA.md?

A markdown file at the root of your project that contains:
- Your tech stack
- Coding conventions
- Project structure notes
- Boundaries (files Nellie should not touch)
- Team-specific rules

Its contents are injected into Nellie's system prompt at the start of every conversation, giving the model persistent project awareness.

The lifecycle of a `KARNA.md` file from project root to active agent context:

```mermaid
flowchart LR
    Disk["KARNA.md<br/>(+ CLAUDE.md, .cursorrules, …)"]:::subsys
    Discover["1. Discovered<br/>walk up from cwd"]:::core
    Parse["2. Parsed<br/>read markdown, concat siblings"]:::core
    Inject["3. Injected<br/>prepended to system prompt"]:::core
    Reference["4. Referenced<br/>model cites stack / conventions / boundaries"]:::good

    Disk --> Discover --> Parse --> Inject --> Reference
    Reference -. "guides each turn" .-> Loop["Agent Loop"]:::surface

    classDef surface fill:#3C73BD,stroke:#1a4780,color:#fff
    classDef core fill:#5A8FCC,stroke:#3C73BD,color:#fff
    classDef subsys fill:#E8EEF5,stroke:#5A8FCC,color:#333
    classDef good fill:#81C784,stroke:#2E7D32,color:#fff
```

---

## Detection Hierarchy

Nellie looks for project instructions in this order (all are loaded if present):

```
1. KARNA.md           (project root)     -- primary, Nellie-native
2. .karna/             (project dir)      -- per-project config directory
3. CLAUDE.md           (project root)     -- project-instruction file convention
4. .cursorrules        (project root)     -- Cursor compatibility
5. .github/copilot-instructions.md        -- GitHub Copilot compatibility
6. ~/.karna/config.toml                   -- global defaults
```

All detected files are loaded and concatenated. `KARNA.md` takes priority, but existing `CLAUDE.md` or `.cursorrules` files are read automatically -- no migration needed.

---

## Creating KARNA.md

### Quick start

```bash
cd your-project/
nellie init
```

This auto-detects your project type and generates a starter `KARNA.md`. Use `--minimal` for a blank template:

```bash
nellie init --minimal
```

### What `nellie init` does

1. Checks for existing AI config files (`CLAUDE.md`, `.cursorrules`, `.github/copilot-instructions.md`)
2. Detects your project type from files present (Python, Node, Rust, etc.)
3. Generates a `KARNA.md` tailored to the detected stack
4. Creates `.karna/` directory with a `.gitignore`

---

## CLAUDE.md and .cursorrules Compatibility

Nellie reads these files automatically alongside `KARNA.md`:

| File | Origin | How Nellie handles it |
|------|--------|----------------------|
| `CLAUDE.md` | Alternate filename | Read and injected into context alongside KARNA.md |
| `.cursorrules` | Cursor | Read and injected into context alongside KARNA.md |
| `.github/copilot-instructions.md` | GitHub Copilot | Read and injected into context |

If you're migrating from another tool, your existing instructions work immediately. Add a `KARNA.md` for Nellie-specific additions.

---

## Template for Different Teams

### Analytics / Data Team

```markdown
# KARNA.md

## About
Internal analytics platform. Python 3.11 + Polars + DuckDB.

## Conventions
- Data pipelines in pipelines/
- Dashboards in dash/
- Tests mirror source structure in tests/
- Use polars over pandas for new code
- SQL queries go in queries/ as .sql files, not inline strings
- Column names: snake_case, never camelCase

## Important
- Never modify production configs in config/prod/
- Raw data in data/ is gitignored -- never commit CSVs
- Use DuckDB for ad-hoc analysis, PostgreSQL for production
```

### Backend / API Team

```markdown
# KARNA.md

## Stack
Python 3.12, FastAPI, SQLAlchemy, PostgreSQL, Redis

## Conventions
- API routes in routes/
- Business logic in services/ (not in route handlers)
- Database models in models/
- Pydantic schemas in schemas/
- All endpoints need OpenAPI docs (summary + description)
- Use async/await for I/O operations

## Testing
- pytest with httpx.AsyncClient for API tests
- Factory Boy for test data
- Minimum 80% coverage on services/

## Don't touch
- alembic/versions/ (generate migrations, don't hand-edit)
- config/production.py
```

### Frontend Team

```markdown
# KARNA.md

## Stack
TypeScript, React 18, Vite, TailwindCSS

## Conventions
- Components in src/components/ (PascalCase filenames)
- Hooks in src/hooks/ (use prefix)
- Types in src/types/
- Use functional components only
- Prefer composition over inheritance
- CSS: Tailwind utility classes, no inline styles

## Testing
- Vitest + React Testing Library
- Test files co-located: Component.test.tsx
```

---

## Best Practices

1. **Be specific, not generic.** "Use polars over pandas for new code" is better than "Use best practices."

2. **List what NOT to do.** Nellie respects boundaries:
   ```markdown
   ## Don't touch
   - migrations/ (use alembic to generate)
   - .env files (never commit secrets)
   ```

3. **Describe your directory structure.** Nellie uses this to know where to put new files:
   ```markdown
   ## Structure
   - src/services/ -- business logic
   - src/routes/ -- API endpoints  
   - tests/ -- mirrors src/ structure
   ```

4. **Keep it under 2000 words.** The entire file is injected into the system prompt. Concise instructions work better than walls of text.

5. **Update it as your project evolves.** KARNA.md is a living document -- add new conventions as your team agrees on them.

6. **Commit it to your repo.** KARNA.md is meant to be shared with your team. Everyone running Nellie in the same project benefits.

---

## See Also

- [[Memory-System]] -- how Nellie learns preferences beyond KARNA.md
- [[Configuration]] -- global config in `~/.karna/config.toml`
