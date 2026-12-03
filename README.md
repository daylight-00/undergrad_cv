# Curriculum Vitae

LaTeX template for my undergraduate CV

## Build

```sh
tectonic -X compile template.tex
```

The template targets [tectonic](https://tectonic-typesetting.github.io/) (XeTeX) and loads fonts with fontspec (XCharter).

## IPD USRP 2027 application branch

- `template.tex` / `template.pdf`: detailed research CV (three pages).
- `template_compact.tex` / `template_compact.pdf`: compact resume (two pages; recommended for the current GRL review packet).

Both sources use `cvstyle.sty` for their shared layout and LaTeX commands.

Build either source using Tectonic:

```sh
tectonic -X compile template.tex
tectonic -X compile template_compact.tex
```

The tracked PDFs were built from the accompanying LaTeX sources for GRL review.

Historical layout check (2026-12-02, upstream-adoption revision) verified the detailed source blob `0d1c0ed54e3a53e1b0899d2fbcd44f22556aa462` and the compact source blob `2a3e4bac26273bccd80c65b6a43da37d2c3212da`. The XeLaTeX builds produced three and two US Letter pages with embedded XCharter fonts. Visual inspection found no overlap or clipping, and all 33 detailed and 29 compact URI targets were present. XeLaTeX emitted nonfatal Korean-font shape substitution and fancyhdr spacing warnings. The Tectonic bundle was unavailable offline.

Offline fallback, when the required TeX Live packages and XCharter fonts are installed:

```sh
xelatex -interaction=nonstopmode -halt-on-error template.tex
xelatex -interaction=nonstopmode -halt-on-error template_compact.tex
```

Before submission, update Design Cycle with the actual final results, replace the upcoming Steinegger Lab entry with actual dates and research after the internship begins, verify publication/PR statuses and degree wording, and check the official submission requirements. No successful greedy-policy result or future internship activity is assumed.

## LOI/LoR synchronization (2026-12-03 KST)

This revision updates IPD branch snapshot `15940815a81867ef11f80887219755401b18b32f` to align with LOI V7.2 and LoR V5.1.

- Added a single research-interests line: computational protein design, designability, and stimulus-responsive protein function. This describes interests, not prior experimental accomplishments.
- Design Cycle: preserved the completed two-cycle computational validation, the RF3/AF3 evaluation distinction, and the ongoing stationary-policy question. Removed the two private repository URLs from both reviewer-facing CVs. The separate research update and validation report can be shared with GRL if appropriate.
- GRL recycling: clarified per-candidate relaxation and metric-guided selection of the inputs for subsequent sequence sampling; preserved the 63-trajectory numerical summary and later deterioration of refolding metrics. Source: [workflow and original-script comparison](https://github.com/daylight-00/ligandMPNN_FR).
- RFdiffusion2: distinguished specifying atom-wise burial/exposure targets at inference from establishing general control of the resulting structure. M3L example and open-PR status retained. Source: [PR #35](https://github.com/RosettaCommons/RFdiffusion2/pull/35).
- LigTerm: separated 125 studies and 417,415 verified training units from the 19-study development evaluation. Used sequence-based ranking terminology and explicitly identified external protein-macro AUROCs. Detailed version also identifies the four-study external cohort and preserves the earlier PLM-feature investigation. Source: [evaluation](https://github.com/daylight-00/ligterm/blob/main/docs/EVALUATION.md).
- RF2NA: identified the reduced research-scale model and the inherited PDB-only reference runs.
- Renamed Publications & Preprints to Preprints & Manuscripts. The existing open-source contribution audit, publication metadata, research experience, education and leadership entries otherwise remain unchanged.

The external revision was built with two XeLaTeX passes per file. The compact CV has two US Letter pages and the detailed CV has three. Visual inspection of all five pages found no clipping or overlap. The PDFs contain all 27 compact and 31 detailed URI targets, and the Design Cycle links were removed. XCharter is embedded. The build reported nonfatal font-shape substitution and fancyhdr spacing warnings.

For final submission, retain the upcoming Steinegger Lab wording until actual dates and work are known. Update Design Cycle only with completed results. Recheck degree wording, academic eligibility, publication and PR status, and filenames.

## Software contribution audit (2026-12-02)

GitHub author search returned 84 PRs and 14 authored issues. Of the PRs, 26 were across nine repositories outside the daylight-00 namespace (14 directly merged, 6 open, 6 closed without a direct merge). Namespace is not a proxy for third-party contribution: Molstar Viewer Android (molstar/molstar-viewer-android) is the applicant's personal project, per the applicant. Excluding its four PRs leaves 22 PRs across eight repositories outside the account and outside that personal project (11 directly merged, 6 open, 5 closed without direct merge). These are search-result counts, not a count of distinct externally adopted contributions.

Selected research-software evidence:

- Foundry [#306](https://github.com/RosettaCommons/foundry/pull/306) and [#389](https://github.com/RosettaCommons/foundry/pull/389); RFD4-Proteina [#69](https://github.com/RosettaCommons/RFD4-Proteina/pull/69), [#70](https://github.com/RosettaCommons/RFD4-Proteina/pull/70), [#104](https://github.com/RosettaCommons/RFD4-Proteina/pull/104): directly merged.
- TMol [#541](https://github.com/RosettaCommons/tmol/pull/541): original commit eaaff420 included via maintainer merge [83e9d8c](https://github.com/RosettaCommons/tmol/commit/83e9d8cb71d92d01663cd88cd9e5cc4811cae862) into feat/atomworks-hydrogens, then integration [#540](https://github.com/RosettaCommons/tmol/pull/540). Squashed master commit [d776e6b](https://github.com/RosettaCommons/tmol/commit/d776e6b753ecb72a7d878ff55ba8f868d266b964) retains the original change description and daylight-00 co-author attribution. Related polymer-identity support addressing [#538](https://github.com/RosettaCommons/tmol/pull/538) landed in the same integration via maintainer commit [d25ff49](https://github.com/RosettaCommons/tmol/commit/d25ff492f8c53c4b4960e6d095d1f193922f3262); not claimed as a verbatim adoption of #538.
- ESMFold2 [#416](https://github.com/Biohub/esm/pull/416): implementation and regression-test file blob SHAs match exactly between original PR head and the v3.4.2 integration [#426](https://github.com/Biohub/esm/pull/426). [Issue #418](https://github.com/Biohub/esm/issues/418): proposed dropout fix and equivalent upstream function behavior confirmed, but direct code attribution not established.
- AtomWorks [#107](https://github.com/RosettaCommons/atomworks/pull/107): incorporated in [#116](https://github.com/RosettaCommons/atomworks/pull/116) according to maintainer comments on [#102](https://github.com/RosettaCommons/atomworks/issues/102); regression-test blob matches upstream. #130's writer issue was resolved differently, not counted as code adoption.
- Open PRs are explicitly labeled. The audit checked primary upstream implementations, integration records, and selected file identities; it did not exhaust every branch, tag, commit, or review.

Personal project candidate (not included in the targeted IPD CVs): [Molstar Viewer Android](https://github.com/molstar/molstar-viewer-android), an Android host for the unmodified Mol* Viewer runtime, with native file integration and automated build/release workflows. Do not count its internal PRs as third-party upstream contributions. Consider a separate personal software entry in the master CV.

Recheck statuses before submission. The adoption-focused revision has been compiled and visually checked as described above. Rebuild and verify again after updating the actual Steinegger Lab research and final Design Cycle results.
