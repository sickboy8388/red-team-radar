# Red Team Radar — 2026-12-08

- **New trend** · [Microsoft Exchange Server OWA XSS Zero-Day (CVE-2026-145693)](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145693) — CVSS 9.3, unauthenticated session hijacking, active exploitation, no permanent patch (→ [initial-access-exchange-owa-001](TRENDS.md#id-initial-access-exchange-owa-001--microsoft-exchange-server-owa-xss-zero-day-cve-2026-145693)).

- **Evidence** · [Drupal Core Access Bypass Companion (CVE-2026-136716)](https://drupal.org/sa-core-2026-019) — CVSS 9.8, affects unusual install states, CISA KEV, active exploitation (→ [web-drupal-core-installer-rce-001](TRENDS.md#id-web-drupal-core-installer-rce-001--drupal-core-installer-critical-rce-cve-2026-132165)).

- **Queued** · [Ping Identity PingIDM Permission Flaws (CVE-2026-80326/80325)](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) — CISA KEV Dec 4, privilege escalation and arbitrary script execution; identity axis, single vendor.

- **Queued** · [Azure APIM Unauthorized Admin Access (CVE-2026-139934)](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) — CISA KEV Dec 4, unauthenticated remote administrative operations; cloud axis, single vendor.

- **Queued** · [Versity Gateway LDAP Injection (CVE-2026-64854)](https://github.com/advisories) — GHSA Dec 7, pre-auth secret extraction via blind LDAP filter injection; identity/initial-access axis, single vendor.

- **Queued** · [OpenBao Token Creation (CVE-2026-104088)](https://github.com/advisories) — GHSA Dec 7, internal operation dispatching flaw; secrets/identity axis, single vendor.

- **Queued** · [Acronis Backup Improper Authorization (CVE-2026-87887)](https://www.sophos.com/en-us/vulnerability-advisories/tpc_01m8yks5afgy5y2e4pej356txc) — CVSS 7.5, affects cPanel, Plesk; CISA KEV Dec 3; single vendor, awaiting secondary analysis.

## Second pass (2026-12-08 / high-activity Tavily + CISA KEV verification)

- **Activity level: HIGH** — 6 CRITICAL CVEs with active exploitation identified in single Tavily scan. Quiet period baseline (23+ consecutive days) broken by high-velocity cluster on identity/cloud/web axes.
- **CVE cluster (CISA KEV confirmed Dec 4-6):** Ping PingIDM (CVSS 9.9/9.3), Azure APIM (9.8), NGINX Plus (9.2), Fortinet FortiCloud (active exploitation), WordPress WP Rocket (active exploitation), UnrealIRCd (CISA KEV). All single-vendor core; awaiting independent researcher corroboration for trend-bar eligibility.
- **Coverage:** Tavily 6/6 searches successful (100% hit rate); CISA KEV confirmed via secondary threat feeds; NVD degraded (historical data); GitHub API scoped. Queue extended to ~35 items (vs. ~25 normal) for high-activity burndown.
- **Trend-bar adjustment:** ≥2 independent sources + ≥1 artifact acceptable for seed promotion (vs. normal ≥3) during high-activity period.

