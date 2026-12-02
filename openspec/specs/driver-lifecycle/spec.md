# driver-lifecycle Specification

## Purpose
Define how the plugin discovers, health-checks, and remediates the cua-driver backend at startup and on demand: local-only readiness probing under a hard timeout with an authoritative environment-variable override, version-floor enforcement against the driver manifest, and honest guide-mode degradation when the driver is missing or below contract.

## Requirements

### Requirement: Local-only readiness probe at host startup

At plugin startup the plugin SHALL determine backend readiness using only local operations: resolve the driver binary via an environment-variable override (authoritative even when broken), then the system PATH, then the platform's canonical installer locations; and query the driver's self-describing manifest for a runtime contract (minimum version, self-described MCP invocation, and the tool surface this integration consumes). The probe SHALL make no network requests and SHALL complete within a hard timeout, caching its result for the process.

#### Scenario: Missing binary degrades to guide mode

- **WHEN** no driver binary resolves at startup
- **THEN** the full computer-use tool surface is not registered, and the guide surface (see below) reports the exact user-run install command for the platform

#### Scenario: Override is never silently replaced

- **WHEN** the override environment variable names a binary that fails the contract
- **THEN** readiness fails with a reason naming the override, and the plugin does not fall back to another binary

### Requirement: Guide surface instead of broken tools

When the backend is not ready, the plugin SHALL register exactly one diagnostic tool (`computer_status`) that returns the readiness verdict, the failing check, and the precise remediation command the **user** must run in their own terminal (install, upgrade, or permission steps per platform). When the backend is ready, the full `computer` tool surface SHALL be registered and `computer_status` SHALL remain available for on-demand health and version reporting, folding in the driver's own single-call health report and platform permission status when the driver provides them (including, on macOS, guidance for grants that appear enabled but are stale after a driver update).

#### Scenario: Status names the user action

- **WHEN** the driver is installed but below the contract floor
- **THEN** `computer_status` reports the installed version, the required floor, and the user-run upgrade command, and does not attempt any repair itself

#### Scenario: Ready-mode status includes driver health

- **WHEN** `computer_status` runs while the driver is ready and the driver supports a health report
- **THEN** the status output includes the driver's own end-to-end health summary (version, platform, capture/accessibility capability) as reported by the driver, without plugin-side reimplementation

#### Scenario: Update information is on-demand only

- **WHEN** `computer_status` is asked for version information and the driver supports a self-update check
- **THEN** the reported update availability comes from the driver's own check only when that check reads its local cache without network activity; otherwise `computer_status` reports the manifest-declared version alone, and there is no plugin-side polling loop or plugin-initiated refresh in either case

### Requirement: Installation and upgrades are user operations

The plugin SHALL NOT execute the driver's installer, downloader, or any package manager, SHALL NOT trigger lifecycle-related network activity from inside the host process, and SHALL NOT auto-repair or auto-upgrade the backend. All install, upgrade, and permission-grant actions SHALL be presented as commands for the user to run; agent-facing tool descriptions SHALL state that the installer is not to be executed on the user's behalf.

#### Scenario: Plugin never runs the installer

- **WHEN** readiness fails for any reason, repeatedly, across sessions
- **THEN** the plugin's only outputs are diagnostic text and the user-run remediation command; no install script is ever spawned by the plugin

### Requirement: One-way version policy

The integration SHALL declare a tested-against driver range and a contract floor enforced at startup. When a newer driver has been verified, the floor and tested-against range SHALL be raised in the same change; the plugin SHALL NOT weaken or work around the contract to accommodate an older or drifted driver. A contract failure caused by upstream drift SHALL degrade to guide mode with a diagnostic report rather than partial operation.

#### Scenario: Drifted manifest degrades loudly

- **WHEN** a driver update renames or removes manifest fields the contract depends on
- **THEN** readiness fails with the specific missing field, guide mode engages, and the report invites the user to decide (upgrade driver or wait for a plugin update)

### Requirement: Host and backend stability (process hygiene)

