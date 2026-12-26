---
name: eplusr
description: >-
  Expert guidance for the eplusr R package (v0.18+) for whole-building energy
  simulation with EnergyPlus. Use whenever working in R with EnergyPlus models
  (.idf/.imf) or IDD schemas, EPW weather files (.epw), single/group/parametric
  EnergyPlus runs, DuckDB SQLite/tabular/error outputs (.sql/.err/.rdd/.mdd),
  Schedule:Compact editing, 3D building geometry or visualization, IDF version
  upgrades, or the experimental EnergyPlus library API, live control sessions,
  and R plugins.
---

# eplusr — EnergyPlus modeling, simulation, and analytics in R

eplusr represents EnergyPlus files as **IDD-validated R6 objects** backed by
relational `data.table`s and returns model tables, weather records, and
SQLite/tabular outputs as tidy `data.table`s. Inspect and mutate models through
schema-aware R6 methods, validate against the exact EnergyPlus IDD, run single,
group, or parametric simulations in parallel, and query `.sql` outputs directly
through DuckDB.

Target version is **0.19.0+** (`R >= 4.2.0`; check `packageVersion("eplusr")`):
- **>= 0.17.0**: case-insensitive class lookup, formula/function updaters in
  `$set()`, multi-weather `ParametricJob$weathers()` and `$cases("run")`,
  `save_job()`/`read_job()`, `units` in `Suggests`.
- **>= 0.18.0**: DuckDB SQLite backend (`install_duckdb_sqlite()`), `$drop()`,
  `$reorder()`, `TRUE`/`FALSE` aliases for Yes/No choice fields.
- **>= 0.19.0**: `IdfObjects` lazy collections, `EPLUSR_*` cross-process
  discovery env vars, global EnergyPlus cache (`install_eplus(..., cache = TRUE)`,
  `eplus_cache()`), `.eplus-version` project sync (`sync_eplus()`), exact
  version parsing (`parse_eplus_ver()`, `is_eplus_ver(..., exact = TRUE)`),
  portable slimmed export (`export_eplus()`), simulation `output` profiles
  (`"default"`/`"minimal"`/`"bare"`/custom), `save_job(..., snapshot, root)`,
  `EplusGroupJob$version()`, on-demand `download_weather(..., update = FALSE)`
  cache with `options(eplusr.weather_db_url = ...)` (bundled `WEATHER_DB`
  offloaded), `IdfGeometry$as_list()` read-only geometry export and
  `IdfGeometry$uuid()` parent-sync revision ID, legacy `rgl` 3D viewer
  deprecation (planned removal in `0.20.0`, replaced by `eplusviz`), and
  experimental `eplus_api()` / `eplus_session()` / `eplus_plugin()` /
  `export_eplus_plugin()` with `backend = "api"` requiring CRAN
  `rdyncall (>= 0.10.3)`.
- **>= 0.20.0 (dev)**: streaming batch execution (`on_finish` per-case hook with
  output-only `case$files`, automatic post-hook disk inventory resync, and
  error isolation into `callback_error`), explicit case skipping (`skip`
  accepting logical/integer/case names/predicate, evaluated upfront before
  materialization), content-idempotent `JobModelStore` materialization
  (unchanged `.idf` files preserve `mtime`), per-call subprocess `env`
  forwarding across CLI and `callr` workers (`NA_character_` unsets), and
  `save_job()`/`read_job()` persistence parity for `"skipped"` cases and
  `callback_error`.

## Check environment and scope options

1. **EnergyPlus discovery** — reading, editing, and pure-R `transition()` need
   only the IDD (from installed EnergyPlus or `use_idd(ver, download = "auto")`).
   Running simulations needs an EnergyPlus version matching `idf$version()`.
   Check with `avail_eplus()` (or register via `locate_eplus(dirs = ...)` /
   `use_eplus(path)`). For reproducible or multi-process (`callr`) setups, pin
   exact versions in `.eplus-version` and call `sync_eplus()` (installs missing
   versions via `install_eplus(..., cache = TRUE)` and locks `EPLUSR_STRICT`,
   `EPLUSR_EPLUS_VERSIONS`, and `EPLUSR_EPLUS_DIRS`), or configure `EPLUSR_*`
   env vars directly (see `references/simulation-and-outputs.md` for the
   4-tier discovery precedence, `eplus_cache()`, and `export_eplus()`).
