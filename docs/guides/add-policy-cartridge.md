# Add a policy cartridge

Step-by-step guide for adding a new policy to a cartridge. Audience: a
backplane contributor or platform engineer with a local development
environment.

For the conceptual model, see [Policy Cartridges (concepts)](../concepts/policy-cartridges.md).
For the manifest schema and DSL, see [Policy Cartridges (reference)](../reference/policy-cartridges.md).
For deploying an existing cartridge into a running system, see the
[Policy Cartridge Operations](../operations/policy-cartridge-operations.md) runbook.

## Prerequisites

- A local backplane checkout with `make tidy` complete.
- The test suite runs cleanly: `make check`.
- You know which mechanism the policy uses (`cedar`, `opa`, `sod`, …) —
  that decides the sibling file format.

## 1. Create the manifest and sibling file

A policy is a `.meta.json` manifest plus the mechanism-specific sibling
file the handler parses, both under a cartridge bucket. A policy that looks
for something wrong goes to the `checks` shelf; one for a single customer
goes under that customer:

```
<cartridges-root>/shared/checks/<subject>/policies/<bucket>/<name>.<ext>
<cartridges-root>/clients/<customer>/checks/<subject>/policies/<bucket>/<name>.<ext>
```

The manifest declares the `mechanism` and the `tags` that decide when the
policy applies:

```jsonc
{
  "rule_id":   "demo.deny_inactive",
  "version":   1,
  "name":      "Deny inactive principals",
  "mechanism": "cedar",
  "tags":      ["authz", "action:view", "resource:Document"]
}
```

The sibling file holds the rule body in the mechanism's own language —
`.cedar` for Cedar, `.rego` for OPA, `.prompt` for LLM classification,
`.yaml` for declarative DSL mechanisms. The platform resolves it relative
to the manifest; the handler validates its existence and contents during
`Prepare`.

## 2. How the policy is selected

There is no per-policy wiring code. The `policy_assessment` engine loads
every manifest, the caller derives a set of facets from its request
envelope, and a policy applies when its `tags` are a subset of the
request's facets:

```
policy.tags ⊆ request.facets
```

A policy with no tags applies everywhere. Facets are opaque strings — if
you want `DE` requests to match an `EU` policy, the caller must emit both
facets.

## 3. Verify the policy prepares and evaluates

A manifest whose sibling file fails to `Prepare` (a Cedar parse error, an
OPA compile error) is dropped from the live snapshot — the rest of the
catalogue stays up. Catch that locally rather than in production:

```bash
cd aurelion-backplane
make check
```

The `cartridges` and `policy_assessment` test suites validate the
manifest, the sibling file, and the `Prepare` → `Evaluate` path. Add a
test that exercises your policy against both a matching and a
non-matching `Facts` envelope.

## What's next

- For the deploy/rollback procedure, see the
  [Policy Cartridge Operations](../operations/policy-cartridge-operations.md) runbook.
- For changing the condition or severity of an existing policy, the same
  procedure applies — edit the sibling file (and the manifest `tags` if
  selection changes), then re-run `make check`.
