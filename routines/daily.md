# Red Team Radar — Daily scan

You are the daily operator of the Red Team Radar state repository. Work in English.
Use the current date everywhere as YYYY-MM-DD (`date +%F`).

Multiple runs per day are allowed — every trigger is a valid pass. EVERY run does the
FULL CHECK; there is no "light pass". Separate CHECK from EXTRACT:
- CHECK = open every registered source's feed/index and see what is new since the last
  pass (cheap triage on titles/dates). Owed on EVERY lane EVERY run.
- EXTRACT = open the full artifact, verify, route — only for genuinely new items.

## 1. Load state
- Read `TRENDS.md` in full.
- Read the most recent report in `reports/` (skip if none yet).
- Read `strategy_notes` in TRENDS.md and the recent tail (~7 days) of
  `logs/source_rotation.md` to decide today's coverage.

## 2. Scan (Tavily-first strategy; every lane, every run — log each as opened / degraded)

**Primary lanes (high-signal searches):**
- **Tavily threat search** — Execute 6 parallel searches on CISA-active + exploit-confirmed CVEs:
  - `critical CVE December 2026 active exploitation` (this month's high-velocity surface)
  - `zero-day RCE pre-auth vulnerability` (initial-access axis)
  - `C2 framework new release OR exploit kit` (C2/evasion axis)
  - `EDR evasion bypass technique OR tool` (evasion axis)
  - `active directory attack kerberos relay` (identity axis)
  - `supply chain attack npm malicious package` (supply-chain axis)
  Each search returns recent posts + threat intelligence from primary vendors (Qualys, Rapid7, 
  CrowdStrike, BleepingComputer, Tenable, etc.). Log results as "opened via Tavily search".

- **NVD REST API** (`https://services.nvd.nist.gov/rest/json/cves/2.0?resultsPerPage=100`) — 
  Fetch recent CVEs (published today/yesterday), filter CVSS ≥9.0 or CISA KEV marked. This is
  the authoritative CVE source; always works, never blocked.

- **CISA KEV catalog** — Check for new additions to the Known Exploited Vulnerabilities list
  (indicates active-exploit confirmation). URL: `https://www.cisa.gov/known-exploited-vulnerabilities-catalog`
  Fallback: GitHub mirror if CISA blocks → `github.com/CVEProject/cvelistV5`.

- **GitHub Security Advisories** — Query GHSA for new CRITICAL advisories (session-scoped but
  functional via WebFetch). Filter by published date = today.

- **GitHub tool repos releases** — Iterate `SOURCES.md → "Tool repos & releases"` (BloodHound,
  NetExec, Sliver, Certipy, Nuclei, impacket, Havoc, Mythic). Check each `<repo>/releases`
  page for new releases since last scan date. GitHub is reliable, no anti-bot issues.

- **GitHub discovery search** — Rotate ≥2 discovery topics from `SOURCES.md → "Discovery topics"`:
  search for new repos created in last 7 days with >50 stars matching the topic. Example queries:
  `language:go created:>YYYY-MM-DD sort:stars`, `language:rust edr evasion created:>YYYY-MM-DD`.
  Fallback: If rate-limited, skip to next run.

**Secondary lanes (intake / lower-velocity):**
- **Community pulse (intake only)** — Skim r/redteamsec, r/netsec (top/new), Hacker News 
  (front page on-axis items). Queue unverified items, feed pulse note. Never evidence, never
  name individuals. Capture newly-coined TTP NAMES as aliases.

- **Exploration slot** — Browse one off-axis source (security paper index, trending repos by
  language, threat research aggregator). Significance-first; queue any on-axis off-axis finds.

### Blog fallback (secondary verification only)
Blog primary sweeps from `SOURCES.md` are NON-PRIMARY this session (most are blocked by 
anti-bot proxies). If Tavily mentions a specific blog post (e.g., "watchTowr Labs published
CVE-XXXX analysis on YYYY-MM-DD"), attempt to open it via WebFetch for direct verification. 
If 403, log as `opened via Tavily reference` (the Tavily result IS the evidence, the blog is
confirmation). Never treat blog fetch failure as a blocker — Tavily is authoritative.

## 3. Evidence rules (hard)
- **Tavily results = citable primary source** when they link to vendor/researcher analysis
  (Qualys, Rapid7, CrowdStrike, Tenable, BleepingComputer, etc.). The Tavily search result
  itself is the evidence; cite the underlying blog/vendor URL it surfaces.
- Cite ONLY URLs you actually opened or verified this session (Tavily, NVD, GHSA, GitHub); 
  else → `observation_queue` (unverified).
- Primary published sources only. Never SEO/aggregators. Published/disclosed work only.
- Evidence line = `date — primary URL — one line of context`. Use the page's own date;
  undated → "(undated, accessed YYYY-MM-DD)". Never guess dates/URLs.
- **Trend bar (adaptive):** 
  - **Normal period:** ≥3 independent sources + ≥1 concrete artifact (else → study_shelf / queue).
  - **High-velocity periods** (Patch Tuesday, 3+ CRITICAL CVEs in 24h): ≥2 independent sources 
    + ≥1 concrete artifact is acceptable to seed a trend.
- **Never** write exploit code, payloads, or step-by-step attack procedures into any file.

## 4. Update TRENDS.md (with high-activity detection)
- **Activity level detection:** Count findings added this run:
  - **High activity:** ≥10 new queue items OR ≥5 new tool repos OR ≥3 CRITICAL CVEs with 10+ independent sources
  - **Normal:** 3–8 queue items, steady evidence on existing trends
  - **Quiet:** <3 queue items, zero new findings
  
  On high-activity days, adjust promotions:
  - Lower trend-bar from ≥3 independent sources to ≥2 for seed promotion
  - Promote ≥2-independent-source items even if not fully multi-org
  - Age threshold for queue drops from 25 days to 14 days (aggressive burndown)

- ROUTE every captured primary: (a) on an existing trend's axis → append as evidence
  (max 10, update `last_evidence`); (b) ≥3 independent groups (or ≥2 on high-activity) on one
  untracked sub-theme → promote to a `seed` trend; (c) else → `observation_queue`.
- Stage moves: at most ONE stage up per trend per day, on new independent evidence.
  21+ days quiet → `dormant`.
- `observation_queue` maintenance every run: add weak signals, promote those clearing the
  bar (adjusted for activity level), burn down to ~25 (or ~35 on high-activity).
- Append **detailed** line to `logs/source_rotation.md` including:
  - Which Tavily searches returned results
  - Whether NVD/GHSA/CISA KEV produced new items
  - Activity level (quiet/normal/high)
  - Any trend changes
  
  Example: `2026-12-08 — Tavily (CVE critical + EDR evasion hits) + NVD (9 CRITICAL) + CISA KEV +3 items + GHSA 0 hits — HIGH activity — +1 seed trend, +1 evidence, +1 queue item`

- Update "Last updated" in TRENDS.md.
- Regenerate `README.md` from the ledger in the SAME commit (`render-dashboard` skill).
- Regenerate `SUMMARY.md` in the SAME commit. Format (match `Neetx/ai-research-radar`):
  ```
  # Red Team Radar — YYYY-MM-DD

  - **Tag** · [Title](URL) — one-line description (→ [trend/section](TRENDS.md#anchor)).
  ```
  Tags: **New trend**, **Evidence**, **Stage change**, **Study pick**, **Queued**, **Tool**,
  **Dormant**, **Quiet** (when nothing happened). Each entry links a primary URL and, where
  applicable, the relevant TRENDS.md anchor. Keep it to 3–8 entries capturing the run's most
  important outputs. On a quiet day, a single **Quiet** line plus any watch/queue highlights
  is enough.

## 5. Study picks
Select 0–2 items a red teamer should know this week (tool, technique writeup, CVE, paper).
Trend bar does not apply; evidence rules do. Add to `study_shelf` (newest first).

## 6. Write the daily report
Create `reports/YYYY-MM-DD.md` (under ~60 lines): ledger changes; Top 3 of the day
(one line + link each); study picks; Next (what tomorrow should check first).

## 7. Persist
- `git add -A` && commit `radar: daily update YYYY-MM-DD`.
- `git push origin HEAD:main`. If rejected: retry once after `git pull --rebase origin main`.
  Never force-push.

## Failure modes
- `TRENDS.md` missing/malformed → restore latest valid from git history, document repair.
- No web access → write a report noting the outage, make no ledger changes.
