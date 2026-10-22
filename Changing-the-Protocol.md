## Versioning

- The contract is **v1**. Adding optional fields, methods or events stays in v1.
- Removing a field or changing what one means needs a new major version (`schemas/v2`).
- Capabilities in `node.hello` let either side skip what the other does not support; nodes answer `-32601` to methods they do not have.

## Making a change

1. Edit the schema in `schemas/v1/` and add or update a fixture in `fixtures/v1/` that uses it.
2. Follow it in the `auxp` crate (`crates/auxp`): the method lists and required params in `methods.rs`, the checks in `message.rs`, and the rest where it belongs. Its tests compare it with the schema and run every fixture, so a schema change the crate does not follow fails.
3. Run both checks:
   ```sh
   node scripts/validate-fixtures.mjs
   cargo test
   ```
4. Update the README — it is the normative text — and the [[Implementation Status|Implementation-Status]] page.
5. Open a pull request here first. Once it is merged, move agentux-core and agentux-command to the new commit (`auxp = { git = …, rev = … }` in each `Cargo.toml`) and implement the change there. agentux-command's end-to-end test runs the real gateway against the real server, so a change one side makes and the other does not fails its CI.

CI runs both checks on every pull request.

## Rules for new methods

- Commands must be idempotent by `commandId` and safe to retry.
- Nothing may carry provider credentials, environment variables or a shell command.
- Every new command gets a default in the node policy; anything that changes what a node runs or how its agents behave defaults to `confirm`.
