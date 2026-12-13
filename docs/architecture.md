# System Architecture

## 1. Purpose

This document defines the proposed boundaries for a button-controlled voice terminal built from legacy smart-speaker hardware. It describes the intended architecture; it does not claim that every component or control has already been implemented.

## 2. Components

### 2.1 Device client

Responsibilities:

- Observe the supported physical Action-button event.
- Maintain the local session state machine.
- Acquire and release audio resources.
- Exchange audio with the relay only during an authorized session.
- Handle cancellation, timeout, network loss, and process shutdown.
- Run with the minimum operating-system permissions required.

The client must not contain long-lived provider API credentials. Device-specific button and audio interfaces must be discovered and documented for the exact software build; do not assume that paths, event codes, or kernel interfaces are identical across units.

### 2.2 Relay service

Responsibilities:

- Authenticate the device/client.
- Verify that a new session is permitted.
- Enforce per-session duration, daily session count, and spending limits.
- Hold provider credentials in server-side secret storage.
- Create and terminate upstream voice sessions.
- Record minimal operational telemetry without storing conversation content by default.
- Reject requests when policy state is missing, stale, or invalid.

The relay is a security boundary, not merely a transparent proxy. It must validate every session request and must not trust client-supplied usage counters.

### 2.3 Realtime voice API

The upstream service provides the voice interaction. Its authentication, session setup, audio formats, event protocol, pricing, and retention behavior must be taken from current official documentation at implementation time.

## 3. Trust boundaries

1. **Physical device boundary:** the device may be lost, modified, or inspected by another person.
2. **Device-to-relay boundary:** requests must be authenticated and protected in transit.
3. **Relay-to-provider boundary:** provider credentials must remain server-side.
4. **Operator boundary:** configuration changes and spending-limit changes require authenticated administrative control.

## 4. Data flow

### Session start

1. The button event is normalized by the device client.
2. The state machine transitions from `READY` to `CONNECTING`.
3. The client sends a minimal authenticated session request to the relay.
4. The relay evaluates identity, policy, quotas, and provider availability.
5. If allowed, the relay establishes or authorizes the upstream session and returns only the session material needed by the client.
6. The client transitions to `ACTIVE` after the session is actually established.

### Audio exchange

1. The client captures audio only while the session is active.
2. Audio is streamed over an authenticated encrypted connection.
3. The relay forwards the permitted stream to the upstream service.
4. Provider audio/events return through the relay to the client.
5. The client plays received audio and handles protocol events.

The exact transport and whether audio is proxied or a narrowly scoped client connection is delegated must be documented before implementation. Any delegated credential must be short-lived, scoped, and revocable.

### Session end

A second button press, explicit cancellation, maximum duration, inactivity policy, transport loss, or fatal error initiates shutdown. The client stops capture and playback, closes the session, releases resources, and returns to `READY` only after local cleanup. The relay independently expires abandoned sessions.

## 5. Security and reliability properties

- **Explicit activation:** no paid session begins merely because the device boots.
- **Fail closed:** inability to authenticate or evaluate policy prevents session creation.
- **Server-enforced limits:** duration and usage limits are enforced by the relay.
- **Least privilege:** the client receives only the permissions needed for button input, audio, and network communication.
- **Bounded lifetime:** session credentials and sessions expire.
- **Deterministic cleanup:** all termination paths release audio and network resources.
- **Minimal telemetry:** operational metadata is preferred over audio or transcript retention.

## 6. Open implementation questions

- Exact device model/revision and OS build supported.
- Supported mechanism for observing the Action button.
- Audio capture/playback interfaces and required permissions.
- Whether a dedicated SELinux domain can be introduced without weakening existing policy.
- Relay authentication mechanism and credential provisioning.
- Realtime API session protocol and permitted credential delegation pattern.
- Recovery behavior after power loss during an active session.

These questions must be resolved with source inspection and tests, not assumptions.
