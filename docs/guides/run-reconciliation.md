# How to reconcile inventory from raw data

Reconciliation is event-driven: you push raw records into the lake, and the matching normalize action reconciles them into Postgres inventory automatically. There is no separate "run reconciliation" call — ingesting is what sets it in motion.

For the model behind this, see [Reconciliation](../concepts/reconciliation.md).

## Prerequisites

- An application registered in Aurelion — see [Connect an application](connect-application.md).
- The records you want to ingest, each carrying an `external_id`.
- The `dataset_type` you are loading: one of `employee`, `account`, `access_grant_record`, `orgunit`.

## Push a batch

`POST /api/v0/ingest` is synchronous and returns dedup counts:

```bash
curl -X POST http://localhost:8000/api/v0/ingest \
  -H "Content-Type: application/json" \
  -H "X-Correlation-Id: $(uuidgen)" \
  -d '{
        "source": "workday",
        "dataset_type": "employee",
        "records": [
          { "external_id": "E001", "username": "alice", "email": "alice@example.com" },
          { "external_id": "E002", "username": "bob",   "email": "bob@example.com" }
        ]
      }'
```

Response (`201`):

```json
{
  "batch_id": "9f0e...",
  "received": 2,
  "written": 2,
  "skipped": 0,
  "new": 2,
  "changed": 0,
  "lake_ref": "employee/9f0e....jsonl"
}
```

`written` is the deduplicated subset actually persisted to the lake. Re-pushing identical records returns `written: 0` — nothing changed, so nothing is written and no downstream work runs.

## What happens next

`inventory_ingest` emits `inventory.ingest.batch_received`. A [workflow](../concepts/workflow-engine.md) started by that event for its `dataset_type` calls the matching normalize action, which reads the batch and reconciles it:

- `employee` → resolves a `Person`, upserts attributes and an `Employment`, records an `employment_record_matches` row.
- `account` → upserts `accounts` by `(application_id, username)`.
- `access_grant_record` → projects grants into `capability_grants` through the active `CapabilityMapping` rules.
- `orgunit` → upserts the org-unit subtree.

You do not call the action directly — the event triggers it. Propagate `X-Correlation-Id` to find the events of one ingest by one id. The event's payload holds `batch_id`, and so do the args of the workflow run.

## Inspect the result

List recent ingest batches:

```bash
curl "http://localhost:8000/api/v0/ingest/batches?limit=20"
curl "http://localhost:8000/api/v0/ingest/batches/<batch-id>"
```

Check the reconciled inventory through its slice endpoints, for example:

```bash
curl "http://localhost:8000/api/v0/employments?limit=20"
curl "http://localhost:8000/api/v0/persons/<person-id>/employments"
```

## Common failures

**`400 Bad Request — missing external_id`** — Every record must carry `external_id`; dedup is impossible without it.

**`400 Bad Request — batch too large`** — A single `POST /ingest` is capped at 50 000 records. Split the batch, or publish through the ingest exchange for very large pulls.

**`502 Bad Gateway`** — The lake write failed. The batch was not committed; retry.

**Records ingest but inventory does not change** — The normalize action ran but could not resolve the records. For `employee`, an unresolved Person is counted, not an error — check that `employee_provider_mappings` exist for the source. For `access_grant_record`, the grant matched no active `CapabilityMapping`.

## What's next

- [Add a policy cartridge](add-policy-cartridge.md) to evaluate the reconciled access.
- [Reconciliation](../concepts/reconciliation.md) for the full matching model.
