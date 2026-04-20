# Agent Loop

The agent loop is the heart of Nellie -- the iterative cycle that sends messages to the LLM, executes requested tools, appends results, and repeats until the model produces a final response with no tool calls.

Implemented in `karna/agents/loop.py`, it comes in two variants: `agent_loop()` (streaming) and `agent_loop_sync()` (non-streaming).

---

## How It Works

```mermaid
flowchart TB
    START[Start: user prompt in conversation] --> COMPACT{Auto-compact<br/>needed?}
    COMPACT --> |Yes, >80% of window| SUMMARIZE[Summarize older messages]
    COMPACT --> |No| OVERFLOW
    SUMMARIZE --> OVERFLOW
    
    OVERFLOW{Context >95%<br/>of window?} --> |Yes| TRUNCATE[Drop oldest<br/>non-system messages]
    OVERFLOW --> |No| CALL
    TRUNCATE --> CALL
    
    CALL[Call provider<br/>(with retry/backoff)] --> STREAM[Collect stream events:<br/>text deltas + tool calls]
    
    STREAM --> EMPTY{Empty response?}
    EMPTY --> |Yes, count < 3| NUDGE["Append 'try again'<br/>message, loop back"]
    NUDGE --> COMPACT
    EMPTY --> |Yes, count >= 3| STOP_EMPTY[Stop: repeated empty responses]
    
    EMPTY --> |No| TOOLS{Has tool calls?}
    TOOLS --> |No| DONE[Done: append assistant<br/>message, return]
    
    TOOLS --> |Yes| LOOPDET{Identical to last<br/>3 calls?}
    LOOPDET --> |Yes| BREAK["Inject 'try different<br/>approach' message"]
    BREAK --> COMPACT
    
    LOOPDET --> |No| EXEC[Execute tool calls<br/>(parallel + sequential)]
    EXEC --> APPEND[Append tool results<br/>to conversation]
    APPEND --> ITER{Iteration <br/>< max (25)?}
    ITER --> |Yes| COMPACT
    ITER --> |No| STOP_MAX["Stop: max iterations<br/>reached"]
    
    style START fill:#2D5A3D,color:#fff
    style DONE fill:#3C73BD,color:#fff
    style STOP_EMPTY fill:#7B241C,color:#fff
    style STOP_MAX fill:#7B241C,color:#fff
```

### Step by Step

1. **Auto-compaction check:** If estimated tokens exceed 80% of the context window and a `Compactor` is available, older messages are summarized to free space.

2. **Context overflow check:** If tokens exceed 95% of the window, the oldest non-system messages are dropped as a hard truncation fallback.

3. **Provider call:** Messages + tool definitions are sent to the provider via `_call_provider_with_retry()`, which handles 429, 5xx, and connection errors with exponential backoff (up to 3 retries).

4. **Stream collection:** Events are yielded to the caller in real-time (text deltas, tool call starts/deltas/ends, done, errors).

5. **Empty response handling:** If the model returns nothing (no text, no tool calls), a "try again" message is appended and the loop retries. After 3 consecutive empty responses, the loop stops.

6. **No tool calls = done:** If the model responds with text but no tool calls, the conversation is complete.

7. **Loop detection:** If the last 3 tool calls have identical name + arguments, the model is stuck. A nudge message is injected: "You appear to be in a loop... try a different approach."

8. **Tool execution:** Tool calls are dispatched via `_execute_tool_calls()`, which partitions them into parallel (read-only) and sequential (state-mutating) groups.

9. **Results appended:** Tool results are added to the conversation and the loop continues.

---

## Auto-Compaction

Auto-compaction fires when estimated token usage exceeds **80%** of the context window. It uses the `Compactor` class from `karna/compaction/compactor.py`.

### Compaction Strategy

1. Split conversation into three zones: **head** (system prompt + first user turn), **middle** (older messages), **tail** (recent messages)
2. Secret-scrub the middle zone (so leaked credentials never leave the host)
3. Ask the LLM for a structured summary of the middle
4. Replace the middle with a single system message: `[Compacted summary of N earlier turns]: ...`

### Circuit Breaker

The compactor has a circuit breaker that trips after 3 consecutive failures. Once tripped, auto-compaction is disabled for the session to prevent infinite retry loops. The hard truncation fallback (dropping oldest messages at 95% capacity) still functions.

---

## Error Recovery

| Error Type | Recovery Strategy |
|-----------|-------------------|
| **429 Rate Limited** | Exponential backoff: 2^attempt + jitter seconds |
| **5xx Server Error** | Exponential backoff: 2^attempt seconds, up to 3 retries |
| **Connection Error / Timeout** | Exponential backoff: 2^attempt seconds |
| **4xx Client Error (not 429)** | Raised immediately (no retry) |
| **Empty model response** | Append "try again" nudge, retry up to 3 times |
| **Malformed tool-call JSON** | Attempt repair (single quotes -> double quotes), else return parse error to model |
| **Unknown tool name** | Return `[error] Unknown tool: X` to model |
| **Tool execution timeout** | Return timeout message after 120s (default) |
| **Tool permission denied** | Return "Permission denied" to model |
| **Tool file not found** | Return "File not found" to model |
| **Tool general exception** | Catch all, return error string to model |
| **Infinite tool-call loop** | Break after 3 identical consecutive calls, inject nudge |
| **Context overflow** | Auto-compaction at 80%, hard truncation at 95% |

All tool errors are captured and returned as textual error messages to the model, so the agent can reason about what went wrong and adapt. The loop never crashes from a tool error.

---

## Streaming vs Non-Streaming

### Streaming (`agent_loop`)

```python
async for event in agent_loop(provider, conversation, tools):
    if event.type == "text":
        print(event.text, end="", flush=True)
    elif event.type == "tool_call_start":
        print(f"\n[Calling {event.tool_call.name}...]")
    elif event.type == "done":
        print("\n[Complete]")
    elif event.type == "error":
        print(f"\n[Error: {event.error}]")
```

Yields `StreamEvent` objects in real-time. The REPL uses this for live text rendering.

### Non-Streaming (`agent_loop_sync`)

```python
final_message = await agent_loop_sync(provider, conversation, tools)
print(final_message.content)
```

Returns the final `Message` after all tool calls are resolved. Used by subagents and cron jobs.

Both variants support the same error recovery, loop detection, and compaction features.

---

## Configuration Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `max_iterations` | 25 | Maximum tool-call rounds before forced stop |
| `max_tokens` | 4096 (from config) | Max tokens for each completion |
| `temperature` | 0.7 (from config) | Sampling temperature |
| `context_window` | Provider-dependent | Context window size for compaction triggers |
| `provider_max_retries` | 3 | Retries on transient provider errors |
| `thinking` | false (auto-detect) | Enable extended thinking mode |
| `thinking_budget` | 10000 | Token budget for reasoning |

---

## See Also

- [[Tools]] -- the tools available to the agent loop
- [[Subagents]] -- independent agent instances
- [[Providers]] -- how providers are called