2. **DuckDB SQLite extension** — SQL output methods (`$report_data()`,
   `$tabular_data()`, `$read_table()`, `eplus_sql()`) require DuckDB's `sqlite`
   extension; install once per environment with `install_duckdb_sqlite()`.
3. **Scoped options (`eplusr_option()`)** — `eplusr_option()` is session-wide
   (`verbose_info = TRUE`, `validate_level = "final"`, `view_in_ip = FALSE`,
   `save_format = "asis"`, `cache_idd = FALSE`, `num_parallel = detectCores()`).
   - Inside functions and packages, scope temporary overrides with
     `with_option()`, `with_silent()`, `with_verbose()`, or
     `without_checking()` (replaces deprecated `with_speed()`).
   - Set `eplusr_option()` at the top of a standalone script only when
     explicitly configuring that script (e.g. `num_parallel`, `cache_idd`), and
     note it in one line. Keep `view_in_ip = FALSE` (SI units).

## R6 reference semantics

`Idf`, `IdfObject`, `IdfObjects`, `Epw`, `EplusJob`, `EplusGroupJob`,
`ParametricJob`, and `IdfGeometry` are **R6 reference objects**: mutating
methods modify objects **in place** and rotate internal UUIDs. Always branch
with `$clone()` (deep Copy-on-Write by default):

```r
idf2 <- idf$clone()   # independent copy (`idf2 <- idf` aliases the same model)
```

`EplusJob`, `EplusGroupJob`, `ParametricJob`, `EplusSql`, `Idd`, `IddObject`,
`IdfGeometry`, and `IdfViewer` are `cloneable = FALSE`.

## House style: structured batch edits and direct forms

| Reflex | Direct form |
|---|---|
| `for (o in idf$objects_in_class("Material")) o$set(Roughness = "Smooth")` | `idf$set(Material := list(Roughness = "Smooth"))` or `idf$Material$set(Roughness = "Smooth")` |
| Extract, compute, write back per object | `idf$set(Material := list(Thickness = ~ . * 1.2))` |
| Manual clone/save/`run_idf()` loops | `param_job(idf, epw)` + `$param()` / `$apply_measure()` + `$weathers()` + `$run()` |
| Pull full `$report_data()` then filter in R | Pass `key_value`, `name`, `month`, `hour`, `day_type`, `environment_name` to `$report_data()` |
| Hand-write `Output:Variable` text | `rdd <- job$read_rdd(); idf$load(rdd_to_load(rdd[...], "*", "Hourly"))` |
| Edit raw `Schedule:Compact` fields | `schedule_compact(idf, "MySch")$set(...)` or `$update(dt)` |
| Loop `idf$add()` over rows | Build a load table (`dt_to_load()`) then `idf$load(dt)` / `idf$update(dt)` |
| Parse `.err` with `readLines()` | `job$errors()` or `read_err(path)` |
| Inject `Output:SQLite` manually for jobs | Omit it — `eplus_job()`, `group_job()`, and `param_job()` add `Output:SQLite` and `Output:VariableDictionary` to their snapshots automatically |

## Core mechanics

### Navigating and modifying an `Idf`

Class names match **case-insensitively** with underscores accepted for colons
and spaces (`idf$BuildingSurface_Detailed` == `idf[["BuildingSurface:Detailed"]]`).
- `idf$Class` returns an **`IdfObject`** for unique-object classes
  (`idf$Building`, `idf$Version`), an **`IdfObjects`** lazy collection for
  non-unique classes (`idf$Material`, `idf$Zone`), or `NULL` if absent.
