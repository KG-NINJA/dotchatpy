# Threat Model

## 1. Assets

- Provider API credentials.
- Device identity and relay authentication material.
- User audio and conversation data.
- Relay policy and spending limits.
- Device integrity and boot/runtime configuration.
- Availability of the voice service.

## 2. Trust assumptions

The physical device is not assumed to be tamper-proof. The network may be unavailable or hostile. The client may crash or be compromised. The relay is trusted to enforce authorization and quotas, but its credentials and administrative interfaces still require protection.

## 3. Threats and mitigations

| Threat | Potential impact | Mitigation |
|---|---|---|
| Device stolen or inspected | Local secrets or user data exposed | No provider master key on device; minimize local storage |
| Replayed session request | Unexpected usage or charges | Authenticated requests, nonce/idempotency, server-side expiry |
| Compromised client | Unauthorized session attempts | Relay authorization, quotas, revocation, rate limits |
| Relay credential leak | Provider account misuse | Secret manager, least privilege, rotation, spend limits |
| Network interception | Credential/session compromise | TLS validation and scoped short-lived credentials |
| Button event duplication | Multiple session attempts | Debounce, state invariants, idempotent relay API |
| Process crash/power loss | Orphaned paid session | Relay-side expiry and maximum session duration |
| Overbroad SELinux policy | Increased device compromise impact | Dedicated domain, policy review, enforcing mode |
| Diagnostic log leakage | Privacy and credential exposure | Minimal structured logs and sanitization |
| Dependency compromise | Malicious code in build | Pinned dependencies, hashes, provenance review |

## 4. Residual risks

The exact exploitability and mitigation coverage cannot be assessed until the device build, kernel interfaces, SELinux policy, client implementation, relay implementation, and provider protocol are inspected. This document is a threat-model baseline, not a security audit or certification.
