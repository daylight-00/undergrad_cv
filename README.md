# Curriculum Vitae

LaTeX template for my undergraduate CV

## Build

```sh
tectonic -X compile template.tex
```

The template targets [tectonic](https://tectonic-typesetting.github.io/) (XeTeX) and loads fonts with fontspec (XCharter).

## IPD USRP 2027 application branch

- `template.tex`: detailed research CV candidate (target: three pages).
- `template_compact.tex`: compact resume candidate (target: two pages).

Build either source using Tectonic:

```sh
tectonic -X compile template.tex
tectonic -X compile template_compact.tex
```

The existing tracked `template.pdf` is inherited from main and does **not** represent these revised sources. Regenerate before submission.

Layout check (2026-12-02): local XeLaTeX previews, reconstructed from the branch content with matching normalized document bodies and equivalent layout macros, produced three pages for the detailed version and two for the compact version. The latest previews include the upcoming Steinegger Lab entry and the revised software contributions. Compact section spacing was adjusted without reducing the font size; the updated previews remain three and two pages, respectively. Tectonic 0.17.0 was available but its required bundle was not cached, and network access was unavailable. The PDF previews have not been committed; build from the branch sources before submission.

Offline fallback, when the required TeX Live packages and XCharter fonts are installed:

```sh
xelatex -interaction=nonstopmode -halt-on-error template.tex
xelatex -interaction=nonstopmode -halt-on-error template_compact.tex
```

Before submission, update Design Cycle with the actual final results, replace the upcoming Steinegger Lab entry with actual dates and research after the internship begins, verify publication/PR statuses and degree wording, and check the official submission requirements. No successful greedy-policy result or future internship activity is assumed.

## Software contribution audit (2026-12-02)

GitHub author search returned 84 PRs, including 26 across nine repositories outside the account (14 merged, 6 open, 6 closed without merge), and 14 authored issues. This is an authored-PR/issue audit, not a complete commit or review history. The CV lists selected substantive research-software contributions rather than raw PR counts. Foundry #306/#389 and RFD4-Proteina #70/#69/#104 are merged. AtomWorks #107 was incorporated in #116 per the maintainer; ESMFold2 #416 addresses the issue fixed in #426 (v3.4.2). Open proposals are labeled explicitly. Recheck statuses before submission.
