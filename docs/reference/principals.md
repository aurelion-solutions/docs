# Principal

The single row where access posture is decided. Every identity that can hold access — an [Employment](employments.md), a [Workload](workloads.md), or a Customer — projects into exactly one Principal. Access grants ([Accounts](accounts.md), [Capability Grants](capability-grants.md)) attach to the Principal, not to the underlying body.

A Principal carries a `kind` discriminator plus exactly one `principal_*_id` pointing at its body. Two independent axes describe its state:

- **`status`** — lifecycle posture, derived per kind from the body's own state.
- **`is_locked`** — an operational access lock, kind-agnostic. The single switch that revokes access for any identity.

These are separate. A Principal can be lifecycle-`active` and `is_locked: true` (admin-suspended), or lifecycle-`expired` and `is_locked: false` (naturally aged out). Access checks AND across both.

## Key fields

| Field | Type | Notes |
|---|---|---|
| `id` | UUID | Primary key |
| `external_id` | string | Stable identifier, 1..255 characters |
| `kind` | enum | `employment`, `workload`, or `customer` |
| `principal_employment_id` | UUID \| null | Set when `kind = employment` |
| `principal_workload_id` | UUID \| null | Set when `kind = workload` |
| `principal_customer_id` | UUID \| null | Set when `kind = customer` |
| `status` | string | Derived lifecycle status (see below) |
| `is_locked` | bool | Operational access lock |
| `created_at` / `updated_at` | timestamp | Set by the service |

Exactly one `principal_*_id` is non-null and must match `kind`.

## Status vocabulary

Status is derived from the body — body slices never write `Principal.status` directly. The derivation is kind-specific:

| Kind | Derived status |
|---|---|
| `employment` | The Employment's `code` verbatim (tenant-defined free text); `terminated` when the Employment row is gone |
| `workload` | `active` while the Workload exists, `expired` once removed |
| `customer` | `active` when the customer's email is verified, `registered` otherwise. `suspended`, `banned`, `deletion_requested` are set explicitly, not by derivation. |

## API

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v0/principals` | Paginated list; with `employment_id`, the principal of that employment |
| `GET` | `/api/v0/principals/{id}` | Get by ID |
| `GET` | `/api/v0/principals/{id}/attributes` | List cross-body attributes |
| `POST` | `/api/v0/principals/{id}/lock` | Set `is_locked: true` |
| `POST` | `/api/v0/principals/{id}/unlock` | Set `is_locked: false` |

Principals are created as a side effect of creating a body and binding it; the `kind` plus exactly one `principal_*_id` invariant is enforced at creation. There is no standalone update endpoint — lifecycle moves through the body (which re-derives `status`) and the access lock moves through `lock` / `unlock`.

### `POST /api/v0/principals/{id}/lock`

The body is optional:

```json
{ "reason": "offboarding in progress" }
```

Returns `200` with the updated Principal (`is_locked: true`). An unknown id returns `404`. `unlock` clears the flag and takes no body.

### `GET /api/v0/principals`

```json
{ "items": [ ], "total": 142, "limit": 100, "offset": 0 }
```

`limit` defaults to `100`, `offset` to `0`.

## What the Principal does not do

It is the authorization subject, not an authentication session. It does not derive body state — bodies own their own fields and the Principal only reads them to compute derived status.
