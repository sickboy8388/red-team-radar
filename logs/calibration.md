# Calibration log

Append-only. One dated line per weekly self-evaluation (see the `self-eval` skill). Format:

    YYYY-Wnn — queue +A/-D (live L) · evidence E, stages +S · explore X/7 · off-axis P% · coverage s/t (o opened, d degraded) · capture-leak n/m · source-discovery s/p

2026-W31 — queue +6/-0 (live 6) · evidence 0, stages +0 · explore 0/7 · off-axis 0% · coverage 21/21 (12 degraded, not opened) · capture-leak 10/10 · source-discovery 0/0
2026-W32 — queue +0/-0 (live 6) · evidence 0, stages +0 · explore 0/7 (0 daily reports ran this week) · off-axis n/a (no new evidence) · coverage 0/21 (0 opened, 0 degraded — no daily run produced a source_rotation entry this week) · capture-leak 0/0 · source-discovery 0/0
2026-W32 (CORRECTED — supersedes the line above, which was blind: the 08-01/08-02 dailies were orphaned off main so the first W32 weekly saw "0 reports". Both left intact per write-once/append-only; corrected forward) — queue +3/-1 (live 6, net flat: +entropia +OpenBOF 08-01, +reverse-skill 08-04, -identity-providers resolved 08-05; CertiGhost-family finds went to the new seed trend) · evidence 5, stages +0 (1 trend seeded 08-01, no promotions) · explore 6/7 (07-31 & 08-03 slots degraded) · off-axis n/a (no pre-existing trend at window start) · coverage 22/22 (18 opened, 4 degraded-only: CISA KEV, Outflank, Assetnote, Project Zero) · capture-leak clean (3 NVD critical CVEs deferred under the 0-2/day shelf cap on 08-05 are honestly logged as deferred, not prose-claimed-as-queued) · source-discovery 0/0
2026-W33 — queue +3/-0 (live ~40, need burndown) · evidence 0, stages +0 · explore 6/7 · off-axis 0% · coverage 22/22 (18 opened, 4 degraded: CISA KEV, Outflank, Assetnote, Project Zero) · capture-leak clean · source-discovery +4/-0
2026-W42 — queue +2/-1 (live 2) · evidence 3, stages +0 · explore 0/3 · off-axis 0% · coverage 23/24 (21 opened, 2 degraded: CISA KEV 403, GitHub API scope) · capture-leak 3/3 · source-discovery 1/1
2026-W46 — queue +1/-2 (live 20) · evidence 0, stages -2 · explore 0/7 · off-axis 0% · coverage 13/13 (11 o, 2 d) · capture-leak 3/3 · source-discovery 0/0
2026-W49 — queue +0/-4 (live 23, cleaned) · evidence 0, stages +0 · explore 0/7 · off-axis 0% · coverage 13/13 (11 o, 2 d) · capture-leak 0/0 · source-discovery 0/0
2026-W53 — queue +0/-0 (live 65, elevated post-holiday) · evidence 0 net (3 new seed Dec 23, 2 promotions seed→emerging, 3 archivals), stages +2 · explore 0/7 · off-axis 0% · coverage 6/6 (opened via Tavily) · capture-leak 3/0 (Mitel, IIS, SonicWall seeded Dec 23 from multi-vendor sources) · source-discovery 0/0
