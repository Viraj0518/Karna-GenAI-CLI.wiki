# TUI Guide

> **Heads-up (2026-04-21):** the active REPL is now [`karna/tui/hermes_repl.py`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tui/hermes_repl.py) — a `patch_stdout`-wrapped `Application(full_screen=False)` ported from Hermes so native terminal scrollback / scrollbar / copy-paste all work. The page below still describes the legacy `repl.py` behaviour, which lives behind the one-line rollback flag `_USE_HERMES_REPL` in [`karna/tui/__init__.py`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tui/__init__.py). Keybindings map verbatim; visual chrome is moving under the [TUI Component Library](./TUI-Components).

Nellie's terminal UI is a prompt_toolkit `Application` with a split-pane layout: a scrollable output window on top, a status bar, and a persistent input window below. The legacy implementation lives in [`karna/tui/repl.py`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tui/repl.py); the entry point is [`run_repl`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tui/repl.py#L838).

The REPL coordinates three concurrent actors — the input loop, the agent task, and the output writer — that share state via `REPLState`. The new `hermes_repl` wraps the whole thing in a `patch_stdout()` context so Rich writes never fight prompt_toolkit for stdout:

```mermaid
flowchart LR
    subgraph PS["patch_stdout() context (hermes_repl)"]
        App["prompt_toolkit Application<br/>(full_screen=False)"]:::surface
        subgraph Actors["Concurrent actors"]
            Loop["Input Loop<br/>accept handler"]:::core
            Agent["Agent Task<br/>_run_agent_turn"]:::core
            Writer["TUIOutputWriter<br/>ring buffer 5k lines"]:::core
        end
        State["REPLState<br/>input_queue · cost · ctx · scroll_locked"]:::subsys
    end
    Loop -- "enqueue steering" --> State
    State -- "queued msg at boundary" --> Agent
    Agent -- "render chunks" --> Writer
    Writer -- "update view" --> App
    Loop --> App
    classDef surface fill:#3C73BD,stroke:#1a4780,color:#fff
    classDef core fill:#5A8FCC,stroke:#3C73BD,color:#fff
    classDef subsys fill:#E8EEF5,stroke:#5A8FCC,color:#333
```

## Layout

