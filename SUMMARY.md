# Red Team Radar — 2026-12-09

- **New trend** · [Oracle OIM pre-auth RCE (CVE-2025-61757)](https://www.csoonline.com/article/4095150/oracle-oim-zero%E2%80%91day-pre%E2%80%91auth-rce-forces-rapid-patching-across-enterprises.html) — Oracle Identity Manager Groovy-script endpoint abuse enabling full RCE, Searchlight Cyber discovery, actively exploited, CVSS 9.8 (→ [initial-access-oracle-oim-001](TRENDS.md#id-initial-access-oracle-oim-001)).

- **New trend** · [npm supply-chain worm (PhantomRaven, 126 packages)](https://www.rescana.com/post/phantomraven-supply-chain-attack-126-malicious-npm-packages-stealing-github-tokens-and-ci-cd-secrets) — Self-propagating malware stealing GitHub/npm tokens and CI/CD secrets, 86k+ downloads, multi-vendor tracking (SecPod, StepSecurity, Rescana) confirms active exploitation (→ [supply-chain-npm-worm-001](TRENDS.md#id-supply-chain-npm-worm-001)).

- **Evidence** · [Exchange OWA XSS (CVE-2026-145693)](https://www.darkreading.com/vulnerabilities-threats/attackers-critical-microsoft-exchange-zero-day) — 10+ independent vendors tracking active campaigns, unauthenticated session hijacking continues on-axis (→ [initial-access-exchange-owa-001](TRENDS.md#id-initial-access-exchange-owa-001)).

- **Queued** · [Check Point VPN pre-auth RCE (CVE-2026-85102)](https://blog.it-learn.io/posts/2026-09-24-check-point-vpn-zero-day-cve-2026-85102-pre-auth-rce) — CVSS 9.8, IKE buffer overflow, single vendor; awaiting multi-vendor corroboration.

- **Queued** · [PhantomBuffer EDR evasion technique](https://www.zerosalarium.com/2026/10/PhantomBuffer-Effective-EDR-Evasion-Stealth-Injection.html) — Windows message-based stealth injection, alternative injection primitive, single-vendor research; awaiting secondary coverage.

- **Tool** · [Lotus C2 framework](https://www.blackfog.com/lotus-c2-new-framework-sold-as-a-cybercrime-kit) + [AdaptixC2 weaponization](https://cyberpress.org/open-source-c2-framework) — New/actively-deployed C2 frameworks in threat landscape.

- **Activity level** · **HIGH** (tier 2 continuation: 2 new multi-vendor seed trends + 4 single-vendor queue items + 100% Tavily hit rate across 6 threat search lanes; 15 total trends, 45 watchlist items).

---

**Coverage:** Tavily 6/6 searches (critical CVE, zero-day RCE, C2, EDR evasion, Kerberos relay, supply-chain all produced on-axis Dec 2026 results); primary blogs accessible; CISA KEV confirmed via secondary sources; no access blockers.

**Next:** Oracle OIM + npm worm exploitation monitoring Dec 10. Queue burndown for 14+ days quiet Dec 10-12 (threshold: 2026-11-25).
