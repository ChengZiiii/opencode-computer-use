## ADDED Requirements

### Requirement: Driver lifecycle identity belongs to the calling host session

The plugin SHALL associate each computer-tool caller's host session with a distinct plugin-owned public driver session label, without exposing credentials or user prompts in that label. All backend calls whose advertised input schema supports `session`, including start, recovery and end, SHALL address that owner's label consistently. Tools whose schema does not support `session` SHALL receive no injected session field. The plugin SHALL retain at most one shared driver subprocess per host process. It SHALL NOT accept a model-supplied driver label as authority to access another owner's resources. A call lacking a usable host session identity SHALL fail closed without desktop dispatch rather than reuse another owner's state; status diagnostics SHALL remain available without creating an anonymous desktop-control session.

#### Scenario: Named operations and recovery use the same owner

- **WHEN** owner A's session-aware backend call is refused with `session_ended`
- **THEN** the existing bounded recovery reopens A's exact driver label and retries that call once, invalidates addressing and discloses re-attachment only for A, and never clears B's state or reports A's re-attachment to B

#### Scenario: Strict non-session tool schemas are respected

- **WHEN** an operation uses a backend tool whose advertised input schema does not accept `session`
- **THEN** its arguments contain no injected session field and its plugin-side state still belongs only to the calling host session

#### Scenario: Missing caller identity does not borrow another target

- **WHEN** a computer operation has no usable host session identity
- **THEN** it returns a named identity error without desktop dispatch or reuse of another owner's state, while status diagnostics remain callable

### Requirement: Execution completion cleans only its owned lifecycle resources

On a supported host's terminal execution signal, the plugin SHALL clean lifecycle resources only for the identified owner and execution that actually used computer control, after its admitted in-flight operation settles. Completion, failure and interruption SHALL all cause this cleanup. It SHALL request bounded backend cleanup for that owned public label, invalidate that owner's target and addressing state, and retain the shared subprocess. Subsequent admitted work SHALL lazily start that owner's lifecycle again and require fresh capture or explicit focus before input. Duplicate terminal signals SHALL be idempotent; a late signal SHALL NOT clear a newer execution's state. Every reliably identified terminal execution SHALL be marked ended even if it only has pending approval and has never used the backend; its late approvals and undispatched work SHALL be rejected. No tool use SHALL mean no new driver spawn merely to clean up. Unknown event ownership SHALL NOT cause cleanup of any other owner.

V2 SHALL consume supported execution-terminal events rather than depend on deprecated `session.idle`; V1 SHALL use its supported native terminal signal with its delivery ordering verified. Missing lifecycle-event support SHALL be reported as reduced automatic cleanup support, without breaking other registrations or claiming successful automatic cleanup. Session deletion SHALL clean and remove only the matching owner, reject stale queued work for that deleted owner, and retain the shared process for other owners. A backend cleanup failure SHALL NOT be reported as success and SHALL NOT authorize killing a subprocess serving other owners.

#### Scenario: Execution completion leaves the shared backend reusable

- **WHEN** execution A1 used computer control and then succeeds
- **THEN** A1's owned backend lifecycle is ended after its in-flight operation, its references are invalidated, the shared child remains alive, and later execution A2 starts a fresh lifecycle before operation

#### Scenario: Failure and interruption clean up too

- **WHEN** an execution that used computer control fails or is interrupted
- **THEN** its queued undispatched work is rejected and its owned lifecycle receives cleanup after any in-flight operation settles, without replaying input of unknown outcome

#### Scenario: A queued next execution cannot bypass pending cleanup

- **WHEN** B holds the operation slot, A1 terminates and queues cleanup, and A2 then requests admission
- **THEN** A1's cleanup is not skipped merely because A2 was observed, and A2 starts only after A1's lifecycle is cleaned and addressing state invalidated

#### Scenario: New execution admission retires an unreported old execution

- **WHEN** A2 is admitted before A1's terminal event arrives
- **THEN** A1's lifecycle is first retired and its state invalidated before A2 starts, and the subsequently late A1 event cannot close A2

#### Scenario: Late completion cannot close a newer execution

- **WHEN** execution A2 is already using computer control and a duplicate or late completion for A1 arrives
- **THEN** A2's lifecycle, target and snapshots remain unchanged

#### Scenario: Session deletion cannot affect a sibling

- **WHEN** host session A is deleted while B has admitted work
- **THEN** A's backend lifecycle and local state are removed, A's stale queued work is rejected, and B is neither ended nor killed

#### Scenario: Unused or unidentifiable completion does not allocate resources

- **WHEN** a terminal signal concerns an unused execution or lacks reliable ownership
- **THEN** no backend is spawned for cleanup and no unrelated owner is cleaned

#### Scenario: Cleanup failure is isolated and visible

- **WHEN** A's backend end request fails or times out while B owns live state
- **THEN** A's references remain invalid, diagnostics record the failed cleanup, and B's shared backend is not killed to conceal the failure

#### Scenario: Host event API drift is diagnosed

- **WHEN** the host cannot supply the required supported lifecycle subscription or correlation fields
- **THEN** automatic cleanup is reported as reduced support, unknown events do not clean arbitrary sessions, and unaffected tool and skill registration still completes

### Requirement: Closing the shared backend is bounded and final

Plugin unload SHALL atomically prevent new admission and any later spawn, stop lifecycle subscriptions, reject undispatched queued work, and close startup/in-flight work under one overall shutdown bound of 10 seconds before forcing termination of every plugin-owned child. Shutdown SHALL request backend cleanup for active owned sessions when possible within that bound; it SHALL NOT apply a fresh full shutdown allowance to each owner. Repeated unload SHALL await the same close outcome. A child whose initialization completes after closing began SHALL be terminated instead of being published as ready. Crash recovery SHALL invalidate every owner's addressing state and disclose restart to each owner's next result, without automatically replaying an input of unknown outcome.

#### Scenario: Unload during initialization cannot leak a child

- **WHEN** plugin unload begins while the MCP initialization is pending
- **THEN** the pending child is cleaned or forcibly terminated within the overall shutdown bound and no later queued call or initialization continuation spawns or retains a child

#### Scenario: Repeated unload has one bounded outcome

- **WHEN** unload is requested more than once with several owned sessions active
- **THEN** all requests await the same shutdown, cleanup is attempted before forced termination where possible, and total shutdown does not exceed the single 10-second allowance apart from scheduling overhead

#### Scenario: Shared crash invalidates every owner

- **WHEN** the shared backend crashes after A and B captured state
- **THEN** both owners lose their addressing references and each receives restart disclosure on its next result, with no automatic replay of the failed input
