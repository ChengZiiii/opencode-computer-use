## Why

0.5.1 fixes recovery of the wrong lifecycle session, but computer-use still mixes public and implicit driver sessions, shares target/snapshot state across OpenCode sessions, and only cleans up on plugin unload. Adopt Hermes-style consistent session identity and task cleanup, and the OpenCode Codex computer-use plugin's distinction between execution completion, session deletion, and shared-backend disposal.

## What Changes

- Give each OpenCode session its own target, snapshot/token, dedup, zoom, and disclosure state, mapped to a plugin-owned driver label on one shared MCP subprocess.
- Attach the correct label only to backend tools whose advertised schema accepts it; startup, recovery and cleanup use that same identity.
- Serialize complete computer tool operations, not just individual MCP requests, with bounded waiting and cancellation before dispatch.
- On successful, failed or interrupted execution, clean only the used owner/execution after its in-flight operation settles; keep the shared subprocess and lazily restart its lifecycle session on subsequent work. Delete owner state on session deletion.
- Make unload asynchronous, idempotent and bounded, including startup/in-flight races; prevent any spawn after closing begins.
- Preserve permission domains, hard blocks, credential filtering, timeout/crash behavior and the released one-retry session-ended remedy. Document that state isolation is not physical desktop isolation.

## Capabilities

### New Capabilities

None. Extend the existing capabilities rather than introducing a parallel lifecycle specification.

### Modified Capabilities

- `driver-lifecycle`: add owned driver session identity, execution/session cleanup, and bounded shared-backend shutdown contracts.
- `computer-use`: strengthen the existing serialization requirement to cover complete operations and add session-local addressing state.

## Impact

`src/session.ts`, optional injectable lifecycle/manager module, `src/tool.ts`, `plugin.ts`, lifecycle and v2 wiring tests, README/skill instructions, and rebuilt `dist/index.js`. No new runtime dependencies, driver installation, global configuration changes, or default idle-kill timer. Retain v1 registration/approval compatibility through its actual event adapter; v2 uses execution terminal events rather than deprecated idle events.

## Depends on

`fix-session-ended-self-heal` is implemented and released in 0.5.1 but remains unarchived. This change explicitly depends on its code and recovery contract. It adds lifecycle requirements without replacing that change's MODIFIED process-hygiene requirement; archive/reconciliation must preserve all four recovery scenarios and the corrected implicit-versus-explicit identity behavior. Neither this proposal nor its approval authorizes archiving the earlier change, npm publication, or Git push.
