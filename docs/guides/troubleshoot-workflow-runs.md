# How to troubleshoot workflow runs

Use this guide when a run failed, hangs, or did not start.

Begin with the run. `error` of the run and of its steps says most of it:

```bash
al workflows runs get <run id>
```

## The run did not start

| Look at | What it tells |
|---|---|
| `al workflows list` | Is the workflow there? Does it have a `problem`? A workflow with a problem starts nothing |
| The log of `backplane` | "workflow file does not read", "workflow not started on schedule", "workflow not started by an event", each with why |

Common problems:

- **"there is no action …"** — no worker has announced the action. Start
  `worker`, or the product whose action it is. Check the spelling against
  `GET /api/v0/workflow-actions`.
- **A schedule did not fire.** A schedule seen for the first time starts
  nothing until its next moment. `cron` is in UTC.
- **An event started nothing.** Its name must be the trigger's
  `routing_key` in full, and its payload must hold the `match`. Args taken
  from the payload must fit the workflow's `args`.
- **No event starts anything.** If the log of `backplane` says "events are
  not heard any more", that process has lost the broker and does not listen
  again by itself. Restart it. Events wait in the queue `au.workflows`
  meanwhile.

## The run is running and nothing happens

Look at the step that is `running`.

**`taken_by` is empty**: no worker has taken it. See who is there:

```bash
curl -s -H "Authorization: Bearer $TOKEN" \
  http://localhost:8000/api/v0/workflow-workers | jq '.items[] | {owner, name, labels, online}'
```

- No worker of the step's `owner` is `online`: start it. For `backplane`
  that is `cmd/worker`; any other owner is a product.
- The step has a `label` and no worker online has it: give a worker the
  label, or take `worker:` out of the file.
- The workers are there and busy: start more, or raise
  `AURELION_WORKER_SLOTS`. See what one has in hand with
  `GET /api/v0/workflow-steps?taken_by=<name>`.

**`taken_by` names a worker**: it is at it, or died less than a minute ago.
If `attempt` grows, the step's workers keep dying: read their log.

A step never hangs for ever. At its `deadline` it fails.

## The run is waiting

A step waits for an event or a person. See
[When the event came and the run still waits](wait-for-external-event.md#when-the-event-came-and-the-run-still-waits).
You can end the wait with a
[decision](wait-for-external-event.md#or-let-a-person-decide).

## The run failed

| `error` says | What it means |
|---|---|
| "no worker of … is online, and none took it in its time" | Start a worker |
| "no worker of … took it in its time" | Workers are there but too few, or the `timeout` is too short |
| "no answer came in its time" | The action took longer than the `timeout` |
| "… fell silent: it is not known whether the step was done" | The worker died during an action that may not be done twice. Check by hand before starting the run again |
| "what it waits for did not come in its time" | The event of a wait did not come |
| "refused by …" | A person refused the step |
| "its args do not fit" | The args are not what the action takes |
| "its answer does not fit" | The action answered something its schema does not allow: a mistake in the action |
| "${…} has no value" | A template reads what is not there: an arg not given, or a field the step did not answer |
| "there is no secret … among the settings" | Add it to `workflows.secrets` and restart the worker |
| Anything else | The action's own words |

When the cause is gone, [start the run again](rerun-workflow.md).

## See also

- [Workers and steps](../concepts/workflow-workers.md)
- [Workflow API](../reference/workflow-api.md)
