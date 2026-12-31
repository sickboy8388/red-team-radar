# Red Team Radar — 2026-12-31

- **Queued** · [CISA KEV batch (12 entries Dec 29-30)](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) — PaperCut MF cluster (4 CVEs: deserialization, file control, access control, weak auth), Trellix HX Console cluster (3 CVEs: auth bypass, SSRF, alternate path bypass), [Broadcom VMware vCenter command injection (CVE-2026-149566, highest-priority seed candidate)](TRENDS.md#observation_queue), CAREL weak credentials, GLPI/Validator code-generation cluster; active exploitation confirmed.

- **Queued** · [Joyfill npm supply-chain worm (possibly Dec 13)](https://cybersecuritynews.com/hijacked-joyfill-npm-packages-worm-like-rat/) — Worm-like RAT + credential stealer targeting developer accounts; self-propagating via compromised maintainer accounts; distinct from PhantomRaven/Shai-Hulud campaigns; requires date/scope confirmation.

- **Evidence** · [All 12 existing seed/emerging trends confirmed stable](TRENDS.md#trends) — [TeamCity CVE-2026-136858](https://www.action1.com/vulnerabilities/cve-2026-136858/), [Exchange OWA CVE-2026-145693](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145693), [Microsoft IIS CVE-2026-105519](https://www.arksoft.com.tr/blog-details/december-2026-microsoft-security-updates-iis-kerberos), [SonicWall SMA 1000](TRENDS.md#id-initial-access-sonicwall-sma-zero-day-001), [Mitel MiCollab](TRENDS.md#id-initial-access-mitel-micollab-001), [Fortinet FortiManager](TRENDS.md#id-network-device-fortinet-fortimanager-auth-bypass-001), [NemesIIS](TRENDS.md#id-initial-access-nemesiis-001), [Java4Shell](TRENDS.md#id-web-java4shell-001), [Drupal](TRENDS.md#id-web-drupal-core-installer-rce-001), [Oracle OIM](TRENDS.md#id-initial-access-oracle-oim-001), [npm worm](TRENDS.md#id-supply-chain-npm-worm-001), [Microsoft agent-framework](TRENDS.md#id-initial-access-agent-framework-001) maintain multi-vendor coverage; no promotions warranted.

- **Tool releases** · Baseline stable: [BloodHound v4.3.1](https://github.com/SpecterOps/BloodHound), [NetExec v1.6.0](https://github.com/Pennyw0rth/NetExec), [Sliver v1.7.9](https://github.com/BishopFox/sliver) current. No new releases Dec 30-31; year-end steady.

- **Coverage** · 6/6 WebSearch threat lanes 100% coverage; NVD blocker persistent (mitigated via CISA KEV); GitHub releases verified stable; existing trends confirmed under sustained vendor tracking.

- **Activity level** · NORMAL. 0 new trends seeded, 0 promotions. Observation_queue grew to ~74 items (+10+ new CISA KEV findings).
