# Access Plan

What is to be done so that a principal has the accounts it is to have: which
to create, block, unblock or delete, in which application, by which rule and
on what day. The [workflow action](workflow-actions.md) `access_plan.plan`
makes a plan and `access_apply.run` carries it out.

A plan that blocks or deletes anything is carried out only after a person
approved it.

## Plan

| Field | Type | Notes |
|---|---|---|
| `id` | UUID | |
| `principal_id` | UUID | Whose accounts it is about |
| `status` | string | See below |
| `needs_approval` | bool | It blocks or deletes something |
| `approved_by`, `approved_at` | string, datetime | Who approved it, and when |
| `left_out` | string[] | What the plan does not do and a person may expect |
| `items` | object[] | The changes |

| Status | Meaning |
|---|---|
| `waiting` | For a person's approval |
| `ready` | Being carried out, or an item waits for its day |
| `done` | Every item is over |
| `failed` | An item failed. Carrying the plan out again tries it again |
| `superseded` | A later plan of the principal took its place |

## Item

| Field | Type | Notes |
|---|---|---|
| `application_id`, `application`, `application_name` | | The system, its code and its name |
| `operation` | string | `create`, `block`, `unblock`, `delete` |
| `username` | string | The account |
| `descriptor` | object | All a connector is told of an account to create |
| `reasons` | object[] | `kind`, `rule` and `until` of the [initiatives](initiatives.md) behind it; the kind `none` when nothing gives the account any more |
| `not_before` | datetime | Its day; absent when that is now |
| `status` | string | `planned`, `doing`, `done`, `failed`, `dropped` (no longer wanted when its turn came) |
| `note` | string | Why it failed or was dropped |

## API

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v0/access-plans` | Newest first. Filters `principal_id`, `status`; `limit`, `offset` |
| `GET` | `/api/v0/access-plans/{id}` | One plan with its items |
| `POST` | `/api/v0/access-plans/{id}/approval` | `{"by": "…"}`, the person who approves. `400` without one, `409` when the plan is superseded |

## Events

`access.plan.approved`, `access.plan.done` and `access.plan.failed`.
