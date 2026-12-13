# Build and Environment Inventory

## 1. Scope

This guide defines what must be recorded before a reproducible device build can be claimed. It intentionally does not provide flashing commands or device-write instructions.

## 2. Required inventory

Record the following in a sanitized report:

| Field | Required value | Privacy rule |
|---|---|---|
| Device family | Echo Dot 2nd generation, if confirmed | Do not include serial number |
| Hardware revision | Exact revision, if discoverable | Do not publish unique identifiers |
| OS name/version | Exact observed value | Remove account-specific data |
| Build fingerprint | Sanitized build identifier | Review for embedded device identifiers |
| CPU architecture | Exact ABI/architecture | Safe to publish if non-unique |
| Kernel version | Exact version | Review for local custom paths |
| SELinux mode | Enforcing/permissive/disabled as observed | Do not change mode for convenience |
| Toolchain | Compiler/build tools and versions | Pin versions where possible |
| Dependencies | Names, versions, source URLs, hashes | Confirm redistribution terms |

Never publish Wi-Fi credentials, MAC addresses, serial numbers, private IP addresses, access tokens, user paths, or raw logs containing personal data.

## 3. Reproducibility requirements

- Pin build tools and dependencies to explicit versions.
- Record source origins and cryptographic hashes for downloaded inputs.
- Separate original source from vendor-provided components.
- Record environment variables required for a build, but never their secret values.
- Provide a sanitized example configuration.
- Document build outputs and how their hashes are generated.
- Avoid downloading mutable `latest` artifacts in reproducible build instructions.

## 4. Build stages

1. **Inventory only:** inspect and record the current environment without changing it.
2. **Host build:** compile original source in a controlled host environment.
3. **Static checks:** run formatting, linting, dependency, and secret scans.
4. **Offline tests:** run mocks without device access or external network calls.
5. **Artifact review:** inspect file types, licenses, and embedded strings before any device transfer.
6. **Device validation:** only after recovery is verified and a separate explicit approval is obtained.

## 5. SELinux policy

Do not copy policy rules from another device or OS build without validating their applicability. Record the policy source, target domain, required object types, allowed operations, and test evidence. The objective is a dedicated least-privilege domain while SELinux remains enforcing. If this cannot be achieved on the target build, document the blocker rather than disabling enforcement.

## 6. Current status

A complete reproducible build is **not yet established by this documentation scaffold**. Populate this guide with sanitized values from the actual development environment before claiming that another developer can reproduce the build.

The example configuration intentionally leaves operational limits as `null`. Replace them only after selecting and testing policy values for the deployment; do not treat placeholder values as safe defaults.
