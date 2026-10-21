What exists today on each side. The specification is ahead of the code in a few places; this page says where.

## Node (agentux-gateway, agentux-core)

| | Status |
|---|---|
| `node.hello`, `node.heartbeat` | ✅ over HTTPS POST; heartbeat every 30 s |
| `node.resume` | ❌ — events are buffered in a local outbox and retried in order instead |
| Command connection (WebSocket) | ✅ reconnects with backoff; checks the Command instance |
| `run.start`, `run.cancel`, `run.snapshot`, `request.resolve`, `bus.post` | ✅ |
| `harness.list`, `harness.test`, `limits.clear`, `preferences.set` | ✅ |
| `run.pause`, `run.resume` | ❌ answers `-32601` |
| Node policy, held commands | ✅ |
| Events: `run.updated`, `run.completed`, `run.failed`, `approval.requested`, `harness.status`, `harness.limits_changed`, `command.denied`, `command.completed` | ✅ |
| Events: `node.status_changed`, `run.accepted`, `run.started`, `session.event`, `gate.completed`, `artifact.available`, `node.alert`, `run.cancelled` | ❌ not emitted yet |

## Command (agentux-command)

| | Status |
|---|---|
| `POST /v1/protocol/messages` | ✅ dedup per node sequence |
| `GET /v1/protocol/connect` | ✅ one connection per node |
| `POST /v1/nodes/{id}/commands` | ✅ with idempotency by `commandId`, 150 s timeout |
| Enrollment, instance pinning, approval, revocation | ✅ |
| Node registry | ⚠️ in memory; rebuilt from the nodes after a restart |
| Operator authentication | ⚠️ demo tokens only ([agentux-command#13](https://github.com/agentux-os/agentux-command/issues/13)) |
| Events over the WebSocket | ❌ nodes POST them |
