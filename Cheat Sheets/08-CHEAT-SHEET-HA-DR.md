# AZ-802 cheat sheet 5/5 - High availability and disaster recovery

*One page. Facts snapshot 2026-11; verify current behaviour on Microsoft Learn before the exam.*

## Quorum and witnesses

| Model | Nodes | Witness | Tolerates |
|---|---|---|---|
| Node majority | Odd | None | (nodes - 1) / 2 failures |
| Node and disk majority | Even | Disk on shared storage | Two nodes, or one node plus the disk |
| Node and file share majority | Even | SMB share on another server | Two nodes, or one node plus the share |
| Node and cloud majority | Even | Blob in an Azure Storage account | Two nodes, or one node plus the cloud |

- Even node count needs a witness; odd node count does not.
- Dynamic quorum adjusts votes as nodes leave; dynamic witness toggles the witness vote.
- Place the witness outside the node sites so one site outage cannot remove both nodes and the witness.
- Do not put a disk witness on a CSV: CSV maintenance removes the witness too.
- Cloud witness needs outbound HTTPS, DNS resolution and accurate time; it does not need inbound access.
- Losing the witness with all nodes online does not lose quorum; it only matters in a split.
- Quorum lost after a dual reboot: force quorum on one node, then fix the configuration.

## Cluster building blocks

| Item | Purpose |
|---|---|
| Cluster name object (CNO) | Cluster identity in AD DS and DNS; needs share permissions for a file share witness |
| Cluster shared volume (CSV) | Simultaneous access with coordinated ownership for Hyper-V |
| Redirected access | I/O routed through the coordinator because direct I/O is unavailable; adds latency |
| Preferred owner / possible owner | Placement order versus where a role may run at all |
| Failover priority | Start order after a node failure; needs reserved capacity to matter |
| Cluster aware updating | Pause, drain, patch, resume each node in turn |
| Cluster OS rolling upgrade | Mixed-version nodes during an in-place version move |

- Validate the configuration before production and after hardware changes.
- One cluster network is a single point of failure; assign network roles deliberately and keep storage networks off heartbeats.
- Live migration with shared-nothing moves the VM and its storage together.

## Replication versus backup

| Need | Service |
|---|---|
| Restore a file deleted three weeks ago | Azure Backup recovery point |
| Keep a service running through a regional outage | Azure Site Recovery |
| Point-in-time retention plus fast regional failover | Both |
| Per-VM async replication over a WAN | Hyper-V Replica |
| Block-level volume replication between clusters | Storage Replica cluster-to-cluster |
| Automatic VM failover inside a metro | Stretch cluster plus synchronous Storage Replica |

- Backup answers "restore from when"; replication answers "run somewhere else now".
- A backup into the failed region cannot restore service during that failure.

## Azure Site Recovery

| Operation | Effect |
|---|---|
| Test failover | Isolated network, no impact on production or replication |
| Planned failover | Synchronises pending changes first; no data loss; for controlled moves |
| Unplanned failover | Uses the latest available recovery point |
| Commit | Finalises the failover; removes the ability to change the recovery point |
| Reprotect | Reverses replication so the original site becomes the target again |

- Recovery plan groups run in order and support pre and post actions, which is how dependency chains and connection strings are handled.
- Network mapping places recovered VMs in the right subnet; verify target resource group and network before failover.
- RPO is a replication policy setting; retention does not change it.
- Replication health critical with healthy infrastructure often means an expired provider or agent certificate.
- Unsupported disk types, such as shared VHDX or oversized disks, block protection for that machine.
- Hyper-V to Azure uses the provider on the host plus a cache storage account.

## Azure Backup

- Recovery Services vault holds policies, protected items and recovery points.
- MARS agent backs up files, folders and system state directly from a Windows Server.
- Backup vaults and Recovery Services vaults are different resources; Site Recovery uses Recovery Services.
- Azure Backup is not a failover mechanism; it restores.

## NLB versus clustering

- **Network Load Balancing** spreads stateless TCP/UDP traffic over identical nodes with port rules and affinity; it has no shared storage and no quorum.
- **Failover clustering** protects a stateful role with shared or replicated storage plus quorum; one node owns the role at a time.
- A **host cluster** makes VMs highly available; a **guest cluster** runs an application inside VMs across hosts using a shared VHDX or iSCSI LUN.
- NLB does not fail over a database, and a cluster does not load-balance web requests; large designs use both layers.

## Fast facts

- Failover clustering is for availability of a service; network load balancing distributes stateless traffic.
- Storage Replica needs equal data volumes and a dedicated log volume.
- CSV ownership stays with the volume; the workload moves between nodes.
- Cluster creation fails at the CNO step: delegate computer object creation or pre-stage the CNO.
