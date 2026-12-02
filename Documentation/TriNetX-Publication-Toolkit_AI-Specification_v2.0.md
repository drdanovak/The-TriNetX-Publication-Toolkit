# TriNetX Publication Toolkit: Specification for AI-Assisted Maintenance

Version described: 2.0 (`APP_VERSION` "2.0.0"; file `Novak - TriNetX-Publication-Toolkit v2.0.html`, 9,680 lines, about 1.3 MB, including the user guide (text only) and this specification embedded at the end)

Repository: https://github.com/drdanovak/The-TriNetX-Publication-Toolkit (set in `COPYRIGHT.repo`; the update check `RELEASES_API` and the illustrated-guide link `GUIDE_PDF_URL` point here). Archived release: https://doi.org/10.5281/zenodo.24698167 (`COPYRIGHT.doi`, used in the citation on the copyright page).
Specification written: November 28, 2026 (updated for 1.7.4 and 1.8.0 the same day, and for 1.8.1 to 1.8.4 and the 2.0 release on November 30, 2026)
Author of the toolkit: Daniel A. Novak, PhD, University of California, Riverside School of Medicine

---

## 0. How to use this document

**For the person.** Give an AI coding assistant this file and the toolkit HTML file, then describe the change you want in plain words (for example, "TriNetX now calls the column `Patients with Outcome` `Patients With Event`; make the toolkit read both"). Section 14 has a prompt you can paste. Test every modified file with the checklist in Section 13 before using it for a manuscript.

**For the AI.** This document is the map of the code. Read Sections 1 to 4 before changing anything. Find the recipe in Section 12 that matches the request and follow it. Respect every invariant in Section 2; they are design decisions, not accidents. Line numbers are given for version 1.7.4 as a convenience and will drift after any edit, so locate code by the function, constant, or module marker named here (search for it), not by line number.

**The file is large.** About 600 KB of it is three embedded data strings and three vendored libraries (Section 3). Never retype, summarize, reformat, or "clean up" those lines. Prefer targeted edits: if you can edit the file in place, do so; if you are answering in a chat, return each change as an exact find-and-replace pair (the old text, long enough to be unique, and the new text), and say which module section it is in. Do not return the whole file unless your environment can write it byte for byte.

---

## 1. What the toolkit is

A single self-contained HTML file that turns a TriNetX Compare Outcomes export (a .zip of CSV files and a `_Read_Me.txt`) into manuscript-ready tables, figures, figure legends, alt text, draft methods and results text, quality checks, two sensitivity analyses, and a journal-formatted submission package. It runs entirely in the browser, offline, with no installation and no server. The intended users are clinician researchers, many of them novices in both statistics and software; the design goal is to raise the reporting quality of TriNetX studies without adding complexity.

---

## 2. Invariants (do not break these)

1. **One file, no network.** Everything ships inside one HTML file. Do not add CDN links, web fonts, external scripts, or fetch calls. The Content-Security-Policy in the `<meta http-equiv="Content-Security-Policy">` tag (line 3) allows only inline script and style, `data:` and `blob:` images and fonts, and `connect-src https://api.github.com` for the optional update check. If a change truly needs another origin, it is a design change; flag it to the person instead of editing the CSP.
2. **No data leave the computer.** Exports are read with `File.arrayBuffer()` and unzipped in memory with fflate. Nothing is uploaded. Keep it that way.
3. **Deterministic and traceable.** Every number shown or exported must come from the export, from a documented formula applied to exported values, or from the user's typed input. Values read from the export carry a source record (`s.src[key] = {file, section, row, column, value}`) that feeds Home > Source trace and `Text/Source_trace.csv`. New exported values must get a source record too (Section 5.3).
4. **No generated numbers without a formula.** The toolkit does not use any language model, randomness, or estimation beyond the closed-form statistics listed in Section 10. Drafted text is built from fixed templates.
5. **Honest wording in generated text.** Follow the conventions in Section 11: no em dashes anywhere in generated prose; missing information appears in `[square brackets]`; matching is named only when `analysisMatched(a) === true`; masked counts (1 to 10, reported by TriNetX as 10) are shown as `≤10` with a note that estimates are approximate; non-significant results say "did not differ significantly", never "similar"; observed (post hoc) power is never interpreted as evidence about a null result.
6. **Graceful failure.** A malformed or unexpected file must produce a plain-language message (Home > Quality checks "Reading problem", or a message in the tool), never a blank page or an uncaught exception. Each page renders inside `ErrorBoundary`.
7. **Selective-reporting guards stay.** Repeated Matching Stability hides results until a primary run is confirmed; Negative Control Calibration asks for roles and a control selection record before findings. Do not remove these gates.
8. **Accessibility in figures.** Significance is shown with hollow versus filled markers, not color alone; every figure has alt text; palettes include colorblind-safe and grayscale options.
9. **Backward compatibility of saved files.** Project files (`format: "trinetx-publication-toolkit-project"`) and settings files (`format: "trinetx-publication-toolkit-settings"`) from earlier versions must still open. Add fields; do not rename or remove them. Unknown fields must be ignored.
10. **Versioning.** Every change bumps `APP_VERSION` and adds a dated-by-version comment block above the existing ones (Recipe H).

---

## 3. File anatomy

| Lines (v2.0) | Content | Edit? |
| --- | --- | --- |
| 1 to 6 | `<head>`: charset, CSP, viewport, meta description, title | Rarely. The meta description names no version, so it does not go stale. |
| 7 to 340 | `<style>`: all CSS. Design tokens are CSS variables in `:root` (`--accent`, `--ok`, `--warn`, `--bad`, and so on). Tool-specific classes use prefixes (`rm-` for Repeated Matching, `cal-` for Calibration). | Yes, for styling |
| 341 to 343 | `<body><div id="app"></div>` | No |
| 344 to 345 | fflate 0.8.2 (MIT), minified. Global `fflate` (`unzipSync`, `zipSync`, `strToU8`). | **Never edit** |
| 346 to 348 | htm 3.1.1 + Preact standalone build (MIT and Apache-2.0), minified. Global `htmPreact`. | **Never edit** |
| 349 to 9676 | The application script (`"use strict"`), concatenated from source modules. Each module begins with a marker comment such as `/* ---- core/study.js ---- */`. | Yes |
| 9677 to 9679 | **Embedded documents** (since 1.8.4): `<script type="text/plain">` blocks `tk-spec-md` (this specification as Markdown), `tk-spec-html` (the same, rendered), and `tk-guide-html` (the user guide as HTML, text only; each screenshot is replaced by a short note, and the illustrated guide is a PDF in the GitHub repository at `docs/TriNetX-Publication-Toolkit_User-Guide.pdf`, linked through `GUIDE_PDF_URL`). Read by `pages/help.js`. | **Never edit by hand**; replace them with Recipe K. An AI assistant reading the toolkit can skip these lines. |
| 434 | `SAMPLE_ZIP_B64`: base64 of the synthetic sample export (about 171 KB on one line) | **Never retype**; replace whole only if the sample is rebuilt |
| 435 to 436 | `LICENSE_TEXT`, `THIRD_PARTY_TEXT` (full license texts) | Only if the license changes |
| 7288 | `REMATCH_SAMPLE`: seven simulated run zips in base64 (about 54 KB) | **Never retype** |
| 1715 | `AFM_WIDTHS`: Helvetica and Times character widths for PDF and EPS text layout | Never |

