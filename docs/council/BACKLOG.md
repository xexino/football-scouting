# Council backlog

Ranked by the council chair. Founder-only items are marked **[FOUNDER]**.
Status: `proposed` → `approved` (by founder) → `in progress` → `done`. `blocked` = waiting on a founder decision.
Last updated: 2026-12-03 (minutes: `docs/council/minutes/2026-12-03.md`).

| # | Item | Owner | Status |
|---|---|---|---|
| 1 | **[FOUNDER]** F1: purge the raw TheSportsDB player records (incl. `strEthnicity`) from git history (`add018b`, still reachable after `7c55fd2`) on all pushed branches with a force-push, and decide repo visibility (recommend: private now, then purge). Deadline 2026-12-04 | founder; runbook by data-licensing-officer + security-guardian | proposed — **P1** |
| 2 | Purge runbook + CI/pre-commit check rejecting player-level keys (`strEthnicity`, `dateBorn`, `strPlayer` …) in tracked files (extend `tests/test_data_evidence.py`) | data-licensing-officer | approved by council — **P1** |
| 3 | MCP-only tokens: `aud="raja-scout-mcp"`, read-only scope, short TTL, revocable; rejected on REST; web tokens rejected by MCP gateway (SG-1, `security.py:152-155`, `app/mcp/__main__.py:45`) | security-guardian + qa | approved by council — **P2** |
| 4 | Honest provenance: replace `verified_data` with LICENSED PROVIDER / CLUB-IMPORTED / MANUAL ENTRY / FICTIONAL + UNVERIFIED badge; print-safe badges; fix `YOUNG_TALENT_DISCOVERY.md:12` Wikidata wording (designated "deliver today", docs-only) | scouting-analyst + product-ux | approved by council — **P3** |
| 5 | **[FOUNDER]** F2: remove the `sportmonks-football` MCP from shared `.mcp.json` (Sportmonks UNVERIFIED; token in URL query) — recommend remove | founder | proposed |
| 6 | **[FOUNDER]** F3: archive + quote the Wikidata licence page and sign off a status change in `DATA_LICENSING_REGISTER.md` (currently UNVERIFIED) | founder + data-licensing-officer | proposed — blocks #10–#12 |
| 7 | League-aware percentile pools (separate pools per league, pool label in API, min pool > 5) (`analytics.py:210-230`, `compare.py:76`) | scouting-analyst | proposed |
| 8 | MCP `find_young_talents`: 900-min default, league filter, no single raw-metric ranking; role_fit coverage gate (`tools.py:98-110`, `analytics.py:262-271`) | scouting-analyst | proposed |
| 9 | Honest language setting: offer EN only or mark FR/AR "planned" until #15 (`app.js:1011,1016,226`) | product-ux | proposed |
| 10 | Measure Wikidata coverage of 16–23-year-olds, then Wikidata identity import (design in `docs/data/YOUNG_TALENT_DISCOVERY.md`) | scouting-analyst + qa | **blocked** on #6 |
| 11 | Young Talent Discovery page (age 16–23, data vs scout ratings separated) | product-ux | blocked on #10 |
| 12 | AI-assisted discovery with validation tests first (`YOUNG_TALENT_DISCOVERY.md:65-75`) | scouting-analyst | blocked on #10 |
| 13 | Security hardening: `.mcp.json` fail fast without DB credentials (SG-2); audit + rate-limit pre-auth refusals before any HTTP transport deploy (SG-3); `make test-security` on SQLite + PG (SG-4); MCP launcher honours venv | security-guardian + qa | proposed |
| 14 | Keyboard/screen-reader access (clickable rows, cards, sort headers, modal Esc/focus trap, labels, `--faint` contrast, radar missing ≠ 0) + axe-core smoke | product-ux | proposed |
| 15 | French/Arabic interface with RTL | product-ux | proposed |
| 16 | CI: explicit `alembic upgrade head && alembic check`; MCP stdio smoke test; Playwright headless frontend smoke | qa-release-engineer | proposed |
| 17 | Licence single source of truth: test that `providers/__init__.py` `LICENSE_STATUS` matches the register; remove `production=False` bypass | data-licensing-officer | proposed |
| 18 | **[FOUNDER]** Decide data-provider strategy from `docs/data/GLOBAL_PROVIDER_COMPARISON.md` (recommend: free test keys only until F1–F3 closed) | data-licensing-officer | proposed |
| 19 | **[FOUNDER]** MFA, transactional e-mail, external penetration test before general availability (audit §6) | security-guardian | proposed |
