## Who owns what

```
AgentUX Command   organizations, missions, placement, governance, fleet telemetry
        ▲ │  AUXP over TLS (the node dials out)
        │ ▼
AgentUX Node      agentuxd, worktrees, ACP sessions, local approvals, technical runs
```

Command is authoritative for the organization's mission; the node is authoritative for technical execution. The Office UI only projects both.

## Transport

- **JSON-RPC 2.0** messages. Objects use `camelCase`, enum values `snake_case`.
- The node **opens** the connection — a WebSocket to `wss://<command>/v1/protocol/connect?nodeId=<id>` with `Authorization: Bearer <node credential>`. Nodes need no open port.
- **Commands** are requests from Command, answered by the node on that socket.
- **Events** are notifications from the node, over the socket or `POST /v1/protocol/messages`; Command accepts both.
- The node never exposes agentuxd's Unix socket to the network.

## Identity and correlation

Every message that reports or changes state carries `protocolVersion`, `organizationId`, `nodeId`, `messageId`, `occurredAt`. Run messages add `missionId`, `runId`, `sessionId`. Commands carry an idempotency key, `commandId`, and the issuing server's `commandInstanceId`. Events carry a monotonic `sequence` per node.

## Node lifecycle

1. The node connects (TLS, outbound).
2. `node.hello`: identity, protocol versions, capabilities. Command answers with the accepted version and its `instanceId`.
3. `node.heartbeat` at an interval: liveness, capacity, active and waiting runs.
4. Events as things happen.
5. On reconnect, `node.resume` with the last acknowledged sequence (specified, not implemented yet).

## Reliability

- Commands are idempotent by `commandId`; a repeated command returns the original answer.
- Events are at-least-once: deduplicate by `eventId`, order by `(nodeId, sequence)`.
- A node keeps running an accepted run if Command goes away, and buffers events.
- A timeout never means a run failed; only `run.completed`, `run.failed` or `run.cancelled` end a run.

## Security

- TLS for remote connections. Node credentials are scoped and rotatable, and bound to one Command instance.
- No message carries provider credentials, environment variables or shell commands.
- Command authorizes the operator; the node checks its own policy before doing anything.
