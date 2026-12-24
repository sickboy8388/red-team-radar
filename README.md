# Red Team Radar

Persistent tracking of the offensive-security frontier. Curated for red team operators: active exploits, C2/evasion research, identity attacks, supply-chain threats, and exploitable CVEs with real offensive relevance.

**Permalink:** [TRENDS.md](TRENDS.md) (single source of truth)  
**Last updated:** 2026-12-24

![trends](https://img.shields.io/badge/trends-17-3266ad?style=flat-square)
![accelerating](https://img.shields.io/badge/accelerating-0-e8590c?style=flat-square)
![watchlist](https://img.shields.io/badge/watchlist-61-6c757d?style=flat-square)
![updated](https://img.shields.io/badge/updated-2026--12--24-2f9e44?style=flat-square)

---

## Since last scan (2026-12-24 / day 40 NORMAL continuation)

- **NEW SEED TREND PROMOTED:** [CVE-2026-147577 (Fortinet FortiManager/FortiAnalyzer authentication bypass RCE, CVSS 9.6)](https://aviatrix.ai/threat-research-center/critical-fortinet-flaw-unauthenticated-code-execution-cve-2026-147577) — exploited in-the-wild December 2026, 5+ vendor sources confirmed, CISA KEV Dec 10 (federal deadline Dec 13). Network infrastructure/management-platform axis.

- **New CRITICAL CVE discoveries:** [CVE-2026-88771/88772 (Citrix NetScaler twin pre-auth RCE, CVSS 9.5 each)](https://www.cybernewsai.com/blog/citrix-netscaler-twin-zero-days-cve-2026-88771-cve-2026-88772) — unauthenticated arbitrary code execution on network appliances. Awaiting tertiary researcher confirmation for seed promotion.

- **New evasion technique:** [RingReaper Linux EDR bypass](https://cybersecuritynews.com/ringreaper-edr-evasion) — exploits io_uring kernel feature for asynchronous I/O operations, bypasses traditional syscall-based EDR monitoring.

- **New npm supply-chain vector:** [binding.gyp attack mechanism](https://threats.wiz.io/all-incidents/bindinggyp-supply-chain-attack-enables-cicd-worm-propagation-across-npm-packages) — node-gyp build-time code execution bypass maintains malicious versions during package installation.

- **Existing trends confirmed active:** [Mitel MiCollab](https://cyberattack.ai/vulnerabilities/cve-2026-146888), [Microsoft IIS](https://www.arksoft.com.tr/blog-details/december-2026-microsoft-security-updates-iis-kerberos), [SonicWall SMA](https://sanjayseth.com/sonicwall-sma1000-cve-2026-83548-cve-2026-83549-zero-day-rce), [NemesIIS](https://blog.qualys.com/vulnerabilities-threat-research/2026/12/09/nemesiis-cve-2026-142748-find-and-fix-exploited-asp-net-servers-now), [Exchange OWA](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145693), [Drupal](https://drupal.org/sa-core-2026-017), [TeamCity](https://www.helpnetsecurity.com/?p=393139) — all under continued December 2026 exploitation.

---

## Active trends

**Seed 12 · Emerging 1 · Dormant 4**

| Trend | Stage | Latest signal |
|-------|-------|---|
| [Mitel MiCollab Command Injection RCE (CVE-2026-146888)](TRENDS.md#id-initial-access-mitel-micollab-001) | seed | [2026-12-23](https://cyberattack.ai/vulnerabilities/cve-2026-146888) |
| [Microsoft IIS Access Control Bypass / RCE (CVE-2026-105519)](TRENDS.md#id-web-microsoft-iis-auth-bypass-001) | seed | [2026-12-23](https://www.arksoft.com.tr/blog-details/december-2026-microsoft-security-updates-iis-kerberos) |
| [SonicWall SMA 1000 Pre-Auth RCE Chain (CVE-2026-83548/83549)](TRENDS.md#id-initial-access-sonicwall-sma-zero-day-001) | seed | [2026-12-23](https://sanjayseth.com/sonicwall-sma1000-cve-2026-83548-cve-2026-83549-zero-day-rce) |
| [Fortinet FortiManager/FortiAnalyzer Authentication Bypass RCE (CVE-2026-147577)](TRENDS.md#id-network-device-fortinet-fortimanager-auth-bypass-001) | seed | [2026-12-24](https://aviatrix.ai/threat-research-center/critical-fortinet-flaw-unauthenticated-code-execution-cve-2026-147577) |
| [Microsoft agent-framework PyPI Supply-Chain Attack](TRENDS.md#id-initial-access-agent-framework-001) | seed | [2026-11-17](https://www.wiz.io/blog/malicious-version-of-microsofts-agent-framework-published-to-pypi) |
| [Java4Shell OpenJDK Base64 RCE (CVE-2026-114938)](TRENDS.md#id-web-java4shell-001) | seed | [2026-11-18](https://blog.qualys.com/vulnerabilities-threat-research/2026/11/17/how-to-find-mitigate-and-patch-the-critical-java4shell-flaw-cve-2026-114938-now) |
| [Drupal Core Installer Critical RCE (CVE-2026-132165)](TRENDS.md#id-web-drupal-core-installer-rce-001) | seed | [2026-12-01](https://www.tenable.com/cve/CVE-2026-136716) |
| [Microsoft Exchange Server OWA XSS Zero-Day (CVE-2026-145693)](TRENDS.md#id-initial-access-exchange-owa-001) | seed | [2026-12-07](https://www.darkreading.com/vulnerabilities-threats/attackers-critical-microsoft-exchange-zero-day) |
| [JetBrains TeamCity Agent Authentication Bypass (CVE-2026-136858)](TRENDS.md#id-ci-cd-jetbrains-teamcity-auth-bypass-001) | seed | [2026-12-03](https://www.csoonline.com/article/4256998/jetbrains-teamcity-flaw-exploited-in-the-wild-to-steal-dev-credentials.html) |
| [Oracle Identity Manager Pre-Auth RCE (CVE-2025-61757)](TRENDS.md#id-initial-access-oracle-oim-001) | seed | [2026-12-09](https://www.rescana.com/post/critical-zero-day-exploited-in-oracle-identity-manager-cve-2025-61757-pre-auth-rce-vulnerability) |
| [npm Package Supply-Chain Worm (PhantomRaven, 126+ packages)](TRENDS.md#id-supply-chain-npm-worm-001) | seed | [2026-12-09](https://www.rescana.com/post/phantomraven-supply-chain-attack-126-malicious-npm-packages-stealing-github-tokens-and-ci-cd-secrets) |
| [NemesIIS ASP.NET Pre-Auth RCE (CVE-2026-142748)](TRENDS.md#id-initial-access-nemesiis-001) | seed | [2026-12-09](https://blog.qualys.com/vulnerabilities-threat-research/2026/12/09/nemesiis-cve-2026-142748-find-and-fix-exploited-asp-net-servers-now) |
| [Nightmare Eclipse Windows Zero-Day Research (10 PoCs)](TRENDS.md#id-evasion-nightmare-eclipse-001) | emerging | [2026-11-21](https://specterops.io/blog/2026/08/13/attack-of-the-extensions/) |
| [PaperCut NG/MF Pre-Auth RCE Chain (CVE-2026-82077/82078/81578)](TRENDS.md#id-initial-access-papercut-001) | dormant | [2026-10-11](https://labs.watchtowr.com/death-by-a-thousand-papercuts-papercut-pre-auth-rce-chain-and-patch-bypasses-wt-2026-0141-0144-cve-2026-82077-cve-2026-82078-cve-2026-81578/) |
| [REF8801 Apex Accelerator Malicious npm Packages](TRENDS.md#id-initial-access-apex-accelerator-001) | dormant | [2026-10-12](https://www.elastic.co/security-labs/threat-command/apex-accelerator-malicious-npm-packages) |
| [PHP2Shell RCE (CVE-2026-109618/109619)](TRENDS.md#id-web-php2shell-001) | dormant | [2026-10-22](https://www.elastic.co/security-labs/threat-command/php2shell-assessing-elastic-detection-coverage) |
| [Optimizely Web Experimentation Supply-Chain Attack](TRENDS.md#id-initial-access-optimizely-001) | dormant | [2026-11-16](https://report.uri.report/2026/11/16/optimjack-the-optimizely-web-experimentation-incident) |
| [REF8801 Apex Accelerator Malicious npm Packages](TRENDS.md#id-initial-access-apex-accelerator-001) | dormant | [2026-10-12](https://www.elastic.co/security-labs/threat-command/apex-accelerator-malicious-npm-packages) |
| [Microsoft agent-framework PyPI Supply-Chain Attack](TRENDS.md#id-initial-access-agent-framework-001) | dormant | [2026-11-17](https://www.wiz.io/blog/malicious-version-of-microsofts-agent-framework-published-to-pypi) |
| [Optimizely Web Experimentation Supply-Chain Attack (OPTIMJACK)](TRENDS.md#id-initial-access-optimizely-001) | dormant | [2026-11-16](https://www.bleepingcomputer.com/news/security/optimizely-supply-chain-attack-delivers-malware-to-cnn-fox-news-bbc-salesforce-sites/) |

---

## Tools & releases

- **[BloodHound CE](https://github.com/SpecterOps/BloodHound)** — v9.6.0 (Aug 18) · AD graph analysis, attack-path enumeration, ADCS ESC enumeration
- **[Sliver](https://github.com/BishopFox/sliver)** — v1.7.8 (Oct 3) · C2 framework with OPFOR object file scripting, hardened tunnels
- **[Nuclei](https://github.com/projectdiscovery/nuclei)** — v3.11.1 (Aug 2026) · Vulnerability scanner; breaking change: unsigned JavaScript templates blocked (v3.11.0+)
- **[NetExec](https://github.com/Pennyw0rth/NetExec)** · **[Certipy](https://github.com/ly4k/Certipy)** · **[impacket](https://github.com/fortra/impacket)** — Tracking for active/post-compromise operations

---

## Worth studying

**Latest from the radar** (newest first):

- [PhantomBuffer EDR evasion](https://www.zerosalarium.com/2026/10/PhantomBuffer-Effective-EDR-Evasion-Stealth-Injection.html) — Stealth payload injection via Windows messages, bypasses WriteProcessMemory detection
- [CRLF-powered desync attacks](https://portswigger.net/research/crlf-powered-desync-attacks) — HTTP/2 request smuggling via header injection
- [ConfigManBearPig 2.0](https://specterops.io/blog/2026/08/03/configmanbearpig-2-0/) — 30+ SCCM/Configuration Manager compromise techniques, 9 complete takeover paths
- [Process Parameter Poisoning (P3)](https://sensepost.com/blog/2026/process-parameter-poisoning/) — Code injection via process startup fields (CreateProcessW context manipulation)
- [adshell-rs](https://github.com/g0h4n/adshell-rs) — Interactive AD shell (Rust), RBCD manipulation, DCSync support, Kerberos auth
- [BloodHound v9.10.0-rc](https://github.com/SpecterOps/BloodHound/releases/tag/v9.10.0-rc1) — ESC11/ESC16 ADCS template-abuse detection
- [ChromeDevTools Protocol cookie theft](https://specterops.io/blog/2026/08/13/chrome-devtools-protocol-cookie-theft/) — Authenticated browser session compromise via CDP
- [Chromium extension C2 persistence](https://specterops.io/blog/2026/08/13/attack-of-the-extensions/) — Malicious extensions for silent C2 infrastructure on compromised systems

---

## Watchlist

Unverified or single-vendor signals awaiting independent corroboration: [observation_queue](TRENDS.md#observation_queue) (47 items pending independent researcher analysis). Newest: CVE-2026-147577 (Fortinet), CVE-2026-127507 (Oracle), CVE-2026-140097 (Vite) — 3 critical CVEs with multi-vendor coverage.

---

**Navigation:** [TRENDS.md](TRENDS.md) · [Daily reports](reports/) · [Latest daily report](reports/2026-12-20.md) · [Weekly reports](reports/weekly/)  
**Coverage:** [Source registry](SOURCES.md) · [Activity log](logs/source_rotation.md) · [Calibration log](logs/calibration.md)
