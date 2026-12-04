# Changelog

## 0.1.0 (unreleased)

First Julia version, ported from the R/Fortran GEOCARB-precalibration code (porting
decisions D1–D4 in `docs/src/porting_notes.md`):

- GEOCARBSULFvolc model (`run_geocarb`), including the supplemental variants as `ModelOptions`;
- input readers, truncated priors, Latin hypercube and inverse-Wishart / multivariate-t samplers;
- CO2 and temperature windows, % outbound, composable acceptance rules;
- chunked, threaded, deterministic, checkpointable precalibration engine; JLD2 results;
- TOML experiment configurations for every experiment of the original code;
- analysis functions and a Makie plotting extension;
- test suite, including an end-to-end comparison with the original R/Fortran code.

Known differences from the R/Fortran code are listed in `docs/src/porting_notes.md`.

### Notebook tour: the comparison figures of levels B and C are explained

Drafted with an AI coding assistant (Claude Code, Claude Opus 5.5; see `AI_USAGE.md`).
Documentation and repository housekeeping only; no model or test code changes.

- Sections 2.5 and 2.6 of the tour explain every figure instead of only naming it: what
  is drawn, and which kind of porting error that view would catch that the others
  could miss. What `comparison_figure` does, and the colour and tolerance conventions
  the figures share, are explained once at the top of the figures in 2.5. Section 2.6
  now says what level C adds to level B (output produced now, with this machine's
  toolchain; the direct `ccall` check always runs) and why only the heatmap is
  repeated. Numbers quoted for scale give their source and date. The prose is in the
  Literate source only; `plot_comparison.jl` and the figure titles are unchanged.
- Corrected: stored exports for level B come from
  `test/legacy_comparison/run_comparison.jl` (or the `legacy` test group), not from
  the notebook's level C, which writes only to a temporary folder. The text of 2.5,
  the levels table and the level-B "skipped" note in `notebooks/tour_helpers.jl` said
  otherwise.
- Repository links use the repository's current name, `TrevorLax/GEOCARBSULF.jl`, in
  the tour's clone command, the link on the generated documentation page
  (`notebooks/build.jl`), `CITATION.cff` and `CI_CD_PLAN.md`. The old name only
  redirected.
- `CI_CD_PLAN.md` no longer names a local user folder or the cloud-storage client
  used on the development machine.
- `.gitignore` also ignores `CLAUDE.md` (any case), `.claude/settings.local.json` and
  git bundles (`*.bundle`).
- The documentation page of the tour (`docs/src/generated/`) is regenerated.

### The findings cited in the notebook tour are explained there (issue #12)

Drafted with an AI coding assistant (Claude Code; see `AI_USAGE.md`). Documentation
only; no code changes.

- The notebook tour describes findings F-08 (a failure marks one step, not the whole
  run), F-05 (single-precision literals) and F-04 (temperature-only experiments can
  accept runs with failed steps) where it cites them, instead of giving only their
  numbers; later citations point back to those sections. The 1000-sample literal
  comparison is now described as 101 of 58 000 time steps switching, not 101 runs.
- The review of the original code, `JULIA_IMPROVEMENTS_AND_FRAMEWORKS.md`, is now in
  the repository; `docs/src/porting_notes.md` and the tour link to it for the full
  list of F-xx findings. Its status notes are brought up to date with the fixes of
  J-01 to J-32 and the authors' decisions on F-29 and F-32, and it summarises J-11 to
  J-32.

### Fixes from the code review of 2026-11-25 (findings J-01 to J-32)

Drafted with an AI coding assistant (Claude Code; see `AI_USAGE.md`) and checked by the
full test suite, the golden-master fixtures and bit-for-bit comparisons of model and
engine outputs with the previous code. Results with the default options are unchanged.

**Breaking:**

- The exported names `update`, `temperature` and `validate` are now `update_params`,
  `surface_temperature`, `validate_config` (experiment configurations) and
  `validate_options` (`ModelOptions`). The old names work qualified
  (`GeocarbPrecalibration.update`) with a deprecation warning (J-32).
