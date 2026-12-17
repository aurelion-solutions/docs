# Event Flow

[Workflows](workflow-engine.md) use `au.events` in both directions. Events
start runs and end waits, and the end of every run is an event.

For the bus itself, the envelope and the routing keys, see
[Events and Logs](events.md).

## An event starts a run

A workflow names the event in a trigger:

```yaml
triggers:
  - type: mq
    routing_key: inventory.ingest.batch_received
    match: { dataset_type: account }
    args_from_payload:
      batch_id: batch_id
      source: source
      lake_ref: lake_ref
```

The backplane hears every event on the queue `au.workflows`. Each workflow
whose trigger names the event, and whose `match` the payload holds, starts
a run. Its args come from the payload.

The broker may deliver an event twice. The run remembers the event's
`event_id`, so the same event starts one run of a workflow.

When the args do not fit the workflow, no run starts and the backplane logs
why.

## An event ends a wait

A step of the type `wait_for_event` holds the run until its event comes
with a payload its `match` agrees with. The payload becomes the step's
answer, and the steps after it can read it. A person may end the wait
instead, by approving or refusing it.

A wait takes no worker. It only sees events that come while it waits: one
that came before the step began is not remembered.

## The end of a run is an event

A run ends with `workflow.run.completed`, `workflow.run.failed` or
`workflow.run.cancelled`. The event carries what the run was given and how
each step ended. See [Workflow events](../reference/workflow-events.md).

The event is written in the transaction that ends the run and sent after
it. If the broker is away, the event waits and goes out later. It may go
out twice, with the same `event_id`.

## Chains

A workflow may start by the end of another one:

```yaml
triggers:
  - type: mq
    routing_key: workflow.run.completed
    match: { workflow: baseline.check }
```

A workflow cannot start by its own end: a file that says so is refused. Two
workflows may still start each other, so a chain of runs ends at sixteen.

## Events of products

A product does not need the broker. It tells its events over HTTP, with
`POST /api/v0/workflow-events`, and the backplane puts them on `au.events`.
The name of such an event begins with the product's.

## See also

- [Workflow file](../reference/workflow-yaml.md#triggers) — triggers and
  `match`
- [Wait for an external event](../guides/wait-for-external-event.md)
- [Message Queue Topology](../operations/message-queue.md)
