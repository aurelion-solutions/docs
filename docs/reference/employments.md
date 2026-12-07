# Employment

One working period of one [Person](persons.md) at the organization — a single "mask" or position. A Person can hold several Employments at once (a full-time developer mask and a part-time QA mask on the same legal entity) or in sequence (career history). The Employment, not the Person, is the body that an access [Principal](principals.md) attaches to.

Employment carries lifecycle facts (`code`, `start_date`, `end_date`). Access posture — whether the identity is locked — lives on the Principal, not here.

## Key fields

| Field | Type | Notes |
|---|---|---|
| `id` | UUID | Primary key |
| `person_id` | UUID | The owning Person. Required; must reference an existing Person. |
| `code` | string | Tenant-defined lifecycle label — `active`, `probation`, `maternity_leave`, `notice_period`, `sabbatical`, etc. Free text, 1..64 characters. No closed vocabulary. |
| `start_date` | date | First day of the period. Required. |
| `end_date` | date \| null | Last day exclusive, or `null` for an open period. Must not precede `start_date`. |
| `org_unit_id` | UUID \| null | Optional [Org Unit](org-units.md) affiliation for this period. |
| `description` | string \| null | Optional display label, up to 255 characters. |
| `created_at` / `updated_at` | timestamp | Set by the service. |

An Employment carries period-specific key-value attributes (`job_title`, `manager_external_id`, `department_label`, headcount allocation). Stable per-person attributes (name, primary email) live on the Person instead.

## API

| Method | Path | Description |
|---|---|---|
| `POST` | `/api/v0/employments` | Create an employment |
| `POST` | `/api/v0/employments/bulk` | Bulk upsert up to 500 employments, referencing Person and Org Unit by `external_id` |
| `GET` | `/api/v0/employments` | Paginated list |
| `GET` | `/api/v0/employments/{id}` | Get by ID |
| `PATCH` | `/api/v0/employments/{id}` | Aggregate partial update (any of `code`, `start_date`, `end_date`, `org_unit_id`, `description`, `attributes`) |
| `POST` | `/api/v0/employments/{id}/end` | Stamp `end_date` and close the period |
| `GET` | `/api/v0/employments/{id}/attributes` | List attributes |
| `POST` | `/api/v0/employments/{id}/attributes` | Add or replace an attribute |
| `DELETE` | `/api/v0/employments/{id}/attributes/{key}` | Remove an attribute |
| `GET` | `/api/v0/persons/{personID}/employments` | Every employment of one Person, in start-date order |
| `GET` | `/api/v0/persons/{personID}/employments/active` | Person's employments active now, or at `?at=<RFC3339>` |

### `POST /api/v0/employments`

```json
{
  "person_id": "aaaa0000-0000-0000-0000-000000000001",
  "code": "active",
  "start_date": "2026-01-15T00:00:00Z",
  "org_unit_id": "cccc0000-0000-0000-0000-000000000003"
}
```

Returns `201` with the created row:

```json
{
  "id": "bbbb0000-0000-0000-0000-000000000002",
  "person_id": "aaaa0000-0000-0000-0000-000000000001",
  "code": "active",
  "start_date": "2026-01-15T00:00:00Z",
  "org_unit_id": "cccc0000-0000-0000-0000-000000000003",
  "created_at": "2026-01-15T09:00:00Z",
  "updated_at": "2026-01-15T09:00:00Z"
}
```

Failure modes:

| Condition | Status |
|---|---|
| `person_id` missing, `code` empty or over 64 chars, `start_date` missing | `400` |
| `end_date` before `start_date` | `400` |
| `person_id` references no Person | `400` (`person not found`) |
| `org_unit_id` references no Org Unit | `400` (`org-unit not found`) |

### `POST /api/v0/employments/{id}/end`

```json
{ "end_date": "2026-09-30T00:00:00Z" }
```

Ending an already-ended period returns `400` so an accidental "end again" cannot silently shift the boundary. An `end_date` before `start_date` returns `400`. Ending an employment recomputes the attached Principal's derived status.

### `GET /api/v0/employments`

List endpoints page with `limit` and `offset`. `limit` defaults to `100`, `offset` to `0`. The response is the standard envelope:

```json
{ "items": [ ], "total": 142, "limit": 100, "offset": 0 }
```

## Pagination and locking

Locking an identity is a Principal operation, not an Employment field — see [Principal](principals.md). To block access for the person in this role, lock the Principal whose `principal_employment_id` points at this Employment.
