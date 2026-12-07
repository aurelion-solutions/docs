# Operations Overview

The backplane is a single Go service: REST API, persistence, messaging,
and capability engines under one binary (`cmd/backplane`). Alongside it,
a small set of standalone binaries carry execution, ingest, AuthZ, and
log delivery. Each is built from `aurelion-backplane/cmd/<name>` and runs
as its own process.

| Binary | Purpose |
|---------|---------|
| `backplane` | The REST API, the schedule loop (`beat`), the MQ trigger matcher, and the cartridge → PG mirror sync loops. |
| `worker` | Orchestrator runner. Claims pending pipeline runs and executes their steps through the in-process action registry. |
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
