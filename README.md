# BioWorkbench

New session or new account? Read [HANDOVER.md](HANDOVER.md) first.

An integrated, browser-based biology research suite. Everything runs locally in the browser, and your data files never leave your computer.

**© 2026 Dr. Maynak Pal. All rights reserved.** See [LICENSE](LICENSE).

## Tools

| Group | Tool | What it does |
|---|---|---|
| Imaging | **Microscopy Studio** | Confocal/widefield viewer and analyser: composite LUTs, Z/T projections, orthogonal and 3-D views, ROIs and measurements, thresholds and particle analysis, colocalization (Pearson, Manders, Costes), filters, 16-bit TIFF export |
| Imaging | **In-Vivo Imaging** | IVIS / Living Image datasets: ClickInfo parsing, overlay, counts to radiance, ROI flux with background, grid and auto ROIs |
| Imaging | **Flow Cytometry** | FCS 2.0/3.x reader, compensation, gating, statistics |
| Data | **Graph Studio** | Worksheet, 47 plot types, t-test/ANOVA/post-hoc/non-parametric/survival statistics, 26 curve-fit models |
| Plan | **Experiment Planner** | Templates, protocol checklists with timers, materials with lot numbers, samples, lab log, results with images, HTML/JSON/CSV export |
| Plan | **Whiteboard** | ChemWorkbench whiteboard with 3,161 offline biology graphics (Bioicons, NIAID BioArt), structures and schemes |
| Plan | **Studio** | Docs with citations, references, sheets, graphs, slides, images, PDF (ChemWorkbench framework) |
| Imaging | **Gel & Blot Analyzer** | Lanes, bands, background correction, Rf, MW and quantity calibration, densitometry |
| Data | **qPCR Data Analysis** | Instrument exports and RDML, Cq, efficiency, melt, standard curves, ΔΔCq/Pfaffl, QC |
| Plan | **BioCanvas** | Whiteboard with a built-in library of original biology graphics, your own images, SVG/PNG export |
| Bench | **Cell Line Database** | 220 cancer, primary, stem and normal lines with culture details and protocols |
| Culture | **Media, Reagents & Buffers** | Media formulations, detachment enzymes, wash buffers, with rationale |
| Culture | **Cell Counting & Plating** | Hemocytometer + Trypan Blue, viability, seeding, plate maps |
| Culture | **MTT / Viability Assay** | Day 0 → final-day planner, dilutions, stock prep, IC₅₀ fitting (6 step tabs) |
| Culture | **Confocal & FACS Assays** | Probe/assay finder by category with protocols and calculators |
| Culture | **PCR & qPCR Suite** | 9 guide sections + 14 tools in grouped tabs (ΔΔCt, plate planner, master mix, QC…) |
| Culture | **Western Blot Suite** | Buffer calculators, gel tools, protocol, controls, troubleshooting |
| Bench | **Molecular Biology** | Sequence tools, Tm/primer checks and design, restriction map and virtual gel, CRISPR guides, translation/ORFs, plasmid map, alignment |
| Lab safety | **Lab Safety** | 46 reagents with GHS pictograms, printable risk summary, compatibility checker, biosafety levels, PPE, waste, first response (educational, not an SDS) |
| Bench | **Lab Calculators** | Solutions and dilutions, centrifuge, quantification and standard curves, cloning, cell culture, units |

## Microscopy formats

Read in the browser, with no upload: Olympus/Evident `.oir`, `.oib`/`.oif`, Zeiss `.czi` and `.lsm`, Leica `.lif`, Nikon `.nd2`, OME-TIFF, ImageJ/plain TIFF, PNG/JPG.

Tested against real or synthetic files: **OIR** (byte-identical to the Python reference reader on an FV4000 file), **TIFF/ImageJ hyperstacks**, **LIF**.
Implemented but not yet tested on real files: CZI (uncompressed only), OIB/OIF, ND2, LSM, OME-TIFF. If one fails, export to OME-TIFF from the vendor software and please report the file type.

## Run locally

```bash
# Windows: double-click Start-BioWorkbench.bat
# Any OS:
python -m http.server 8000
# then open http://localhost:8000
```

Opening `index.html` directly from disk also works in most browsers, but a local server is more reliable.

## Publish on GitHub Pages

1. Run `node tools/build-pages.mjs` (creates the flat `dist/` folder).
2. Upload the contents of `dist/` to the root of a public repository.
3. In **Settings → Pages**, choose branch `main`, folder `/ (root)`.

## Embed in Google Sites

Publish on GitHub Pages first, then in Google Sites use **Insert → Embed → By URL** and paste the Pages address.

## Structure

```
index.html        shell, navigation, search, transfer page
apps/             one HTML page per tool
assets/           shared CSS/JS (culture-tw.css = prebuilt Tailwind, culture-embed.* = suite integration) (core, stats, readers, tool logic, graphics library)
data/celllines.js cell line database
```

## Notes

- Graph Studio loads Plotly, jStat and SheetJS from public CDNs, so it needs an internet connection the first time.
- Experiment data and drawings are stored in the browser (localStorage). Use each tool's export to keep a backup.
- Research use only. Not for clinical diagnosis.
