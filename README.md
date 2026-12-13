# Echo Dot GPT Voice

**An experimental architecture for repurposing legacy smart-speaker hardware as a button-controlled AI voice terminal.**

Echo Dot GPT Voice explores how an existing Echo Dot (2nd generation) can be repurposed as a dedicated voice interface for an AI service. The intended interaction is deliberately simple: press the Action button to start a voice session, then press it again to end the session and return to standby.

This repository documents the architecture, safety model, build and test strategy, and reproducibility requirements. It is not an official Amazon or OpenAI project.

> **Project status: Experimental.** Some device behavior has been reported on one development unit, but the repository does not yet establish that another unit can be reproduced safely. Treat all device-specific instructions as unverified until they are tied to a documented hardware and software build.

**Free case study:** [Wi-Fi associated, but no IPv4 lease was observed](docs/voice-device-failure-atlas-sample.md). Includes a machine-readable record for troubleshooting and agent evaluation.

**Machine-readable project summary:** [project-summary.json](project-summary.json) lists the reported field tests, evidence, and unverified claims. It is a reference document, not an installer or a public execution API.

## Voice Device Failure Atlas: five case summaries

Each case illustrates a distinction that can help when debugging or evaluating a voice device. These cases come from one development unit; the list includes validation cases, not five independent defects. Only the [free Wi-Fi case study](docs/voice-device-failure-atlas-sample.md) is published in detail in this repository.

1. **Ready but silent:** A device can be online and ready for input without a working voice path.
2. **Cue without conversation:** A startup sound is not evidence that a spoken prompt received a response.
3. **Wi-Fi connected, no IP lease observed:** Joining Wi-Fi, obtaining an IP address, and reaching an external service are separate milestones.
4. **HTTP 401 as a negative control:** An expected authentication rejection can show that a service was reached without proving an authenticated voice session.
5. **USB-assisted versus PC-free operation:** Success with a PC attached does not establish standalone operation, and PC-free does not mean offline.

## Goals

- Reuse existing hardware instead of requiring a new dedicated voice device.
- Provide explicit, physical control over the start and end of each voice session.
- Keep API credentials off the device image and out of the repository.
- Enforce usage limits at the relay/service boundary.
- Run the client with the minimum privileges required, including a dedicated SELinux domain where supported.
- Separate offline tests, build validation, device modification, and paid API tests.
- Publish only original source code and documentation that can legally be redistributed.

## Non-goals

- Replacing or modifying Amazon services beyond what is necessary for this experiment.
- Distributing firmware, partition images, proprietary drivers, or third-party binaries.
- Claiming compatibility with every Echo Dot 2nd-generation hardware revision or Fire OS build.
- Automatically placing paid calls, flashing devices, changing boot configuration, or weakening security policy.
- Providing a general-purpose always-listening assistant. Session initiation must remain an explicit user action.

## Intended interaction

1. The device boots and starts the local voice-client service.
2. The client waits in `READY` without opening a paid voice session.
3. A physical Action-button event requests a session.
4. The client asks the relay to establish an authorized session.
5. Audio is exchanged while the session is active.
6. A second button press, timeout, disconnect, or error initiates cleanup.
7. The client returns to `READY` and releases audio and network resources.

The relay must independently enforce authorization, session duration, daily usage limits, and any user-configured spending ceiling. Client-side limits alone are insufficient.

## Architecture at a glance

```text
+---------------------------+
| Echo Dot client           |
|                           |
| Action button             |
| Audio capture / playback  |
| Session state machine     |
| Least-privilege runtime   |
+-------------+-------------+
              | authenticated, bounded session request
              v
+---------------------------+
| Relay service             |
|                           |
| Authentication            |
| Policy and usage limits   |
| Session lifecycle         |
| API credential custody    |
+-------------+-------------+
              | authorized API connection
              v
+---------------------------+
| Realtime voice API        |
+---------------------------+
```

See [docs/architecture.md](docs/architecture.md) for the component boundaries and data flow.

## Repository map

