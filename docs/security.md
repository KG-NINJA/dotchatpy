# Security Design

## 1. Security objectives

- Prevent unauthorized or accidental voice sessions.
- Keep provider credentials out of the device and repository.
- Limit the financial impact of misuse, bugs, or compromised clients.
- Minimize collection and retention of audio and personal data.
- Preserve OS security enforcement and use least privilege.
- Ensure that failure results in a safe, non-billable state wherever technically possible.

## 2. Secrets management

- Store provider credentials only in server-side secret storage.
- Do not commit `.env` files, private keys, tokens, cookies, or credentials.
- Do not place long-lived provider keys in device configuration or firmware.
- Use short-lived, narrowly scoped session credentials only if the provider's documented protocol requires client-side access.
- Rotate and revoke credentials after suspected exposure.
- Use placeholders in examples, such as `REPLACE_WITH_LOCAL_SECRET`, and ensure they cannot be mistaken for real credentials.

## 3. Authorization and cost controls

The relay must enforce:

- Device/client authentication.
- Explicit session-start authorization.
- Maximum session duration.
- Daily session count or usage quota.
- Maximum spend per day and, where practical, per session.
- Rate limits and duplicate-request protection.
- Session expiry when the client disconnects.

If policy data is missing, stale, or cannot be verified, deny session creation. Client-side controls are supplementary only.

## 4. Device isolation

The client should run under a dedicated SELinux domain with only the permissions needed for its documented functions. SELinux must remain enforcing. Do not use broad permissive rules, disable enforcement, or copy unverified policy from a different build. Validate the policy against the exact target OS build and retain test evidence.

## 5. Network security

- Require authenticated encrypted transport.
- Validate server identity using the platform's supported trust store and TLS validation.
- Do not disable certificate validation to work around connection failures.
- Avoid exposing debug or administrative endpoints publicly.
- Restrict relay ingress and egress where feasible.
- Do not log authorization headers, session secrets, or audio payloads.

## 6. Privacy and logging

Default logging should include only operational events such as state transitions, error categories, durations, and quota decisions. Audio, transcripts, and conversation content must not be stored by default. If diagnostic capture is ever added, it requires explicit opt-in, clear retention limits, access controls, and a documented deletion process.

## 7. Release checklist

- [ ] Secret scan passes.
- [ ] Repository history checked for accidentally committed secrets.
- [ ] Device identifiers and private network data removed.
- [ ] Logs and screenshots sanitized.
- [ ] SELinux remains enforcing in the tested configuration.
- [ ] Relay limits tested server-side.
- [ ] Failure paths deny new sessions safely.
- [ ] Third-party components and licenses reviewed.
