# Workflow Events

The end of every [workflow](../concepts/workflow-engine.md) run is an event
on `au.events`. A run's start and the steps in between are not told as
events; read them with the [Workflow API](workflow-api.md).

| Routing key | When |
|---|---|
| `workflow.run.completed` | Every step is settled and none ended the run |
| `workflow.run.failed` | A step failed, or a condition of `next` could not be read |
| `workflow.run.cancelled` | Someone stopped the run |

## Envelope

The standard [envelope](../concepts/events.md#envelope), with:

| Field | Value |
|---|---|
| `event_id` | The same each time the event goes out. An event may go out twice |
| `correlation_id` | The run's id |
| `occurred_at` | When the run ended |
| `actor_kind`, `actor_id` | `component`, `workflows` |

## Payload

| Field | What it is |
|---|---|
| `workflow` | The workflow's name |
| `version` | Its version |
| `run` | The run's id |
| `status` | `completed`, `failed` or `cancelled` |
| `error` | Why it failed or was stopped; empty otherwise |
| `args` | What the run was given |
| `steps` | By the step's name: `{status, result}`. `result` is `null` when the step has no answer |
| `chain` | How many runs stand before it, each started by the end of the one before |

```json
{
  "workflow": "baseline.check",
  "version": 1,
  "run": "7f1c0b6a-9b7a-4e0d-a1d5-2b8a4f3c1f10",
  "status": "completed",
  "error": "",
  "args": { "environment": "PROD" },
  "steps": {
    "compare": { "status": "completed", "result": { "found": 0 } },
    "tell": { "status": "skipped", "result": null },
    "all_clear": { "status": "completed", "result": { "message": "fine" } }
  },
  "chain": 0
}
```

A secret in a step's args is never in the payload: `args` are the run's,
and an answer that holds a secret shows the secret's name.

## See also

- [Event flow](../concepts/event-flow.md)
- [Start a run by an event](workflow-yaml.md#by-an-event)
