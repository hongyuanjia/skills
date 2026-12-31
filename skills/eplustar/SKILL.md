---
name: eplustar
description: >-
  Expert guidance for the eplustar R package for reproducible EnergyPlus
  workflows with targets. Use whenever writing or debugging _targets.R
  pipelines with tar_eplus_* factories, format = "file" EnergyPlus model or
  simulation targets, tar_eplus_format_parquet() storage, or scaffolding and
  reproducing EnergyPlus Research Compendia with use_eplustar(), rig proj/uvr/renv, and
  .eplus-version. Complementary to the eplusr skill: use eplusr for IDF/EPW/SQL
  and API operations inside measures and analysis, and eplustar for targets
  orchestration, caching, and compendium layout.
---

# eplustar — Reproducible EnergyPlus pipelines with targets

`eplustar` provides Targetopia `targets` factories and Research Compendium
scaffolding for EnergyPlus studies built on `eplusr` (`>= 0.19.0` / dev with
`sync_eplus()` and `parse_eplus_ver()`), `targets`, `nanoparquet`, and
`data.table` (`R >= 4.2.0`). Use **`eplusr`** for model editing, weather QA/QC,
SQLite query filters, and runtime API/plugin details inside measures and
analysis; use **`eplustar`** for target graph design, caching, and scaffolding.

## Zero-R6 target boundary

`eplusr` core classes (`Idf`, `Epw`, `EplusJob`, `EplusGroupJob`,
`ParametricJob`) are mutable R6 reference objects. Keep them strictly inside
target execution bodies and pass only portable values across target boundaries:

- **Input, transform, and simulation targets** fix `format = "file"` (overriding
  `format` aborts with `eplustar_invalid_arg`) and return portable relative path
  vectors: primary `.idf`/`.imf` at `[1L]` (plus sorted existing externals) or
  `job.json` at `[1L]` (plus sorted output and snapshot files).
- **On-disk isolation without duplication**: generated models and simulation
  outputs live in `data/models/<branch>/` and `data/sim/<branch>/`, never copied
  into `_targets/objects/`. `_targets/meta/meta` stores only paths and hashes.
- **Extraction targets** load `job[1L]` with
  `eplusr::read_job(..., validate = TRUE, verify = "error")` and store pure
  `data.table`s via `tar_eplus_format_parquet()` (`nanoparquet` Apache Parquet,
  zero `arrow` C++ dependency, deep-copied via `data.table::copy()`).

## Exported API (13 functions)

| Task | Function | Key behavior |
|---|---|---|
| Bind E+ allowlist & tabular format | `tar_eplus_use()` | Calls `eplusr::sync_eplus()`; exports `EPLUSR_*` to `callr`/`crew` workers |
| Parquet `data.table` format | `tar_eplus_format_parquet()` | Custom `targets::tar_format()` via `nanoparquet` + `data.table::copy()` |
| Track seed `.idf`/`.imf` + externals | `tar_eplus_idf()` | Tracks `Schedule:File`, `Table:Lookup`, FMU, `PythonPlugin`, `##include` |
| Track `.epw` weather file(s) | `tar_eplus_epw()` | Validates `.epw` paths under `format = "file"` |
| Pure model transformation | `tar_eplus_modify()` | Runs `fun(idf, ...)`, validates, saves deterministically to `dir/<branch>/` |
| Pure-R IDF version upgrade | `tar_eplus_transition()` | Calls `eplusr::transition()`, resolves detached externals, validates & saves |
| Single / branched simulation | `tar_eplus_run()` | Mirrors `eplus_job()`; `snapshot = FALSE`; verifies scalar E+ version |
| Heterogeneous / cross-version batch | `tar_eplus_group()` | Mirrors `group_job()`; `snapshot = FALSE`; `separate = TRUE` |
| Fast parametric sweep | `tar_eplus_param()` | Mirrors `param_job()`; `snapshot = TRUE`; `measure` + `args` OR `param` |
| Extract SQL time series | `tar_eplus_data()` | Wraps `$report_data()`; use `variable =` (maps to `$report_data(name =)`) |
| Extract SQL tabular reports | `tar_eplus_tabular()` | Wraps `$tabular_data()`; pair `wide = TRUE` with `format = "rds"`/`"qs"` |
| Extract normalized `.err` diagnostics | `tar_eplus_errors()` | 7-col `data.table`: `case`, `index`, `envir_index`, `envir`, `level_index`, `level`, `message` |
| Scaffold Research Compendium | `use_eplustar()` | Writes `.eplus-version`, `.gitignore`, `_targets.R`, `R/measures.R`, `README.md`, `rproj.toml` (or `uvr.toml`) |

Verified signatures (all `tar_eplus_*` factories accept `tidy_eval = targets::tar_option_get("tidy_eval")`; file targets forward `...` to `tar_target_raw()`, while extraction targets forward `...` to the query method and `tar_args = list()` to `tar_target_raw()`):

