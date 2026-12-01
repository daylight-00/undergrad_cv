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

The existing tracked `template.pdf` is inherited from main and does **not** represent these revised sources. Regenerate before submission. Initial local layout previews were compiled; the final page-break changes still need a fresh build and visual check.

Before submission, update Design Cycle with the actual final results, add the Steinegger Lab entry after the internship begins, verify publication/PR statuses and degree wording, and check the official submission requirements. No successful greedy-policy result or future internship activity is assumed.
