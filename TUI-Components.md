# Nellie TUI Component Library

`karna.tui.cc_components` is a Python + Rich component library for the Nellie TUI — rendering chat, markdown, diffs, status bar, spinners, permission dialogs, pickers, search, tasks, input primitives, and small dialogs.

**Status:** library-only. Rendering primitives land here; the REPL wiring pass (streaming events → these components) is a separate decision point — see [Integration Gaps](#integration-gaps).

**Totals:** 11 modules · 81 exported symbols · 132 tests green · ~5,500 LOC.

Per-module source and tests:

- [karna/tui/cc_components/](https://github.com/Viraj0518/Karna-GenAI-CLI/tree/dev/karna/tui/cc_components)
- [tests/test_cc_*.py](https://github.com/Viraj0518/Karna-GenAI-CLI/tree/dev/tests)
- [docs/CC_COMPONENT_LIBRARY.md](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/docs/CC_COMPONENT_LIBRARY.md) — the in-repo living doc (source of truth)

---

## Why port Nellie and not extend Hermes?

Nellie's TUI is built on Hermes-style patterns (MIT — see [NOTICES](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/NOTICES.md)). The shell uses: `prompt_toolkit.Application(full_screen=False)` wrapped in `patch_stdout()`, which makes native terminal scrollback, copy/paste, and the OS scrollbar Just Work.

the Nellie's edge is its chrome: the `✦ Thinking…` panel with live token counts, the `⎿` tool-result branch glyph, the structured diff with per-hunk gutters, the one-line status bar with model / context / effort / PR / memory indicators, the permission-prompt taxonomy, the cute 173-verb spinner vocabulary. None of that is in Hermes. The port mirrors the component shapes 1:1 onto Rich renderables.

## Brand skin

| Brand token | Value | Where |
|---|---|---|
| Accent brand colour | `#3C73BD` | `karna.tui.design_tokens.COLORS.accent.brand` |
| Assistant label | `◆ nellie` | `karna.tui.hermes_display.NELLIE_ASSISTANT_LABEL` |
| Thinking glyph | `✦` | `karna.tui.cc_components.spinners.THINKING_GLYPH` |
| Tool-call glyph | `●` | Nellie-parity |
| Tool-result branch | `⎿` | `karna.tui.hermes_display.NELLIE_TOOL_RESULT_GLYPH` |

---

The 11 modules group into four logical clusters — content rendering, runtime control, input primitives, and dialogs:

```mermaid
flowchart TB
    Lib["karna.tui.cc_components<br/>(11 modules · 81 symbols)"]:::core
    subgraph Content["Content"]
        Chat["chat.py"]
        MD["markdown.py"]
        Diffs["diffs.py"]
    end
    subgraph Control["Control"]
        Status["status.py"]
        Spin["spinners.py"]
        Tasks["tasks.py"]
    end
    subgraph Input["Input"]
        In["input.py"]
        Search["search.py"]
        Pickers["pickers.py"]
    end
    subgraph Dialogs["Dialogs"]
        Perms["permissions.py"]
        Dlg["dialogs.py"]
    end
    Lib --> Content
    Lib --> Control
    Lib --> Input
    Lib --> Dialogs
    class Content,Control,Input,Dialogs subsys
    class Chat,MD,Diffs,Status,Spin,Tasks,In,Search,Pickers,Perms,Dlg subsys
    classDef core fill:#5A8FCC,stroke:#3C73BD,color:#fff
    classDef subsys fill:#E8EEF5,stroke:#5A8FCC,color:#333
```

---

## Module map

| Module | Upstream Nellie source | Public surface | Tests |
|---|---|---|---|
| [`chat.py`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tui/cc_components/chat.py) | `Message.tsx`, `MessageRow.tsx`, `Messages.tsx`, `MessageResponse.tsx`, `MessageTimestamp.tsx`, `InterruptedByUser.tsx`, `MessageSelector.tsx`, `messages/*`, `VirtualMessageList.tsx`, `messageActions.tsx` | `ChatMessage`, `render_user_message`, `render_assistant_message`, `render_tool_message`, `render_system_message`, `render_message_row`, `render_messages`, `wrap_response`, `render_timestamp`, `render_model_label`, `render_interrupted_by_user`, `render_actions_menu`, `render_message_selector`, `MessageAction`, `format_timestamp` | 25 |
| [`markdown.py`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tui/cc_components/markdown.py) | `Markdown.tsx`, `MarkdownTable.tsx`, `HighlightedCode.tsx`, `HighlightedCode/Fallback.tsx`, `utils/markdown.ts`, `utils/cliHighlight.ts`, `utils/hyperlink.ts` | `render_markdown`, `render_table`, `highlight_code`, `detect_language_from_path` | 32 |
| [`diffs.py`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tui/cc_components/diffs.py) | `StructuredDiff.tsx`, `StructuredDiff/*`, `FileEditToolDiff.tsx`, `FileEditToolUpdatedMessage.tsx`, `FileEditToolUseRejectedMessage.tsx`, `FallbackToolUseErrorMessage.tsx`, `FallbackToolUseRejectedMessage.tsx`, `NotebookEditToolUseRejectedMessage.tsx`, `FilePathLink.tsx` | `render_structured_diff`, `render_file_edit_accepted`, `render_file_edit_rejected`, `render_tool_error`, `render_tool_rejected`, `render_file_path_link` | 8 |
| [`status.py`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tui/cc_components/status.py) | `StatusLine`, `ContextVisualization`, `TokenWarning`, `EffortIndicator`, `PRBadge`, `CostThresholdDialog`, `useMemoryUsage` | `render_status_line`, `render_context_bar`, `render_token_warning`, `render_effort_indicator`, `render_pr_badge`, `render_cost_threshold_alert`, `render_memory_usage` | 12 |
| [`spinners.py`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tui/cc_components/spinners.py) | `Spinner`, `ToolUseLoader`, `agentProgressLine`, `constants/spinnerVerbs.ts` (173 verbs verbatim) | `BRAILLE_FRAMES`, `SPINNER_FRAMES`, `THINKING_GLYPH`, `TOOL_MESSAGES`, `ALL_SPINNER_VERBS`, `pick_tool_message`, `render_thinking_line`, `render_tool_loader`, `render_bash_progress`, `render_agent_progress_line`, `render_coordinator_status` | 11 |
| [`permissions.py`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tui/cc_components/permissions.py) | `permissions/*`, `TrustDialog`, `MCPServerApprovalDialog`, `BypassPermissionsModeDialog`, `ApproveApiKey` | `ToolPermissionChoice`, `prompt_tool_permission`, `prompt_mcp_server_approval`, `prompt_api_key_trust`, `prompt_bypass_permissions`, `render_permission_allowlist` | 6 |
| [`pickers.py`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tui/cc_components/pickers.py) | `ModelPicker`, `ThemePicker`, `OutputStylePicker`, `LanguagePicker`, `CustomSelect` | `Picker`, `pick_model`, `pick_theme`, `pick_output_style`, `pick_language` | 9 |
| [`search.py`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tui/cc_components/search.py) | `HistorySearchDialog`, `GlobalSearchDialog`, `QuickOpenDialog`, `SearchBox`, `TagTabs` | `history_search`, `global_search`, `quick_open_file`, `TagTabs`, `render_search_box`, `fuzzy_match` | 10 |
| [`tasks.py`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tui/cc_components/tasks.py) | `TaskListV2`, `tasks/*`, `agents/*`, `CompactSummary`, `ResumeTask`, `SessionPreview`, `SessionBackgroundHint` | `render_task_list`, `render_compact_summary`, `render_resume_task_prompt`, `render_session_preview`, `render_session_background_hint`, `render_agent_list` | 7 |
| [`input.py`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tui/cc_components/input.py) | `PromptInput`, `VimTextInput`, `ScrollKeybindingHandler`, `ConfigurableShortcutHint`, `ClickableImageRef` | `VimMode`, `VimTextInput`, `ScrollKeybindings`, `attach_configurable_shortcut_hint`, `render_clickable_image_ref` | 5 |
| [`dialogs.py`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tui/cc_components/dialogs.py) | `ExitFlow`, `IdleReturnDialog`, `PressEnterToContinue`, `ThinkingToggle`, `Wizard`/`WizardProvider`, `KeybindingWarnings`, small prompts | `confirm`, `press_enter_to_continue`, `exit_flow`, `idle_return`, `render_thinking_toggle`, `render_ctrl_o_to_expand`, `run_wizard`, `render_keybinding_warnings`, `IdleReturnAction`, `random_goodbye` | 7 |

---

## Usage

All public symbols are re-exported from `karna.tui.cc_components.__init__`:

```python
from karna.tui.cc_components import (
    render_markdown,                    # replaces the ad-hoc Hermes markdown renderer
    render_structured_diff,             # for Edit / Write tool results
    render_file_edit_accepted,          # header + diff panel on accepted edits
    render_status_line,                 # one-line bottom bar
    render_thinking_line,               # "✦ Thinking · 4s · ↑ 2.1k tok · esc"
    render_tool_loader,                 # "● Tool(ctx) <frame>" + verb below
    prompt_tool_permission,             # 4-way allow/deny async prompt
    history_search, global_search,      # Ctrl-R / slash search async flows
    pick_model, pick_theme,             # async pickers
)
```

Callers supply data (message lists, diff hunks, token counts, tool names). Renderers return `rich.console.RenderableType`; interactive dialogs return concrete choices via `prompt_toolkit` Applications running under `patch_stdout()`.

---

## Integration gaps

These are runtime-subsystem hooks the library intentionally does NOT own. Each is called out in the responsible module's docstring.

| Gap | Owner subsystem | Flagged by |
|---|---|---|
| `render_pr_badge` needs `gh pr status` polling | new `karna/integrations/gh_status.py` | `status.py` |
| `render_memory_usage` needs a process-resource sampler (the Nellie's `useMemoryUsage` polls every 10s) | new `karna/telemetry/process.py` | `status.py` |
| `render_cost_threshold_alert` needs a cost hook fired at the threshold crossing | `karna/costs/hooks.py` (exists) | `status.py` |
| `IdeStatusIndicator` (deliberately not ported) | IDE-MCP bridge | `status.py` |
| `PermissionManager.request_approval` is bool-only — the Nellie's 4-way `ToolPermissionChoice` surfaces `deny_always` → `session_denies` | `karna/permissions/manager.py` | `permissions.py` |
| `render_compact_summary` expects before/after token counts + summary text | `karna/compaction/compactor.py` | `tasks.py` |
| `render_session_preview` expects pre-loaded lite logs | `karna/sessions/picker.py` | `tasks.py` |
| `render_session_background_hint` needs `active_count` from a task-manager snapshot | `karna/tui/taskmanager.py` | `tasks.py` |
| `render_agent_list` needs an agent-registry snapshot feed | `karna/agents/registry.py` | `tasks.py` |
| `rapidfuzz` is an optional dep — module degrades to pure-Python ranker | `pyproject.toml [project.optional-dependencies]` | `search.py` |

---

## Nellie semantics not mapped 1:1

Rich is not a React reconciler. Where the Nellie's behaviour depends on Ink-only primitives, the port picks a sensible Rich equivalent:

- **React reconciler / `VirtualMessageList` / `useVirtualScroll`** — replaced by a "show last N + overflow summary" pager. Native terminal scrollback covers the rest.
- **Ink `useTerminalSize` + horizontal flex** — transcript-mode gutter (timestamp + model) stacks above the body instead of sitting left of it.
- **`cachedLexer` / `cachedHighlight` token cache** — Rich re-renders on every print; wrap `render_markdown` in `functools.lru_cache` if hot.
- **`StreamingMarkdown` monotonic block-boundary trick** — no Rich equivalent. Re-render on each delta.
- **`color-diff` NAPI module (node-only)** — no per-token syntax highlighting in diffs. Block colour only, matching the Nellie's own env-gated fallback path.
- **Partial borders (`borderStyle="dashed" borderLeft={false}`)** — Rich `Panel` is full border or nothing.
- **Word-level paired-line diff** — ~200 LOC of paired-line logic skipped. Line-level only.
- **Live theme preview (`setPreviewTheme` / `cancelPreview`)** — Nellie lacks a reactive theme bus; picker selection is final.
- **Free-text filter typing in pickers** — deferred to legacy `karna.tui.model_picker`.
- **`Onboarding.tsx`** — pure flow orchestration over 6 Nellie-incompatible steps. Render primitives ported; flow isn't.
- **`messageActions.tsx` keybinding dispatcher** — shape ported; key dispatch lives in the REPL layer.
- **`MessageSelector` file-history / summarize sub-flows** — cursor windowing ported; the restore / summarize picker is follow-up.
- **`linkifyIssueReferences`** — belongs in a separate enrichment pass; Rich's Markdown wouldn't see the rewrites.

---

## Commit trail on `dev`

| Cluster | Commit |
|---|---|
| `[cc-port-status]` | [`773fd10`](https://github.com/Viraj0518/Karna-GenAI-CLI/commit/773fd10) |
| `[cc-port-markdown]` | [`98d49bb`](https://github.com/Viraj0518/Karna-GenAI-CLI/commit/98d49bb) |
| `[cc-port-diffs]` | [`a13cf1d`](https://github.com/Viraj0518/Karna-GenAI-CLI/commit/a13cf1d) |
| `[cc-port-chat]` | [`9cad6c8`](https://github.com/Viraj0518/Karna-GenAI-CLI/commit/9cad6c8) |
| `[cc-port-permissions]` | [`3d08f7b`](https://github.com/Viraj0518/Karna-GenAI-CLI/commit/3d08f7b) |
| `[cc-port-spinners]` | [`c64640c`](https://github.com/Viraj0518/Karna-GenAI-CLI/commit/c64640c) |
| `[cc-port-tasks]` | [`f2bdd5f`](https://github.com/Viraj0518/Karna-GenAI-CLI/commit/f2bdd5f) |
| `[cc-port-input-dialogs]` | [`5a8bf5d`](https://github.com/Viraj0518/Karna-GenAI-CLI/commit/5a8bf5d) |
| `[cc-port-pickers]` | [`8810e70`](https://github.com/Viraj0518/Karna-GenAI-CLI/commit/8810e70) |
| `[cc-port-search]` | [`ab68363`](https://github.com/Viraj0518/Karna-GenAI-CLI/commit/ab68363) |
| `[cc-port-init]` (re-export wire-up) | [`dced0d6`](https://github.com/Viraj0518/Karna-GenAI-CLI/commit/dced0d6) |

---

## Testing

```bash
pytest tests/test_cc_*.py -q
# → 132 passed in ~1.5s
```

---

## Licensing

The ported components mirror the shape of the Nellie's TSX components; Nellie is proprietary Anthropic software, the port is derivative only insofar as function shapes and glyph vocabularies match. No Nellie source is included. See [NOTICES](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/NOTICES.md) for MIT-licensed third-party code (Hermes, OpenClaw, etc.) and [LICENSE](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/LICENSE.md) for Nellie's proprietary terms.

---

## Next steps

1. **REPL integration pass** — wire each cluster into `karna/tui/hermes_repl.py` streaming event handlers. Biggest wins: `render_structured_diff` for Edit/Write tool results, `render_tool_loader` during tool runs, `render_status_line` for the bottom bar, `render_thinking_line` replacing the current thinking indicator.
2. **Runtime-subsystem hookups** — eight caller-side dependencies with named owners (see table above).
3. **REPL-layer keybinding dispatch** — `messageActions` keys (copy / rewind / branch) need a dispatcher in `hermes_repl.py` that routes into the ported `render_actions_menu` shape.
4. **Optional-dep declaration** — add `rapidfuzz` to `pyproject.toml [project.optional-dependencies].search`.
