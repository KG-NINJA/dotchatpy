# Backup and Recovery Plan

## 1. Safety rule

Do not modify partitions, boot configuration, system files, or security policy until the recovery path has been documented and the backup has been independently verified. A backup that has not been validated is not a proven recovery mechanism.

## 2. Before any modification

- Identify the exact device revision and software build.
- List every file, partition, service, and policy object that would change.
- Determine whether a supported recovery mode and known-good restore procedure exist.
- Create backups using a method appropriate to the device and legally permissible.
- Verify backup size, cryptographic hash, readability, and completeness.
- Store backups securely outside the device.
- Confirm that the restore procedure is available before proceeding.

Do not publish partition images, firmware, proprietary components, or unique device data.

## 3. Change control

Every proposed device change must include:

- Purpose and expected effect.
- Exact target build and affected components.
- Required privileges.
- Backup reference and verification result.
- Rollback steps.
- Known failure modes.
- Explicit approval before execution.

## 4. Recovery triggers

Stop the experiment and use the documented recovery path if the device fails to boot, loses required connectivity, enters an unexpected security mode, cannot release audio/network resources, or exhibits behavior outside the approved test plan.

## 5. Recovery status

Recovery is **not verified** until a restore has been successfully tested on the target hardware or a sufficiently strong vendor-supported recovery procedure has been validated. Do not claim recoverability based only on the existence of backup files.