### 3.1 Module map of the application script

Search for the marker to find each module.

| Marker | Starts near line | Responsibility |
| --- | --- | --- |
| (version notes) | 350 | `APP_VERSION` and the change log as comments, newest first |
| `core/study.js` | 437 | **TriNetX reader.** `TNX_ALIASES` (the rename table), file classification, CSV parsing, section splitting, read-me parsing, `Analysis` class, `cohortRows`, `parseMOA`, `parseKM`, `parseGraphTable`, source trace, `analysisMatched`. Pure functions, no DOM. |
| `core/stats.js` | 965 | Normal distribution, p value adjustment, Wilson CI, power, sample size, minimum detectable difference, E-value, RR and RD CIs, NNT/NNH, Cohen's h, Chinn's d, overlapping coefficient |
| `core/format.js` | 1201 | Number and p value formatting, masked counts, `buildMethods`, `buildResults` |
| `core/export.js` | 1330 | Downloads, SVG serialization, PNG DPI tagging, CSV, Word .docx builder (`buildDocx`, written by hand, no library), journal table styles (`TABLE_STYLES`, `tableTitleParas`, `tableNotes`) |
| `core/imaging.js` | 1507 | SVG measurement, grayscale conversion, rasterizing to canvas, JPEG, PNG, TIFF (LZW, written by hand), raster PDF, `renderToSVGString` |
| `core/afm_widths.js`, `core/vector.js` | 1714 | SVG to vector PDF and EPS converter (paths, transforms, colors, fonts mapped to Helvetica or Times) |
| `ui/base.js` | 2048 | Preact imports, `store` (localStorage), **`TOOLS` registry**, palettes, workspace context, form controls, `useOptions`, `useToolFiles`, `FigureFrame`, `EditGrid`, `ToolLayout`, tick helpers |
| `ui/charts.js` | 2349 | SVG chart components: `forestLayout` and `ForestChart` (layout and drawing are separate since 1.8.1, so the package can read the plot's share of the width), `KMChart`, `BarChart`, `LoveChart`, `PSChart`, p value charts |
| `pages/home.js` | 2866 | Home page and tabs, Home tile notes (`tileNote`), project files (`projectSnapshot`, `applyProject`), source trace panel, quality checks, draft, tool guide |
| `pages/tools_figures.js` | 3212 | Forest, Kaplan-Meier, **Absolute Risk Over Time** (`RiskPage`, 1.8.0), **Study Design Diagram** (`DesignPage`, 1.8.0), Bar, PS density, Love plot pages and their model functions; `SESSION_ROWS` |
| `pages/tools_tables.js` | 4456 | Table 1, Table 2, Power/E-value/NNT, Multiple comparisons, Effect size, and Reporting Checklists (`CHECKLISTS`: STROBE, RECORD, RECORD-PE; the page component keeps the name `StrobePage` and the route `strobe`) |
| `pages/flow.js` | 5227 | Cohort Diagram (draft from export, drag layout, tokens). Box text stores export values as `{codes}` (`flowTokens`, resolved by `flowResolve`); since 1.8.2 the box editor is `FlowFieldEditor`, a contenteditable element that shows each code as a chip with its value and hands the page a textarea-like handle measured in stored-text offsets (`flowSegs`, `flowSerialize`); `flowTokenTitle` names each value |
| `pages/package.js` | 5964 | Publication Package: presets, item list, figure building, preflight, zip assembly |
| `pages/copyright.js` | 6613 | Copyright page, `COPYRIGHT` constant, citation |
| sensitivity session | 6671 | `TOOL_SESSION`, figure option defaults for the two sensitivity tools |
| `pages/rematch.js` | 6695 | Repeated Matching Stability, as four IIFE modules: `RematchRead` (run reader; outcomes through the shared parsers), `Rematch` (statistics), `RmCharts`, `RematchPage` |
| `pages/calibration.js` | 7830 | Negative Control Calibration, as IIFE modules: `Calibration` (empirical null statistics), `TrinetxRead` (file reader; outcomes through the shared parsers), `CalCharts`, `CalibrationPage` |
| `pages/help.js` | 9301 | User guide and AI specification page (`HelpPage`, route `#/help`, linked in the sidebar footer and the Home tool guide): links to the illustrated PDF (`GUIDE_PDF_URL`), reads the embedded documents with `embeddedDoc(id)` (only once the page has finished parsing, because a large block can exist before it is complete), builds a contents list from the h2 headings of the document text, and downloads the guide text as standalone HTML and this specification as Markdown. Styles in `HELP_DOC_CSS`. |
| `app.js` | 9375 | `PAGES` router map, update check, settings files, Clear data, `Sidebar`, `App`, `ErrorBoundary`, `render` |

The two sensitivity tools were merged from standalone builds. They live inside IIFEs (`const X = (() => { ... return X; })();`) so their internal constants (for example `MEASURE_NAME`, `LEVEL_ICON`) do not collide. Keep new code for those tools inside their IIFEs.

---

## 4. Runtime architecture

### 4.1 Framework

Preact with htm tagged templates, no build step: components are written as `html\`<${Card} title="x">...</${Card}>\``. Hooks come from `htmPreact` (`useState`, `useEffect`, `useMemo`, `useRef`, `useCallback`, `createContext`, `useContext`). There is no JSX, TypeScript, bundler, or package manager. Code must run as written in current Chrome, Edge, Firefox, and Safari. (Testing so far has used Chrome only; see Section 15.)

### 4.2 Routing and pages

A hash router (`useRoute`) reads `location.hash` (`#/forest`, `#/package`). `PAGES` in `app.js` maps route keys to page components. Unknown routes fall back to `HomePage`. Each page renders inside `ErrorBoundary`, keyed by `route + ":" + rev`, so dispatching `tnx:project` redraws the open page from scratch.

### 4.3 Tool registry

`TOOLS` in `ui/base.js` lists every tool:

```js
{ key: "forest", title: "Forest Plot Generator", icon: "🌲",
  desc: "...", inputs: ["moa_table", "km_table"], defaults: ["moa_table"], multiple: true }
```

- `key`: route key, options key (`opts:<key>`), and package tool key.
- `inputs`: file kinds (values of `KIND`) the tool can read; the Data card lists every loaded file of these kinds.
- `defaults`: kinds pre-selected for the active export.
- `multiple`: checkboxes (true) or a single radio choice.

Optional flags: `multiple` (several files at once) and, since 1.8.3, `allAnalyses` (start with the default files of every loaded export, not only the active one; used by the forest plot). The registry drives the Data card, the Home tiles (`listedTools()`, with the note under each tile from `tileNote`), and the Files and tools tab. **The sidebar navigation is not generated from it**: `Sidebar` in `app.js` lists route keys by hand in five groups (Tables, Figures, Statistics and reporting, Sensitivity analyses, Export). Since 1.8.0 the Figures group is `["flow", "design", "forest", "km", "risk", "bar", "balance"]`. The Home `Guide` table and `tileNote` are also hand-written. Update all three when adding a tool. `SECTION_TOOLS` (`love`, `ps`) are sections of the `balance` page and are not listed on their own.

### 4.4 Workspace

`useWorkspace()` holds `analyses` (loaded `Analysis` objects), `labels` (per export id: `{analysis, cohort1, cohort2, outcomes: {n: name}}`), and `activeId`. It is provided through the `WS` context; read it with `useWS()`. `ws.active` and `ws.activeLabels` are the active export and its labels. An export's id is a 12-hex-digit cyrb53 hash of the zip bytes (`hashBytes`), so the same zip always gets the same id and its labels, cohort diagram, and package choices are found again.

### 4.5 In-memory session state

- `SESSION_ROWS[toolKey] = {sig, rows}`: row edits (renames, order, hidden rows, headers) made on figure and table pages. The Study Design Diagram keeps its windows here under `design`, with the export id as `sig` and row keys without `|`, so they are saved in project files. `useRows(build, sig, key)` reads and writes it. The Publication Package reuses these edits through `pkgRows`. Row keys for export rows are `"<exportId>|<filePath>"`.
- `TOOL_SESSION.rematch` and `TOOL_SESSION.calibration`: the full input state of the two sensitivity tools. Set it only through `toolSessionSet`, which fires `tnx:tools` when the "has data" state changes. `toolSessionClean` validates state read from project files.
- `_sectionCache`: cache of parsed CSV sections (64 entries).

### 4.6 Persistent state (browser localStorage)

`store.get(key, fallback)` and `store.set(key, value)` prefix keys with `tnx:` and fail silently (some browsers block storage for files opened from disk).

| Key | Holds | In project file | In settings file | Removed by Clear data |
| --- | --- | --- | --- | --- |
| `labels:<exportId>` | Labels for that export | `labels` | No | Yes |
| `opts:<toolKey>` | A tool's options (merged over its `*_DEFAULTS`) | `options` | Yes, filtered (Section 8.2) | Only if "reset settings" is ticked |
| `flow:<exportId>` | Cohort diagram spec | `flow` | No | Yes |
| `pkg:items:<exportId>` | Package item order, inclusion, placement, width | `packageItems` | No | Yes |
| `pkg:opts` | Package preset and options | `packageOptions` | `packageOptions` | Only if "reset settings" is ticked |
| `strobe`, `record`, `recordpe` | Reporting checklist scores and notes (one key per checklist in `CHECKLISTS`) | `strobe`, `record`, `recordpe` | No | Yes |
| `effect:rows2` | Effect Size Calculator rows | `effectRows` | No | Yes |
| `dpi` | Figure download resolution | `dpi` | `dpi` | Only if "reset settings" is ticked |
| `autoUpdateCheck`, `lastUpdateCheck` | Update check preferences | No | No | Never |

`useOptions(key, defaults)` returns `[opts, set, reset]`. `OPTS_V` (160) and `CHANGED_DEFAULTS` let a version change a default without being overridden by older saved settings: bump `OPTS_V` and list the changed keys for that tool.

### 4.7 Events

- `tnx:project`: saved settings changed (project opened, settings loaded, data cleared). `App` redraws the open page.
- `tnx:tools`: a sensitivity tool gained or lost data; the sidebar updates whether Save project is enabled.

---

## 5. Data model

### 5.1 File kinds

`KIND` (in `core/study.js`): `readme`, `baseline`, `ps_density`, `moa_table`, `moa_graph`, `km_table`, `km_graph`, `image`, `unknown`. `KIND_LABELS` and `KIND_SHORT` give display names.

`classifyFile(path, bytes)` decides the kind in this order:

1. Read-me by name (`_read_me.txt`, `read_me.txt`, `readme.txt`).
2. `OUTCOME_RE` on the file name: `^Outcome_(\d+)_Result_([A-Za-z0-9]+)_(MOA|KM)_(table|graph)(?:_(small|large))?\.(csv|png)$` (case-insensitive). Sets `outcome` and `result`.
3. Baseline and PS density by name prefix (`baseline_patient_characteristics*.csv`, `propensity_score_density_graph*.csv`).
4. For any CSV still unknown, `TITLE_PATTERNS` on the first title line inside the file ("Measures of Association Table", "Kaplan-Meier Graph", "Baseline Patient Characteristics", "Propensity Score Density", and so on), and `TITLE_OUTCOME_RE` (`Outcome\s+(\d+)\s+Result\s+(\d+[A-Za-z]?)`) for the outcome number.

`buildAnalysis` rejects a zip with no usable file ("No TriNetX result files were found..."), parses the read-me, and sorts files by kind order then outcome number. `loadAnalysisFromZip` skips folders, hidden files, `__MACOSX`, and nested zips.

### 5.2 The `Analysis` object

`new Analysis(id, sourceName, files)`, with:

- `metadata` (read-me `STUDY METADATA` bullets: `Study Name`, `Analysis Name`, `Network Name`, `Run on`, `Run by`, `Last Data Refresh`, `Patients on Network at Time of Analysis`, `HCOs on Network at Time of Analysis`, `HCOs Online for Analysis`, `Cohort 1`, `Cohort 2`, ...), `outcomeNames` (`Outcome n Name`), `criteria` (`<COHORT> INCLUSION/EXCLUSION CRITERIA` sections), `resultsLink` (https only).
- `cohortName(n)`, `outcomeNumbers()`, `outcomeName(n)`, `find(kind, outcome)`, `first(kind, outcome)`, `emptyImages()`, `unrecognized()`.
- `outcomeSummaries()`: one object per outcome, merging `parseMOA` and `parseKM` (cached).
- `baselineSummary(threshold)`: `{nCovariates, matched, n1b, n2b, n1a, n2a, imbalancedBefore, imbalancedAfter, threshold, notes}`. Patient counts come from the `Characteristic ID` = `AI` (Age at Index) row, or the column maximum as a fallback. `matched` is true when the `After: Standardized Mean Difference` column exists.
- `parseWarnings()`: plain-language reading problems, shown on Home > Quality checks.

`analysisMatched(a)` returns `true`, `false`, or `null` (cannot tell). All text that names matching uses `matchPhrase(m)` or `matchedTitle(...)` so unmatched analyses are never described as matched.

### 5.3 Outcome summary fields

Every consumer reads these keys. Missing values are `null`.

| Key | Meaning | Source |
| --- | --- | --- |
| `number`, `name` | Outcome number and read-me name | file name, read-me |
| `n1`, `n2` | Patients in each cohort | MOA (or KM) Cohort Statistics, `Patients in Cohort` |
| `events1`, `events2` | Patients with the outcome | `Patients with Outcome` |
| `risk1`, `risk2` | Risk as a proportion | `Risk`, rescaled if it looks like a percentage; else events/n |
| `rd`, `rd_lo`, `rd_hi`, `rd_z`, `rd_p` | Risk difference, CI, z, p | Risk Difference section: `Risk Difference`, `95 % CI Lower`, `95 % CI Upper`, `z`, `p` |
| `rr`, `rr_lo`, `rr_hi` | Risk ratio and CI | Risk Ratio section |
| `or`, `or_lo`, `or_hi` | Odds ratio and CI | Odds Ratio section |
| `hr`, `hr_lo`, `hr_hi` | Hazard ratio and CI | KM table, Hazard Ratio section |
| `logrank_chi2`, `logrank_p` | Log-rank test | KM table, Log-Rank Test section (`χ²` or `Chi-square`, `p`) |
| `ph_p`, `ph_chi2`, `ph_df` | Proportionality test | KM table, Proportionality section |
| `median1`, `median2`, `surv_end1`, `surv_end2` | Median survival (days), survival at end of window | KM Cohort Statistics |
| `cohort1Raw`, `cohort2Raw` | Cohort names inside the file | `Cohort Name` |
| `notes`, `warnings` | TriNetX Notes rows; reading warnings | Notes section; parser |
| `masked` | Any event count from 1 to 10 | computed (`MASKED_COUNT = 10`) |
| `src` | `{key: {file, section, row, column, value}}` source records | parser (`T(...)` helper) |

The p value used for risk comparisons and multiplicity adjustments everywhere is `rd_p` (the TriNetX risk difference z test). Hazard ratio rows use `logrank_p`.

---

## 6. TriNetX format contract

This is the part most likely to need changes when TriNetX changes its exports.

### 6.1 How a TriNetX CSV is parsed

1. `decodeText`: UTF-8, falling back to Latin-1; UTF-16 by byte-order mark; BOM stripped.
2. `sniffDelimiter`: comma, semicolon, or tab (spreadsheet re-saves). `parseCSV` is an RFC 4180 parser; with a non-comma delimiter it converts decimal commas.
3. `parseSections`: the first single-cell row is the **title**. Every later single-cell row that is followed by rows is a **section label**; rows until the next blank row (or next known label) are that section's block. The first row of a block is the header. Known labels are in `SECTION_LABELS` (`notes`, `cohort statistics`, `risk difference`, `risk ratio`, `odds ratio`, `log-rank test`, `hazard ratio`, `proportionality`, `baseline patient characteristics`, `graph data table`); a known label also ends the previous block even if the blank line is missing.
4. `sectionTable(sections, label)` turns a block into records keyed by header text.
5. **Lenient lookup.** Sections and records are wrapped by `lenient()`, a Proxy that matches keys through `canonName()`: first `canonKey()` (lower case, collapsed spaces, `"95% CI"` equals `"95 % CI"`, spacing around `:` normalized), then the **`TNX_ALIASES` rename table**. So `row["95% CI Lower"]` finds `95 % CI Lower`, and a column TriNetX has renamed is found under the name the code uses once one line is added to `TNX_ALIASES`. `isSectionLabel()` and `parseKMGraph` use `canonName()` too. This absorbs cosmetic TriNetX changes automatically and real renames with a one-line edit.
6. `toFloat` reads numbers: strips `%`, thousands separators, and spaces; handles Unicode minus; reads bounded values (`<0.001` becomes a value just below 0.001, `<=10` becomes 10); reads `0,872` as a decimal comma.
7. `pick(rec, ...names)` and the parser's `pk(...)` try several alternative column names in order. **Adding an alias here is the standard fix for a renamed column.**

### 6.2 Columns and sections each file must provide

| File | Section | Columns relied on |
| --- | --- | --- |
| MOA table | Cohort Statistics | `Cohort`, `Cohort Name`, `Patients in Cohort`, `Patients with Outcome`, `Risk` |
| MOA table | Risk Difference | `Risk Difference`, `95 % CI Lower`, `95 % CI Upper`, `z`, `p` |
| MOA table | Risk Ratio / Odds Ratio | `Risk Ratio` or `Odds Ratio`, `95 % CI Lower`, `95 % CI Upper` |
| KM table | Cohort Statistics | `Cohort Name`, `Patients in Cohort`, `Patients with Outcome`, `Median Survival (Days)`, `Survival Probability at End of Time Window` |
| KM table | Log-Rank Test | `χ²` (or `Chi-square`, `chi2`), `p` |
| KM table | Hazard Ratio | `Hazard Ratio`, `95 % CI Lower`, `95 % CI Upper` |
| KM table | Proportionality | `p`, `χ²`, `df` |
| KM graph | Graph Data Table (or the whole file) | `Time (Days)`, `Cohort 1: Survival Probability`, `Cohort 1: Survival Probability 95 % CI Lower`, `... Upper`, and the same for Cohort 2 (`parseKMGraph`) |
| PS density | Graph Data Table | a column containing `propensity`, and columns containing `cohort 1`/`cohort 2` with `before`/`after` (`parsePSDensity`, substring match) |
| Baseline | Baseline Patient Characteristics | `Characteristic ID`, `Characteristic Name`, `Category`, `Cohort 1 Before: Patient Count` (and Cohort 2, After), `Before: Standardized Mean Difference`, `After: Standardized Mean Difference`, `Cohort n Before: Mean` and `SD` (and After), `Cohort n Before: % of Cohort` (and After), `Before: p-Value`, `After: p-Value` |
| Any CSV | Notes | free text rows (exclusions) |
| `_Read_Me.txt` | headings underlined with dashes | `STUDY METADATA` (`* Key: value` bullets, `Outcome n Name`), `LINK TO RESULTS`, `<COHORT> INCLUSION/EXCLUSION CRITERIA` |

### 6.3 Where TriNetX names are read (one place since 1.7.4)

Every reader in the toolkit goes through `parseSections`, `sectionTable`, and `lenient()`, so **`TNX_ALIASES` in `core/study.js` is the single place to record a renamed column or section**: one line there is honored by every tool. Since 1.7.4 the two sensitivity tools also take their outcome values from the shared parsers:

1. **Main reader**, `core/study.js`: `classifyFile`, `parseReadme`, `cohortRows`, `parseMOA`, `parseKM`, `Analysis.baselineSummary`, `sourceTrace`; plus `parseKMGraph` and `parsePSDensity` in `pages/tools_figures.js`, and the Table 1 builder in `pages/tools_tables.js`.
2. **`RematchRead`** (IIFE in `pages/rematch.js`): finds the tables in each run, then gets outcome values from `parseMOA` and `parseKM` and outcome names from `parseReadme` (falling back to plain `Outcome 1: Name` lines). Its `baselineFromTable` still names baseline columns itself (`Cohort n Before: Patient Count`, `% of Cohort`, `Mean`, `SD`, the two SMD columns), but through `lenient()`, so `TNX_ALIASES` covers them too.
3. **`TrinetxRead`** (IIFE in `pages/calibration.js`): finds KM and MOA tables, then gets outcome values from `parseMOA` and `parseKM` and names from `parseReadme`.

`tableKind` in both IIFEs and `classifyFile`/`TITLE_PATTERNS` in the main reader still recognize files by title text and file name. A renamed **file** (rather than a column) needs Recipe B, and both `tableKind` functions should be checked.

### 6.4 Masking and other TriNetX conventions

- Counts from 1 to 10 are reported as 10 (`MASKED_COUNT`). `isMasked`, `fmtCountM` (prints `≤10`), and the masked notes in captions and footnotes depend on it. If TriNetX changes its threshold, change `MASKED_COUNT` and search for the literal text "1 to 10".
- Preview PNGs smaller than 1 KB (`EMPTY_IMAGE_BYTES`) are counted as empty placeholders.
- The methods draft states TriNetX matching defaults in brackets ("[confirm the method; the TriNetX default is 1:1 greedy nearest-neighbor matching with a caliper of 0.1 pooled standard deviations]"). Update `buildMethods` if TriNetX changes its defaults.

---

## 7. Page and tool pattern

Every figure tool follows one pattern. Use the Forest plot (`ForestPage`, `forestBaseRows`, `forestModel`, `altForest`, `forestSourceData`, `ForestChart`) as the reference implementation. Since 1.8.1 the forest plot also shows how a figure can carry table columns: `forestColumns(o, opts)` returns `[{key, side, head, group?, nKey?, italic?, cell(row)}]`, `forestLayout` sizes each column to its contents and drops empty ones, and `ForestChart` draws them. Callers that pass no `cols` (the Effect Size page) get the classic estimate, CI, and p columns.

```js
const FOO_DEFAULTS = { title: "", fontSize: 13, /* every option with its default */ };

function fooBaseRows(items) { /* items -> rows: [{key, include, label, ...data}] */ }

function fooModel(rows, o, lab) {         // pure: rows + options + labels -> chart props
  return { plotRows, opts };              // no hooks, no DOM: the package calls this too
}
const altFoo = (plotRows, opts) => "...";  // alt text, plain words, no em dashes
const fooSourceData = plotRows => [...];   // rows for the CSV and Source data/ in the package

function FooChart({ rows, o }) { return html`<svg ...>...</svg>`; } // in ui/charts.js; sized in CSS px, 96 per inch

function FooPage() {
  const tool = TOOL.foo;
  const { items, ui } = useToolFiles(tool);              // Data card and selected files
  const ws = useWS();
  const [o, set, reset] = useOptions("foo", FOO_DEFAULTS);
  const b = binder(o, set);                              // b("title") -> {value, onInput}
  const [rows, setRows] = useRows(() => fooBaseRows(items), itemsSig(items), "foo");
  const { plotRows, opts } = fooModel(rows, o, ws.activeLabels);
  const options = html`<${Group} title="Text"><${Text} label="Title" ...${b("title")} /></${Group}>
    <${Btn} kind="ghost" onClick=${reset}>Reset options</${Btn}>`;
  const main = html`<${Card} title="Figure"><${FigureFrame} base=${o.title || "foo"} alt=${altFoo(plotRows, opts)}>
      <${FooChart} rows=${plotRows} o=${opts} /></${FigureFrame}></${Card}>`;
  return html`<${ToolLayout} tool=${tool} source=${ui} main=${main} options=${options} />`;
}
```

Rules:

- The model function must be pure so that `pkgFigure` (package) can rebuild the figure from saved options and session rows without opening the page.
- Charts are SVG built from primitives (`rect`, `line`, `path`, `text`, `circle`, `polygon`, `g` with `transform`). The vector PDF/EPS converter in `core/vector.js` supports these; avoid `foreignObject`, CSS classes inside the SVG, filters, gradients, masks, and `textPath`. Set `font-family` explicitly; `FONT` is Arial/Helvetica.
- Use `textWidth()` for text measurement during layout.
- Controls come from `ui/base.js`: `Text`, `TextArea`, `Num`, `SliderNum`, `Range`, `Select`, `Check`, `Color`, `Seg`, `Card`, `Note`, `Group`, `Btn`, `EditGrid`, `Empty`.
- Table tools build a `spec` for `buildDocx` (title paragraphs from `tableTitleParas`, header rows, body rows with `shade`, `bold`, `align`, notes from `tableNotes`) and a CSV through `toCSV`. They honor `tableStyle` (`grid`, `ama`, `apa`).

---

## 8. Saved files

### 8.1 Project file (`projectSnapshot` / `applyProject` in `pages/home.js`)

```json
{ "format": "trinetx-publication-toolkit-project", "formatVersion": 1, "toolkit": "2.0.0", "saved": "<ISO date>",
  "export": { "id": "<hash>", "sourceName": "...", "analysis": "...", "runOn": "..." },
  "labels": {...}, "options": { "<toolKey>": {...} }, "rows": { "<toolKey>": {"sig": "...", "rows": [...]} },
  "flow": {...}, "strobe": {...}, "record": {...}, "recordpe": {...}, "packageOptions": {...}, "packageItems": [...], "effectRows": [...], "dpi": 600,
  "sensitivity": { "rematch": {...} | null, "calibration": {...} | null } }
```

It never contains the export itself. Export-specific parts apply when an export with the same id is loaded. To persist new state, add a field here and in `applyProject` (ignore it when absent), and decide whether `clearAllData` removes it.

### 8.2 Settings file (`app.js`)

```json
{ "format": "trinetx-publication-toolkit-settings", "formatVersion": 1, "toolkit": "2.0.0", "saved": "...",
  "includesText": false, "options": { "<toolKey>": {...} }, "packageOptions": {...} | null, "dpi": 600 }
```

`settingsDefaults()` lists the tools a settings file covers and their defaults; `settingsClean` keeps only keys present in those defaults with simple values. `SETTINGS_STUDY_TEXT` lists typed fields (titles, cohort labels, direction labels) that are dropped unless the user ticks "Include titles and cohort labels". **A new tool with figure or table options must be added to `settingsDefaults()`, and its study-specific text fields to `SETTINGS_STUDY_TEXT`.**

### 8.3 Clear data

`CLEAR_STUDY` and `CLEAR_SETTINGS` list storage prefixes and keys; `clearAllData` also empties `SESSION_ROWS`, both `TOOL_SESSION` entries, and `_sectionCache`. Add any new per-study storage key to `CLEAR_STUDY`.

---

## 9. Export pipeline

- **Single figure downloads** (`FigureFrame`): PNG at 300, 600, or 1200 dpi with a `pHYs` chunk (`setPngDpi`), and SVG.
- **Publication Package** (`pages/package.js`):
  - `PKG_PRESETS` (springer, elsevier, jama, sage, draft, archive) each with `label`, `source` URL, `note`, and options `o`: `formats` (tiff, png, jpeg, pdf, eps, svg), `dpi`, `color`, `font`, `minFontPt`, `maxFontPt`, `autoText`, `minLinePt`, `figWord`, `capStyle`, `widths` {single, onehalf, double} in mm, `maxHmm`, `maxItems`, `maxFileMB`, `maxTotalMB`, `tableDocx`, `tableCsv`, `tableFont`, `tableFontPt`, `legends`, `methods`, `quality`, `sourceData`, `stats`, `strobe`, `enforceLines`. `PKG_DEFAULT_PRESET` is `springer`. Changing any option sets `preset: "custom"`.
  - `pkgDefaultItems(a)` lists what can go in the package for an export; `pkgLoadItems` merges saved choices and appends items that are new in a later version. Since 1.8.0: `design` (Study design diagram, unticked by default because its windows need confirming), `risktable` (Absolute risk at fixed times, a Word table) and `risk:<outcome>` (Risk difference over time, one per Kaplan-Meier curve). The risk items are ticked only for outcomes whose proportional hazards test has p < .05, and the table then goes in the main text.
  - Tables are built in `pkgTable(ws, item, po, label)`, which returns `{spec, csv, short, caption, edited}`.
  - `pkgFigure(ws, item, po, fit)` rebuilds each figure from `savedOptions(tool, DEFAULTS)` and `pkgRows`, applies `fitOptions` (print width, text enlargement) and `bwOverrides` (black and white), renders with `renderToSVGString`, and returns `{svg, caption, data, short, edited, alt}`.
  - Encoders: `rasterize` then `encodePNG`, `encodeJPEG`, `encodeTIFF` (LZW, gray or RGB), raster `encodePDF`; vector `encodeVectorPDF` and `encodeEPS`; grayscale via `svgToGrayscale`. Canvas limits are `CANVAS_MAX_SIDE` 16384 px and `CANVAS_MAX_AREA` 268,435,456 px; oversized rasters throw a message.
  - `buildPackage` assembles `Figures/`, `Tables/`, `Supplementary/`, `Text/`, optional `Source data/` and `Project/`, and `README.txt` with every file, size, resolution, and size warnings, then zips with `fflate.zipSync`.

---

## 10. Statistics inventory

All closed-form, in `core/stats.js` unless noted. Verified against SciPy and statsmodels in the v1.6.0 review.

| Function | Method | Reference |
| --- | --- | --- |
| `erfc`, `normCdf`, `normPpf` | Numerical Recipes erfc; Acklam inverse normal with one Halley step | |
| `adjustP(p, method)` | Bonferroni, Holm, Benjamini-Hochberg (`fdr_bh`), Benjamini-Yekutieli (`fdr_by`); nulls pass through | Holm 1979; Benjamini and Hochberg 1995; Benjamini and Yekutieli 2001 |
| `wilsonPct` | Wilson score 95% CI for a proportion | Wilson 1927 |
| `calcPower`, `calcSampleSize`, `minDetectable` | Two-proportion normal approximation, unequal allocation, no continuity correction | |
| `eValue`, `eValueCI` | E-value for a risk ratio and its CI limit | VanderWeele and Ding 2017 |
| `rrAndCI`, `rdAndCI`, `nntFromRD` | Katz log RR CI, Wald RD CI, NNT/NNH as the reciprocal of the RD and its CI limits | |
| Absolute risk over time (`pages/tools_figures.js`: `kmRowAt`, `riskOf`, `riskCompare`, `rmst`, `riskLandmarks`, `riskModel`) | Cumulative incidence F = 1 − S from the step Kaplan-Meier curve (last row at or before t). Each cohort's SE is recovered from its TriNetX 95% band as (upper − lower)/(2 × 1.96). RD = F1 − F2 with SE √(se1² + se2²); RR = F1/F2 with log SE √((se1/F1)² + (se2/F2)²) (delta method). Cohorts are treated as independent, ignoring the matching, which usually widens the intervals. NNT/NNH through `nntFromRD`, rounded up. RMST to τ is the area under each survival step curve, point estimate only. Landmarks: whole years when follow-up reaches two years (every second year past six), otherwise 90, 180, and 365 days. | Altman 1998 (NNT); Royston and Parmar 2013 (RMST) |
| `cohensH`, `cohensHCI` | h = 2·asin√p1 − 2·asin√p2, Var ≈ 1/n1 + 1/n2 | Cohen 1988 |
| `chinnD` | d = ln(OR)·√3/π, odds ratios only | Chinn 2000 |
| `overlapCoef` | Overlapping coefficient of binned distributions | |
| SMD threshold | 0.1 | Austin 2009 |
| `Rematch` IIFE | Between-run spread compared with single-run SE; bands 30% and 60% (`BANDS`) are the toolkit's own rules of thumb | |
| `Calibration` IIFE | Empirical null N(mu, sigma² + s²) by maximum likelihood; calibrated p and CI; EASE | Schuemie et al. 2014 and 2018; EASE cutoffs after OHDSI |

The classification labels (`classifyPower`, `classifyEValue`, `classifyNNT`, `classifyH`) are conventions chosen for the toolkit, not published thresholds, and the interface says so.

---

## 11. Generated text conventions

Applies to the methods and results draft, captions, alt text, table notes, the multiple comparisons text, and the sensitivity tool reports.

- No em dashes. Use commas, colons, semicolons, parentheses, or separate sentences. (The script currently contains zero em dash characters; keep it that way.) En dashes appear only inside numeric ranges in the calibration tool's compact display.
- Missing information in `[square brackets]` with an example, for the user to complete.
- p values through `fmtP` (APA style, no leading zero, `<.001`, `>.999`, `<.050` for values that round to .050) and `pText(label, p)`.
- Percentages through `fmtPct` (at least two significant digits); counts through `fmtInt` or `fmtCountM`.
- Ratios with CIs through `fmtRatioCI` or `estText`.
- Lists through `listJoin` (Oxford comma).
- Matching named only through `matchPhrase(analysisMatched(a))`.
- When a CI includes the null: "did not differ significantly". When significance is lost after adjustment, say so and give the adjusted p.
- Sentences state what was done and found, in the past tense, without hype.

---

## 12. Recipes

### Recipe A. TriNetX renamed a column or section

1. Get the new file and note the exact old and new text (title line, section label, column header).
2. If the change is only case, spacing, or `95 % CI` versus `95% CI`, `canonKey` already handles it. Confirm by loading the file; no edit needed.
3. For a renamed **column or section**: add one line to `TNX_ALIASES` in `core/study.js`, mapping the new name to the name the code uses, for example `"Patients with Event": "Patients with Outcome",`. Nothing else is needed: every reader, including both sensitivity tools, accepts the new name, and older exports keep working. (This was tested in 1.7.4 by renaming `Patients with Outcome` and the `Hazard Ratio` section in a copy of the sample export: all three readers failed without the aliases and read every value with them.)
4. If one TriNetX name is **split into two** or a value **moves to a different section**, an alias is not enough: change the parser that reads it (`parseMOA`, `parseKM`, `baselineSummary`, or the Table 1 builder) to read the new place, keeping the old place as a fallback.
5. Update the tables in Section 6.2 of this specification.
6. Test with an old export and a new export (Section 13).

### Recipe B. TriNetX renamed a file or added a new output file

1. Renamed file: extend `OUTCOME_RE` or the name tests in `classifyFile`, and add a `TITLE_PATTERNS` entry for the title line. Keep the old pattern.
2. New file type: add a `KIND` value, entries in `KIND_LABELS` and `KIND_SHORT`, classification in `classifyFile`, a position in the `order` map in `buildAnalysis`, and a parser function in `core/study.js` that returns values with `src` source records.
3. Add the kind to the `inputs` and `defaults` of the tools that should read it.
4. If its values belong in Home > Source trace, add them to `TRACE_FIELDS` or extend `sourceTrace`.

### Recipe C. Add a new figure tool

1. Write `FOO_DEFAULTS`, `fooBaseRows`, `fooModel`, `altFoo`, `fooSourceData` and `FooPage` following Section 7, and `FooChart` in `ui/charts.js`.
2. Register: add an entry to `TOOLS`; add `foo: FooPage` to `PAGES`; add the key to the right group in `Sidebar`; add a row to the Home `Guide`.
3. Settings: add `foo: FOO_DEFAULTS` to `settingsDefaults()` and its typed text fields to `SETTINGS_STUDY_TEXT`.
4. Package: add an item in `pkgDefaultItems` (id, kind "figure", tool "foo", name, place, width, include) and a branch in `pkgFigure` that rebuilds it with `savedOptions("foo", FOO_DEFAULTS)` and `pkgRows(ws, "foo", ...)`, returning a caption that follows Section 11. Add `bwOverrides` and `fitOptions` handling if it has colors or a fixed size.
5. If it uses `SESSION_ROWS`, nothing else is needed for project files (rows are saved automatically). If it stores anything else, follow Section 8.
6. If the tool supplies material for a reporting checklist item, add a hint in `STROBE_HINTS`, `RECORD_HINTS`, or `RECORD_PE_HINTS` (keyed by item number).

Worked examples added in 1.8.0: `RiskPage` (several outcomes, a figure plus a Word table, one package figure per outcome, inclusion driven by a check on the data) and `DesignPage` (no file inputs, drafted from `ws.active`, rows edited with `EditGrid` and saved through `useRows`).

### Recipe D. Add a new table tool

As Recipe C, but build a `buildDocx` spec and CSV, honor `tableStyle`, and add a "table" item in `pkgDefaultItems` and its builder in the "tables and documents" part of `pages/package.js`.

### Recipe E. Add a statistic or an analysis

1. Put the formula in `core/stats.js` as a pure function with a doc comment naming the method and reference, returning `null` for invalid input.
2. Verify it against a reference implementation (SciPy, statsmodels, R) on several inputs, including edge cases (zero events, masked counts, ratio exactly 1).
3. Show it where it belongs (Power page cards and `powerResults`/`powerTable`, the Home outcomes table, or a new tool). Add it to the package's `Supplementary/` tables if it should be exported.
4. Add any interpretation text following Section 11, and say plainly when a threshold is a convention.

### Recipe F. Add or update a publisher preset

Add an entry to `PKG_PRESETS` with `label`, `source` (the publisher's own artwork guidelines URL), a `note` that summarizes the rules in the publisher's terms, and a full `o` object (copy an existing preset and change values). The preset buttons are generated from `PKG_PRESETS`, so no other change is needed. Confirm every number against the publisher's current page.

### Recipe G. Add an option to an existing tool

Add the key and default to the tool's `*_DEFAULTS`, a control in its options panel using `b("key")`, and use it in the model function. If an existing default changes meaning, bump `OPTS_V` and list the key in `CHANGED_DEFAULTS`. If the option is study-specific text, add it to `SETTINGS_STUDY_TEXT`.

### Recipe J. Add a column to the forest plot table

1. If the value comes from the export, make sure `parseMOA` or `parseKM` reads it (Recipe A covers renamed columns).
2. Carry it onto each plotted row in `forestModel` (the object returned for each data row), with a name of its own, for example `medianDays1`.
3. Add an option to `FOREST_DEFAULTS` (for example `showMedian: false`) and a control in the "Table columns" group of `ForestPage`.
4. Push a column in `forestColumns`: `{ key: "median", side: "right", head: "Median, days", cell: r => ... }`. Return `""` for rows without a value; a column that is empty for every row is left out automatically. For a value per cohort, push two columns with `group` set to the cohort names, as the count columns do.
5. Describe the column in `forestColumnNote`, so the package legend explains it, and add it to `forestSourceData`.
6. Check the package preflight: a warning appears when the plot panel falls below 18% of the printed width.

### Recipe I. Add or update a reporting checklist

`CHECKLISTS` in `pages/tools_tables.js` maps a key to `{label, file, storeKey, items, hint, note, use}`; `items` are `[number, section, text]` arrays. Item text is paraphrased from the published checklists, not copied; keep it that way and point users to the official checklist. A new checklist needs: an entry in `CHECKLISTS`, its `storeKey` in `projectSnapshot` and `applyProject`, in `CLEAR_STUDY.keys`, and nothing else (the page, CSV export, and package loop over `CHECKLISTS`).

### Recipe K. Update the embedded guide and specification

1. Edit the user guide (the source is a Claude Docs document; any copy kept as HTML works) and this specification (Markdown). Change the version numbers in both.
2. Export the guide as HTML. Replace each image with a one-line note (`<span class="help-shot">Screenshot in the illustrated PDF: …</span>`, using the image's alt text) and remove any account mention chip from the byline. Export the illustrated guide as a PDF and commit it to the repository at `docs/TriNetX-Publication-Toolkit_User-Guide.pdf`, the address `GUIDE_PDF_URL` points to; if the repository moves, change `COPYRIGHT.repo`.
3. Render this specification to HTML with any Markdown converter that supports tables and fenced code (the 1.8.4 build used Python-Markdown with the `tables` and `fenced_code` extensions).
4. Store the specification Markdown and its HTML rendering as base64 of their UTF-8 bytes, in blocks marked `data-enc="base64"` (their line breaks matter). Put the guide HTML on a single line and replace every `</script` in it with `<\/script` (the page turns it back), so the block cannot end early.
5. Replace the contents of the three blocks after the application script: `tk-spec-md`, `tk-spec-html`, and `tk-guide-html`. Keep them after the application script, so the line numbers in this specification stay correct; update the file anatomy table if the line count of the application script changed.
6. Open the toolkit, choose User guide and AI specification in the sidebar, check both tabs, the contents list, both downloads, and the PDF link.

### Recipe H. Release a new version

1. Set `APP_VERSION = "x.y.z"` (patch for fixes, minor for new features or format support).
2. Add a comment block above the newest existing one: `/* x.y.z: what changed, in plain sentences. */`
3. Update the meta description in `<head>` if it names a version.
4. Rename the file to the new version, run Section 13, and update this specification's version line and any changed sections.
5. Refresh the embedded user guide and specification (Recipe K), so the copies inside the file describe the new version.

---

## 13. Test checklist

Run in a current Chrome or Edge, from the file opened on disk. Open the browser console (F12) and keep it visible: there must be no red errors.

1. Home loads with no export. Click **Load a synthetic sample export**. Overview shows 4 outcomes; the outcomes table, quality checks (an imbalanced covariate, unequal matched sizes, a failed proportional hazards test, a masked count, multiplicity), source trace, and methods draft all fill.
2. Visit every page in the sidebar. Each draws without "Something went wrong". On Absolute Risk Over Time, the sample opens on All-cause mortality with a proportional hazards warning; switch to Per 1,000 and type landmarks `30, 180, 9999` (9999 is reported as beyond follow-up). On Study Design Diagram, tick Confirmed for every shown row and check that the warning turns into a confirmation.
3. On the forest plot, Table 1, and Table 2, rename a row, hide a row, and add a category header; download PNG, SVG, Word, and CSV and open each file. On the forest plot, also tick every column in Table columns, try each color theme, and switch marker size to By number of events; the masked outcome should show "≤10" and rows under a category header should be indented.
4. Load a real TriNetX export (and, after a format change, both an old and a new one). Compare at least five numbers in Table 2 with the TriNetX files, using Home > Source trace.
5. Repeated Matching Stability: **Try with simulated data**, choose run 1 and "It was the first run", confirm; check that run 6 is flagged as a repeat and run 7 as different cohorts, and that the figure and exports work.
6. Negative Control Calibration: **Try with simulated data**; check that findings, assumption checks, all three figures, and exports work.
7. Publication Package with the Springer preset: build the zip; open the TIFF, EPS, Word, and README files. Confirm Table 3 (Absolute risk at fixed times) and the risk-difference figure for All-cause mortality are present, then tick Study design diagram and build again. Repeat once with **Archive (every format)** and open a vector PDF to check that "∞" prints as "inf" rather than "?".
8. Open User guide and AI specification from the sidebar: both tabs show, the contents list jumps to sections, and both downloads open. Load two exports on Home and open the forest plot: both appear, under "Analysis 1" and "Analysis 2" headings; try the Analysis headings option and rename a heading in Rows. On the Cohort Diagram, open the per-outcome exclusion box: it should read as names and numbers in shaded chips. Type a new line, Backspace over a chip (it goes as a whole), switch Show codes on and off, press Tab to reach a [blank], and press Esc to undo. Then save project, Clear data, reload the page, load the sample, open the project: labels, row edits, design windows, checklist scores, and both sensitivity tools return.
9. Save settings, change a forest plot color, Load settings: the color returns.
10. Search the edited script for the em dash character (U+2014): there must be none in generated text.
11. If you added a `TNX_ALIASES` line, load an export that uses the new name and confirm on Home > Source trace that the renamed values were read, and load an older export to confirm it still works.
12. Optional automated check: a headless browser script (for example Playwright) can open the file, click the sample button, visit `#/<key>` for every key in `PAGES`, and fail on any `pageerror` event.

---

## 14. Prompt template

```
You are maintaining the TriNetX Publication Toolkit, a single-file HTML application.
Attached: (1) the toolkit HTML, version 2.0; (2) its AI specification. Skip the three embedded document blocks at the end of the HTML (lines 9677 to 9679); they are the user guide and this specification.
Read specification Sections 0 to 7 first, and follow the invariants in Section 2.

Change requested:
<describe the change in plain words; attach the new TriNetX file if the change
is about a TriNetX format, and say which version of TriNetX produced it>

Constraints:
- Keep the file self-contained and offline; no new network access.
- Do not edit or retype the vendored libraries or the base64 data lines.
- Keep older exports, project files, and settings files working.
- Generated text: no em dashes; brackets for missing information.
- Bump APP_VERSION and add a version comment (Recipe H).

Deliver: the edits as exact find-and-replace pairs (old text long enough to be
unique, then new text), grouped by module marker, followed by a short list of
what to test from Section 13. If you can edit the file directly, do so instead
and report what changed.
```

---

## 15. Known issues and technical debt in 2.0

Released as 2.0: the version described in the Frontiers in Immunology Technology and Code article. It has the same tools as 1.8.4. One reading bug found in release testing was fixed: in `parseSectionsUncached`, a file title that is also a section name (the baseline file is titled "Baseline Patient Characteristics") was stored as an empty section, and when the real section label differed only in capitalization, the lenient lookup found the empty one first, so the baseline table was not read. Sections are now matched by their canonical name when stored, and an empty block never replaces a filled one. Otherwise only the version number, the change log, the embedded guide, and this specification changed. The application script gained three comment lines, so line numbers from 1.8.4 move down by three.


Changed in 1.8.4: the user guide and this specification are embedded (Recipe K) and shown on the User guide and AI specification page. The file grew from about 1.1 MB to about 1.2 MB; the screenshots stay out, in the illustrated PDF on GitHub, which readers can open only when online and only once it has been posted. Two consequences: an AI assistant that reads the whole file reads the embedded blocks too, so tell it to skip lines 9677 to 9679 (or remove them from the copy you give it and put them back afterward); and the embedded documents must be refreshed by hand at each release, or they will describe an older version. Some screenshots in the guide still come from version 1.7.3 and differ in small ways from the current screens.


Changed in 1.8.3: the forest plot groups outcomes by analysis. `forestBaseRows` gives each row a group key (the export id, or for uploaded files the cohort pair) and, when there are two or more groups, inserts a heading row per group with `autoGroup: {n, name, c1, c2}` and an empty `label`; `forestHeadText` turns it into "Analysis 1", the analysis name, or both (option `groupHeads`), unless the user typed a label in Rows. When the groups have different cohorts, `forestModel` switches the cohort headings and direction labels to Cohort 1 and Cohort 2 and appends each group's cohort pair to its heading. In the package, `studyItemsAll` builds the same grouped plot from every loaded export, and `pkgRows` keeps edited forest rows whenever every row belongs to a loaded export. Long headings are shortened with an ellipsis (`fitText`) and no longer widen the label column.


Changed in 1.8.2: Cohort Diagram boxes are edited with `FlowFieldEditor`, which shows export values as chips instead of `{codes}`. The stored text is unchanged, so diagrams in older project files open as before. The editor relies on contenteditable with non-editable chips; it was tested in Chrome only. If a browser misbehaves (the caret jumping, chips that cannot be deleted), the old textarea can be restored by swapping `FlowFieldEditor` back for a `<textarea>` with the same `value`, `onInput`, and `onKeyDown`; nothing else in the page depends on the editor beyond the handle in `taRef`.


Changed in 1.8.1: the forest plot gained table columns (per-cohort counts under cohort-name headings, the estimate and CI in one or two columns, risk difference, NNT or NNH, p, and the proportional hazards p), color themes, shaded rows, journal-style rules, and marker size by number of events. Two older forest bugs were fixed: rows under a category header were never indented (leading spaces collapse in SVG text), and category bars were drawn under the reference line. Many table columns leave the plot narrow at journal widths, because the package enlarges text to the minimum print size; the preflight reports the plot's share of the width.


Added in 1.8.0: the Study Design Diagram, the RECORD and RECORD-PE checklists beside STROBE (Reporting Checklists), and Absolute Risk Over Time. The vector PDF and EPS text fallback table (`TEXT_FALLBACK` in `core/vector.js`) gained "∞", "▲", and "▼", which the standard PDF fonts cannot print.

Fixed in 1.7.4: the stale version in the meta description; the Home tool guide missing the sensitivity tools and the Publication Package; the Home tiles calling tools that can use the loaded export "Manual entry"; TriNetX names spread across three readers (now one rename table and shared outcome parsers); and the sensitivity tools missing outcome names in TriNetX read-mes.

Still open:

1. `RematchRead.baselineFromTable` and the Table 1 builder read baseline columns separately from `Analysis.baselineSummary`. `TNX_ALIASES` covers renames for all of them, but a structural change to the baseline table would need edits in each.
2. The sidebar navigation, the Home guide, and `tileNote` are hand-written rather than generated from `TOOLS`.
3. No automated test suite ships with the toolkit; testing relies on Section 13. Development testing has used Chrome only, so Firefox and Safari behavior is unverified.
4. The application source is maintained as concatenated modules inside the HTML. If the separate module source tree (`core/`, `ui/`, `pages/`, `app.js`) and its build script are kept elsewhere, edits made directly to the HTML must be copied back to it, or the next build will undo them.
5. License: the toolkit is under CC BY-ND 4.0, which permits private modification but not distribution of modified versions. Community fixes therefore have to go back through the author.
6. Text typed into the editable Draft panels (methods and results) is lost when the user leaves the page; only the generated draft returns.
7. Absolute Risk Over Time approximates intervals from the TriNetX bands and ignores the matching, and TriNetX exports no numbers at risk. A future TriNetX export with numbers at risk, or with per-time standard errors, would allow exact Greenwood-based intervals; `riskOf` is the one place to change.
8. TriNetX does not export its time windows (covariate window, outcome window, washout), so the Study Design Diagram drafts typical values and asks the user to confirm each one. If a future read-me includes the windows, read them in `parseReadme` and use them in `designDraft`.
