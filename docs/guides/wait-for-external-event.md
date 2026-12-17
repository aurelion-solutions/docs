# How to wait for an external event in a workflow

Use this guide when a [workflow](../concepts/workflow-engine.md) must stop
until something happens elsewhere: a person approves, a product tells of a
change, another system calls back.

To pause for a moment, use the action `noop.sleep`, which waits up to a
minute. To do something at a set time, give the workflow a
[schedule](../reference/workflow-yaml.md#on-a-schedule).

## What you need

- The name of the event on `au.events`, such as `atlas.drift.accepted`.
- A field in its payload that tells your case from the others.
- How long to wait before giving up.

## Step 1 — Write the step

```yaml
steps:
  - name: approve
    type: wait_for_event
    event: iga.access_request.approved
    match: { request_id: "${args.request_id}" }
    timeout: 8h
    next: [generate]

  - name: generate
    engine: access_generate
    action: run
    args: { principal_id: "${steps.approve.result.principal_id}" }
```

`match` is what the payload must hold. Always name your case in it. Without
it, the first event of that name ends the wait of every run.

The payload is the step's answer, so the next step reads it as
`${steps.approve.result.…}`.

## Step 2 — See the run wait

```bash
al workflows runs get <run id>
```

The run is `waiting`, and so is its step. It holds no worker.

All that waits, with what each wait expects:

```bash
curl -s -H "Authorization: Bearer $TOKEN" \
  http://localhost:8000/api/v0/workflow-steps | jq '.items[] | {id, workflow, event, args, deadline}'
```

## Step 3 — Tell the event

A product tells its events over HTTP, with its own token:

```bash
curl -s -X POST http://localhost:8000/api/v0/workflow-events \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{
    "id": "5c0c7f0e-5d4c-4a39-9a52-0a3f5b0e7b11",
    "event": "iga.access_request.approved",
    "payload": {"request_id": "42", "principal_id": "8b1d…"}
  }'
```

The event's name begins with the product's. The engines of the backplane
publish theirs themselves.

To try a workflow without a product, let another one publish the event with
[`noop.emit`](../reference/workflow-actions.md#noop).

## Or let a person decide

A person may end the wait in place of the event:

```bash
curl -s -X POST http://localhost:8000/api/v0/workflow-steps/<step id>/decision \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"approved": true, "by": "ada"}'
```

The answer of the step is then `{"decision": "approved", "by": "ada"}`, not
the payload of an event. If both can end your wait, do not read a field only
one of them has: a template with no value fails the step.

`approved: false` fails the step, and the run with it.

## When nothing comes

At the end of `timeout` the step fails with "what it waits for did not come
in its time", and the run fails. A wait cannot go on after that. Start the
run [again](rerun-workflow.md), or make the `timeout` longer.

## When the event came and the run still waits

- **The name differs.** `event` is the whole name, not a pattern.
- **The payload does not hold the `match`.** Compare the step's `args` with
  the payload. A number is not the text of that number: `42` is not `"42"`.
- **It came too early.** A wait sees only events that come while it waits.

## See also

- [A wait](../reference/workflow-yaml.md#a-wait) and
  [Match](../reference/workflow-yaml.md#match)
- [Event flow](../concepts/event-flow.md)