```r
tar_eplus_use(ver = NULL, path = ".", strict = TRUE, install = FALSE, format_df = NULL)
tar_eplus_format_parquet(compression = c("snappy", "gzip", "zstd", "uncompressed"))

tar_eplus_idf(name, path, external = TRUE, pattern = NULL, ...)
tar_eplus_epw(name, path, pattern = NULL, ...)

tar_eplus_modify(name, idf, fun, args = list(), dir = "data/models",
  validate = c("final", "draft", "none"), save_format = c("sorted", "asis", "new_top", "new_bot"),
  copy_external = TRUE, pattern = NULL, ...)
tar_eplus_transition(name, idf, ver, dir = "data/models",
  validate = c("final", "draft", "none"), save_format = c("sorted", "asis", "new_top", "new_bot"),
  copy_external = TRUE, pattern = NULL, ...)

tar_eplus_run(name, idf, epw = NULL, dir = "data/sim", output = "minimal", eplus = NULL,
  backend = "cli", hash = TRUE, snapshot = FALSE, strict_severe = FALSE,
  copy_external = TRUE, pattern = NULL, ...)
tar_eplus_group(name, idfs, epws = NULL, dir = "data/sim", output = "minimal",
  backend = "cli", hash = TRUE, snapshot = FALSE, strict_severe = FALSE,
  copy_external = TRUE, pattern = NULL, ...)
tar_eplus_param(name, idf, epw = NULL, measure = NULL, args = list(), param = NULL,
  case_names = NULL, weather_names = NULL, dir = "data/sim", output = "minimal",
  backend = "cli", hash = TRUE, snapshot = TRUE, strict_severe = FALSE,
  copy_external = TRUE, pattern = NULL, ...)

tar_eplus_data(name, job, key_value = NULL, variable = NULL, ..., args = list(),
  format = eplustar__default_format_df(), pattern = NULL, tar_args = list())
tar_eplus_tabular(name, job, ..., args = list(), format = eplustar__default_format_df(),
  pattern = NULL, tar_args = list())
tar_eplus_errors(name, job, info = FALSE, ..., args = list(),
  format = eplustar__default_format_df(), pattern = NULL, tar_args = list())

use_eplustar(path = ".", eplus = NULL, r_version = NULL, env_manager = c("rig", "uvr", "renv"),
  overwrite = FALSE)
```

## Canonical `_targets.R` recipes

### 1. Pure model chaining (no simulation)

```r
library(targets); library(eplustar)
tar_eplus_use(); tar_source()

list(
  tar_eplus_idf(raw_idf, "data-raw/prototype_v24_1.idf"),
  tar_eplus_transition(v25_idf, raw_idf, ver = "25.1.0"),
  tar_eplus_modify(env_idf, v25_idf, upgrade_envelope, validate = "final"),
  tar_eplus_modify(final_idf, env_idf, apply_schedules, args = list(scale = 1.05))
)
```

### 2. Dynamic branching parametric workflow

```r
tar_eplus_use(format_df = tar_eplus_format_parquet(compression = "zstd"))
tar_source()

list(
  tar_eplus_idf(seed_idf, "data-raw/office.idf"),
  tar_eplus_epw(epw_files, c("data-raw/beijing.epw", "data-raw/shanghai.epw")),
  tar_target(cases, data.table::CJ(sp = c(24, 26, 28), epw = epw_files)),
  tar_eplus_modify(case_idf, seed_idf, set_cooling_sp, args = list(sp = cases$sp), pattern = map(cases)),
  tar_eplus_run(sim_job, case_idf, cases$epw, output = "minimal", pattern = map(case_idf, cases)),
  tar_eplus_data(energy_dt, sim_job, variable = "Electricity:Facility",
    environment_name = "RUN PERIOD 1", all = TRUE, pattern = map(sim_job)),
  tar_eplus_errors(sim_err, sim_job, pattern = map(sim_job))
)
```

### 3. Grouped multi-prototype or cross-version batch

```r
list(
  tar_eplus_idf(proto_idfs, c("data-raw/office.idf", "data-raw/retail.idf")),
  tar_eplus_epw(weather_epw, "data-raw/beijing.epw"),
  tar_eplus_group(proto_sim, proto_idfs, weather_epw, output = "minimal"),
  tar_eplus_tabular(proto_eui, proto_sim,
    report_name = "AnnualBuildingUtilityPerformanceSummary", table_name = "End Uses")
)
```

### 4. Large-scale parametric sweep (`measure` OR `param`, mutually exclusive)

```r
list(
  # Option A: measure + args -> ParametricJob$apply_measure()
  tar_eplus_param(sweep_measure, seed_idf, weather_epw,
    measure = set_cooling_sp, args = list(sp = seq(22, 28, by = 1)),
    case_names = paste0("sp_", seq(22, 28, by = 1)), output = "bare"),
  # Option B: Seed-Delta patching -> ParametricJob$param()
  tar_eplus_param(sweep_param, seed_idf, weather_epw,
    param = function(pj) pj$param(Material := list(Thickness = c(0.05, 0.10, 0.15))),
    output = "bare")
)
```

## Top gotchas

