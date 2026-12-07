# Finding Explanation

A persisted, cited narrative over a single finding. An explanation
never alters the finding it describes; see
[Finding Explanation](../concepts/finding-explanation.md) for the
model.

## Explanation artifact

| Field | Description |
|---|---|
| `id` | Explanation identifier (the explanation-job handle). |
| `finding_id` | The finding this narrative explains. |
| `assessment_run_id` | The run the finding belongs to, denormalised for lookup and cache invalidation. |
| `status` | `pending` · `running` · `completed` · `failed`. A `failed` status is a generation failure, not a finding failure. |
| `narrative` | The generated prose (empty until `completed`). |
| `citations` | Validated back-references from the narrative to the input refs (see below). |
| `model_ref` | Provenance — which configured backend produced the text. |
| `error` | Present only on `failed`. |
| `created_at`, `completed_at` | Generation timestamps. |

Each citation is `{ label, kind, id }`, where `kind` is one of
`finding`, `policy`, `source`, `evidence`. A citation appears only if
its label matched a reference that was actually placed in the model's
context — labels the model invented are dropped, never persisted.

Explanations are cached by `(finding_id, input_hash)`. A request for a
finding that already has a fresh explanation returns the stored one
without regenerating; `force` regenerates regardless.

## API

Mounted at `/api/v0`.

| Method | Path | Description |
|---|---|---|
| `POST` | `/findings/{id}/explanations` | Generate an explanation, or reuse a fresh cached one. Body (optional): `{ "provider": "<named backend>", "force": true }`. |
| `GET` | `/findings/{id}/explanations/latest` | The most recent explanation for a finding. `404` when none exists. |
| `GET` | `/explanation-jobs/{id}` | One explanation by its id. |

`provider` selects a configured backend by name; omitting it uses the
active default. `force` regenerates even when a cached explanation
exists.

### Status codes

| Code | When |
|---|---|
| `200` | Explanation returned (generated, reused, or fetched). |
| `404` | Finding not found, or no explanation yet (on `latest`). |
| `502` | Generation failed — the model backend could not be reached or errored. |

Generation reaches a model through the
[inference gateway](../operations/llm-runtime.md); the engine wires no
provider of its own.
