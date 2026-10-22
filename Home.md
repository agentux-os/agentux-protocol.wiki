**AUXP** (AgentUX Protocol) is the contract between **AgentUX Command** and **AgentUX nodes**: how a node introduces itself, reports what it is doing, and receives commands — without Command ever touching the node's socket, database, credentials or worktrees.

This repository holds the contract as **JSON Schemas and fixtures**; the [README](https://github.com/agentux-os/agentux-protocol#readme) is the normative text. It also holds **`auxp`**, the contract for Rust (methods, message checks, error codes, policy defaults, enrollment formats, provision files), tested against the schemas and fixtures and used by both agentux-core's gateway and agentux-command. This wiki explains it and tracks what is implemented.

| | |
|---|---|
| [[How AUXP Works\|How-AUXP-Works]] | Roles, transport, identity, the node lifecycle, reliability |
| [[Messages]] | Every command and event, with examples |
| [[Errors and Policy\|Errors-and-Policy]] | Error codes, the node policy, held commands |
| [[Implementation Status\|Implementation-Status]] | What the gateway (agentux-core) and Command (agentux-command) do today |
| [[Changing the Protocol\|Changing-the-Protocol]] | Versioning rules, schemas, fixtures, the check |

Implementations: the node side is `agentux-gateway` in [agentux-core](https://github.com/agentux-os/agentux-core/wiki/Node-Gateway); the server side is [agentux-command](https://github.com/agentux-os/agentux-command/wiki).
