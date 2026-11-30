<div align="center">

# AZ-802 Exam Simulator

### Windows Server Hybrid Administrator Associate - 289 questions - 3 case studies - runs entirely in the browser

[![Live site](https://img.shields.io/badge/%E2%96%B6%20Take%20the%20exam-chrismunnps.github.io-0f766e?style=for-the-badge)](https://chrismunnps.github.io/exam-sim/az-802/)
[![Questions](https://img.shields.io/badge/questions-289-2563eb?style=for-the-badge)](#-question-bank)
[![Pass mark](https://img.shields.io/badge/pass%20mark-700%20%2F%201000-7c3aed?style=for-the-badge)](#-scoring-and-review)
[![No account](https://img.shields.io/badge/signup-not%20required-16a34a?style=for-the-badge)](#-privacy)

**Live exam: https://chrismunnps.github.io/exam-sim/az-802/**

</div>

---

## Executive summary

A free, full-length practice exam for **Exam AZ-802: Windows Server Hybrid Administrator Associate**, built from the Microsoft Learn AZ-802 learning paths. It recreates the sitting closely enough to be useful: a weighted 55-question draw, a 120-minute clock, scaled scoring against the 700 pass mark, three multi-question case studies, and eight architecture diagrams used by twenty-nine items.

The bank is **289 questions** split across the five skills-measured domains: securing Windows Server and hybrid infrastructure, hybrid identity, server workloads, storage and file services, and high availability with disaster recovery. It deliberately over-covers the pairs candidates mix up - Azure File Sync versus Azure Files, DFS Replication versus Storage Replica, PHS versus PTA versus federation, Cloud Sync versus Connect Sync, Protected Users versus authentication policy silos, quorum models and witness types, replication versus backup, and Azure Backup versus Azure Site Recovery. The 2026-11 rebalance also fills the objectives a list-only bank usually misses: Group Policy scope, Central Store and ADMX/ADML, loopback and WMI filtering; DNS forwarding, split-horizon and DNSSEC; DHCP failover and reservations; Hyper-V generations, checkpoints, live migration and shielded VMs; container isolation and base images; performance and event-log monitoring; and the Windows Hello for Business trust models.

Everything runs client-side. There is no account, no install, no server, no analytics, and no network call after the page loads - scores and review history stay in the visitor's own browser.

The same seven files power both the repository and the live site, so what you test locally is exactly what is published:

> **Live site: https://chrismunnps.github.io/exam-sim/az-802/**
> Served by GitHub Pages from the portfolio repo's `exam-sim/az-802/` folder - the same seven runtime files in this repository are the deployed build.

It is an independent study tool. It is not affiliated with, endorsed by, or connected to Microsoft.

---

## Why this one is different

**It behaves like the real exam.** Fifty-five questions drawn by domain weight (14 / 12 / 11 / 9 / 9), 131 seconds each, a running clock, flag-for-review, a question palette, and submit-on-timeout. No practice-mode shortcuts unless you ask for them.

**Explanations teach, not just score.** Every item carries a rationale, a note on why each distractor fails, an exam tip, and the Microsoft Learn module and unit it came from.

**Whole-blueprint coverage.** The bank is not biased toward the easy objectives: Group Policy scope and templates, DNS forwarding and DNSSEC, DHCP failover, Hyper-V checkpoints and live migration, container isolation, performance baselines, event forwarding, Windows Hello trust models and SMB over QUIC all have dedicated items, and the answer key is balanced across A-D instead of defaulting to the first option.

**Three case studies.** Twenty-four questions hang off shared scenarios - Contoso's two-domain hybrid identity modernisation, Fabrikam's 900-server datacentre consolidation, and Tailwind Financial's tier 0 and protocol hardening - so you practise holding context across a case, the way the real exam does.

**Architecture you can actually see.** Eight inline SVG diagrams cover the hybrid identity architecture, Azure Arc management channel, Storage Migration Service flow, Azure File Sync topology, failover cluster layout, quorum and witness models, Storage Replica volumes, and Site Recovery failover. Every diagram item also restates the figure in prose, so it survives a broken image or a screen reader.

**Multi-answer items are all-or-nothing.** Fourteen "select two" questions are graded exactly as strictly as the exam grades them.

**Nine ways to drill.** Full 55, one drill per domain, five cross-domain focus drills (AD DS, hybrid, storage, security, troubleshooting), Quick 10, and an eight-question drill for each case.

**A spaced-review queue.** Wrong answers come back on a schedule instead of disappearing, so weak areas get revisited without re-running whole exams.

**Light and dark themes.** A top-bar switch, remembered per browser, following the OS until you choose. Printing always forces black-on-white.

**Keyboard-first.** `A`-`D` to answer, arrows to navigate, `F` to flag, plus a visible focus ring and a skip link.

**Genuinely offline.** Double-click the page and it works with the network unplugged. No bundler, no local server, no runtime dependencies.

---

## Exam at a glance

| | |
|---|---|
| **Certification** | Microsoft Certified: Windows Server Hybrid Administrator Associate |
| **Exam** | AZ-802 - Windows Server Hybrid Administrator Associate |
| **Questions in bank** | 289 (265 standalone + 24 case-study) |
| **Default attempt** | 55 questions, weighted by domain |
| **Time limit** | 131 seconds per question - 120 minutes for the default draw |
| **Passing score** | 700 / 1,000 (scaled from percentage correct) |
| **Review** | Every question after submission, with explanations and sources |
| **Prerequisites** | A browser. That is the whole list. |

---

## Question bank

| Domain | Bank | Standalone | Case items | Weight | 55-question draw | IDs |
|---|---:|---:|---:|---|---:|---|
| Secure Windows Server and hybrid infrastructure | 73 | 65 | 8 | 25-30% | 14 | Q1-Q65, Q282-Q289 |
| Implement and manage hybrid identity | 63 | 55 | 8 | 20-25% | 12 | Q66-Q120, Q266-Q273 |
| Manage Windows Server instances and workloads | 63 | 55 | 8 | 20-25% | 11 | Q121-Q175, Q274-Q281 |
| Implement and manage storage and file services | 45 | 45 | 0 | 15-20% | 9 | Q176-Q220 |
| Implement high availability and disaster recovery | 45 | 45 | 0 | 15-20% | 9 | Q221-Q265 |
| **Total** | **289** | **265** | **24** | | **55** | |

The official ranges overlap and sum to 95-120%, so the kit uses the midpoints normalised to 100. The draw is deterministic per domain, so every full attempt contains 14 / 12 / 11 / 9 / 9 questions and no domain can be starved by chance. Case-study items are counted inside their primary domain.

**Question mix:** 43 easy (14.9%) - 130 medium (45.0%) - 116 hard (40.1%) - 14 multi-answer (4.8%) - 29 diagram-based (10.0%) - 70 troubleshooting-tagged.

### Case studies

| Case | Questions | Scenario |
|---|---|---|
| Contoso Hybrid Modernisation | Q266-Q273 | Two-domain forest, Entra Connect Sync with PHS, non-routable UPN suffix, SSPR writeback, staging server, least-privilege connector |
| Fabrikam Datacentre Consolidation | Q274-Q281 | 900 VMware servers, two datacentres closing, 500 to Azure, 400 retained under Arc, file server consolidation, ESU and central patching |
| Tailwind Financial Services | Q282-Q289 | Tier 0 isolation, Windows LAPS, NTLM removal, SMB hardening, WDAC rollout, Kerberoasting and golden-ticket recovery |

### Diagrams

| Key | Figure | Items |
|---|---|---|
| `hybrid-identity-architecture` | AD DS to Entra Connect, PHS, PTA and AD FS paths into Entra ID | 5 |
| `arc-hybrid-management` | Connected Machine agent outbound channel, extensions and Azure control plane | 3 |
| `storage-migration-flow` | Inventory, transfer and identity cutover | 3 |
| `azure-file-sync` | Sync group, cloud endpoint, server endpoints and tiering recall | 3 |
| `failover-cluster` | Nodes, CSV, network roles and workload placement | 4 |
| `quorum-models` | Node, disk, file share and cloud witness voting | 4 |
| `storage-replica` | Source, log and destination volumes in sync and async modes | 3 |
| `asr-dr` | Replication, recovery plan groups, failover and reprotect | 4 |

---

## Cheat sheets

Five one-page A4 sheets, written from the same course snapshot as the bank:

| Sheet | Covers |
|---|---|
| `04-CHEAT-SHEET-HYBRID-IDENTITY.md` | Entra Connect versus Cloud Sync, PHS / PTA / federation, Windows Hello trust models and PIN reset, writeback, seamless SSO, Entra Domain Services, FSMO and replication errors |
| `05-CHEAT-SHEET-SECURITY.md` | PAWs and tiers, LAPS, Protected Users versus silos, gMSAs, Credential Guard, BitLocker, Group Policy scope and loopback, DNS and DHCP, SMB hardening, WDAC, Defender |
| `06-CHEAT-SHEET-ADMINISTRATION.md` | Azure Arc versus Windows Admin Center, Update Manager, Azure Migrate, Server Core, Hyper-V generations and checkpoints, containers, remote management |
| `07-CHEAT-SHEET-STORAGE.md` | SMB and permissions, SMB over QUIC, FSRM, deduplication, Storage Spaces, DFS, Azure Files, Azure File Sync, Storage Migration Service, Storage Replica |
| `08-CHEAT-SHEET-HA-DR.md` | Clustering, quorum and witnesses, Network Load Balancing versus clustering, Storage Replica versus Hyper-V Replica, Site Recovery versus Backup |

`09-CHEAT-SHEETS.html` bundles all five into a print pack - open it, press **Print all five sheets**, and each sheet lands on its own A4 page with no reflow.

---

## Run it locally

**The short version:** download the repository and double-click `index.html`.

```text
index.html        - page shell, theme bootstrap
exam.config.js    - pass mark, domains, weights, timer, focus drills
questions.js      - 289 compiled questions (the whole bank)
diagrams.js       - 8 inline SVG diagrams
app.js            - exam engine
styles.css        - shared theme, light + dark
az-loader.js      - data bootstrap and zero-setup fallback
```

No `npm install`. No build step. No web server. The page opens from `file://`, reads the compiled bank through a plain `<script>` tag, and starts.

> **Why not Markdown at runtime?** A double-clicked page is not allowed to `fetch` other local files - that rule applies to every `file://` URL. Compiling the Markdown into `questions.js` once is what makes the offline copy work with no setup prompt.

If you only want to check the bank without opening the UI, run `node tools\build-questions.mjs --check` from the authoring kit.

---

## Scoring and review

**Scaled score.** `round(correct / total * 1000)` - the same shape Microsoft uses in the score report. Thirty-nine out of fifty-five is a pass.

**Passing feels like passing.** Clearing 700 adds a five-second fireworks overlay to the score report. It is skipped automatically when the operating system asks for reduced motion, and never appears in print.

**Review everything.** After submitting, filter by all / incorrect / flagged / unanswered. Each item shows your answer, the correct answer, the full explanation, the distractor notes, the exam tip, and the source module.

**Section breakdown.** The score report charts all five domains, marks the 700 line on each bar, and links straight into the filtered review for that section.

**Print or save.** "Print full review" and "Print score report" produce clean paper layouts with the light palette forced, so a dark-mode session still prints readable black text.

**Resume safe.** An in-progress attempt is saved on every change. Close the tab, come back, and the clock and answers are where you left them.

---

## Privacy

Everything is local. The simulator writes four keys to `localStorage` and nothing else:

| Key | Holds |
|---|---|
| `az802-sim:attempt` | The in-progress attempt, for resume |
| `az802-sim:settings` | Draw size, timer, instant-feedback preference |
| `az802-sim:srs` | Spaced-review scheduling data |
| `az802-sim:theme` | Light or dark choice |

No cookies, no requests to third parties, no telemetry. Clearing site data for the page resets the simulator completely.

---

## Accessibility

- Full keyboard operation, including `A`-`D` answer keys and arrow navigation.
- Semantic landmarks, a skip link, and a polite live region for toasts.
- Visible focus rings and readable contrast in both themes.
- `prefers-reduced-motion` disables the fireworks and shortens transitions.
- Diagrams are hidden from assistive technology; every diagram question restates the figure in prose.

---

## For maintainers

The repository ships the built simulator. Authoring sources, the compiler, and the packaging scripts live in the working kit, not here.

**Pipeline**

```text
sources\sec1-security.md ... sec6-cases.md  ->  01-Build-Question-Bank.bat  ->  exam-sim\questions.js
exam-sim\ engine (local copy)               ->  02-Package-Standalone.bat   ->  verified self-contained
exam-sim\                                   ->  03-Make-Web-Copy.bat        ->  publish\az-802\ (upload folder)
cheat sheets 04-08                          ->  node tools\build-cheat-sheets.mjs  ->  09-CHEAT-SHEETS.html
```

**Publishing**

1. Copy the seven runtime files into the portfolio repo at `exam-sim/az-802/`.
2. Push to `main`; GitHub Pages deploys automatically.
3. Live at `https://chrismunnps.github.io/exam-sim/az-802/`.
4. After replacing `questions.js`, bump the reference in `index.html` so returning visitors do not keep a cached bank.

**Authoring format** (one block per question, validated on build):

```markdown
##Q266|domain=identity|topic=Contoso authentication method retention|level=easy|style=scenario|tags=hybrid,ad-ds|case=contoso-hybrid
Stem text, ending with a question mark.

- A. First option
- B. Second option
- C. Third option
- D. Fourth option

##A266
Correct: **A**

Explanation of 300+ characters that names why each distractor fails.

Exam tip: The one-line rule to remember.

Source: Module name - Unit name
```

The compiler refuses to write the bank unless every gate passes: structure, explanation length, `Exam tip`, multi-answer labelling, unique topics and stems, diagram keys, per-domain and per-case counts, the difficulty/style/multi/diagram mix, and minimum tag coverage.

---

## Sources

Written from the seven AZ-802 learning-path modules (course snapshot 2026-11): *Deploy and manage Active Directory Domain Services domain controllers*, *Implement hybrid identity with Windows Server*, *Hardening Windows Server*, *Manage Windows Server file servers and storage*, *Implement high availability and disaster recovery*, *Connect on-premises servers to Azure using Azure Arc*, and *Manage Azure updates and migration*.

Where a product has changed name or packaging, the kit follows the 2026-11 course text and flags the change in the explanation rather than the stem. Verify current behaviour on Microsoft Learn before the exam.
