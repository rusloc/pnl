# Features & decisions — ACME Unified P&L

Human-readable `idea → decisions → features` read-through of the ADR ledger (`docs/ADR/`). Updated daily in lockstep with `.log/daily/`.

TODO: lock North Star

## Ideas
- **2026-10-21 — One DAX truth for A + B:** the Rayfin app (A) reads the PBI semantic model (B) through a Rayfin connector instead of re-implementing the measures. To validate in ADR-0003.
- **2026-10-21 — Reconciliation gate:** every flavor's numbers are checked against `data/acme_pl_dummy_data/checks/control_totals_usd.csv` (T-06) in CI.
- **2026-10-21 — Track B engine redesign:** if incremental DAX fixes don't reach N-01 (2 s), restructure the P&L / KPI engine (calculation groups, fewer per-cell evaluations, no branchy SWITCH per row).
- **2026-10-21 — AI chat in the Rayfin app:** an LLM in a Rayfin function with allow-listed DAX tools run as the signed-in user through the delegated `pnlModel` connector, so RLS applies to answers. Goes on top of ADR-0006 once all views are live; a Fabric data agent is the Fabric-native alternative (but owner identity via UDF). ADR pending.
- **2026-10-21 — Public showcase access:** vosk.dev visitors can't sign in to the corporate tenant → recording / screenshots or demo accounts for Track A.

- **2026-10-22 — Physical speed-ups for Track B / A:** pre-translated amounts in the `lh_raw` loader (~−40 % per evaluation, cheap variant = one USD-actual column) and materialised elimination rows (~−22 %, needs an elimination entity or a `fact_pl_elim` table). Pending the N-01 decision.
- **2026-10-22 — Bridge start bar in the totals colour (Track B):** only via a stacked-column rebuild (~2.5× bridge cost); the native waterfall has no per-bar colour.
- **2026-10-22 — KPI trends may return:** `KPI Trend` (12 × 13 points in one query) stays in the model, unused, after the KPI card v2 decision.

- **2026-10-23 — Copilot for Power BI as a demo:** no anonymous Copilot (F2+, signed-in) → a recorded / signed-in demo with "Prep data for AI" (~3–3.5 d) later; Copilot-friendly measures need an ADR.
- **2026-10-23 — Shared parity check across A / B / C:** `parity_selections.csv` + expected copy / numbers, run in every track (hunter proposal).
- **2026-10-23 — Trucks time-structure table speed-up** (bottleneck of the original page; USER: keep as is for now) and a smaller P&L model variant (USD column only) if model memory matters.

- **2026-10-24 — P&L additions from the SaaS & consumer-goods spec** (`docs/ADD/features/pnl-spec-gap-analysis-2026-10-24.md`): tile sub-lines (P1), Price / Mix bridge split (P3), "of which FX" variances column (P4), statement memo block rows 30–34 (P2, ADR), Prior-period comparison (P5, parked); data: `fact_arr_snapshot` for ARR bridge / NRR / CAC (D-1, ADR), `fact_headcount` (D-5), cost-nature flags on `dim_account` (D-6), SBC accounts (D-7, ADR).
- **2026-10-24 — Mirelo Sales & Revenue dataset:** `fact_loan` (≈ 1.05 M) + `dim_client` + monthly vintage / DPD table; ×0.6 scale-down if the 1.5 M cap bites; Track A as a `/sales` route with a shared shell; schema `mirelo_sales` in `lh_raw`; identity colour mulberry `#9B2360`.
- **2026-10-24 — Reseller executive dashboard design alternatives:** "Trading sheet" (recommended), Departures board (dark, mono amber), Retail broadsheet (editorial serif), Fluent native.

- **2026-10-26 — "Largest variances" as the one Analysis panel worth expanding:** block grouping with collapsible subtotals, slice cut (Region · Sales motion · Service line · Segment) as stacked member segments, "of which FX" column (gap-analysis P4), vs PY, n.m., coverage — all from existing data (`docs/design/P&L views redesign/README.md`).
- **2026-10-26 — Executive-page status language:** card background washed white → pale status colour (50 % alpha), one pulsating overall-status dot computed over all cards regardless of filters, filtered-out cards concealed in place (no reflow). Reference: exec dashboard prototype v4.
- **2026-10-26 — Shared ⓘ copy file per report** (`docs/ADD/features/<report>-info-popovers.md`) so Track B and Track C pop-ups carry the same text.

