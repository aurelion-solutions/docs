# Policy Catalog

Read-only list of every policy known to the platform. A policy is a
rule loaded from a cartridge and persisted as one `policies` row. Every
policy — including Segregation of Duties — originates from a cartridge
file; there is no separate database-authored rule type.

## Conceptual model

Each policy carries a `mechanism` that selects the evaluation handler
(`generic` for plain Rego, `sod` for the Segregation-of-Duties
evaluator, `risk_scoring`, `llm_classification`, …). The cartridge
manifest supplies the rest of the metadata. For how cartridges load and
evaluate, see [Policy Cartridges (concepts)](../concepts/policy-cartridges.md).

A policy row is keyed by `(cartridge_ref, rule_id)`. Editing a policy
means editing its cartridge file and letting the sync loop pick the
change up — there is no create, update, or delete API.

## `GET /api/v0/policies`

Returns the catalog, newest cartridge revision per rule.

### Query parameters

| Name | Type | Default | Notes |
|---|---|---|---|
| `cartridge_ref` | string | — | Filter to one cartridge. |
| `mechanism` | string | — | Filter by mechanism (`generic`, `sod`, …). |
| `include_inactive` | bool | `false` | Include policies with `is_active=false`. |
| `limit` | int | `100` | Page size. |
| `offset` | int | `0` | Page offset. |

### Response — `ListResponse`

| Field | Type | Notes |
|---|---|---|
| `items` | `Policy[]` | One entry per matching policy. |
| `total` | int | Total matching rows, ignoring `limit`/`offset`. |
| `limit` | int | Echoed page size. |
| `offset` | int | Echoed page offset. |

### `Policy`

| Field | Type | Notes |
|---|---|---|
| `id` | UUID | Primary key. |
| `cartridge_ref` | string | The cartridge the rule came from. |
| `rule_id` | string | Stable rule identifier (e.g. `lens.access_risk.orphaned_access`). |
| `name` | string | Human-readable name. |
| `description` | string \| null | Optional prose. |
| `mechanism` | string | Selects the evaluation handler. |
| `severity` | string \| null | Optional default severity. |
| `owner_team` | string \| null | Optional owning team. |
| `tags` | string[] | Facets used to coarse-filter applicable policies. |
| `version` | int | Cartridge manifest version. |
| `is_active` | bool | Whether the rule is currently live. |
| `meta` | object | Mechanism-specific payload, passed through untouched. |

## API

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v0/policies` | List policies (filterable, paginated). |
| `GET` | `/api/v0/policies/:id` | Fetch one policy by id. |

Both endpoints are read-only. Every change to a policy comes from a
cartridge edit picked up by the sync loop.

## CLI

No CLI surface for the catalog itself. To evaluate a single policy
decision from the shell, see [CLI — Policy](../cli/policy.md).
