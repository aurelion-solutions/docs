# Consent Inventory

The applications identities have consented to, and the grants that record
it. A consent grant is **evidence of delegated access, not identity
truth**. The application on the receiving end presents itself in the
consent flow, and only the identity-provider-issued anchor is trustworthy
— its self-asserted name is not. (For the credentials and certificates an
actor presents to authenticate, see [Secret Inventory](secret-inventory.md).)

The inventory is two entities.

## Consented application

The application as it presented itself in a consent flow. Natural key
`(source, client_id)`.

| Field | Type | Notes |
|---|---|---|
| `id` | UUID | Primary key |
| `client_id` | string | The identity-provider-issued anchor — the one identifier the application does not control |
| `app_id` | string \| null | Registration id, where the source distinguishes it from the client id |
| `display_name` / `publisher` / `home_tenant` / `redirect_uris` | string / string[] \| null | Self-asserted claims — the application says so; not trusted |
| `verified_publisher` | bool | The one claim the identity provider confirmed |
| `resolved_principal_id` | UUID \| null | The governed identity a resolver linked this app to, when one was found |
| `resolution_confidence` | string | `resolved`, `likely_same`, `ambiguous`, `unresolved`, `spoofing_suspected` |
| `origin` | string | `first_party`, `third_party`, `unknown` — derived from resolution, never asserted by the app |

### We do not trust the name

In a consent flow an application identifies itself with two very
different kinds of datum, and they are never conflated:

```
verifiable anchor          self-asserted claims
client_id / app_id         display_name, publisher,
(IdP-issued, trusted)      home_tenant, redirect_uris
                           (the app says so — NOT trusted)
                           verified_publisher = the one
                           datum the IdP confirmed
```

The application is keyed on the anchor; the claims sit beside a
`verified_publisher` flag.

### Resolution, not promotion

A resolver may link a presented application to an **already-governed**
identity:

```
consent grant → client_id ──resolve──▶ governed principal?
                                        ├─ match → resolved_principal_id set,
                                        │          origin = first_party
                                        └─ none  → unresolved,
                                                   origin = third_party
```

`origin` is **derived** from resolution. An unresolved application is
**never** minted into a principal of its own — it stays a posture signal,
and a principal keeps meaning "an identity the platform governs".

## Consent grant

The fact that a subject granted a presented application a set of scopes.
Natural key `(source, external_id)`.

| Field | Type | Notes |
|---|---|---|
| `id` | UUID | Primary key |
| `consented_application_id` | UUID | The application the grant is for (required) |
| `consenting_principal_id` | UUID \| null | The subject who consented; `null` = tenant-wide admin consent or an unresolved owner |
| `grant_type` | string | `delegated` (on behalf of a signed-in user) or `application` (app-only, no user in the loop) |
| `scopes` | string[] | The granted scopes, stored raw |
| `granted_at` / `expires_at` / `revoked_at` / `last_used_at` | timestamp \| null | Lifecycle facts |

Scopes live on the **grant**, not the application — the same application
receives different scopes from different subjects. They are stored raw:
whether any scope is high-risk is a policy verdict from the posture
cartridge, not a stored fact. A `null` `last_used_at` means the source
never evidenced last use, so a staleness check is *not evaluable* (a Blind
Spot) rather than a silent pass.

## API

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v0/consented-applications` | List presented applications |
| `GET` | `/api/v0/consented-applications/{id}` | One presented application |
| `GET` | `/api/v0/consent-grants` | List consent grants |
| `GET` | `/api/v0/consent-grants/{id}` | One consent grant |

Application list filters: `origin`, `resolution_confidence`,
`verified_publisher`, `resolved` (has a resolved principal),
`resolved_principal_id`. Grant list filters: `grant_type`, `active`,
`owned` (has a consenting principal), `consented_application_id`,
`consenting_principal_id`. Both accept `limit` / `offset`. The surface is
read-only.

## Posture

The `ispm-consent-grants` cartridge evaluates presented applications and
the grants attached to them, and emits findings that target the
application or the grant directly. It covers display-name collision,
unverified reputable publisher, sensitive scope granted to an unresolved
application, high-risk consent to an unverified publisher, consent with no
owner, consent owned by a terminated human, stale or unverifiable consent,
and app-only privileged access to a third party. See
[Policy Cartridges](policy-cartridges.md).
