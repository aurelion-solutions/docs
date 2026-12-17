# Operations Overview

The backplane is a single Go service: REST API, persistence, messaging,
and capability engines under one binary (`cmd/backplane`). Alongside it,
a small set of standalone binaries carry execution, ingest, AuthZ, and
log delivery. Each is built from `aurelion-backplane/cmd/<name>` and runs
as its own process.

| Binary | Purpose |
|---------|---------|
| `backplane` | The REST API, [workflows](../concepts/workflow-engine.md) (their schedules, events and runs), and the cartridge → PG mirror sync loops. |
| `worker` | Carries out the steps of workflows that call the backplane's own actions. Run as many as there is work for. See [Worker](#worker). |
| `ingester` | The only writer to the data lake. Consumes `au.ingest`, dedupes against current lake state, writes changed records. |
| `pdp` | Policy Decision Point. Request/response host for AuthZ (and future AuthN) mechanisms, SLO-isolated from `backplane`. |
| `log-siem-transmitter` | Forwards `au.logs` events to the configured SIEM sink. The production log-delivery path. |
| `log-dev-projector` | In-memory log viewer for local development. Exposes the most recent log events over HTTP. |
| `migrate` | One-shot bun migration runner. The only process that writes schema. |

Every binary reads only the secret-store selector from the environment
(`AURELION_SECRET_PROVIDER`, `AURELION_SECRETS_FILE`); the Postgres DSN,
RabbitMQ URL, HTTP bind, and provider selections come from the configured
secret manager. Each binary's own page documents its additional env.

Process logging is `log/slog` (structured, stdout). Domain and audit
events flow over RabbitMQ; the log binaries bridge the logs exchange to a
SIEM or a dev viewer.

## Worker

| Variable | Default | Description |
|---|---|---|
| `AURELION_WORKER_SLOTS` | `4` | How many steps it carries out at once. |
| `AURELION_WORKER_TAGS` | none | Its labels, comma-separated, e.g. `mail,site=fra-1`. A step that asks for a label goes only to a worker that has it. |

The worker reads the same settings as the backplane. Besides Postgres,
RabbitMQ and the cartridges it needs:

| Section | For |
|---|---|
| `mail` | `mail.send` |
| `itsm` | `incidents.*`, when another system keeps the incidents |
| `workflows.secrets` | the secrets a workflow names |
| `connectors.signing_key_b64` | `connectors.send` |

Told to stop, a worker takes no more steps and gives those under way a
minute to finish. For what happens when it dies, see
[Workers and steps](../concepts/workflow-workers.md#when-a-worker-falls-silent).

## Running the set

```bash
make run        # cmd/backplane only
make run-all    # every long-running binary, multiplexed into one terminal
```

`make run-all` builds and starts `backplane`, `worker`, `ingester`,
`pdp`, `log-siem-transmitter`, and `log-dev-projector`. `migrate` is a
one-shot tool and is not part of the multiplexed set.

## Runbooks

One-shot operational procedures live alongside the runtime pages:

| Runbook | Purpose |
|---------|---------|
| [Policy Cartridge Operations](policy-cartridge-operations.md) | Deploy and roll back file-based policy cartridges. |
