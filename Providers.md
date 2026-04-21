# Providers

Nellie connects to LLMs through a pluggable provider system. Every provider implements the `BaseProvider` ABC with three methods: `complete()`, `stream()`, and `list_models()`. The provider registry supports lazy imports for fast startup.

The provider hierarchy splits into **five direct providers** that talk to concrete LLM endpoints and **three meta-providers** that wrap the direct ones for composition:

```mermaid
flowchart TB
    Agent["Agent Loop"]:::surface
    subgraph Meta["Meta Providers (composable)"]
        Failover["Failover<br/>key rotation"]:::core
        MoA["Mixture of Agents<br/>synthesize N"]:::core
        Router["Cost-Aware Router<br/>cheapest-first"]:::core
    end
    subgraph Direct["Direct Providers"]
        OR["OpenRouter"]:::subsys
        AN["Anthropic"]:::subsys
        OAI["OpenAI"]:::subsys
        AZ["Azure OpenAI"]:::subsys
        LOC["Local<br/>Ollama / vLLM"]:::subsys
        VX["Vertex AI"]:::subsys
        BR["Bedrock"]:::subsys
    end
    Agent --> Failover
    Agent --> MoA
    Agent --> Router
    Agent -.direct.-> Direct
    Failover --> Direct
    MoA --> Direct
    Router --> Direct
    classDef surface fill:#3C73BD,stroke:#1a4780,color:#fff
    classDef core fill:#5A8FCC,stroke:#3C73BD,color:#fff
    classDef subsys fill:#E8EEF5,stroke:#5A8FCC,color:#333
```

---

## Provider Table

| Provider | Module | Streaming | Features |
|----------|--------|:---------:|----------|
| **OpenRouter** | `openrouter.py` | Yes (SSE) | 200+ models, free tier, automatic routing |
| **Anthropic** | `anthropic.py` | Yes | Prompt caching (`cache_control`), extended thinking |
| **OpenAI** | `openai.py` | Yes | GPT-4o, o3, function calling |
| **Azure OpenAI** | `azure.py` | Yes | Enterprise Azure endpoints |
| **Local** | `local.py` | Yes | Ollama, vLLM, any OpenAI-compatible endpoint |
| **Google Vertex AI** | `vertex.py` | Yes | Gemini models via Google Cloud (requires `google-auth`) |
| **AWS Bedrock** | `bedrock.py` | Yes | Claude/Titan via AWS (requires `boto3`) |
| **Failover** | `failover.py` | Yes | Multi-credential rotation, automatic fallback |
| **Mixture of Agents** | `moa.py` | Yes | Query multiple models and synthesize responses |
| **Cost-Aware Router** | `router.py` | Yes | Route to cheapest available model |

---

## Configuration

### Setting the Active Provider and Model

```bash
# Format: provider:model
nellie model set openrouter:qwen/qwen3-coder
nellie model set anthropic:claude-sonnet-4-20250514
nellie model set openai:gpt-4o
nellie model set local:llama3
```

### Mid-conversation switching

```
/model openrouter:deepseek/deepseek-chat-v3
```

### API Key Configuration

**Environment variables (recommended):**

```bash
export OPENROUTER_API_KEY="sk-or-v1-..."
export ANTHROPIC_API_KEY="sk-ant-..."
export OPENAI_API_KEY="sk-..."
export AZURE_OPENAI_API_KEY="..."
export AZURE_OPENAI_ENDPOINT="https://your-resource.openai.azure.com"
```

**Credential store:**

```bash
nellie auth login openrouter --key sk-or-v1-...
nellie auth login anthropic --key sk-ant-...
nellie auth list      # Show stored providers
nellie auth logout openrouter  # Remove credentials
```

Credentials are stored in `~/.karna/credentials/` with mode 0600 (owner-only). The directory is mode 0700.

---

## Provider Details

### OpenRouter (Default)

The recommended provider for most users. One API key gives access to 200+ models.

```bash
export OPENROUTER_API_KEY="sk-or-v1-..."
nellie model set openrouter:qwen/qwen3-coder
```

