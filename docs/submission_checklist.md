# Submission checklist (SoftwareX)

State on **2026-12-09**. "Done" means done and checked in this repository;
anything not confirmed is listed as open. Details: `docs/STATUS.md`,
`docs/manuscript_review.md`, `docs/softwarex_requirements.md`.

## Done

### Experiments

- [x] Workflows 01–06 (environment, validation, forest settings, reference
  implementations, real data, Maternal duplicates, null-design forest,
  runtime, figures) run in pinned images; all pre-set checks recorded
  (`results/tables/`). Not re-run for the manuscript.
- [x] Main multiclass analysis fixed by the author: Maternal Health Risk,
  all 1014 rows, group-aware folds; de-duplicated data as sensitivity
  analysis; scores under random folds not used as a main result.

### Manuscript

- [x] Five mandatory sections of the template, code metadata table C1–C8.
- [x] Every number in the text read from `results/` at build time
  (85 values, `results/summary/07_manuscript/numbers.csv`).
- [x] Limits (workflow 07, `results/tables/07_manuscript_checks.md`):
  3289 words (limit 4000); 6 pages of running text with figures and tables
  removed (limit 6, `preprint, 3p` layout); abstract 111 words; 6 keywords.
- [x] 17 references, all cited, no unresolved citation or cross-reference;
  bibliographic data checked against the sources
  (`docs/softwarex_requirements.md`).
- [x] Limitations state that the origin of the repeated Maternal rows is
  unknown.
- [x] Review of the claims against the evidence (`docs/manuscript_review.md`).

### Figures and tables

- [x] 4 figures (limit 6), drawn by workflow 07 at text width; 3 tables.
- [x] Every figure and table is referenced in the text; all figure files
  exist at build time.

### Author information

- [x] Authors and order: Koki Tsuyuzaki (corresponding), Hiromu Nishiuchi.
- [x] Affiliation (Data Science Core, Chiba University) and footnote with
  the first author's second affiliation, as in the earlier manuscript.
- [x] Contact emails; support email in C8.

### Declarations

- [x] Declaration of generative AI: written from the actual use (packages
  and tests, experiment workflows and analyses, drafting and revising the
  text, with Claude Code).
- [x] Acknowledgements: no section (optional; nothing to state).

### Reproducibility

- [x] Package commits and image digests pinned in `config/pins.env`;
  workflow 01 verifies them against the registry.
- [x] Both packages released as 0.1.0: CRAN, PyPI, GitHub release
  `v0.1.0`, Zenodo version DOIs (R 10.5281/zenodo.24989316, Python
  10.5281/zenodo.24220840); all four checked on 2026-12-09.
- [x] Table 1 (C2) and the references carry the releases and DOIs; the
  installation commands use CRAN and PyPI; the reproducibility statement
  names the pinned commits the experiments ran with and states that the
  releases differ from them in documentation, packaging metadata and
  release automation only.
- [x] The PDF is rebuilt from a clean commit by
  `bash scripts/07_manuscript.sh --forceall`.

## Open: to be supplied or confirmed by the authors

- [ ] **Funding** statement (`TO BE COMPLETED BY THE AUTHOR` in the text).
  The sharedimp repositories contain no funding record; which grants of the
  earlier manuscript apply to this work is not established.
- [ ] **Declaration of competing interest** (`TO BE COMPLETED BY THE
  AUTHOR`); needs the present facts for both authors.
- [ ] Package metadata names one author and a different maintainer address
  than the manuscript (`DESCRIPTION`, `CITATION.cff`, `pyproject.toml`).
  Decide whether to align them before the releases; the package
  repositories were not changed from here.
- [ ] Proof-reading by the authors, including the reading of the UMFI
  article (`docs/manuscript_review.md`, section 1) and the wording of the
  generative-AI declaration.
- [ ] Guide for Authors read in a browser (not readable by automated
  requests): highlights, CRediT statement, list of approved licenses,
  figure formats, wording of declarations
  (`docs/softwarex_requirements.md`, "Not verified").
- [ ] Two GitHub repositories in C2 (the template speaks of one); license
  files are not named `Licence.txt`.

## To do

1. [ ] **Final PDF**: rebuild with workflow 07; no `TO BE COMPLETED` left
   (`author_items` = 0); limits re-checked; pages read by the authors.
2. [ ] **Submission**: cover letter, highlights if required, upload.

Not done and not planned unless the authors want it: repeating the
experiments with the released versions (no executable code differs from the
pinned commits).