The plugin SHALL maintain at most one driver subprocess per host process, spawned directly (no grandchild chains) and reused across calls; every call to the backend SHALL carry a hard timeout whose expiry fails that tool call without hanging the session; plugin disposal SHALL terminate the subprocess AFTER requesting the driver's own session cleanup (cursor, recording, and config hooks), best-effort with a bounded grace before kill; a mid-session backend crash SHALL fail the in-flight call with a structured error, invalidate the sticky target and snapshot bookkeeping, re-spawn lazily on the next call, and the first post-restart result SHALL state that a restart occurred; a driver refusal whose code is `session_ended` (the driver-side lifecycle session ended while the subprocess lives) SHALL self-heal within the same call — invalidate the sticky target and snapshot bookkeeping, declare the session again, and retry the same call exactly once — and the healed result SHALL state that the driver session was re-attached; a second such refusal on that retry SHALL fail the call with an error naming the code, with no further retry; any other refusal code (including authorization revocation or suspension) SHALL pass through with no re-attach and no retry; the driver's telemetry SHALL be disabled by default via environment unless the user opts in; the driver's agent-cursor visualization SHALL be off by default, configurable via plugin option. The spawned subprocess environment SHALL be a minimal whitelist (system essentials required to locate and run the driver, plus the telemetry flag) — credentials and provider keys present in the host environment SHALL NOT be passed to the driver subprocess.

#### Scenario: Slow backend cannot hang the session

- **WHEN** a backend call exceeds its hard timeout
- **THEN** the tool call returns a timeout error, the host session remains responsive, and the next call may proceed (with the sticky target invalidated if the backend was restarted)

#### Scenario: Disposal runs driver cleanup then leaves nothing behind

- **WHEN** the host shuts down and disposes the plugin
- **THEN** the driver's session cleanup is requested first (bounded grace), the subprocess is terminated, and no plugin-owned process outlives the host

#### Scenario: Host credentials never reach the driver

- **WHEN** the driver subprocess is spawned from a host process whose environment contains provider API keys
- **THEN** the subprocess environment contains only whitelisted essentials and the telemetry flag, and none of the host's credentials

#### Scenario: Disposal leaves nothing behind

- **WHEN** the host shuts down and disposes the plugin
- **THEN** the driver subprocess is terminated and no plugin-owned process outlives the host

#### Scenario: Crash recovery requires a fresh capture

- **WHEN** the backend crashes between actions
- **THEN** the next call reports the restart, prior element references and sticky target are invalid, and the tool directs the caller to capture again before input

#### Scenario: Driver-side session ended self-heals once

- **WHEN** the driver subprocess is alive but refuses a call with code `session_ended`
- **THEN** the plugin invalidates the sticky target and snapshot bookkeeping, declares the session again, retries the same call with the same arguments exactly once, and the returned result states that the driver session was re-attached

#### Scenario: A repeated session-ended refusal fails the call

- **WHEN** the retried call is refused with code `session_ended` again
- **THEN** the call fails with an error naming the code and the driver's message, no third attempt is made, and the host session remains responsive

#### Scenario: Revocation is never healed past

- **WHEN** the driver refuses a call with any code other than `session_ended` (for example `authorization_revoked`)
- **THEN** the plugin makes no session re-attach and no retry, and the refusal reaches the caller unchanged

### Requirement: VH-2: Two-state readiness parity under the V2 loader

**Requirement:** Under the V2 loader, the readiness contract of this
capability `SHALL` hold identically: the startup probe stays local-only,
network-free, hard-timeout-bounded, and process-cached; the tool surface
split (ready → `computer` + `computer_status`, not ready →
`computer_status` only) `SHALL` be reproduced through the V2 tool domain;
a runtime contract failure (version floor, required tool surface) `SHALL`
degrade to guide mode with a diagnostic report exactly as on V1; and the
never-install/never-upgrade/never-network guarantees `SHALL` apply
unchanged to the V2 path, including the minimal-environment subprocess
whitelist.

#### Scenario: Contract-floor failure degrades to guide mode on V2

- **WHEN** the driver manifest fails the contract floor on a V2 host
- **THEN** only `computer_status` registers through the V2 tool domain and
  its report matches the V1 guide-mode diagnostic (failing check + user-run
  command), with no partial operation

#### Scenario: Probe guarantees unchanged on V2

- **WHEN** `setup` runs the startup probe on a V2 host
- **THEN** no network request is made, the result is cached for the
  process, and the probe completes within the same hard timeout as V1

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
