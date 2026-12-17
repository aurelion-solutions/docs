# Write your first workflow

## What you will build

A workflow of three steps that greets someone, and says one thing to a
person with a name and another to one without. You will start it, see where
it went, and read what each step answered.

## Before you start

1. `backplane` and `worker` are running, with Postgres and RabbitMQ.
   `make run-all` in `aurelion-backplane` starts them.
2. The `al` CLI is installed and signed in: `al auth login http://localhost:8000`.
3. You can write to the cartridges folder the backplane reads.

## Step 1 — Write the file

Create `<cartridges-root>/clients/acme/platform/workflows/hello.greet.yaml`.
What stands under `clients/` is one customer's own, here of a customer named
`acme`:

```yaml
workflow:
  name: hello.greet
  version: 1
  schema_version: 1

  args:
    type: object
    required: [subject]
    properties:
      subject: { type: string }

  steps:
    - name: look
      engine: noop
      action: constant
      args: { value: { subject: "${args.subject}" } }
      next:
        - greet: { if: "${steps.look.result.value.subject}" }
        - ask: else

    - name: greet
      engine: noop
      action: echo
      args: { message: "hello ${args.subject}" }

    - name: ask
      engine: noop
      action: echo
      args: { message: "who is there?" }
```

- `args` says what a run must be given.
- `look` calls the action `noop.constant`, which answers what it was given.
- `next` leads on. `greet` is taken when the subject is not empty, `ask`
  otherwise.

## Step 2 — See that it reads

The backplane looks for changes every few seconds. No restart is needed.

```bash
al workflows show hello.greet
```

```
name:       hello.greet
version:    v1
cartridge:  acme.platform
file:       clients/acme/platform/workflows/hello.greet.yaml
products:
steps:
  look  noop.constant  -> greet (if ${steps.look.result.value.subject}), ask (else)
  greet  noop.echo
  ask  noop.echo
```

If there is a mistake in the file, a line `problem:` says which. Fix it and
run the command again.

## Step 3 — Start a run

```bash
al workflows run hello.greet --args '{"subject": "world"}'
```

```
id:          7f1c0b6a-9b7a-4e0d-a1d5-2b8a4f3c1f10
workflow:    hello.greet
version:     v1
status:      running
trigger:     manual
...
```

## Step 4 — See how it went

Use the `id` from the step before:

```bash
al workflows runs get <run id>
```

The run is `completed`. `look` and `greet` are `completed` and `ask` is
`skipped`: no way led to it.

`--format json` shows what each step answered. Under `greet` you will find
`"result": {"message": "hello world"}`.

## Step 5 — Go the other way

```bash
al workflows run hello.greet --args '{"subject": ""}'
```

Now `greet` is `skipped` and `ask` is `completed`.

Try it without the arg too. The run does not start, and the answer says
that `subject` is missing:

```bash
al workflows run hello.greet
```

## Step 6 — Let it start by itself

Add a schedule under `schema_version`, and raise `version` to `2`:

```yaml
  triggers:
    - type: schedule
      every: 1m
      args: { subject: "every minute" }
```

Wait two minutes and list the runs:

```bash
al workflows runs list --workflow hello.greet
```

The new ones are of `v2`. Delete the file when you are done, so it does not
run on.

## Where to go next

- [Workflow file](../reference/workflow-yaml.md) — everything a file can say
- [Workflow actions](../reference/workflow-actions.md) — what a step can call
- [Wait for an external event](../guides/wait-for-external-event.md)
- [Workflows](../concepts/workflow-engine.md) — how it works