1. **`variable =` in `tar_eplus_data()`**: `name` is reserved by Targetopia for
   the target name; filter variables with `variable =` or `args = list(name = ...)`.
2. **`tar_eplus_tabular(..., wide = TRUE)` requires list storage**: `wide = TRUE`
   returns a named list of `data.table`s, rejected by Parquet — pass
   `format = "rds"` (or `"qs"`).
3. **Branch downstream extractions (`pattern = map(sim_job)`)**: passing a
   branched simulation target with multiple `job.json` manifests into
   `tar_eplus_data()`/`tar_eplus_tabular()`/`tar_eplus_errors()` without
   `pattern = map(...)` aborts with `eplustar_invalid_job`.
4. **Return `idf` from measures**: `tar_eplus_modify()` requires `fun(idf, ...)`
   to return an `Idf` (or `NULL` for in-place mutation). Ending on `idf$set(...)`
   returns a list of `IdfObject`s and aborts with `eplustar_invalid_measure`.
5. **Custom `output` profiles must include `"err"`**: presets `"minimal"`,
   `"bare"`, and `"default"` already do; omitting `"err"` in custom vectors
   aborts (`eplustar_invalid_arg`). Set `strict_severe = TRUE` to escalate
   Severe errors (`eplustar_sim_severe`) while keeping `.err` on disk.
6. **Track `backend` edits**: pass `backend = eplus_plugin(...)` inline or from
   an upstream target (or pass a `function(api, state)` callback) so `targets`
   static AST analysis tracks runtime hook edits.
7. **Set `TAR_ASK = "false"` in CI / batch runs**: `tar_eplus_format_parquet()`
   uses `targets::tar_format()`, which prompts interactively otherwise.
8. **`tar_eplus_use()` defaults to `install = FALSE`**: it verifies and locks
   `EPLUSR_*` without downloading EnergyPlus during `tar_make()`; populate
   binaries first via `eplusr::sync_eplus()`.
9. **`use_eplustar()` defaults & layout**: defaults to `env_manager = "rig"`
   (`rproj.toml`, with fixed 4-platform lock targets and GitHub `git` URLs);
   `.gitignore` ignores `.eplus/`, `data/models/`, and `data/sim/` (plus the
   `# rig rvenv` block ignoring `/.rvenv/` and `/.Renviron.rig` when
   `env_manager = "rig"`) while omitting `_targets/` (managed by
   `_targets/.gitignore`) and `.Renviron` (committed under `rig proj`; local
   secrets go in `.Renviron.rig`). Output dirs use plural `data/figures/` and
   `data/tables/`; `eplus = NULL` picks the newest `avail_eplus()` or aborts if
   none is installed (pass exact `major.minor.patch` via `eplus = "26.2.0"`),
   `r_version` rejects leading zeros, and switching `env_manager` in a directory
   with existing files from another manager aborts (`eplustar_invalid_arg`).
10. **Keep pure measures in `R/` with `targets::tar_source()`**: plain scripts
    let `targets` track function edits automatically (avoid `{box}` / `baler`).

## Research Compendium reproduction & archive reuse

Standard layout (`use_eplustar()`): `.eplus-version`, `.gitignore`, `rproj.toml`
(or `uvr.toml` / `renv.lock`), `_targets.R`, `README.md`, `R/measures.R`,
`data-raw/`, `data/figures/`, `data/tables/` (Git-tracked; under `rig proj`,
also commit `rproj.lock`, `.Renviron`, `.rvenvlib/`); `data/models/`,
`data/sim/`, `.eplus/`, and under `rig proj` `/.rvenv/` and `/.Renviron.rig`
(Git-ignored); `_targets/` (self-ignored).

- **`rig proj` (default)**: first setup `rig proj lock && rig proj sync`
  (generates and commits `rproj.lock`, `.Renviron`, `.rvenvlib/`), reproduce
  `rig proj sync --locked`, then `rig run Rscript -e "eplusr::sync_eplus()"` ->
  `rig run Rscript -e "targets::tar_make()"`.
- **`uvr`**: first setup `uvr lock && uvr sync` (commit `uvr.lock`),
  reproduce `uvr sync`, then `uvr run Rscript -e "eplusr::sync_eplus()"` ->
  `uvr run Rscript -e "targets::tar_make()"`.
- **`renv`**: `Rscript -e "renv::init()"` (first setup) or
  `Rscript -e "renv::restore()"` (reproduce), then
  `Rscript -e "eplusr::sync_eplus()"` -> `Rscript -e "targets::tar_make()"`.
- **Self-healing & zero-rerun archive reuse**: deleting or corrupting any
  tracked output file or `job.json` invalidates only that branch on the next
  `targets::tar_make()`. To reuse archived Zenodo/OSF snapshots without reruns,
  unpack both `_targets/` and `data/sim/` (or configure a shared `targets` cloud
  store) before `targets::tar_make()`; verify standalone manifests via
  `eplusr::read_job("data/sim/<case>/job.json", validate = TRUE, verify = "error")`.
