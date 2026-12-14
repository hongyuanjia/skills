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

**24. Non-default `output` profiles separate `readvars` execution from file retention and enforce latest-run inventory checks.**
`output = "minimal"` (`.sql`, `.err`, `.rdd`, `.mdd`) and `"bare"` (`.sql`,
`.err`) skip `ReadVarsESO` and `HVAC_Diagram` by default. Passing
`readvars = TRUE` with `output = "minimal"` runs `ReadVarsESO` without keeping
CSVs unless `"csv"`/`"variable"`/`"meter"` is also in `output`. Strict readers
(`$report_data()`, `$errors()`, `$locate_output(strict = TRUE)`) reject stale
files left in `output_dir` from earlier runs when omitted from the latest
profile.

**25. `save_job(..., snapshot = FALSE)` requires verified persistent on-disk models.**
Unmaterialized parametric cases or jobs whose active models only live in
package-managed temporary stores abort with
`eplusr_error_job_json_snapshot_required`. Jobs restored from `hash = FALSE`
manifests lack cryptographic model signatures and must complete a fresh
successful `$run()` before re-saving with `snapshot = FALSE`.

## SQLite / DuckDB and `report_data()` / `tabular_data()`

**26. SQL reads require `install_duckdb_sqlite()` once per environment.**

**27. `report_data()` includes sizing/design days and shifts `24:00:00` to next day `00:00:00`.**
Filter with `environment_name` or `day_type`, and use `all = TRUE` +
EnergyPlus's `day_type`/`month`/`day`/`hour` columns instead of `weekdays(datetime)`.
Note `day_type = "NormalDay"` matches `Weekday + Weekend` only (excludes `Holiday`).

**28. `tabular_data(wide = TRUE)` returns a named *list* of `data.table`s.**
Extract with `[[1L]]` or by `<report_name>.<report_for>.<table_name>`. Long
format (`wide = FALSE`) always returns character `value`.

## Weather files (`Epw`)

**29. `Epw$abnormal_data(type = "all")` errors — pass `type = "both"`.**

**30. `Epw$make_na()` and `Epw$fill_abnormal()` default to `FALSE, FALSE`.**
```r
epw$fill_abnormal()                                    # NO-OP!
epw$fill_abnormal(missing = TRUE, out_of_range = TRUE) # actually fills
```

**31. `Epw$save()` requires a `.epw` extension; `Epw$add_unit()` needs optional `units`.**

## Schedules, geometry, viewer, and transition

**32. Reversed argument order: `schedule_compact(parent, name)` vs `IdfScheduleCompact$new(object, parent)`.**

**33. `Schedule:Compact$extract(timestep = ...)` rejects `"sec"`/`"secs"` strings (even `"60 secs"`).**
Use minute or hour strings (`"15 mins"`, `"1 hour"`) or `"auto"`.

**34. `IdfGeometry$area(net = FALSE)` returns gross area; `net = TRUE` returns net area.**
(Roxygen text is swapped; implementation is correct.)

**35. Swapped argument order: `transition(idf, ver, keep_all, save, dir)` vs `version_updater(idf, ver, dir, keep_all)`.**

**36. `IdfViewer$show()` currently ignores `space` and `width`; headless snapshots need `webshot = TRUE`.**
Filter by `zone` or `surface`; under `rgl::rgl.useNULL()`, export PNG with
`webshot = TRUE` (`webshot2` + `chromote` + Chrome).

## EnergyPlus library API, sessions, and plugins

**37. Keep `rdyncall` unloaded before calling `eplus_api()` / `eplus_session()` / `backend = "api"`.**
eplusr verifies `rdyncall` in an isolated subprocess and aborts if already
loaded unchecked.

**38. `sess$step()` takes a named numeric vector; in `sess$predict()`, lists must have `length == horizon` (use a bare named numeric vector or `NULL` for constant-action shorthand).**
```r
sess$step(action = list(cool_sp = 23))                               # ERROR!
sess$step(action = c(cool_sp = 23))                                  # OK
sess$predict(branches = list(b = list(cool_sp = 23)), horizon = 8L)  # ERROR! (list length != 8)
sess$predict(branches = list(b = c(cool_sp = 23)), horizon = 8L)     # OK (constant across all 8 steps)
sess$predict(branches = list(hold = NULL), horizon = 8L)             # OK (hold prior action for 8 steps)
```

**39. `eplus_plugin()` managed trends start empty and commit *after* `end_zone_timestep_after_zone_reporting`.**
Calling `get_trend_average(state, h_tr, k)` before `k` steps have committed
aborts (`count > valid_count`). Track a step counter in `plugin$data` and guard
reads with `if (plugin$data$steps >= k)`.

**40. Direct `eplus_api("9.4")` is rejected; `export_eplus_plugin()` only supports `26.1`–`26.2` and rejects `trends`.**
Run EnergyPlus 9.4 through `backend = "api"`, `eplus_plugin()`, or
`eplus_session()`. Declare output variables in the IDF for exported plugins.