- `ModelOptions` requires `gym_factor > 0` (0 made every run fail at 130 Ma) and
  `iteration_threshold ≥ 2` (J-12, J-26).
- Checkpoint directories carry `checkpoint_manifest.toml`; directories written by
  earlier versions are refused instead of reused (J-03).
- `time_center_from` refuses a result run with `run_on_time_centers = true` unless
  `allow_uninformative_centers = true`; `experiments/cretaceous/stage2.toml` sets it to
  keep the R-parity run (J-11).
- `run_experiment.jl` refuses to overwrite existing results without `--force` (J-04).
- Age grids must run from 570 Ma to the present (J-20); windows and proxy rows must not
  be inverted (J-24); experiment tags must be unique and unshipped `fsr_choice` /
  `param_choice` files are reported at load time (J-28).

**Results and their presentation:**

- Checkpoints are tied to the configuration and input files that wrote them (inputs
  compared by content, so a moved project can resume) and are written atomically
  (J-03); a failed chunk write leaves no temporary file. In threaded runs, an error
  inside a chunk is rethrown as itself instead of as a `TaskFailedException`, and
  Ctrl-C still stops the run.
- `plot_model_vs_proxy` plots `temp + T0`, the quantity acceptance tested, instead of
  `temp + T0 + GEOG`; new `accepted_temperature` (J-13). `hindcast` no longer mixes
  centre-run outputs with sampled GEOG for `run_on_time_centers` results (J-02), and
  rejects `center` for other results, where it would be ignored.
- New `n_evaluated` and `acceptance_rate`: `n_simulated` counted the rest of the last
  chunk and biased acceptance rates low (J-17).
- `correlation_screen` lists undefined (NaN) correlations last (J-18).
- The Cretaceous analysis merges all three 30 % control seeds and adds a 50 % control
  (J-01); the analysis scripts read inputs, `nsig` and `T0` from each result's stored
  configuration through the new `result_inputs` (J-14). For a result copied from
  another machine, `result_inputs` looks up missing input files by name in the
  package data directory, with a warning.

**Configuration and provenance:**

- Stored configurations round-trip losslessly (`nothing` omitted, native TOML `inf`);
  `ExperimentConfig(res.config)` rebuilds an experiment; `with_overrides` records the
  overridden fields; unreadable stored configurations raise an error (J-16).
- Results record the active project, the manifest SHA-256 and dependency versions
  (`environment_provenance`); `reproduce/` holds the pinned-environment instructions
  (its `Manifest.toml` is still to be created on the paper machine) (J-05).
- New dependency: the SHA standard library.

**Decisions of the authors (2026-11-26):**

- The supplemental experiments now use seed 18510, the seed of their control (main
  `ct_out50`), with the same sampling settings, so each chunk draws the same constants
  and forcing series and the comparison is paired (previously 3702, from R). A test
  checks the pairing.
- The two Cretaceous stages share a seed (F-29), as before; now documented and tested.
- `f_var_red` (F-32): its intent (variances in line with Royer et al. 2014) is
  documented, together with the finding that it does not change the sampled variances,
  in R or here; see `docs/src/porting_notes.md`.

**Model options (off by default, Fortran behaviour unchanged):** `report_nan_target`
(J-21) and `unified_vascular_blend` (J-22).

**Other fixes:** shared `DEFAULT_MODEL_OPTIONS` can no longer be mutated, `isequal`
agrees with `hash` (J-19); `fortran_single_literals` rounds only options left at their
Fortran defaults (J-07); tolerant `dt` check (J-06); `run_geocarb!` checks the output's
age grid (J-25); `TruncatedPrior` rejects zero-mass truncations and handles far upper
tails (J-23); CSV errors cite exact file lines and Float32 values round-trip (J-27);
supported number types documented, dual-number derivatives tested against finite
differences (J-08).

