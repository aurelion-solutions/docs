# Initiative

Why a principal is to have an account, or a capability on it, and until when.
Several may stand for one account; the account stays while any of them does.

An initiative is never deleted: one that no longer holds gets
`tombstoned_at`, so "why was this access there?" keeps its answer.

Initiatives come from the rules of [policy cartridges](policy-cartridges.md),
worked out by `access_generate`.

## Fields

| Field | Type | Notes |
|---|---|---|
| `id` | UUID | |
| `principal_id` | UUID | Who |
| `application_id` | UUID | In which system |
| `capability_id` | UUID | Absent when it is about the account itself |
| `state` | string | What the account is to be: `active`, or `blocked`, kept and shut |
| `kind` | string | See below |
| `justification` | object | The rule (`source_rule_id`) and what it named |
| `valid_from`, `valid_until` | datetime | When it holds; no end when `valid_until` is absent |
| `tombstoned_at` | datetime | When it was withdrawn |

| Kind | Meaning |
|---|---|
| `birthright` | A rule gives it to everyone like the principal |
| `inheritance` | It comes with the org unit |
| `grace` | The principal keeps what it has for a while. It makes no account and opens none that is blocked |
| `requested` | Asked for and approved |
| `delegated` | Given by another principal |

Initiatives have no endpoint of their own. A person's are in the access
profile, `GET /api/v0/persons/{id}/access-profile`, and those behind a change
of an account are the `reasons` of an [access plan](access-plans.md).
