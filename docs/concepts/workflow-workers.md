# Workers and Steps

A [workflow](workflow-engine.md) step that calls an action is put in line.
A worker takes it, does it and answers. This page explains how that stays
right when workers come, go and die.

## Who may take a step

Every action has an owner: the backplane or a product. A step goes only to
a worker of the action's owner.

A step may also ask for a label, `worker: site=fra-1`. Then only a worker
with that label takes it. A step that asks for none goes to any worker of
the owner. The backplane's worker gets its labels from
`AURELION_WORKER_TAGS`; a product's worker says its own when it asks for
work.

Steps are handed out oldest first. A step goes to one worker, however many
ask at once.

## How long a step has

A step has a `timeout`, an hour when the file does not say. It counts from
the moment the step begins, so the time spent waiting for a worker is in
it. A step nobody took in time fails, and the error says whether a worker
that could take it was online.

## When a worker falls silent

A worker says every 15 seconds that it is still at a step. When it has said
nothing for a minute, the step is taken from it. What happens next depends
on the action:

| The action is | Then |
|---|---|
| repeatable | The step is handed out again, as a new `attempt` |
| not repeatable | The step fails: it is not known whether it was done |

If the first worker answers after all, its answer is refused: the attempt
it names is not the one under way.

An action that fails is not tried again. The step has failed.

## Repeatable actions

An action is repeatable when doing it twice leaves what doing it once
would.

- Setting a label is repeatable. The second time it is already there.
- Writing a letter is not. Done twice, it is two letters.
- Calling an outside service is not. Nobody knows what the service does.

The one who writes the action says which it is. Say repeatable only when it
is true: a step with a repeatable action may run twice, and a worker that
was only slow may still be doing the first.

There are three usual ways to make an action repeatable:

- **Insert or leave alone.** A row with a natural key is not added twice.
- **Update to a state.** Set a thing to what it should be; do not add to it.
- **Compare first.** Write only what differs from what is there.

Most of the backplane's actions write through the transaction their answer
is kept in. What such an action wrote in the database and its answer are
kept together or not at all.

## See also

- [Workflow actions](../reference/workflow-actions.md) — which are
  repeatable
- [Work of a product's worker](../reference/workflow-api.md#work-of-a-products-worker)
- [Troubleshoot workflow runs](../guides/troubleshoot-workflow-runs.md)
