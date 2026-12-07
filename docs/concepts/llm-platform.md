# LLM Platform Layer

Aurelion treats large language models as a controlled platform capability, not as a hidden integration inside a feature. The LLM layer lives next to logs, secrets, siem, and storage in `internal/platform/llm/` — it owns one streaming contract and a small registry of pluggable provider backends. It is a transport: it moves messages to a backend and streams tokens back. It does not own prompts, sessions, or quotas.

## Why this is a platform layer

LLMs in an identity governance system feed policy-shaped decisions: classifying access, summarising findings, labelling free-form role descriptions. Two things follow:

- **One contract, many backends.** A self-hosted local model, the Anthropic API, and the OpenAI API differ wildly in wiring, but every caller wants the same thing: stream a chat completion and get tokens back. The platform encodes that as a single interface so engines never hold a provider-specific client.
- **Inference is shared infrastructure.** The `policy_assessment` engine's `llm_classification` mechanism and the `finding_explanation` engine are the consumers. They should not own the lifecycle of a model or an HTTP client to a provider — that belongs to the platform, reached through the inference gateway.

## The contract

The whole package is one interface:

```go
type Provider interface {
    Stream(ctx context.Context, messages []Message, params map[string]any) (<-chan Chunk, error)
}
```

`Stream` returns a receive-only channel of `Chunk`s. The channel is **closed** after the provider emits exactly one terminal `Chunk` with `Done = true` — including on context cancellation. There is no separate abort method; cancellation is via `ctx`.

```
messages ─▶ Provider.Stream ─▶ <-chan Chunk
                                  │
              Chunk{Token, Done:false}   (zero or more)
              Chunk{Token, Done:false}
              Chunk{Done:true, Output, TokensUsed}   (exactly one terminal)
                                  │
                              channel closed
```

While `Done == false` only `Token` is meaningful. The terminal chunk carries the assembled `Output` and `TokensUsed`. The terminal chunk is emitted even when the context is cancelled, so a caller can always drain the channel without leaking a goroutine on the provider side.

`Message` is `{Role, Content}` where `Role` is `system`, `user`, or `assistant`. Model selection and sampling parameters travel in the free-form `params` map — they are not part of the typed contract.

## Protocols, not brands

The factory is keyed by **wire protocol**, not by brand. One protocol is one client; a brand — a self-hosted local model, OpenAI, DeepSeek, Mistral, Claude, Gemini — is a named configuration entry that points at a protocol plus its endpoint coordinates.

```
Factory (protocol → client)
   ├─ "openai"    → OpenAI-compatible client   (/chat/completions, SSE)
   ├─ "anthropic" → Anthropic client
   └─ "gemini"    → Gemini client

config.llm
   provider:  "qwen-local"            ← the active named entry
   providers:
     qwen-local → {protocol: openai,    base_url: <local llama-server>, model}
     openai     → {protocol: openai,    base_url: api.openai.com,       key, model}
     deepseek   → {protocol: openai,    base_url: api.deepseek.com,     key, model}
     claude     → {protocol: anthropic, base_url: api.anthropic.com,    key, model}
     gemini     → {protocol: gemini,    base_url: …,                    key, model}
```

The OpenAI-compatible client alone serves a self-hosted local model **and** OpenAI, DeepSeek, Mistral — they differ only by `base_url` / `api_key` / `model`, never by code. Resolving the active entry yields a protocol and a `Config`; the factory builds that protocol's client from the `Config`. Asking for an unregistered protocol returns an error listing the known ones.

This is the inversion that keeps the layer small: adding a backend that speaks an existing protocol is a configuration entry, not a new client. All three protocol clients stream real tokens over HTTP+SSE.

## Backends reach the model through one gateway

Callers do not hold a provider of their own. Every caller — each engine that needs inference — reaches a model through a single network entry point, the **inference gateway**, a separate process that owns the provider factory and streams tokens back over HTTP.

```
engine ─▶ inference gateway ─▶ Provider.Stream ─▶ llama-server / cloud backend
            (cmd/inference-gateway)
```

Keeping inference behind one process means model concerns — GPU slots, residency, batching — never leak into the calling processes, and the backend can be swapped or scaled without touching a caller. The gateway holds one local executor today; a tagged worker pool can slot in behind the same HTTP contract without changing it.

## Bounded, prompt-free surface

Several decisions are deliberate:

- **No prompts in the platform.** Prompts and `params` are the caller's concern. The `llm_classification` mechanism renders its prompt from a `.prompt` sibling file in the cartridge and chooses the `provider` and `model` in its manifest body — the platform only transports the result.
- **No quota or token enforcement.** `TokensUsed` is reported, never capped. Rate-limiting and budget live in whichever capability calls `Stream`.
- **No conversation state.** Providers are stateless across `Stream` invocations. Sessions and histories belong to the caller.
- **Per-protocol backends.** The OpenAI-compatible, Anthropic, and Gemini clients are all implemented, each speaking its own wire format. A `Stub` no-op remains available to register a future protocol before its client is written; its `Stream` returns `ErrNotImplemented`.

## Where it sits in the architecture

The LLM layer is part of the Platform layer. Engines call into it; it does not call up. The boundary with the engine layer is firm: `platform/llm` owns the streaming transport and the provider registry; the engine that needs semantic reasoning (`engines/policy_assessment/mechanisms/llm_classification`) owns *how* that inference is turned into a decision. The platform never knows what the prompt is for; the engine never owns a model file or an HTTP client.

## Where to read more

- [LLM runtime configuration](../operations/llm-runtime.md) — the inference gateway process, backend configuration, and where local model files live.
- [Finding Explanation](finding-explanation.md) — the engine that turns a proven finding into a cited narrative through this platform.
- [Policy Cartridges](policy-cartridges.md) — how the `llm_classification` mechanism declares its provider, model, and prompt.
