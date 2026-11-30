# Weekly — 2026-W48 (23 – 29 Nov 2026)

## Summary
- **11-23:** dull day, no work (backfilled 11-24) — [daily-2026-11-23](../daily/daily-2026-11-23.md)
- **11-24:** three Fabric demo cases for video built and deployed on the dev F64 (ADR-0018 Accepted + amendments 1–4, Git-first CI/CD, SDD, scripts + run sheets v0.1); log close-out of 11-17 … 11-23, W47 — [daily-2026-11-24](../daily/daily-2026-11-24.md)
- **11-25:** run-sheet generator in the repo; new report ACME Cash Flow: ADR-0019 Proposed, synthetic QBO company (verify 74 / 74), layout mock v1 — [daily-2026-11-25](../daily/daily-2026-11-25.md)
- **11-26:** cash flow mock v2 on the generated numbers, 14 USER rounds → accepted (ADR-0019 Accepted, amendment 1); Next.js hand-off bundle in `.sync`; Power BI report rounds 1–2 (tests 25 blocks / 6,726 rows TRUE); pushed `5fd1339` — [daily-2026-11-26](../daily/daily-2026-11-26.md)
- **11-27 … 11-29:** dull days, no session (backfilled 11-30) — [daily-2026-11-27](../daily/daily-2026-11-27.md) … [daily-2026-11-29](../daily/daily-2026-11-29.md)
- **Open:** cash flow Power BI USER check (hover, n/m, deviations) + `.sync` pack; js-spec Q-01…Q-16; demo rehearsals → `{placeholders}` → record; P&L carried items (ADR-0017 (a) / P2, `lh_raw` reload, click-tests, `gen_report.py`).

## Comments
- **Findings:** a static mock that carries its own control totals and self-checks on load (CAND-030) made 14 design rounds safe: every round re-proved 1,666 checks and the palette test. Power BI matrices show an SVG measure's data URI as the hover text even with the tooltip off; report tooltip pages + transparent covers fix it.
- **Process:** `git add -A` swept in two data folders that had been kept out on purpose (`qbo/`, trucks Parquet); one-line "push all" commands need the exclusions spelled out or added to `.gitignore` first. The 11-26 close files were left uncommitted over the weekend. A broad `tools/` ignore rule hides same-named folders anywhere (CAND-054). This rollup was due Friday 11-27 and was written on Monday 11-30.
