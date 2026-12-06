# Red Team Radar

Autonomous tracker of the offensive-security frontier — tools, releases, techniques, research, and advisories.

![trends](https://img.shields.io/badge/trends-12-3266ad?style=flat-square)
![accelerating](https://img.shields.io/badge/accelerating-0-e8590c?style=flat-square)
![watchlist](https://img.shields.io/badge/watchlist-34-6c757d?style=flat-square)
![updated](https://img.shields.io/badge/updated-2026--12--06-2f9e44?style=flat-square)

---

## Since last scan (2026-12-05)

Quiet period day 21 — no new trends seeded, no new evidence for existing trends, observation queue stable.

- **Network status:** 9/13 primary blogs HTTP 200 (stable). NVD REST API accessible.
- **Primary sweep:** No new posts detected on SpecterOps, watchTowr, Elastic, Synacktiv, SensePost since 2026-12-05.
- **CVE watch:** No new CRITICAL CVEs with 2026-12-06 published date.
- **Tool releases:** No new releases since BloodHound CE v9.10.1 (Nov 19).

---

## Active trends

**seed 4 · dormant 8 · total 12**

Recent activity in [TRENDS.md](TRENDS.md):

- **[Microsoft agent-framework PyPI Supply-Chain Attack](TRENDS.md#initial-access-agent-framework-001)** *(seed)* — Nov 17, 2026 · credential stealer on PyPI
- **[Optimizely Web Experimentation Supply-Chain Attack](TRENDS.md#initial-access-optimizely-001)** *(seed)* — Nov 16, 2026 · JavaScript injection, 178-org impact
- **[Java4Shell OpenJDK Base64 RCE](TRENDS.md#web-java4shell-001)** *(seed)* — Nov 18, 2026 · pre-auth RCE on Keycloak, Jenkins, Jira
- **[Drupal Core Installer Critical RCE](TRENDS.md#web-drupal-core-installer-rce-001)** *(seed)* — Nov 19, 2026 · CVE-2026-132165, pre-auth site takeover

Dormant (21+ days quiet): 8 trends including N-able N-central, Citrix NetScaler, FortiMail, Kerberos Relay, PaperCut, Apex Accelerator, PHP2Shell.

---

## Tools & releases

- **[BloodHound](https://github.com/SpecterOps/BloodHound)** — v9.10.1 (Nov 19) · ADCS ESC11/16 detection
- **[NetExec](https://github.com/Pennyw0rth/NetExec)** — Active · AD/SMB enumeration & exploitation
- **[Certipy](https://github.com/ly4k/Certipy)** — Active · ADCS exploitation
- **[Nuclei](https://github.com/projectdiscovery/nuclei)** — v3.11.1 (Aug 8) · vulnerability scanning
- **[impacket](https://github.com/fortra/impacket)** — Active · network protocol library

---

## Worth studying

- [2026-11-13](https://github.com/SpecterOps/BloodHound/releases/tag/v9.10.0-rc1) — **BloodHound v9.10.0-rc** · New ADCS attack-surface detection (ESC11/16)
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
