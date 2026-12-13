# Testing Strategy

## 1. Test tiers

| Tier | Environment | Network/API | Device writes | Purpose |
|---|---|---:|---:|---|
| T0 | Host-only mocks | No | No | State machine and event logic |
| T1 | Host integration | Local test server only | No | Relay protocol and failure handling |
| T2 | Device observation | Restricted/local only | No | Button/audio discovery and service behavior |
| T3 | Device integration | Yes, explicitly authorized | Only if separately approved | Validate end-to-end behavior |
| T4 | Paid voice session | Yes, explicitly authorized | Not inherently required | Confirm real provider interaction and billing |

The default test suite must remain T0/T1 and must not make external requests or incur charges.

## 2. Offline test cases

- Button press and release normalization.
- Debounce and long-press handling.
- Duplicate event suppression.
- Valid and invalid state transitions.
- Authorization denied, unavailable, expired, or malformed.
- Relay timeout and network disconnect.
- Session cancellation during connection setup.
- Session termination while audio is active.
- Cleanup idempotency.
- Process termination during each state.
- Quota exhausted and spending ceiling reached.

Use synthetic button events and generated/synthetic audio. Do not include real conversation recordings in fixtures.

## 3. Device test evidence

For each device test, record:

- Test ID and date.
- Sanitized hardware and OS/build inventory.
- Test tier and explicit approval reference (do not publish private approval messages).
- Preconditions and exact steps.
- Expected and observed results.
- Whether any network or paid API call occurred.
- Sanitized logs and artifact hashes.
- Known limitations and deviations.

## 4. Paid API test gate

A paid API test requires a separate explicit approval that states the maximum number of sessions, maximum duration, and maximum spend. The relay must enforce the approved limits. A test must verify that the session has ended and that the authorization/usage configuration has returned to its intended safe state.

## 5. Reporting results

Use the evidence labels from the README. Do not convert a single-device observation into a general compatibility claim. Publish negative results and unresolved limitations where they affect reproducibility or safety.
