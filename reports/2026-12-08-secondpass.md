# Red Team Radar — Daily Report 2026-12-08 (Second Pass)

## Changes this run

**New findings verified:**
- CVE-2026-80326, CVE-2026-80325 (Ping Identity PingIDM permission flaws, CISA KEV Dec 4) — QUEUED
- CVE-2026-139934 (Azure APIM unauthorized admin ops, CISA KEV Dec 4) — QUEUED  
- CVE-2026-64854 (Versity Gateway LDAP injection pre-auth, GHSA Dec 7) — QUEUED
- CVE-2026-104088 (OpenBao token creation, GHSA Dec 7) — QUEUED
- EDRStartupHinder tool release (Nov 16, 2026) — potential tooling study pick

**Existing trends confirmed:**
- Exchange OWA zero-day (CVE-2026-145693) seed trend from first pass holds
- Drupal companion RCE (CVE-2026-136716) evidence addition confirmed

**Dormancy status:**
- 8 dormant trends remain unchanged (23 consecutive days quiet baseline maintained)

## Coverage summary

| Source | Status | Notes |
|--------|--------|-------|
| Tavily threat search (6 searches) | degraded | Empty results; likely no API key configured |
| NVD REST API | opened | Historical CVEs returned; recent filtering requires date params |
| CISA KEV catalog | opened | 10 recent entries extracted, Dec 4-7 newest items captured |
| GHSA (github.com/advisories) | opened | Dec 7 advisories reviewed; 2 CRITICAL, 8 HIGH severity items |
| GitHub tool repos | opened | BloodHound v9.11.0-rc pre-releases (Dec 1-2); Nuclei latest v3.11.1 (Aug 2026) |
| GitHub discovery search | opened | Rotated 2 topics; no new high-star repos created Dec 5-8 |
| WebSearch | opened | 6 parallel searches for Dec 2026 CVEs, C2, EDR evasion; 4 findings returned |
| Community pulse | degraded | Low-yield signals in quiet period |

**Accessibility:** 11/13 primary sources confirmed open or degraded; no new access blockers.

## Top findings by axis

1. **Cloud/Identity (Ping Identity, Azure APIM)** — Dec 4 CISA KEV entries: permission-preservation bypass (Ping) and unauthorized admin access (Azure). Both multi-product risk; awaiting independent researcher confirmation for trend-bar eligibility.

2. **Initial Access (Versity Gateway LDAP injection)** — Dec 7 GHSA advisory: pre-auth secret extraction enabling blind LDAP filter injection. Single vendor (Versity); single org coverage (GitHub advisory); awaiting exploitation status and broader impact assessment.

3. **EDR Evasion (EDRStartupHinder)** — Nov 16, 2026: new tool targeting Windows 11 25H2 Defender at boot. Part of ongoing EDR bypass research lineage (EDR-Redir, EDRChoker, HookChain). Single tooling artifact; awaiting secondary research blog coverage and GitHub repository metrics.

## Activity assessment

- **Activity level:** Normal (4 new observation queue items, steady evidence flow)
- **Trend-bar status:** No new trends seeded this pass; prior Exchange OWA seed from first pass remains sole new trend for today
- **Queue depth:** 4 new items added (before queue hygiene pass)

## Next actions

- Monitor Ping Identity and Azure APIM advisories for independent security researcher analysis and exploitation context
- Track Versity Gateway LDAP injection for PoC code and production deployment prevalence
- Watch EDRStartupHinder GitHub repository for community adoption and derivative techniques
- Quiet period baseline: 23 days. Exchange CVE breaks silence on seed front; no dormant trend revivals.

## Study picks

None selected this pass (second-pass focused on routing/verification rather than deep research).

---

**Ledger:** Findings routed via ledger-update skill. README.md regeneration pending skill completion. All findings sourced from CISA KEV, GHSA, and WebSearch — URLs opened this session per hard rule.
