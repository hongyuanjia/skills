# Gotchas

Broken-vs-fixed catalog for every subtle eplusr trap, verified against source.

## Table of contents
- [R6 reference semantics and cloning](#r6-reference-semantics-and-cloning)
- [Indexing and field lookup (`$`, `[[`, `IdfObjects`)](#indexing-and-field-lookup---idfobjects)
- [Editing (`$add`, `$set`, `$drop`, `NULL` vs `NA`, formulas, `TRUE`/`FALSE`)](#editing-add-set-drop-null-vs-na-formulas-truefalse)
- [Saving and external file dependencies](#saving-and-external-file-dependencies)
- [Jobs, parametric studies, and `.err` files](#jobs-parametric-studies-and-err-files)
- [SQLite / DuckDB and `report_data()` / `tabular_data()`](#sqlite--duckdb-and-report_data--tabular_data)
- [Weather files (`Epw`)](#weather-files-epw)
- [Schedules, geometry, viewer, and transition](#schedules-geometry-viewer-and-transition)
- [EnergyPlus library API, sessions, and plugins](#energyplus-library-api-sessions-and-plugins)

## R6 reference semantics and cloning

**1. Assigning an `Idf` or `Epw` creates an alias, not a copy.**
```r
idf2 <- idf; idf2$set(Building := list(North_Axis = 90))          # mutates `idf` too!
idf2 <- idf$clone(); idf2$set(Building := list(North_Axis = 90))  # independent copy
```

**2. `==` compares internal UUIDs, not model contents.**
Two `read_idf(path)` calls produce `idf1 == idf2 -> FALSE`. Every edit rotates
UUID; deleting an object invalidates previously held `IdfObject`/`IdfObjects`.

**3. Call `reload()` on the parent `Idf` after `readRDS()`, not on `IdfObject`.**
No `reload.IdfObject` or `reload.IdfObjects` method exists (hits no-op
`reload.default`). `read_job()` does not need `reload()`.

## Indexing and field lookup (`$`, `[[`, `IdfObjects`)

**4. `idf$Class` returns `IdfObject` for unique classes and `IdfObjects` otherwise.**
```r
idf$Building             # IdfObject (unique-object class)
idf$Material             # IdfObjects (lazy collection, even with 1 object!)
idf$NonExistent          # NULL (no error)
```

**5. Exact-case vs case-insensitive matching traps.**
```r
idf$object("wd10")                 # OK (case-insensitive)
idf$Material$wd10                  # NULL! IdfObjects $ / [[ / slice() are EXACT-CASE
idf$Material$WD10                  # OK

mat$specific_heat                  # NULL! IdfObject $ requires EXACT CASE (standard or _)
mat$Specific_Heat                  # OK
mat[["Specific_Heat"]]             # NULL! IdfObject [[ requires exact-case STANDARD name (spaces)
mat[["Specific Heat"]]             # OK
mat$value("specific_heat")         # OK (case-insensitive & underscore-style)
```

**6. `idf[["Building"]] <- obj` fails while `idf$Building <- obj` works.**
`[[<-.Idf` does not auto-wrap a single `IdfObject` into a list for unique
classes; use `idf$Building <- obj` or `idf[["Building"]] <- list(obj)`.

## Editing (`$add`, `$set`, `$drop`, `NULL` vs `NA`, formulas, `TRUE`/`FALSE`)

**7. `NA` is rejected in `$add()`, `$set()`, and `$update()`; use `NULL` to clear.**
```r
idf$set(WD10 = list(Thermal_Absorptance = NA))                     # ERROR
idf$set(WD10 = list(Thermal_Absorptance = NULL))                   # resets to IDD default
idf$set(WD10 = list(Thermal_Absorptance = NULL), .default = FALSE) # clears to blank
```
Similarly, when round-tripping `$to_table(..., string_value = FALSE)` into
`$update()`, filter to only the modified rows first so untouched blank fields
(`NA` list elements) are not passed back.

**8. `obj$Field <- NULL` and `obj$set(Field = NULL)` behave differently.**
`$<-.IdfObject` and `[[<-.IdfObject` use `.default = FALSE, .empty = FALSE`
(blank/trim), whereas `obj$set(Field = NULL)` uses `.default = TRUE` (resets to
IDD default).

**9. `$set(field = NULL)` leaves a hole; use `$drop()` to remove repeated/extensible slots.**
```r
idf$set(Wall1 = list("Layer 2" = NULL))   # leaves Layer 2 blank -> invalid!
idf$drop(Wall1 = "Layer 2")               # deletes Layer 2 and shifts Layer 3..4 forward
```
For multi-field extensible groups (e.g. `Vertex 1 X/Y/Z-coordinate`), drop all
fields of the group together.

**10. Formula updaters on autosized or blank numeric fields receive `NA_real_`.**
In `idf$set(Class := list(Num_Field = ~ . * 1.1))`, `"Autosize"`,
`"Autocalculate"`, or blank numeric fields arrive as `NA_real_` (arithmetic
yields `NA`, which is rejected). Updaters also cannot return `NULL`, `logical`,
or `units`.

**11. `TRUE`/`FALSE` only work on Yes/No choice fields.**
Using `TRUE`/`FALSE` on non-Yes/No fields aborts (`"dots_logical_choice"`).

**12. `Version` can never be edited or deleted.**
Even under `without_checking()` or `.force = TRUE`. Use `transition()`.

**13. `IdfObject$ref_to_object()` and `$ref_to_node()` ignore the `object` filter.**
Filter via `class`/`group` or call `idf$object_relation()` instead.

## Saving and external file dependencies

**14. `Idf$save()` defaults to `copy_external = TRUE` in code (docs say `FALSE`).**
Saving to a new directory copies linked external files (`Schedule:File`, FMUs)
and rewrites paths to relative basenames. Pass `copy_external = FALSE` to keep
absolute paths instead.

**15. `Idf$run()` defaults to `copy_external = FALSE`; `run_idf()`/`run_multi()` never copy external files.**
Pass `copy_external = TRUE` to `$run()` when running models with external file
links into a different `dir`. In `param$save(..., separate = FALSE)`,
`copy_external` is silently forced to `FALSE`.

## Jobs, parametric studies, and `.err` files

**16. Unsaved `Idf` / `Epw` objects cannot be passed to jobs or transitions.**
Save with `idf$save(path, overwrite = TRUE)` before `eplus_job()`, `group_job()`,
`param_job()`, `transition()`, or `version_updater()`.

**17. `download_eplus()`, `run_idf()`, and `run_multi()` have required arguments with no defaults.**
Pass `dir` explicitly to `download_eplus()`, and pass `weather` (`NULL` for
design-day-only) and `output_dir` (`NULL` for `dirname(model)`) to `run_idf()`
and `run_multi()`.

**18. `job$errors()` strips `"Info"` messages by default; `read_err()` keeps them.**
Call `job$errors(info = TRUE)` when informational messages are needed.

**19. `$param(..., .names)` names *parameters*, while `.case_names` (and `$apply_measure(..., .names)`) name *cases*.**
```r
# WRONG: 1 parameter, 3 names -> aborts!
param$param(Lights := list(Lighting_Level = c(600, 900, 1200)), .names = c("led", "mid", "base"))

# RIGHT: .names names the parameter; .case_names (or $models(names = ...)) names the cases
param$param(
  Lights := list(Lighting_Level = c(600, 900, 1200)),
  .names      = "lighting_w",
  .case_names = c("led", "mid", "base")
)
# Or rename afterward in O(1) RAM without loading IDFs (returns invisible self):
param$models(names = c("led", "mid", "base"))
param$weathers(names = c("chicago", "sf"))
```

**20. Leave saving out of `$apply_measure()` and return `idf`.**
```r
bad_measure <- function(idf, x) { idf$set(...); idf$save("out.idf") } # returns path!
ok_measure  <- function(idf, x) { idf$set(...); idf }                 # returns Idf
```

**21. `param$seed()` and `param$models()` return detached clones; `param$seed(new = ...)` invalidates existing cases.**
Editing the returned clone leaves the job unchanged. Replacing the seed marks
existing parametric models stale until `$param()` or `$apply_measure()` is rerun.

**22. `save_job()` requires finished, collected jobs.**
After `wait = FALSE`, call `job$status()` once finished before `save_job()`.

**23. `EPLUSR_EPLUS_VERSIONS` requires exact `major.minor.patch` strings, and `EPLUSR_STRICT=true` hides default installs.**
Partial versions such as `"25.1"` abort (`eplusr_error_invalid_eplus_versions`);
pass exact strings (e.g. `"24.2.0,25.1.0"`). Disallowed versions abort with
`eplusr_error_eplus_version_not_allowed` across discovery, `install_eplus()` /
`download_eplus()` / `uninstall_eplus()`, and `callr` workers (while
`is_avail_eplus()` returns `FALSE`). Prefer absolute paths in
`EPLUSR_EPLUS_DIRS` and `EPLUSR_CACHE_DIR`.

**24. `install_eplus(..., cache = TRUE)` requires passing `cache` by name and rejects non-`NULL` `dir`.**
`cache = FALSE` is placed after `...` to preserve v0.18.0 positional
compatibility (likewise in internal `install_eplus_from_file(..., cache = FALSE, force = FALSE)`).
```r
install_eplus("25.1.0", FALSE, NULL, FALSE, TRUE, TRUE)        # WRONG: 6th arg goes to `...`!
install_eplus("25.1.0", cache = TRUE)                          # OK (implies portable = TRUE, local = TRUE; E+ >= 8.8)
install_eplus("25.1.0", dir = "~/ep", cache = TRUE)            # ERROR: `dir` must be NULL with `cache = TRUE`
```

**25. `sync_eplus()` enforces exact `major.minor.patch`, checks set equality with `.eplus-version`, and skips Tier 4 defaults.**
Partial versions (e.g. `"25.1"`) abort; if both `ver` and an upward-discovered
`.eplus-version` exist, they must declare the exact same set of versions
(`eplusr_error_eplus_version_mismatch`). Resolution checks Tiers 1–3 only
(explicit, `EPLUSR_EPLUS_DIRS`/`eplusr.eplus_dirs`, global cache) without
falling back to Tier 4 system defaults, installing missing versions into the
cache when `install = TRUE` (or aborting with `eplusr_error_sync_eplus_missing`
when `install = FALSE`).

**26. `export_eplus()` never mutates the source/cache, and `"python_stdlib"` disables `PythonPlugin:*` and `eplus_plugin()`.**
`dir` must not overlap the source installation or `eplus_cache("dir")`; pass
`strip = NULL` (or `character()`) for a full copy. Because `export_eplus()`
does not inspect simulation models, callers must verify their models do not use
`PythonPlugin:*` objects or `eplus_plugin()` before adding `"python_stdlib"`
(which removes `python_standard_lib/` & `python_lib/` while preserving
`pyenergyplus/` and `libpython*`/`python*.dll`).

**27. Non-default `output` profiles separate `readvars` execution from file retention and enforce latest-run inventory checks.**
`output = "minimal"` (`.sql`, `.err`, `.rdd`, `.mdd`) and `"bare"` (`.sql`,
`.err`) skip `ReadVarsESO` and `HVAC_Diagram` by default. Passing
`readvars = TRUE` with `output = "minimal"` runs `ReadVarsESO` without keeping
CSVs unless `"csv"`/`"variable"`/`"meter"` is also in `output`. Strict readers
(`$report_data()`, `$errors()`, `$locate_output(strict = TRUE)`) reject stale
files left in `output_dir` from earlier runs when omitted from the latest
profile.

**28. `save_job(..., snapshot = FALSE)` requires verified persistent on-disk models.**
Unmaterialized parametric cases or jobs whose active models only live in
package-managed temporary stores abort with
`eplusr_error_job_json_snapshot_required`. Jobs restored from `hash = FALSE`
manifests lack cryptographic model signatures and must complete a fresh
successful `$run()` before re-saving with `snapshot = FALSE`.

**28a. `on_finish` under `wait = FALSE` follows `mirai`-style closure constraints, discards return values, and needs `unlink(..., expand = FALSE)` on Windows.**
When `wait = FALSE`, `on_finish` is validated and lexically frozen upfront —
use explicit `pkg::fn()` calls for non-base packages and never capture live
connections, external pointers, or EnergyPlus handles. Return values are always
discarded (write results to disk inside the callback). When pruning
`case$files`, pass `expand = FALSE` to `unlink()` so Windows paths containing
brackets are never glob-expanded; `case$files` excludes inputs (`idf`, `epw`,
`imf`, `resource`) and sibling cases' files automatically.

**28b. `skip` is explicit (no implicit content-hash invalidation) and character case names are R6-only.**
`eplusr` never computes hidden content-hash dependency graphs — use `eplustar`
with `targets` for automatic DAG invalidation across models, weather, and R
code. Passing character case names to `skip` works on `EplusGroupJob$run()` and
`ParametricJob$run()`, but aborts on `run_multi()` (which has no named case
registry; pass logical, integer, or `function(case)` instead).

## SQLite / DuckDB and `report_data()` / `tabular_data()`

**29. SQL reads require `install_duckdb_sqlite()` once per environment.**

**30. `report_data()` includes sizing/design days and shifts `24:00:00` to next day `00:00:00`.**
Filter with `environment_name` or `day_type`, and use `all = TRUE` +
EnergyPlus's `day_type`/`month`/`day`/`hour` columns instead of `weekdays(datetime)`.
Note `day_type = "NormalDay"` matches `Weekday + Weekend` only (excludes `Holiday`).

**31. `tabular_data(wide = TRUE)` returns a named *list* of `data.table`s.**
Extract with `[[1L]]` or by `<report_name>.<report_for>.<table_name>`. Long
format (`wide = FALSE`) always returns character `value`.

## Weather files (`Epw`)

**32. `Epw$abnormal_data(type = "all")` errors — pass `type = "both"`.**

**33. `Epw$make_na()` and `Epw$fill_abnormal()` default to `FALSE, FALSE`.**
```r
epw$fill_abnormal()                                    # NO-OP!
epw$fill_abnormal(missing = TRUE, out_of_range = TRUE) # actually fills
```

**34. `Epw$save()` requires a `.epw` extension; `Epw$add_unit()` needs optional `units`.**

**34a. `WEATHER_DB` is no longer bundled in `sysdata.rda` (`>= 0.19.0`).**
`download_weather()` downloads and caches `weather_db.parquet` (verified via
`.sha256`) in `tools::R_user_dir("eplusr", "cache")` on first use. Pass
`update = TRUE` to refresh the cache, or set
`options(eplusr.weather_db_url = "<mirror URL or local .parquet path>")` for
restricted/offline environments.

## Schedules, geometry, viewer, and transition

**35. Reversed argument order: `schedule_compact(parent, name)` vs `IdfScheduleCompact$new(object, parent)`.**

**36. `Schedule:Compact$extract(timestep = ...)` rejects `"sec"`/`"secs"` strings (even `"60 secs"`).**
Use minute or hour strings (`"15 mins"`, `"1 hour"`) or `"auto"`.

**37. `IdfGeometry$area(net = FALSE)` returns gross area; `net = TRUE` returns net area.**
(Roxygen text is swapped; implementation is correct.)

**38. Swapped argument order: `transition(idf, ver, keep_all, save, dir)` vs `version_updater(idf, ver, dir, keep_all)`.**

**39. Legacy `rgl` 3D viewer (`Idf$view()`, `IdfGeometry$view()`, `idf_viewer()`, `IdfViewer`) is deprecated in `0.19.0` (removal in `0.20.0`).**
Interactive 3D visualization is moving to standalone `eplusviz` (`$view()` will
delegate to `eplusviz` in `0.20.0`); use `IdfGeometry$as_list()` + `$uuid()`
for read-only geometry extraction. Meanwhile, `IdfViewer$show()` ignores `space`
and `width`, and headless snapshots under `rgl::rgl.useNULL()` need
`webshot = TRUE` (`webshot2` + `chromote` + Chrome). Note also that
`with_speed()` (-> `without_checking()`), `hvac_diagram()` (-> `HVAC_Diagram()`),
and `eplusr_option(autocomplete)` are scheduled for removal in `0.20.0`.

## EnergyPlus library API, sessions, and plugins

**40. Install `rdyncall (>= 0.10.3)` from CRAN, and keep it unloaded before calling `eplus_api()` / `eplus_session()` / `backend = "api"`.**
`rdyncall` remains optional for ordinary IDF/CLI workflows. eplusr verifies
`rdyncall` in an isolated subprocess and aborts if already loaded unchecked.

**41. `sess$step()` takes a named numeric vector; in `sess$predict()`, lists must have `length == horizon` (use a bare named numeric vector or `NULL` for constant-action shorthand).**
```r
sess$step(action = list(cool_sp = 23))                               # ERROR!
sess$step(action = c(cool_sp = 23))                                  # OK
sess$predict(branches = list(b = list(cool_sp = 23)), horizon = 8L)  # ERROR! (list length != 8)
sess$predict(branches = list(b = c(cool_sp = 23)), horizon = 8L)     # OK (constant across all 8 steps)
sess$predict(branches = list(hold = NULL), horizon = 8L)             # OK (hold prior action for 8 steps)
```

**42. `eplus_plugin()` managed trends start empty and commit *after* `end_zone_timestep_after_zone_reporting`.**
Calling `get_trend_average(state, h_tr, k)` before `k` steps have committed
aborts (`count > valid_count`). Track a step counter in `plugin$data` and guard
reads with `if (plugin$data$steps >= k)`.

**43. Direct `eplus_api("9.4")` is rejected; `export_eplus_plugin()` only supports `26.1`–`26.2` and rejects `trends`.**
Run EnergyPlus 9.4 through `backend = "api"`, `eplus_plugin()`, or
`eplus_session()`. Declare output variables in the IDF for exported plugins.
