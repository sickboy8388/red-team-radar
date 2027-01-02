# Red Team Radar

Persistent OSINT tracker of the offensive-security frontier — CVEs, tools, techniques, research — curated for red team operators. **TRENDS.md** is the source of truth; this dashboard is a snapshot. Updated daily with autonomous scanning; major changes detected and reported in real-time.

![trends](https://img.shields.io/badge/trends-13-3266ad?style=flat-square)
![accelerating](https://img.shields.io/badge/accelerating-0-e8590c?style=flat-square)
![watchlist](https://img.shields.io/badge/watchlist-~74-6c757d?style=flat-square)
![updated](https://img.shields.io/badge/updated-2027--01--02-2f9e44?style=flat-square)

---

## Since last scan (2027-01-02)

**Post-holiday baseline; 1 new CISA KEV entry; all 12 seed/emerging trends stable.**

- **Post-holiday baseline maintained**: All 12 seed/emerging trends ([TeamCity](TRENDS.md#id-ci-cd-jetbrains-teamcity-auth-bypass-001), [Exchange OWA](TRENDS.md#id-initial-access-exchange-owa-001), [Microsoft IIS](TRENDS.md#id-web-microsoft-iis-auth-bypass-001), [SonicWall SMA 1000](TRENDS.md#id-initial-access-sonicwall-sma-zero-day-001), [Mitel MiCollab](TRENDS.md#id-initial-access-mitel-micollab-001), [Fortinet FortiManager](TRENDS.md#id-network-device-fortinet-fortimanager-auth-bypass-001), [NemesIIS](TRENDS.md#id-initial-access-nemesiis-001), [Java4Shell](TRENDS.md#id-web-java4shell-001), [Drupal](TRENDS.md#id-web-drupal-core-installer-rce-001), [Oracle OIM](TRENDS.md#id-initial-access-oracle-oim-001), [npm worms](TRENDS.md#id-supply-chain-npm-worm-001), [Microsoft agent-framework](TRENDS.md#id-initial-access-agent-framework-001)) confirmed stable under sustained vendor coverage. No new seed promotions.
- **WebSearch 6/6 threat lanes complete**: All critical threat searches (CVE, pre-auth RCE, C2 framework, EDR evasion, Kerberos relay, npm supply-chain) completed Jan 2; post-holiday archives show no new offensive-security research or tool releases identified.
- **CISA KEV +1 entry**: [CVE-2026-160777 (Halo Service Solutions, Dec 31)](https://www.cisa.gov/known-exploited-vulnerabilities-catalog), infrastructure/application axis, single vendor. Awaiting secondary researcher analysis for context.
- **NVD blocker persistent**: [NVD REST API blocker (5+ runs)](TRENDS.md#blockers) continues; mitigation via CISA KEV web interface + WebSearch threat feeds. No new access constraints. See [reports/2027-01-02.md](reports/2027-01-02.md).

---

## Trends

**seed 10 · emerging 2 · dormant 1**

| Trend | Stage | Latest signal |
|-------|-------|---|
| [**Microsoft Exchange Server OWA XSS Zero-Day (CVE-2026-145693)**](TRENDS.md#id-initial-access-exchange-owa-001) | emerging | [2026-12-07](https://www.darkreading.com/vulnerabilities-threats/attackers-critical-microsoft-exchange-zero-day) |
| [**JetBrains TeamCity Agent Authentication Bypass (CVE-2026-136858)**](TRENDS.md#id-ci-cd-jetbrains-teamcity-auth-bypass-001) | emerging | [2026-12-03](https://www.csoonline.com/article/4256998/jetbrains-teamcity-flaw-exploited-in-the-wild-to-steal-dev-credentials.html) |
| [**Microsoft agent-framework PyPI Supply-Chain Attack (Nov 2026)**](TRENDS.md#id-initial-access-agent-framework-001) | seed | [2026-11-17](https://www.endorlabs.com/learn/agent-framework-compromised-software-supply-chain-attack) |
| [**Java4Shell OpenJDK Base64 RCE (CVE-2026-114938)**](TRENDS.md#id-web-java4shell-001) | seed | [2026-11-18](https://blog.rankiteo.com/java4shell/) |
| [**Drupal Core Installer Critical RCE (CVE-2026-132165)**](TRENDS.md#id-web-drupal-core-installer-rce-001) | seed | [2026-12-01](https://www.tenable.com/cve/CVE-2026-136716) |
| [**Oracle Identity Manager Pre-Auth RCE (CVE-2025-61757)**](TRENDS.md#id-initial-access-oracle-oim-001) | seed | [2026-12-09](https://www.rescana.com/post/critical-zero-day-exploited-in-oracle-identity-manager-cve-2025-61757-pre-auth-rce-vulnerability) |
| [**npm Supply-Chain Worm Attacks (PhantomRaven, 126+ packages)**](TRENDS.md#id-supply-chain-npm-worm-001) | seed | [2026-12-09](https://www.rescana.com/post/phantomraven-supply-chain-attack-126-malicious-npm-packages-stealing-github-tokens-and-ci-cd-secrets) |
| [**Mitel MiCollab Command Injection RCE (CVE-2026-146888)**](TRENDS.md#id-initial-access-mitel-micollab-001) | seed | [2026-12-23](https://cyberattack.ai/vulnerabilities/cve-2026-146888) |
| [**Microsoft IIS Access Control Bypass / RCE (CVE-2026-105519)**](TRENDS.md#id-web-microsoft-iis-auth-bypass-001) | seed | [2026-12-23](https://www.arksoft.com.tr/blog-details/december-2026-microsoft-security-updates-iis-kerberos) |
| [**SonicWall SMA 1000 Pre-Auth RCE Chain (CVE-2026-83548/83549)**](TRENDS.md#id-initial-access-sonicwall-sma-zero-day-001) | seed | [2026-12-23](https://sanjayseth.com/sonicwall-sma1000-cve-2026-83548-cve-2026-83549-zero-day-rce) |
| [**NemesIIS ASP.NET Pre-Auth RCE (CVE-2026-142748)**](TRENDS.md#id-initial-access-nemesiis-001) | seed | [2026-12-09](https://blog.qualys.com/vulnerabilities-threat-research/2026/12/09/nemesiis-cve-2026-142748-find-and-fix-exploited-asp-net-servers-now) |
| [**Fortinet FortiManager/FortiAnalyzer Authentication Bypass RCE (CVE-2026-147577)**](TRENDS.md#id-network-device-fortinet-fortimanager-auth-bypass-001) | seed | [2026-12-24](https://aviatrix.ai/threat-research-center/critical-fortinet-flaw-unauthenticated-code-execution-cve-2026-147577) |
| [**PHP2Shell RCE (CVE-2026-109618/109619)**](TRENDS.md#id-web-php2shell-001) | dormant | [2026-10-22](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) |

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

**74 unverified findings** awaiting secondary-source verification or age-based resolution. See [TRENDS.md#observation_queue](./TRENDS.md#observation_queue) for the full list.

---

## Reports & resources

- **[TRENDS.md](./TRENDS.md)** — Single source of truth. Full trend ledger, evidence citations, dormancy tracking, strategy notes, archived trends.
- **[observation_queue](./TRENDS.md#observation_queue)** — Below-bar unverified signals awaiting secondary corroboration or age-based resolution (~25-item cap; currently 74 items — monitor for burndown).
- **[Latest daily report](./reports/2026-12-31.md)** — 2026-12-31 year-end activity summary and coverage audit.
- **[Latest weekly report](./reports/weekly/2026-W52.md)** — Weekly recalibration schedule.
- **[All reports](./reports/)** — Dated daily & weekly snapshots with recalibration notes and coverage tracking.
- **[Source registry](./SOURCES.md)** — Primary feed list, CVE/advisory watch lanes, discovery topic rotation, and verified source candidates.

---

**Updated:** 2026-12-30 06:09 UTC (Daily autonomous scan)
