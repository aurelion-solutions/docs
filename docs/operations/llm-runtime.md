# LLM Runtime Configuration

LLM inference runs in its own process — the **inference gateway** — not inside the backplane. Callers (the backplane and its engines) reach a model over HTTP through the gateway; the gateway holds the provider factory and talks to the model backend. The local model itself runs in a third process, a self-hosted `llama-server`.

```
backplane / engines ─▶ inference gateway ─▶ llama-server (local model)
   :8000                  :8090                 :8080
```

For the design context, see [LLM Platform Layer](../concepts/llm-platform.md).

## Start

Start the model backend (`llama-server`) first, then the gateway:

```bash
# 1. local model — an OpenAI-compatible server over a GGUF file
llama-server \
  --model /opt/aurelion/llm-models/qwen2.5-7b-instruct-q5_k_m-00001-of-00002.gguf \
  --host 127.0.0.1 --port 8080 \
  --ctx-size 8192 --n-gpu-layers 99 \
  --alias qwen2.5-7b-instruct

# 2. inference gateway
cd aurelion-backplane
go run ./cmd/inference-gateway     # or ./bin/inference-gateway
```

The gateway boots like every backplane binary — it reads the secret store, loads config, registers the protocol clients, and serves HTTP. It needs no Postgres, RabbitMQ, or cartridges. On boot it logs the active backend (`inference-gateway backend provider=… protocol=… model=…`).

| Env | Default | Purpose |
|---|---|---|
| `AURELION_INFERENCE_GATEWAY_HTTP_ADDR` | `:8090` | Gateway HTTP bind address. |
| `AURELION_SECRET_PROVIDER` | none, required | Secret backend. |
| `AURELION_SECRETS_FILE` | none, required for `file` | Secrets path (file provider). |

The gateway exposes `POST /v1/inference/stream` (Server-Sent Events token stream) and `GET /healthz` (active backend metadata).

## Backend configuration

Backends are configured centrally in the `llm` config section (read from the secret store), not in environment variables. The section names the active backend and maps each named backend to a protocol and its endpoint:

```json
{
  "llm": {
    "provider": "qwen-local",
    "gateway_url": "http://localhost:8090",
    "providers": {
      "qwen-local": { "protocol": "openai", "base_url": "http://localhost:8080/v1", "api_key": "", "model": "qwen2.5-7b-instruct" },
      "openai":     { "protocol": "openai", "base_url": "https://api.openai.com/v1", "api_key": "sk-…", "model": "gpt-4o" },
      "claude":     { "protocol": "anthropic", "base_url": "https://api.anthropic.com", "api_key": "sk-ant-…", "model": "claude-sonnet-4-6" }
    }
  }
}
```

- `provider` — the active entry the gateway uses by default.
- `providers` — name → `{protocol, base_url, api_key, model}`. The `openai` protocol serves a self-hosted `llama-server`, OpenAI, DeepSeek and Mistral alike; the difference is only `base_url` / `api_key` / `model`.
- `gateway_url` — where backplane callers reach the gateway.

A caller may override the named backend per request (`provider` in the request body); omitting it uses the active entry. All three protocols — `openai`, `anthropic`, `gemini` — are implemented.

## Local model placement

The local model is a GGUF file `llama-server` loads — the backplane never opens it. A common host layout:

```
/opt/aurelion/llm-models/
├── llama-3.1-8b-instruct.Q4_K_M.gguf
└── qwen2.5-7b-instruct-q5_k_m-00001-of-00002.gguf
```

Requirements:

- **Absolute path**, readable by the user `llama-server` runs as.
- **Split files** (`…-00001-of-00002.gguf`) are loaded by pointing at the first part; the server stitches the rest.
- In container deployments, run `llama-server` as its own service and point each backend's `base_url` at it.

## Failure behavior

- **Protocol not registered** — a request for a backend whose protocol is unknown fails; the error lists the known protocols.
- **Stub backend** — a request routed to a not-yet-implemented protocol (`anthropic`, `gemini`) returns `ErrNotImplemented`; the gateway reports it as `501 Not Implemented` and no stream opens.
- **Model backend down** — if `llama-server` is unreachable, the gateway returns the transport error; a generation consumer (such as `finding_explanation`) records the attempt as a generation failure without touching the underlying finding.
