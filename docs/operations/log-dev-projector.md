# Dev Log Projector Runtime

`log-dev-projector` is an in-memory log viewer for local development. It
reads the `au.logs` exchange and exposes the most recent events
over HTTP so you can `curl` them instead of standing up a SIEM. It is not
for production — it has no database and no persistence.

## Start

From `aurelion-backplane/`:

```bash
make build
./bin/log-dev-projector
```

Or, as part of the multiplexed dev set, `make run-all`.

## Configuration

| Variable | Default | Description |
|---|---|---|
| `AURELION_SECRET_PROVIDER` | none, required | Secret backend selector. |
| `AURELION_SECRETS_FILE` | none, required for `file` | Path for the file backend. |

The RabbitMQ URL comes from the secret store. The HTTP bind (`:8001`) and
ring size (`bufferSize`, default 1000) are constants in
`cmd/log-dev-projector`.

## Behaviour

1. Connects to RabbitMQ.
2. Declares the durable queue `au.logs.buffer`, bound to the
   `au.logs` topic exchange with binding key `#` (catch-all).
3. Pushes every parsed event into an in-memory ring of size
   `bufferSize`. On overflow the oldest event is evicted FIFO.
4. Serves HTTP on `:8001`:

| Endpoint | Description |
|---|---|
| `GET /healthz` | Liveness probe. |
| `GET /buffer?limit=N` | JSON array of the most recent N events (default 100). |

## Failure behaviour

The ring is volatile: restart the binary and it is empty. The process
never opens Postgres, so it has no schema dependency. For anything that
needs durability or compliance, use a real SIEM through
[`log-siem-transmitter`](log-siem-transmitter.md).
