# Workflow API

The REST endpoints of [workflows](../concepts/workflow-engine.md), under
`/api/v0`. A token with the scope `backplane:read` may read;
`backplane:write` is needed for the rest. "The product" is the OAuth client
the token was given to.

A list answers `{"items": [...]}`. An error answers `{"detail": "..."}`.

## Workflows

| Request | What it does |
|---|---|
| `GET /workflows?product=` | All there are, or those a product shows |
| `GET /workflows/{name}` | One, with its `definition` and the file itself as `body` |
| `POST /workflows/{name}/runs` | Starts a run |

| Field | What it is |
|---|---|
| `name`, `version` | As the file says. A file that does not read goes by its file name |
| `cartridge`, `file` | Where it is |
| `products` | Whose screens show it: the product whose cartridge it is in, and the products whose actions it calls. Empty for what the platform itself lives by |
| `triggers` | As the file says |
| `steps` | How many |
| `problem` | What keeps it from running; empty when nothing does |
| `last_run` | Its newest run, or `null` |

### Start a run

```bash
curl -s -X POST http://localhost:8000/api/v0/workflows/hello.greet/runs \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"args": {"subject": "world"}, "by": "ada"}'
```

| Body field | What it is |
|---|---|
| `args` | What the run is given |
| `by` | Who starts it, as the run shows it |
| `cause` | The occasion, in words of your own. Said again for the same workflow, it starts nothing and answers with the run it started. One product's causes are not another's |

| Status | When |
|---|---|
| `201` | The run started |
| `200` | The `cause` has started a run already: this is it |
| `400` | The args do not fit the workflow |
| `404` | There is no such workflow |
| `422` | The workflow has a `problem` |

## Runs

| Request | What it does |
|---|---|
| `GET /workflow-runs` | The runs, newest first |
| `GET /workflow-runs/{id}` | One, with its `steps` and the `definition` it goes by |
| `POST /workflow-runs/{id}/cancel` | Body `{by}`. Stops it. `409` when it is over |
| `POST /workflow-runs/{id}/again` | Body `{by}`. Starts a new run with the same args, by the file as it is now. `201` |

Filters of the list:

| Parameter | What it keeps |
|---|---|
| `workflow` | Runs of this workflow. May be said more than once |
| `status` | Runs with this status. May be said more than once |
| `product` | Runs a product shows |
| `arg`, `value` | Runs given this value in this arg. `value` may be said more than once |
| `newest=true` | The newest run of each value of `arg`, or of each workflow without `arg` |
| `limit` | 1 to 500; 50 when left out |
| `before` | Runs older than this one: the `next` of the page before |

The answer has `total`, how many there are in all, and `next`, empty on the
last page.

### A run

| Field | What it is |
|---|---|
| `id` | |
| `workflow`, `version` | |
| `args` | What it was given |
| `status` | `running`, `waiting`, `completed`, `failed`, `cancelled` |
| `trigger` | `manual`, `schedule` or `event` |
| `started_by` | Who started it by hand |
| `error` | Why it failed or was stopped |
| `created_at`, `finished_at` | |

`GET /workflow-runs/{id}` adds `cartridge`, `products`, `chain`,
`definition` and `steps`.

### A step of a run

| Field | What it is |
|---|---|
| `id`, `run` | |
| `name`, `place` | Its name, and its place in the file from 0 |
| `status` | A run's statuses, or `skipped`. `running` also while it waits for a worker: `taken_by` is empty then |
| `action`, `owner` | What it calls, and whose the action is. Empty for a wait |
| `args` | What the action was given. Of a wait, what the payload must hold |
| `event` | What a wait waits for |
| `result`, `error` | What it answered, or why it failed |
| `label` | The label its worker must have |
| `attempt` | How many times it was handed out |
| `taken_by`, `taken_at` | Which worker has it, and since when |
| `deadline` | When it is given up on |
| `started_at`, `finished_at` | |