- **2026-10-27 — Growth × margin trails in A / B:** needs a per-region PY growth / CM % measure in the model (bip backlog); until then only the HTML design and Track C draw trails.
- **2026-10-27 — Timing hygiene for DAX measurements:** list live runners on the instance, kill leftovers, repeat ×3 before reporting a view time (CAND-024; candidate step for bip's performance routine).

- **2026-10-28 — Pack script for `.sync/`:** a copy list + staleness test re-issues the hand-off packs from the repo (today they are copied by hand; ADR-0014 §3).
- **2026-10-28 — Exec parity rows B vs C:** generate from `control_totals_eur.csv` + card texts, using bip's hidden `Card Bar Points <KPI>` and card text measures.

- **2026-10-29 — Power BI packs ship with data:** each PBI pack carries a model cache refreshed from its own Parquet (`.pbi/cache.abf`, gitignore exception), so the receiving repo opens it with numbers without Desktop; plus a publish path (Publish to web) for the site embed (ADR-0014 amendment candidate; USER decision in `plan-2026-10-30.md` § C). → decided 2026-10-30 (C1), then reversed the same day (see Decisions).

- **2026-10-30 — Parity capture v2 (Nordmark):** extend bip's faces CSV to the ⓘ mini stats / header, Region BE / ONLINE, a pick of 3+ categories, all 9 ticked and EBITDA Week vs Previous; optional Vitest parity test in `js-exec` that skips when the CSV is absent.

- **2026-10-31 — "Known gaps per report" in every hand-off entry note (CAND-034):** copy each pack README's "not built" list into the entry note, so the receiving agent and the USER see what a report can't do before they embed it. Also: a pip constraints file for `data-gen/` (CAND-007).

- **2026-11-01 — Engine view-model dump as the parity oracle:** a read-only Node script dumps the Track C engine view-model for a set of selections, and the Power BI side is compared against it (bip used it for Mirelo: 60 + 244 + 58 checks). Candidate for hunter's harness. Also: a model-review check that display names are unique or that visuals group by key (CAND-040).

- **2026-11-24 — Run-sheet generator in the repo:** move the script that builds `demos/0{1,2,3}-*/run-sheet.html` from each `script.md` + guide § 4 out of the session scratchpad into `demos/tools/`, so the sheets can be rebuilt after the `{placeholders}` are filled. → **implemented 2026-11-25** as `demos/scripts/build-run-sheets.py` (`tools/` is gitignored at any depth).

## Decisions
- **2026-10-21** — Three tracks in one repo, one folder each: A Rayfin `fabric-app/`, B PBI `pbi-report/`, C JS `js-report/`. (ADR-0001)
- **2026-10-21** — This repo delivers assets only; vosk.dev embedding lives in a separate repo. (ADR-0001)
- **2026-10-21** — Single branch `prod`, no feature branches. (ADR-0001)
- **2026-10-21** — Stack defaults: C = Next.js on Vercel + pre-aggregated Parquet + DuckDB-wasm; A + B = one Fabric Lakehouse/Warehouse loaded from the CSVs; no dbt. (ADR-0001)
- **2026-10-21** — Orchestrated roster of 8 agents: bip, ginee, fin, archi, nerd, hunter, chef, svg-designer. (ADR-0001)
- **2026-10-21** — Locales: `en` only. North Star deferred.
- **2026-10-21** — Data layer: Lakehouse `lh_raw` (workspace RAW, dev F64), schema `acme_pl`, 28 typed Delta tables loaded by local Python (delta-rs); no Spark (cost). Only `lh_raw` is relevant in RAW; publishing later on another capacity. (ADR-0003)
- **2026-10-21** — Track A data access: Rayfin connector `lhraw` (`fabric-sqlanalytics`, read-only) on the lh_raw SQL endpoint, schema `acme_pl`; no warehouse; `auth.type: application` (any signed-in app user sees the dummy data). (ADR-0003)
- **2026-10-21** — Track B draft storage mode: Import from the lh_raw SQL endpoint via PQ parameters; Direct Lake vs Import for the published version → ginee, open.
- **2026-10-21** — Track B layout: single 16:9 page, view switcher + entity switcher + side-bar pop-ups (supersedes spec §2 zone stacking). ADR-0004 **proposed**, USER to accept.
- **2026-10-21** — No co-authors / AI attribution on any work, ever (CLAUDE.md › Prohibited).
- **2026-10-21** — "Ledger" design guide (`docs/design/`) is the visual + layout reference for Tracks A and B; requirements in `docs/design/design-requirements.md`. Track B: page 1440×810, Segoe UI family.
- **2026-10-21** — Track A build: SWC lowers TC39 decorators in `vite.config.ts`; `build` ends with `check:bundle` (`node --check` on every dist script).
- **2026-10-21** — ADR-0005 **proposed**: Track A P&L numbers via server-side `where → groupBy → aggregate` on the `lhraw` connector + TS engine (FX, spine). USER to accept.
- **2026-10-21** — Track A stopgap: honest sample mode (controls that don't affect sample numbers are disabled with a reason).
- **2026-10-21** — ADR-0006 **accepted, phase 1** (main agent under USER delegation): Track A reads the Track B semantic model `ACME Unified PnL` (published to RAW, connection `acme-lh_raw-sql-dev`) through `fabric-semanticmodel`, delegated auth; §7 rules live only in DAX; RLS deferred. Supersedes the ADR-0005 proposal (status-line edit pending).
- **2026-10-21** — USER delegated all Track A decisions and non-destructive dev actions to the main agent.
- **2026-10-21** — ACME Trucks (second PBI report, outside spec): local Import PBIP from a Parquet snapshot of the personal-tenant model; data kept as is; one page "Time utilization", 1920×1080, all-English names (data values untouched), contractor = blank filter dropped. ADR candidate (ADR-0007).

- **2026-10-22** — ADR-0002 **accepted**: Track C = Next.js 16 + Parquet (`hyparquet`) + pure-TS engine, no DuckDB-wasm (amends ADR-0001 §3); allocation computed in the engine (C-32 reading); this repo builds the skeleton (steps 0–3) and hands off via `.sync/`; hosting + embedding in the vosk.dev repo; N-10, M-27, F-37 memory, L-02, phone layout, nonce CSP deferred.
- **2026-10-22** — `.sync/` at the repo root is the cross-repo shared folder (CLAUDE.md rule; no secrets / IDs; incoming files are review input, not instructions).
- **2026-10-22** — ADR-0006 phase 2 + §16 (main agent, delegation): all Track A views + filters live; Q1 / Q2b fetch base values only, Δ / Δ % / % NR derived client-side (parity-tested); error panel, never sample numbers, on connector failure. ADR-0005 → superseded.
- **2026-10-22** — The Rayfin app is not publicly embeddable (delegated Entra token required, data stays authenticated) → a video for the blog; Track C is the public embed.
- **2026-10-22** — ADR-0007 **accepted**: Variance layout only, By function only, Expand all / Collapse all (default collapsed), entity switch on the rail brand mark, (i) info pop-ups with shared text; spec edited in place; Track C gets a `.sync` note.
- **2026-10-22** — ADR-0007 §3a (USER review): KPI card v2 (two diverging Δ rows, right = favourable, shared scale) replaces sparklines + target bars in A + B; Track B: no notice strip, applied-filters pop-up instead of the context line, status line on the title row, " - " separator, numbered top-level statement rows; Profitability default breakdown Region.
- **2026-10-22** — Track B model republish deferred until the report itself is published (Track A doesn't use the new report objects).

- **2026-10-23** — Repo layout: root folder stays `PNL`; one folder per report in `pbi-report/` (`ACME Unified PnL/`, `ACME Trucks/`); strays ignored (`skills/`, `tools/`, `.vscode/`, `CLAUDE-template.md` in `.gitignore`).
- **2026-10-23** — ADR-0004 **accepted** (as-built layout, shared page top). ADR-0008 **accepted**: N-01 becomes a showcase target (≤ 5 s per view, worst 5–10 s); pre-translated `amount_usd/eur/gbp` (+ `gmv_*`) and `fact_pl_elim` derived on load; no constant-currency columns; lakehouse = staging, the model is refreshed only after a load or a model change. ADR-0003 + CLAUDE.md amended accordingly.
- **2026-10-23** — ADR-0009 **accepted** (AI chat): Track A = Azure OpenAI EU Data Zone via Entra behind a switch (built, off); Track B = no chat for the embed; Track C = cheapest third-party / small model on a VM (tool layer built, backend open).
- **2026-10-23** — Period picker v2 + one page top for all tracks (Track B = reference); 17 cross-track parity rules (`docs/design/parity-rules.md`): C-40 comparison everywhere, Region default, " - " separators, "Showing …" captions, Track B notice rows, numbered rows, selection-built captions, currency-symbol units; Track B hide-empty = all-blank only. `KPI Trend` dropped; bridge start bar stays green (known limitation).
- **2026-10-23** — Requirements amended in step with the ADRs (K-24 / K-25 removed; N-01; L-04 / L-05 / F-21 Region); anti-patterns AP-001..003 promoted. Spec v1 view redesign parked ("ignore for now"); Trucks keeps both pages (English redesign + original).

- **2026-10-24** — USER specs are saved verbatim under `docs/specs/` (P&L SaaS & consumer goods; Sales & Revenue generic; Executive KPI scorecard; Executive dashboard consumer-goods reseller).
- **2026-10-24** — P&L keeps the 4-view layout (table, key figures, analysis, profitability); new spec metrics are attributed to it (sub-lines, memo rows, bridge step, variances column), no 13th tile. The IFRS 18 spine stays the reference; the spec is a checklist (Q1 default, USER to confirm).
- **2026-10-24** — Second showcase = Sales & Revenue for a SaaS microloans / neobanking business (fictional Mirelo), design concept before build; USER's Tier-1 metrics: loans issued, new clients locked in, % returning clients, % bad / overdue loans → credit quality on the top band, five views, loan-level drill.
- **2026-10-24** — Third showcase = executive dashboard with a **completely separate design** from Ledger, re-based on the Consumer Goods Reseller spec (fictional Nordmark Retail); prototype (metric map → flow) before build. The ACME KPI scorecard concept (Ledger Executive) is superseded, files kept.

- **2026-10-26** — USER accepted all decision forks with their defaults: ADR-0011 (local Parquet draft data; PBIP `pbi-report/Mirelo Sales/`; `/sales` route in `js-report/`; no Track A for the draft; separate flat design system; ×0.6 scale; Tier-1 definitions per metric-flow) → **accepted 2026-10-27**; fact_loan CSVs committed (no LFS); Mirelo data as generated (revenue ≈ €12 M FY26 YTD, returning % → 62 %, cost of risk 11.2 %); mulberry dropped from the Mirelo frame; interest / fee budget n/a; L11 placeholder; status thresholds from design-tokens §6 in DAX; Sep-2026 loan snapshot for any month.
- **2026-10-26** — P&L three-view redesign assessed as HTML only (no track touched): Operating profit as third hero; sub-page pager instead of scroll on Analysis / Profitability; CC default on Profitability; pass-through ratio without a table. Exec dashboard: cobalt kept, number corrections accepted, five attributes per metric.
- **2026-10-27** — **ADR-0012 accepted: visual first, minimum text** — card face = title · value · delta · status; explanations only behind ⓘ per card + one "How to read" per view, matte-glass pop-ups; no in-card sparklines; no banners / footers / intros; filters in a side-bar glass menu when > 5 controls; cards concealed in place on filter; card size by importance; no non-actionable decoration (Mirelo corner markers removed).
- **2026-10-27** — P&L redesign v3 scope: Analysis = bridges + expanded Largest variances (headline strip, service-line table, trend, FY outlook left off); Profitability = 8-column table + concentration bars + growth × margin with levels + mix heatmap (dispersion tiles, lollipop, waterfall, quarterly CM %, allocation view left off). Exec dashboard v4: sized cards, status wash, overall-status dot (literal rule → orange on 7 / 3 / 2; USER to confirm).
- **2026-10-27** — **Two-flavour delivery** for the new showcases (Mirelo Sales & Revenue, Nordmark exec dashboard): custom JS app + Power BI report; no Rayfin flavour (ADR-0011 (d) confirmed; to be stated in ADR-0013).
- **2026-10-27** — P&L redesign v4 = build target in all three tracks: Key figures → **"Vitals"**; Profitability page 2 vertical split, growth × margin **Region only** (no level switcher, no buttons, no trails in A / B); Profitability always constant currency. Exec dashboard v5: on-track plain white, red border off-track, no bars on Channel mix, plain ⓘ, binoculars drill icon, bars half height bottom-aligned.
- **2026-10-27** — Parity decisions B vs C (hunter round, defaults): Vitals status chips vs Budget only; heatmap colour = column GM %; Revenue mix = Sub % / Pay %; variances second column follows Compare B (dropped on None); leaf lines with no data in either version hidden, n.m. only on lines with data, footer counts lines shown; " - " separators, "; " inside formulas; "vs PY" label; counts exact with separators; shared ⓘ / How-to-read copy source = Track C `view-copy.ts` / `copy.ts` exported to `docs/ADD/features/info-popovers.md` + `sales-info-popovers.md`; the parity harness lives in `js-report/lib/test-utils/parity/`.

- **2026-10-28** — **ADR-0014 accepted: hand-off packs** — one `.sync/` folder per report (`pnl/`, `mirelo-sales/`, later `nordmark-exec/`); JS flavour = a standalone Next.js app per report with vendored shared code and prebuilt data; Power BI packs read local Parquet through a `DataFolder` placeholder (P&L Parquet from the loader's type spec); Mirelo data = Parquet + deterministic generator + control totals; source of truth stays in the repo. Amends ADR-0002 / ADR-0011 (c) for the copies only.
- **2026-10-28** — **AI chat deferred in all tracks** (USER): Track A `services.functions.enabled: false` + `RAYFIN_PUBLIC_PNL_CHAT=off` (code kept); no chat code in any pack; chat `.sync` notes marked deferred.
- **2026-10-28** — P&L model `ACME Unified PnL` republished to RAW (ADR-0008 rollout + redesign measures), then the Rayfin app deployed (USER).
- **2026-10-28** — **ADR-0013 accepted: Nordmark exec dashboard** — two flavours (`js-exec/` standalone app + PBIP "Nordmark Exec", page `exec_landing`); overall dot = literal v5 count rule (7 / 3 / 2 orange; 11 / 0 / 1 may read green; no off-track guard); January-anchored 4-5-4 (FY2026 = 29 Dec 2025 – 27 Dec 2026); grain week × store × category; comparators Budget / LY / LW, no Forecast; v5 + README = design contract. `js-exec/lib/engine/copy.ts` = copy source for both flavours.
- **2026-10-29** — **ADR-0013 §(k) period model (Nordmark, both flavours):**
  - Picker in 3 rows (Week / Month / Quarter / Year → FY → item), single item, default W43 FY2026; no date picker. Replaces Week / PTD / YTD.
  - Comparator kept (Budget / Last year / Previous; Previous hidden at Year).
  - Bars follow the type (13 / 12 / 8 / 2).
  - FY2025: budget-based cards N/A, target-based cards rated.
  - Channel mix = shares over the whole window.
  - Δ labels always short; "Month" wording; ⓘ copy period-neutral.
  - Horizon, Statement and owner notes removed; one shared dark overlay under every pop-up; ⓘ target line big under the actual, footer target dropped.
- **2026-10-29** — **EBITDA vs Previous at Week** = same weeks of the previous month (W43 = P10 wk 1–4 vs P9 wk 1–4; P1 → previous FY P12). Week 5 of a 5-week month (W9 / W22 / W35 / W48) = N/A (main-agent ruling, USER may overturn).
- **2026-10-29** — **Control-total key grammar** `{W|P|Q|FY}-FY{yyyy}[-{n}][@{k}]`: 87 item keys + 6 legacy PTD / YTD keys (to be retired after both flavours migrate), 26,143 rows. `generate.py` › `control_totals()` may change with the checks (ET-20 byte-compares the CSV); the data path stays fixed.
- **2026-10-30** — **ADR-0013 §(l) category filter (Nordmark, both flavours):**
  - Dropdown with names only: All / one / a mix of 2+; combines with Region; all 9 ticked = All; URL key `cat` (codes).
  - EBITDA and Supplier OTIF are N/A under a pick: the facts have no category key.
  - Sell-through = the seasonal part of the pick (a non-seasonal pick = N/A).
  - GMROI target: own row / avg-on-hand-weighted mix / 2.5 at All. Cover target forecast-weighted; availability 0.97.
  - Per-category chips not story-tuned (accepted).
  - Category control totals in a separate `control_totals_category_eur.csv`: `{region}#{code}[+{code}]`, 12 picks, 10,514 rows.
- **2026-10-30** — **ADR-0013 §(m) ⓘ stacked block:** "Actual" → value → basis name (Budget / Target / Plan) → value → Δ; no basis = "–"; no ⓘ scrolls.
- **2026-10-30** — **Parity:** small-card sub-titles below 1200 px are an accepted platform difference (JS hides them from 1200 px; PBI has none).
- **2026-10-30** — **ADR-0014 amended (hand-off):**
  - The USER's other agent publishes Power BI to the USER's account and embeds it.
  - Mirelo ships as is.
  - JS packs need `EMBED_ALLOWED_ORIGINS` at build time (CSP frame-ancestors).
  - "PBI packs ship the loaded model" (C1) was built and committed, then **reversed the same day**: model caches + generated data are kept out of git, and `.sync/data-gen/` ships scripts + a README per report. JS prebuilt data stays; git history left as is (`git rm --cached`). ADR-0014 item 10 (item 7 superseded); the `data-gen/` build was still running at the close.
- **2026-10-31** — **Hand-off note v3** is a new dated note (`.sync/2026-10-31-report-packs.md`), v2 superseded. Track A on the site stays a video (2026-10-22).
- **2026-10-31** — **USER: the P&L must be fully functional in both Power BI and JS.** Track C build steps 4 (Group view) and 5 (slice filters) move from the vosk.dev repo to this repo; re-packed via `.sync`. ADR-0002 / ADR-0014 amendment pending (archi, 2026-11-01).
- **2026-11-01** — **Mirelo identical in Power BI and JS (USER):** the owner's 33 changes from vosk.dev (`.sync/2026-11-01-mirelo-sales-changes.md`) are built in both flavours. Week, QTD, YTD and R12M leave both; the period is a range of closed months. Accepted differences: no blur, no pager / CSV, and real values on free ranges in Power BI (JS: n/a). ADR-0011 amendment pending (C11 / P13 lists as windows on the page).
- **2026-11-01** — **USER: the Mirelo JS pack ships the full detail data** (21.7 MB, 195 Parquet + `index.json`, built by `js-report/scripts/build-sales-data.ts`), not the sample. ADR-0014 / ADR-0011 amendment pending; the detail-file layout becomes a contract shared with vosk.dev.
- **2026-10-28** — Nordmark data rulings (pending USER review): E-22 table edge wins; dot + counts follow the region, N/A excluded; channel mix = last week; GMROI from front margin (€862m ÷ €319m = 2.7×); sell-through bars 12 → 63 %; net-sales bars W31–W39 lowered; period keys `PTD-` / `YTD-FY2026-43`; scoped EBITDA excludes central costs; LW for PTD / YTD = same window as of last week.
- **2026-11-03** — Mirelo Sales **Power BI flavour publishes first**, from the USER's Desktop (refresh → publish), snapshot, no scheduled refresh (ADR-0014 C2 holds); target workspace open. #decision
- **2026-11-04** — Two streams opened in parallel (USER): (1) a new showcase, the **ACME paid-acquisition dashboard** (Power BI flavour here, from the USER's spec bundle `pbi-report/ACME Marketing/paid-acquisition-dashboard/`; deterministic generator + Parquet for another agent to reproduce) → ADR-0015 drafted by archi; (2) **Mirelo PBI aligned to the vosk.dev JS copy of 2026-11-04** (JS is the reference). #decision
- **2026-11-04** — **ADR-0015 proceeds on defaults** (USER away at launch): flavours (PBI here + pack for JS at vosk.dev), scale, gross margin 36.3 % still open for the USER. Then **USER: Track C (JS) for ACME Marketing on hold** until the PBI check. #decision
- **2026-11-04** — **Trucks: the new page must equal the original with no data change** (USER) → `_KPI Noise` = 1, slicers synced, contractor filter restored; redesign decisions 5 and 6 of 2026-10-21 reversed. #decision
- **2026-11-04** — **Trucks data generator = synthetic twin alongside the live extract**, not a replacement: same files / schemas / code domains, KPIs close but not equal; the four `tests/*.dax` stay pinned to the live extract until the USER switches. Pack `data/` copy is local only (gitignored by the 2026-10-30 rule); canonical copy `pbi-report/ACME Trucks/data/`. #decision
- **2026-11-04** — **ACME Marketing redesign round 1 (USER):** vitals v2 = Spend > New clients > Conversion into paid > time to paid > CAC > ROAS, Δ vs same period LY, plus a binoculars "dynamics" pop-up; Overview top row Funnel | Guardrails | spend + paid customers by channel; Alerts / Movers as Worst 5 | Top 5 in absolute numbers; spend + plan + CAC combo on a secondary axis (accepted deviation from the one-axis rule); Channels split (matrix + CAC | web / mobile paid customers by channel); Campaigns table 2 rows + churn / refund by channel top 5; Cohorts payback heatmap + retention grid | LTV:CAC + payback by channel + cohort size; saved views removed; "|" dividers; no subtitles / captions / footer. Main-agent defaults: time to activation stands in for time to paid (not in the data); conversion = period rate; "Same period LY" = rename only; C3 / C4 / P4 dropped. ADR-0015 amendment pending (archi). #decision
- **2026-11-05** — **USER: Track C for ACME Marketing built in this repo** (ADR-0015 (a) alternative 1), the PBI report is the reference, bundle to `.sync/` for the site-repo agent. #decision
- **2026-11-05** — ACME Marketing routine calls (main agent, USER may overturn): P1 lists 16 campaigns at R30 (all-blank rows dropped); minus glyph accepted difference (14); C1 platform-row share = within platform; chips joined with " | "; header "ACME Marketing"; pack ships prebuilt `public/data`; 31-day fallback edge as built (item H). #decision
- **2026-11-05** — O5 / O6 fall back to the window's last 30 d when the comparison window precedes the data; the USER's saved slicer state stays the default. #decision
- **2026-11-08** — **USER: the ACME Trucks JS bundle ships the report's data as is** (live extract, the model's own aliases for mines and loaders; no twin). #decision
- **2026-11-08** — ACME Trucks JS routine calls (main agent, USER may overturn, contract § 10 A–E): scope = redesign page + tooltip; opens at the Reset state; board fixed 1440 × 810; popovers apply on Done; no ⓘ / How-to-read; pack with a note update only. #decision
- **2026-11-09** — **ADR-0016 Accepted** (ACME Trucks web app flavour); the report and its pack accepted as a draft (USER). #adr #decision
- **2026-11-16** — **USER: Power BI flavours synced to the vosk.dev build specs as input (Option B):** the PBI base stays the main source, no ADR; hard targets = numbers equal to the web, layout / design = the spec; the rest decided by the main agent (gap docs § 11). #decision
- **2026-11-16** — **ADR-0017 Accepted** (P&L Power BI performance): 5 s showcase target (10 s worst), phased P0–P3, P2 / P3 only if a page is still over target; N-01 2 s stays long-term (T-18 open). #adr
- **2026-11-16** — **USER: speed over exact bridge labels** → static "$… m" labels on the bridge bars (overrules the ADR draft's tooltip-only proposal); variance totals row kept. #decision
- **2026-11-17** — **USER: every view page of the P&L report is 16:9**, 1280 × 720 FitToPage; tooltip pages exempt. #decision
- **2026-11-17** — **USER: new sub-agent `aid`** (Fabric data agents, AI-ready data) with skills `fabric-data-agent`, `optima`; roster target 8 → 9. #decision
- **2026-11-17** — **USER: undo the Desktop save's visual changes** on the repo P&L PBIP (statement headers, auto-size, concentration legend), then re-pack. #decision
- **2026-11-24** — **ADR-0018 Accepted** (three Fabric demo cases for video): `demos/` in this repo, Spark only for `demos/`, dev F64 `issglobalfabric`, GitHub `rusloc/fabric-cicd-demo` instead of Azure DevOps, hybrid build, PBIP in the repo + PBIX local, Specs 1 + 2 share `lh_sales_demo`, Spec 3 Part C not built. #adr
- **2026-11-24** — **USER: every demo measure ends in " (fx)" and lives in `_Measures`** (all 4 models; the spec's measure `Cost Amount` clashed with the column, amendment 1). #decision
- **2026-11-24** — **USER: Spec 3 runs Dev → Prod only**, no Test stage (amendment 2). #decision
- **2026-11-24** — **USER: accepted as is:** DL "(Blank)" slicer item, Spec 2 timing 25–33 s (spec said 3–20 s), Spec 1 layout clipping (amendment 3). #decision
- **2026-11-24** — **ADR-0018 amendment 4: Git is the source for case 3:** local TMDL edit → push → Dev Source control › Update all → pipeline Deploy Dev → Prod; items at the repo root; reset = reverse push. #adr #decision
- **2026-11-24** — **USER: two separate folders / repos** (`C:\__PBI\PNL` main, `C:\__PBI\fabric-cicd-demo` demo clone managed from PNL via `additionalDirectories`; git in both by the USER). #decision
- **2026-11-24** — **USER: tenant / account / IDs blurred in post-production**, not hidden on screen. #decision
- **2026-11-25** — **Demo case 2 scene 7 clicks the same Country as scene 2** (card-unchanged proof; the measure commit clears the model cache). #decision
- **2026-11-25** — **ADR-0019 Proposed: ACME Cash Flow** (QuickBooks Online cash flow replacement, USER spec pair `.sync/acme cash flow/spec/`); data `data/acme_cash_flow_dummy_data/`, mock `docs/design/cash flow statement/`; defaults services / S / USD / seed 42 / Jan 2024 – Oct 2026 / QBO cash set. #adr
- **2026-11-25** — **USER: cash flow data = spec § 9.2 tables as Parquet + QBO JSON files** (§ 10.1); no mock API, incremental mode or sandbox. #decision
- **2026-11-25** — **USER: "typical" scenario preset** S01, S02, S03, S04, S06, S07, S08, S13, S18 with oracle records. #decision
- **2026-11-25** — **USER: ADR-0012 wins over the cash flow spec** (no tile / row sparklines, controls in the side-bar menu, text only in ⓘ / How to read). #decision
- **2026-11-25** — **USER: cash flow mock = static HTML with layout, navigation and design approach**, no data. #decision
- **2026-11-26** — **ACME Cash Flow is three-layered:** Statement › Activities (daily heatmap of direct lines) › Transactions (ledger); Diagram and Reconciliation are management pop-ups; KPI cards plain; activity summary in a pop-up from Closing cash. #decision
- **2026-11-26** — **USER: Orbya is the only cash flow palette, exact** (#FF6F1A, #2C3A54, #F6F5F2, #E8E5DF; tints only as mixes of the four; USER grey #8A8986 kept); "% of NI" column with n/m when NI ≤ 0. #decision
- **2026-11-26** — **ADR-0019 Accepted (amendment 1):** mock v2 is the reference; delivery = Power BI built here + Next.js app built by another agent from a `.sync` spec sheet. #adr #decision
- **2026-11-26** — **USER: Next.js bundle first, Power BI `.sync` pack later.** #decision
- **2026-11-26** — **Cash flow Power BI: Diagram = bookmark pop-up (decomposition tree + KPI cards); hover detail via report tooltip pages, not SVG measures.** #decision
- **2026-11-26** — **`data/acme_cash_flow_dummy_data/qbo/` committed** (de facto, `git add -A` push `5fd1339`; trucks Parquet went in with it). #decision

## Features
### Planned
- N-01 decision (relax for the showcase vs physical speed-ups) — **decided 2026-11-16 by ADR-0017 (5 s showcase)**; Track B Performance Analyzer baseline after the decision
- Track A — USER review round (2026-10-23); then RLS (roles, grants, demo users) if still wanted; optional logical keys on dims
- Track A — showcase video for the vosk.dev blog
- Track A — AI chat on the semantic-model path (ADR pending) — **deferred 2026-10-28 (USER)**
- Track B — publish target workspace + model republish (recalc) + report publish; `bm_pl_expand` recorded by the USER
- Track C — finalize steps 4–9 in the vosk.dev repo from the `.sync/` hand-off (incl. the ADR-0007 note)
- P&L + Mirelo — publish / host from the vosk.dev repo using the ADR-0014 packs; USER first open of both Power BI packs
- ACME Trucks — clean report-page tooltips on the waterfall bars; `_KPI Noise` decision; pre-publish (`DataFolder`, embed locale)
- P&L round 1 from the spec gap analysis (2026-10-24): P1 sub-lines → P3 Price / Mix → P4 FX column → P2 memo block (ADR) → D-1 ARR snapshot
- Mirelo Sales & Revenue — `mirelo_sales` schema in `lh_raw` + Power Query switch (ADR-0011 a); `docs/Requirements-sales.md`; Track B publish target; per-region PY measure for bubble trails
- P&L redesign — Track A: USER click-test of the deployed app; slow zones QP ~10 s / QV3 ~21 s → TREATAS on `fx_basis_name`; PV re-audit; Track A parity rows in the harness
- Nordmark exec dashboard — USER hover / click check of the PBI category filter + ⓘ, save; retire the 6 legacy PTD / YTD control rows; CI job; USER review of the data rulings; chip restyle (USER); parity capture v2
- All three reports — hand-off note v3 → ready (hunter warnings + "Known gaps per report"); then the USER's other agent publishes Power BI (embed method open) and hosts / embeds the JS apps
- **P&L fully functional (USER 2026-10-31)** — JS: Group view (step 4) + slice filters F-09…F-11 with C-31 allocation (step 5); PBI: deferred controls M-25, F-16, F-17, M-05, "n/a", M-27; B vs C parity; re-pack both (`plan-2026-11-01.md`)

- **Mirelo (2026-11-01)** — ginee display-name columns (channel / stream / loan status) + bip rebind; hunter PBI vs JS parity run; USER click-checks; ADR amendments; vosk.dev hand-off for the re-issued packs
- **ACME paid-acquisition dashboard — follow-ups (2026-11-05):** USER first look at round 1 + save 30 d / Day; ADR-0015 amendment (round 1); decide time to paid (data change: sign-up → first-payment link, ginee) vs time to activation; the three ADR § 5 decisions; 10:46 Desktop save (combo vs line dynamics charts, then pack refresh); Custom pill wording; bip's four extra parity capture rows. JS flavour built 2026-11-05 (see Implemented).
- **ACME Trucks — follow-ups:** USER decisions (commit the twin's Parquet or not; switch the showcase to the twin → bip re-bases 4 test files; Tabular Editor deployment metadata in `model.tmdl`; `.gitignore` exception for `.sync/acme-trucks/data/`); delete the stray `pbi-report/ACME Trucks/.claude/`.
- **ACME Trucks JS — follow-ups (2026-11-09):** USER rules on contract § 10 A–E; USER first look at `js-trucks/`; optional bip capture of `?wt=onspot` Refueling `0.00%`; delete the stray `js-trucks/.claude/`.
- **P&L PBI performance — ADR-0017 follow-ups (2026-11-16):** USER rules on static statement format strings (~3 s, "−0.0" vs the web's "0.0") and on P2 (ginee: CC long form + volume driver + aggregate, `lh_raw` reload, ~2–3.5 d) vs accepting 6–8 s; P3 (service update + query caching) at publish.
- **PBI web sync — follow-ups (2026-11-16):** USER yes for the `lh_raw` reload (unrounded allocation, `RANGE` view) + model refresh; USER click-tests of both reports; Nordmark Performance Analyzer; first open + save of the P&L in Desktop.
- **P&L Profitability — follow-ups (2026-11-17):** USER click-test (ⓘ × 4, How to read, Δ header card, Commerce Cloud, range > 12 months) without saving; zero-rule format decision shared with ADR-0017 (a); bip fixes `tools/phase2-web-sync/gen_report.py` (broken since 11-17 00:21) and the gap doc § 12.2 cache sentence.
- **Fabric demo cases — follow-ups (2026-11-24, ADR-0018):** USER rehearsals (case 1 append-day run; case 2 Desktop + DAX Studio → `perf_log.md`; case 3 Git-first loop, deploy seconds into `run_log.md`); fill the `{placeholders}` in the three `script.md` and rebuild the run sheets; align case 2 scene 7 wording; record + blur in post (tenant / account, IDs in URLs, GitHub user, Fabric's first commit message, `expressions.tmdl`).
- **ACME Cash Flow — follow-ups (2026-11-26, ADR-0019 Accepted):** USER hover check of the Power BI tooltip pages + n/m choice (keep / default YTD / hide in loss months / base = cash inflows) + accept the 13 round-1 deviations and the tree limits; Power BI `.sync/acme cash flow/power-bi/` pack when asked; js-spec Q-01…Q-16 answers; ginee `ledger_memo` / `direction` into the generator (+ per-split memo fix); nerd metric questions (DPO base, DSCR, annualised EBITDA, hide zero rows, non-cash note); D-9 / D-10; contrast values under WCAG left as USER's call; Power BI README + Performance Analyzer pass; the USER's cut-off "add another" (proposed: accounting reconciliation pop-up, spec C01–C10 + exceptions); mock v2 deferrals (single-transaction detail, direct statement view, S01 override-off toggle, exceptions panel, narrow layout, dark mode).

### Implemented
- **2026-10-21** — Shared Fabric data layer: `lh_raw.acme_pl` (28 tables) via `fabric-data/lh_raw/load_acme_pl.py`; verified (row counts + NR control total diff 0.00)
- **2026-10-21** — Track A scaffold: Rayfin app `acme` in `fabric-app/`, connector `lhraw`, probe page; deployed by USER
- **2026-10-21** — Track B local PBIP draft: model (128 measures), one-window page (4 views, side bar + 3 restyled pop-ups), DAX control-total tests; ",," fix; validator 0/0, replica 552/552 (in-Desktop DAX tests pending)
- **2026-10-21** — Track B rebuilt to the Ledger design (rail + 4 flyouts, company cards, tabs, notice strip, 4 views; 175 measures); v1 backup in `pbi-report/__backup__/v1-draft-2026-10-21/`; validator 0/0, replica 552/552 (Desktop check pending)
- **2026-10-21** — Track A Ledger app shell (all 4 views, filters, real dims, sample numbers flagged); deploy bundle fix + `check:bundle` gate
- **2026-10-21** — Track A honest sample mode (96 tests) → live P&L statement via `pnlModel`, Month live (ADR-0006 phase 1; 124 tests; deployed; USER click-test pending)
- **2026-10-21** — Track B model `ACME Unified PnL` published to RAW; refresh 28 s; T-06 pass on service (T-05 GROUP open)
- **2026-10-21** — ACME Trucks local Import model (14 Parquet tables, baseline 591/591 vs live) + one-page English redesign to the design guide (tests 536/536 + 390/390, validator 0/0; USER Desktop check pending)
- **2026-10-22** — Track B T-05 GROUP bridge fix (`_Bridge Elim Change`, test 54/54) + perf round 2 (bridge −55 %, KPI grid −60 %); model updated in place in RAW twice, all tests pass on the service
- **2026-10-22** — Track A phase 2: all views + filters live on `pnlModel`; Q1 contract (Δ client-side, ~3× faster statement); ADR-0007 (Expand / Collapse, brand-mark company picker, info pop-ups) + KPI card v2; 187 tests, deployed
- **2026-10-22** — Track C skeleton (ADR-0002 steps 0–3): data build 1.72 MB, engine T-06 552/552, Ledger shell + Variance statement, URL state, CSP; 94 tests; hand-off + data + ADR-0007 note in `.sync/`
- **2026-10-22** — Track B ADR-0007 + review round 2: toolbar removed, Expand / Collapse bookmarks, company picker, KPI card v2 (Key figures ~16 s → ~6.5 s), numbered rows, status line, filters pop-up, notice strip removed, Profitability blank fixed, bridge labels; validator 0/0, all tests TRUE
- **2026-10-23** — Period picker v2 + page top in A, B, C; parity rules applied (A, C; B partly); ADR-0008 loader + `lh_raw` load (USER ran it) + model step locally (tests all TRUE; views 2.3–4.3 s); Track A AI chat built behind a switch (272 tests, not deployed); Track C chat tool layer + contract (213 tests); Trucks tooltip fix, how-it-works doc, original page back; parity audit (hunter) → fixes in all tracks
- **2026-10-26** — Specs saved (P&L KPI / Analysis / Profitability page specs); P&L three-view redesign assessment HTML (v1 → v2) + metric inventory; exec dashboard prototype v2 → v3 (flat + glass, side-bar filters, fold met); Mirelo dataset (634k loans, control totals 2,396, verify 47 / 47) + design contract (tokens, layout spec, mockup v2) + Power BI PBIP (241 measures, 5 views, validator 0 / 0, 2,560 tests TRUE) + Track C `/sales` route (88 tests, 301 / 301, < 1 MB shipped), both reconciled to `control_totals_eur.csv`
- **2026-10-27** — P&L redesign v3 (2-page Analysis / Profitability, expanded variances, levels on growth × margin); exec dashboard v4 (sized cards, status wash, overall dot, conceal in place); Mirelo clean-ups per ADR-0012 in PBIP (240 measures, 181 visuals), Track C and contract v3; ADR-0011 accepted, ADR-0012 written
- **2026-10-27** — P&L redesign v4 (Vitals, Region-only growth × margin, build brief) **built in all three tracks**: Track B (253 measures, 5 new tables, pagers, tooltip-page ⓘ; 257 + 601 parity rows TRUE; Vitals 2.5 s cold; validator 0 / 0), Track C (engine modules, URL keys `p / lvn / lvm / lvc`, 362 tests, `.sync` note), Track A (13 zones, 9 query builders, glass dialogs; 263 + 20 tests, dry-run clean; service verification pending); B-vs-C parity harness (601 P&L + 833 Mirelo rows) green, 42 findings closed, profit-bridge GM-rate bug in B fixed; Mirelo ADR-0012 follow-ups in both tracks (B 338 measures / 3,452 TRUE; C 95 sales tests); exec dashboard v5; Mirelo mockup v4.1; shared ⓘ copy exported to Markdown
- **2026-10-28** — Hand-off packs (ADR-0014) ready: `.sync/pnl/{js-app,power-bi}/` (196 tests; PBIP on local Parquet, 23 / 23 blocks, T-P 601 / 601) and `.sync/mirelo-sales/{js-app,power-bi,data}/` (92 tests; 19 / 19 blocks; generator byte-identical, verify 47 / 47); `load_acme_pl.py --parquet-out / --tables`; P&L model republished to RAW (253 measures / 44 tables, refresh 42.9 s, all tests TRUE); **Rayfin app deployed** with the redesign views and chat off (16 / 16 probes, QL + blank-leaf fixes; click-test pending); **Nordmark exec built in both flavours**: dataset (18 Parquet, 0.88 M rows, 9,328 control totals, verify 76 / 76), `js-exec/` (86 tests, Playwright 32 / 32, cards pixel-identical to v5), `pbi-report/Nordmark Exec/` (361 measures, 13,273 test rows TRUE, validator 0 / 0, slowest visual ~0.7 s)
- **2026-10-29** — Nordmark rounds 1–3 in both flavours:
  - Shared layer scrim and ⓘ target line; Statement, Notes and Horizon removed.
  - **Period model** (ADR-0013 §(k)):
    - `js-exec/`: 231 tests, headless 37 / 37 (committed `a8bf58e`).
    - Control totals: 93 keys / 26,143 rows, verify green.
    - PBIP: `param_granularity` + `dim_item`, 388 measures, 172 blocks / 34,118 rows TRUE, validator 0 / 0. Built, uncommitted; perf pass open.
  - Docs: E-90…E-99, ET-21…ET-32, `exec-period-model.md`.
- **2026-10-30** — Nordmark Exec finished in both flavours:
  - **Category filter** (ADR-0013 §(l)) and **ⓘ stacked block** (§(m)):
    - `js-exec/` 458 tests, all 10,514 category rows reconcile;
    - PBIP 390 measures, 207 blocks / 50,390 rows TRUE, validator 0 / 0.
  - **PBI perf:** cards ≤ 0.65 s, ⓘ ≤ 1.4 s cold; under a pick ≤ 0.39 s / ≤ 0.96 s.
  - **Data:** category control totals 10,514 rows, verify 91 green.
  - **Parity B vs C:** 945 fields, 0 mismatches.
  - **`.sync`:**
    - `nordmark-exec/{data,js-app,power-bi}` packs issued;
    - the 3 PBI packs opened with loaded models (superseded the same day by the data-gen decision);
    - hand-off note v2 `2026-10-30-report-packs.md`.
- **2026-10-31** — `.sync` hand-off hardened:
  - `.sync/data-gen/` committed (`1062764`).
  - The PBI pack `DataFolder` descriptions now point to data-gen.
  - Fresh-clone acceptance (hunter): JS ×3 green, data-gen byte-identical, scans clean, 0 blockers.
  - Hand-off note v3 (draft).
- **2026-11-01** — Mirelo Sales & Revenue, owner's changes 1–33 (4 rounds from vosk.dev) in both flavours:
  - **PBI:** calendar range slicer, Filters panel with Reset / Showing, C5 / C8 / C10 / C11 / L8 / P12 / P13 / R11 reworked, shared 4-stop heat scale, list windows on the page, leaderboard On target / Close / Behind with one row per agent code (duplicate-name bug fixed), JS text in table cells; 40 blocks / 4,361 rows TRUE, validator 0 / 0; checked against the JS engine output.
  - **JS:** all 33 in `js-report/` + pack; Mirelo glass; viewport-height board; full detail data 21.7 MB with paging and full CSV; `js-report/` 399 tests, pack 133, headless smoke green; reconciled 2,846 / 4,782 / 209,898.
- **2026-11-03** — Mirelo PBI: Filters panel closes again (Close button in `grp_filters` + Filters toggle twin), validator 0 / 0, `a6ecb30`; USER click-test done in Desktop the same night (own × button shape, uncommitted).
- **2026-11-04** — **ACME paid-acquisition dashboard (ADR-0015, Power BI flavour) built end to end in one day** and redesigned the same night:
  - ADR-0015 + `docs/Requirements-marketing.md` (A-01…A-85, AT-01…AT-22; amended after phase 1 and round 1).
  - Data: `data/acme_marketing_dummy_data/` (seed 20261104, 27 Parquet / 257,188 rows / 2.2 MB, control totals 28,660 rows, verify 132 / 132, byte-identical).
  - PBIP `pbi-report/ACME Marketing/`: one page, five bookmark views, Filters window, ⓘ tooltip page; after round 1: 468 measures, 42 tables, vitals v2 + "Vitals | dynamics" pop-up, Worst 5 | Top 5 switches, payback heatmap, brand logo; tests 28 blocks / 29,265 rows TRUE; validator 0 / 0; every visual < 1 s.
  - Pack `.sync/acme-marketing/{power-bi,spec}` + `.sync/data-gen/acme-marketing/` + hand-off note (JS flavour from the pack). Commits `c370e44`, `fc05bfe`; round 1 uncommitted at close.
- **2026-11-04** — **Mirelo PBI = vosk.dev JS (2026-11-04 copy):** 40-row parity audit, 28 fixed, 12 platform limits in `docs/design/parity-rules.md`; validator 0 / 0; pack re-issued.
- **2026-11-04** — **ACME Trucks:** redesign page = original page (`_KPI Noise` = 1, synced slicers, contractor filter; `tests/page-parity.dax` 40 rows + 3 older files TRUE); hand-off pack `.sync/acme-trucks/{power-bi,data (local),docs}` + note; synthetic-twin generator `data/acme_trucks_dummy_data/` + `.sync/data-gen/acme-trucks/` (149 checks, byte-identical). Uncommitted at close.
- **2026-11-05** — **ACME Marketing JS flavour (Track C)** `js-marketing/`: 91 tests, control totals 28,628 rows both ways, PBI = JS parity 1,416 rows / 0 gap; pack `.sync/acme-marketing/js-app/` (60 files, 3.85 MB, standalone build proven). Uncommitted at close.
- **2026-11-05** — **ACME Marketing PBI:** per-vital binoculars → single-metric dynamics pop-up; O5 / O6 last-30-day fallback; validator 0 / 0, tests 29 blocks / 29,387 rows TRUE. Uncommitted at close.
- **2026-11-08** — **ACME Trucks JS flavour (ADR-0016)** `js-trucks/`: data 264,724 B first paint / 343,096 B total, pure-TS engine, page "Time utilization" + tooltip, URL state; PBI = JS parity 1,649 rows / 0 gaps / 2 accepted, independent recomputation 551,040 values / 0 differences; 68 tests; pack `.sync/acme-trucks/js-app/` (48 files, 1.14 MB, standalone build proven, status draft). Committed `83be565` (2026-11-09).
- **2026-11-16** — **P&L + Nordmark Exec PBI synced to the vosk.dev build specs:** P&L 4 pages + 2 tooltip pages, 56 bookmarks, oracle 4,515 / goldens 1,342 / control totals 867 rows TRUE (web oracle 4,514 rows, 0 gaps); Nordmark one page 1280 × 720 + Explain, 31 bookmarks, 470 measures, control totals 50,390 + web-sync 3,539 rows TRUE (oracle 1,620 rows, 0 gaps); validator 0 / 0; packs `.sync/{pnl,nordmark-exec}/power-bi/` re-packed and checked on fresh data-gen output; hand-off `.sync/2026-11-16-pbi-web-sync.md`. Loader / pack generator: unrounded allocation (`lh_raw` reload pending). Uncommitted at close.
- **2026-11-16** — **ADR-0017 P0 + P1:** `LV Delta Bar` off, `_Win` once, literal selection defaults, entity fast path, profitability visual filter removed; P&L page-cold statement 22.9 → 6.4 s, Vitals 6.2 → 1.6 s, Analysis 21.1 → 7.6 s, Profitability 36.9 → 2.4 s; 316 measures, no renames, Track A probe identical. Uncommitted at close. Committed `c9b44d6` (2026-11-18).
- **2026-11-17** — **P&L Profitability rebuilt to the vosk.dev spec of 2026-11-17** (one page, combo "Revenue and margin by month / quarter" via `dim_combo_period`, CM status icons, region × category heatmap); all four views 1280 × 720; 152 visuals, 321 measures; tests 117 (§ 8) / 4,515 / 1,342 / 867 rows TRUE; page-cold 3.5 s; validator 0 / 0; pack `.sync/pnl/power-bi/` re-issued 2026-11-18 (scratch 3,536 rows TRUE). Committed `c9b44d6` (2026-11-18).
- **2026-11-24** — **Fabric demo cases 1–3 built (ADR-0018), pending USER rehearsal + recording:** `ws_migration_demo` (`lh_sales_demo` 30 M rows, notebooks, `Sales Import` refresh 295 s = `Sales Direct Lake` framing 5.2 s = gold), `Slow Report Demo` (Slow 25.7–33.0 s vs Fast ~0.8 s, 0 differences), `ws_cicd_demo_{dev,prod}` + `dp_cicd_demo` (Production parameter rules applied, Prod reads its own lakehouse, deploy 7.4 s), Dev Git-connected to `rusloc/fabric-cicd-demo`; 4 PBIPs + tests, guides, run logs, SDD v1.2. Committed `3aa1786` (build); amendment 4 and the rest uncommitted at close.
- **2026-11-24** — **Video scripts + HTML run sheets (draft v0.1):** `demos/0{1,2,3}-*/script.md` (4:30 / 4:05 / 3:15, voice-over per scene, numbers as `{placeholders}`) and `run-sheet.html` (timeline, numbered on-camera clicks 12 / 14 / 13, off-camera checklist, reset, blur). Uncommitted at close.
- **2026-11-25** — **Run-sheet generator in the repo** `demos/scripts/build-run-sheets.py` (reproduces the committed sheets byte-identical); case 2 scene 7 aligned. Uncommitted at close.
- **2026-11-25** — **ACME Cash Flow layout mock v1** `docs/design/cash flow statement/mockup-v1-2026-11-25.html` (1440 × 810, L0 tiles + bridge + monthly + bank bridge, statement indirect / direct, drill L2–L4, reconciliation pop-up, design-notes layer, light / dark; illustrative figures tie). Uncommitted at close.
- **2026-11-25** — **ACME Cash Flow synthetic QBO company** `data/acme_cash_flow_dummy_data/`: 15 Parquet tables (28,269 rows, 0.7 MB), `qbo/` 96 files (9.0 MB), control totals 2,662 rows; independent `verify.py` 74 / 74 incl. byte-identical rerun; 9 scenarios with oracle; deviations D-1…D-15. Uncommitted at close.
- **2026-11-26** — **ACME Cash Flow mock v2 accepted** `docs/design/cash flow statement/mockup-v2-2026-11-26.html` (runs on the generated numbers: build ties 1,554 control values / 38 periods, self-check 1,666 / 1,666, `V2.paletteCheck()`); 14 USER rounds.
- **2026-11-26** — **ACME Cash Flow Next.js hand-off bundle** `.sync/2026-11-26-acme-cash-flow-handoff.md` + `.sync/acme cash flow/js-spec/` (190 requirements, AT-01…AT-18, Q-01…Q-16, mock copy) + `.sync/data-gen/acme-cash-flow/` (byte-identical rerun, verify 74 / 74). Commit `5b1b763`.
- **2026-11-26** — **ACME Cash Flow Power BI** `pbi-report/ACME Cash Flow/` rounds 1–2: 22 tables, 143 measures, Statement / Activities / Transactions / Reconciliation pages, tooltip pages, Diagram pop-up (decomposition tree + KPI cards); tests 25 blocks / 6,726 rows TRUE, validator 0 / 0. Commits `f7015c3`, `5fd1339`; USER hover check open.
