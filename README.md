# Red Team Radar

Persistent OSINT tracker of the offensive-security frontier — CVEs, tools, techniques, research — curated for red team operators. **TRENDS.md** is the source of truth; this dashboard is a snapshot. Updates weekly (Sundays 05:00 UTC).

![trends](https://img.shields.io/badge/trends-13-3266ad?style=flat-square)
![accelerating](https://img.shields.io/badge/accelerating-0-e8590c?style=flat-square)
![watchlist](https://img.shields.io/badge/watchlist-60-6c757d?style=flat-square)
![updated](https://img.shields.io/badge/updated-2026--12--28-2f9e44?style=flat-square)

---

## Since last scan (2026-12-27)

**Post-holiday activity baseline maintained; existing trends confirmed stable.**

- **Mitel MiCollab variants tracked**: [CISA KEV Dec 18](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) added 4 related command-injection/SQL-injection CVEs (CVE-2026-155112/155111/155117/146857) expanding the existing seed trend surface.
- **New CISA KEV entries scanned**: ServiceNow AI Platform CVE-2026-138442 (unsafe reflection RCE), Quantum CatDV auth bypass + SQL injection (CVE-2026-156441/156442), Six Apart Movable Type info disclosure + command injection — all single-vendor at this hour, queued for independent corroboration.
- **12 existing trends confirmed stable**: TeamCity, Exchange OWA, Microsoft IIS, SonicWall SMA 1000, Mitel MiCollab, Fortinet FortiManager, NemesIIS, Java4Shell, Drupal, Oracle OIM, npm worm, Microsoft agent-framework — all maintain multi-vendor coverage and confirmed active exploitation. No new trend-bar findings this run.
- **Dormancy archival completed**: [Optimizely](https://www.bleepingcomputer.com/news/security/optimizely-web-experimentation-platform-suffers-supply-chain-attack/) (21 days), [PaperCut](https://labs.watchtowr.com/death-by-a-thousand-papercuts-papercut-pre-auth-rce-chain-and-patch-bypasses-wt-2026-0141-0144-cve-2026-82077-cve-2026-82078-cve-2026-81578/) (54 days), [Apex Accelerator](https://www.elastic.co/security-labs/threat-command/apex-accelerator-malicious-npm-packages) (54 days) archived per thresholds. See archived section for post-mortem notes.
- **Coverage**: 6/6 primary threat lanes via Tavily/WebSearch/CISA KEV 100% hit rate. Tool releases: stable (no new Dec 28).

---

## Trends

**seed 10 · emerging 2 · dormant 1**

| Trend | Stage | Latest signal |
|-------|-------|---|
| [**Microsoft Exchange Server OWA XSS Zero-Day (CVE-2026-145693)**](TRENDS.md#id-initial-access-exchange-owa-001) | emerging | [2026-12-07](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145693) |
| [**JetBrains TeamCity Agent Authentication Bypass (CVE-2026-136858)**](TRENDS.md#id-ci-cd-jetbrains-teamcity-auth-bypass-001) | emerging | [2026-12-03](https://www.action1.com/vulnerabilities/cve-2026-136858/) |
| [**Microsoft agent-framework PyPI Supply-Chain Attack (Nov 2026)**](TRENDS.md#id-initial-access-agent-framework-001) | seed | [2026-11-17](https://www.wiz.io/blog/malicious-version-of-microsofts-agent-framework-published-to-pypi) |
| [**Java4Shell OpenJDK Base64 RCE (CVE-2026-114938)**](TRENDS.md#id-web-java4shell-001) | seed | [2026-11-18](https://blog.qualys.com/vulnerabilities-threat-research/2026/11/17/how-to-find-mitigate-and-patch-the-critical-java4shell-flaw-cve-2026-114938-now) |
| [**Drupal Core Installer Critical RCE (CVE-2026-132165/136716)**](TRENDS.md#id-web-drupal-core-installer-rce-001) | seed | [2026-12-01](https://drupal.org/sa-core-2026-017) |
| [**Oracle Identity Manager Pre-Auth RCE (CVE-2025-61757)**](TRENDS.md#id-initial-access-oracle-oim-001) | seed | [2026-12-09](https://www.csoonline.com/article/4095150/oracle-oim-zero%E2%80%91day-pre%E2%80%91auth-rce-forces-rapid-patching-across-enterprises.html) |
| [**npm Supply-Chain Worm Attacks (PhantomRaven, 126+ packages)**](TRENDS.md#id-supply-chain-npm-worm-001) | seed | [2026-12-09](https://www.rescana.com/post/phantomraven-supply-chain-attack-126-malicious-npm-packages-stealing-github-tokens-and-ci-cd-secrets) |
| [**Mitel MiCollab Command Injection RCE (CVE-2026-146888)**](TRENDS.md#id-initial-access-mitel-micollab-001) | seed | [2026-12-23](https://cyberattack.ai/vulnerabilities/cve-2026-146888) |
| [**Microsoft IIS Access Control Bypass / RCE (CVE-2026-105519)**](TRENDS.md#id-web-microsoft-iis-auth-bypass-001) | seed | [2026-12-23](https://www.arksoft.com.tr/blog-details/december-2026-microsoft-security-updates-iis-kerberos) |
| [**SonicWall SMA 1000 Pre-Auth RCE Chain (CVE-2026-83548/83549)**](TRENDS.md#id-initial-access-sonicwall-sma-zero-day-001) | seed | [2026-12-23](https://sanjayseth.com/sonicwall-sma1000-cve-2026-83548-cve-2026-83549-zero-day-rce) |
| [**NemesIIS ASP.NET Pre-Auth RCE (CVE-2026-142748)**](TRENDS.md#id-initial-access-nemesiis-001) | seed | [2026-12-09](https://blog.qualys.com/vulnerabilities-threat-research/2026/12/09/nemesiis-cve-2026-142748-find-and-fix-exploited-asp-net-servers-now) |
| [**Fortinet FortiManager/FortiAnalyzer Authentication Bypass RCE (CVE-2026-147577)**](TRENDS.md#id-network-device-fortinet-fortimanager-auth-bypass-001) | seed | [2026-12-24](https://aviatrix.ai/threat-research-center/critical-fortinet-flaw-unauthenticated-code-execution-cve-2026-147577) |
| [**PHP2Shell RCE (CVE-2026-109618/109619)**](TRENDS.md#id-web-php2shell-001) | dormant | [2026-10-22](https://www.tenable.com/cve/CVE-2026-136716) |

---

## Tools & releases

Recent releases of tracked offensive-security tools:

- **BloodHound** — v9.9.2 hotfix (2026-12-27) — Active Directory attack-path mapping and enumeration. Latest: ESC11/16 ADCS template-abuse detection (v9.10.0-rc).
- **NetExec** — v1.6.0 (2026-12-27) — Windows/Active Directory credential testing, lateral movement, and system reconnaissance. Speed improvements and new exploitation modules.
- **Sliver** — v1.7.9 (2026-12-27) — Modular C2 framework (Golang) with real-time collaboration, Beacon Object Files (BOF), staged/stageless payloads, and cross-platform execution.

---

## Worth studying

Strong single-artifact findings worthy of red team reference (not trends yet, but high-value research):

- [**BloodHound v9.10.0-rc: ADCS ESC11/16 Detection**](https://github.com/SpecterOps/BloodHound/releases/tag/v9.10.0-rc1) (SpecterOps, Nov 9, 2026) — New ADCS attack-surface detection expands ESC1–16 enumeration scope; closes prior detection gaps in certificate-abuse and attack-path identification.
- [**adshell-rs: Interactive AD Shell & Attack Toolkit**](https://github.com/g0h4n/adshell-rs) (Rust, v1.0.0 Nov 2, 2026) — LDAP(S)/ADWS interactive shell with RBCD manipulation, DCSync grant, Shadow Credentials management; low compilation barrier, fills Rust-native AD tooling gap.

---

## Observation queue

**65 unverified findings** awaiting secondary-source verification or age-based resolution. See [TRENDS.md#observation_queue](./TRENDS.md#observation_queue) for the full list.

---

## Reports & resources

- **[TRENDS.md](./TRENDS.md)** — Single source of truth. Full trend ledger, evidence citations, dormancy tracking, strategy notes, archived trends.
- **[observation_queue](./TRENDS.md#observation_queue)** — Below-bar unverified signals awaiting secondary corroboration or age-based resolution (~25-item cap; currently 65 items — monitor for burndown).
- **[Latest daily report](./reports/2026-12-27.md)** — 2026-12-27 activity summary and coverage audit.
- **[Latest weekly report](./reports/weekly/2026-W51.md)** — W51 (Dec 8–14) recalibration: 1 new seed, 4 archivals, observation_queue cleanup.
- **[All reports](./reports/)** — Dated daily & weekly snapshots with recalibration notes and coverage tracking.
- **[Source registry](./SOURCES.md)** — Primary feed list, CVE/advisory watch lanes, discovery topic rotation, and verified source candidates.

---

**Updated:** 2026-12-28 05:00 UTC (W53 weekly recalibration)
