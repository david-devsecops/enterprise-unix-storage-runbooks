# NetBackup and Tape Recovery Checklist

## Entry evidence

- Recovery object, target point and business owner
- Backup catalog entry and media identity
- Master/media-server availability and storage-unit state
- Tape-library robotics, drive and media status
- Restore destination capacity, permissions and isolation boundary

## Stop conditions

- The requested recovery point is not agreed.
- Catalog metadata and media identity do not describe the same backup.
- Restore would overwrite the only working copy.
- Encryption or access dependencies are unavailable.

## Decision table

| Check | Success means | It does not prove |
| --- | --- | --- |
| Backup job completed | Data was accepted by the configured target | Required objects can be restored now |
| Media is present | Library inventory sees the medium | The requested backup range is readable |
| Restore job started | Resources and policy allowed execution | Restored data is complete or usable |
| Restore job completed | Requested bytes were written | Application consistency and business acceptance |

## Rollback trigger

Cancel or isolate the restore if it targets the wrong point, writes outside the approved destination, repeatedly damages media handling, or produces data that fails the agreed validation.

## Exit evidence

- Restored object and recovery point recorded
- Restore log retained without customer data in public artifacts
- File, database or application validation completed by the relevant owner
- Follow-up backup or media action recorded