- Streaming via Server-Sent Events (SSE)
- Free tier models available (rate limited to 20 req/min, 200 req/day)
- Automatic model routing
- Browse models at [openrouter.ai/models](https://openrouter.ai/models)

### Anthropic

Direct access to Claude models with prompt caching support.

```bash
export ANTHROPIC_API_KEY="sk-ant-..."
nellie model set anthropic:claude-sonnet-4-20250514
```

- Prompt caching via `cache_control` headers
- Cache reads billed at 10% of normal input rate
- Cache writes billed at 25% above normal
- Extended thinking support for reasoning models

### OpenAI

Direct OpenAI API access.

```bash
export OPENAI_API_KEY="sk-..."
nellie model set openai:gpt-4o
```

### Azure OpenAI

Enterprise Azure-hosted OpenAI models.

```bash
export AZURE_OPENAI_API_KEY="..."
export AZURE_OPENAI_ENDPOINT="https://your-resource.openai.azure.com"
nellie model set azure:gpt-4o
```

### Local (Ollama / vLLM)

Any OpenAI-compatible local endpoint.

```bash
# Ollama (default port 11434)
nellie model set local:llama3

# Custom endpoint
export KARNA_LOCAL_BASE_URL="http://localhost:8080/v1"
nellie model set local:my-model
```

---

## Model Selection and Aliases

The `resolve_model()` function parses `provider:model` strings:

```python
resolve_model("openrouter:gpt-oss-120b")       # -> ("openrouter", "gpt-oss-120b")
resolve_model("anthropic:claude-sonnet-4-...")   # -> ("anthropic", "claude-sonnet-4-...")
resolve_model("gpt-4o")                          # -> ("openrouter", "gpt-4o")  (default)
```

When no provider prefix is given, it defaults to `openrouter`.

---

## Prompt Caching (Anthropic)

Nellie automatically enables prompt caching for Anthropic models:

1. **System prompt** is wrapped with `cache_control: {"type": "ephemeral"}`
2. **Tool definitions** have `cache_control` added to the last tool
3. **Prefix stability** -- tools are sorted by name for consistent caching

### Cost Savings

| Token Type | Rate vs Normal |
|-----------|---------------|
| Cache read | 10% (90% savings) |
| Cache write (creation) | 125% (25% premium) |
| Normal input | 100% |

For long system prompts + tool definitions that stay stable across turns, the savings are substantial. Cache stats are tracked per-session:

```python
cache.get_cache_stats()
# {"total_calls": 42, "cache_read_tokens": 50000, "cache_write_tokens": 2000, "cache_hit_rate": 0.96}
```

---

## Cost Tracking

Every provider response includes usage information (input/output tokens). Nellie tracks costs per-session and cumulatively.

```bash
# From the CLI
nellie cost

# In the REPL
/cost
```

### Built-in Pricing Table

Nellie includes pricing data for common models:

| Provider | Model | Input (per 1M tokens) | Output (per 1M tokens) |
|----------|-------|:--------------------:|:---------------------:|
| Anthropic | Claude Opus 4 | $15.00 | $75.00 |
| Anthropic | Claude Sonnet 4 | $3.00 | $15.00 |
| Anthropic | Claude 3.5 Haiku | $0.80 | $4.00 |
| OpenAI | GPT-4o | $2.50 | $10.00 |
| OpenAI | GPT-4o Mini | $0.15 | $0.60 |
| OpenAI | o3 | $10.00 | $40.00 |

For models not in the pricing table (e.g., OpenRouter-routed models), cost is estimated from the provider's response headers when available.

---

## Failover and Multi-Credential

The `FailoverProvider` supports multiple API keys and automatic rotation. Every call flows through the same credential-pooling → retry → cost-tracking pipeline:

```mermaid
flowchart LR
    Call["complete() / stream()"]:::surface
    Pool["Credential Pool<br/>~/.karna/credentials/"]:::core
    Retry{"Retry?<br/>429 / 5xx"}:::core
    Rotate["Rotate Key<br/>deprioritize failing"]:::subsys
    Cost["Cost Tracker<br/>usage + pricing"]:::core
    Out["Response"]:::good
    Err["Exhausted"]:::bad
    Call --> Pool --> Retry
    Retry -- "ok" --> Cost --> Out
    Retry -- "fail" --> Rotate --> Retry
    Rotate -. "no keys left" .-> Err
    classDef surface fill:#3C73BD,stroke:#1a4780,color:#fff
    classDef core fill:#5A8FCC,stroke:#3C73BD,color:#fff
    classDef subsys fill:#E8EEF5,stroke:#5A8FCC,color:#333
    classDef bad fill:#E57373,stroke:#C62828,color:#fff
    classDef good fill:#81C784,stroke:#2E7D32,color:#fff
```

- **Key rotation:** Cycles through configured keys on 429/5xx errors
- **Automatic fallback:** Switches to the next key without user intervention
- **Health tracking:** Keys that consistently fail are deprioritized

---

## Thinking Mode

Models that support extended thinking (reasoning models) can be toggled:

```bash
nellie think on     # Always request reasoning
nellie think off    # Never request reasoning
nellie think auto   # Auto-detect from model name (default)
```

Auto-detection triggers for models containing: `thinking`, `reasoning`, `gpt-oss`, `o1`, `o3`, `kimi`, `deepseek-r1`, `claude-sonnet-4`, `claude-opus-4`, `claude-haiku-4`.

---

## See Also

- [[Configuration]] -- full config.toml reference
- [[Agent-Loop]] -- how providers are called with retry/backoff
