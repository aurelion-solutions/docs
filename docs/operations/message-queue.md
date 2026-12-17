# Message Queue Topology

How RabbitMQ is laid out for Aurelion: exchanges, routing keys, queues,
and ownership.

For the semantic split between event types see
[Events and Logs](../concepts/events.md).

## Connection

The AMQP URL and the exchange / queue names come from the secret store
(the `rabbitmq` block in `.secrets.json`), not from environment variables. The
local-development defaults point at `amqp://guest:guest@localhost:5672/`,
matching the Postgres + RabbitMQ infrastructure the backplane expects.

## Exchanges

Every exchange is **durable**, and **topic** unless the table says otherwise.

| Exchange | Default name | Secret key | Purpose |
|---|---|---|---|
| Events | `au.events` | `events_exchange` | Immutable domain events. [Workflows](../concepts/event-flow.md) start by them and wait for them. |
| Logs | `au.logs` | `logs_exchange` | Operational telemetry, audit, and inference logs. |
| Ingest | `au.ingest` | — | Raw records published by connectors, one record per message; consumed by `ingester`. |
| Connector tasks | `au.connectors.tasks` | `connector_tasks_exchange` | Signed tasks from the backplane to connectors. A **direct** exchange. |
| Connector results | `au.connectors.results` | `connector_results_exchange` | What connectors answer: "taken" and the signed results. |
| Connector heartbeats | `au.connectors.heartbeats` | `connector_heartbeats_exchange` | Signed heartbeats from registered connectors. |
| Connector packages | `au.connectors.packages` | `connector_packages_exchange` | Files the backplane hands to a connector that asked, in signed parts. A **direct** exchange. |

## Queues

### Log fan-out — `au.logs`

Two durable queues fan out from the logs exchange, each bound to `#`
(every routing key):

| Queue | Consumer | Purpose |
|---|---|---|
| `au.logs.siem` | `log-siem-transmitter` | Forwards every log event to the configured SIEM sink. The production delivery path. |
| `au.logs.buffer` | `log-dev-projector` | Pushes events into an in-memory ring exposed over HTTP for local inspection. Dev only; no persistence. |

See [SIEM Transmitter](log-siem-transmitter.md) for the production path
and [Dev Log Projector](log-dev-projector.md) for the dev viewer.

### Ingest — `au.ingest`

The durable queue `au.ingest.records` is bound to the ingest
exchange (routing key = `dataset_type`). Replicas of `ingester` compete
for this queue; AMQP sharding distributes deliveries across them.

### Connector heartbeats

The heartbeat exchange is consumed by the queue
`au.connectors.backplane.heartbeats` (secret key `connector_heartbeats_queue`),
bound to `#`. A heartbeat that is not signed with the keys of a
registered connector is dropped.

### Connector tasks

Each connector reads its tasks from a queue of its own,
`au.connectors.tasks.<name>`, bound to the tasks exchange by its name.
The connector declares it at start, and the backplane declares it when
it sends a task, so a task sent before the connector's first start
waits for it. A task that nobody took before it expired is dropped by
the broker.

### Connector results

The results exchange is consumed by the queue
`au.connectors.backplane.results` (secret key `connector_results_queue`),
bound to `#`. An answer that is not signed with the registered key of
the connector the task was sent to is dropped. A result that could not
be stored goes back to the queue.

A connector asking for a package (a `fetch`) comes on the results
exchange too. It is answered at once or not at all: a fetch that could
not be answered is not taken again, and the connector says the package
did not come.

### Connector packages

The backplane sends the parts of a package to the packages exchange
under `<connector>.<instance>` — to the instance that asked and no
other. That instance declares a queue of its own,
`au.connectors.packages.<connector>.<instance>`, before it asks, and the
queue goes when it is done. The parts are not kept by the broker.

The two `au.connectors.backplane.*` queues belong to the backplane.
Another reader of the same exchanges on the same broker needs queues of
its own: two readers of one queue each get only part of the messages.

### Workflows

`cmd/backplane` hears every event through the durable queue `au.workflows`
(secret key `workflows_queue`), bound to the events exchange by `#`. Events
start runs of [workflows](../concepts/event-flow.md) and end their waits.
Replicas of the backplane share the queue. An event waits there while the
backplane or the database is down.

## Routing key conventions

### `au.events`

Format: three-segment, lowercase snake_case, e.g.
`inventory.access_grant_record.created`. The routing key is the event's
`event_type` field verbatim. Consumers bind to patterns over the three
segments (`inventory.*.*`, `workflow.run.*`).

### `au.logs`

Format: `<component>.<level>`. The component string is sanitised at emit
time (spaces and slashes replaced with hyphens) and the level is the
lowercase log level (`info`, `warning`, `error`, `debug`).

### `au.connectors.heartbeats`, `au.connectors.tasks`, `au.connectors.results`

The routing key is the connector's name, the one it is registered under
(e.g. `vcenter.msk-1`). The connector publishes a heartbeat at start
and then periodically, and its answers to a task as it works on it.

## Topology declaration

The backplane declares the exchanges and queues it owns at startup
(`core/rabbitmq`). The log and ingest binaries declare their own
consumer queues on connect. A broker restart preserves them — all
exchanges and queues are durable.

## Operational notes

- **Durability** — all exchanges and queues are durable.
- **No dead-letter exchange.** Failed log deliveries are nack'd without
  requeue; wire a dead-letter exchange in RabbitMQ if you need durability
  beyond the broker.
- **Per-consumer queues are runtime concerns.** A new consumer creates a
  new queue, bound to the relevant exchange with a pattern that fits it.
