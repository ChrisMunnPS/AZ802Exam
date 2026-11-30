# AZ-802 cheat sheet 2/5 - Windows Server security

*One page. Facts snapshot 2026-11; verify current behaviour on Microsoft Learn before the exam.*

## Privileged access: pick the right control

| Control | What it actually does | When it is the answer |
|---|---|---|
| Privileged access workstation (PAW) | Hardened, separately managed device used only for tier 0 work | Stop a compromised daily laptop from administering DCs |
| ESAE administrative forest | Separate forest for tier 0 accounts and DCs, one-way trust | Hard security boundary around tier 0 |
| Protected Users | Global: blocks NTLM, Digest, CredSSP, unconstrained delegation, cached verifiers | Strict, domain-wide restriction is acceptable |
| Authentication policy silo | Scoped: binds accounts to hosts, ticket lifetime, NTLM denial | Restrict a named group of admins only |
| Tiered administration | Tier 0/1/2 control paths plus segmentation | Prevent lower-tier hosts reaching higher-tier interfaces |

- A forest, not an OU, is the AD DS security boundary.
- Delegation beats membership: give Reset Password on the tier 2 OU, not Account Operators.
- PIM removes standing roles with time-bound activation, approval, MFA and justification.

## Local administrator passwords

| Item | Windows LAPS |
|---|---|
| Entra-joined device | Password stored in Microsoft Entra ID, read from Intune with the **Local admin password** permission |
| Domain-joined / hybrid server | Password stored in **AD DS**; hybrid join does not move it to Entra |
| Rotation | Policy-managed age, length and complexity |
| Encrypted password in AD DS | Reader needs both the password attribute and the encryption key permission |
| One-time use | Post-authentication actions reset the password and can sign the account out |

## Service accounts and secrets

| Account | Password managed by | Use it when |
|---|---|---|
| gMSA | AD DS, rotated automatically, 240 characters | Multiple hosts, Kerberos, no manual rotation |
| Standalone MSA | Local computer | Single server, no domain identity |
| Domain user | People | Only when the app cannot use a gMSA |
| Built-in Administrator | Nobody | Never; disable it and use LAPS |

- gMSA plus AES defeats Kerberoasting; monitor event **4769** for anomalous service ticket volume.
- AS-REP roasting needs **Do not require Kerberos preauthentication**; find those accounts and enable it.
- DCSync abuses **DS-Replication-Get-Changes-All**; audit who holds it and watch event **4662**.
- Golden ticket recovery = reset **krbtgt twice**, with replication between resets.

## Credential and platform protection

- Credential Guard: virtualization-based isolation of LSA secrets; stops pass-the-hash, not disk theft.
- BitLocker is per volume: encrypt OS, data and log volumes that hold directory data; escrow recovery keys in AD DS (schema extension plus policy).
- Network unlock needs the certificate on clients and DCs, the right OIDs, and working DNS.
- Kernel DMA Protection needs UEFI Secure Boot plus an IOMMU.
- WDAC: audit mode first, refine publisher rules, then enforce. Never widen to whole folders.

## SMB and network hardening

| Control | Protects | Note |
|---|---|---|
| SMB signing | Integrity, relay resistance | No confidentiality |
| SMB encryption | Confidentiality in transit | SMB 3.0+ only; can be set per share |
| SMB 1.0 removal | Attack surface | `Disable-WindowsOptionalFeature -Online -FeatureName SMB1Protocol` |
| Firewall profile rules | Reachability | One protocol working and another failing usually means the active profile |
| Dropped packet logging | Evidence | Enable per active profile before you blame the app |

- Share permission x NTFS permission = the stricter wins. Tighten both layers.
- NTLM removal: audit, inventory, exempt the named apps, then block in stages.
- Microsoft Entra Password Protection on-premises needs a proxy service plus a DC agent per forest.

## Defender and baselines

- ASR and Controlled folder access: pilot in **audit mode**, review events, then enforce with narrow exclusions.
- Onboarding package is tenant-specific and can expire; a stale blob shows as inactive in the portal.
- Live response can isolate a device while keeping it powered for memory capture.
- Security Compliance Toolkit and **Policy Analyzer** diff current GPOs against the Microsoft baseline.
- Advanced audit subcategories are ignored unless **Force audit policy subcategory settings to override** is enabled.
- Certificate template abuse: remove **Enrollee Supplies Subject**, restrict enrolment, revoke issued certificates.

## Group Policy, DNS and DHCP

- Central Store: ADMX in `PolicyDefinitions` under SYSVOL, matching ADML in its language folder; every admin then edits one template set.
- Closest link wins; **Enforced** overrides inheritance and cannot be blocked; loopback **Merge** keeps user policy, **Replace** discards it; WMI filters are evaluated on the client.
- Split-horizon DNS serves separate internal and public zones; conditional forwarders need recursion; DNSSEC validation needs a trust anchor matching the zone's key-signing key.
- DHCP **load balance** keeps both servers active; **hot standby** reserves a partner scope. A reservation binds a MAC; an exclusion withholds a range.
- Authorise DHCP servers in AD DS, and name allowed secondaries on zone transfers, never "any server".

## Fast facts

- Event **4740** = account locked out; correlate with **4625** on the source device.
- Event **4624**/**4634** = successful logon/logoff; **4768**/**4769** = Kerberos tickets.
- Just-in-time VM access keeps management ports closed except during an approved window.
- Credential Guard is not disk encryption; BitLocker is not credential isolation.
