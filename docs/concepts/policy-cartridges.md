# Policy Cartridges

A **policy cartridge** is a directory of static files that lives outside the backplane repository and supplies the platform with policies (and [workflows](workflow-engine.md), and per-application configuration). Cartridges turn governance rules into versionable, reviewable artifacts that operators edit in git without touching engine code.

This page explains the conceptual model. For the file layout, manifest schema, and mechanism contract, see [Policy Cartridges (reference)](../reference/policy-cartridges.md).

## What a cartridge contains

Any of these:

```
client.yaml, <name>.client.yaml   ← OAuth clients: who may sign in, and to what
workflows/*.yaml                  ← processes
policies/<bucket>/*.meta.json     ← policy manifests
policies/<bucket>/*.<ext>         ← mechanism sibling files (.cedar, .rego, .prompt, .yaml)
manifest.yaml, account.yaml,      ← how an application's accounts are made
descriptor.yaml
projection.json                   ← a standard's controls and the findings that break them
config.yaml                       ← settings of the platform
```

## Where a cartridge stands

The place of the folder says what the cartridge is, and whose:

```
<cartridges-root>/
    shared/                 goes to every customer
        platform/             what the backplane itself lives by
        products/<product>/   what one product needs: sign-in, roles, workflows
        apps/<application>/   one application: how its accounts are made
        checks/<subject>/     policies that look for something wrong
        frameworks/<name>/    what checks find, put against a standard's controls
    clients/<customer>/     made for one customer: the same shelves
```

A cartridge's `id` is its place joined by dots: `platform`, `checks.identity`, `products.lens`. One made for a customer has the customer in front: `acme.checks.identity`.

A customer's cartridges add to the shared ones. A customer's cartridge of an application stands in for the shared cartridge of the same application. A folder that stands off the shelves is an error, and the backplane says which.

A cartridge is loaded by `core/cartridges`, a source-agnostic provider. The filesystem backend finds the cartridges on their shelves, walks `policies/` recursively and scans `workflows/` flat. The provider knows nothing about policy semantics or the grammar of a workflow — it only enumerates ids, materialises files on disk, and reports when something changes. Higher layers consume the contents.

A future `git` / `oci` / `zip` backend drops in behind the same provider interface: it would fetch and extract into a cached directory, so every consumer still opens files on disk uniformly.

## A policy is a manifest plus a sibling file

Each policy is two files that share a basename:

- A **`.meta.json` manifest** — `rule_id`, `version`, `name`, `mechanism`, `tags`, and a free-form `body`.
- A **mechanism-specific sibling** the handler parses — `.cedar` for Cedar, `.rego` for OPA, `.prompt` for LLM classification, `.yaml` for declarative DSL mechanisms.

```jsonc
{
  "rule_id":   "demo.deny_inactive",
  "version":   1,
  "name":      "Deny inactive principals",
  "mechanism": "cedar",
  "tags":      ["authz", "action:view", "resource:Document"]
}
```

The manifest's `mechanism` is a free-form string. The platform does not interpret it; the consuming engine validates it against its own allowlist. The sibling file holds the rule body in the mechanism's own language; the handler resolves it relative to the manifest and validates its contents when it prepares the policy.

## How a policy is selected and evaluated

The `policy_assessment` engine loads every manifest into an in-memory snapshot and dispatches by mechanism to one handler per mechanism class (Cedar, OPA, SoD, …). There is no per-policy wiring code.

```
        cartridges.Provider  (.meta.json + sibling artefact)
                     │
                     ▼  poll + atomic snapshot swap
        policy_assessment store
                     │
        for every policy: handler.Prepare   (parse / compile once)
                     │
                     ▼
              ready to Evaluate
```

Selection is a subset test. The caller derives a set of opaque `facets` from its request envelope; a policy applies when its `tags` are a subset of those facets:

```
policy.tags ⊆ request.facets
```

A policy with no tags applies everywhere. Facets carry no built-in semantics — if `DE` requests should match an `EU` policy, the caller emits both facets.

`Prepare` runs the one-time expensive work (Cedar parse, OPA compile, prompt-template load). `Evaluate` runs many times and is goroutine-safe. A policy whose `Prepare` fails is dropped from the live snapshot; the rest of the catalogue stays up — which is why a broken policy fails *silently* in production unless local validation catches it first.

## Live reload

A `Watcher` polls the cartridges root by mtime (default 5 s). On a detected change the PDP rebuilds its snapshot and re-runs `Prepare`, and the backplane reads the workflows again; neither needs a restart. The worker reads the policies once, when it starts. Catalogue churn does not emit MQ events — per-process mtime polling is the design baseline.

## What policy cartridges are not for

- **Stateful orchestration.** A policy returns a result; it does not write findings, emit events, or commit transactions. Persisting findings is the `policy_assessment` assess action's job; when a scan runs is a workflow's.
- **Catalog management.** The cartridge provider keeps no in-memory list of every loaded rule — consumers own that.
- **A write path.** Edits land via filesystem changes; the REST surface over cartridges is read-only.
- **Configuration.** A policy is a *rule*, not a feature flag. Feature flags live in the product layer.

## Where to go next

- [Policy Cartridges (reference)](../reference/policy-cartridges.md) — file layout, manifest schema, mechanism sibling-file contract.
- [Add a policy cartridge](../guides/add-policy-cartridge.md) — step-by-step for adding a new policy.
- [Policy Cartridge Operations](../operations/policy-cartridge-operations.md) — pre-flight, deploy, verify, and rollback for a running deployment.
- [Policy Decision Point](policy-engine.md) — how the dispatcher and mechanisms turn a policy into a decision.
