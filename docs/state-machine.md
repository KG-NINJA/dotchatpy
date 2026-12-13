# Voice Session State Machine

## 1. States

| State | Meaning | Paid session permitted? |
|---|---|---:|
| `BOOT` | Process and local dependencies are initializing. | No |
| `READY` | Waiting for an explicit Action-button event. | No |
| `CONNECTING` | Requesting authorization and establishing a session. | Only after relay approval |
| `ACTIVE` | Authorized audio session is in progress. | Yes, within server limits |
| `STOPPING` | Capture/playback are stopped and session cleanup is underway. | No new usage |
| `ERROR_RECOVERY` | Recoverable failure is being handled. | No |
| `SHUTDOWN` | Process is terminating. | No |

## 2. Allowed transitions

```text
BOOT -> READY
BOOT -> ERROR_RECOVERY
READY -> CONNECTING        (valid button press)
CONNECTING -> ACTIVE       (session established)
CONNECTING -> STOPPING     (cancel or timeout)
CONNECTING -> ERROR_RECOVERY (authorization or connection failure)
ACTIVE -> STOPPING         (button press, timeout, disconnect, or error)
STOPPING -> READY          (cleanup completed)
STOPPING -> ERROR_RECOVERY (cleanup incomplete)
ERROR_RECOVERY -> READY    (safe recovery completed)
ERROR_RECOVERY -> SHUTDOWN (recovery cannot establish a safe state)
ANY -> SHUTDOWN            (controlled process termination)
```

No transition from `BOOT` or `READY` may directly create an upstream paid session without passing through relay authorization.

## 3. Button semantics

- In `READY`, a debounced valid press requests a session.
- In `CONNECTING`, a press cancels the pending request where cancellation is supported.
- In `ACTIVE`, a press requests immediate termination.
- In `STOPPING`, additional presses are ignored or recorded as a bounded diagnostic event; they must not start another session.
- In `ERROR_RECOVERY`, button behavior must not bypass recovery or policy checks.

The debounce interval and event source are implementation-specific and must be measured on the target build.

## 4. Timeouts and limits

The relay is authoritative for maximum session duration, daily quota, and spending ceiling. The client may apply shorter local safety timeouts but must not be the only enforcement point.

Required timeout classes:

- Button-event debounce.
- Relay authorization timeout.
- Upstream connection timeout.
- Audio transport inactivity timeout, if supported by the protocol.
- Maximum session duration.
- Cleanup deadline.

Exact values are configuration decisions and must be documented with rationale and tests. Do not invent defaults that imply verified production behavior.

## 5. Invariants

1. At most one session may be connecting or active per device.
2. Audio capture is enabled only in `ACTIVE`.
3. `STOPPING`, `ERROR_RECOVERY`, and `SHUTDOWN` do not initiate new sessions.
4. A session is considered active only after successful establishment is confirmed.
5. Every termination path attempts to stop capture, stop playback, close transport, revoke/expire session material, and release resources.
6. Failure to confirm cleanup must not silently return the client to `READY` as if cleanup succeeded.
7. The relay independently expires sessions when the client disappears.

## 6. Required tests

- One press in `READY` creates at most one authorization request.
- Repeated/held button events do not create duplicate sessions.
- A second press in `CONNECTING` cancels or safely abandons the request.
- A second press in `ACTIVE` initiates cleanup.
- Network loss in `ACTIVE` stops local capture and eventually expires the relay session.
- A stale or denied authorization never enters `ACTIVE`.
- Cleanup failure enters `ERROR_RECOVERY` rather than falsely reporting `READY`.
- Reboot during an active session does not leave an indefinitely billable upstream session.
