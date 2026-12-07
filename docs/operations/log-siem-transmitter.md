# SIEM Transmitter Runtime

`log-siem-transmitter` bridges the `au.logs` exchange to a SIEM
sink. This is the production delivery path for log events.

## Start

From `aurelion-backplane/`:

```bash
make build
./bin/log-siem-transmitter
```

Or, as part of the multiplexed dev set, `make run-all`.

## Configuration

| Variable | Default | Description |
|---|---|---|
| `AURELION_SECRET_PROVIDER` | none, required | Secret backend selector. |
| `AURELION_SECRETS_FILE` | none, required for `file` | Path for the file backend. |

The RabbitMQ URL comes from the secret store. The SIEM backend is
selected by the `siemProvider` constant in `cmd/log-siem-transmitter`;
`file` and `mq` are real, the rest are stubs that return
`ErrNotImplemented` from `Emit`.

## Behaviour

1. Connects to RabbitMQ.
2. Declares the durable queue `au.logs.siem`, bound to the
   `au.logs` topic exchange with binding key `#` (catch-all).
3. For each delivery: parses the JSON body into a `siem.Event` and calls
   `sink.Emit`.

## Delivery semantics

| Outcome | Action |
|---|---|
| Emit succeeds | ack |
| Parse error | drop without requeue |
| Emit error | nack without requeue |

No retries, no backoff. Wire a dead-letter exchange in RabbitMQ if you
need durability beyond the broker.

## Failure behaviour

A misconfigured or unreachable SIEM surfaces as repeated nacks; the
process keeps consuming the next message. A boot against an unreachable
broker fails fast. Restart re-declares the durable queue and resumes;
messages published while the transmitter was down sit in
`au.logs.siem` until consumed.