A step that has not begun is not listed.

Runs are kept for 30 days after they end.

## Steps that wait

| Request | What it does |
|---|---|
| `GET /workflow-steps?product=&owner=&limit=` | The steps that wait for an event or a person, the one given up on first at the top |
| `GET /workflow-steps?taken_by=&owner=` | The steps a worker took |
| `POST /workflow-steps/{id}/decision` | Body `{approved, by}`. A person ends a step that waits. `204`; `400` without `by`; `409` when it is over |

`approved: true` ends the step and the run goes on. `approved: false` fails
the step, and the run with it.

## Workers and actions

| Request | What it does |
|---|---|
| `GET /workflow-workers?owner=` | Who carries steps out: `owner`, `name`, `labels`, `started_at`, `seen_at`, `online`. `online` is heard of within a minute. A worker not heard of for a day is not listed |
| `GET /workflow-actions` | Every action: `name`, `owner`, `about`, `args_schema`, `result_schema`, `repeatable`, `secrets` |

The owner of the backplane's own is `backplane`.

## Work of a product's worker

A product carries out its own actions. Its worker uses the product's own
token, and may declare, take and end only what begins with the product's
name.

### Say what it carries out

`PUT /workflow-actions/{product}` puts the list in place of the one before.
`204`, or `403` when the name is not the product's.

```json
{
  "actions": [
    {
      "name": "atlas.baselines.compare",
      "about": "Compares systems with a baseline",
      "args_schema": { "type": "object", "required": ["environment"] },
      "result_schema": { "type": "object" },
      "repeatable": true
    }
  ]
}
```

The schemas may be left out; then anything fits. What
[repeatable](../concepts/workflow-workers.md#repeatable-actions) means
decides what becomes of a step whose worker dies.

### Take a step

`POST /workflow-steps/claim`

| Body field | What it is |
|---|---|
| `worker` | The worker's name, up to 200 characters. Two workers have two names |
| `labels` | Its labels, e.g. `["site=fra-1"]` |
| `started_at` | When the worker started |
| `wait_seconds` | How long to wait for a step when there is none; 20 at most, and when left out |

`200` with the work, or `204` when none came. Ask again at once after
either.

```json
{
  "step": "0d9f6a0e-6f0c-4b0c-8d55-3e0f7f7a0c11",
  "attempt": 1,
  "run": "7f1c0b6a-9b7a-4e0d-a1d5-2b8a4f3c1f10",
  "name": "compare",
  "action": "atlas.baselines.compare",
  "args": { "environment": "PROD" },
  "deadline": "2026-01-01T05:10:00Z",
  "heartbeat_seconds": 15
}
```

### Say it is still at it

`POST /workflow-steps/{id}/heartbeat` with
`{attempt, worker, labels, started_at}`, every `heartbeat_seconds`. The
answer is `{"stop": false}`. `true` says the step is over or another
worker's: drop it and answer nothing.

A worker silent for a minute loses its step.

### Answer

`POST /workflow-steps/{id}/result`

| Body field | What it is |
|---|---|
| `attempt` | The one it was handed out as |
| `ok` | Whether it was done |
| `result` | What the action answers, when it was |
| `error` | Why not, when it was not |

`204`, or `409` when the step is over or was given to another worker. An
answer that does not fit the action's `result_schema` fails the step.

### Tell an event

`POST /workflow-events` with `{id, event, payload}` puts an event on
`au.events`. `202`.

- `id` is a UUID of the product's own for what happened. An event told twice
  under one `id` is acted on once.
- `event` is three lowercase words joined by dots, and the first is the
  product's name: `atlas.drift.accepted`.

## The schema of a file

`GET /.well-known/workflow-schema.json`, without a token and not under
`/api/v0`. See [Workflow file](workflow-yaml.md).

## See also

- [Workflow events](workflow-events.md)
- [CLI — Workflows](../cli/workflows.md)