- Editing syntax supports `.()` (`list()` on RHS, `c()` on LHS), `..N` (object
  ID on LHS, field index on RHS), `:=` (class-wide or multi-object edits),
  `..(var)` (unquoting a single class-name variable on LHS), `TRUE`/`FALSE` for
  Yes/No choice fields, `~ .` / `function(x)` updaters in `$set()`, and `NULL`
  to clear/reset fields (`NA` is rejected; use `$drop()` to remove extensible or
  numbered repeated fields and shift later slots forward):

```r
idf$add(Material = list(
  "New_Insul", Roughness = "MediumRough", Thickness = 0.05,
  Conductivity = 0.04, Density = 30, Specific_Heat = 1200
))
idf$set(
  Material := list(Thickness = ~ . * 1.1),
  ..12 = list(roughness = "Smooth", thermal_absorptance = NULL)
)
```

### Simulation and output pipeline

Job constructors require saved local files (`!$is_unsaved()`):

```r
idf$save(file.path(out_dir, "model.idf"), overwrite = TRUE)
job  <- idf$run(epw, dir = out_dir)
err  <- job$errors()
dict <- job$report_data_dict()
ts   <- job$report_data(name = "Zone Air Temperature", environment_name = "RUN PERIOD 1", all = TRUE)
eui  <- job$tabular_data(
  report_name = "AnnualBuildingUtilityPerformanceSummary",
  table_name  = "End Uses",
  wide        = TRUE
)[[1L]]
```

## Which function do I need?

| Task | Function / Method |
|---|---|
| Install / discover / register EnergyPlus | `install_eplus(..., cache = TRUE)`, `download_eplus()`, `avail_eplus()`, `locate_eplus()`, `use_eplus()`, `eplus_config()`, `EPLUSR_*` env vars |
| Manage cache / sync `.eplus-version` / parse versions / export portable E+ | `eplus_cache()`, `sync_eplus()`, `parse_eplus_ver()`, `is_eplus_ver(..., exact = TRUE)`, `export_eplus()` |
| Locate bundled E+ examples / weather / datasets | `path_eplus_example()`, `path_eplus_weather()`, `path_eplus_dataset()` |
| Load or inspect an IDD schema | `use_idd()`, `download_idd()`, `avail_idd()`, `idd_object()`, `idf$definition()` |
| Read or create an IDF | `read_idf()`, `empty_idf()`, `read_idfeditor_copy()` |
| Query objects / search names or values | `idf$Class`, `idf$object()`, `idf$objects_in_class()`, `idf$search_object()`, `idf$search_value()` |
| Trace references / HVAC nodes | `idf$object_relation()`, `idf$objects_in_relation()`, `obj$ref_to_object()`, `obj$ref_by_object()`, `obj$ref_to_node()` |
| Add / edit / duplicate / rename / delete objects | `idf$add()`, `idf$set()`, `idf$dup()`, `idf$rename()`, `idf$del()`, `idf$purge()`, `idf$unique()` |
| Remove extensible / repeated fields & shift | `idf$drop()`, `obj$drop()` |
| Reorder objects inside a class | `idf$reorder(class, object)` |
| Table round-trip editing | `idf$to_table()` -> edit -> `idf$update()`, or `dt_to_load()` -> `idf$load()` |
| Validate model / customize checks | `idf$validate()`, `idf$is_valid()`, `custom_validate()`, `level_checks()`, `without_checking()` |
| Save IDF | `idf$save(path, overwrite = TRUE, copy_external = TRUE)` |
| Run single, group, or low-level simulations | `idf$run()`, `eplus_job()`, `group_job()`, `run_idf()`, `run_multi()`, `energyplus()` (with `output` profiles, `backend`, `env`, plus `on_finish` & `skip` on batch runners) |
| Run parametric + multi-climate sweeps | `param_job()` -> `$param()` / `$apply_measure()` -> `$weathers()` -> `$run(..., on_finish, skip, env)` |
| Save / restore completed jobs | `save_job(..., snapshot, root)`, `read_job(..., verify)`; after `readRDS()` call `reload()` |
| Inspect errors / RDD / MDD & add outputs | `job$errors()`, `read_err()`, `job$read_rdd()`, `rdd_to_load()`, `mdd_to_load()` |
| Query `.sql` time-series & tabular outputs | `job$report_data_dict()`, `job$report_data()`, `job$tabular_data()`, `eplus_sql()`, `install_duckdb_sqlite()` |
| Download / read / clean / edit EPW weather | `download_weather(..., update = FALSE)` (`options(eplusr.weather_db_url = ...)`), `read_epw()`, `epw$data()`, `epw$abnormal_data()`, `epw$fill_abnormal()`, `epw$set()`, `epw$save()` |
| Edit / extract `Schedule:Compact` | `schedule_compact(idf, name)` -> `$type_limits()`, `$set()`, `$update()`, `$extract()`, `$validate()` |
| Extract geometry tables, UUID, areas/angles, or legacy 3D view | `idf$geometry()` (`$as_list()`, `$uuid()`, `$area()`, `$azimuth()`, `$tilt()`, `$convert()`, `$coord_system()`); legacy `rgl` `idf$view()` / `idf_viewer()` (deprecated, removed in `0.20.0` in favor of `eplusviz`) |
| Upgrade IDF version | `transition(idf, ver)` (pure R, v7.2–26.2), `version_updater(idf, ver)` (E+ Fortran binary) |
| Runtime callbacks, live sessions, MPC, R plugins | `eplus_api()`, `backend = "api"`, `eplus_session()` (`$step()`, `$predict()`), `eplus_plugin()`, `export_eplus_plugin()` |

