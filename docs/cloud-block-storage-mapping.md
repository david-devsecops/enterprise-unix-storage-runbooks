# Mapping the Method to Cloud Block Storage

## Entry evidence

- Workload symptom and instance state
- Volume attachment and operating-system device visibility
- Filesystem state and representative I/O
- Snapshot or backup policy state
- Platform events and service metrics in the same window

## Stop conditions

- The target instance or volume identity is ambiguous.
- A detach, force-detach or restore can overwrite the only usable copy.
- Snapshot consistency requirements are not known.

## Decision table

| Enterprise boundary | Cloud analogue | Question that remains |
| --- | --- | --- |
| HBA and SAN path | Virtual attachment path | Is the device attached and usable by the guest? |
| Array volume | Managed block volume | Is platform health consistent with workload latency? |
| Array snapshot | Volume snapshot | Is the snapshot application-consistent? |
| NetBackup policy | Managed backup policy | Can the required recovery point be restored and validated? |
| Hardware replacement | Detach/attach or volume replacement | What is the rollback and data-preservation path? |

## Rollback trigger

Stop if attachment identity changes unexpectedly, filesystem evidence worsens, the recovery point is wrong, or the application owner cannot complete the representative validation.

## Exit evidence

- Instance, attachment, device, filesystem and service checks agree.
- Snapshot or restore point and its validation are recorded.
- Temporary recovery resources are isolated or removed through an approved change.
