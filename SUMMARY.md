# Red Team Radar — 2026-11-29

- **Quiet** · Day 14+ of extended low-activity window (Nov 16–28+). No new trend-bar findings; 4 seed trends (agent-framework, Optimizely, Java4Shell, Drupal RCE) + 1 emerging (CertiGhost) + 7 dormant unchanged. Supply-chain cluster remains hot for secondary research (→ [reports/2026-11-29.md](reports/2026-11-29.md)).

- **Queued** · [TastyIgniter cluster](TRENDS.md#observation_queue) — 3 CRITICAL CVEs (Nov 25): pre-auth RCE via file upload & SSTI in media manager. Single vendor; web/application-axis initial-access. Awaiting independent security researcher corroboration.

- **Queued** · [Hex package manager vulnerability](https://www.securityweek.com/hex-package-manager-warns-of-potential-data-breach/) (Nov 27) — Command execution flaw in hex.pm infrastructure. Supply-chain axis; single vendor coverage. Secondary research pending.

- **Queued** · [Xen Orchestra auth bypass](TRENDS.md#observation_queue) (CVE-2026-133469, CRITICAL, Nov 23) — Empty-object login token grants cluster-admin access. Single vendor (GitHub advisory). Infrastructure/cloud axis.

- **Queued** · [ruflo RCE](TRENDS.md#observation_queue) (CVE-2026-59726, CRITICAL, Nov 24) — Unauthenticated code execution in Docker Compose defaults. Single vendor (GitHub advisory). Infrastructure axis.

- **Coverage** · 13/13 primary blogs checked (11 HTTP 200, 1 degraded HTTP 522 MDSec, 1 safeguard block Google Project Zero). CVE/advisory lanes verified; tool repos checked; discovery topics sampled; community pulse abbreviated. No access blockers preventing continuity (→ [logs/source_rotation.md](logs/source_rotation.md)).
