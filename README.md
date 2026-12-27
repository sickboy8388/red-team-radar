# Red Team Radar

![trends](https://img.shields.io/badge/trends-17-3266ad?style=flat-square)
![accelerating](https://img.shields.io/badge/accelerating-0-e8590c?style=flat-square)
![watchlist](https://img.shields.io/badge/watchlist-60-6c757d?style=flat-square)
![updated](https://img.shields.io/badge/updated-2026--12--27-2f9e44?style=flat-square)

Persistent state tracker for the offensive-security frontier — tools, releases, techniques, advisories, and research. Curated for red team operators. **TRENDS.md** is the ledger; README and reports are derived.

## Since last scan (2026-12-26)

- **NORMAL activity** (post-holiday period continues, 2026-12-27) — WebSearch 6/6 primary threat lanes completed; 4 NEW unverified findings queued (node-ipc npm, EDRSilencer abuse, C2Looper v2, Oktos agentic C2). All 12 seed trends confirmed stable. → [reports/2026-12-27.md](reports/2026-12-27.md)
- **Active exploitation confirmed** — 12 seed trends continued under active exploitation through end-of-year (Mitel MiCollab CVE-2026-146888, Microsoft IIS CVE-2026-105519, SonicWall SMA 1000 CVE-2026-83548/83549, NemesIIS CVE-2026-142748, Exchange OWA CVE-2026-145693, Drupal RCE, TeamCity CVE-2026-136858, Oracle OIM, Java4Shell, Drupal Core Installer, Optimizely, Fortinet FortiManager CVE-2026-147577).
- **Tool releases** — 3 new releases detected: NetExec v1.6.0, Sliver v1.7.9, BloodHound v9.9.2.
- **Observation queue growing** — 60 items (+4 today); watch for secondary researcher analysis on queued findings. Elevated activity expected Dec 28–31 (year-end patch surge peak).

---

## Trends

Seed 12 · Emerging 0 · Accelerating 0 · Dormant 4

| Trend | Stage | Latest signal |
|-------|-------|---|
| [**Optimizely Web Experimentation Supply-Chain Attack (CVE-2026-OPTIMJACK, Nov 2026)**](TRENDS.md#initial_access_optimizely_001) | `dormant` | [2026-11-16](https://report.uri.report/2026/11/16/optimjack-the-optimizely-web-experimentation-incident) |
| [**PHP2Shell RCE (CVE-2026-109618/109619)**](TRENDS.md#web_php2shell_001) | `dormant` | [2026-10-22](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) |
| [**REF8801 Apex Accelerator Malicious npm Packages**](TRENDS.md#initial_access_apex_accelerator_001) | `dormant` | [2026-10-12](https://www.elastic.co/security-labs/threat-command/apex-accelerator-malicious-npm-packages) |
| [**PaperCut NG/MF Pre-Auth RCE Chain (CVE-2026-82077/82078/81578)**](TRENDS.md#initial_access_papercut_001) | `dormant` | [2026-10-11](#) |
| [**Fortinet FortiManager/FortiAnalyzer Authentication Bypass RCE (CVE-2026-147577)**](TRENDS.md#network_device_fortinet_fortimanager_auth_bypass_001) | `seed` | [2026-12-24](https://aviatrix.ai/threat-research-center/critical-fortinet-flaw-unauthenticated-code-execution-cve-2026-147577) |
| [**Mitel MiCollab Command Injection RCE (CVE-2026-146888)**](TRENDS.md#initial_access_mitel_micollab_001) | `seed` | [2026-12-23](https://cyberattack.ai/vulnerabilities/cve-2026-146888) |
| [**Microsoft IIS Access Control Bypass / RCE (CVE-2026-105519)**](TRENDS.md#web_microsoft_iis_auth_bypass_001) | `seed` | [2026-12-23](https://www.arksoft.com.tr/blog-details/december-2026-microsoft-security-updates-iis-kerberos) |
| [**SonicWall SMA 1000 Pre-Auth RCE Chain (CVE-2026-83548/83549)**](TRENDS.md#initial_access_sonicwall_sma_zero_day_001) | `seed` | [2026-12-23](https://sanjayseth.com/sonicwall-sma1000-cve-2026-83548-cve-2026-83549-zero-day-rce) |
| [**Oracle Identity Manager Pre-Auth RCE (CVE-2025-61757)**](TRENDS.md#initial_access_oracle_oim_001) | `seed` | [2026-12-09](https://www.csoonline.com/article/4095150/oracle-oim-zero%E2%80%91day-pre%E2%80%91auth-rce-forces-rapid-patching-across-enterprises.html) |
| [**npm Package Supply-Chain Worm Attacks (PhantomRaven, Chaos Packages)**](TRENDS.md#supply_chain_npm_worm_001) | `seed` | [2026-12-09](https://www.secpod.com/blog/worm-in-the-code-npm-supply-chain-attack-compromises-40-packages) |
| [**NemesIIS ASP.NET Pre-Auth RCE (CVE-2026-142748)**](TRENDS.md#initial_access_nemesiis_001) | `seed` | [2026-12-09](https://blog.qualys.com/vulnerabilities-threat-research/2026/12/09/nemesiis-cve-2026-142748-find-and-fix-exploited-asp-net-servers-now) |
| [**Microsoft Exchange Server OWA XSS Zero-Day (CVE-2026-145693)**](TRENDS.md#initial_access_exchange_owa_001) | `seed` | [2026-12-07](https://thehackernews.com/2026/12/new-microsoft-exchange-zero-day-cve.html) |
| [**JetBrains TeamCity Agent Authentication Bypass (CVE-2026-136858)**](TRENDS.md#ci_cd_jetbrains_teamcity_auth_bypass_001) | `seed` | [2026-12-03](https://www.helpnetsecurity.com/?p=393139) |
| [**Drupal Core Installer Critical RCE (CVE-2026-132165)**](TRENDS.md#web_drupal_core_installer_rce_001) | `seed` | [2026-12-01](https://www.tenable.com/cve/CVE-2026-136716) |
| [**Java4Shell OpenJDK Base64 RCE (CVE-2026-114938, Nov 2026)**](TRENDS.md#web_java4shell_001) | `seed` | [2026-11-18](https://www.jenkins.io/security/advisory/2026-05-27/) |
| [**Microsoft agent-framework PyPI Supply-Chain Attack (Nov 2026)**](TRENDS.md#initial_access_agent_framework_001) | `seed` | [2026-11-17](https://www.wiz.io/blog/malicious-version-of-microsofts-agent-framework-published-to-pypi) |

---

## Tools & releases

- **BloodHound** — [github.com/SpecterOps/BloodHound](https://github.com/SpecterOps/BloodHound) · Latest: v9.9.2 (Dec 27, 2026)
- **NetExec** — [github.com/Pennyw0rth/NetExec](https://github.com/Pennyw0rth/NetExec) · Latest: v1.6.0 (Dec 27, 2026)
- **Certipy** — [github.com/ly4k/Certipy](https://github.com/ly4k/Certipy)
- **Nuclei** — [github.com/projectdiscovery/nuclei](https://github.com/projectdiscovery/nuclei)
- **Sliver** — [github.com/BishopFox/sliver](https://github.com/BishopFox/sliver) · Latest: v1.7.9 (Dec 27, 2026)
- **Mythic** — [github.com/its-a-feature/Mythic](https://github.com/its-a-feature/Mythic)
- **impacket** — [github.com/fortra/impacket](https://github.com/fortra/impacket)

---

## Worth studying

- 2026-12-24 — [RingReaper EDR Evasion Technique](https://cybersecuritynews.com/ringreaper-edr-evasion) — Linux io_uring kernel feature exploitation for EDR bypass.
- 2026-11-13 — [BloodHound v9.10.0-rc: ESC11/16 ADCS Detection](https://github.com/SpecterOps/BloodHound/releases/tag/v9.10.0-rc1) — New ADCS attack-surface detection expands identity-axis tooling.
- 2026-11-05 — [adshell-rs: Interactive AD Shell & Attack Toolkit](https://github.com/g0h4n/adshell-rs) — Rust-native AD attack tool consolidating 100+ techniques.

---

## Resources

- **[TRENDS.md](TRENDS.md)** — Authoritative ledger (trends, observation_queue, study_shelf, blockers).
- **[observation_queue](TRENDS.md#observation_queue)** — Unverified signals awaiting promotion (60 items).
- **[reports/](reports/)** — Daily & weekly run logs.
- **[Latest daily](reports/2026-12-27.md)** — 2026-12-27 scan summary (normal activity, post-holiday period).
- **[Blockers](TRENDS.md#blockers)** — Access & infrastructure issues.

---

*Auto-generated from TRENDS.md. Last scan: 2026-12-27 (NORMAL activity, elevated post-holiday period).*

