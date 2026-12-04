# GEOCARB-precalibration → Julia: Suggested Improvements and Frameworks

Companion to `JULIA_REWRITE_PLAN.md`. Sections:

0. Review of 2026-11-25 (what changed in this revision)
1. Findings in the current R/Fortran code (IDs **F-xx** are referenced from the plan)
2. Recommended Julia frameworks and packages
3. Performance, memory and reproducibility improvements
4. Architecture for long-term extensibility
5. Engineering practices (CI, style, releases)
6. Future scientific extensions
7. Findings in the Julia port (IDs **J-xx**; all fixed by PR #16)

Line numbers refer to the files as they are in `GEOCARB-precalibration_used_for_rewrite/`. In the `GeocarbPrecalibration` repository these files are in `legacy/R/` and `legacy/fortran/src/`. The 2026-11-25 review re-checked every line number against `legacy/`. Where the number differs, the corrected number is given.

**Update of 2026-12-04.** PR #16 (merged 2026-11-26) fixed findings J-01 to J-32 and recorded the authors' decisions on F-29 and F-32. Notes marked **[Update]** give the state of `main` after that PR, checked against the code on 2026-12-04; the details of each fix are in `CHANGELOG.md` ("Fixes from the code review of 2026-11-25"). Line numbers of Julia files in the older **[Status]** notes refer to the code of 2026-11-25 and may have moved.

---

## 0. Review of 2026-11-25

**Scope.** This review checked every claim in §§1–6 against three things: the legacy R/Fortran in `GEOCARB_juliaed/legacy/`, the Julia package (`src/`, `ext/`, `scripts/`, `experiments/`, `test/`, `docs/src/`, `.github/workflows/`), and the legacy-comparison report (`test/legacy_comparison/output/comparison_report.txt`). New issues were then validated a second time against the source before being added. Nothing was executed; all checks were made by reading the code.

**Markers used below.** **[Corrected]** means the original text was wrong and has been fixed. **[Added]** is new information. **[Status]** means the recommendation has been implemented, or implemented differently, in `GEOCARB_juliaed`. **[Unverified]** means it could not be checked from the repository.

**Most important changes**

1. **F-05:** the Float64-literal experiment flips the pass/fail outcome of **101 of 58,000 time steps (run × age cells), not 101 runs** (`compare.jl:318` counts cells). The literal list also had `0.75`, which appears only in a comment and is exact in float32. It omitted `0.7` (`Roc = Sr/10000 + 0.7`).
2. **F-13 was wrong:** `ceil()` is exported by **Hmisc** (`ceil.default` calls `ceiling`), and every legacy driver loads Hmisc. It is a hidden dependency, not a crash.
3. **New High finding F-28:** the shipped Cretaceous stage 2 cannot run. It stops at `constraints.R:73` (`par_time_center[,"GEOG"]`) because the F-27 CSV has columns `X, V1…V12`. The published stage-2 output must therefore come from different code or a different CSV.
4. **New Medium finding F-32:** `f_var_red` does **not** reduce the variance of the forcing perturbations. `Var(x_t) = σ_t²` for any degrees of freedom ν; ν only changes how heavy the tails are. The R comment and the Julia docstring both say otherwise.
5. **§3.2:** the t-sampler maths and code are correct, but the claim that a covariance "can be regenerated from the stored keys" is wrong for samples drawn with the t-sampler.
6. **Julia port (§7):**
   - Cretaceous analysis control ensemble: `scripts/analysis_cretaceous.jl` uses one of the three 30 % seeds, about a third of the R control ensemble (J-01).
   - Checkpoints are reused without checking which configuration produced them (J-03).
   - The results directory has no timestamp, so a re-run overwrites the previous one (J-04).
   - No pinned environment is committed (J-05).

   **[Update]** All four are fixed (PR #16); see §7.
7. **Doc vs repository:** many option names have changed:

   | Old name | Current name |
   |---|---|
   | `cretaceous_use_centers` | `run_on_time_centers` |
   | `legacy_percent_outbound` option | `reject_failed_runs` |
   | `temperature(r, f; T0, include_geog)` | `temperature(r; T0, geog, Ws)`; **[Update]** now `surface_temperature(r; T0, geog, remove_solar)` |

   **[Update]** PR #16 also renamed `update` to `update_params`, and `validate` to `validate_config` (experiment configurations) and `validate_options` (`ModelOptions`). The old names still work when qualified (`GeocarbPrecalibration.update`), with a deprecation warning (J-32).

   Several §2 packages were replaced by in-package code (CSV, KDE). Several §3–§5 recommendations are not implemented: `AbstractCarbonModel`, `reproduce/`, PrecompileTools, CompatHelper/TagBot, and DocumenterCitations. Each section below has a **[Status]** note.
8. **Doc hygiene:**
   - `JULIA_REWRITE_PLAN.md` is not in the repository. The decisions D1–D9 it defines are reproduced in `docs/src/porting_notes.md` ("Decisions adopted (plan §9)"). Either commit the plan or point references such as "plan decision D1" and "plan §5.4" to `porting_notes.md`.
   - F-IDs are not in numeric order: F-22 is in §1.1, F-17 in §1.3, and F-27 was found during the port. IDs are kept stable because the code and docs reference them.

---

## 1. Findings in the current code

Severity: **High** means it can change scientific results or crash a run; **Medium** means latent or limited-scope result risk; **Low** means maintainability.
"v1 action" says what the Julia port does by default. See plan decision D1: preserve for parity, offer the fix as an option. **[Status]** The v1 action column now reflects what `GEOCARB_juliaed` actually implements, using the real option names.

### 1.1 Model (Fortran)

| ID | Sev. | Finding | Where | v1 action |
|---|---|---|---|---|
| **F-01** | Medium | **The Newton derivative is only correct when `exp_fnBb = 0.5`.** In the t > 380 Ma regime, `fwsi_climate` contains the factor `RCO2^(exp_fnBb+ACT·GCM)` (f90:438), whose derivative needs exponent `exp_fnBb+ACT·GCM−1`. The code's slope term is `W = (exp_fnBb+ACT·GCM)·RCO2^(−exp_fnBb+ACT·GCM)·…` (f90:440). So W is off by a factor `RCO2^(1−2·exp_fnBb)`, while V, the other derivative term, is correct. The two exponents agree only when `exp_fnBb = 0.5` (the prior mean), or at RCO2 = 1, but `exp_fnBb` is sampled (σ = 0.0625). The root is unchanged, but the damped iteration stops on a 1 % *step-size* criterion, so the returned RCO2 and the pass/fail outcome can shift. **[Added]** A wrong slope also changes the **iteration count**. With `iteration_threshold = 10` (`parameterSetup.R:15`) only 9 updates are allowed, so it also changes which steps fail as NotConverged. The same expression appears in `W_old` of the 380–350 Ma blend (f90:466). At t = 380 that blend gives the non-vascular part a weight of 30/31, so the faulty W is used almost unchanged there. The vascular `W`/`W_new` terms are correct. It may be inherited from the upstream GEOCARBSULF code; worth checking **[Unverified]**. | `run_geocarb.f90:440, 466`; supp `run_geocarb_supp.f90:475, 501` | Preserve. **[Status]** `ModelOptions(corrected_newton_derivative = false)` exists (`options.jl:70`). It corrects both W (pre-380) and W_old (blend) (`co2_solver.jl:33, 100`). The options docstring (`options.jl:24`) mentions only the pre-380 regime and should mention the blend. Measure the impact on the 30 % ct posterior before deciding on the 2.0 default. **[Update]** The docstring now names both the pre-380 regime and the blend (J-09). |
| **F-05** | Medium | **Single-precision literals in a double-precision model.** The default-REAL (float32) constants are `log(2.0)`, `0.01`, `0.9`, `0.2`, `0.7`, `0.6`, `0.8` and `1.2`. **[Corrected]** Earlier text listed `0.75`; it appears only in a comment (f90:119) and is exact in float32. `0.7` was missing (`Roc = Sr/10000 + 0.7`, f90:393). All other literals (1.0, 2.0, 570.0, 31.0, 381.0, …) are exact. For example, `log(2.0)` as float32 is 0.693147182 versus 0.693147180560 in double. **[Corrected]** The relative shifts range from 2.7e-9 (ln 2) to 4.0e-8 (0.6, 1.2), at most 2⁻²⁴; earlier text said "about 1e-8". The model is sensitive to them. **[Corrected]** On the 1000-sample legacy comparison, Float64 literals flip the pass/fail state of **101 of the 58,000 run × age cells**. That is time steps, not runs; `compare.jl:318` counts `isinf` mismatches per cell. They also change CO2 by up to 14 % in steps before the first legacy failure (`comparison_report.txt:97`). | throughout `run_geocarb*.f90` | **Version 1 reproduces the single-precision values by default** (`ModelOptions(fortran_single_literals = true)`), so results match the published code. `false` gives Float64 literals and is documented as a model change. Golden fixtures come from the original build; a `-fdefault-real-8` build can be added as a `real8` fixture set. Revisit for 2.0 together with the authors. **[Status]** Implemented exactly for this set (`options.jl:193-209`, including `SR_OFFSET`). See J-07: the same rounding is also applied to user-supplied tolerances and bounds. **[Added]** `docs/src/porting_notes.md` repeats "101 runs" and should say "101 time steps"; the `options.jl` docstring correctly says "101 pass/fail decisions". It would also be useful to report how many *runs* change acceptance, since that is the figure that matters for the posterior. **[Update]** `porting_notes.md` now says 101 time steps (J-09), and only options left at their Fortran default values are rounded; a value the user sets is used exactly (J-07). |
| **F-06** | Low | `Matrix_12` is declared `dimension(58, ageN)` instead of `(ageN, 12)`. It works only because ageN = 58. Any other grid reads the wrong memory. | `run_geocarb.f90:40` (supp :45) | Disappears (named vectors). **[Status]** Confirmed: `TimeForcings{T}` (`time_forcings.jl:31-44`). |
| **F-07** | Low | Time step and grid are hard-coded in several places: `Dt = 10` regardless of `age`; `tstep <- 10` and ±5 binning; `58` in array dimensions and normalisation. **[Added]** In the Fortran, 570 is also hard-coded: regime gates `t .le. 570.0` (f90:319, 434), so there is no CO2 solve for t > 570; the O2-update gate `t .lt. 570.0` (f90:403); and `Ws·t/570` throughout. The present-day check requires an age of exactly `t == 0.0` (f90:561). | f90:273; `getData.R:28`; `constraints.R:32,72-73`; `parameterSetup.R:57`; analysis scripts | Derive everything from the age grid. Validate a uniform `dt`. **[Status — partly different]** `dt` is a `ModelOptions` field (default 10), checked against the grid by **exact** floating-point equality (`geocarb.jl:122-133`; see J-06). 570 Ma stays a fixed model constant (`AGE_MAX`, `constants.jl:53`). The grid only has to lie in [0, 570] and decrease strictly. A grid not ending at 0 silently skips the present-day check; one not starting at 570 applies the O2 update to the `*_570` initial values at its first step. **[Update]** The `dt` check now uses `isapprox(…; rtol = 1e-9)` (J-06). The model and the samplers require a grid that starts at 570 Ma and ends at 0 Ma, and raise an `ArgumentError` otherwise (`_check_model_grid`, J-20), so the two silent cases above can no longer happen. |
| **F-08** | Medium | **Failure is per step, not per run.** `failed_run` resets at each step (`:302`), contradicting the comment at `:558-560` ("the whole time-series is considered a failed run"). After a failure the model keeps integrating from whatever state is left, including a possibly bad RCO2; the RCO2 reset at 551-553 is commented out. Only `co2`/`o2` are set to the `Inf` flag. **[Corrected]** `temp` is never set to the flag: it keeps `GCM·ln(RCO2) − Ws·t/570` for whatever RCO2 the failed solve left. It is ±Inf/NaN only incidentally, when RCO2 itself is 0 or non-finite. | f90:302, 551-566 (supp 311, 586-601) | Preserve, but report per-step `StepStatus`. Option `stop_on_failure=true` for 2.0. **[Status]** `StepStatus` (Converged, NotConverged, NaNEncountered, RCO2OutOfRange, PresentDayCheckFailed, InvalidState) plus a per-step `iterations` field are implemented (`result.jl:232-239`). `stop_on_failure` is **not** in v1 (not a `ModelOptions` field). |
| **F-09** | Medium | **Supplemental-model footguns.** (a) The R default `supp_experiment_parameters=c(130,80,1,1)` **enables** the ΔT2x ramp (any `dT2X_fac ≥ 0` does). **[Added]** Only the *sign* of the input matters: its value is overwritten at :331 before use. (b) `dT2X_fac` is `INTENT(INOUT)` and overwritten inside the loop. (c) `GYM` is multiplied by `gym_fac` and then divided by it every step: floating-point drift, and NaN when `gym_fac = 0`. **[Added]** With `gym_fac = 0`, the first step (t = 570) computes `GYM = 0` and then `GYM = 0/0 = NaN`. From 350 Ma, where `fE = GYM` (supp f90:373-374), fE is NaN, and so is every later step. (d) The ramp ages (130, 40) are hard-coded and not tied to the transition ages. | `run_geocarb_suppF.R:38`; supp f90:48, 324-336, 380, 389 | **[Status]** `dT2X_ramp::Bool=false` and `dT2X_ramp_interval=(130,40)` are implemented, applied outside glacial intervals as in the Fortran (`options.jl:61-62`, `climate.jl:168-173`). `gym_angio_transition=(130,80)` is an option. `gym_factor` is applied locally in `vegetation_fE` (`p.GYM * o.gym_factor`, `vegetation.jl:208`) without mutation, rather than "passed in as `gym_factor*GYM`". It is validated as finite and ≥ 0. **[Update]** `gym_factor` must now be finite and > 0: a factor of 0 made `fE = 0` at the start of the ramp, and `fE` divides the mass-balance silicate weathering, so every run failed there (J-12). |
| **F-10** | Low | Inconsistent blending weights in the 380–350 Ma interval: `fBB` uses `/30` and 380, while `fwsi_climate` uses `/31` and 381, so at t = 380 the solver is not purely in the non-vascular regime. Probably inherited from Park & Royer (2011) **[Unverified]**. | f90:336-337 vs 479-480 (supp 358-359 vs 514-515) | Preserve; document. **[Status]** Preserved exactly (`BLEND_DENOMINATOR = 31`, `BLEND_UPPER = 381`; fBB uses 30 and 380). **[Update]** The opt-in `ModelOptions(unified_vascular_blend = true)` blends the solver over the same 380–350 Ma interval as `fE` and `fBB`; the default reproduces the Fortran (J-22). |
| **F-22** | Low | The Makefile defines `-O3` but the active `Flags` line omits it, so the shipped Fortran is unoptimised. **[Added]** `-fno-range-check` on that line is required for the compile-time `1.0/0.0` failure flag (f90:564). | `fortran/Makefile:13, 16-17` | Mostly irrelevant after the port, but relevant when benchmarking against the Fortran. **[Added]** It also matters for fixtures: the golden fixtures come from this unoptimised build. An `-O3` build could differ in the last bits, for example through FMA contraction on aarch64 **[Unverified]**, so record the build flags with the fixtures. |
| **F-33** | Low | **[Added]** **The NaN check ignores the mass-balance target.** It tests `fwsi_climate+W+V` but not `fwsi_no_climate`. If the target is NaN, `RCO2 > NaN` is false, so the solver shrinks RCO2 by 0.2 on every iteration until it hits the threshold. The step is then classified NotConverged instead of NaNEncountered, and it leaves RCO2 ≈ 0.2⁹·RCO2 as the next step's starting value. Outputs are unaffected; only the failure classification is. | f90:444, 482, 509 (mirrored in `co2_solver.jl:86, 106, 121`) | Preserve for parity. Optionally add `fwsi_no_climate` to the NaN test in 2.0 so the `StepStatus` statistics are honest. **[Update]** Available as the opt-in `ModelOptions(report_nan_target = true)`, which changes only the status, not the iteration or the outputs (J-21). |

### 1.2 Sampling, constraints and workflow (R)

| ID | Sev. | Finding | Where | v1 action |
|---|---|---|---|---|
| **F-02** | **High** | **Cretaceous stage 1 runs the model on the time-array *centres* but saves the *sampled* series.** `model_run(par_time=par_time_center)` replaces `time_series_samples[,ii,]`, yet `par_time_save` stores `time_series_samples`. The saved time series therefore had no influence on acceptance. `cretaceous_experiment.R:39-48` then averages them into `par_time_mean_cret.csv`, which stage 2 uses as new centres; this will be about the prior centres plus noise. The comment "letting the time series parameters run wild" (`cretaceous_experiment.R:33`) suggests the opposite was intended. **[Added]** (i) `lhs_cret.R` sources the same `lhs_sampling_cret.R` in both stages, so **stage 2 also runs on the (new) centres**. (ii) `cretaceous_experiment.R:134-157` then re-runs hindcasts with the *sampled*, unused series. So the published Cretaceous hindcasts and `Tcret` at the Cretaceous index (`:336`, used for `corr_cret40.csv`) come from runs that were never checked against the windows. | `lhs_sampling_cret.R:114-115` | **[Status]** Option `run_on_time_centers` (default `false`; set to `true` in both `experiments/cretaceous/*.toml` for parity). Julia analysis reuses the saved outputs (the centre runs), so its Cretaceous hindcasts will **not** match the R figures. See also J-02. **Confirm intent with the authors.** **[Update]** For such results `hindcast` now needs the centre forcings (`center`) instead of mixing centre-run outputs with sampled GEOG (J-02). `time_center_from` refuses a result run with `run_on_time_centers = true`, whose saved series never influenced acceptance, unless `allow_uninformative_centers = true`; `stage2.toml` sets it to keep the R-parity run (J-11). |
| **F-03** | Medium | `idx_cret <- 49` is **90 Ma** on the 570:−10:0 grid (index 48 is 100 Ma). **[Corrected]** Comments say "~100 Ma" (`lhs_driver_cret.R:5`, `lhs_sampling_cret.R:136`), but `cretaceous_experiment.R:287` already says "90 Mya". The README claim could not be confirmed **[Unverified]**. | `lhs_sampling_cret.R:10`; `cretaceous_experiment.R:21` | Config takes an age. Parity config uses 90. Confirm. **[Status]** `cretaceous_age = 90.0` in both stage configs, validated against the grid. |
| **F-04** | Medium | **Temperature-only experiments can accept failed runs.** Failure is detected only through `Inf` (`percent_outbound.R:15`), and the Fortran never sets `temp` to `Inf`. A run that fails the RCO2 range check, fails to converge, or fails the present-day check still has finite temperatures and can pass `prcout_temp ≤ threshold`. NaN temperatures are dropped silently by `which(NA)` rather than explicitly. CO2 and CO2+T experiments are unaffected. | `percent_outbound.R:15`; `lhs_sampling.R:150-163` | **[Status]** The config option is `reject_failed_runs` (default `false` = parity). `legacy_percent_outbound` is a function, not an option. Default in 2.0: reject any run with a failed step. |
| **F-11** | **High** (resources) | **Memory blow-up.** `randomLHS(20e6, 56)` is about 9 GB (8.96 GB = 8.3 GiB), and `par_calib_tmp` is another 9 GB, both created up front even though sampling usually stops after a few chunks. **[Added]** `colnames(par_calib_tmp) <-` (`:38`) forces R to copy the matrix, which is shared with `parameters_lhs`. The chunk list `par_calib` (`:72-76`) is a third full copy, made before `rm(par_calib_tmp)`. `parameters_lhs` is never freed. **Peak ≈ 27 GB, with ≈ 18 GB resident during sampling.** Each chunk also allocates `covariance_samples` of 58×58×10 000×12 doubles, about 3.2 GB. | `lhs_sampling.R:33-38, 72-77, 96` | **[Status]** Chunked design and no stored covariances are implemented (`constant_design = :chunked_lhs` default, `:global_lhs` warns above 2 GiB; `save_covariances = false`). |
| **F-12** | Medium | The `n_sample ≤ n_sample_per_chunk` branch is a stub (`print("here for some reason? Not used")`) that runs no simulations, so the later `save()` fails. Small test runs are impossible. | `lhs_sampling.R:15-24`, `lhs_sampling_supp.R:14-23`, `lhs_sampling_cret.R:17-27` | **[Status]** Single code path; a single chunk is just the one-chunk case. |
| **F-13** | ~~Low~~ Info | **[Corrected]** The earlier claim that `ceil()` is not defined and errors was wrong. `ceil()` is a generic exported by **Hmisc**, and `ceil.default` returns `ceiling(x)`. Every driver attaches Hmisc (`lhs_driver.R:22`, `lhs_driver_cret.R:15`, `lhs_driver_supp.R:21`, `run_experiment.R:115`). It is a hidden dependency: `test/legacy_comparison/run_legacy.R` needs its `ceil <- ceiling` shim only because it does not load Hmisc. | `time_series_df.R:20` | n/a (Julia `ceil(Int, x)`). Update the shim comment in `run_legacy.R` and `legacy_meta.txt` ("not base R" is true, but the function comes from Hmisc). **[Update]** The `run_legacy.R` comment and the shim note it writes now name Hmisc (J-09). |
| **F-14** | Medium | Options refer to files that are not in the repo: `GEOCARB_input_arrays.csv` (`fSR_choice="PR2011"`), `GEOCARB_input_arrays_Lenton.csv` (`"LENTON"`), `GEOCARB_input_summaries_calib_PR2011.csv` (`param_choice="PR2011"`), and no file is wired up for `data_choice="PR2011"`. `model_setup.R` also only *prints* "ERROR: unknown fSR_choice" and carries on. | `parameterSetup.R:34-40`; `model_setup.R:17-28` | **[Status]** Config validation stops with an error early, naming the missing file (`config.jl:215-219`). Recover the files from the original GEOCARB repos if the options are kept. **[Update]** Unshipped `fsr_choice` and `param_choice` files are now reported when the configuration is loaded (J-28). |
| **F-15** | Low | `lhs.R:14` sets `filename.calibinput`, which `model_setup.R:51` then silently overwrites. (Harmless today because both resolve to `_all`.) **[Added]** The same happens in `lhs_cret.R:12`, `lhs_supp.R:11` and `cretaceous_experiment.R:61`. | | One config value. |
| **F-16** | Low | Coupling through global state: `rm(list=ls())`, per-user `setwd()` paths, about 40 globals passed implicitly through chains of `source()`, and drivers that `source()` scripts in loops. | all drivers/analysis | Functions with explicit arguments; config files. |
| **F-18** | Medium | **Seeds overridden.** `lhs_sampling_cret.R` calls `set.seed(2021)` in both branches, so the driver's `set.seed(1234*idx_experiment)` is ignored. In the main driver the 30 % ct extra runs depend on `file.copy` renames happening in the right order. **[Added]** `file.copy` defaults to `overwrite = FALSE`, so on a re-run stale `_seedNNN` files are silently kept. | `lhs_sampling_cret.R:20,35`; `lhs_driver.R:68-91` | Seeds live only in configs. ~~Each run writes to its own directory.~~ **[Status]** Seeds are config-only. Runs write to `<output_dir>/<tag>/` **without a timestamp**, so re-running a tag overwrites it (J-04). Both Cretaceous stage configs use `seed = 3702` (see F-29). **[Update]** `run_experiment.jl` now refuses to replace an existing `result.jld2` without `--force` (J-04). |
| **F-19** | Low | `windows$temp_sol` adds the hard-coded `7.4*time/570` (the *prior mean* of `Ws`) instead of each sample's `Ws`. `temp_sol_geog` uses the *centre* GEOG instead of the sampled one. Only affects plots. | `constraints.R:72-73` | **[Status]** Julia has `temperature(r; Ws=…, geog=…)` and a generic `shift(w, delta)` (`windows.jl:24`), but no dedicated per-sample window function. **[Update]** The function is now `surface_temperature(r; geog = …, remove_solar = …)` (J-15, J-32). |
| **F-20** | Low | **The temperature conventions are confusing.** The model returns `GCM·ln(RCO2) − Ws·t/570`. Sampling compares `temp + 15` to Mills windows. Hindcasts plot `temp + GEOG + 15`. The comment at `lhs.R:101` says `temp_save` does *not* include solar luminosity; the comment at `analysis_and_plots.R:141` says the output *already includes* it. Both mean the same thing (the term is subtracted) but read as contradictory. **[Added]** `constraints.R:75-76` says `windows$temp_sol` has the solar term "removed", yet line 72 *adds* it. | as listed | **[Status]** Implemented as `temperature(r::GeocarbResult; T0 = 15.0, geog = nothing, Ws = nothing)` (`result.jl:94`). `include_geog` is a keyword of `hindcast`, not of `temperature`. A docs page exists (`docs/src/temperature_conventions.md`). **[Update]** Renamed `surface_temperature(r; T0 = 15.0, geog = nothing, remove_solar = nothing)` (J-32). The docs now say consistently that `r.temp` *includes* the solar-luminosity term `−Ws·t/570`, and `remove_solar = p.Ws` removes it (J-15). `plot_model_vs_proxy` plots `temp + T0`, the quantity acceptance tested, and the new `accepted_temperature` returns it (J-13). |
| **F-21** | Medium | **The Cretaceous workflow needs manual edits.** It flips `use_cret_means` and re-runs. `cretaceous_experiment.R` loads `lhs_cret_param_ct_out50_cret.RData`, but `lhs_driver_cret.R` is configured for threshold 0.3 (which writes `…out30…`), so the driver must be edited between stages. **[Added]** `cretaceous_experiment.R` itself has to be run in two parts: it writes the CSV at `:48` but needs the stage-2 output at `:278`. | `lhs_driver_cret.R:45,48`; `cretaceous_experiment.R:34,278` | **[Status]** Two stage configs; `stage2.toml` sets `time_center_from = "results/cretaceous/ct_out50_cret/result.jld2"`, matching stage 1. **[Update]** It also sets `allow_uninformative_centers = true` (J-11, see F-02). |
| **F-23** | Low | `par_covar_save` is saved for every experiment and never read by any analysis script. **[Corrected]** It is ≈ 3.2 GB in RAM per 10 k samples and roughly 2 GB on disk after gzip. The legacy-comparison file `lhs_covar_ct_out100.RData` (208 MB) holds 1000 samples: 323 MB raw, about 0.64× compressed. | `lhs.R:98` etc. | **[Status]** Not stored by default; `sample_keys` (chunk, index) are stored. See the §3.2 correction on what can be regenerated. |
| **F-27** | **High** | **Cretaceous stage 2 reads its forcing centres with every column shifted by one** (found while porting). `cretaceous_experiment.R:48` writes `par_time_mean_cret.csv` with `write.csv`, which adds a row-name column. **[Added]** The matrix comes from `mat.or.vec` and has no column names. `lhs_cret.R:29` reads it back with `read.csv`, which turns the row-name column into an `X` column. `par_time_center` therefore has 13 columns, `X, V1…V12`, and the positional reordering `ind_expected_time = c(1,2,3,4,5,6,8,7,10,9,11,12)` (`parameterSetup.R:202-203`, applied at `run_geocarbF.R:46`) feeds `X = 1…58` to the model as `Sr`, the Sr means as `d13C`, and so on. **[Added]** The 12th column (fC means) is dropped. The names also no longer match the normalisation list in `lhs_sampling_cret.R`, so no normalisation is applied. | `cretaceous_experiment.R:48`; `lhs_cret.R:29` | Julia passes centres by name (`time_center_from` → `mean_time_forcings`). **[Added]** This is a deliberate **break from parity**: Julia stage 2 cannot reproduce the published stage-2 numbers. As shipped, the R stage 2 does not run at all (F-28). Check whether the published stage-2 results were affected. |
| **F-28** | **High** | **[Added]** **Cretaceous stage 2 crashes as shipped.** After `lhs_cret.R:29` replaces `par_time_center` with the `X, V1…V12` data frame, `lhs_cret.R:50` sources `constraints.R`, whose line 73 evaluates `par_time_center[,"GEOG"]`. That fails with "undefined columns selected" before any sampling. The published `lhs_cret_param_ct_out30_cret.RData` must therefore have been produced with a different `constraints.R` (line 73 may postdate the run) or a different CSV. | `lhs_cret.R:29, 50`; `constraints.R:73` | Ask the authors which code version produced the stage-2 results before comparing Julia with them. |
| **F-29** | Medium | **[Added]** **The two Cretaceous stages evaluate the same constant-parameter sample.** Both call `set.seed(2021)` then `randomLHS(1e7, 56)` (F-18), and both run on the centres (F-02). So stage 2 differs from stage 1 only through the centres and the threshold, despite the comment at `cretaceous_experiment.R:277` ("sampling the time series parameters…"). Under F-02 the stage-1 means are close to the prior centres, so in the intended (non-F-27) workflow stage 2 is close to a re-filter of stage 1 at a tighter threshold. | `lhs_sampling_cret.R:20, 35` | **[Status]** The Julia parity configs reproduce this (`seed = 3702` in both `stage1.toml` and `stage2.toml`, so the chunk streams are identical). Decide with the authors whether stage 2 should use a different seed. **[Update]** Decided by the authors on 2026-11-26: the two stages share the seed and the sampling settings, so stage 2 evaluates the same constant draws as stage 1. Recorded in `porting_notes.md` and tested. |
| **F-30** | Low | **[Added]** **Unseeded subsampling in the analysis.** `analysis_and_plots.R` never calls `set.seed`. The 30 % ct pool (three seeds, about 13,000 samples) is subsampled to 10,000 with `sample()` (`:83-87`), so the reported 30 % ct quantiles and hindcasts cannot be reproduced exactly. The same applies at `cretaceous_experiment.R:340`. | as listed | Julia's `subsample_indices` takes an explicit RNG (default `StableRNG(1)`). Document that published 30 % ct numbers are reproducible only up to subsampling noise. |
| **F-31** | Low | **[Added]** **A NaN temperature at the Cretaceous step stops R.** `if (any(temp < low) \| any(temp > high))` with a NaN gives `if (NA)`, which errors. Julia's `CretaceousWindowRule` treats NaN as a failure instead. This is a silent difference, reachable only if the model temperature at 90 Ma is NaN. | `lhs_sampling_cret.R:137-138` | Keep the Julia behaviour; document it. |

### 1.3 Analysis (R)

| ID | Sev. | Finding | Where | v1 action |
|---|---|---|---|---|
| **F-17** | Low | (a) `par_quantiles` gets *two* `deltaT2Xglac` rows, because the column is appended and then `+1` row is added, and its quantiles are first computed on the placeholder zeros. Line 92 fills only the first row; the second stays zero. (b) Hindcasts re-run the model for samples whose outputs `lhs.R` already saved (the supplemental and Cretaceous runs don't save outputs, so they *must* re-run). (c) The prior-vs-posterior table only handles some combinations of truncation and prints "ERROR" for the rest instead of failing. **[Added]** After the "ERROR", the `p05`/`p95` of the *previous* parameter are silently written into the table (`:511, 529, 531-532`). (d) **[Corrected]** Most results are printed rather than written to a file, but `som_parameters_table` is written to CSV (`:537`). | `analysis_and_plots.R:56-92, 103-145, 485-537` | Fixed in Julia (no effect on accepted samples). **[Status]** `numbers.toml` is written by `scripts/analysis_{main,cretaceous,supplemental}.jl`, not by `src/`. See J-01 for a divergence in the Cretaceous script. **[Update]** J-01 is fixed, and the analysis scripts read their inputs, `nsig` and `T0` from each result's stored configuration (`result_inputs`, J-14). |

### 1.4 Data and repository hygiene

| ID | Sev. | Finding | v1 action |
|---|---|---|---|
| **F-24** | Low | Mixed line endings: most `.R`/`.f90` files are CRLF, a few are LF. `ParkRoyer2011_Fig3_85varred.csv` uses **CR-only** (classic Mac) line endings, and `Mills_GR_2019_temp_co2.csv` and the Park & Royer CSV start with a UTF-8 **BOM**. **[Added]** In `legacy/`, git has normalised the `.R`/`.f90` files to LF. The Park & Royer CSV is still CR-only with a BOM, because eol normalisation does not convert CR-only files. | **[Status]** `.gitattributes` has `* text=auto eol=lf`, `*.csv text eol=lf`, binary rules for `.jld2/.dll/.so/.xlsx`, and `*.bat` as CRLF. The tolerant reader is `src/io/csv_utils.jl`, with tests in `test/io/test_csv.jl`. |
| **F-25** | Low | `install_packages.R` installs 18 packages, but only `lhs`, `CholWishart`, `MASS`, `abind` and `Hmisc` are used by the precalibration path. `adaptMCMC`, `ncdf4`, `sn`, `invgamma`, `DEoptim`, `gdata`, `Bolstad`, `sensitivity`, `coda`, `manipulate` and `float` are leftovers. `foreach`/`doParallel` are loaded but nothing is parallelised (no `%dopar%`). **[Added]** Hmisc is genuinely needed, for `ceil` (F-13) and for `minor.tick` in the plots. | Only port what is used. |
| **F-26** | Info | The proxy CSV contains skew-normal fits (`xi_co2`, `omega_co2`, `alpha_co2`) and `co2_low`, but the windows use only `co2` and `co2_high`, implicitly assuming errors symmetric in log10. This may be deliberate; it is worth stating in the docs, and it is an obvious extension point (§6). | Document. **[Status]** There is no `WindowRule` type; windows are plain functions (`co2_windows`, `temperature_windows`). The extension point is the `AcceptanceRule` hierarchy. |

### 1.5 An observation about the time-series prior

With a diagonal scale matrix, the inverse-Wishart → MvNormal construction gives time series that are **uncorrelated across time steps on average**: `Cov(x) = E[Σ] = diag(σ²)`. Each draw is the centre plus white noise whose overall scale is random (see §3.2). If the intent was *temporally smooth* perturbations (as in Royer et al., 2014, "reduced variance"), this prior doesn't deliver them; the ACF figure in `analysis_and_plots.R` shows only what survives the precalibration filter. This is a modelling choice, not a bug, but worth a sentence in the docs. Prior options with real autocorrelation (AR(1), Gaussian-process kernels) would be a natural extension.

**[Added] Two qualifications, and finding F-32.**

- **After normalisation, the series are not uncorrelated.** `fR, fL, fA, fAw_fA, fC` are divided by their *sampled* present-day value, and `GEOG` has its sampled present-day value subtracted. Every step of a series therefore shares a common random factor or offset, which induces positive correlation across time.
- **The degrees of freedom and scale are as described.** ν = n_time + 3 + ⌈2·max σ² / (1 − f)⌉ (`time_series_df.R:17-21`). The scale is (ν − n_time − 1)·diag(σ²) (`lhs_sampling.R:102`), so E[Σ] = diag(σ²).

| ID | Sev. | Finding | v1 action |
|---|---|---|---|
| **F-32** | Medium | **`f_var_red` does not reduce the variance.** Because E[Σ] = diag(σ²) for every ν, Var(x_t) = σ_t² whatever the factor f. Equivalently, the multivariate t with k = ν − p + 1 degrees of freedom and scale Ψ/k has variance Ψ/(ν − p − 1) = diag(σ²). The factor f only changes ν, and so how heavy the tails of the random overall scale are. In `test/sampling/test_time_series_sampler.jl` the dof come out as ν = 62 (k = 5) for seven forcings, up to ν = 193 for Sr. Because ν also depends on the units of each forcing (through max σ²), forcings get very different tail weights. The R comment "give variances in line with the reduced variances of Royer et al. (2014)" (`time_series_df.R`) and the Julia docstring of `read_variance_reduction` ("so that sampled variances match the reduced-variance experiments") are both inaccurate. | Fix the Julia docstring now. Ask the authors what reduction was intended. If the intent was variance (1 − f)·σ², the scale should be (1 − f)·(ν − p − 1)·diag(σ²); that would be a model change for 2.0. **[Update]** The authors confirmed the intent on 2026-11-26: variances in line with the reduced-variance experiments of Royer et al. (2014). The `read_variance_reduction` docstring now states that the sampled variance is unchanged (J-09), and `porting_notes.md` records it as a known issue, with a 20 000-draw check per forcing. The code still reproduces R; whether and how to implement the reduction is open. |

---

## 2. Recommended Julia frameworks and packages

Principle: keep the **core** dependency set small and stable. Heavier tools (plotting, MCMC, R interop) go in package extensions, `test/`-only dependencies, or separate script environments.

### 2.1 Core runtime dependencies

| Need | Package | Why this one | Replaces (R) |
|---|---|---|---|
| Distributions, truncation, quantiles | **Distributions.jl** (+ PDMats.jl transitively) | `truncated(Normal(...), lo, hi)`, `LogNormal`, `InverseWishart`, `MvNormal`, `MvTDist`, `Chisq`; mature and widely used | `stats`, `MASS::mvrnorm`, `CholWishart` |
| Reproducible RNG | **StableRNGs.jl** | Stream guaranteed stable across Julia versions (the default `Xoshiro` stream is not) | `set.seed` |
| Statistics | **Statistics** (stdlib), **StatsBase.jl** | `quantile`, `corspearman`, `autocor`, weights, ecdf | `stats`, `Hmisc` |
| Linear algebra | **LinearAlgebra** (stdlib) | Cholesky for the IW sampler | |
| Config files | **TOML** (stdlib) | No dependency; human-editable; easy to diff | CONFIG blocks, driver scripts |
| Tabular I/O | **CSV.jl** + **DataFrames.jl** | Robust CSV parsing (BOM, missing values); DataFrames for the analysis tables. The model core sees only typed structs, never DataFrames. | `read.csv`, `write.csv` |
| Result storage | **JLD2.jl** | Native Julia arrays and structs, HDF5-based, compressed, fast | `save`/`load` `.RData` |
| Logging and progress | **Logging** (stdlib), **ProgressMeter.jl** | `@info`/`@warn` with levels; progress over chunks | `print` |
| KDEs | **KernelDensity.jl** | Default bandwidth = Silverman's rule (same formula as R `bw.nrd0`) | `density()` |

Optional core additions: **Arrow.jl** for language-neutral columnar summaries that R (`arrow`) and Python read directly. Use it if collaborators stay in R. **OhMyThreads.jl** for tidier task-based threading (`tmap`, `tforeach`) than raw `Threads.@spawn`.

**[Status]** The actual `[deps]` are Dates, Distributions, JLD2, LinearAlgebra, Printf, Random, StableRNGs, Statistics, StatsBase, TOML and **TimerOutputs**. TimerOutputs supplies the `@timeit_debug` stage timings in `run.jl`. Differences from the table:

- **Tabular I/O:** there is no CSV.jl or DataFrames.jl. A small in-package reader/writer (`src/io/csv_utils.jl`) handles BOM and CR-only files and returns typed structs. That keeps the core lighter; the cost is maintaining your own parser.
- **KDE:** there is no KernelDensity.jl. `src/analysis/kde.jl` implements `bw_nrd0` and a Gaussian KDE matching R `density()`.
- **Progress:** there is no ProgressMeter.jl; progress is reported with `@info` per batch.
- **Not used:** Arrow.jl and OhMyThreads.jl. Threading uses `Threads.@spawn` per chunk batch.
- **[Update]** PR #16 added the **SHA** standard library, for the checkpoint manifest (J-03) and the manifest hash in provenance (J-05).

### 2.2 Plotting (package extension)

| Package | Notes |
|---|---|
| **CairoMakie.jl** (Makie ecosystem) | Publication-quality vector PDF/SVG, fine layout control (`GridLayout`), LaTeX labels via `L"..."`. Loaded via `[weakdeps]`/`[extensions]` in `Project.toml`, so `using GeocarbPrecalibration` stays fast and plotting-free. `GLMakie` gives interactive exploration with the same code. |
| Alternative: **Plots.jl** | Simpler and familiar, but less layout control for multi-panel manuscript figures. Makie is the better long-term choice. |

**[Status]** Implemented as described, except that the weak dependency is **`Makie`** itself (`ext/GeocarbMakieExt.jl`, with stubs in `src/plotting.jl`). Users load a backend (CairoMakie or GLMakie) themselves.

### 2.3 Testing and quality

| Package | Use |
|---|---|
| **Test** (stdlib) | Test sets; a `GROUP` env var selects layers (unit/regression/statistical/workflow/quality). |
| **StableRNGs.jl** | Deterministic statistical tests. |
| **HypothesisTests.jl** | KS / Anderson–Darling tests for sampler correctness (test-only dependency). |
| **Aqua.jl** | Ambiguities, piracy, stale dependencies, compat bounds, unbound type parameters. |
| **JET.jl** | Static detection of type instabilities and errors in `src/model` (keeps the hot loop fast). |
| **BenchmarkTools.jl** | `benchmark/benchmarks.jl`. Optionally **AirspeedVelocity.jl** or **PkgBenchmark.jl** for regression tracking in PRs. |
| **RData.jl** | Read the legacy `.RData` outputs, so the Julia analysis can be validated against the published ensembles before any Julia run exists. |
| **RCall.jl** (optional, fixtures only) | Drive the legacy R scripts from Julia when generating R-side fixtures. Keep it out of the package's dependencies: put it in a separate `test/fixtures/Project.toml` environment. |
| **TestItemRunner.jl** / **ReTestItems.jl** (optional) | `@testitem` blocks runnable individually from VS Code; parallel test runs. |

**[Status]** Differences from the table:

- **Test groups:** the groups are `unit`, `io`, `sampling`, `constraints`, `workflow`, `regression`, `quality`, `doctests` and `legacy`. The default `all` excludes `legacy`. There is no `statistical` group; the KS tests live under `sampling`. `ARGS[1]` (`Pkg.test(test_args=[…])`) can be used instead of `GROUP`.
- **Test-only dependencies:** Aqua, Documenter, ForwardDiff (the AD test), HypothesisTests, Libdl and Test.
- **JET:** not a test dependency. `test/jet.jl` is a manual script, and `Weekly.yml` runs JET as an advisory job. That is reasonable, since JET releases are tied to Julia versions.
- **R interop:** neither RData.jl nor RCall.jl is used. `test/legacy_comparison/` runs R as a subprocess (`run_legacy.R` exports CSVs) and calls the compiled Fortran through `Libdl` (`fortran_ffi.jl`).
- **Benchmarks:** `benchmark/benchmarks.jl` expects a globally installed BenchmarkTools. A separate R-versus-Julia timing harness lives in `benchmark/timing/`, with its own environment. AirspeedVelocity, PkgBenchmark and TestItemRunner are not used.

### 2.4 Documentation

**Documenter.jl** (site, doctests, `@autodocs`), **DocumenterCitations.jl** (a BibTeX bibliography for Berner, Park & Royer, Royer, Mills, Wong et al.; better than citations hand-typed in comments), and **Literate.jl** (tutorials written as runnable `.jl` files that become docs pages and are executed in CI, so they can't go stale).

**[Status]** Documenter is used, with docstring doctests run in `Docs.yml` and in the `doctests` test group. DocumenterCitations is **not** used; `paper/paper.bib` exists only for the JOSS paper and could be reused. The tutorial is a notebook tour (`notebooks/tour.jl` → `docs/src/generated/notebook_tour.md`). `docs/make.jl` fails the build if the generated page is stale (stamp file). Whether Literate.jl drives that conversion was not confirmed **[Unverified]**.

### 2.5 Developer tooling

**PkgTemplates.jl** (scaffold with CI, docs and licence), **Revise.jl** (edit and reload without restarting), **JuliaFormatter.jl** with **BlueStyle** (`.JuliaFormatter.toml`; **Runic.jl** is a newer, no-config alternative), **PrecompileTools.jl** (a `@compile_workload` that runs one model step and one tiny precalibration, to reduce first-run latency), **CompatHelper** and **TagBot** GitHub Actions, and `julia-actions/*` for CI.

**[Status]**

- **Formatting:** JuliaFormatter with `style = "blue"` and `margin = 120`, pinned in `tools/format/` and checked by `Format.yml`.
- **Pre-commit hooks:** `Lint.yml` runs them via `prek`.
- **Not used:** PrecompileTools. Without a `@compile_workload`, first-run latency is unmitigated.
- **No CompatHelper or TagBot workflows.** Dependency updates come from Dependabot (`.github/dependabot.yml`), and releases from `Release.yml`. Check whether that config covers Julia `[compat]` entries or only GitHub Actions; if only Actions, add CompatHelper **[Unverified]**.

### 2.6 Parallel and HPC

- **Threads** first: one process, all cores, shared read-only inputs. The design is deterministic regardless of thread count (plan §5.4).
- **Distributed** with **SlurmClusterManager.jl** (or ClusterManagers.jl for PBS) for multi-node runs. The original repository's `.gitignore` has `*.pbs.o*`, so a PBS cluster was used **[Unverified]**; the entry is not in the `GEOCARB_juliaed` `.gitignore`. Chunks are an embarrassingly parallel unit, so the same `run_chunk` function works for threads and processes.
- **Comonicon.jl** (or **ArgParse.jl**) for a proper CLI with `--help`, usable from cluster job scripts.

**[Status]**

- **Threads:** implemented. Chunks run in batches of `max_parallel` tasks and are consumed in chunk order. Thread-count independence is tested, and CI has a `threads = 4` job.
- **Distributed / Slurm:** not implemented.
- **CLI:** the CLI is a hand-written `scripts/run_experiment.jl` with `--only KEY=VALUE`, `--dry-run`, `--checkpoint` and `--quiet`. `docs/src/experiments.md` describes splitting an experiment across nodes manually. Checkpoints have a safety gap; see J-03. **[Update]** Closed: a checkpoint directory carries `checkpoint_manifest.toml`, and a resume with a different configuration or different input files is refused (J-03).

### 2.7 Considered but not recommended for the core

| Package | Why not (now) |
|---|---|
| DifferentialEquations.jl | GEOCARB is an explicit discrete-time box model with a fixed Dt of 10 Myr; recasting it as an ODE would change the science. Revisit only for a continuous-time reformulation. |
| Unitful.jl | Units in the hot loop add complexity and compile time. Document units in docstrings and `names.jl` instead; use Unitful at I/O boundaries if wanted. |
| DrWatson.jl | Good scientific-project conventions (`savename`, `produce_or_load`), but the plan's config, run-directory and provenance design covers the same ground with fewer dependencies. A reasonable choice if the team prefers its conventions. **[Added]** Given J-03 and J-04, DrWatson's `produce_or_load` (which keys results on parameters) would close both gaps. Reconsider. **[Update]** Both gaps were closed in the package instead: a checkpoint manifest (J-03) and `--force` (J-04). |
| ComponentArrays.jl | Nice flat↔named views. A hand-written `ConstantParams` struct gives per-field docstrings and stricter validation. Consider it later for AD/MCMC work. |
| LatinHypercubeSampling.jl / QuasiMonteCarlo.jl | Random LHS is 5 lines and must take an injected RNG. LatinHypercubeSampling.jl's optimised designs are too slow at millions of points. QuasiMonteCarlo.jl is a good source of Sobol designs (§6). |

---

## 3. Performance, memory and reproducibility improvements

### 3.1 Model speed

The Fortran is called once per sample through `.Fortran`, with R-level reordering (`Matrix_12[, ind_expected_time]`) and `cbind` on every call, and it was compiled without `-O3` (F-22). In Julia, a type-stable, allocation-free `run_geocarb!` should take microseconds per run, which makes the model a negligible share of total cost. Verify with BenchmarkTools and keep a JET test on the hot loop.

**[Status]** `run_geocarb!` is in-place (`src/model/geocarb.jl`), and `test/jet.jl` runs `@report_opt` on it. **[Added]** A timing harness exists (`benchmark/timing/`, described in `docs/src/performance.md`). Quote its measured per-run time here instead of "should take microseconds". With Float32 or BigFloat inputs the solver is not type-stable (J-08). **[Update]** The supported number types are now documented (J-08), and sampler workspaces and preallocated assembly make the engine about 19 % faster per sample, with identical results (J-31).

### 3.2 Time-series sampler: an exact O(p) shortcut (large speed-up, no change in distribution)

Currently, for each sample and each of the 12 forcings: draw Σ ~ IW(ν, Ψ) with Ψ = (ν−p−1)·diag(σ²) and p = 58, then x ~ N(μ, Σ). That costs O(p³) per draw (Bartlett factor, inversion, Cholesky), plus 27 KB of covariance per forcing per sample.

It is a standard result that integrating out Σ gives a **multivariate t**:

  x ~ t_{k}(μ, Ψ/k),  with k = ν − p + 1.

Because Ψ is diagonal, this reduces to

  x = μ + σ ⊙ z · √((ν − p − 1) / u),  z ~ N(0, I_p),  u ~ χ²_k.

That costs O(p) per draw, with one χ² draw and 58 normals, and stores nothing. The normalisation step afterwards (divide by or subtract the present value) is unchanged. Because the covariance draws are never used downstream (F-23), the accepted samples are **identically distributed** under both samplers (in distribution; individual draws differ, because the random streams differ).

Recommendation: implement `MultivariateTSampler <: TimeSeriesSampler` next to the faithful `InverseWishartSampler`. Add a statistical test that the two agree: two-sample KS on per-step marginals, on the scale statistic, and on the ACF quantiles. After review, make the t-sampler the default.

**[Corrected]** The original text said a covariance draw could be "regenerated from the stored `(seed, chunk, index)` keys using the faithful sampler". That holds only for samples that were drawn **with the faithful sampler**. For a sample drawn with the t-sampler, no covariance draw exists, and running the IW sampler on the same key gives a *different* x. The most one can do is draw Σ from its conditional distribution, Σ | x_raw ~ IW(ν + 1, Ψ + (x_raw − μ)(x_raw − μ)ᵀ). That needs the *un-normalised* series, which is not stored. If covariances might be needed, run with `time_sampler = "inverse_wishart"` and `save_covariances = true`.

**[Status]**

- **Implemented:** both samplers exist (`src/sampling/time_series_sampler.jl`). The IW sampler draws Σ by Bartlett decomposition without forming it, and the t-sampler implements exactly the formula above (k = ν − p + 1, scale √((ν − p − 1)/u)).
- **Maths:** the shortcut and the code agree with the Distributions.jl `InverseWishart(ν, Ψ)` convention (mean Ψ/(ν − p − 1)).
- **Default:** still **`:inverse_wishart`** (`config.jl:57`). `save_covariances` requires it.
- **Tests:** `test/sampling/test_time_series_sampler.jl` has two-sample KS tests on per-step marginals. Tests on the scale statistic and ACF quantiles were not found **[Unverified]**.
- **Before flipping the default:** add the scale-statistic test. The heavy tails at k = 5 (F-32) are exactly where a subtle sampler error would show. Then record a quantified acceptance-rate comparison in the CHANGELOG.

### 3.3 Constant-parameter design: chunked LHS

The R code builds a single 20 M-row LHS (≈ 9 GB, F-11) and then evaluates it chunk by chunk, stopping once 10 000 samples are accepted, typically after a small fraction of the rows. The first *k* ≪ *n* rows of a random LHS are *not* stratified among themselves (each column's strata are a random permutation), so in practice the evaluated set is close to i.i.d. uniform. **An independent LHS per chunk** gives true stratification inside every chunk, bounded memory and trivial parallelism. It is at least as good statistically. Keep `GlobalLHS` for exact parity runs. A further option is scrambled Sobol sequences (QuasiMonteCarlo.jl), which give better space-filling than LHS for the 56-dimensional constant space.

**[Status]** Implemented: `ChunkedLHS` (default; config `constant_design = "chunked_lhs"`) and `GlobalLHS` (`"global_lhs"`, warns above 2 GiB). The global design draws from the stream of chunk 0. Note that "exact parity" with `GlobalLHS` means the same *design*, not the same numbers, because R's and Julia's RNG streams differ. Sobol is not implemented.

### 3.4 Storage

| What | R today | Proposed | **[Status]** |
|---|---|---|---|
| Accepted constants | `.RData` matrix | JLD2 matrix + CSV/Arrow table with named columns | JLD2 + `constants.csv` (no Arrow) |
| Accepted time series | 58 × n × 12 array | JLD2 array with names in metadata | Implemented |
| Covariances | 58 × 58 × n × 12 (≈ 3.2 GB) | Not stored; regeneration keys stored | Not stored by default; `sample_keys` stored (see §3.2 correction) |
| Model outputs | main experiments only | All experiments: co2, o2, temp, **status** | Implemented |
| Run metadata | `run_info_*.txt` (main entry point only) | Embedded provenance: config text, git SHA, package/Julia versions, Manifest hash, threads, timings | Partly: package version, Julia version, git commit (`"unknown"` without `.git`), threads, chunks consumed, config summary, `provenance.toml`. **No Manifest hash.** It was not confirmed whether the per-stage timings are saved. **[Update]** The active project, the manifest SHA-256 and the dependency versions are now recorded (`environment_provenance`, J-05). |

Each run writes into its own directory, e.g. `results/<experiment>/<tag>__<timestamp>/`. That removes the `file.copy` renames and the risk of overwriting (F-18).

**[Status — differs]** Runs write to `<output_dir>/<tag>/`, with no timestamp (`scripts/run_experiment.jl:83`). The `file.copy` renames are gone, but the overwrite risk remains (J-04). The fixed path is also what lets `stage2.toml` refer to stage 1. Adding timestamps therefore needs a "latest" link or a lookup by tag to keep `time_center_from` working. **[Update]** The overwrite risk is closed: `run_experiment.jl` refuses to replace existing results without `--force` (J-04). Directories are still not timestamped.

### 3.5 Reproducibility

- `StableRNG` streams derived from `(seed, chunk)`, so results are independent of thread or process count (tested). **[Status]** The seed is `UInt64(seed) * 0x9e3779b97f4a7c15 + chunk`. A negative seed would throw an `InexactError`; validate `seed ≥ 0` in the config **[Added]**. **[Update]** The configuration check already rejects a negative seed ("seed must be ≥ 0"), and `test/workflow/test_config.jl` tests it (J-10).
- The package keeps `Project.toml` with `[compat]` bounds and no committed Manifest, as is usual for packages. A separate `reproduce/Project.toml` **with a committed `Manifest.toml`** pins the exact environment used for the paper runs. **[Status]** Not implemented: there is no `reproduce/`, and `.gitignore` excludes **every** Manifest (root, `docs/`, `benchmark/timing/`, `notebooks/`). No exact environment is recorded anywhere, and provenance has no Manifest hash either (J-05). **[Update]** `reproduce/` now exists, with a `Project.toml` and instructions in `reproduce/README.md`. Its `Manifest.toml` is **not committed yet**: it has to be created on the machine, and with the Julia version, that runs the paper's experiments. Every result records the manifest SHA-256 of its active project, so it can be checked against that manifest (J-05).
- Fixtures and the `r-fortran-final` git tag preserve the reference implementation for future audits. **[Status]** There is no such tag. The reference code lives in `legacy/` as the test oracle "until parity is signed off" (`porting_notes.md`). Tag it before `legacy/` is ever removed.
- Optionally, archive the release on Zenodo (via the GitHub integration) to get a DOI, and add `CITATION.cff`. **[Status]** `CITATION.cff` exists and is validated by `Metadata.yml`, and `Release.yml` handles tagged releases. Placeholders remain: the first author is `TODO TODO`, `repository-code` points to `github.com/OWNER/…`, and the Zenodo DOI is commented out. **[Update]** The authors and `repository-code` are filled in, and the URL now uses the repository's current name (`TrevorLax/GEOCARBSULF.jl`; the old name `TrevorLax/GEOCARBSULF` only redirects). Affiliations and ORCIDs are `TODO` comments, and the Zenodo DOI is still commented out.

### 3.6 Analysis efficiency

Reuse saved model outputs instead of re-running hindcasts (F-17b). Compute quantiles with `quantile!` over views of preallocated arrays rather than nested loops of `quantile`. Run the correlation screens with `corspearman` on matrices in one call instead of loops.

**[Status]** Hindcasts reuse saved outputs when `options = nothing` (`src/analysis/hindcast.jl`). That has a consequence for `run_on_time_centers` results (J-02). **[Update]** Fixed: for those results `hindcast` uses the centre forcings passed as `center`, or raises an error (J-02). The use of `quantile!` and `corspearman` was not checked **[Unverified]**.

---

## 4. Architecture for long-term extensibility

1. **A model abstraction for the engine.** Let the precalibration engine depend only on an interface:

   ```julia
   abstract type AbstractCarbonModel end
   struct GEOCARBSULFvolc <: AbstractCarbonModel; options::ModelOptions; end
   simulate!(out, model::AbstractCarbonModel, params, forcings)
   parameter_names(model), forcing_names(model), output_names(model)
   ```

   GEOCARB III, COPSE or a modified GEOCARB variant can then reuse samplers, windows, acceptance rules, storage and analysis unchanged. The supplemental experiments become options of one model rather than a second copy of it.

   **[Status]** The supplemental experiments are options of one model (`ModelOptions`), but there is **no** `AbstractCarbonModel` or `simulate!`. The engine calls `run_geocarb!(out, p, forcings; options = cfg.model)` directly. Deferred under decision D8 (single package).

2. **Names as the single source of truth.** `src/parameters/names.jl` holds each name, description, unit, Fortran position and citation. Struct definitions, CSV validation, docs tables and output column names are all generated from or checked against it. Adding a parameter then touches one list, one CSV row, one equation and one test.

   **[Status — partly]** `names.jl` holds `CONSTANT_PARAMETER_NAMES` (56) and `TIME_FORCING_NAMES` (12) in Fortran order. Descriptions, units and citations are not stored there. `CONTRIBUTING.md` documents adding a parameter or forcing.

3. **Composable rules.** Acceptance rules (`OutboundRule`, `CretaceousWindowRule`, `AllOf`, `AnyOf`) and window builders (`LogSymmetricWindow`, and later `SkewNormalWindow`) are small types with a single method each. New experiments become configuration, not code.

   **[Status — partly]** `AcceptanceRule`, `OutboundRule`, `CretaceousWindowRule`, `AllOf` and `build_rule` exist, each with a single `accepts(rule, result, ctx)` method. `AnyOf` and `LogSymmetricWindow` do not exist; windows are plain functions.

4. **Separate pure computation from effects.** The model, samplers and analysis are pure functions that return values. Only `scripts/` and `io/outputs.jl` touch the filesystem. This keeps everything unit-testable and makes notebooks and Pluto.jl exploration easy.

   **[Status — partly]** The engine also writes and reads checkpoints itself (`precalibration/run.jl`), and the input readers live in `src/io/`.

5. **Split the package when it pays off.** Once a second project wants just the model, move `src/model` and `src/parameters` into `GEOCARBSULFvolc.jl` and have `GeocarbPrecalibration.jl` depend on it. The plan's internal boundaries make this mostly a file move.

6. **AD-readiness.** Parametric `T` everywhere, no `Float64` hard-coding in the model, and `nanpow`/`nanlog` written generically. `ForwardDiff.gradient` through `run_geocarb` should then work out of the box, which enables HMC/NUTS calibration (§6) and gradient-based sensitivity analysis. Note that the damped Newton solve with a step-size stopping rule makes derivatives only approximately consistent. For AD work, consider an implicit-function-theorem derivative of the converged root, or a tighter tolerance.

   **[Status / Corrected]**
   - **Parametric types:** the model structs are parametric (`ConstantParams{T}`, `TimeForcings{T}`, `GeocarbResult{T}`), and `nanpow`/`nanlog` are generic.
   - **What is tested:** one `ForwardDiff.derivative` test exists, on `temp` with respect to `deltaT2X`. `ForwardDiff.gradient` over all 56 constants is untested. **[Update]** Derivatives through the whole run, including the CO2 solve, are now tested against finite differences, and a `ForwardDiff.gradient` of CO2 at one step over all constants is tested (J-08).
   - **Float64 is still hard-coded** in `ResolvedConstants`, `ModelOptions`, `age::Vector{Float64}` and the constants in `constants.jl`. That is harmless for ForwardDiff Duals, because Float64 constants promote. It means Float32 or BigFloat inputs are computed with Float64 constants, and `solve_rco2` is type-unstable for them (J-08). **[Update]** Documented rather than changed: the `ModelOptions` docstring says the model is written for `Float64` and Float64-based dual numbers, that `Float32` inputs are promoted inside the CO2 solve, and that `BigFloat` runs use constants of only `Float64` precision (J-08).
   - **Gradients only on converged runs:** failed steps return a constant `Inf`, and pass/fail and iteration counts are discontinuous. Gradients are meaningful only on runs where every step converged; say so in the docs.

---

## 5. Engineering practices

- **CI (GitHub Actions):**
  - test matrix of {Linux, macOS, Windows} × {Julia 1.10 LTS, latest stable}, plus a `JULIA_NUM_THREADS=4` job;
  - docs build and deploy (Documenter → gh-pages);
  - formatting check;
  - Aqua/JET job;
  - coverage to Codecov;
  - optional benchmark-regression comment on PRs.

  **[Status]** `CI.yml` implements the matrix, the threads-4 job, an allowed-to-fail `pre` job, Codecov, an aggregate "CI result" job, and actions pinned by SHA. Docs build and deploy is `Docs.yml`. Aqua runs in the `quality` test group, and JET is advisory in `Weekly.yml`. There is no benchmark comment. Workflows not in the original plan:

  | Workflow | Purpose |
  |---|---|
  | `Legacy.yml` | R + gfortran parity comparison |
  | `Weekly.yml` | latest dependencies, legacy run, link check, JET |
  | `Changes.yml` | CHANGELOG and AI-usage checks |
  | `Metadata.yml` | `CITATION.cff` validation |
  | `Notebook.yml`, `PublishNotebook.yml` | notebook tour |
  | `Paper.yml` | JOSS paper |
  | `Release.yml` | tagged releases |
  | `Lint.yml` | pre-commit hooks |
- **Style:** BlueStyle via JuliaFormatter; `snake_case` functions, `CamelCase` types; physics variable names kept as in Berner/Fortran (`Fwsi_0`, `dlsy`) for traceability to the literature, each with a docstring.
- **Error handling:** throw `ArgumentError`/custom exceptions at input boundaries with actionable messages. Inside the model, never throw: return `StepStatus`. Never `print("ERROR")` and continue (the pattern in `model_setup.R:27`, `lhs_sampling.R:67`, analysis scripts). **[Status]** Implemented.
- **Versioning:** SemVer. 1.x keeps parity defaults; science-changing fixes become defaults only in a major version, each with a CHANGELOG entry and a quantified impact note. **[Status]** The package is at **0.1.0**, and SemVer is not stated in `CHANGELOG.md` or `CONTRIBUTING.md`. Under SemVer, 0.x releases may break anything. To make the rule above enforceable, either state the policy for 0.x ("science-changing defaults only in a minor-version bump, with an impact note") or release 1.0 when parity is signed off.
- **Licence:** the original is GPL-3.0-or-later, and a translation is a derivative work, so the Julia package must be GPL-3.0-or-later and keep the original copyright notices (Tony Wong, Ying Cui). Add `CITATION.cff` pointing to Wong et al. (2021) and to the software. **[Status]** `LICENSE` (copied from the original, decision D9), `CITATION.cff` (`license: GPL-3.0-or-later`) and the README credit are present. `Project.toml` has no `license` field; it is optional, but helps tooling.
- **Repo hygiene:** `.gitattributes` for line endings (F-24); `.gitignore` for `results/` and `*.jld2`; data files ≤ a few MB in-repo (current `input_data` is about 0.5 MB). Use Julia Artifacts only if large datasets are added later. **[Status]** Done. Note that `.gitignore` also excludes `/test/legacy_comparison/output/` and all Manifests (J-05).
- **Contributor docs:** how to regenerate fixtures, how to add a parameter, forcing or experiment, how to run on a cluster. **[Status]** `CONTRIBUTING.md` covers fixtures, parameters, forcings, model variants, Git hooks and AI-assisted contributions. There is **no cluster section**.

---

## 6. Future scientific extensions enabled by the new design

| Extension | Packages | Notes |
|---|---|---|
| Full Bayesian calibration (the repo's Fortran header still says "MCMC calibration") | **Turing.jl** (NUTS/HMC with ForwardDiff), **AdvancedMH.jl**, **AffineInvariantMCMC.jl**, **MCMCChains.jl** (diagnostics, replaces `coda`) | Requires a likelihood, e.g. from the skew-normal fits already in the proxy CSV (F-26). **[Added]** Gradient-based samplers need the AD caveats of §4.6 resolved first (discontinuities at failed steps). |
| Approximate Bayesian computation | **GpABC.jl** or a small custom ABC-SMC on top of the acceptance-rule interface | The precalibration is already rejection ABC with a %-outbound distance, so ABC-SMC is a natural step up. |
| Global sensitivity analysis (replacing the unused R `sensitivity`) | **GlobalSensitivity.jl** (Sobol, Morris, eFAST), **QuasiMonteCarlo.jl** | Run directly on `run_geocarb`; cheap because of the model speed. |
| Emulators/surrogates for expensive variants | **Surrogates.jl**, **AbstractGPs.jl** | Useful if a slower model is plugged into the `AbstractCarbonModel` interface (not yet implemented, §4.1). |
| Robust CO2 root finding | **Roots.jl** (bracketing ITP/Brent on log RCO2) | Opt-in alternative to the damped Newton. Compare acceptance rates and posteriors with the parity solver. |
| Better proxy windows | custom `SkewNormalWindow` using `xi/omega/alpha` | Uses information already in the data file. |
| Temporally correlated forcing priors | AR(1) or GP priors via the `TimeSeriesSampler` interface | Addresses §1.5 if smooth perturbations are intended. **[Added]** Decide together with F-32 what "variance reduction" should mean. |
| Variable time step / finer grid | `ModelOptions.dt` + validation already in place | Requires reviewing the time-step assumptions in the equations. **[Added]** Also requires a tolerance in the `dt` check (J-06) and removing the hard-coded 570 Ma gates (F-07). **[Update]** The `dt` check is now tolerant (J-06). Grids must still start at 570 Ma and end at 0 Ma (J-20). |

---

## 7. Findings in the Julia port (new in this revision)

These are issues in `GEOCARB_juliaed` itself, validated against the source. **[Update]** All of them, and J-11 to J-32 from a second review (§7.1), were addressed by PR #16; the last column gives the state on `main`. A separate review of `src/model`, the supplemental options, the samplers, the constraints, the engine and the CSV readers found **no high-severity bugs**: equations, branch boundaries, solver damping and stopping, order of updates, failure checks, single-precision literals, normalisation and RNG handling all match the legacy code or the design.

| ID | Sev. | Finding | Where | Suggested fix | **[Update]** Status |
|---|---|---|---|---|---|
| **J-01** | Medium | **The Cretaceous analysis uses a smaller control ensemble than R.** `scripts/analysis_cretaceous.jl` uses only `main/ct_out30/result.jld2` as the control. R builds the control from all three 30 % ct runs, seeds 13574, 2020 and 11, about 13,000 samples (`cretaceous_experiment.R:270-275`). `ct_out30` alone is the run that hits the `n_sample` cap with about 4,400 accepted, which is why `ct_out30_extra_seeds.toml` exists. The control ΔT2x quantiles and the Spearman screen therefore use about a third of the intended ensemble. R's stage-1 comparison also uses a 50 % ct control (`cretaceous_experiment.R:30`), which the Julia script lacks. | `scripts/analysis_cretaceous.jl:19` | Merge the extra seeds as `scripts/analysis_main.jl:31-36` already does (`merge_results`). Add a `ct_out50` control entry for the stage-1 comparison. | **Fixed.** `scripts/analysis_cretaceous.jl` merges the three 30 % control seeds (`ct_out30`, `ct_out30_seed11`, `ct_out30_seed2020`) with `merge_results`, and adds a `ct_out50` control for stage 1. |
| **J-02** | Low | **`hindcast` is inconsistent for `run_on_time_centers` results.** With `options = nothing` it reuses the saved outputs, which were computed on the forcing *centres*, but `include_geog = true` adds each sample's *sampled* GEOG series. With a `ModelOptions` it re-runs on the *sampled* forcings, which did not drive acceptance. Both are wrong for the Cretaceous results, and `plot_model_vs_proxy` inherits the problem. | `src/analysis/hindcast.jl:34, 39` | When the result's config has `run_on_time_centers = true`, use the centre forcings and centre GEOG, or throw an informative error. | **Fixed.** For `run_on_time_centers` results, `hindcast` needs the centre forcings as `center` (for example `prepare_precalibration(cfg).center`) and uses them and the centre GEOG; without them it raises an `ArgumentError`. Passing `center` for any other result is also an error. |
| **J-03** | Medium | **Checkpoints are reused without checking which run produced them.** `_compute_or_load_chunk` loads `chunk_NNNNNN.jld2` whenever the file exists. Changing the seed, the sampler, the model options, the priors, the data files or `n_per_chunk` while keeping the same tag silently mixes chunks from different configurations. A changed `n_per_chunk` also changes chunk sizes. | `src/precalibration/run.jl:217-225` | Store a hash of the resolved config (plus input-file hashes and the package version) in each chunk file and in the checkpoint directory. Refuse to reuse on mismatch. Write chunk files atomically (temp file + rename). | **Fixed.** Raised to High in the second review. A checkpoint directory carries `checkpoint_manifest.toml`: the configuration (without labels such as the tag), SHA-256 hashes of the input files (compared by content, so a moved project can resume) and the package version, and every chunk stores the same fingerprint. A mismatch, or a directory written before manifests existed, is refused. Chunk files are written to a temporary file and renamed. |
| **J-04** | Low | **Re-running a tag overwrites the previous results.** The output directory is `<output_dir>/<tag>/` with no timestamp or guard, contrary to the original §3.4/F-18 plan. | `scripts/run_experiment.jl:83` | Refuse to overwrite without `--force`, or add timestamped directories plus a `latest` link that `time_center_from` can follow. | **Fixed.** `run_experiment.jl` refuses to replace an existing `<output_dir>/<tag>/result.jld2` without `--force`. Directories are not timestamped, so `time_center_from` keeps working. |
| **J-05** | Medium | **No pinned environment is recorded for result runs.** Every `Manifest.toml` is git-ignored, there is no `reproduce/` environment, and provenance has no Manifest hash. Published numbers can therefore not be tied to exact dependency versions. Distributions.jl and StatsBase can change numerical results between versions, and StableRNGs only fixes the RNG stream. | `.gitignore`; `run.jl:324-330` | Commit `reproduce/Project.toml` + `Manifest.toml` for paper runs. Record `Base.active_project()`, a Manifest SHA-256, and `Pkg.dependencies()` versions in provenance. | **Fixed in the code; the manifest is still to be created.** Results record the active project, the manifest SHA-256 and the dependency versions (`environment_provenance`). `reproduce/` holds a `Project.toml` and instructions; its `Manifest.toml` must be created on the machine that runs the paper's experiments. |
| **J-06** | Low | **The `dt` check uses exact floating-point equality.** `age[i-1] - age[i] != dt` rejects grids such as 0.1 Myr spacing, where the subtraction is not exact. | `src/model/geocarb.jl:122-133` | Compare with `isapprox(…; rtol = 1e-9)`. | **Fixed.** `isapprox(…; rtol = 1e-9)`, so grids such as `range(570, 0; length = 58)` are accepted. |
| **J-07** | Low | **`fortran_single_literals = true` also rounds user-supplied option values to Float32.** That covers `convergence_tol`, `newton_damping`, `newton_shrink`, `rco2_bounds` and the present-day bounds. For example, `convergence_tol = 1e-10` becomes 1.0000000133e-10. It is surprising, though of low impact. | `src/parameters/options.jl:193-209` | Round only when the value equals the Fortran default, or document the behaviour in the `ModelOptions` docstring. | **Fixed.** Only options left at their Fortran default values are rounded through `Float32`; a value the user sets is used exactly. The `ModelOptions` docstring says so. |
| **J-08** | Low | **Non-Float64 inputs run with Float64 constants.** `ResolvedConstants` is all Float64, so `rco2` switches type inside `solve_rco2` for Float32 inputs (type instability), and BigFloat runs carry Float64-precision constants. The existing test checks only the output type. | `options.jl:179-191`; `co2_solver.jl` | Make `ResolvedConstants{T}`, or document Float64-only and test ForwardDiff Duals explicitly. | **Documented.** `ResolvedConstants` stays Float64. The `ModelOptions` docstring states the supported number types (Float64 and Float64-based dual numbers), and derivatives through the whole run are tested against finite differences. |
| **J-09** | Low (docs) | **Documentation drift.** These docs disagree with the code: <ul><li>`docs/src/porting_notes.md` says "101 runs"; it should say 101 time steps (F-05).</li><li>The `options.jl:24` docstring for `corrected_newton_derivative` says pre-380 only (F-01).</li><li>The `read_variance_reduction` docstring claims variance matching (F-32).</li><li>The `run_legacy.R` comment calls `ceil` "not base R" without naming Hmisc (F-13).</li><li>`CITATION.cff` placeholders remain (§3.5).</li></ul> | as listed | Fix together with this document. | **Fixed**, together with the items the second review added (the `plot_model_vs_proxy` keyword, the `gym_factor = 0` comment and the solar-term wording, J-15). The `CITATION.cff` affiliations, ORCIDs and Zenodo DOI are still to be filled in (§3.5). |
| **J-10** | Low | **No config validation for `seed`.** A negative seed throws `InexactError` in `_chunk_seed` instead of a config error. | `src/precalibration/run.jl:33`; `config.jl` `validate` | Validate `seed ≥ 0` (or use `reinterpret(UInt64, Int64(seed))`). | **No change needed.** The configuration check already rejected a negative seed ("seed must be ≥ 0"), and `test/workflow/test_config.jl` tests it. |

### 7.1 Findings J-11 to J-32 **[Update]**

A second review on 2026-11-25 read the Julia code on its own, without the legacy code or the porting documents, and continued the numbering from J-11. Where it found the same issue as §7, it extended that entry (J-03, J-07, J-09). PR #16 addressed all of them:

| ID | Sev. | Finding | Fix in PR #16 |
|---|---|---|---|
| **J-11** | High | Cretaceous stage 2 takes its centres from stage-1 series that did not affect acceptance (F-02) | `time_center_from` refuses a result run with `run_on_time_centers = true` unless `allow_uninformative_centers = true`; `stage2.toml` sets it for R parity |
| **J-12** | High | `gym_factor = 0` passes validation but makes every run fail at the start of the ramp | `ModelOptions` requires `gym_factor > 0` |
| **J-13** | High | The hindcast figure plots a different temperature (with GEOG) than acceptance tested (without) | `plot_model_vs_proxy` plots `temp + T0`; new `accepted_temperature` |
| **J-14** | Medium | The analysis scripts rebuild inputs from defaults instead of the result's configuration | `result_inputs` reads inputs, `nsig` and `T0` from the stored configuration, and looks missing files up by name in the package data directory |
| **J-15** | Medium | The docs describe the solar-luminosity term in contradictory ways (F-20) | described consistently: `r.temp` includes it; `remove_solar` keyword |
| **J-16** | Medium | Stored provenance does not describe what ran; the configuration round trip is lossy; load errors are swallowed | lossless round trip, `ExperimentConfig(res.config)`, overrides recorded, unreadable configurations raise an error |
| **J-17** | Medium | `n_simulated` counts the whole last chunk, so acceptance rates come out too low | new `n_evaluated` and `acceptance_rate` |
| **J-18** | Medium | `correlation_screen` ranks NaN correlations first | NaN correlations listed last |
| **J-19** | Medium | `DEFAULT_MODEL_OPTIONS` holds a mutable vector shared by every run | shared defaults can no longer be mutated; `isequal` agrees with `hash` |
| **J-20** | Medium | "Present day" is assumed to be the last grid step but never checked (F-07) | grids must start at 570 Ma and end at 0 Ma |
| **J-21** | Low | A NaN mass-balance target is classified NotConverged instead of NaNEncountered (F-33) | opt-in `report_nan_target` |
| **J-22** | Low | The 380–350 Ma blend uses different intervals in the solver and in `fE`/`fBB` (F-10) | opt-in `unified_vascular_blend` |
| **J-23** | Low | `TruncatedPrior` does not guard against zero-mass or far-tail truncation | zero-mass truncations rejected; far upper tails handled |
| **J-24** | Low | Windows and proxy rows are not checked for `low ≤ high` | inverted windows and proxy rows rejected |
| **J-25** | Low | `run_geocarb!` does not check `out.age == f.age` | checked |
| **J-26** | Low | `iteration_threshold = 1` passes validation but can never converge | `iteration_threshold ≥ 2` required |
| **J-27** | Low | CSV error positions are approximate; Float32 values do not round-trip | exact file lines in errors; Float32 values round-trip |
| **J-28** | Low | Tags can collide; unshipped data-file choices are offered (F-14) | unique tags required; unshipped `fsr_choice`/`param_choice` files reported at load time |
| **J-29** | Low | Docstrings refer to legacy files, line numbers and internal documents | legacy references moved to a table in `docs/src/porting_notes.md` |
| **J-30** | Low | `solve_rco2` has three copies of the same Newton loop | one loop, bit-for-bit identical |
| **J-31** | Low | Abstract types in the sampling loop; heavy final concatenation | sampler workspaces and preallocated assembly, about 19 % faster per sample, identical results |
| **J-32** | Low | Dead or duplicated code, a docstring/signature mismatch, generic exported names | `update`, `temperature` and `validate` renamed (deprecated aliases kept); one proxy-binning helper with an explicit `dt` |

Results with the default options are unchanged: PR #16 was checked by the full test suite, the golden-master fixtures and bit-for-bit comparisons of model and engine outputs with the previous code.

**Open questions for the authors**, in priority order:

1. Which code produced the published Cretaceous stage-2 results (F-27, F-28)?
2. Was F-02 intended, given that the Cretaceous hindcasts use the sampled series?
3. What was `f_var_red` meant to achieve (F-32)? **[Update]** Answered on 2026-11-26: variances in line with Royer et al. (2014). How to implement that is still open.
4. Is the F-01 derivative error inherited from GEOCARBSULF?
5. Should the two Cretaceous stages share a seed (F-29)? **[Update]** Answered on 2026-11-26: yes.
