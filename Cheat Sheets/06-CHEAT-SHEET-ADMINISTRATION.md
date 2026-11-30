# AZ-802 cheat sheet 3/5 - Windows Server administration

*One page. Facts snapshot 2026-11; verify current behaviour on Microsoft Learn before the exam.*

## Azure Arc versus Windows Admin Center

| Question | Azure Arc | Windows Admin Center |
|---|---|---|
| What is it | Azure control plane projected onto a server | Browser-based management gateway |
| Scope | Fleet: inventory, policy, extensions, patching | One server, cluster or HCI system at a time |
| Connection | Agent dials **outbound 443**; no inbound port | Gateway on 443; WinRM 5985 or 5986 to nodes |
| Needs domain join | No | No, but domain credentials help |
| Typical answer | "manage from Azure without migrating" | "manage this server or cluster from a browser" |

- Arc resource type: `Microsoft.HybridCompute/machines`.
- Onboarding creates a **system-assigned managed identity**; the agent uses it to authenticate.
- Extensions are pull-based: Azure signals the agent, the agent downloads and installs.
- `azcmagent check` tests endpoints, proxy and TLS before you open a ticket.
- Strict proxy allowlist? Use an **Arc gateway** to collapse the endpoint list.
- No inbound RDP or SSH? Arc run command and Arc SSH tunnel through the agent.
- Arc is also the delivery path for **Extended Security Updates** on out-of-support servers.

## Patching

| Tool | Covers | Notes |
|---|---|---|
| Azure Update Manager | Azure VMs and Arc-enabled servers | Maintenance configurations, windows, reboot options, compliance in Azure |
| WSUS | Domain member servers | Distribution only; no Azure reporting plane |
| Cluster aware updating | Cluster nodes | Pause, drain, patch, restart, resume in sequence |
| Hotpatch | Windows Server 2025 and Azure Edition | Fewer reboots; orchestrated by Update Manager |

- No assessment data on an Arc server? Check the update extension health and periodic assessment setting.
- On-demand assessment refreshes compliance without changing the schedule.

## Migration decision

| Need | Service |
|---|---|
| Inventory, readiness and sizing before migration | Azure Migrate with the appliance |
| Agentless VMware discovery | Appliance connected to vCenter |
| Physical servers or non-VMware | Agent-based migration with the mobility service |
| Validate before cutover | Test migration into an isolated network |
| Move file servers with shares, permissions and identity | Storage Migration Service |
| Keep servers on-premises but manage from Azure | Azure Arc |
| Servers already in Azure, baseline services | Azure Automanage machine best practices |

- Performance-based assessment plus a comfort factor right-sizes VMs; as-on-premises sizing overstates.
- Dependency analysis defines application groups and migration waves.
- Migrate moves; Arc manages in place. Most estates need both.

## Installation options

| Option | Shell | Use it when |
|---|---|---|
| Server Core | Minimal, SConfig on first boot | AD DS, DNS, DHCP, Hyper-V, file services; remote management |
| Desktop Experience | Full desktop | Roles and apps that depend on the graphical shell |
| Server Core + App Compatibility FOD | Minimal plus some desktop binaries | Legacy component needs a few libraries, not a full shell |
| Nano Server | Container and minimal host roles | Not a domain controller; narrow role set |

- Convert Core to Desktop Experience: `Install-WindowsFeature Server-Gui-Mgmt-Infra, Server-Gui-Shell`, then restart.
- Isolated server and role payload missing: mount media and rerun with `-Source`.
- Server Core promotion: `Install-ADDSDomainController -DomainName corp.contoso.com -InstallDns`.

## Remote management

| Task | Command or port |
|---|---|
| Enable PowerShell remoting | `Enable-PSRemoting -Force` (WinRM 5985 plus firewall) |
| Encrypted remoting | HTTPS listener on **5986** with a trusted certificate |
| Server Manager remote management | `Configure-SMRemoting.exe -enable` |
| Test the listener | `Test-WSMan <server>` |
| Second hop to another server | CredSSP or constrained delegation |
| Create a share without a GUI | `New-SmbShare -Name X -Path D:\X -ChangeAccess DOMAIN\Group` |

- WinRM works locally but not remotely = port path or listener binding, not the service.
- Double-hop access denied = delegation, not file permissions.
- WAC high availability = two gateways, active-passive, shared certificate, load balancer or DNS name.
- WAC Azure tools require the gateway to be **registered with Azure**.

## Hyper-V and containers

- Generation 2 adds UEFI, Secure Boot, vTPM and no IDE devices; shielded VMs and guest BitLocker require it.
- A **production checkpoint** uses VSS inside the guest and stores no memory state; a standard checkpoint saves the running state.
- **Process isolation** shares the host kernel; **Hyper-V isolation** gives the container its own kernel. The host needs the Containers feature, and base images are Nano Server, Server Core or Windows.

## Fast facts

- Arc agent services fail to start after hardening: check service identity and logon rights.
- Rebuilt server shows two Arc resources: offboard the stale resource, then reconnect.
- Azure Migrate appliance disconnected: outbound endpoints, proxy, or expired registration key.
- Defender for Servers Plan 2 adds vulnerability assessment, file integrity monitoring and JIT.
