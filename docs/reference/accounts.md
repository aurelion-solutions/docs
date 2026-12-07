# Account

A remote account in a specific Application — the identity that exists on the other side of the connector (username in AD, login in GitHub, mailbox in Exchange). Accounts are reconciled from connector data, not created manually.

Natural key: `(application_id, username)`. One row per application per username; a provider rename keeps the row in place so downstream references stay valid.

## Key fields

| Field | Type | Notes |
|---|---|---|
| `id` | UUID | Primary key |
| `application_id` | UUID | The owning application |
| `username` | string | Account identifier in the remote system |
| `external_id` | string | The provider's own identifier (AD SID, Okta user id, SAP BNAME). Kept for traceability, not for matching. |
| `source` | string | The connector instance / provider tag that produced the row |
| `display_name` | string \| null | Optional display name |
| `email` | string \| null | Optional account email |
| `is_privileged` | bool | Privileged account flag |
| `mfa_enabled` | bool | MFA status on the account |
| `attrs` | object | Provider-specific extras not promoted to dedicated columns |

## State columns

An account carries three independent state observations, each written by exactly one engine:

| Field | Written by | Meaning |
|---|---|---|
| `effective_state` | `inventory_normalize` | What the provider actually has, observed from connector data. |
| `desired_state` | `policy_assessment` (generative) | What the business policies say the account ought to be. |
| `validated_state` | the policy validator | The desired state filtered through guardrails (deny grants, SoD). |

Canonical state values: `not_exist`, `pending`, `blocked`, `invited`, `active`. Per-application cartridges may add values; these five are baked into the storage-level constraints.

## How accounts are written

The `inventory_normalize.account` action reads an ingested `account` batch and upserts each row on `(application_id, username)`, setting `effective_state` from the connector data. See [Reconciliation](../concepts/reconciliation.md) and [Access Model](../concepts/access-model.md).

There is no public REST or CLI surface for accounts. They are read internally by the engines that project and govern access.
