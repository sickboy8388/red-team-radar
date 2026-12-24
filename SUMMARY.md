# Red Team Radar — 2026-12-24

- **New trend** · [CVE-2026-147577 (Fortinet FortiManager/FortiAnalyzer Auth Bypass RCE, CVSS 9.6)](https://aviatrix.ai/threat-research-center/critical-fortinet-flaw-unauthenticated-code-execution-cve-2026-147577) — Exploited in-the-wild December 2026, unauthenticated admin interface access. Network infrastructure axis. 5+ independent vendor sources, CISA KEV confirmed Dec 10. (→ [trend](TRENDS.md#id-network-device-fortinet-fortimanager-auth-bypass-001)).

- **Queued** · [CVE-2026-88771/88772 (Citrix NetScaler Twin Pre-Auth RCE, CVSS 9.5)](https://www.cybernewsai.com/blog/citrix-netscaler-twin-zero-days-cve-2026-88771-cve-2026-88772) — Unauthenticated arbitrary code execution on network appliances. 2 vendor sources, awaiting tertiary confirmation for seed promotion. (→ [queue](TRENDS.md#observation_queue)).

- **Tool** · [RingReaper Linux EDR Evasion](https://cybersecuritynews.com/ringreaper-evasion) — New io_uring kernel feature exploitation technique bypasses EDR syscall-based monitoring. Sophisticated asynchronous I/O operations for direct kernel-level evasion.

- **Technique** · [binding.gyp npm Attack Vector](https://threats.wiz.io/all-incidents/bindinggyp-supply-chain-attack-enables-cicd-worm-propagation-across-npm-packages) — node-gyp build-time code execution bypass maintains malicious npm package versions during installation, bypassing traditional preinstall/postinstall detection.

- **Activity level** · NORMAL — Day 40 continuation. 1 new seed trend promoted (Fortinet), 11 existing seed trends stable under active exploitation, 4 dormant unchanged. 61 items in observation_queue (↑3 new, -2 deduplicated). (→ [ledger](TRENDS.md#trends)).