## Top gotchas (full catalog in `references/gotchas.md`)

1. **R6 aliasing**: call `idf$clone()` / `epw$clone()` before branching.
2. **Exact-case vs case-insensitive indexing**: `idf$object("wd10")` is
   case-insensitive, while `idf$Material$WD10` and `mat$Specific_Heat` require
   exact case (`mat[["Specific Heat"]]` requires exact standard name).
3. **`NULL` vs `NA` and `$<-` defaults**: `NA` is rejected in `$set()`/`$add()`;
   `obj$set(F = NULL)` resets to IDD default (`.default = TRUE`), whereas
   `obj$F <- NULL` clears to blank (`.default = FALSE`).
4. **Saved files required**: save modified `Idf`/`Epw` before `eplus_job()`,
   `group_job()`, `param_job()`, `transition()`, or `version_updater()`.
5. **`$param(.names)` vs `.case_names` / `$apply_measure(.names)`**:
   `$param()`'s `.names` names **parameters (columns)** while `.case_names`
   (or lightweight `$models(names = ...)`) names **model cases (rows)**;
   `$apply_measure()`'s `.names` names **cases**.
6. **SQL filters & clock**: run `install_duckdb_sqlite()` once; filter
   `$report_data()` by `environment_name` or `day_type` to exclude design days;
   EnergyPlus `24:00:00` shifts to next day `00:00:00` in POSIXct `datetime`
   (use `all = TRUE` + `day_type`).
7. **`tabular_data(wide = TRUE)` returns a named list** of `data.table`s (`[[1L]]`).
8. **EPW defaults**: `$abnormal_data()` uses `type = "both"` (not `"all"`);
   `$make_na()` and `$fill_abnormal()` default to `FALSE, FALSE`.
9. **`copy_external` mismatch**: `Idf$save()` defaults to `copy_external = TRUE`
   in code; `Idf$run()` defaults to `FALSE`.
10. **Library API**: install CRAN `rdyncall (>= 0.10.3)` and keep it unloaded
    before `eplus_api()` / `eplus_session()` / `backend = "api"`; pass named
    numeric vectors (`c(...)`) to `sess$step()` and constant-action shorthands
    (`c(...)`, `NA_real_`, `NULL`), `length == horizon` lists, or 2-arg
    functions to `sess$predict()`.

## Reference files

Load only the reference matching your task:

- **`references/idf-and-idd.md`** — `Idd`/`IddObject`/`Idf`/`IdfObject`/`IdfObjects`
  querying, relations, `$`/`[[`/`[` dispatch, editing syntax, `$drop()`,
  `$reorder()`, table round-trips, validation, and saving.
