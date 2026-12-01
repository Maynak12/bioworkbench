# BioWorkbench — handover

Written 2026-12-01 for Dr. Maynak Pal and for any Claude session (any account) that continues this project.
Read this first, then `README.md`.

## What this is
A static, browser-only biology suite. `index.html` is the shell (sidebar, search, hash routes `#tool` or `#tool-sub`); each tool is a page in `apps/` loaded in an iframe. No build step and no server code. Open `index.html` through any static server (`python -m http.server 8000`) or GitHub Pages.

Published at https://maynak12.github.io/bioworkbench/ (GitHub Pages, flat build from `dist/`) and embedded in the Google Site page "Cell Biology tool - Dr. Maynak Pal". An older private claude.ai artifact copy exists and is not maintained.

## Build and deploy (flat hosting)
GitHub's web uploader and Google Sites cannot take folders, so `node tools/build-pages.mjs` turns the source into `dist/`: every tool page becomes ONE self-contained file (`app-<tool>.html`, scripts and CSS inlined), plus `index.html` and `bio-library.txt` (packed graphics library, fetched by the Whiteboard). Upload the contents of `dist/` to the repo root (keep each upload under ~10 MB; `app-studio.html` + `bio-library.txt` together are ~8.7 MB), enable Pages (branch main, root). Rebuild and re-upload after every change.

## Engagement, analytics, feedback
`assets/bw-engage.js` (+ `.bwe-*` CSS in bw.css) adds the like button (one like per visitor), feedback form and privacy note. Backend = the same Apps Script web app and Google Sheet as ChemWorkbench (`ChemWorkbench/deploy/feedback-backend/Code.gs`, version 4: per-app stats, keys prefixed `bio:`). GA4 reuses property G-8R5XFMQ846 (filter by page path); anonymize_ip on, no ad signals, honours Do-Not-Track and an opt-out. Config lives in `BW_CONFIG` in `index.html`.

## Lab Safety (new)
`apps/safety.html`, `assets/safety.js`, `assets/safety-data.js`: 46 reagents with GHS pictograms, printable experiment risk summary, compatibility checker (merged per pair, highest severity), biosafety levels, PPE, waste, first response. Educational only — says so on the page.

## Biology Whiteboard and Studio
`apps/cw/js/tools/whiteboard-bio.js` adds "Biology scenes" templates (workflows/pathways using icons from the library) and removes chemistry categories when `CW.config.BIO` is set (done in `apps/studio.html`). `whiteboard.js` has small BIO patches (default category, icon fitting, `bioSvg()` strips unbound-prefix attributes that broke 18 icons, `.txt` library fetched first, library prefetched on open).

## Live background
`assets/bio-bg.js`: cells, red blood cells, bacteria, DNA helices, antibodies, virions with depth layers and pointer parallax; click ripple, click a cell to divide, drag anything; paused when hidden, still frame under reduced motion. Toggle: "Live background" button; visible on the Overview only.

