## Versioning

- The contract is **v1**. Adding optional fields, methods or events stays in v1.
- Removing a field or changing what one means needs a new major version (`schemas/v2`).
- Capabilities in `node.hello` let either side skip what the other does not support; nodes answer `-32601` to methods they do not have.

## Making a change

1. Edit the schema in `schemas/v1/` and add or update a fixture in `fixtures/v1/` that uses it.
2. Run the dependency-free check:
   ```sh
   node scripts/validate-fixtures.mjs
   ```
3. Update the README — it is the normative text — and the [[Implementation Status|Implementation-Status]] page.
4. Open a pull request here first, then implement it in agentux-core (the gateway) and agentux-command, linking the protocol change.

The repository has no CI yet: run the check before you push.

## Rules for new methods

- Commands must be idempotent by `commandId` and safe to retry.
- Nothing may carry provider credentials, environment variables or a shell command.
- Every new command gets a default in the node policy; anything that changes what a node runs or how its agents behave defaults to `confirm`.
