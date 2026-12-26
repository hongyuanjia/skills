# Simulation, Jobs, SQL Outputs, and Persistence

Reference for configuring EnergyPlus, running single and batch simulations
(`EplusJob`, `EplusGroupJob`, `run_idf()`, `run_multi()`), extracting
SQLite/DuckDB and tabular outputs (`EplusSql`), reading `.err`/`.rdd`/`.mdd`,
and persisting jobs (`save_job()`, `read_job()`).

## Table of contents
- [EnergyPlus installation and discovery](#energyplus-installation-and-discovery)
- [Single and group jobs (`EplusJob`, `EplusGroupJob`)](#single-and-group-jobs-eplusjob-eplusgroupjob)
- [Low-level execution (`run_idf`, `run_multi`, `energyplus`)](#low-level-execution-run_idf-run_multi-energyplus)
- [Streaming batch execution (`on_finish`), explicit skipping (`skip`), and subprocess `env`](#streaming-batch-execution-on_finish-explicit-skipping-skip-and-subprocess-env)
- [Simulation output profiles (`output`)](#simulation-output-profiles-output)
- [SQLite outputs via DuckDB (`report_data`, `tabular_data`)](#sqlite-outputs-via-duckdb-report_data-tabular_data)
- [Error, RDD, and MDD files](#error-rdd-and-mdd-files)
- [Saving and restoring jobs (`save_job`, `read_job`)](#saving-and-restoring-jobs-save_job-read_job)

## EnergyPlus installation and discovery

```r
install_eplus(ver = "latest", local = FALSE, dir = NULL, force = FALSE,
              portable = FALSE, ..., cache = FALSE)    # cache is AFTER `...`
uninstall_eplus(ver)
download_eplus(ver = "latest", dir, portable = FALSE)  # dir has NO default
use_eplus(eplus)                                       # version or install dir
eplus_config(ver)                                      # -> list(version, dir, exe)
avail_eplus()                                          # -> sorted numeric_version or NULL
locate_eplus(dirs = NULL)                              # also checks options(eplusr.eplus_dirs = ...)
is_avail_eplus(ver)                                    # -> logical(1)
parse_eplus_ver(ver)                                   # -> unique normalized character(n)
is_eplus_ver(ver, strict = FALSE, exact = FALSE)       # -> logical(n)

eplus_cache(action = c("list", "dir", "clean"), ver = NULL)
sync_eplus(path = ".", ver = NULL, install = TRUE, strict = TRUE)
export_eplus(ver, dir, strip = c("docs", "examples", "weather", "datasets"),
             overwrite = FALSE)
```

Bundled asset paths and cleanup:
```r
path_eplus(ver, ..., strict = FALSE)
path_eplus_processor(ver, ..., strict = FALSE)
path_eplus_example(ver, file, strict = FALSE)
path_eplus_weather(ver, file, strict = FALSE)
path_eplus_dataset(ver, file, strict = FALSE)
clean_wd(path)
```

- `install_eplus(portable = TRUE)` unpacks `.zip`/`.tar.gz` without admin
  privileges (EnergyPlus `>= 8.8`; on macOS, custom `dir` requires `portable = TRUE`).
- **4-tier discovery precedence** (unified across `use_eplus()`,
  `eplus_config()`, `locate_eplus()`, `avail_eplus()`, `is_avail_eplus()`):
  1. **Explicit path**: `use_eplus(path)` (and `dirs` in `locate_eplus(dirs = ...)`).
  2. **Env var & R option**: `EPLUSR_EPLUS_DIRS` (searched first), then
     `options(eplusr.eplus_dirs = ...)`; multiple paths split by
     `.Platform$path.sep` (`:` on Unix, `;` on Windows).
  3. **Global portable cache**: `file.path(cache_root, "eplus")`, where
     `cache_root` is `EPLUSR_CACHE_DIR` or `tools::R_user_dir("eplusr", "cache")`.
  4. **User/system default install paths**: skipped when `EPLUSR_STRICT` is
     enabled.
  Partial versions (e.g. `"9.0"`) always pick the highest available patch; the
  4-tier order breaks ties for the same version.
- **Cross-process environment variables** (inherited by `callr` simulation/API
  workers; prefer absolute paths):
  - `EPLUSR_EPLUS_DIRS`: extra install dirs or parent roots
    (`.Platform$path.sep`-delimited), searched ahead of `options(eplusr.eplus_dirs)`.
  - `EPLUSR_CACHE_DIR`: overrides `tools::R_user_dir("eplusr", "cache")` for
    both `<cache>/eplus` (Tier 3) and `<cache>/idd` (`cache_idd = TRUE`).
  - `EPLUSR_STRICT`: truthy (`"true"`, `"1"`, `"yes"`, case-insensitive) skips
    Tier 4 user/system default install paths.
  - `EPLUSR_EPLUS_VERSIONS`: comma-separated exact `major.minor.patch` allowlist
    (e.g. `"24.2.0,25.1.0"`). Enforced across discovery (`avail_eplus()` /
    `locate_eplus()` filter to allowed; `is_avail_eplus()` returns `FALSE`;
    `use_eplus()` / `eplus_config()` abort with
    `eplusr_error_eplus_version_not_allowed`), `use_idd()` / `version_updater()`,
    `install_eplus()` / `download_eplus()` / `uninstall_eplus()`, and
    simulation/API `callr` workers.
- **Overwrite & flag guards**: when `force = FALSE`, `install_eplus()` checks
  both discovered installations and the destination installation directory
  before downloading (guarding existing installs even under `EPLUSR_STRICT`);
  logical flags are strictly validated across `install_eplus()`,
  `download_eplus()`, and `uninstall_eplus()`.
- **Exact version parsing (`parse_eplus_ver()`, `is_eplus_ver(..., exact = TRUE)`)**:
  - `parse_eplus_ver(ver)` validates, trims, and deduplicates a character or
    `numeric_version` vector of exact `major.minor.patch` EnergyPlus versions
    against known releases; aborts with `eplusr_error_invalid_eplus_versions`
    on 2-part versions (`"25.1"`), numerics (`25.1`), unknown releases
    (`"999.0.0"`), `NA`, empty vectors, or wrong types.
  - `is_eplus_ver(ver, strict = FALSE, exact = TRUE)` returns `TRUE` only for
    exact `major.minor.patch` character or `numeric_version` inputs matching
    known releases (`FALSE` for numerics, 2-part strings, etc.).
- **Global portable cache (`install_eplus(..., cache = TRUE)`, `eplus_cache()`)**:
  - `cache = FALSE` sits **after `...`** in `install_eplus()` (and in internal
    `install_eplus_from_file(..., cache = FALSE, force = FALSE)`) to preserve
    v0.18.0 positional compatibility — always pass `cache = TRUE` by name.
  - `install_eplus(..., cache = TRUE)` installs an intact official portable
    archive into `file.path(eplus_cache("dir"), "EnergyPlus-X-Y-Z")` (requires
    EnergyPlus `>= 8.8`, implies `portable = TRUE` and `local = TRUE`, and
    rejects a non-`NULL` `dir`). When `force = FALSE`, installation is skipped
    only if that exact version is already present in the cache (or the target
    cache directory is a symlink or non-empty).
  - `eplus_cache("dir")` returns `file.path(cache_root, "eplus")`
    (`EPLUSR_CACHE_DIR` or `tools::R_user_dir("eplusr", "cache")`);
    `eplus_cache("list", ver)` returns a sorted `data.table` (`version`, `dir`,
    `size_bytes`); `eplus_cache("clean", ver)` deletes cached installs
    (including dangling version-dir symlinks) for `ver` (or all if `NULL`),
    evicts matching session registry entries while preserving independent
    explicit registrations, and invisibly returns removed paths.
- **Project version sync (`sync_eplus()`)**:
  - Reads exact `major.minor.patch` version(s) from `.eplus-version` (one per
    line; blank lines and `#` comments ignored) and/or `ver`. When `path` is a
    directory (default `"."`), searches upward to the filesystem root for the
    nearest `.eplus-version` (also accepts a direct file path, or `path = NULL`
    when `ver` is given). If both `.eplus-version` and `ver` exist, verifies
    exact set equality (`eplusr_error_eplus_version_mismatch` on mismatch).
  - Resolves Tiers 1–3 only (explicit paths, `EPLUSR_EPLUS_DIRS`,
    `options(eplusr.eplus_dirs)`, and global cache) without falling back to
    Tier 4 user/system defaults; validates IDD identity, executable
    containment, and allowlist compliance before publishing state (rolling back
    session cache and env vars on any error).
  - Installs missing versions via `install_eplus(v, cache = TRUE)` when
    `install = TRUE` (aborts with `eplusr_error_sync_eplus_missing` when
    `install = FALSE`).
  - When `strict = TRUE` (default), sets `EPLUSR_STRICT = "true"`,
    `EPLUSR_EPLUS_VERSIONS`, and prepends resolved dirs to `EPLUSR_EPLUS_DIRS`
    for `callr`/`crew` workers; when `strict = FALSE`, enforces any active
    `EPLUSR_EPLUS_VERSIONS` allowlist instead of replacing it. Returns a
    `data.table` (`version`, `dir`, `source`).
- **Portable slimmed export (`export_eplus()`)**:
  - Copies an installed or cached EnergyPlus directory (`ver` = version or
    install dir) to standalone `dir` for Docker, CI, or offline archives. Never
    mutates the source installation or global cache (rejects `dir` overlapping
    source or `eplus_cache("dir")`, and rejects source symlinks escaping
    outside the source dir). Stages into a sibling temp dir and replaces
    atomically when `overwrite = TRUE`; invisibly returns normalized `dir`.
  - Pass `strip = NULL` or `character()` for a full copy. Supported `strip`
    entries: `"docs"` (`Documentation/`), `"examples"` (`ExampleFiles/`,
    disables `path_eplus_example()`), `"weather"` (`WeatherData/`, disables
    `path_eplus_weather()`), `"datasets"` (`DataSets/` & `MacroDataSets/`,
    disables `path_eplus_dataset()`), `"gui"` (`EP-Launch*`/`EPLaunch*`,
    `IDFEditor*`, `IDFVersionUpdater*`/`VersionUpdater*`,
    `PreProcess/IDFVersionUpdater`, `PreProcess/EP-Launch*`,
    `maintenancetool*`), and experimental `"python_stdlib"` (strips
    `python_standard_lib/` & `python_lib/` while preserving `pyenergyplus/` and
    `libpython*`/`python*.dll`; disables `PythonPlugin:*` and `eplus_plugin()`).
    Because `export_eplus()` does not inspect models, callers must verify their
    models do not use `PythonPlugin:*` or `eplus_plugin()` before including
    `"python_stdlib"`.

## Single and group jobs (`EplusJob`, `EplusGroupJob`)

```r
job <- eplus_job(idf, epw)                             # epw = NULL -> design-day-only
job <- idf$run(
  weather, dir = NULL, wait = TRUE, force = FALSE,
  copy_external = FALSE, echo = wait, readvars = TRUE,
  backend = "cli", output = "default", env = NULL
)
job$run(
  epw, dir = NULL, wait = TRUE, force = FALSE, echo = wait,
  copy_external = FALSE, readvars = TRUE, backend = "cli",
  output = "default", env = NULL
)

grp <- group_job(idfs, epws)                           # single IDF or EPW broadcasts
grp$run(
  dir = NULL, wait = TRUE, force = FALSE,
  copy_external = FALSE, echo = wait, separate = TRUE,
  readvars = TRUE, backend = "cli", output = "default",
  on_finish = NULL, skip = NULL, env = NULL
)
```

`EplusJob` methods (`cloneable = FALSE`):
- `job$version()`, `job$path(type = c("all", "idf", "epw"))`, `job$run(...)`,
  `job$kill()` (when `wait = FALSE`), `job$status()`, `job$errors(info = FALSE)`
  (strips `"Info"` by default), `job$output_dir(open = FALSE)`,
  `job$list_files(simplify = FALSE, full = FALSE)`,
  `job$locate_output(suffix = ".err", strict = TRUE)`, `job$read_rdd()`,
  `job$read_mdd()`, `job$list_table()`, `job$read_table(name)`,
  `job$report_data_dict()`, `job$report_data(...)`, `job$tabular_data(...)`.

`EplusGroupJob` methods (`cloneable = FALSE`): `grp$version(which = NULL)`
(returns a named `numeric_version` vector of per-case IDF versions directly from
stored models; works before and after `$run()` and after `read_job()`), plus the
same output/status surface with `which = NULL` (case indices or names) and
leading `index`, `case` columns (`grp$status()` includes `job_status`
`data.table`).

Snapshot and execution rules:
- Job constructors require saved local files (`!$is_unsaved()`).
- At initialization, eplusr snapshots models into `JobModelStore` and
  automatically adds `Output:SQLite` (`SimpleAndTabular`) and
  `Output:VariableDictionary` (`IDF`) without altering your original `Idf`.
- `EplusJob$run(epw = ...)` updates stored weather for subsequent runs;
  omitting `epw` reuses the existing one; `epw = NULL` runs design-day-only.
- Pass `copy_external = TRUE` to `$run()` when models reference external files
  (`Schedule:File`, CSV, FMU) and `dir` differs from the model directory.
- `backend` accepts `"cli"`, `"api"`, or `function(api, state)` (see
  `references/api-and-plugins.md`).
- `list_files()` also tracks `spsz` (Space Sizing) and `psz` (Plant Sizing)
  outputs and records native `eso`/`mtr`/`variable`/`meter` entries when
  `readvars = FALSE`.
- **Content-idempotent materialization**: when `$run()` (or `ParametricJob$save()`)
  materializes prepared models from `JobModelStore`, existing non-symlink
  destination `.idf` files whose size and MD5 content already match are left
  untouched (preserving `mtime` and avoiding redundant multi-GB disk writes).

## Low-level execution (`run_idf`, `run_multi`, `energyplus`)

```r
run_idf(model, weather, output_dir, design_day = FALSE, annual = FALSE,
        expand_obj = TRUE, wait = TRUE, echo = TRUE, eplus = NULL,
        backend = "cli", output = "default", env = NULL)
run_multi(model, weather, output_dir, design_day = FALSE, annual = FALSE,
          expand_obj = TRUE, wait = TRUE, echo = TRUE, eplus = NULL,
          backend = "cli", output = "default", on_finish = NULL, skip = NULL,
          env = NULL)
energyplus(model, weather, output_dir = NULL, output_prefix = NULL,
           output_suffix = c("C", "L", "D"), epmacro = TRUE, expand_obj = TRUE,
           annual = FALSE, design_day = FALSE, eso_to_ip = FALSE, readvars = TRUE,
           echo = TRUE, wait = TRUE, idd = NULL, eplus = NULL, resources = NULL,
           backend = "cli", output = "default", env = NULL)
```

- `weather` and `output_dir` have **no defaults** in `run_idf()` / `run_multi()`
  (pass `weather = NULL` for design-day-only, `output_dir = NULL` for
  `dirname(model)`). Neither copies external file dependencies automatically.
- `run_multi()` runs an event-driven `processx` pipeline bounded by
  `eplusr_option("num_parallel")` and rejects duplicate `(model, output_dir)`.
- Exported standalone processor wrappers (`EPMacro()`, `ExpandObjects()`,
  `Basement()`, `Slab()`, `EnergyPlus()`, `convertESOMTR()`, `ReadVarsESO()`,
  `HVAC_Diagram()`) also accept trailing `env = NULL` for custom pipelines.

## Streaming batch execution (`on_finish`), explicit skipping (`skip`), and subprocess `env`

### Per-case completion hook (`on_finish = NULL`)

Available on `run_multi()`, `EplusGroupJob$run()`, and `ParametricJob$run()`:
- Runs **synchronously** in the event-loop process right after each case
  reaches a natural terminal status (`"completed"`, `"failed"`, or `"stopped"`),
  before scheduling the next queued case (never invoked for `"skipped"`,
  `"terminated"`, or `"cancelled"` cases).
- Receives a plain named list `case`: `index`, `name` (case name on R6 jobs, or
  `idf` stem on `run_multi()`), `status`, `exit_status`, `idf`, `epw`,
  `output_dir`, `files`, `version`, `energyplus`, `start_time`, `end_time`,
  `stdout`, `stderr`, `backend`, plus `api` when `backend == "api"`.
- **Output-only `case$files` & automatic resync**: `case$files` contains only
  that case's existing output files as full normalized paths keyed identically
  to `$list_files()$type` (excluding input `idf`, `epw`, `imf`, and `resource`
  files). Even with `separate = FALSE`, calling
  `unlink(case$files$sqlite, expand = FALSE)` or
  `unlink(unlist(case$files), expand = FALSE)` cannot delete inputs or sibling
  cases' outputs. Immediately after `on_finish` returns, eplusr resyncs that
  case's recorded file inventory against disk so `$list_files()`,
  `$locate_output()`, `$report_data()`, and `save_job()`/`read_job(verify = "error")`
  stay accurate.
- **Return discard & error isolation**: return values are discarded by default
  (preventing accidental OOM when writers like `arrow::write_parquet()` return
  tables invisibly). Unhandled callback errors are caught and isolated without
  aborting remaining cases: EnergyPlus's true `status`, `exit_status`, and
  remaining disk files are preserved, a warning is emitted, a trailing
  `callback_error` column is appended (whenever `on_finish` is supplied), and
  `$status()$successful` becomes `FALSE`.
- **`wait = FALSE` closure constraints**: supported for both `wait = TRUE` and
  `wait = FALSE`; under `wait = FALSE`, the closure is validated and lexically
  frozen upfront (`mirai`-style: use explicit `pkg::fn()` calls for non-base
  packages and do not capture live connections, external pointers, or
  EnergyPlus handles).

### Explicit case skipping (`skip = NULL`)

Available on `run_multi()`, `EplusGroupJob$run()`, and `ParametricJob$run()`:
- Accepts `NULL`, a length-`N` logical vector (no `NA`), 1-based integer
  indices, case-insensitive case names (`EplusGroupJob`/`ParametricJob` only;
  rejected on `run_multi()`), or a predicate `function(case)` returning a
  single non-`NA` logical (`TRUE` to skip) given
  `list(index, name, idf, epw, output_dir, output_prefix)`.
- Evaluated **upfront in the caller process** before model materialization and
  `wait = FALSE` background spawning, so predicates have zero
  closure-serialization constraints and skipped cases bypass `.idf` writes.
- Skipped cases record `status = "skipped"`, `exit_status = NA_integer_`,
  `start_time = NA`, `end_time = NA` (unless reusing prior run metadata), never
  trigger `on_finish`, count as successful alongside `"completed"` in
  `$status()$successful`, and either reuse matching prior run metadata refreshed
  against disk (for seamless `save_job()` -> `read_job()` -> `$run(..., skip = ...)`
  continuation) or scan existing on-disk outputs.
- **Division of responsibility with `eplustar`**: `eplusr` does not implement
  implicit content-hash dependency invalidation or track R-code changes; use
  explicit `skip` for manual continuation/checkpoint skipping and `eplustar`
  (with `targets`) for automated content-hash DAG caching.

### Per-call subprocess environment forwarding (`env = NULL`)

Available on all 7 simulation entrypoints (`Idf$run()`, `EplusJob$run()`,
`EplusGroupJob$run()`, `ParametricJob$run()`, `run_idf()`, `run_multi()`,
`energyplus()`) plus the 8 processor wrappers:
- Named character vector merged over the inherited environment (`Sys.getenv()`
  for `processx` CLI processes, `callr::rcmd_safe_env()` for `callr` workers),
  preserving `PATH`, `R_LIBS`, and `EPLUSR_*` (e.g.
  `env = c(OMP_NUM_THREADS = "1")`).
- Names must be non-missing, non-empty, and unique; `""` sets an empty value,
  and `NA_character_` unsets the variable in the spawned subprocess.

## Simulation output profiles (`output`)

All 7 simulation entry points (`Idf$run()`, `EplusJob$run()`,
`EplusGroupJob$run()`, `ParametricJob$run()`, `run_idf()`, `run_multi()`,
`energyplus()`) accept `output`:

- **`"default"`** (default): keeps all native EnergyPlus outputs and preserves
  backward-compatible defaults (`readvars = TRUE`, `HVAC_Diagram` when `.bnd`
  exists).
- **`"minimal"`**: keeps `c("sql", "err", "rdd", "mdd")`, defaults omitted
  `readvars` to `FALSE`, and skips `HVAC_Diagram`.
- **`"bare"`**: keeps `c("sql", "err")`, defaults omitted `readvars` to `FALSE`,
  and skips `HVAC_Diagram`.
- **Custom character vector** (e.g. `c("sql", "err", "eio")`, `"rvaudit"`,
  `"csv"`, `"variable"`, `"meter"`, `"svg"`, `"spsz"`, `"psz"`, `"table"`,
  `"json"`, `"bnd"`, etc.; aliases `"sqlite"` -> `"sql"`, `"tabular"` ->
  `"table"`, `"extshd"` -> `"shading"`, `"zone_sizing"` -> `"zsz"`,
  `"system_sizing"` -> `"ssz"`, `"space_sizing"` -> `"spsz"`,
  `"plant_sizing"` / `"plant_component_sizing"` -> `"psz"`): keeps only the
  requested types, runs `ReadVarsESO` by default only when `"csv"`,
  `"variable"`, `"meter"`, or `"rvaudit"` is requested, and runs
  `HVAC_Diagram` only when `"svg"` is requested.

Key behavior:
- **Explicit `readvars` vs output retention**: passing `readvars = TRUE` or
  `FALSE` explicitly controls whether `ReadVarsESO` runs without changing which
  output types `output` retains in `output_dir`.
- **Cross-version parity**: on EnergyPlus `>= 9.4`, configures
  `OutputControl:Files` in the temporary `EPTEMP` simulation IDF (keeping
  `Output EIO = Yes` internally when `"sql"` is requested so SQLite
  `InitializationSummary` stays complete). Across all versions (including
  `< 9.4`), gates transfers at the `EPTEMP -> output_dir` boundary.
- **Non-destructive & collision-safe**: non-default profiles do not delete
  pre-existing files in `output_dir` before running; only requested outputs
  from `EPTEMP` are moved in. All profiles abort before overwriting protected
  inputs, weather files, `resources`, or IDF external file dependencies.
- **Strict result readers**: `$report_data()`, `$tabular_data()`, `$errors()`,
  `$read_rdd()`, `$read_mdd()`, and `$locate_output(strict = TRUE)` check the
  latest run's file inventory (rejecting stale outputs left in `output_dir`
  when omitted from the latest profile).

## SQLite outputs via DuckDB (`report_data`, `tabular_data`)

```r
install_duckdb_sqlite()                  # run once per environment (needs network)
sql <- eplus_sql("path/to/model.sql")
sql$path(); sql$path_idf(); sql$list_table()
sql$read_table("ReportDataDictionary")   # columns converted to snake_case
sql$report_data_dict()                   # 10-column data.table
```

- SQL reads use DuckDB `:memory:` + `LOAD sqlite` + `READ_ONLY` attach;
  multi-case jobs automatically batch SQLite reads across
  `eplusr_option("num_parallel")` threads.
- `EplusSql` reads `.sql` directly without checking simulation status.

### `report_data()`

```r
# EplusJob / EplusSql (Group / Parametric take `which = NULL` first and omit `case`)
report_data(
  key_value = NULL, name = NULL, year = NULL, tz = "UTC", case = "auto",
  all = FALSE, wide = FALSE,
  period = NULL, month = NULL, day = NULL, hour = NULL, minute = NULL,
  interval = NULL, simulation_days = NULL,
  day_type = NULL, environment_name = NULL
)
```

- `key_value` & `name`: case-insensitive; `key_value` also accepts a subset of
  `$report_data_dict()` (`data.frame` with `key_value` and `name` columns; leave
  `name = NULL`).
- Filter with `environment_name` or `day_type` to exclude sizing/design days.
- `all = FALSE, wide = FALSE` returns `(index,) case, datetime, key_value, name, units, value`.
  `all = TRUE` appends calendar/metadata columns (`month`, `day`, `hour`,
  `minute`, `dst`, `interval`, `simulation_days`, `day_type`,
  `environment_name`, `environment_period_index`, `is_meter`, `type`,
  `index_group`, `timestep_type`, `reporting_frequency`, `schedule_name`).
  `wide = TRUE` pivots to EnergyPlus CSV style (`Date/Time` + `Key:Name [Units](Freq)`).
- `year = NULL` picks the nearest year from 2017 backwards matching each run
  period's start day-of-week (design days use 2017); `tz` defaults to `"UTC"`.
- `day_type` is case-insensitive with trailing `"s"` stripped; `"SpecialDay"`
  expands to `DesignDay + CustomDay + Holiday`, while `"NormalDay"` expands to
  `Weekday + Weekend` only.
- `period`: `Date` matches month + day (year ignored); `POSIXt` matches
  month + day + hour + minute.
- See `references/gotchas.md` #30 for the EnergyPlus `24:00:00` midnight shift.

### `tabular_data()`

```r
# EplusSql also accepts case = "auto"; Group/Param accept which = NULL
tabular_data(
  report_name = NULL, report_for = NULL, table_name = NULL,
  column_name = NULL, row_name = NULL,
  wide = FALSE, string_value = !wide
)
```

- All 5 filters are case-insensitive character vectors.
- `wide = FALSE` returns a single long `data.table` with character `value`.
- `wide = TRUE` returns a **named list** of wide `data.table`s named
  `<report_name>.<report_for>.<table_name>` (with numeric coercion when
  `string_value = FALSE` and ` [units]` suffixes on headers).

## Error, RDD, and MDD files

```r
read_err(path)                                         # keeps "Info" rows (unlike job$errors())
read_rdd(path); read_mdd(path)
rdd_to_load(rdd, key_value, reporting_frequency)       # -> Output:Variable load table
mdd_to_load(mdd, reporting_frequency,
            class = c("Output:Meter", "Output:Meter:MeterFileOnly",
                      "Output:Meter:Cumulative", "Output:Meter:Cumulative:MeterFileOnly"))
```

- Check `attr(err, "successful")` / `attr(err, "terminated")`, or print with
  `print(err, brief = TRUE)`.
- Omitting `key_value` / `reporting_frequency` in `rdd_to_load()` /
  `mdd_to_load()` uses matching columns in `rdd`/`mdd` if present, else `"*"`
  and `"Timestep"`. Valid frequencies (case-insensitive): `"Detailed"`,
  `"Timestep"`, `"Hourly"`, `"Daily"`, `"Monthly"`, `"RunPeriod"`,
  `"Environment"`, `"Annual"`.

## Saving and restoring jobs (`save_job`, `read_job`)

```r
save_job(x, path = NULL, overwrite = FALSE, relative = TRUE, hash = TRUE,
         snapshot = TRUE, root = NULL)
read_job(path, validate = TRUE, verify = c("warn", "error", "ignore"))
```

- Works on `EplusJob`, `EplusGroupJob`, and `ParametricJob`. Writes a
  schema-validated JSON manifest (`eplusr-job.json` / `eplusr-group-job.json` /
  `eplusr-parametric-job.json` when `path = NULL`) plus file metadata/checksums
  (SHA-256 / MD5).
- **`snapshot = TRUE` (default) vs `snapshot = FALSE`**:
  - `snapshot = TRUE` copies prepared models into `<stem>_files/model_store/`
    beside the manifest.
  - `snapshot = FALSE` skips `<stem>_files/model_store/` and references
    verified persistent on-disk model paths (`run_path` or `source_path`)
    directly. Aborts with `eplusr_error_job_json_snapshot_required` if any
    active model exists only in a package-managed temporary store, is
    unmaterialized, or fails identity verification. Overwriting a prior
    snapshot manifest with `snapshot = FALSE` leaves existing `<stem>_files/`
    untouched.
  - With `hash = FALSE`, size and mtime are still recorded for metadata-only
    verification, but jobs restored from `hash = FALSE` manifests lack
    cryptographic model identity signatures and must complete a fresh
    successful `$run()` before re-saving with `snapshot = FALSE`.
- **`root = NULL` (project-root relative paths)**: when `relative = TRUE`,
  paths sharing a filesystem root are written with portable `/` separators (and
  host-local EnergyPlus executable paths are omitted). Passing an existing
  directory `root` encodes paths relative to `root` and records the offset from
  `dirname(path)` to `root` in `paths_relative_to` so relocating the whole
  project tree restores cleanly via `read_job()` (ignored when
  `relative = FALSE`).
- Collect background runs with `$status()` before calling `save_job()`.
- `read_job(..., verify)` verifies manifest-referenced model files alongside
  simulation outputs (`"warn"`, `"error"`, or `"ignore"`) and re-initializes
  `data.table`s automatically (no `reload()` needed). `$apply_measure()`
  closures are not serialized (`replayable = FALSE`); restored jobs use their
  stored or referenced models and case tables.
- **Streaming & continuation parity**: `save_job()` / `read_job()` round-trip
  `"skipped"` cases, optional `callback_error` values (backward-compatible with
  legacy v2 manifests lacking `callback_error`), and jobs whose `.sql` or other
  outputs were pruned inside `on_finish` with zero spurious verification errors
  under `verify = "error"`. Restored jobs support direct continuation via
  `job$run(..., skip = job$status()$job_status$status == "completed")`.