**Documentation and maintenance:** the solar-luminosity term is described consistently
(`r.temp` includes it; `remove_solar` keyword) (J-15); documentation drift fixed (J-09);
legacy file and line references moved from docstrings to a table in
`docs/src/porting_notes.md` (J-29); one Newton loop in `solve_rco2`, bit-for-bit
identical (J-30); sampler workspaces and preallocated assembly make the engine about
19 % faster per sample with identical results (J-31); one proxy-binning helper with an
explicit `dt` (J-32). J-10 needed no change.

### Changes after the first test run

- `ModelOptions(fortran_single_literals = true)` is now the **default**: version 1
  reproduces the single-precision literals of the compiled Fortran (finding F-05).
  `false` remains available and is documented as a model change.
- Legacy comparison and golden test judge each run before and after its first failed
  step separately (`rtol` 1e-8 and 1e-4), with identical `Inf`/`NaN` positions and %
  outbound. The 1e-9 tolerance failed on last-bit library rounding amplified after
  failed steps. The report lists the worst cells with their step status.
- Golden-master fixtures from the original R/Fortran (100 samples, main and six
  supplemental variants) in `test/fixtures/fortran/`, so the `regression` group runs
  without R.
- Fixed `tmpfile` in the test helpers for `SubString` input (the one test error).

### Continuous integration, documentation and JOSS preparation

- GitHub Actions: test matrix (Linux/macOS/Windows × Julia 1.10/1, 4 threads, pre),
  live comparison with the original R/Fortran code on every push and pull request,
  Documenter build with doctests and deployment, formatting, metadata (CITATION.cff,
  AI usage disclosure), JOSS paper draft, weekly health check, and tag-driven releases
  archived on Zenodo.
- `jldoctest` examples in the docstrings of `run_geocarb`, `ConstantParams` and
  `TimeForcings` and in the manual; a `doctests` test group.
- `AI_USAGE.md` (also the "AI usage" documentation page), `CODE_OF_CONDUCT.md`, issue
  and pull-request templates, `paper/` for JOSS.
- These changes were drafted with an AI coding assistant (see `AI_USAGE.md`).
- Tests for `reject_failed_runs` and the Cretaceous window rule that actually accept
  and reject runs (the earlier 20-sample smoke tests accepted none).
- `run_tests.bat` writes time-stamped log files, so sync clients no longer create
  "name clash" copies.

### Timing benchmark

- New `benchmark/timing` harness and `run_timing.bat`, implementing
  `TIMING_BENCHMARK_PLAN.md`: R/Fortran and Julia timed component by component in fresh,
  interleaved processes, with correctness guards, drift sentinels, a memory guard and a
  generated report. Results go outside the synced folder
  (`%LOCALAPPDATA%\GeocarbTiming`). See `benchmark/timing/README.md` and the new
  "Performance" documentation page.
- New dependency **TimerOutputs** (decision T3): `run_precalibration` has
  `@timeit_debug` sections, compiled out unless switched on. Results are unchanged
  with the sections on (checked by the benchmark).

### Git hooks, formatter and stricter CI

- prek git hooks (`.pre-commit-config.yaml`). On commit: whitespace, end-of-file and
  line-ending fixes, YAML/TOML checks, actionlint, zizmor, JuliaFormatter, and a guard
  against changes to `legacy/`. On push: the CHANGELOG/AI-usage check, the golden
  regression tests, the full live comparison with the original R/Fortran code, and the
  documentation build.
- Formatter moved to JuliaFormatter 2.x, pinned exactly (2.14.11) in `tools/format/`,
  which both the hook and the "Formatting" check use.
- `test/tolerances.toml` is now the single source of the tolerances for agreement with
  the Fortran (rtol 1e-8 / 1e-4, atol 1e-10, unchanged), read by the live comparison
  and the golden test.
- New required checks: "Changelog and AI usage" (`Changes.yml`,
  `scripts/ci/check_changes.jl`): every pull request needs a CHANGELOG entry, changes
  to tolerances, fixtures or `legacy/` must be named, AI use must be disclosed and match
  the commit trailers and `AI_USAGE.md`. Dependabot pull requests are exempt.
  "Lint" (`Lint.yml`) runs the commit hooks on all files.