- **`references/simulation-and-outputs.md`** — EnergyPlus install/discovery
  (`EPLUSR_*` env vars, 4-tier precedence, strict mode & allowlist,
  `eplus_cache()`, `sync_eplus()`, `export_eplus()`), `EplusJob`,
  `EplusGroupJob`, `run_idf()`/`run_multi()`/`energyplus()`, `output` profiles
  (`"default"`/`"minimal"`/`"bare"`/custom), DuckDB SQLite setup,
  `$report_data()` & `$tabular_data()`, `.err`/`.rdd`/`.mdd`, and
  `save_job(..., snapshot, root)`/`read_job()`.
- **`references/parametric.md`** — `ParametricJob`: `$param()` (Seed-Delta
  patching + parameter `.names` & `.case_names`), `$apply_measure()` (case
  `.names`), `$models()` & `$weathers()` (get & lightweight rename),
  `$cases("run")`, `$seed()`, and output merging.
- **`references/weather-epw.md`** — `download_weather()`, `read_epw()`, `Epw`
  headers, `$data()` calendar alignment, QA/QC, period editing, and saving.
- **`references/schedules.md`** — `IdfScheduleCompact` (`schedule_compact()`,
  `$type_limits()`, `$set()`, `$update()`, `$extract()`, `$validate()`).
- **`references/geometry-and-viewer.md`** — `IdfGeometry` (`$as_list()`,
  `$uuid()`, `$area()`, `$azimuth()`, `$tilt()`, `$convert()`,
  `$coord_system()`) and deprecated legacy `rgl` `IdfViewer` (removed in `0.20.0`,
  replaced by `eplusviz`).
- **`references/transition.md`** — pure-R `transition()` (v7.2–26.2) vs
  Fortran `version_updater()`.
- **`references/api-and-plugins.md`** — experimental `eplus_api()` (v9.4–26.2
  matrix), `backend = "api"`, `eplus_session()` + `$predict()`,
  `eplus_plugin()` managed trends, and `export_eplus_plugin()`.
- **`references/recipes.md`** — 12 verified end-to-end workflows (including
  using `eplusr` inside another R package, reproducible `.eplus-version`
  caching/export, and streaming large batches with `on_finish`, `skip`, and
  `env`).
- **`references/gotchas.md`** — complete broken-vs-fixed pitfall catalog.

## Performance habits

- Batch mutations (`idf$set(Class := list(...))`, `idf$Class$set(...)`, or
  `$to_table()` -> `$update()`) instead of per-object loops.
- Wrap large programmatic assembly in `without_checking({ ... })`, then call
  `idf$validate()` once at the end.
- Prefer `ParametricJob$param()` over `$apply_measure()` for simple field sweeps
  to activate direct Seed-Delta patching; configure `eplusr_option(num_parallel = N)`
  and `cache_idd = TRUE` at the top of batch scripts.
- Push variable and time filters into `$report_data()` / `$tabular_data()` so
  DuckDB filters inside SQLite rather than loading full tables into R.
- Pass `output = "minimal"` (`.sql`, `.err`, `.rdd`, `.mdd`) or `"bare"`
  (`.sql`, `.err`) to `$run()` / `run_idf()` / `run_multi()` in batch studies
  to skip `ReadVarsESO`/`HVAC_Diagram` and avoid moving unwanted output files;
  use `on_finish` to extract compact metrics per case and prune heavy `.sql`
  files immediately (`unlink(case$files$sqlite, expand = FALSE)`) to keep peak
  disk bounded by `num_parallel`, `env = c(OMP_NUM_THREADS = "1")` to avoid
  CPU thread oversubscription, `skip` to resume interrupted batches cleanly, and
  `save_job(..., snapshot = FALSE, root = ...)` when external workflows already
  track on-disk models.

For full manuals and worked articles, see `help(package = "eplusr")` and
`vignette(package = "eplusr")`.
