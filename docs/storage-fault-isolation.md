# Storage Fault Isolation

## Entry evidence

- Exact service symptom: failure, latency or intermittent timeout
- Filesystem mount and read/write state
- Volume and plex state
- Multipath path count and state
- HBA, fabric and array events in the same time window

## Stop conditions

- More than one redundancy layer is already degraded.
- Device identity cannot be traced consistently from host to array.
- A proposed replacement would remove the last readable copy or last working path.

## Decision table

| Boundary | Evidence to collect | A healthy result does not prove |
| --- | --- | --- |
| Filesystem | mount, capacity, errors, representative I/O | Volume or path redundancy |
| Volume | volume, plex and subdisk state | Every device path is healthy |
| Multipath | active/standby paths, transition events | Array latency is normal |
| HBA | link state, errors, resets | Fabric zoning and target ports are correct |
| SAN fabric | initiator-target visibility and port events | LUN health inside the array |
| Array | volume, controller, port and media state | Host filesystem consistency |

## Rollback trigger

Stop a path, zoning or device change if path count drops below the approved redundancy, device identity becomes ambiguous, or representative I/O is worse than the pre-change baseline.

## Exit evidence

- The failed boundary and unaffected redundancy are both documented.
- Replacement or failover affects only the identified boundary.
- Path redundancy, volume state, filesystem I/O and service behavior are rechecked.
