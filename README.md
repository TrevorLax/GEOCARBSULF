# GeocarbPrecalibration.jl

<!-- Replace OWNER with the GitHub account or organisation once the repository exists. -->
[![CI](https://github.com/OWNER/GeocarbPrecalibration.jl/actions/workflows/CI.yml/badge.svg?branch=main)](https://github.com/OWNER/GeocarbPrecalibration.jl/actions/workflows/CI.yml)
[![Legacy comparison](https://github.com/OWNER/GeocarbPrecalibration.jl/actions/workflows/Legacy.yml/badge.svg?branch=main)](https://github.com/OWNER/GeocarbPrecalibration.jl/actions/workflows/Legacy.yml)
[![Docs (stable)](https://img.shields.io/badge/docs-stable-blue.svg)](https://OWNER.github.io/GeocarbPrecalibration.jl/stable/)
[![Docs (dev)](https://img.shields.io/badge/docs-dev-blue.svg)](https://OWNER.github.io/GeocarbPrecalibration.jl/dev/)
[![codecov](https://codecov.io/gh/OWNER/GeocarbPrecalibration.jl/branch/main/graph/badge.svg)](https://codecov.io/gh/OWNER/GeocarbPrecalibration.jl)
[![Code Style: Blue](https://img.shields.io/badge/code%20style-blue-4495d1.svg)](https://github.com/JuliaDiff/BlueStyle)
<!-- After the first Zenodo release: [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.XXXXXXX.svg)](https://doi.org/10.5281/zenodo.XXXXXXX) -->

A Julia implementation of the **GEOCARBSULFvolc** long-term carbon-cycle model and the
Latin-hypercube **precalibration** of Wong et al. (2021), *A tighter constraint on
Earth-system sensitivity from long-term temperature and carbon-cycle observations*
(Nature Communications 12, 3173). It is a port of the R/Fortran code
[`GEOCARB-precalibration`](https://github.com/tonyewong/GEOCARB-precalibration) by Tony Wong and Ying Cui. The original code is kept,
unmodified, in [`legacy/`](legacy/README.md).

- **Faithful.** The model is a line-by-line port of `run_geocarb.f90`.
  `test/legacy_comparison` runs the original R/Fortran code and checks that Julia
  reproduces it to within rounding error.
- **Readable.** Parameters are referred to by name, the model is split into small
  documented functions, and settings for the various experiments are contained and read from TOML files.
- **Robust.** Inputs are validated with clear errors. Numerical failures are reported
  per time step and never crash an ensemble. Runs are deterministic regardless of the
  number of threads, and long runs can be checkpointed.
- **Tested.** Unit, input/output, statistical, workflow, golden-master and
  legacy-comparison tests; see [Testing](docs/src/testing.md).

## Statement of need

The R/Fortran precalibration code of Wong et al. (2021) reproduces the paper but is
difficult to extend, test or run in parallel due to machine-specific settings. Its experiments are set by editing scripts,
and model variants are copies of the Fortran codes. This package gives researchers in
paleoclimate and Earth-system science the same model and workflow as one documented,
tested library. Experiments are declared in files, variants are options, ensembles
are deterministic and threaded, and results are checked continuously against the
original code. The additional benefit to porting the code to a modern, faster,
optimized language is that it is set up for further improvements, which include
both bug fixes as well as more substantial improvements in computational technique
and expansions in methodology. This may include improved statistical sampling,
considering different sampling distributions for the parameters, and improved
Bayesian calibration methods, for example.

## Installation

Requires Julia ≥ 1.10. The package is not yet in the General registry, but will be added following peer review.
You can install it from GitHub:

```julia
using Pkg
Pkg.add(url = "https://github.com/OWNER/GeocarbPrecalibration.jl")
```

or, to work on the code, clone the repository and instantiate its environment:

```text
git clone https://github.com/OWNER/GeocarbPrecalibration.jl
cd GeocarbPrecalibration.jl
julia --project=. -e "using Pkg; Pkg.instantiate()"
```

## Quick-start example

```julia
using GeocarbPrecalibration

table  = read_prior_table(datapath("GEOCARB_input_summaries_calib_all.csv"))
arrays = read_time_arrays(datapath("GEOCARB_input_arrays_NewDegassing.csv"))
r = run_geocarb(mean_constants(table), arrays.center)   # 570 Ma → present
r.co2, surface_temperature(r)

res = run_precalibration(only(load_experiments("experiments/example_small.toml")))
climate_sensitivity_summary(res)
```

## Notebook tour

[`notebooks/GeocarbPrecalibration_tour.ipynb`](notebooks/GeocarbPrecalibration_tour.ipynb)
introduces the model and the package, runs it, and then runs the test suite and the
comparison with the original R/Fortran code, with figures of how close the agreement
is. Set it up once with `julia notebooks/setup.jl` and open it in JupyterLab or VS Code
(kernel "GeocarbPrecalibration"). Its source is `notebooks/tour.jl`; it is also the
"Notebook tour" page of the documentation, which shows the outputs and figures of one
full run made with `julia --project=notebooks -t auto notebooks/build.jl --docs-page`
and committed in `docs/src/generated/`. The documentation build fails if `tour.jl` or
`notebooks/tour_helpers.jl` changes without that page being regenerated.

## Reproducing the paper

```text
julia --project=. -t auto scripts/run_experiment.jl experiments/main/grid.toml
julia --project=. -t auto scripts/run_experiment.jl experiments/main/ct_out30_extra_seeds.toml
julia --project=. -t auto scripts/run_experiment.jl experiments/supplemental/gym.toml        # and the other four
julia --project=. -t auto scripts/run_experiment.jl experiments/cretaceous/stage1.toml
julia --project=. -t auto scripts/run_experiment.jl experiments/cretaceous/stage2.toml
julia --project=. scripts/analysis_main.jl            # numbers.toml, tables, figures (with CairoMakie)
julia --project=. scripts/analysis_supplemental.jl
julia --project=. scripts/analysis_cretaceous.jl
```

Use `--dry-run` to validate a configuration quickly and `--checkpoint` for long runs.
For figures, install CairoMakie once (`julia -e "using Pkg; Pkg.add(\"CairoMakie\")"`);
the plotting extension then loads automatically.

## Tests

On Windows, double-click `run_tests.bat` (or run it from a terminal). It installs the
dependencies, runs the comparison with the original R/Fortran code and the test suite,
and writes `logs/*.log`. Or run the steps directly:

```text
julia --project=. -e "using Pkg; Pkg.test()"                     # full suite (a few minutes)
julia --project=. test/legacy_comparison/run_comparison.jl       # vs the original R/Fortran (needs R)
```

Continuous integration (GitHub Actions, `.github/workflows/`) runs the test suite on
Linux, macOS and Windows and the live comparison with the original R/Fortran code on
every push and pull request. It also builds the documentation with its doctests. See
[Testing](docs/src/testing.md#continuous-integration).

## Layout

```text
src/            model, inputs, priors, samplers, constraints, engine, analysis
ext/            plotting (Makie extension)
data/           input data (copied from the original input_data/) and variance_reduction.toml
experiments/    experiment configurations (main, supplemental, Cretaceous, example)
scripts/        command-line entry points
test/           test suite; test/legacy_comparison compares with the original code
docs/           Documenter.jl documentation
legacy/         the original R and Fortran code, unmodified
paper/          JOSS paper (paper.md, paper.bib)
.github/        GitHub Actions workflows, issue and pull-request templates
```

## Documentation

The documentation is online at <https://OWNER.github.io/GeocarbPrecalibration.jl/stable/>.
To build it locally, with all doctests, run `julia --project=docs docs/make.jl` (after
`Pkg.develop(path=".")` in the docs environment). Start with [the model](docs/src/model.md),
[precalibration](docs/src/precalibration.md), [experiments](docs/src/experiments.md)
and the [porting notes](docs/src/porting_notes.md).

## Contributing and support

Bug reports, questions and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md)
and the [Code of Conduct](CODE_OF_CONDUCT.md).

## AI usage

Generative-AI tools were used in developing this package. [AI_USAGE.md](AI_USAGE.md)
(also the "AI usage" page of the documentation) describes where and how, and how the
results were verified.

## Licence and credit

GNU General Public License v3 or later (see `LICENSE`), as the original.
GEOCARB-precalibration © 2021 Tony Wong; model code by Ying Cui and Tony Wong, after
the GEOCARBSULFvolc model of R. A. Berner and the FORTRAN implementation of Park &
Royer (2011). Please cite Wong et al. (2021) and this software (`CITATION.cff`).
