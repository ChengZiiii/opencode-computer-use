## MODIFIED Requirements

### Requirement: Single in-flight driver call

The plugin SHALL serialize complete admitted computer-tool operations across all owners: while one operation is in flight, a concurrent operation waits for at most 30 seconds before returning a queue timeout without dispatch. The protected operation SHALL cover target resolution, snapshot validation, backend action and optional post-action capture so their individual backend requests cannot interleave with another owner's operation or lifecycle cleanup. Cancelled queued operations SHALL fail without dispatch. Hard-blocked input SHALL remain refused before approval; approval prompts SHALL NOT hold the shared desktop-operation slot. After approval and again at admission, the call's execution SHALL be checked for cancellation or termination, including executions that never dispatched a backend call; a late approval for an ended execution SHALL NOT dispatch or create a lifecycle. Target/snapshot conditions SHALL be revalidated after admission before dispatch. Operations and cleanup SHALL use FIFO ordering with duplicate cleanup coalesced per owner/execution, so duplicate terminal events cannot starve sibling work. Serialization SHALL NOT be described as independent physical desktop isolation.

#### Scenario: Concurrent calls do not interleave

- **WHEN** two tool calls race while one driver action is in flight
- **THEN** the second waits for the first to settle (up to a bound) and both observe a consistent sticky target

#### Scenario: Compound operations cannot interleave

- **WHEN** A resolves a window and performs an action with post-action capture while B submits another operation
- **THEN** B's backend calls occur only after A's complete admitted operation settles, and A's capture remains attached to A's target

#### Scenario: Waiting does not dispatch after cancellation or expiry

- **WHEN** a queued operation is cancelled or waits beyond 30 seconds
- **THEN** it returns a cancellation or queue-timeout error and is removed without dispatching later

#### Scenario: Permission wait does not block unrelated desktop work

- **WHEN** A is awaiting a permission decision while B has permission to operate
- **THEN** A does not hold the shared operation slot, and A's target and snapshot are revalidated before any later authorized dispatch

#### Scenario: Approval cannot revive an interrupted unused execution

- **WHEN** an execution awaiting its first launch_app or foreground focus approval is interrupted before any backend dispatch and its approval later succeeds
- **THEN** the operation is rejected without desktop dispatch or lifecycle creation, even though it needs no prior target or snapshot

#### Scenario: Duplicate cleanup cannot starve sibling operations

- **WHEN** A's terminal event repeats while B is already queued
- **THEN** A has at most one pending cleanup per execution and repeated events do not move it ahead of B in FIFO order

## ADDED Requirements

### Requirement: Addressing state is local to the calling host session

Sticky targets, snapshot identities and element tokens, zoom mappings, screenshot deduplication and restart/cleanup disclosures SHALL be scoped to the calling host session. A host session SHALL NOT inherit another session's target, satisfy its element reference from another owner's capture, or omit its first screenshot because another owner already saw it. Lifecycle cleanup SHALL invalidate only the affected owner's state; a shared backend restart SHALL invalidate all owners. Inputs after owned cleanup SHALL fail until the same owner captures or explicitly focuses an allowed target again. The operating instructions SHALL state that the real desktop and applications remain shared and concurrent workflows can still change the same window between operations.

#### Scenario: A new owner cannot use another owner's target

- **WHEN** A captured a target and B sends input without its own capture or explicit focus
- **THEN** B is refused for lacking its own target and no input is dispatched using A's target

#### Scenario: Element references and screenshot dedup do not cross owners

- **WHEN** A captured a window and B later captures that same window
- **THEN** B receives its own initial screenshot and addressing state, and an element token available only to A cannot authorize B's input

#### Scenario: Owned cleanup requires fresh grounding

- **WHEN** A's execution ended and its owned lifecycle was cleaned while B remains active
- **THEN** A must capture or explicitly focus before input, B's plugin-side state is not cleared, and instructions still warn that the physical application may have changed
