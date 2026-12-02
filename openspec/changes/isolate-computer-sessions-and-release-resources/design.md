## Context

See proposal.md for motivation and the explicit dependency on released but unarchived `fix-session-ended-self-heal`. `ComputerSession` currently owns the transport and all addressing state; `call()` serializes individual requests, not the multi-request tool flow. V1/V2 tool contexts already carry sessionID into the core. `dispose()` does not prevent startup completion or later respawn. The main driver-lifecycle spec requires one driver child per host.

Reference patterns: Hermes `cua_backend.py` consistently propagates its public identity, and `tool.py` waits under the call lock before stopping a task backend. `malhashemi/opencode-codex-computer-use` separates terminal execution notification, session deletion and shared app-server disposal. Its `turn_ended` is not a cua-driver API. Forge's v2 AsyncIterable event loop (`../opencode-forge/plugin.ts`, current event subscription implementation) is a local shape reference, not a substitute for a current-host probe.

## Goals / Non-Goals

Goals: implement the observable contracts in both delta specs with injectable lifecycle/clock/transport seams; preserve safety and released recovery behavior. Non-goals: separate physical desktops, one subprocess per session, new driver installation, backend transport-timeout input replay, default idle-shutdown timers, changing permission domains, or unrelated v2 migration cleanup.

## Decisions

### D1 Shared transport owner and session-local state

Extract the physical child, initialization promise, global operation scheduler and shutdown state into one owner; represent each OpenCode session by a state handle containing private driver label, lifecycle-active flag, execution generation and its own sticky/snapshot/dedup/zoom/disclosure fields. Reuse ComputerSession state methods or delegate them through a handle instead of duplicating safety logic. Driver labels are random plugin-instance-prefixed identifiers, never raw prompts, credentials or externally supplied authority. Missing/empty caller sessionID fails desktop control closed; computer_status can still report manifest/lifecycle support without minting a control session.

Alternative one child per owner violates the current spec and still cannot isolate physical desktop input. A global mutable 'current owner' variable is also rejected: async callbacks would cross-contaminate state.

### D2 Schema-aware label propagation

Retain tools/list input schemas in the MCP integration or derive a validated per-tool capability table from that response. Inject internal `session` only for tools explicitly advertising it; do not treat additionalProperties alone as proof of lifecycle support. Both initial and revived sessions, cursor configuration where supported, and cleanup use the exact owner label. A tool lacking this field is still serialized and gets only plugin-side owner state. Do not permit model arguments to override owner identity.

Preserve one retry on an explicit session_ended refusal; authorization_revoked/suspended are never healed. A shared crash invalidates all state handles and marks disclosure per handle. No input of unknown transport outcome is replayed.

### D3 Complete-operation scheduling without holding permission prompts

Resolve ownership and perform existing hard-block checks, then obtain permissions outside the global operation slot. Queue the authorized operation with a 30-second admission timeout and cancellation. Once admitted, recheck owner generation, target and snapshot before building backend requests. Run resolution, input and capture_after under that slot. Internal MCP requests within an admitted operation must not recursively acquire the same scheduler. Serialize lifecycle end requests through the same scheduler to avoid closing an active operation.

Register an execution ticket before permission waiting, independently of dirty/backend state. Terminal events synchronously tombstone that execution even if it has never dispatched, so a late approval cannot admit launch_app, focus_app, or any other operation. Recheck the ticket after approval and again inside admission. An already dispatched input is not replayed or killed mid-delivery merely because an interrupt arrives. Existing per-request timeouts bound completion. Use FIFO scheduling for admitted operations and cleanup, coalescing duplicate cleanup for each owner/execution; repeated terminal events cannot move cleanup ahead of waiting sibling work.

### D4 Per-execution cleanup with correlation

Subscribe to v2 execution succeeded/failed/interrupted and session.deleted; v1 uses its native supported event hook. Normalize envelopes at the adapter boundary. Do not use v2 session.idle. Separate (a) execution tickets and terminal tombstones registered before approval, (b) the execution that currently owns an admitted backend lifecycle, and (c) a cleanup epoch/barrier for that lifecycle. Only admission can change the active backend execution; observing a newer queued ticket cannot overwrite it or cancel its pending cleanup.

