## Error codes

A node answers a command with a JSON-RPC `result` or an `error` with `code` and `message`:

| Code | Meaning | Command's HTTP answer |
|---|---|---|
| `-32601` | The node does not implement the method | 502 |
| `-32602` | Invalid params | 502 |
| `-32010` | **Held** for confirmation at the node | 409 |
| `-32011` | **Denied** by the node's policy | 409 |
| `-32012` | The local daemon refused or failed | 502 |

## Node policy

Each node decides what Command may do, in `/etc/agentux/node-policy.yaml`: every method is `allow`, `confirm` or `deny`.

```yaml
# /etc/agentux/node-policy.yaml
commands:
  run.start: confirm
  preferences.set: deny
  limits.clear: allow
```

Methods the file does not name keep their default.

| Method | Default |
|---|---|
| `run.snapshot`, `harness.list`, `harness.test` | `allow` |
| `run.cancel`, `run.pause`, `run.resume`, `request.resolve`, `bus.post`, `limits.clear` | `allow` |
| `run.start`, `preferences.set` | `confirm` |
| anything else | `deny` |

## Held commands

A `confirm` command answers `-32010` at once and emits `command.denied` with `reason: awaiting_local_confirmation`. Someone at the node accepts or rejects it (the cockpit's Remote control, or `aux node confirm|reject`); the node then emits `command.completed` under the original `commandId`. Command never sees the answer as a synchronous result.

There is no method that runs a shell command, and none that carries credentials: API keys stay in each node's secret store.
