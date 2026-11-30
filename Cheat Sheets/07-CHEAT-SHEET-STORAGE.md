# AZ-802 cheat sheet 4/5 - Storage and file services

*One page. Facts snapshot 2026-11; verify current behaviour on Microsoft Learn before the exam.*

## Azure File Sync versus Azure Files

| Question | Azure Files | Azure File Sync |
|---|---|---|
| What it is | Managed SMB share in Azure | Agent that syncs an Azure share with Windows Servers |
| Client access | Direct over SMB 445, needs the port open | Local SMB to the server endpoint |
| Local performance | WAN latency | LAN speed |
| Cloud copy | The share itself | The **cloud endpoint** |
| Offline/local cache | No | Yes, full or tiered |
| Pick it when | Cloud-native share, lift-and-shift | Branch caching, cloud tiering, central copy |

- Sync group = **one** cloud endpoint plus **one server endpoint per server**. Endpoints cannot overlap or nest.
- Cloud tiering needs a volume free space policy **and** a date policy; if the free space target is already met, nothing tiers.
- Tiered files are reparse points; the filter driver recalls them on first open, so the first read is slower.
- Conflicts are last-writer-wins with the losing copy kept as a conflict file.
- Bandwidth throttling is scheduled, not implied by tiering.
- Azure File Sync is not backup: use Azure Files snapshots or Azure Backup to recover deletions.
- Port 445 blocked is the classic mount failure; authentication errors look different.

## DFS Namespaces versus DFS Replication

| Feature | Namespace | Replication |
|---|---|---|
| Purpose | One stable path across servers | Keep content consistent between servers |
| Unit | Namespace root and folder targets | Replicated folder and replication group |
| Domain-based | Stored in AD DS, multiple namespace servers | Needs AD DS for the topology |
| Failure symptom | Intermittent opens when a target is offline | Backlog, event 2213, inconsistent files |

- Remove or disable an offline folder target; do not leave it receiving referrals.
- DFSR is file-level with change-based replication, suitable for documents and minutes-level RPO.
- Event **2213** means a dirty shutdown paused replication; check backlog before reinitialising.

## Storage Replica versus DFS Replication versus Hyper-V Replica

| Option | Level | RPO | Scope |
|---|---|---|---|
| Storage Replica | Block, volume | Near zero in synchronous mode | Volumes, cluster-to-cluster, stretch cluster |
| DFS Replication | File | Minutes | Folders between servers |
| Hyper-V Replica | Virtual machine | Configurable per VM | Individual VMs over a WAN |
| Azure File Sync | File | Minutes | Server endpoints plus Azure Files |

- Storage Replica needs equal data volume sizes, a dedicated log volume sized for the outage window, and adequate bandwidth.
- Log full = partner could not keep up; restore the link, let the log drain, then resume.
- Synchronous = lowest RPO, slower writes. Asynchronous = better write performance, non-zero RPO.

## Permissions, quotas and screening

- Effective access = share permission intersect NTFS permission. The stricter wins.
- Modify is the usual least privilege for application data; Full Control adds permission and ownership changes.
- Access-based enumeration hides entries the user cannot access.
- FSRM hard quota enforces and can warn at a percentage; soft quota only monitors.
- File screening blocks by file group, such as executables, on a path.
- Per-share SMB encryption protects regulated data without breaking other shares.

## SMB over QUIC

- Uses **UDP 443** with TLS 1.3, so remote and mobile clients reach a share when TCP 445 is blocked; no VPN is required.
- Server side: Windows Server 2022 Datacenter or Azure Edition, or Windows Server 2025, with a server certificate; clients need Windows 11 or Windows Server 2022 and later.
- The share keeps normal SMB permissions; QUIC changes the transport, not the authorisation model.

## Volumes and platforms

| Technology | Use it for | Key limit |
|---|---|---|
| Storage Spaces | Pooled disks, thin provisioning, tiers | Pool capacity must be monitored |
| Storage Spaces Direct | Hyper-converged shared storage from local disks | Two-node clusters need careful quorum |
| Data Deduplication | Duplicate blocks across files on a volume | Scheduled job; choose the optimisation type |
| Storage QoS | Cap noisy-neighbour IOPS on Hyper-V | Policy per virtual disk |
| iSCSI target | Block storage over Ethernet | MPIO on the initiator for multipath |
| ReFS | VHDX, checkpoints, integrity streams | Not for every workload |
| BranchCache | Repeated WAN reads | Read-heavy content only |

## Storage Migration Service

| Phase | What happens |
|---|---|
| Inventory | Shares, volumes, permissions, users and groups from the source |
| Transfer | Copy to the chosen Windows Server destination via the orchestrator |
| Cutover | Take over source name and IP so clients keep working |

- Validate the transfer before cutover; cutover moves identity, not just data.
- Retiring an old file server onto a new on-premises server is an SMS job, not Azure File Sync.

## Fast facts

- ReFS for VHDX and block cloning; NTFS is fine for general file shares.
- Deduplication savings appear only after the optimisation job runs.
- Thin provisioning overcommits; watch pool free space.
- Azure Files tiers: hot and transaction optimised for frequent access, cool for rare access with higher latency.