When A1 terminates while B holds the slot, immediately tombstone A1 and close A1 to further state access (without mutating state still used by an in-flight operation). If A1 owns dirty lifecycle state, enqueue one FIFO cleanup barrier for that exact lifecycle epoch. A2 cannot start or inherit A1's state until that barrier completes. If A2 is admitted before A1's delayed terminal event, the A1-to-A2 transition itself first ends/invalidate A1 under the slot; A2 starts only after that cleanup, with a new epoch and fresh state. A later A1 event then finds its epoch already retired and cannot clean A2. Cleanup rechecks active backend epoch, not the latest observed/queued execution ticket. Duplicate events coalesce. Failed end marks the old epoch unusable and is diagnosed; new owned work must explicitly start a lifecycle and clear state, never inherit the failed epoch. Keep transport alive throughout. Deletion additionally tombstones that owner against stale queued callbacks and removes local state. Retain terminal tickets until all referencing approval/queue continuations settle; eviction must never turn a stale approval into a new execution.

Implementation prerequisite: deterministic current-host probes must establish correlation between tool context and terminal events, including failures, interruptions and delayed delivery. Do not invent matching from whichever owner is active. If required host correlation/subscription is unavailable, emit an explicit reduced-support diagnostic and retain unload/deletion cleanup where reliably identifiable; do not claim turn cleanup works. If successful correlation requires changing the behavioral contract, stop and amend the proposal rather than silently weaken it.

Driver prerequisite: independently verify two named sessions on one lease, end A while B remains usable, and revive A. This was already demonstrated for named versus implicit behavior, but sibling isolation must be measured. Failure to meet the owned-cleanup contract blocks implementation acceptance; do not fall back to ending the whole shared connection.

#### Measured v2 correlation contract (2026-12-02 prerequisite probe)

OpenCode 2.4.2 tool context has sessionID/messageID/id/agent/progress/codemode/signal, not executionID. The Code Mode inner call id does not match outer tool events. Correlate `(sessionID,messageID)` with `session.step.started.data.assistantMessageID` inside the per-session ordered durable `execution.started` through terminal span; use the started event identity/sequence as execution identity. Multiple step message IDs within that span share one execution. Register pending message tickets before permission and await bounded exact correlation when tools arrive before the event stream. Interrupted old message IDs stay bound to their retired span even if the tool returns after a newer execution begins.

Subscribe before exposing control tools and process the full durable session sequence rather than filtering out intermediate sequence numbers. Event subscription has no cursor/replay and late subscribers see no history. Missing spans, unaccounted sequence gaps, malformed ownership or stream disconnection must mark correlation reduced and reject guessed cleanup; never bind a pending call to the newest observed execution. Existing safe deletion/unload cleanup remains available. Each tool has its own AbortSignal; it aborts on interruption but remains un-aborted on success/failure, so it is a cancellation aid, not an execution identity. Evidence: `../archive/2026-12-02-cu-session-lifecycle/host-probe/evidence/{summary.json,probe-events.jsonl}`. This records observed field realities without changing the approved ownership/terminal-cleanup contract.

### D5 Final bounded close

Use OPEN/CLOSING/CLOSED ownership with a shared close promise and a single 10-second overall deadline. Mark CLOSING before awaiting anything, reject queued/new work, abort event subscription and retries, and retain a reference to any starting child so it can always be killed. Initialization continuation checks closing before publishing readiness. Drain or time-bound admitted work, request named cleanup for known active labels while time remains, then terminate the physical child. Do not multiply the deadline by owner count. Return/await this promise from both host cleanup adapters. A late exit or stream error after closing cannot start retries or new children.

### D6 Compatibility and dependency reconciliation

Keep current tool names/action schema and v1/v2 permission behavior. Update shared cores and thin adapters rather than fork implementations. The new driver delta uses ADDED requirements, leaving the pending self-heal MODIFIED block untouched. The computer-use MODIFIED serialization block retains its existing scenario title and text verbatim and adds stronger cases. Before eventual archive, explicitly reconcile self-heal first or verify merged results preserve its full scenarios; no archive is authorized now.

## Risks / Trade-offs

- Shared application changes can stale another owner's snapshot → preserve backend stale-token refusals, recommend recapture, and never advertise OS isolation.
- Driver tools differ across platforms in session schemas → test strict schemas and report unsupported mandatory contracts, never weaken the readiness gate.
- Turn cleanup means next-turn input needs grounding → document this intentional safety behavior and test next-turn capture/restart.
- Permission waits and cancellation can race cleanup → revalidate owner generation after approval and inside admission.
- Current host may lack reliable execution correlation → prerequisite probe and explicit support diagnostic; no guessed destructive cleanup.

## Migration Plan

No global config migration. Implement only after this change is approved, run the local sandbox gate, and rebuild the bundled distribution. Publication/install/cache operations need their own authorization and phase rules; user acceptance remains separate. Rollback is installation of the previous published package, not deletion of live caches. Do not auto-install or restart the user's host.
