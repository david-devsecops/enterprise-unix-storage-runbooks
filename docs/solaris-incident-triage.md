# Solaris Incident Triage

## Entry evidence

- User-visible symptom and first known time window
- A comparison window representing normal behavior
- Current service, process and filesystem state
- CPU, run queue, paging, swap and disk-response observations

Observation tools may include `prstat`, `vmstat`, `mpstat`, `iostat`, `swap`, `df` and service-specific status commands. Capture first; do not start with a restart.

## Stop conditions

- Evidence collection itself increases load or writes to an unstable filesystem.
- The host is losing console access or cannot preserve logs.
- Data corruption is suspected and continued writes can expand the impact.

## Decision table

| Observation | What it supports | Next boundary |
| --- | --- | --- |
| High CPU with sustained run queue | Compute contention is plausible | Process and thread ownership |
| Low free memory without paging pressure | Cache use may be normal | Compare paging and swap activity |
| Sustained paging and service latency | Memory pressure is plausible | Process growth and workload window |
| Disk service time rises with queue depth | I/O boundary is plausible | Filesystem, volume and path state |
| One process spikes outside the incident window | Correlation is weak | Re-align timestamps before action |

## Rollback trigger

Rollback or stop a change when the representative service check worsens, a new resource boundary becomes unhealthy, or the pre-agreed observation window expires without the expected signal.

## Exit evidence

- Incident and comparison windows aligned to one timeline
- Smallest plausible failure boundary named
- One next action, its expected signal and rollback trigger recorded
- Service-owner validation after the action
