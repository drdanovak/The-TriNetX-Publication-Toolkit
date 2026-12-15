# TriNetX Publication Toolkit

A single-file browser application that turns a TriNetX **Compare Outcomes** export into
manuscript-ready tables, figures, figure legends, alternative text, draft Methods and
Results text, and a publication package.

Everything runs locally in your browser. Export files are read in the page and are not
uploaded anywhere.

## Download

Download **`Atiba-Novak - TriNetX-Publication-Toolkit v2.0.html`** and open it in a web
browser. There is nothing to install — no account, no server, no Python or R environment.

Copy the file to a USB drive or a shared folder and it runs the same way.

> Earlier versions are kept in the repository for reference. Use the highest version
> number unless you have a reason not to.

## What it does

The toolkit reads a Compare Outcomes ZIP archive (or its individual CSV files) and routes
the values to 17 modules, grouped by the step of an observational study they support:

| Group | Modules |
|---|---|
| Study structure | Cohort diagram · Study design diagram |
| Baseline comparability | Baseline Table 1 · Love plot · Propensity score density |
| Effect estimates | Outcomes Table 2 · Forest plot · Kaplan–Meier curves · Absolute risk over time · Bar graphs |
| Interpretation aids | Effect size · Power, E-value, NNT/NNH · Multiple comparisons |
| Sensitivity analyses | Repeated matching stability · Negative control calibration |
| Reporting | STROBE / RECORD / RECORD-PE checklists |
| Assembly | Publication package |

Every value the toolkit reads keeps a record of the file, section, row and column it came
from, and the exact text of that cell. The **Source trace** on the home page lists them all
and marks separately the adjusted p values the toolkit computes itself.

No export to hand? Click **Load a synthetic sample export** to try the whole workflow with
simulated data. The two sensitivity modules carry their own simulated data as well.

## Requirements

- A current version of Chrome, Edge, Firefox or Safari on Windows, macOS or Linux.
  Development testing has used Chrome; behaviour in other browsers is less well covered.
- No network connection. The only outbound request the page can make is an optional
  check of this repository's release listing, which runs when you ask for it (or, if you
  opt in, at most once a day) and carries no study data. A Content-Security-Policy in the
  file restricts the page to that single host.

Bundled dependencies, embedded unmodified from their published npm builds:
Preact and htm 3.1.1, and fflate 0.8.2. Their licenses are reproduced in full on the
application's Copyright page.

## Documentation

| Document | For |
|---|---|
| [`Documentation/TriNetX-Publication-Toolkit_User-Guide.pdf`](Documentation/TriNetX-Publication-Toolkit_User-Guide.pdf) | Illustrated guide to every module |
| [`Documentation/TriNetX-Publication-Toolkit_AI-Specification_v2.0.md`](Documentation/TriNetX-Publication-Toolkit_AI-Specification_v2.0.md) | Code map, invariants and change recipes, written for maintenance with an AI coding assistant |

A text-only copy of the user guide and the specification are also built into the
application — open them from **User guide** and **AI specification** at the bottom of the
sidebar, offline.

## What it does not do

The toolkit presents what TriNetX exported. It does not perform matching, recompute hazard
ratios, recover patient-level data, verify clinical code lists, establish positivity or
exchangeability, or detect bias. It cannot tell you whether a comparison was well designed.
Review by clinical and statistical collaborators remains essential.

Masked counts (TriNetX reports 10 when the true count is between 1 and 10) are shown as
`≤10` throughout, with a footnote, so a masked value is never presented as an exact one.

## Data handling

Export files are read in the browser and are not transmitted. Labels, settings and
checklist responses persist in the browser's local storage, and can be saved as a project
file — a small JSON document holding labels, settings and edits to aggregate results, not
patient-level data.

Client-side processing reduces the need to send research exports to a third party, but it
does not by itself establish that a particular export may be processed on a particular
device. Investigators remain responsible for their institutional and TriNetX data-use terms.

## Citation

> Novak DA. TriNetX Publication Toolkit. Version 2.0.0. University of California,
> Riverside School of Medicine; 2026. https://doi.org/10.5281/zenodo.24698167
> Licensed under CC BY-ND 4.0.

## License

[Creative Commons Attribution-NoDerivatives 4.0 International (CC BY-ND 4.0)](LICENSE) —
copyright © 2025–2026 Daniel A. Novak, PhD.

You may use the toolkit, and copy and share it unchanged, for any purpose including
commercial purposes, with attribution. You may modify it for your own use, but the license
does not permit distributing a modified version. Because adaptations cannot be shared, the
toolkit is freely available and its source is open to inspection, but it is **not**
open-source software in the sense of the Open Source Definition.

Tables, figures and text you produce from your own data with the toolkit are your work, not
derivative works of the application.

The bundled third-party libraries, the STROBE item wording (adapted under the Creative
Commons Attribution license of its original publication), and the standard font metrics
used for PDF and EPS layout are excluded from the CC BY-ND license and retain their own
terms. See [`LICENSE`](LICENSE).

To contribute a fix, open an issue or a pull request here — under the current license,
changes have to come back through the author to reach everyone.

---

TriNetX is a trademark of TriNetX, LLC. This is an independent project and is not
affiliated with, sponsored by, or endorsed by TriNetX.
