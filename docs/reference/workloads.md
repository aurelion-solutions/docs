# Workload

A non-human identity — service accounts, machine identities, and other workload-shaped bodies. A first-class identity kind, not a sub-type of a generic table. Other non-human kinds (API keys, bots, certificates) get their own entity when they ship.

A Workload carries owner and lifecycle facts only. Access posture — including locking — lives on its [Principal](principals.md). There is no lock or disable field on the Workload itself; "disable workload X" is a Principal status change.

## Key fields

| Field | Type | Notes |
|---|---|---|
| `id` | UUID | Primary key |
| `external_id` | string | Source-system identifier — **unique**, idempotency key for bulk upsert. 1..255 characters. |
| `name` | string | Display name, 1..255 characters |
| `description` | string \| null | Optional, up to 255 characters |
| `owner_employment_id` | UUID \| null | Optional human owner, referencing an [Employment](employments.md). The Principal layer uses it to chain status (terminated owner → workload review). |
| `application_id` | UUID \| null | Optional binding to a specific [Application](applications.md) |
| `created_at` / `updated_at` | timestamp | Set by the service |

Owner is an Employment, not a Person — accountability is tied to the specific working period that owns the identity.

A Workload carries arbitrary key-value attributes via its attribute sidecar.

## API

| Method | Path | Description |
|---|---|---|
| `POST` | `/api/v0/workloads` | Create a workload |
| `POST` | `/api/v0/workloads/bulk` | Bulk upsert up to 500 workloads by `external_id` |
| `GET` | `/api/v0/workloads` | Paginated list |
| `GET` | `/api/v0/workloads/{id}` | Get by ID |
| `PATCH` | `/api/v0/workloads/{id}` | Partial update (`name`, `description`, `owner_employment_id`, `application_id`, `attributes`) |
| `GET` | `/api/v0/workloads/{id}/attributes` | List attributes |
| `POST` | `/api/v0/workloads/{id}/attributes` | Add or replace an attribute |
| `DELETE` | `/api/v0/workloads/{id}/attributes/{key}` | Remove an attribute |

### `POST /api/v0/workloads`

```json
{
  "external_id": "svc-ci-runner",
  "name": "CI runner service account",
  "owner_employment_id": "bbbb0000-0000-0000-0000-000000000002"
}
```

Returns `201` with the created row:

```json
{
  "id": "dddd0000-0000-0000-0000-000000000004",
  "external_id": "svc-ci-runner",
  "name": "CI runner service account",
  "owner_employment_id": "bbbb0000-0000-0000-0000-000000000002",
  "created_at": "2026-01-15T09:00:00Z",
  "updated_at": "2026-01-15T09:00:00Z"
}
```

Failure modes:

| Condition | Status |
|---|---|
| `external_id` or `name` empty or over 255 chars | `400` |
| `external_id` already exists | `409` |
| `owner_employment_id` references no Employment | `400` (`owner not found`) |
| `application_id` references no Application | `400` (`application not found`) |

### `GET /api/v0/workloads`

```json
{ "items": [ ], "total": 142, "limit": 100, "offset": 0 }
```

`limit` defaults to `100`, `offset` to `0`.

## Locking

There is no `/expire` or `/disable` endpoint. To block a workload's access, lock its [Principal](principals.md) via `POST /api/v0/principals/{id}/lock`. The Workload row stays intact; only the access posture changes.

## What the Workload does not hold

It represents identity, not credentials. The secrets that authenticate it live in the [Secrets](secrets.md) store. Risk attaches to the Principal posture, not to the body row.
