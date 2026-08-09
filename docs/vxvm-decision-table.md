# Veritas Volume Manager Decision Table

## Entry evidence

- Read-only `vxdisk`, `vxprint` and disk-group observations
- Mapping from disk media to subdisk, plex, volume and filesystem
- Multipath identity for every affected disk
- Recent import, deport, detach, relayout or replacement history

## Stop conditions

- Disk identity differs between volume manager and multipath layers.
- The last complete plex may be affected.
- A disk group appears imported on another host or cluster node.

## Decision table

| VxVM observation | Interpretation question | Safe next step |
| --- | --- | --- |
| Disk failed, volume active | Is redundancy complete and current? | Verify plex and path state before replacement |
| Plex detached | Is another plex complete and serviceable? | Preserve detach reason and compare timestamps |
| Volume disabled | Is this an import/start issue or failed media? | Inspect disk-group and plex state without forced start |
| Device missing | Is the disk absent or only one path lost? | Resolve multipath identity first |
| Resync active | Is progress advancing and service latency acceptable? | Monitor; do not stack another topology change |

## Rollback trigger

Stop if a force option is required without a verified complete copy, if identity mapping changes during the procedure, or if resynchronization affects the service beyond the agreed window.

## Exit evidence

- Disk-to-volume mapping retained before and after the action
- Expected number of healthy plexes and paths restored
- Filesystem and representative service I/O verified
