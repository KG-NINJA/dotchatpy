# Security Policy

## Supported scope

This project is experimental. Security reports are welcome for the original source code, documentation, test harnesses, and any relay implementation that may later be added.

## Reporting

Do not disclose credentials, private device identifiers, user audio, transcripts, or other personal data in a public issue. Until a dedicated private reporting channel is established, do not submit sensitive exploit details publicly; contact the repository owner through a verified private channel.

## Secret exposure

If a credential is exposed, revoke or rotate it immediately at the issuing service. Removing it from the latest commit is not sufficient because Git history and forks may retain it.

## Security expectations

- SELinux should remain enforcing on supported test configurations.
- Provider master credentials must not be stored on the device.
- Relay-side quotas and session expiry are required for paid sessions.
- TLS certificate validation must not be bypassed.
- Logs should avoid audio, transcripts, tokens, and personal identifiers by default.