The layout is built in [`_build_application`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tui/repl.py#L697). Output is rendered into a capped-size buffer owned by [`TUIOutputWriter`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tui/repl.py#L152) — it holds at most `_MAX_OUTPUT_LINES` (5,000) rendered chunks. When a tool dumps a 100 MB CSV the ring buffer evicts the oldest chunks rather than starving the render loop; eviction is size-exact (`del lst[:overflow]`) so nothing more than necessary is lost. A [`RedirectedConsole`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tui/repl.py#L248) routes every Rich `print()` through the writer so Rich output never fights prompt_toolkit for stdout.

Shared state between the input loop and the agent task lives on [`REPLState`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tui/repl.py#L285): the steering-message queue, agent-running flag, status text, session cost, context tokens used, the output window reference, and the scroll-lock flag.

## Keybindings

All bindings are defined in one block starting at [repl.py#L1053](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tui/repl.py#L1053).

| Key | Action | Code |
|-----|--------|------|
| `Esc` then `Enter` | Insert newline in input buffer | [L1055](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tui/repl.py#L1055) |
| `Ctrl-C` | Force-cancel running agent; otherwise clear input | [L1059](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tui/repl.py#L1059) |
| `Esc` (alone) | Soft interrupt — stop at next checkpoint | [L1080](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tui/repl.py#L1080) |
| `Ctrl-D` | Exit the REPL | [L1096](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tui/repl.py#L1096) |
| `PgUp` | Scroll output up by one page | [L1131](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tui/repl.py#L1131) |
| `PgDn` | Scroll output down by one page | [L1136](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tui/repl.py#L1136) |
| `Ctrl-Up` | Scroll output up one line | [L1141](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tui/repl.py#L1141) |
| `Ctrl-Down` | Scroll output down one line | [L1145](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tui/repl.py#L1145) |
| `Home` | Jump to top of output (locks scroll) | [L1149](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tui/repl.py#L1149) |
| `End` | Jump to bottom (re-enables autoscroll) | [L1156](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tui/repl.py#L1156) |
| `Ctrl-G` | Open `$EDITOR` with current input buffer | [L1165](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tui/repl.py#L1165) |

`Enter` alone submits the current input (accept handler wired up on the [input buffer](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tui/repl.py#L1044) around L934). Mouse-wheel scroll is handled by prompt_toolkit because the output window is focusable + `mouse_support=True`.

## Esc vs Ctrl-C

Two different semantics, deliberately. **Ctrl-C** is a hard cancel: it calls `task.cancel()` on the agent's asyncio task and immediately clears `interrupt_requested` so the next turn starts with a clean slate — this last part matters because the recommended sequence is "Esc, then Ctrl-C if it doesn't wind down," and forgetting to clear the flag would have the next turn abort on its first event. That fix lives in the [Ctrl-C handler at L1071](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tui/repl.py#L1071).

**Esc alone** is a soft interrupt: it sets `state.interrupt_requested = True` and lets the agent loop notice at its next tool-boundary checkpoint, so the loop can wind down cleanly (finish the in-flight tool, flush the transcript to session storage, unlock any serialisation primitives). The status bar flips to `interrupting…` until the loop acknowledges.

The `Esc` binding intentionally does **not** use `eager=True`, because the `Esc` + `Enter` binding at L1055 starts with the same Esc byte — prompt_toolkit needs the moment after the raw Esc byte to decide whether a follow-on byte is arriving. Eager would dispatch the soft-interrupt on the initial Esc and swallow the Esc+Enter newline sequence. The comment at [L1075–L1079](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tui/repl.py#L1075) spells this out.

## Status bar

Assembled in [`_status_bar_text`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tui/repl.py#L774) — rendered once per tick via a `FormattedTextControl`. From left to right:

- **Running status / long-run charm.** If the agent is running, shows status text; after a threshold, shows a long-run indicator.
- **Context usage bar.** A 10-cell bar rendered by [`_ctx_bar`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tui/repl.py#L127), coloured by [`_ctx_color`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tui/repl.py#L133) (green → cyan → yellow → red as usage climbs).
- **Queued-message indicator.** `✉ N queued` in amber when mid-stream steering messages are waiting in `state.input_queue`. Rendered at [L774–L776](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tui/repl.py#L774). Persistent across event boundaries so the user knows the agent hasn't forgotten their message — the queued message is injected on the next tool-call boundary, not the next LLM response.
- **Session cost.** `$0.xxxx` total USD, from the cost tracker.
- **Session duration.** `M:SS` since `run_repl` started.

## Scroll model

Autoscroll is the default: new output chunks bump the view to the bottom. The moment the user manually scrolls up (PgUp, Ctrl-Up, wheel), [`_scroll`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tui/repl.py#L1121) sets `state.output_scroll_locked = True` which suppresses autoscroll — so incoming tool output doesn't yank the viewport away while they're reading history. `End` re-enables autoscroll by setting the vertical_scroll past the end (prompt_toolkit clamps) and clearing the flag; `Home` keeps it locked so they stay at the top.

The output window is rendered with `allow_scroll_beyond_bottom=False` and a clean scrollbar (no arrow buttons). See [L730–L731](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tui/repl.py#L730) — the comment just above explains that `display_arrows=False` was necessary because an earlier iteration rendered arrows that didn't actually move the view.

## Mid-stream steering

While the agent is running, the user can type a new message and press `Enter`. Instead of starting a new turn immediately, the accept handler pushes the message onto `state.input_queue`. The agent loop checks the queue at each event boundary (see the `# Check for queued steering messages` block around [L557](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tui/repl.py#L557) inside `_run_agent_turn`) and injects queued text into the conversation before the next provider call. The status-bar `✉ N queued` tells the user their message hasn't been dropped.

## Session/model pickers

The TUI also exposes two ancillary pickers: [`karna/tui/session_picker.py`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tui/session_picker.py) for resuming past conversations (FTS-searchable against the SQLite session store) and [`karna/tui/model_picker.py`](https://github.com/Viraj0518/Karna-GenAI-CLI/blob/dev/karna/tui/model_picker.py) for switching provider+model mid-session.
