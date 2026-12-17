# Policy Cartridge Operations

Procedure for shipping a new or modified policy cartridge into a running
deployment. Covers four steps: **pre-flight**, **deploy**, **verify**,
and **rollback**.

For the conceptual model, see
[Policy Cartridges (concepts)](../concepts/policy-cartridges.md). For the
manifest schema and DSL, see
[Policy Cartridges (reference)](../reference/policy-cartridges.md).

## What a cartridge is

A cartridge is a directory of static files that lives outside the
backplane repo, under the configured cartridges root:

```
<cartridges-root>/shared/<shelf>/<name>/
<cartridges-root>/clients/<customer>/<shelf>/<name>/
    workflows/*.yaml                  ← processes
    policies/<bucket>/*.meta.json     ← policy manifests
    policies/<bucket>/*.<ext>         ← mechanism sibling files (.cedar, .rego, .prompt, .yaml)
```

The shelves are `products`, `apps`, `checks` and `frameworks`; `platform` is
a cartridge itself. The cartridge's id is its place joined by dots, such as
`checks.identity` or `acme.checks.identity`. What is made for one customer
goes under `clients/<customer>/`. A folder that stands anywhere else is an
error: the backplane does not start with it, and keeps what it had read
when one appears later.

Each policy is a `.meta.json` manifest (`rule_id`, `version`, `name`,
`mechanism`, `tags`) plus the mechanism-specific sibling file the handler
parses. The `cartridges.Provider` (filesystem backend) enumerates these;
the `policy_assessment` engine and the PDP load them.

## When to use

- Adding a policy under `policies/<bucket>/` of a cartridge.
- Editing a manifest's `tags`, `mechanism`, or the sibling rule file.
- Removing or disabling a policy.

## Prerequisites

- Write access to the deployment's cartridges root.
- A way to roll back the file change (git revert, file backup, or
  configuration-management tooling).
- Ability to start the workflow `policy_assessment` (the `assess` action)
  for verification.

## Step 1 — Pre-flight (validate locally)

Validate the cartridge against the backplane before touching the
deployment:

```bash
cd aurelion-backplane
make check        # gofmt -s + go vet + go test ./...
```

The `cartridges` and `policy_assessment` test suites catch malformed
manifests (`ErrInvalidManifest`), missing sibling files, and mechanism
bodies that fail to `Prepare` (a Cedar parse error, a Rego compile
error). A policy whose `Prepare` fails is dropped from the live snapshot;
the rest of the catalogue stays up — so a broken policy fails silently in
production unless pre-flight catches it.

## Step 2 — Deploy

The cartridge `Watcher` polls the cartridges root by mtime (default 5 s).
On a detected change the consuming process reloads:

- The PDP rebuilds its policy snapshot and re-runs `Prepare` over the new
  set.
- The backplane reads the workflows again.

The worker's `assess` action reads the policies once, when the worker
starts. Restart the worker for a scan to use the change.

| Change type | Action |
|---|---|
| Add a policy | Drop the `.meta.json` and its sibling file under `policies/<bucket>/`. |
| Edit a policy | Replace the files in place. |
| Disable a policy | Remove the files from the cartridges root. |

The PDP and the backplane pick up the change on their next poll, without a
restart.

## Step 3 — Verify (after deploy)

Drive a policy-assessment run over a narrow scope and confirm the policy
fires (or stops firing) as expected. The `assess` action evaluates the
matched policies and persists matched outputs as `findings` rows under a
`policy_assessment_run`.

What to check:

- A `finding` of the expected kind appears (or does not).
- The finding's `severity` matches the rule's `RiskLevel`.
- `findings` are idempotent on `evidence_hash` — re-running a scan reuses
  existing rows rather than duplicating them.

## Step 4 — Rollback

The rollback path is the inverse of deploy:

| Original action | Rollback action |
|---|---|
| Added a policy | Remove the manifest and sibling file from the cartridges root. |
| Edited a policy | Restore the prior files (git revert, backup, or config-management redeploy). |
| Disabled a policy | Restore the files under `policies/<bucket>/`. |

The watcher reloads on its next poll; no restart is required. Findings
already persisted keep their stored severity until a fresh run re-emits
them — the row is the event record, not a live mirror of the cartridge.

## Idempotency

Re-deploying the same files is safe: the loader keeps no cache to poison,
and `Prepare` is deterministic. Re-running an assessment that already
produced findings is safe too — the `evidence_hash` natural key dedupes
findings.

## Who runs this

Operators or platform engineers with file-system access to the
cartridges root. This is not an end-user-facing procedure.