- `docs/architecture.md` — components, trust boundaries, and data flow.
- `docs/state-machine.md` — session states and transition requirements.
- `docs/build.md` — environment inventory and reproducible-build requirements.
- `docs/testing.md` — offline, integration, and hardware test separation.
- `docs/security.md` — secrets, permissions, usage controls, and safe defaults.
- `docs/threat-model.md` — assets, threats, mitigations, and residual risks.
- `docs/recovery.md` — backup, rollback, and recovery gates.
- `docs/adr/` — architecture decision records.
- `src/` — reserved for reviewed, original source code only.
- `tests/` — reserved for offline tests that do not call external services.
- `examples/` — sanitized example configuration only.

## Evidence and verification labels

This project uses explicit evidence labels:

- **Verified in repository** — supported by code, test output, or reproducible artifacts committed here.
- **Reported on one device** — reported from a development unit but not independently reproduced from this repository.
- **Design proposal** — intended behavior that has not yet been demonstrated.
- **Not verified** — unknown or insufficiently documented.

### Current device evidence

The project owner has reported the following observations on a development unit identified privately as `R7`:

- Wi-Fi reconnected after reboot.
- The device entered button-waiting behavior after startup.
- Button operation reportedly started and ended voice conversations multiple times.
- The device reportedly operated from its power adapter after the PC USB connection was removed.

These are **reported observations, not independently verified project results**. Before presenting them as reproducible results, record the exact device model/revision, OS/build fingerprint, CPU architecture, relevant service configuration, test date, and sanitized logs. Do not publish serial numbers, MAC addresses, Wi-Fi details, access tokens, conversation content, or local user paths.

The following remain unverified unless supported by future test evidence: reproducibility on another unit, complete recovery from interrupted sessions, compatibility across hardware slots/revisions, SELinux policy completeness, and security strength.

## Safety rules

- No device writes or firmware changes during initial inspection and offline testing.
- No paid API calls in the default test suite.
- No secrets in source files, logs, screenshots, issue reports, or examples.
- No firmware, partition image, proprietary driver, or binary of uncertain redistribution status.
- Do not disable SELinux to make a test pass. If a required policy is unknown, stop and document the gap.
- Back up and verify recovery material before any device modification.
- Obtain separate, explicit approval for device writes, reboot tests, and paid API sessions.
- The relay must fail closed when authorization or usage policy cannot be evaluated.

## Quick start

At this stage, the repository is a documentation and test-design scaffold. It does not include a ready-to-install device client.

1. Read [docs/architecture.md](docs/architecture.md) and [docs/security.md](docs/security.md).
2. Record a sanitized device and software inventory using [docs/build.md](docs/build.md).
3. Implement and run offline mock tests before enabling network access.
4. Review [docs/recovery.md](docs/recovery.md) before considering any device modification.
5. Follow [docs/testing.md](docs/testing.md) to keep offline, hardware, and paid-service evidence separate.

## Licensing

The MIT License applies to original project code and documentation authored for this repository, unless a file states otherwise. It does not grant rights to Amazon, OpenAI, or other third-party trademarks, services, firmware, drivers, or proprietary components. See [LICENSE](LICENSE).

## Disclaimer

This is an independent experimental project. Amazon, Echo, and related marks belong to their respective owners. OpenAI and related marks belong to OpenAI. This repository is not affiliated with, endorsed by, or supported by Amazon or OpenAI. Use of any third-party API is subject to that provider's current terms, pricing, and technical requirements.

## Contributing

Contributions should include reproducible evidence, sanitized logs, explicit hardware/software scope, and tests where practical. Do not submit credentials, device identifiers, copyrighted binaries, or instructions that bypass security controls. See [CONTRIBUTING.md](CONTRIBUTING.md).


## Hardware and firmware evidence

An artifact-level analysis of the supplied `boot-root.zip` and `update.zip` is available in [Hardware and Firmware Artifact Analysis](docs/hardware-firmware-analysis.md). The original archives and firmware payloads are intentionally excluded from this repository. Archive metadata is not a substitute for live-device verification.
