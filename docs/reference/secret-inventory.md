# Secret Inventory

Authentication evidence discovered across governed systems — the
credentials and certificates an actor presents to authenticate. A secret
in this inventory is not an identity, and the inventory never holds the
secret value; it records the secret's facts and posture. (For the store
that holds secret *values* in a provider backend, see
[Secrets](secrets.md).)

Secrets are split into two entities by shape.

## Secret (plain)

Opaque material with no internal structure. Natural key
`(source, external_id)`.

| Field | Type | Notes |
|---|---|---|
| `id` | UUID | Primary key |
| `type` | string | `password`, `connstring`, `token`, `api_key` |
| `label` | string | Human-facing name |
| `scopes` | string[] | Granted scopes (tokens) |
| `fingerprint` | string \| null | Hash of the secret value, correlating the same secret reused across locations |
| `is_privileged` | bool | Grants a privileged path |
| `issued_at` / `expires_at` / `rotated_at` / `last_used_at` | timestamp \| null | Lifecycle facts |

## Secret (certificate)

X.509 or OpenSSH certificate / key material. Natural key
`(source, external_id)`.

| Field | Type | Notes |
|---|---|---|
| `id` | UUID | Primary key |
| `format` | string | `x509`, `openssh` |
| `usage` | string[] | `tls`, `ssh_user_auth`, `ssh_host_auth`, `saml_signing`, `saml_encryption` |
| `subject` / `issuer` / `serial` | string \| null | Certificate identity |
| `fingerprint` | string \| null | Public thumbprint |
| `key_algorithm` / `key_size` | string \| null / int \| null | e.g. `rsa` / `2048` |
| `is_ca` / `self_signed` | bool | Trust shape |
| `not_before` / `not_after` / `last_used_at` | timestamp \| null | Validity window and last use |

A `null` lifecycle timestamp means the source never evidenced that datum,
so a check depending on it is *not evaluable* (a Blind Spot) rather than
a silent pass.

For the applications identities have consented to and the grants that
record it, see [Consent Inventory](consent-inventory.md).

## A secret is an edge

Every secret links where it was **found** to what it **authenticates
to**, and names the identity that owns it. The same columns are on both
entities.

| Field | Meaning |
|---|---|
| `found_in_application_id` / `found_in_location` | The holder — a client application's config, a repository, a vault path |
| `target_application_id` / `account_id` | The system the secret authenticates to, and the account it acts as |
| `principal_id` | The owning identity |

Each end is nullable, but a secret always has at least one locus. A token
is usually found in its own target application; a password, connection
string, or key is found in a client application's config.

`principal_id` absent means the owner is unresolved — a posture signal,
not a reason to model the secret as an identity. A system token and a
personal access token are the same `token` type; which one it is follows
from the owning principal — a workload owner is a system token, a human
owner is a personal access token.

## API

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v0/secrets/plain` | List plain secrets |
| `GET` | `/api/v0/secrets/plain/{id}` | One plain secret |
| `GET` | `/api/v0/secrets/certificates` | List certificates |
| `GET` | `/api/v0/secrets/certificates/{id}` | One certificate |

List endpoints accept `type` / `format`, `privileged`, `linked` (has an
owning principal), `target_application_id`, `found_in_application_id`,
`principal_id`, `account_id`, and `limit` / `offset`. The surface is
read-only.

## Posture

The `ispm-credential-posture` cartridge evaluates secrets and emits
findings that target the secret directly. It covers long-lived secrets,
expiry, missing owner linkage, owner terminated, weak / self-signed /
over-long certificates, and stale or unverifiable use. See
[Policy Cartridges](policy-cartridges.md).
