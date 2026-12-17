# How to cancel a workflow run

Use this guide to stop a run that is under way: it was given the wrong
args, or nobody needs it any more.

## Cancel it

Find the run and cancel it:

```bash
al workflows runs list --status running --status waiting
al workflows runs cancel <run id>
```

Or over HTTP. `by` is shown in the run's `error`:

```bash
curl -s -X POST http://localhost:8000/api/v0/workflow-runs/<run id>/cancel \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"by": "ada"}'
```

## What happens

- The run is `cancelled` at once, and so is every step under way. No new
  step begins.
- A worker that has a step learns of it the next time it says it is still
  at it, within 15 seconds, and stops. Its answer changes nothing.
- What the steps have done stays done. Cancelling undoes nothing: a letter
  sent is sent, and a call to an outside service may still go through.
- The event [`workflow.run.cancelled`](../reference/workflow-events.md)
  goes out.

## If it is refused

| Status | Why |
|---|---|
| `404` | There is no such run. Runs are kept for 30 days after they end |
| `409` | The run is over already |

## See also

- [Start a run again](rerun-workflow.md)
- [Workflow API](../reference/workflow-api.md#runs)
