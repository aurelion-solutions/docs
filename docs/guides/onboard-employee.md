# How to onboard an employee

This guide creates an employee identity in Aurelion manually via the API. In production, employees are typically ingested from HR systems through connectors and resolved from [Employee Records](../reference/employee-records.md). The manual flow here is useful for testing and for environments without a live HR connector.

## Prerequisites

- The backplane API reachable at `http://localhost:8000`
- `curl` (or any HTTP client)
- Optionally the `al` CLI for read-back

## The identity hierarchy

An employee is two records:

1. **Person** — the durable human record (one per individual).
2. **Employment** — one working period of that Person at one org unit. The Employment is what access decisions and policies attach to, via its [Principal](../reference/principals.md).

A Person can hold several Employments (concurrent masks, or career history). You cannot create an Employment without an existing Person.

## Step 1: Create a Person

```bash
curl -X POST http://localhost:8000/api/v0/persons \
  -H "Content-Type: application/json" \
  -d '{
    "external_id": "emp-001",
    "full_name": "Jane Doe"
  }'
```

`external_id` and `full_name` are both required (1..255 characters). A duplicate `external_id` returns `409`. Save the returned `id` for the next step.

```json
{
  "id": "aaaa0000-0000-0000-0000-000000000001",
  "external_id": "emp-001",
  "full_name": "Jane Doe",
  "created_at": "2026-01-15T09:00:00Z",
  "updated_at": "2026-01-15T09:00:00Z"
}
```

## Step 2: Create an Employment

```bash
curl -X POST http://localhost:8000/api/v0/employments \
  -H "Content-Type: application/json" \
  -d '{
    "person_id": "aaaa0000-0000-0000-0000-000000000001",
    "code": "active",
    "start_date": "2026-01-15T00:00:00Z"
  }'
```

`person_id`, `code`, and `start_date` are required. `code` is a tenant-defined lifecycle label (`active`, `probation`, `notice_period`, …), free text up to 64 characters.

```json
{
  "id": "bbbb0000-0000-0000-0000-000000000002",
  "person_id": "aaaa0000-0000-0000-0000-000000000001",
  "code": "active",
  "start_date": "2026-01-15T00:00:00Z",
  "created_at": "2026-01-15T09:00:00Z",
  "updated_at": "2026-01-15T09:00:00Z"
}
```

To bind the employment to an org unit, include `org_unit_id` in the body. See the [Employment reference](../reference/employments.md#post-apiv0employments) for the full schema.

Common failures:

| Condition | Status |
|---|---|
| `person_id` references no Person | `400` (`person not found`) |
| `org_unit_id` references no Org Unit | `400` (`org-unit not found`) |
| `end_date` before `start_date` | `400` |

## Step 3: Add attributes (optional)

Employment attributes are period-specific tags (`job_title`, `manager_external_id`, `department_label`). Stable per-person facts live on the Person instead.

```bash
curl -X POST http://localhost:8000/api/v0/employments/bbbb0000-0000-0000-0000-000000000002/attributes \
  -H "Content-Type: application/json" \
  -d '{"key": "job_title", "value": "Senior Engineer"}'

curl -X POST http://localhost:8000/api/v0/employments/bbbb0000-0000-0000-0000-000000000002/attributes \
  -H "Content-Type: application/json" \
  -d '{"key": "department_label", "value": "engineering"}'
```

Adding a key that already exists replaces its value.

## Step 4: Verify

```bash
al persons get aaaa0000-0000-0000-0000-000000000001
curl http://localhost:8000/api/v0/persons/aaaa0000-0000-0000-0000-000000000001/employments
```

The person-scoped listing returns every employment of the Person; add `/active` to get only those active right now.

## Blocking access

Locking is not a field on the Employment — it lives on the [Principal](../reference/principals.md), the kind-agnostic point where access is granted or revoked:

```bash
curl -X POST http://localhost:8000/api/v0/principals/<principal-id>/lock \
  -H "Content-Type: application/json" \
  -d '{"reason": "offboarding in progress"}'
```

`POST /api/v0/principals/{id}/unlock` clears the lock. The Principal whose `principal_employment_id` matches this Employment is the one to lock.

## Ending an employment

When the working period ends, close it rather than deleting the row:

```bash
curl -X POST http://localhost:8000/api/v0/employments/bbbb0000-0000-0000-0000-000000000002/end \
  -H "Content-Type: application/json" \
  -d '{"end_date": "2026-09-30T00:00:00Z"}'
```

This re-derives the Principal's status. Ending an already-ended employment returns `400`.

## What's next

- [Employment reference](../reference/employments.md) — full schema and endpoints
- [Identity Model concept](../concepts/identity-model.md) — how Person, Employment, Workload, and Principal fit together
- For source-system ingestion, see [Employee Records](../reference/employee-records.md)
