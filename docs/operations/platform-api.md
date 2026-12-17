# Backplane API Runtime

The main HTTP API server. Every `/api/v0/*` route,
[workflows](../concepts/workflow-engine.md) (their schedules, events and
runs), and the cartridge → PG mirror sync loops live in this process
(`cmd/backplane`).

## Start

From `aurelion-backplane/`:

```bash
make run            # go run ./cmd/backplane
```

For a built binary:

```bash
make build          # produces bin/backplane (and the other binaries)
./bin/backplane
```

Use a process supervisor (systemd, Docker, etc.) to manage the lifecycle
in production. Postgres and RabbitMQ are expected on `localhost:5432` and
`localhost:5672`.

## Configuration

The process reads only the secret-store selector from the environment:

| Variable | Default | Description |
|---|---|---|
| `AURELION_SECRET_PROVIDER` | none, required | Secret backend selector. |
| `AURELION_SECRETS_FILE` | none, required for `file` | Path for the file backend. |

Everything else — the Postgres DSN, the RabbitMQ URL, the HTTP bind
address, the cartridge root, and provider selections — is read from the
configured secret manager via `config.Load`. See
`aurelion-backplane/.env.example` and `.secrets.example.json` for the
bootstrap pair.

## Bootstrap and startup dependencies

The composition root wires factories in order and fails fast — an
unreachable dependency at start aborts the boot with a non-zero exit, so
no process ever serves in a half-ready state:

```
secretmanagers.Manager
  → config.Settings
  → logger
  → postgres.DB
  → rabbitmq.Conn (+ exchange declarations)
  → events.Sink
  → storage.Factory
  → cartridges.Provider
  → inventory + engine services
  → workflows: catalog (+ Watcher), beat, event listener
  → sync loops
  → webserver (echo) + route registration
  → Serve
```

Schema is applied separately by `make migrate-up` (the `migrate` binary),
never by this process on boot.

## Middleware

The runtime installs a correlation-ID middleware in front of the
application. For every request it reads `X-Correlation-ID` (or generates
one if absent), stores it in the request context, and echoes it on the
response. Domain events, log records, and connector RPC calls emitted
while handling the request inherit that ID, so a single trace id spans
the whole call chain. See the
[API correlation ID contract](../api/overview.md#correlation-id-header)
and [Correlation ID concepts](../concepts/events.md#correlation-id).

## Health

```
GET /healthz
```

Returns 200 when the process accepts HTTP connections.

## Multi-replica

The API is stateless — all state lives in PostgreSQL and RabbitMQ.
Multiple replicas behind a load balancer are safe.

- Workflows have no leader. Every replica looks at the schedules, and one of
  them starts each run. The replicas share the events of one queue.
- The `policies` and OAuth clients sync loops are gated by
  `pg_try_advisory_lock`, so one replica per loop ticks at any moment.
  Failover is implicit: whichever replica wins the lock on the next tick
  continues.

The Postgres connection pool size is the primary scaling constraint.
