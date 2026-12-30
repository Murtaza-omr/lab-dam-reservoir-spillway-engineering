# LAB 67 — Test log / سجل الاختبار

Date: 2026-12-30 (Asia/Baghdad slot 18:00). Built and tested locally only;
publishing is handled separately. Developer: المطور مرتضى / Developer Mortada.

## Default values (hand-computed in Python before building, matched by page)

- S1 gravity dam: W=36,720 kN/m, Pu=14,837.6, U=6,891.5, V=29,828.5,
  ΣH=17,416.0, xR=26.43 m, e=3.93 m (inside middle third, B/6=7.5),
  qToe=1,010.1 kPa, qHeel=315.6 kPa, FS sliding=1.414, FS overturning=2.027.
- S2 reservoir: dead=6.20, FSL=235.71, live=229.51, flood=37.79 Mm³;
  evaporation=0.694 m³/s, net draft=6.094 m³/s, days of supply=435.9,
  labelled simplified yield=22.66 m³/s.
- S3 spillway: Le=58.4 m, Q=981.1 m³/s, gate=257.5 m³/s, q=19.62 m²/s,
  V1=16.35 m/s, Fr1=4.766, y2=7.51 m, basin≈45.81 m, σ=0.316.
- S4 routing (labelled synthetic triangle): peak outflow=1,353.1 m³/s at 26 h,
  attenuation=24.83%, lag=12 h, max depth=58.918 m, rise=3.918 m.
- S5 seepage: q=2.143e-4 m²/s, total=0.0857 m³/s, i_exit=0.595, ic=1.000,
  piping FS=1.680, uplift with drain=6,891.5 vs without=13,243.5 kN/m.
- S6 embankment: u=15.2 kPa, slope FS=1.329, retention=0.075 (met),
  permeability=7.50 (met), final settlement=268.6 mm, Tv=0.2222, U=53.2%,
  s(t)=142.9 mm, t90=3.82 yr.
- S7 hydropower: V=4.244 m/s, hf=0.551 m, minor=1.377 m, Hnet=50.072 m,
  P=53.05 MW, E=209.1 GWh/yr, hammer ΔH=25.96 m (Δp=254.6 kPa).
- S8 sediment/freeboard: C/I=0.1286, labelled Brune TE=93.8%,
  deposited=1.563e6 m³/yr, life=287.9 yr, setup=0.023 m, Hs=1.711 m,
  required freeboard=3.089 m, margin=+0.411 m, checklist starts 0/16.
- S9 labelled synthetic CSV (25 hourly rows): peak in=1,450 @h10,
  peak out=918 @h14, attenuation=36.69%, lag=4 h, balance error≈0.00036 Mm³,
  level–storage slope=0.08333 m/Mm³, R²≈1.0000.
- Dashboard: 14 KPIs, all matching section results exactly.

## Self-test

- `node --check` on all 3 inline scripts: OK.
- Headless DOM harness: defaults above reproduced exactly; invalid input
  clears its section and KPI; bad CSV rejected with line numbers; language
  switch AR/EN with no missing i18n keys (182 keys); export 298 rows after
  fixes (inputs + results + routing series + uplift points + CSV rows + meta).

## 20 independent test agents (each covered all nine sections)

Angles: (1) gravity-dam math, (2) reservoir/spillway math, (3) Modified Puls
routing, (4) seepage/embankment math, (5) hydropower/sediment math,
(6) CSV strictness, (7) invalidation/export blocking, (8) bilingual,
(9) accessibility, (10) 390px mobile, (11) Sabouna AI, (12) export,
(13) charts, (14) animation/reduced-motion, (15) labelling honesty,
(16) extremes (267 cases), (17) documentation consistency, (18) security/XSS,
(19) cross-section consistency (502 checks), (20) full user journey/files.

PASS outright: 1, 2, 4, 5, 9 (small notes), 10, 11, 12, 14, 18, 19, 20
(pending this log). FAIL with real defects found: 3, 6, 7, 8, 13, 15, 16, 17.

## Real defects found and fixed

1. Routing bisection bracket saturated silently at extreme peaks
   (peakQ=200,000 gave clipped outflow/lag) → bracket now expands until it
   contains the solution; added Δt≥duration error, coarse-Δt and
   gamma-peak-outside-window warnings, initial-level-at-crest note.
2. CSV header-only input crashed and left stale results → minimum-rows check
   fixed; CSV value bounds added (hour ≤1e6, flows ≤1e7, |level| ≤1e5,
   ≤100k rows) so Infinity/NaN can no longer enter state/export; error
   collection no longer loses monotonicity errors after a bad row; R² clamped.
3. Editing CSV text left stale results/chart and export unblocked → live
   re-analysis on every edit.
4. Invalid section 6 still drew the FS=1 reference line → chart now empty.
5. Labelling gaps: sample-download button, section-9 chart title, dashboard
   routing chart + routed-peak/attenuation KPIs, required-freeboard result,
   section-5 equation (Arabic + English) now carry synthetic/simplified labels.
6. Bilingual gaps: 12 chart aria-labels, document.title, event log
   re-rendered per language, export status cleared on switch/input.
7. Accessibility: Escape returns focus to Sabouna button; cross-field errors
   mark the involved fields aria-invalid (incl. CSV textarea + red border);
   `<main>` landmark; checklist `role=group`.
8. Negative effective stress warning at high ru; Sabouna pupils respect
   reduced-motion; Sabouna local keywords extended (days of supply, reservoir
   life → sediment section, consolidation) and safety-refusal phrases widened.
9. Documentation: Terzaghi bounds wording ≤5/≥4, energy equation /1000 GWh,
   README English section summary, MODEL_NOTES SMB + Brune formulas,
   CSV sample wording (25 hourly rows).
10. Export completeness: routing series + uplift points exported, null results
    as explicit empty rows, UTF-8 BOM, CSV formula-injection guard.

## Independent re-check (4 agents A–D) after fixes

- A (routing/CSV/slope chart): PASS 38/38, incl. peakQ=200,000 now
  peakOut=158,150.3 matching independent Modified Puls; one cascading CSV
  error note fixed afterwards (out-of-bound hour no longer poisons prevHour).
- B (labelling/i18n/accessibility): PASS except section-5 equation Arabic
  label — fixed, plus textarea invalid border and csvArea-only marking.
- C (export/docs/warnings/Sabouna): PASS all items, export 298 rows.
- D (full journey): PASS functionally; only missing item was this TEST_LOG.md.
- Final coordinator self-check after last fixes: syntax OK, harness PASS,
  defaults unchanged, 14 KPIs, no missing i18n keys.

## Video

YouTube cartoon generated locally (not uploaded):
`youtube/videos-voiced/lab-dam-reservoir-spillway-engineering.mp4`, 34.4 s,
Sabouna + Pixel, English dialogue. First render was 29.1 s; regenerated with
longer what/how text to 34.4 s.

## Not tested

- Real iPhone rendering/touch (390px audited in code + headless Chromium by
  one agent; no physical device).
- Live Sabouna POST to the Railway service (code + mock-fetch verified only;
  honest-failure path verified with mocked network/HTTP/empty responses).
- Live publishing (GitHub/Pages/X/YouTube/platforms) — out of scope here.
