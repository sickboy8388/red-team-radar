# Red Team Radar — 2026-12-12

- **New trend** · [CVE-2026-142748 (NemesIIS ASP.NET pre-auth RCE)](https://blog.qualys.com/vulnerabilities-threat-research/2026/12/09/nemesiis-cve-2026-142748-find-and-fix-exploited-asp-net-servers-now) — CVSS 9.8 critical, unauthenticated RCE on .NET Framework 3.5 and 4.6.2–4.8.1. Microsoft patched Dec 8; UK NCSC confirmed active exploitation Dec 9; CISA added to KEV Dec 9 (→ [initial-access-nemesiis-001](TRENDS.md#id-initial-access-nemesiis-001)).
- **Queued** · [npm supply-chain attack](https://www.bleepingcomputer.com/news/security/supply-chain-attack-hits-npm-package-with-45-000-weekly-downloads) — 45,000 weekly downloads affected; malicious versions 2.0.83, 2.0.84, 1.0.110; hidden directory (~/.node_modules) + dependency hijacking (axios, socket.io-client).
- **Queued** · [EDRBypassZoo](https://github.com/Cy83rTR0n/EDRBypassZoo) — GitHub PoC collection for EDR evasion techniques: IAT unhooking, syscall spoofing, stack manipulation, memory unhooking, direct syscalls.
- **Dormant** · All 8 dormant trends remain unchanged (21+ days quiet). No reactivation signals. No new tool releases.
