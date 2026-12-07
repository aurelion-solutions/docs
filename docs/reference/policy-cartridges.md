# Policy Cartridges (reference)

Schema reference for file-based policies inside a cartridge. For the conceptual model — what cartridges are, how they load and evaluate — see [Policy Cartridges (concepts)](../concepts/policy-cartridges.md).

## File layout

A cartridge is a directory of static files under the configured cartridges root. Policies live under `policies/`, grouped into free-form buckets:

```
<cartridges-root>/<id>/policies/<bucket>/<name>.meta.json
<cartridges-root>/<id>/policies/<bucket>/<name>.<ext>
```

Each policy is two files sharing a basename: the `.meta.json` manifest and a mechanism-specific sibling. The `policies/` tree is walked recursively, so bucket names (`access_risk`, `lifecycle`, `birthright`, `leaver`, …) are an organisational convention, not a typed field.

The provider fills each loaded manifest's `BasePath` with the absolute path of its `.meta.json`. Mechanism handlers use that as the anchor to resolve their own sibling files. The platform does not check that the sibling exists — that is the handler's job during `Prepare`.

## Manifest schema

A `.meta.json` manifest is a JSON object. `rule_id`, `version`, `name`, and `mechanism` are mandatory; a manifest missing any of them is rejected with `ErrInvalidManifest`.

| Key | Type | Notes |
|---|---|---|
| `rule_id` | string | Stable globally-unique identifier. Convention: `<cartridge>.<bucket>.<name>`. Required. |
| `version` | int | Manifest version. Must be a non-zero integer. Required. |
| `name` | string | Human-readable display name. Required. |
| `mechanism` | string | Selects the handler. Free-form at the platform layer; the consuming engine validates it against its handler registry (`generic`, `cedar`, `opa`, `sod`, `risk_scoring`, `llm_classification`, …). Required. |
| `description` | string | Optional prose. |
| `severity` | string | Optional default severity (`critical` / `high` / `medium` / `low` / `info`). |
| `owner_team` | string | Optional owning team. |
| `tags` | string[] | Facets used to coarse-filter applicable policies. See [tag selection](#tag-selection). |
| `body` | object | Optional, free-form. Mechanism-specific payload — the platform does not interpret it. |

The `body` payload is whatever the mechanism handler needs: `policy_file` for Cedar, `prompt_template_file` + `response_schema` for `llm_classification`, weights and thresholds for `risk_scoring`. The platform passes it through untouched.

Example (`orphaned_access.meta.json`):

```jsonc
{
  "rule_id":     "lens.access_risk.orphaned_access",
  "version":     1,
  "name":        "Orphaned Access",
  "description": "Detects active accounts or grants with no active owning subject.",
  "mechanism":   "generic",
  "finding": {
    "kind":        "orphan_access",
    "title":       "Orphaned Access Detected",
    "severity":    "high",
    "remediation": "Revoke or reassign the access grant."
  },
  "humanize_template":      "Account {account_id} has no owning subject — orphan detected at {evaluated_at}.",
  "default_recommendation": "review"
}
```

Keys outside the typed set above (here `finding`, `humanize_template`, `default_recommendation`) are read by the consuming mechanism, not by the cartridge loader.

## Mechanism sibling files

The sibling holds the rule body in the mechanism's own language:

| Mechanism sibling | Extension | Parsed by |
|---|---|---|
| Cedar policy | `.cedar` | Cedar handler (AuthZ — RBAC/ABAC/ReBAC) |
| Rego predicate | `.rego` | OPA handler (anomaly + generative) |
| LLM prompt template | `.prompt` | `llm_classification` handler |
| Declarative DSL | `.yaml` | the declarative mechanism handler |

The handler resolves the sibling relative to the manifest's `BasePath`, then parses and validates it when it prepares the policy.

## Tag selection

`tags` are facets matched by subset containment against the facets the caller derives from its request:

```
policy.tags ⊆ request.facets
```

Every tag on the policy must appear in the request's facet set. A manifest with no `tags` applies everywhere. Facets are opaque strings — the runtime assigns them no semantics, so if `DE` requests should match an `EU` policy, the caller must emit both facets.

## Validation and loading

The cartridge provider:

1. Reads each `.meta.json` under `policies/` (recursive walk).
2. Validates the four mandatory fields; a failure yields `ErrInvalidManifest` for that file.
3. Returns a `rule_id → Manifest` map with `BasePath` populated.

A malformed or incomplete manifest fails only itself; the rest of the catalogue still loads. Beyond the manifest, a policy whose sibling file fails to `Prepare` (a Cedar parse error, an OPA compile error) is dropped from the live evaluation snapshot — the rest of the catalogue stays up.

## REST surface

The cartridge surface is read-only. Edits land via filesystem changes.

| Method | Path | Description |
|---|---|---|
| `GET` | `/cartridges` | List cartridge ids. |
| `GET` | `/cartridges/:id` | Cartridge metadata. |
| `GET` | `/cartridges/:id/policies` | Policy manifests in the cartridge. |
| `GET` | `/cartridges/:id/pipelines` | Pipeline definitions in the cartridge. |
| `GET` | `/cartridges/:id/apps` | Per-application cartridges. |
| `GET` | `/cartridges/:id/apps/:app_id` | One application cartridge. |

## See also

- [Policy Cartridges (concepts)](../concepts/policy-cartridges.md)
- [Add a policy cartridge](../guides/add-policy-cartridge.md)
- [Policy Cartridge Operations](../operations/policy-cartridge-operations.md)
