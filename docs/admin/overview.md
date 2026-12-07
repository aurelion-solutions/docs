# Administration Overview

This page is a navigation hub for platform administration tasks. There is
no dedicated admin UI yet — every operation is exposed through the REST
API and the CLI.

## Common tasks

| Task | Entry point | Reference |
|---|---|---|
| Create a person | `POST /api/v0/persons` | [Person](../reference/persons.md) |
| Onboard an employee | `POST /api/v0/persons`, then `POST /api/v0/employments` | [Employment](../reference/employments.md) |
| End an employment | `POST /api/v0/employments/{id}/end` | [Employment](../reference/employments.md) |
| Lock an identity | `POST /api/v0/principals/{id}/lock` (and `/unlock`) | [Principal](../reference/principals.md) |
| Create a workload | `POST /api/v0/workloads` | [Workload](../reference/workloads.md) |
| Register an application | `al app create` | [Application](../reference/applications.md) |
| Disable an application | `PATCH /api/v0/applications/{id}` with `is_active: false` | [Application](../reference/applications.md) |
| Inspect connector status | `al app connectors list` | [Connector Instance](../reference/connectors.md) |
| Ingest raw data (drives reconciliation) | `POST /api/v0/ingest` | [Reconciliation](../concepts/reconciliation.md) |
| Inspect effective access | query the capability-grants projection | [Capability Grant](../reference/capability-grants.md) |
| Manage platform secrets | `al secrets create` / `get` / `list` | [Secrets](../reference/secrets.md) |
| Forward logs to a SIEM | run `log-siem-transmitter` | [SIEM Transmitter](../operations/log-siem-transmitter.md) |
| Inspect logs locally | run `log-dev-projector` | [Dev Log Projector](../operations/log-dev-projector.md) |
| Add a policy cartridge | edit a cartridge's `policies/<bucket>/*.meta.json` plus its mechanism sibling file | [Policy Cartridge Operations runbook](../operations/policy-cartridge-operations.md), [Add a policy cartridge guide](../guides/add-policy-cartridge.md) |

## Identity model

The identity bodies:

- **Person** — the durable human record. A Person aggregates one or more **Employments**.
- **Employment** — one working period of a Person at one org unit. This is the body an access decision is made about, not the Person.
- **Workload** — a non-human identity (service account, machine identity). Its `owner_employment_id` ties it to a human Employment for accountability.
- **Customer** — an end-user / CIAM principal, independent of employees and workloads.

`Principal` is the single row where access posture is decided. It points at exactly one body via its `kind`, derives `status` from that body, and carries `is_locked` — the kind-agnostic switch that locks or unlocks access. See [Identity Model concept](../concepts/identity-model.md).

## Access state

Effective access — the `capability_grants` projection — is written by the
normalize engine, not by hand. To change what an account holds, change the
upstream grant data and re-ingest; the matching normalize action reconciles
the change.

For how raw data becomes effective access, see the [Access Model concept](../concepts/access-model.md)
and the [Reconciliation concept](../concepts/reconciliation.md).

## Logs and monitoring

For production, run the [SIEM Transmitter](../operations/log-siem-transmitter.md)
runtime to forward the `au.logs` exchange to a SIEM (Splunk, ELK,
etc.). For local inspection, run the
[Dev Log Projector](../operations/log-dev-projector.md), which exposes
recent log events over HTTP.

## Runtimes

All background runtimes must be running for full platform functionality.
See [Operations overview](../operations/overview.md) for the full list and
startup instructions.
