# Contributing

Thank you for your interest in this experimental project.

## Before opening an issue or pull request

- Search existing issues and documentation.
- State the exact hardware family/revision and sanitized OS/build information relevant to the report.
- Distinguish direct observations from assumptions.
- Include reproducible steps and expected versus observed behavior.
- Remove serial numbers, MAC addresses, Wi-Fi details, access tokens, private paths, audio, transcripts, and other personal data.
- Do not attach firmware, partition images, proprietary drivers, or binaries unless redistribution rights are clear and documented.

## Pull requests

- Keep changes focused and explain the design rationale.
- Add or update offline tests for behavior changes.
- Do not add external network calls or paid API usage to the default test suite.
- Do not weaken SELinux or disable TLS validation to make tests pass.
- Update evidence labels when a claim becomes verified.
- Include dependency provenance and license information for new dependencies.

## Security reports

Do not publish secrets or exploitable details in a public issue. Follow `SECURITY.md` for responsible reporting.

## Scope

This repository documents an independent experiment. It does not provide support for bypassing device security, redistributing proprietary firmware, or accessing another person's device or account.
