# Enterprise UNIX & Storage Runbooks

Public runbooks for isolating failures across Solaris, Veritas Volume Manager, Fibre Channel storage, NetBackup and tape operations.

## Problem

An application-visible filesystem sits above several independent failure domains. Replacing a disk or restarting a service before locating the failed boundary can remove evidence and widen the outage.

## What I wrote and verified

These documents are newly written from operating principles I used across enterprise UNIX, storage and backup work. They contain no customer command output, topology, host name, device identifier or capacity.

## Decision flow

`Filesystem → Volume → Multipath → HBA → SAN Fabric → Array → Data Protection`

- [Solaris incident triage](docs/solaris-incident-triage.md)
- [Storage fault isolation](docs/storage-fault-isolation.md)
- [VxVM decision table](docs/vxvm-decision-table.md)
- [NetBackup and tape recovery checklist](docs/netbackup-tape-recovery-checklist.md)
- [Mapping the method to cloud block storage](docs/cloud-block-storage-mapping.md)

## Main decisions

1. Preserve evidence before restart, replacement or failover.
2. State what each healthy signal proves and what it cannot prove.
3. Make one reversible change at the smallest supported boundary.
4. Validate redundancy and service behavior, not only device visibility.

## Use

Start with the user-visible symptom, choose the runbook for the first uncertain boundary, and stop when the evidence no longer supports the next action.

## Verify

```text
node scripts/check-public-content.mjs .
```

## Failure and recovery scenarios

The runbooks cover mounted filesystems with lost path redundancy, online paths with array latency, inconsistent VxVM state, successful backup jobs without proven recoverability, and tape-media recovery dependencies.

## Limits

This is an evidence and decision framework, not a substitute for the approved vendor procedure for a specific platform. Commands shown are observation examples; validate syntax and impact in an authorized lab.

## Public-data policy

Examples use symbolic labels such as `host-a`, `fabric-a` and `array-a`. Customer documents, real outputs and recoverable configuration values are intentionally excluded.
