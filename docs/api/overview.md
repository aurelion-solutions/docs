# API Overview

The Aurelion REST API is served by the backplane (`cmd/backplane`, an echo HTTP server). The bind address comes from the secret store.

## Base URL and versioning

All endpoints are under `/api/v0/`. There is no content negotiation — the version is in the path.

```
http://localhost:8000/api/v0/persons
```

The `VITE_API_BASE_URL` environment variable (no trailing slash) configures the base URL for the GUI. The CLI uses `AURELION_API_URL` or the `--base-url` flag.

## REST only

The HTTP surface is REST exclusively. There is no GraphQL endpoint, no
RPC tunnel, no batch mutation envelope. New surfaces follow the same
shape: a route in `internal/<layer>/<slice>/routes.go` registered under
`/api/v0/`, with one resource per path family.

## Request format

All write requests use `Content-Type: application/json`. Requests without a body (GET, DELETE) do not need a Content-Type header.

PATCH requests use partial update semantics: only fields present in the body are changed. Sending `null` for a field means "leave unchanged", not "clear".

## Response format

Successful responses return JSON. HTTP 204 responses have no body.

## Error responses

All errors return a JSON body:

```json
{
  "detail": "person not found"
}
```

For validation errors (422), `detail` is an array of field-level errors:

```json
{
  "detail": [
    {
      "loc": ["body", "code"],
      "msg": "field required",
      "type": "value_error.missing"
    }
  ]
}
```

## Common status codes

| Code | Meaning |
|---|---|
| 200 | Success (GET, PATCH) |
| 201 | Created (POST) |
| 204 | Deleted (DELETE) |
| 400 | Bad request (malformed input) |
| 404 | Resource not found |
| 409 | Conflict (duplicate unique key) |
| 422 | Validation failure (missing or invalid field) |
| 501 | Feature not implemented (e.g. log provider has no read support) |
| 503 | Service unavailable (e.g. no connector instance available) |

## Pagination

List endpoints page with `limit` and `offset` query parameters and return an envelope with the page plus the total count:

```json
{
  "items": [ ],
  "total": 142,
  "limit": 100,
  "offset": 0
}
```

`limit` defaults to 100 when omitted; `offset` defaults to 0. `total` is the count of all matching rows ignoring `limit`/`offset`, so a client can compute how many pages remain.

## Correlation ID header

Every request and response carries an `X-Correlation-ID` header.

| Direction | Behavior |
|---|---|
| Request (caller → kernel) | Optional. If present, the kernel uses the value as-is. If absent, the kernel generates a UUID for the request. |
| Response (kernel → caller) | Always present. Echoes the request value, or returns the generated UUID. |

The kernel never rejects a request for a missing or malformed header — generation is unconditional. Callers that drive multi-step workflows across services (CLI, Engineering Studio) should set the header themselves so events and logs from all services join on the same ID.

The same value appears as `correlation_id` on every event `Envelope` and log record emitted while handling the request. See [Correlation ID](../concepts/events.md#correlation-id) in concepts.

## Authentication

Authentication is not implemented. The API is intended to run within a
trusted network boundary. Do not expose it directly to the public
internet.

## Health

```
GET /healthz
```

Returns `200 {"status":"ok"}` when the server is accepting connections.