- "Legacy comparison" now runs on a pinned toolchain (`ubuntu-24.04`, R 4.6.1, a dated
  CRAN snapshot) and also checks the golden fixtures against the freshly compiled
  Fortran. `Weekly.yml` runs it with the newest toolchain.
- "Changelog and AI usage", "Formatting" and "Lint" run on `ubuntu-latest` (was
  `ubuntu-24.04`), like the other workflows. Lint's ShellCheck now comes from that
  image (0.11 on Ubuntu 26.04, 0.9 on 24.04). "Legacy comparison" stays pinned to
  `ubuntu-24.04` on purpose (fixed gfortran and CRAN binaries; see `Legacy.yml`).
- Documentation deploys without persisted checkout credentials; Dependabot waits 14
  days before proposing a release; batch files are checked out with CRLF.
- These changes were drafted with an AI coding assistant (Claude Code, Claude Opus 5.5;
  see `AI_USAGE.md`).

### Maintenance

- `.git-blame-ignore-revs` no longer lists `d994cb4`. That SHA was the JuliaFormatter
  2.x reformat on the pull-request branch and was never on `main` (the squash merge
  replaced it with `260ba37`, which also holds the CI/CD work and can't be ignored).
  The file now says so, and says how to record future reformat-only commits.
- `CONTRIBUTING.md` and `.pre-commit-config.yaml` give the `SKIP` syntax for cmd and
  PowerShell as well as bash.
- The `trailing-whitespace`, `end-of-file-fixer` and `check-added-large-files` hooks
  run on commit only. The pre-commit-hooks manifest also gave them the pre-push stage.
- `CI_CD_PLAN.md` replaced by the updated plan (state as of 19 November 2026).
- These changes were drafted with an AI coding assistant (Claude Code, Claude Opus 5.5;
  see `AI_USAGE.md`).

### Notebook tour

- **Tolerance unchanged:** `rtol_post` in `test/tolerances.toml` (the tolerance at or
  after a run's first failed step) stays at 1e-4. Tightening it to 1e-6 was tried and
  failed: the golden fixtures regenerated from the Fortran compiled in CI differ by up
  to 9.0e-6 relative there (a temperature in the `supp_gym` variant; the 1000-sample
  live comparison reached 7.6e-7). `test/tolerances.toml` now says so in a comment, and
  the documentation gives these measured values instead of "about 1e-6" and 7.3e-8.
- The golden-master test prints the largest relative difference before and after a
  failed step for each fixture set, variant and quantity, so a tolerance failure shows
  by how much.
- New notebook tour, `notebooks/tour.jl` (Literate.jl source), generating
  `notebooks/GeocarbPrecalibration_tour.ipynb` and the "Notebook tour" documentation
  page. Part 1 introduces the model and package and runs them; Part 2 runs the test
  groups in subprocesses and compares Julia with the original code at three levels
  (golden master; replay of stored R exports in a scratch copy; live R/Fortran run if
  R and a Fortran compiler are found), plotting each check against its tolerance.
  `notebooks/setup.jl` sets it up, `notebooks/build.jl` regenerates it,
  `notebooks/test_notebook.jl` runs it on a scratch copy of the repository, and the new
  `Notebook.yml` workflow runs that on Julia 1.10 and 1.
- `notebooks/build.jl` options: `--execute` (run every cell into the git-ignored
  `notebooks/executed/`), `--hide-home` (replace the home folder with `~` in the
  outputs) and `--html` (one self-contained HTML file via
  `jupyter nbconvert --to html --embed-images`). New workflow `PublishNotebook.yml`:
  at a release tag, with Julia 1.12.5 and the pinned R/gfortran toolchain of
  `Legacy.yml` so that level C runs, it runs the notebook with these three options.
  `Release.yml` now calls it first and creates the release as a draft with the `.ipynb`
  and `.html` attached before publishing it, so the release is complete when it is
  published; a failed notebook run blocks the release. A manual run attaches the files
  to an existing release and refuses to replace files of the same name.
- The "Notebook tour" documentation page now shows outputs and figures. New option
  `notebooks/build.jl --docs-page` runs every cell locally (full mode) into
  `docs/src/generated/notebook_tour.md` with one PNG per figure, replaces the home
  folder with `~`, rewrites the `.ipynb`, and writes `notebook_tour.stamp.toml` with
  hashes of what the page was made from. `docs/src/generated/` is now committed
  (no longer git-ignored) and `docs/make.jl` no longer runs Literate: it checks the
  stamp (`notebooks/tour_stamp.jl`) and fails if `tour.jl` or `tour_helpers.jl` changed
  since the page was made, or if the page was made in quick mode (`--quick`); changes
  to `src/`, `ext/`, `data/`, `experiments/`, `test/` or `Project.toml` only warn. New
  pre-push hook `tour-page-stamp` runs the same check when the tour changes.
- Section 1.12 of the tour no longer calls `display(tbl)`: Literate drops explicit
  `display` calls from executed Markdown, so the quantile table is now the result of
  its own cell and the exceedance note of the next.
- `docs` environment: dependency Literate removed again (the build no longer runs it).
- These changes were drafted with an AI coding assistant (Claude Code, Claude Opus 5.5;
  see `AI_USAGE.md`).

### Documentation page sizes

- The "Notebook tour" page exceeded Documenter's 200 KiB HTML limit (246 KiB) and failed
  the build: 61% of it was the same inline `style` attributes repeated on every table
  cell. `html_table` and the pass/fail badges in `notebooks/tour_helpers.jl` now use
  CSS classes (`gc-tour`, `gc-pass`, `gc-fail`, `gc-skip`) with one `<style>` block per
  table, so each table is styled on its own in Documenter and in Jupyter. The rules use
  `!important` to keep the old inline precedence over the Documenter themes, so the
  tables look as before. The page must be regenerated (`notebooks/build.jl --docs-page`)
  because `tour_helpers.jl` changed.
- The API reference (`api.md`, 167 KiB, close to the same limit) is split into an
  overview and six pages by area under `docs/src/api/`: model, parameters and priors,
  samplers, input data and output files, constraints and precalibration, analysis and
  plotting. Each `@autodocs` block selects docstrings by source file. `docs/make.jl` now
  fails if a docstring comes from a source file that no API page lists.
- These changes were drafted with an AI coding assistant (Claude Code, Claude Opus 5.5;
  see `AI_USAGE.md`).

### README

- README overview, statement of need and installation notes reworded for clarity: a
  link to the original `GEOCARB-precalibration` repository, a fuller description of
  the experiment TOML files and of why the R/Fortran code is hard to extend, the
  planned improvements written out in full, a note that the package will be registered
  after peer review, and "Ten-line example" renamed "Quick-start example".
- This CHANGELOG entry and the README whitespace fix were made with an AI coding
  assistant (Claude Code, Claude Opus 5.5; see `AI_USAGE.md`). The README text itself
  was written without AI tools.

### Precalibration assembly and notebook wording

- `_assemble` in `src/precalibration/run.jl` now preallocates the combined
  `series` and covariance arrays and copies each chunk into them, instead of splatting
  every chunk into one `cat` call, which could overflow the stack with many chunks.
  Results are unchanged. Superseded when merged with the review fixes: J-31 already
  preallocates every output of `_assemble`, so its version was kept.
- Notebook tour: a VS Code tip for when the *GeocarbPrecalibration* kernel does not
  appear, DOI links for Wong et al. (2021) and Park & Royer (2011), and "proves"
  reworded as "verifies" in the evidence-levels text and table.
- Moving the notebook edits into `notebooks/tour.jl`, regenerating the notebook and
  its documentation page, and this CHANGELOG entry were done with an AI coding
  assistant (Claude Code, Claude Opus 5.5; see `AI_USAGE.md`). The original wording
  and code changes were written without AI tools.
