# How to start a workflow run again

Use this guide when a run failed or was cancelled, the cause is gone, and
you want the same work done.

## Before you start

Read why it ended:

```bash
al workflows runs get <run id>
```

Starting it again helps when the trouble was outside: a service was down, a
worker died, an event came too late. It does not help when the args are
wrong or the file is: the new run fails the same way. Fix the file first, or
start a run with other args.

Look at the steps that were done. The new run does all of them again, from
the first. If one sent a letter or called an outside service, that is done
twice.

If the error says "it is not known whether the step was done", the worker
fell silent in the middle of it. Check in the other system before you go on.

## Start it again

```bash
al workflows runs again <run id>
```

Or over HTTP:

```bash
curl -s -X POST http://localhost:8000/api/v0/workflow-runs/<run id>/again \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"by": "ada"}'
```

The answer is the new run. It has an id of its own, the args of the first
one, and goes by the file as it is now. The first run stays as it was.

## With other args

```bash
al workflows run <name> --args '{"environment": "PROD"}'
```

## If it is refused

| Status | Why |
|---|---|
| `400` | The args do not fit the file as it is now |
| `404` | There is no such run, or its workflow is gone |
| `422` | The workflow has a `problem`: see `al workflows show <name>` |

## See also

- [Workers and steps](../concepts/workflow-workers.md) — what is done again
  by itself, and what is not
- [Troubleshoot workflow runs](troubleshoot-workflow-runs.md)
