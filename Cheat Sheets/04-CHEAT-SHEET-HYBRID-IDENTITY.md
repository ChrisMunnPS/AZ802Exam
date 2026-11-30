# AZ-802 cheat sheet 1/5 - Hybrid identity

*One page. Facts snapshot 2026-11; verify current behaviour on Microsoft Learn before the exam.*

## Pick the authentication method first

| Method | Password checked | Survives WAN outage | Watch out |
|---|---|---|---|
| PHS | Entra ID, hash of hash | Yes | Hash sync is not plaintext; enables leaked-credential detection |
| PTA | AD DS, outbound agent | No | Run 2+ agents; one agent is a single point of failure |
| Federation (AD FS) | AD FS farm, on-premises | No | Token-signing certificate and WAP become the critical path |
| Certificate-based | Certificate authority | Partly | Does not replace password sign-in for everyone |

- PHS answers "cloud sign-in must work if the network fails".
- PTA answers "passwords must never leave the network, and no inbound ports".
- Federation answers "authentication must stay on-premises for compliance, plus remote access without VPN".
- Staged rollout moves named groups from federation to PHS or PTA without changing the tenant default.

## Connect Sync versus Cloud Sync

| Capability | Connect Sync | Cloud Sync |
|---|---|---|
| Engine | Full sync engine with connector spaces and metaverse | Lightweight provisioning agents |
| Complex transformations | Yes, declarative rules and attribute precedence | Limited |
| Multi-forest | Yes, multiple AD DS connectors joined in the metaverse | Yes, designed for it |
| Writeback | Password, group, device | Password |
| Availability | Staging-mode standby server | Multiple lightweight agents |
| Pick it when | Custom rules, device writeback, large complex estates | Simple multi-forest sync, low maintenance |

- Connect Sync: never install on a domain controller; dedicated member server; service runs as the **ADSyncMSA** gMSA.
- Connector account needs narrow rights (replicate directory changes, password reset for writeback), not Domain Admins.
- Changing OU or attribute scope needs `Start-ADSyncSyncCycle -PolicyType Initial`, not a delta cycle.
- Staging mode = import and synchronise, **no export**. Retire the old server before you disable staging on the new one.

## Directory objects and identity plumbing

| Term | Meaning | Exam angle |
|---|---|---|
| Source anchor | Immutable link between on-premises and cloud object (`ms-DS-ConsistencyGuid`) | Changing it creates a new cloud object |
| Soft match | Join on a shared attribute such as primary SMTP | Reuses existing cloud-only accounts |
| Hard match | Join on the source anchor already present | Source of truth is on-premises |
| Connector space | Per-directory view of an object | Where import and export happen |
| Metaverse | Joined, consolidated object | One identity across directories |

- UPN suffix must be a **verified domain** in the tenant and should match on-premises, otherwise users sign in as `user@tenant.onmicrosoft.com`.
- Password writeback is required for SSPR to change the on-premises password; PHS alone only flows upward.
- Group writeback puts Microsoft 365 groups into AD DS; device writeback feeds AD FS device claims.
- Cloud Sync password writeback needs the **AD Recycle Bin** enabled.

## Seamless SSO and hybrid join

- Seamless SSO uses the **AZUREADSSOACC** computer account and a Kerberos decryption key.
- Key rollover: `Update-AzureADSignedInUserOnlyCredential` on-premises, then the Entra Connect rollover task for the cloud side.
- Non-Microsoft browsers need the tenant URLs in their authentication allowlist.
- Hybrid join needs a service connection point in AD DS plus the device registration endpoint; the device gets an Entra ID device object that Conditional Access can require.

## Entra Domain Services versus self-managed DCs

| Need | Entra DS | Self-managed DCs in Azure |
|---|---|---|
| LDAP, Kerberos, NTLM, domain join | Yes, managed | Yes |
| Domain administrator or schema admin | No | Yes |
| Custom schema or DC-level GPO | No | Yes |
| Direction of sync | One way from Entra ID | You design it |
| Patching of DCs | Microsoft | You |

## Windows Hello for Business

- **Cloud Kerberos trust** needs Entra Kerberos and supported domain controllers, but no AD FS and no certificate infrastructure.
- **Key trust** stores the Hello public key in Entra ID; **certificate trust** adds a PKI and is the fit when on-premises resources or AD FS must accept Hello sign-in.
- Prerequisites: the device is Entra joined or hybrid joined, enrolment is pushed by Intune or GPO, and a TPM 2.0 plus PIN are available.
- PIN reset creates a **new Hello container and key pair** and invalidates the old keys; it needs network connectivity and Entra authentication.
- Shared devices use **FIDO2 security keys** or web sign-in; Windows Hello for Business is a per-user credential.

## Fast facts

- Forest is the AD DS **security boundary**; domain and OU are not.
- Domain Naming Master: add or remove a domain. RID Master: new account creation. Infrastructure Master: keep it off a global catalog unless every DC is a GC.
- Replication error **1311** = missing topology; check site links, subnets and connection objects.
- Event **2213** on a DFSR volume = dirty shutdown; check backlog before reinitialising SYSVOL.
- Entra Connect Health monitors the sync service; the provisioning log explains Cloud Sync decisions.
