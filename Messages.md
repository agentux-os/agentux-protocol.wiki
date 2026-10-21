The schema is [`schemas/v1/messages.schema.json`](https://github.com/agentux-os/agentux-protocol/blob/main/schemas/v1/messages.schema.json); representative messages are in [`fixtures/v1/messages.json`](https://github.com/agentux-os/agentux-protocol/blob/main/fixtures/v1/messages.json).

## Node → Command

| Method | Purpose |
|---|---|
| `node.hello` | Authenticate and negotiate: identity, versions, capabilities |
| `node.heartbeat` | Liveness and capacity |
| `node.resume` | Ask for missed events after a reconnect |

## Commands (Command → node)

| Method | Purpose |
|---|---|
| `run.start` | Start a run: `repository` (git URL; the node uses its clone or clones into `~/src`), `prompt`, optional `title`, `roles`, `agents` (role → harness), `models` (role → model), `budget.maxUsd` |
| `run.cancel` | Cancel a run |
| `run.pause`, `run.resume` | Pause at the next safe point; resume |
| `run.snapshot` | The node's current runs and state |
| `request.resolve` | Answer an approval or an agent's question |
| `bus.post` | A human message into a run's agent bus |
| `harness.list` | The node's agent CLIs: installed, signed in, version, spend, plan usage, limits |
| `harness.test` | Send one agent a short test prompt |
| `limits.clear` | An operator lifted a usage limit |
| `preferences.set` | Replace the node's agent preferences |

A command never carries credentials.

## Events (node → Command)

| Event | Meaning |
|---|---|
| `node.status_changed` | Online, offline, draining, error |
| `run.accepted`, `run.started` | The node accepted a run; its worktree exists |
| `run.updated` | Step, cost or activity changed |
| `session.event` | A normalized session event |
| `approval.requested` | A human decision is needed |
| `gate.completed` | Checks finished |
| `run.completed`, `run.failed` | The run ended |
| `artifact.available` | A log, diff, plan or report is available |
| `node.alert` | A safety, capacity or process issue |
| `harness.status` | The agent CLIs changed (same shape as `harness.list`) |
| `harness.limits_changed` | The usage limits in force |
| `command.denied` | The policy refused a command or holds it (`reason`: `denied_by_policy`, `awaiting_local_confirmation`) |
| `command.completed` | A held command was confirmed and ran, or was rejected: `commandId`, `method`, `ok`, `result`/`error`, `confirmedBy` |

## Office

The Office projection (`schemas/v1/office-projection.schema.json`) and approval resolution (`approval-resolution.schema.json`) are the contract between Command and the Office web app. Approval idempotency is scoped by `(organizationId, approvalId, idempotencyKey)`.