## Tools and their files
| Sidebar entry | Page | Logic | Notes |
|---|---|---|---|
| Microscopy Studio | apps/microscopy.html | assets/microscopy.js, assets/readers.js | readers.js = MicroReaders (OIR verified byte-identical to the user's oir.py on an FV4000 file; TIFF/LIF tested on synthetic files; CZI, OIB, ND2, LSM, OME-TIFF written but untested) |
| In-Vivo Imaging | apps/invivo.html | assets/invivo.js | IVIS ClickInfo + TIFF, radiance = counts·C_ccd/(t·bin²), flux ×π sr |
| Flow Cytometry | apps/facs.html | inline | the user's FACS_Tool.html (charset fixed) |
| Gel & Blot Analyzer | apps/gel.html | assets/gel.js | GelAnalyzer-style: lanes, bands, rolling-ball/valley background, Rf lines, MW + quantity calibration, densitometry normalisation, report |
| Graph Studio | apps/graph.html | assets/graph.js, assets/stats.js | Plotly/jStat/SheetJS from CDN; reads `bw:graph-import` from localStorage |
| qPCR Data Analysis | apps/qpcr.html | assets/qpcr.js, assets/qpcr-io.js | imports RDML, QuantStudio/7500 xls/xlsx/txt, CFX CSV, LightCycler text, Rotor-Gene/generic tables; .eds text-only; .pcrd/.ixo/.lc96p/.rex give export instructions. Tested on synthetic CFX, QuantStudio txt/xlsx and LC480 files, not on real instrument files |
| Experiment Planner | apps/planner.html | assets/planner.js | templates, timers, materials, samples, log, results, report. The planned rebuild (dashboard, board, Gantt, calendar, plate designer, inventory) is NOT done |
| Whiteboard, Studio | apps/studio.html | apps/cw/** (ChemWorkbench framework, copied unchanged from A:\VS code\Website\ChemWorkbench) + assets/bio-bg.js | Whiteboard has 3,161 Bioicons/NIAID BioArt graphics from apps/bio-library.txt; Studio = Docs, Refs, Sheets, Graphs, Slides, Images, PDF. When ChemWorkbench changes, re-copy js/core, js/studio, js/tools/whiteboard*.js, css/, js/vendor/, the six js/data files and bio-library.b64 |
| BioCanvas (quick figure) | apps/canvas.html | assets/canvas.js, biolib*.js | original hand-drawn library (63 graphics) |
| Media/Reagents, Counting, MTT, Confocal & FACS assays, PCR & qPCR Suite, Western Blot Suite | apps/culture.html#section | inline (user's Process_Tool.html) + assets/culture-embed.js/.css + assets/culture-tw.css | one page, six sidebar entries; embed layer hides the old chrome and turns sub-sections into tabs. Tailwind is precompiled into culture-tw.css (`npx tailwindcss@3` over culture.html) |
| Cell Line Database | apps/celldb.html | data/celllines.js | 220 lines |
| Molecular Biology | apps/molbio.html | assets/molbio.js | |
| Lab Calculators | apps/calc.html | assets/calc.js | |

Shared: assets/core.js (window.BW helpers), assets/bw.css (design system: black text, grey panels), assets/bio-bg.js (live biology background; replaces CW.bg inside Studio).

## Rules the owner has set
- All text black on white/grey; panels grey with black text.
- © Dr. Maynak Pal, all rights reserved, on every page; target host Google Sites (GitHub Pages as fallback).
- Honest reporting: say what was not tested; no invented values.
- Do not regenerate the expanded cell-line list that a safety check stopped earlier.

## Not done yet (owner asked for these)
1. ImageJ feature parity in Microscopy Studio. Missing: Image › Type/Adjust (brightness-contrast dialog, window/level, colour balance, size/canvas size, scale), Stacks (reslice, substack, grouped Z project, 3-D project, make montage options, plot Z-axis profile, T-functions), Process (binary: make binary, erode/dilate/open/close, outline, skeletonize, fill holes, watershed, distance map, Voronoi; math: add/subtract/multiply/log/gamma; FFT + bandpass + custom filter; image calculator; subtract background options; find maxima; enhance contrast/equalize), Analyze (set measurements dialog with all ImageJ columns, summarize, distribution, histogram dialog, surface plot, analyze skeleton, calibrate), Edit (selection: create mask/selection, enlarge, convex hull, ROI manager multi-measure/combine/AND/XOR, specify), macros/batch processing, LUT editor, File › save as JPEG/PNG/AVI.
2. Experiment Planner rebuild: dashboard, Kanban board, Gantt timeline, calendar, plate-layout designer, reagent inventory, saved templates.
3. More tools proposed: sequence/primer BLAST hand-off links, CRISPR off-target via external services, dose-response plate-reader importer (SpectraMax/CLARIOstar/Synergy), ELISA 4PL analyser, colony counter, wound-healing/scratch assay analyser, Western band quantification bridge to Gel Analyzer, animal study randomiser and tumour-volume tracker, statistics advisor, lab notebook (ChemWorkbench notebook-core/ui can be copied as for Studio), unit-aware buffer recipe library.
4. A permanent test runner (tests/run-all.mjs). Ad-hoc puppeteer scripts used so far: smoke (15 pages, no console errors), examples (11 tools), whiteboard, safety, engagement (mocked Apps Script/GA), routes, and a scan that renders all 3,161 icons.

Tested: all 15 pages in headless Chrome, built-in examples, icon rendering, engagement with a mocked backend. Not tested: real qPCR instrument exports, other microscopy formats, the Google Site on a phone.

## How to test
`python -m http.server 8765` in this folder, then headless Chrome via Playwright: open each sidebar entry; the examples in Gel Analyzer (DNA gel, Western blot), qPCR (Load example run), Microscopy (Load example) and Graph Studio exercise most code. The user's real sample files: A:\VS code\Imaging App\BSA avidin_0001.oir and A:\VS code\In-Vivo imaging app\REV20260701114430_001\.
