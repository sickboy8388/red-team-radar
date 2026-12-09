# Red Team Radar

Persistent tracking of the offensive-security frontier. Curated for red team operators: active exploits, C2/evasion research, identity attacks, supply-chain threats, and exploitable CVEs with real offensive relevance.

**Permalink:** [TRENDS.md](TRENDS.md) (single source of truth)  
**Last updated:** 2026-12-09

![trends](https://img.shields.io/badge/trends-15-3266ad?style=flat-square)
![seed](https://img.shields.io/badge/seed-6-9c27b0?style=flat-square)
![emerging](https://img.shields.io/badge/emerging-1-ff9800?style=flat-square)
![watchlist](https://img.shields.io/badge/watchlist-45-6c757d?style=flat-square)
![updated](https://img.shields.io/badge/updated-2026--12--09-2f9e44?style=flat-square)

---

## Since last scan (2026-12-09 / high-activity tier day 2)

- **Oracle Identity Manager pre-auth RCE (CVE-2025-61757)** — [CSO Online](https://www.csoonline.com/article/4095150/oracle-oim-zero%E2%80%91day-pre%E2%80%91auth-rce-forces-rapid-patching-across-enterprises.html) discovery by Searchlight Cyber: pre-authenticated remote code execution via Groovy-script compile endpoint. CVSS 9.8, actively exploited. Multi-vendor coverage confirms high-impact identity infrastructure compromise. Seeded `initial-access-oracle-oim-001`.

- **npm supply-chain worm (PhantomRaven)** — [Rescana](https://www.rescana.com/post/phantomraven-supply-chain-attack-126-malicious-npm-packages-stealing-github-tokens-and-ci-cd-secrets) analysis: 126+ malicious npm packages (86k+ downloads) with self-propagating worm payload stealing GitHub tokens, npm tokens, CI/CD secrets. Multi-vendor tracking (SecPod, StepSecurity) confirms active exploitation. Seeded `supply-chain-npm-worm-001`.

- **Continuing HIGH-activity CVE cluster** — Tavily threat search (6/6 successful): critical CVE, zero-day RCE, C2 framework, EDR evasion, Kerberos relay, supply-chain all produced on-axis December 2026 results. 4 single-vendor queue items added (Check Point VPN pre-auth RCE, Lotus C2 framework, AdaptixC2 weaponization, PhantomBuffer EDR evasion).

- **Coverage status** — Tavily primary CVE discovery lane at 100% hit rate. CISA KEV confirmed via secondary sources. NVD API parameter issue persists (historical data only). Primary blogs accessible. No access blockers on threat intelligence feeds.

---

## Active trends

**seed 6 · emerging 1 · dormant 8**

| Trend | Stage | Latest signal |
|-------|-------|---|
| [Microsoft Exchange Server OWA XSS Zero-Day (CVE-2026-145693)](TRENDS.md#id-initial-access-exchange-owa-001) | seed | [2026-12-07](https://www.darkreading.com/vulnerabilities-threats/attackers-critical-microsoft-exchange-zero-day) |
| [Oracle Identity Manager Pre-Auth RCE (CVE-2025-61757)](TRENDS.md#id-initial-access-oracle-oim-001) | seed | [2026-12-09](https://www.csoonline.com/article/4095150/oracle-oim-zero%E2%80%91day-pre%E2%80%91auth-rce-forces-rapid-patching-across-enterprises.html) |
| [npm Supply-Chain Worm (PhantomRaven, 126 packages)](TRENDS.md#id-supply-chain-npm-worm-001) | seed | [2026-12-09](https://www.rescana.com/post/phantomraven-supply-chain-attack-126-malicious-npm-packages-stealing-github-tokens-and-ci-cd-secrets) |
| [Drupal Core Installer Critical RCE (CVE-2026-132165)](TRENDS.md#id-web-drupal-core-installer-rce-001) | seed | [2026-12-01](https://www.tenable.com/cve/CVE-2026-136716) |
| [Java4Shell OpenJDK Base64 RCE (CVE-2026-114938)](TRENDS.md#id-web-java4shell-001) | seed | [2026-11-18](https://blog.qualys.com/vulnerabilities-threat-research/2026/11/17/how-to-find-mitigate-and-patch-the-critical-java4shell-flaw-cve-2026-114938-now) |
| [PHP2Shell RCE (CVE-2026-109618/109619)](TRENDS.md#id-web-php2shell-001) | seed | [2026-10-22](https://www.elastic.co/security-labs/threat-command/php2shell-assessing-elastic-detection-coverage) |
| [Nightmare Eclipse Windows Zero-Day Research](TRENDS.md#id-evasion-nightmare-eclipse-001) | emerging | [2026-11-21](https://specterops.io/blog/2026/08/13/attack-of-the-extensions/) |
| [N-able N-central Pre-Auth RCE (CVE-2026-86218)](TRENDS.md#id-initial-access-nable-ncentral-001) | dormant | [2026-10-03](https://arcticwolf.com/resources/blog/cve-2026-86218/) |
| [Citrix NetScaler ADC/Gateway Pre-Auth RCE (CVE-2026-88771/88772)](TRENDS.md#id-initial-access-citrix-netscaler-001) | dormant | [2026-10-03](https://labs.watchtowr.com/oh-look-the-foot-gun-went-off-again-citrix-netscaler-preauth-command-injection-cve-2026-88771/) |
| [Fortinet FortiMail Pre-Auth Arbitrary File Write (CVE-2026-104286)](TRENDS.md#id-initial-access-fortimail-001) | dormant | [2026-10-03](https://www.securityweek.com/exploited-fortinet-fortimail-zero-day-calls-for-urgent-action/) |
| [Kerberos Relay via DNS CNAME Abuse (CVE-2026-20929)](TRENDS.md#id-identity-kerberos-relay-dns-cname-001) | dormant | [2026-10-03](https://www.crowdstrike.com/en-us/blog/detecting-kerberos-relay-attack-via-dns-cname-abuse/) |
| [PaperCut NG/MF Pre-Auth RCE Chain (CVE-2026-82077/82078/81578)](TRENDS.md#id-initial-access-papercut-001) | dormant | [2026-10-11](https://labs.watchtowr.com/death-by-a-thousand-papercuts-papercut-pre-auth-rce-chain-and-patch-bypasses-wt-2026-0141-0144-cve-2026-82077-cve-2026-82078-cve-2026-81578/) |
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

Unverified or single-vendor signals awaiting independent corroboration: [observation_queue](TRENDS.md#observation_queue) (45 items pending independent researcher analysis).

---

**Navigation:** [TRENDS.md](TRENDS.md) · [Daily reports](reports/) · [Latest daily report](reports/2026-12-09.md) · [Weekly reports](reports/weekly/)  
**Coverage:** [Source registry](SOURCES.md) · [Activity log](logs/source_rotation.md) · [Calibration log](logs/calibration.md)
