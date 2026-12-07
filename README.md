# Red Team Radar

Autonomous tracker of the offensive-security frontier — tools, releases, techniques, research, and advisories.

![trends](https://img.shields.io/badge/trends-11-3266ad?style=flat-square)
![accelerating](https://img.shields.io/badge/accelerating-0-e8590c?style=flat-square)
![watchlist](https://img.shields.io/badge/watchlist-19-6c757d?style=flat-square)
![updated](https://img.shields.io/badge/updated-2026--12--07-2f9e44?style=flat-square)

---

## Since last scan (2026-12-07)

- **Day 22 quiet period** — no new trends seeded, no evidence appended to existing trends, observation queue stable.
- **Weekly archival watch activated** — 4 dormant trends (N-able, Citrix, FortiMail, Kerberos relay) trending toward 45-day archival ~Dec 10–12 if no new evidence surfaces.
- **Network stable** — 9/13 primary blogs HTTP 200; NVD accessible; no new access blockers.
- **Tool releases unchanged** — BloodHound CE v9.10.1 (Nov 19) remains latest across tracked repos.

---

## Active trends

**seed 3 · dormant 8**

| Trend | Stage | Latest signal |
|-------|-------|---|
| [Microsoft agent-framework PyPI Supply-Chain Attack](TRENDS.md#id-initial-access-agent-framework-001) | seed | [2026-11-17](https://www.wiz.io/blog/malicious-version-of-microsofts-agent-framework-published-to-pypi) |
| [Java4Shell OpenJDK Base64 RCE (CVE-2026-114938)](TRENDS.md#id-web-java4shell-001) | seed | [2026-11-18](https://blog.qualys.com/vulnerabilities-threat-research/2026/11/17/how-to-find-mitigate-and-patch-the-critical-java4shell-flaw-cve-2026-114938-now) |
| [Drupal Core Installer Critical RCE (CVE-2026-132165)](TRENDS.md#id-web-drupal-core-installer-rce-001) | seed | [2026-11-19](https://drupal.org/sa-core-2026-017) |
| [N-able N-central Pre-Auth RCE (CVE-2026-86218)](TRENDS.md#id-initial-access-nable-ncentral-001) | dormant | [2026-10-03](https://arcticwolf.com/resources/blog/cve-2026-86218/) |
| [Citrix NetScaler ADC/Gateway Pre-Auth RCE (CVE-2026-88771/88772)](TRENDS.md#id-initial-access-citrix-netscaler-001) | dormant | [2026-10-03](https://labs.watchtowr.com/oh-look-the-foot-gun-went-off-again-citrix-netscaler-preauth-command-injection-cve-2026-88771/) |
| [Fortinet FortiMail Pre-Auth Arbitrary File Write (CVE-2026-104286)](TRENDS.md#id-initial-access-fortimail-001) | dormant | [2026-10-03](https://www.securityweek.com/exploited-fortinet-fortimail-zero-day-calls-for-urgent-action/) |
| [Kerberos Relay via DNS CNAME Abuse (CVE-2026-20929)](TRENDS.md#id-identity-kerberos-relay-dns-cname-001) | dormant | [2026-10-03](https://www.crowdstrike.com/en-us/blog/detecting-kerberos-relay-attack-via-dns-cname-abuse/) |
| [PaperCut NG/MF Pre-Auth RCE Chain (CVE-2026-82077/82078/81578)](TRENDS.md#id-initial-access-papercut-001) | dormant | [2026-10-11](https://labs.watchtowr.com/death-by-a-thousand-papercuts-papercut-pre-auth-rce-chain-and-patch-bypasses-wt-2026-0141-0144-cve-2026-82077-cve-2026-82078-cve-2026-81578/) |
| [REF8801 Apex Accelerator Malicious npm Packages](TRENDS.md#id-initial-access-apex-accelerator-001) | dormant | [2026-10-12](https://www.elastic.co/security-labs/threat-command/apex-accelerator-malicious-npm-packages) |
| [PHP2Shell RCE (CVE-2026-109618/109619)](TRENDS.md#id-web-php2shell-001) | dormant | [2026-10-22](https://www.elastic.co/security-labs/threat-command/php2shell-assessing-elastic-detection-coverage) |
| [Optimizely Web Experimentation Supply-Chain Attack (CVE-2026-OPTIMJACK)](TRENDS.md#id-initial-access-optimizely-001) | dormant | [2026-11-16](https://www.bleepingcomputer.com/news/security/optimizely-supply-chain-attack-delivers-malware-to-cnn-fox-news-bbc-salesforce-sites/) |

---

## Tools & releases

- **[BloodHound CE](https://github.com/SpecterOps/BloodHound)** — v9.10.1 (Nov 19) · ADCS ESC11/16 detection, graph export, Prometheus metrics
- **[Sliver](https://github.com/BishopFox/sliver)** — v1.7.8 (Oct 3) · OPFOR object file scripting, shell handling, tunnel hardening
- **[Nuclei](https://github.com/projectdiscovery/nuclei)** — v3.11.0 (Jul 6) · Unsigned JavaScript-protocol templates require signing
- **[NetExec](https://github.com/Pennyw0rth/NetExec)** · [Certipy](https://github.com/ly4k/Certipy) · [impacket](https://github.com/fortra/impacket)** — No new releases Dec 1-7

---

## Worth studying

- [BloodHound v9.10.0-rc (Nov 9)](https://github.com/SpecterOps/BloodHound/releases/tag/v9.10.0-rc1) — New ADCS attack-surface detection (ESC11/16); expands identity-axis operational coverage
- [adshell-rs (Nov 2)](https://github.com/g0h4n/adshell-rs) — Interactive AD shell & attack toolkit (Rust); RBCD, computer account manipulation, DCSync, Shadow Credentials over LDAP(S)
- [Process Parameter Poisoning "P3" (SensePost, Jul 6)](https://sensepost.com/blog/2026/process-parameter-poisoning/) — Novel injection via process startup fields + thread context, reduced EDR footprint against 4 major platforms

---

## References

- **Trend ledger**: [TRENDS.md](TRENDS.md)
- **Observation queue**: [TRENDS.md#observation_queue](TRENDS.md#observation_queue)
- **Reports archive**: [reports/](reports/)
- **Latest daily**: [reports/2026-12-07.md](reports/2026-12-07.md)
- **Latest weekly**: [reports/weekly/2026-W50.md](reports/weekly/2026-W50.md)
- [2026-11-05](https://github.com/g0h4n/adshell-rs) — **adshell-rs** · Interactive AD Shell & Attack Toolkit (Rust)
- [2026-08-13](https://specterops.io/blog/2026/08/13/chromium-extension-c2-persistence/) — **Attack of The Extensions** · Chromium extensions as persistent C2

---

## Resources

- **[TRENDS.md](TRENDS.md)** — trend ledger & strategy notes
- **[Observation queue](TRENDS.md#observation_queue)** — below-bar / unverified signals (~34 items)
- **[Reports](reports/)** — daily & weekly snapshots
- **[Latest daily report](reports/2026-12-06.md)** — today's scan
- **[Source registry](SOURCES.md)** — tracked feeds & discovery topics

---

**Last updated:** 2026-12-06 · Red Team Radar is a living tracker of published offensive-security intelligence. No exploit code or operational payloads — pointers and primary sources only.
