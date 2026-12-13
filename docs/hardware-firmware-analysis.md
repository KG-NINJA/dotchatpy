# Hardware and Firmware Artifact Analysis

## Scope

This document records observations from two user-supplied archives:

- `boot-root.zip`
- `update.zip`

The archives were inspected as data. No firmware was flashed, no device was modified, and no binaries were executed.

This is an artifact-level analysis, not proof that every listed property is active on a running device. Confirm runtime properties on the target unit before relying on them.

## 1. OTA build metadata

The following values were read from `META-INF/com/android/metadata`, `ota.prop`, and `system/build.prop` inside `update.zip`.

| Property | Observed value |
|---|---|
| OTA type | `AB` |
| Product/device codename | `biscuit_puffin` |
| Build fingerprint | `Amazon/biscuit_puffin/biscuit_puffin:6.0/NS65741/8149N:user/amz-p,release-keys` |
| Fire OS marketing build | `Fire OS 6574.1` |
| Fire OS version property | `6.0` |
| Android release property | `7.1.2` |
| Android SDK | `25` |
| Build ID | `NS65741` |
| Build number | `8149` |
| Incremental build | `0013222532484` |
| Product model property | `AEOBC` |
| SoC/platform property | `MediaTek MT8163` |
| CPU ABI | `armeabi-v7a,armeabi` |
| CPU ISA variant | `cortex-a7` |
| SELinux boot property in build.prop | `ro.boot.selinux=disable` |
| Build security patch property | `2026-03-01` |

The archive identifies the software target as `biscuit_puffin`. The archive alone does not establish the retail product name, the physical revision of the user's unit, or whether another unit with the same codename is identical.

The value `ro.boot.selinux=disable` is a build property contained in the OTA package. It is not, by itself, a live runtime measurement. The runtime state must be checked on the device (for example, using the relevant system property and `getenforce`) before claiming SELinux is enabled or enforcing.

## 2. `boot-root.zip` contents

The archive contains 13 ZIP entries, including:

- `patch/magiskpolicy32`
- `patch/sepolicy.rules`
- `patch/init.fosflags.sh`
- Two files under `patch/sepolicy/`
- `META-INF/com/google/android/update-binary`
- `META-INF/com/google/android/updater-script`

The updater script contains only `# Dummy`.

### 2.1 Policy rules observed

`patch/sepolicy.rules` contains these rules:

```text
permissive adbd
permissive su
allow adbd adbd process setcurrent
allow adbd su process { transition dyntransition }
allow su su process setcurrent
allow domain su binder { call transfer }
allow domain su fd use
allow domain su process sigchld
allow domain su fifo_file { read write getattr ioctl append lock map open }
allow domain su file { read write getattr ioctl append lock map open }
allow domain su unix_stream_socket { connectto read write getattr ioctl shutdown }
```

These rules make `adbd` and `su` permissive and grant broad interactions with the `su` domain. They must not be presented as a least-privilege SELinux policy.

The rules are evidence of what this archive requests, not proof that the rules were successfully loaded or remain active on a running device.

### 2.2 Startup script observed

`patch/init.fosflags.sh` contains:

```sh
#!/system/bin/sh
PATH=/sbin:/system/sbin:/system/bin:/system/xbin

setprop persist.sys.usb.config adb
setprop amazon.fos_flags.noadbauth 1
```

This script requests ADB as the persistent USB configuration and sets an Amazon-specific property named `amazon.fos_flags.noadbauth` to `1`.

Do not copy this script into a general-purpose installation guide. Its security implications and exact behavior on the target build require independent verification. In particular, do not assume the property name alone proves the complete authentication behavior.

## 3. Payload metadata

`update.zip` contains `payload.bin`. Its first bytes identify an Android update-engine payload (`CrAU`), version 2. The header reports a metadata size of 21,658 bytes.

The payload was not extracted, installed, or redistributed as part of this public documentation package.

## 4. Artifact hashes

SHA-256 hashes of the uploaded archives:

| Archive | SHA-256 |
|---|---|
| `boot-root.zip` | `de49cc88b27a8e77cf97cf0156bee50e4ddc0e116c41aaede06b494e38397be0` |
| `update.zip` | `4e00fc6d6e2bcf5146e502c7d14e67d2ab47b43c3dcca4e1e9439d24730a6c0b` |

SHA-256 hashes of selected files inside `boot-root.zip`:

| File | SHA-256 |
|---|---|
| `patch/magiskpolicy32` | `e5fafc1fa9486950ce9ba476f5723754d260014515ced72b4560238e6c560f3a` |
| `patch/sepolicy/8f460ee0d8c02645b36511613409f402` | `30c5941d49353ee4dee7afc9901e3df46a43c3a620b31d8fb56ea92c59edbbae` |
| `patch/sepolicy/8f6dd232a590337314bb372e84b84e77` | `a93520ec52ab4a8ce1806bab072ce5d3bd5b39b60c81931788f35150fd990768` |

These hashes identify the supplied artifacts; they do not establish publisher authenticity or license permission.

## 5. Publication and licensing decision

Do not commit either original ZIP archive to this repository.

Do not commit the OTA payload, extracted firmware images, proprietary policy blobs, or third-party executables unless their redistribution rights and provenance are independently established.

The public repository may include:

- This factual analysis and artifact inventory.
- Hashes for local artifact identification.
- Original documentation authored for this project.
- Newly written mock tests and source code whose authorship and licensing are clear.

The MIT license should apply only to project-authored material. It does not relicense Amazon firmware, vendor files, Magisk binaries, or other third-party materials.

## 6. Open verification items

Before describing the device as securely configured or reproducible, verify:

1. Exact retail device identity and hardware revision.
2. Runtime OS build and CPU ABI on the physical device.
3. Runtime SELinux mode and loaded policy.
4. Whether the policy files in `boot-root.zip` correspond to this exact OTA build.
5. The installation mechanism and boot-time execution order.
6. Whether ADB authentication is disabled at runtime.
7. Recovery path and backup integrity.
8. Audio input/output device mapping and actual Realtime API session behavior.

## 7. Evidence classification

- **Archive-observed:** Values and file contents explicitly present in the supplied ZIP archives.
- **Runtime-unverified:** Whether those values describe the current running device.
- **Not established:** Successful installation, SELinux enforcement, secure isolation, reproducibility on another unit, and API call success.

Do not promote runtime-unverified or not-established items to confirmed results without new evidence.
