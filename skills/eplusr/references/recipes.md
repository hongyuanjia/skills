# Recipes — idiomatic end-to-end eplusr workflows

Worked patterns covering modeling, simulation, parametric studies, weather,
geometry, schedules, version upgrades, live control, and package-backend usage.

## Table of contents
- [1. Audit, batch-modify via table, validate, and save an IDF](#1-audit-batch-modify-via-table-validate-and-save-an-idf)
- [2. Run a simulation, check errors, and extract tidy SQL & tabular outputs](#2-run-a-simulation-check-errors-and-extract-tidy-sql--tabular-outputs)
- [3. Add Output:Variable requests directly from an RDD file](#3-add-outputvariable-requests-directly-from-an-rdd-file)
- [4. Parametric design + multi-climate sweep (`ParametricJob`)](#4-parametric-design--multi-climate-sweep-parametricjob)
- [5. Programmatic `Schedule:Compact` creation and verification](#5-programmatic-schedulecompact-creation-and-verification)
- [6. Window-to-Wall Ratio (WWR) audit by orientation (`IdfGeometry`)](#6-window-to-wall-ratio-wwr-audit-by-orientation-idfgeometry)
- [7. Weather file QA/QC and temperature offset (`Epw`)](#7-weather-file-qaqc-and-temperature-offset-epw)
- [8. Upgrade a legacy IDF across EnergyPlus versions (`transition`)](#8-upgrade-a-legacy-idf-across-energyplus-versions-transition)
- [9. Live MPC lookahead control with `eplus_session()` + `$predict()`](#9-live-mpc-lookahead-control-with-eplus_session--predict)
- [10. Using `eplusr` cleanly inside another R package](#10-using-eplusr-cleanly-inside-another-r-package)
- [11. Pin, cache, and export EnergyPlus for reproducible projects / CI](#11-pin-cache-and-export-energyplus-for-reproducible-projects--ci)
- [12. Streaming large batches with bounded disk, `env`, and crash-safe `skip`](#12-streaming-large-batches-with-bounded-disk-env-and-crash-safe-skip)

## 1. Audit, batch-modify via table, validate, and save an IDF

Use `$set(Class := list(...))` with formula updaters for uniform edits, or
`$to_table()` -> filter/mutate -> `$update()` for conditional batch edits:

```r
library(eplusr)
library(data.table)

idf <- read_idf(path_eplus_example("26.2", "5ZoneAirCooled.idf"))

# Clone before branching so the original stays untouched
mod <- idf$clone()

# Batch edit all Material objects with a formula updater
mod$set(Material := list(Conductivity = ~ . * 0.85))

# Conditional edit via table round-trip: reduce Lighting Level by 20%
# Filter to target rows first ($update() rejects NA from untouched blank fields)
dt_lights <- mod$to_table(class = "Lights", string_value = FALSE)[field == "Lighting Level"]
dt_lights[, value := lapply(value, \(x) x * 0.8)]
mod$update(dt_lights)

# Check edited objects (inspect mod$validate() for any pre-existing model issues)
stopifnot(mod$Lights$is_valid())
out_idf <- file.path(tempdir(), "5Zone_retrofitted.idf")
mod$save(out_idf, overwrite = TRUE)
```

## 2. Run a simulation, check errors, and extract tidy SQL & tabular outputs

```r
library(eplusr)

# Install DuckDB sqlite extension once per environment:
# install_duckdb_sqlite()

epw_path <- path_eplus_weather("26.2", "USA_IL_Chicago-OHare.Intl.AP.725300_TMY3.epw")
out_dir  <- file.path(tempdir(), "sim_base")

job <- mod$run(epw_path, dir = out_dir)

# Inspect warnings/severe/fatal errors (info = FALSE by default)
err <- job$errors()
if (!isTRUE(attr(err, "successful"))) {
  stop("EnergyPlus failed:\n", paste(capture.output(print(err)), collapse = "\n"))
}

# Discover available SQL variables, then push filters into DuckDB
# (5ZoneAirCooled.idf reports "Zone Air Temperature"; see Recipe 3 to add more)
dict <- job$report_data_dict()
target_vars <- dict[grepl("Zone Air Temperature", name, ignore.case = TRUE)]

temp_dt <- job$report_data(
  key_value        = target_vars,          # passes (key_value, name) pairs cleanly
  environment_name = "RUN PERIOD 1",       # exclude sizing / design days
  all              = TRUE                  # include day_type, month, hour, reporting_frequency
)

# Extract formatted tabular report as numeric wide data.table
end_uses <- job$tabular_data(
  report_name = "AnnualBuildingUtilityPerformanceSummary",
  table_name  = "End Uses",
  wide        = TRUE
)[[1L]]
```

## 3. Add Output:Variable requests directly from an RDD file

```r
rdd <- job$read_rdd()
sel <- rdd[grepl("^Zone (Mean Air Temperature|Air Relative Humidity)$", variable)]

to_add <- rdd_to_load(sel, key_value = "*", reporting_frequency = "Hourly")
mod$load(to_add)
mod$save(overwrite = TRUE)
```

For meters, pair `job$read_mdd()` with
`mdd_to_load(sel_mdd, reporting_frequency = "Monthly", class = "Output:Meter")`.

## 4. Parametric design + multi-climate sweep (`ParametricJob`)

Remember: `$param(..., .names)` names **parameters (columns)** (length = number
of parameters), while `.case_names` (or lightweight `$models(names = ...)`)
names the generated **cases**; `$apply_measure(..., .names)` names **cases**
directly.

```r
library(eplusr)

# Configure worker concurrency once at script top
eplusr_option(num_parallel = 4L)

seed_path <- file.path(tempdir(), "seed.idf")
idf$save(seed_path, overwrite = TRUE)

param <- param_job(seed_path, epw_path)

# Option A: Fast Seed-Delta field sweep (5ZoneAirCooled Lights use Lighting_Level)
param$param(
  Lights := list(Lighting_Level = c(600, 900, 1200)),
  .names      = "lighting_w",              # 1 parameter -> 1 parameter name
  .case_names = c("led", "mid", "base")    # 3 cases -> 3 model case names
)

# Option B: Structural measure (switch Lights to Watts/Area and sweep LPD)
# set_lpd <- function(idf, lpd) {
#   idf$set(Lights := list(
#     Design_Level_Calculation_Method = "Watts/Area",
#     "Watts per Floor Area"          = lpd
#   ))
#   idf
# }
# param$apply_measure(set_lpd, lpd = c(6, 9, 12), .names = c("led", "mid", "base"))

# Add multiple climates -> Cartesian product (3 models x 2 climates = 6 run cases)
param$weathers(
  epws  = c(
    path_eplus_weather("26.2", "USA_IL_Chicago-OHare.Intl.AP.725300_TMY3.epw"),
    path_eplus_weather("26.2", "USA_CA_San.Francisco.Intl.AP.724940_TMY3.epw")
  ),
  names = c("chicago", "sf")
)

param$run(dir = file.path(tempdir(), "param_out"), output = "minimal")

# Persist completed study with checksums (add snapshot = FALSE, root = ... when
# referencing existing on-disk models across a project directory)
save_job(param, file.path(tempdir(), "param_out", "study.json"), overwrite = TRUE)

# Join run-case metadata (parameters + climate) onto EUI results
cases <- param$cases("run")
eui <- param$tabular_data(
  report_name = "AnnualBuildingUtilityPerformanceSummary",
  table_name  = "Site and Source Energy",
  row_name    = "Total Site Energy",
  column_name = "Energy Per Total Building Area",
  wide        = TRUE
)[[1L]]
summary_dt <- merge(cases, eui, by = c("index", "case"))
```

## 5. Programmatic `Schedule:Compact` creation and verification

```r
sch <- schedule_compact(mod, "Custom_Occ", new = TRUE)
sch$type_limits("Fraction")
sch$set(
  c("weekday", "summerdesignday") := list(
    ..7 = 0.0, "9:00" = 0.8, ..17 = 1.0, "19:00" = 0.3, ..24 = 0.0
  ),
  allotherdays := list(..24 = 0.0)
)

stopifnot(sch$is_valid())
hourly_profile <- sch$extract(daytype = "compact", timestep = "1 hour")
```

## 6. Window-to-Wall Ratio (WWR) audit by orientation (`IdfGeometry`)

```r
library(data.table)

geom  <- idf$geometry()
areas <- geom$area(net = FALSE)           # gross wall & window areas
azim  <- geom$azimuth()

surf <- merge(areas, azim[, .(id, azimuth)], by = "id")
surf[, facade := fifelse(
  azimuth >= 315 | azimuth < 45,  "North",
  fifelse(azimuth < 135, "East",
  fifelse(azimuth < 225, "South", "West"))
)]

wwr <- surf[type %in% c("Wall", "Window"), .(
  wall_area   = sum(area[type == "Wall"]),
  window_area = sum(area[type == "Window"])
), by = facade][, wwr := window_area / wall_area][]
```

## 7. Weather file QA/QC and temperature offset (`Epw`)

```r
epw <- read_epw(epw_path)$clone()

# 1. Inspect abnormal values (type = "both", NOT "all")
abn <- epw$abnormal_data(cols = c("dry_bulb_temperature", "relative_humidity"), type = "both")

# 2. Fill missing & out-of-range values using EnergyPlus rules (args default to FALSE!)
epw$fill_abnormal(missing = TRUE, out_of_range = TRUE)

# 3. Create a +2 C warming scenario
dt <- epw$data(update = TRUE)
dt[, dry_bulb_temperature := dry_bulb_temperature + 2.0]
epw$set(dt)
epw$comment2("Adjusted +2.0 C dry-bulb temperature")
epw$save(file.path(tempdir(), "chicago_plus2C.epw"), overwrite = TRUE)
```

## 8. Upgrade a legacy IDF across EnergyPlus versions (`transition`)

```r
old_idf <- read_idf("legacy_v88.idf")
new_idf <- transition(old_idf, ver = "26.2", keep_all = FALSE, save = FALSE)
new_idf$validate()
new_idf$save("upgraded_v262.idf", overwrite = TRUE)
```

## 9. Live MPC lookahead control with `eplus_session()` + `$predict()`

```r
# Keep rdyncall unloaded beforehand; eplusr loads and verifies it automatically.
sess <- eplus_session(
  model     = seed_path,
  weather   = epw_path,
  eplus     = "26.2",
  variables = list(t_zone = c("Zone Mean Air Temperature", "SPACE1-1")),
  actuators = list(cool_sp = c("Zone Temperature Control", "Cooling Setpoint", "SPACE1-1")),
  record    = TRUE,                      # required for $predict()
  dir       = file.path(tempdir(), "live_mpc")
)
on.exit(sess$close(), add = TRUE)

obs <- sess$initialize()

# Compare candidate cooling policies over 8 zone steps without advancing live state.
# Branches accept constant-action shorthands (`c(...)`, `NA_real_`, `NULL`),
# lists of exact length `horizon`, or 2-arg policy functions.
pred <- sess$predict(
  branches = list(
    hold = NULL,
    sp23 = c(cool_sp = 23),
    sp26 = function(o, st) list(action = c(cool_sp = 26), state = st)
  ),
  horizon = 8L
)

# Apply chosen action (named numeric vector) to the live session and advance
obs <- sess$step(action = c(cool_sp = 23), n = 1L)
```

## 10. Using `eplusr` cleanly inside another R package

- Declare `Imports: eplusr` in `DESCRIPTION` and `@importFrom eplusr ...` in
  roxygen. Scope any temporary option changes with `with_option()` /
  `with_silent()` / `without_checking()`.
- Clone caller-supplied `Idf` / `Epw` objects before mutating unless in-place
  mutation is explicitly documented.
- Check `is_avail_eplus(ver)` before launching simulations and guide users to
  `install_eplus(..., cache = TRUE)` / `sync_eplus()` / `use_eplus()` when
  absent.
- Keep `rdyncall`, `rgl`, `decido`, and `units` in `Suggests` unless strictly
  required.

```r
scale_material_thickness <- function(idf, factor) {
  out <- idf$clone()
  eplusr::with_silent({
    out$set(Material := list(Thickness = ~ . * factor))
  })
  out
}
```

## 11. Pin, cache, and export EnergyPlus for reproducible projects / CI

Create a `.eplus-version` file at the project root (one exact
`major.minor.patch` per line; blank lines and `#` comments ignored):

```text
# .eplus-version
25.1.0
```

Then synchronize in R (searches upward from `path = "."`, resolves Tiers 1–3
without Tier 4 defaults, installs missing versions into `eplus_cache("dir")`,
and locks `EPLUSR_STRICT`, `EPLUSR_EPLUS_VERSIONS`, and `EPLUSR_EPLUS_DIRS` for
child `callr` workers):

```r
library(eplusr)

# Install missing pinned version(s) into global cache and lock strict discovery
sync_eplus()

# Inspect cached versions or prune unused ones
eplus_cache("list")
# eplus_cache("clean", "24.2.0")

# In CI / production pipelines: fail fast instead of downloading
# sync_eplus(install = FALSE, strict = TRUE)

# Export a slimmed standalone copy for Docker / offline archives without
# modifying the source or global cache (strip = NULL exports a full copy).
# Only include "python_stdlib" after verifying models do not use
# PythonPlugin:* objects or eplus_plugin().
export_eplus(
  ver   = "25.1.0",
  dir   = file.path(tempdir(), "ep_slim", "EnergyPlus-25-1-0"),
  strip = c("docs", "examples", "weather", "datasets", "gui")
)
```

## 12. Streaming large batches with bounded disk, `env`, and crash-safe `skip`

Keep peak disk usage at $O(\text{num\_parallel})$ across hundreds of cases by
extracting compact metrics inside `on_finish` and immediately pruning heavy
`.sql` files (`unlink(..., expand = FALSE)` for Windows safety), while bounding
per-process threads via `env`:

```r
library(eplusr)

eplusr_option(num_parallel = 8L)

# Use a persistent project directory (not tempdir()) so checkpoints survive crashes/restarts
out_dir     <- "runs/large_sweep"
metrics_dir <- file.path(out_dir, "metrics")
dir.create(metrics_dir, recursive = TRUE, showWarnings = FALSE)

has_metric <- function(case) {
  file.exists(file.path(metrics_dir, paste0(case$name, ".rds")))
}

extract_and_prune <- function(case) {
  if (case$status != "completed" || is.null(case$files$sqlite)) return(NULL)
  sql <- eplusr::eplus_sql(case$files$sqlite)
  dt  <- sql$tabular_data(
    report_name = "AnnualBuildingUtilityPerformanceSummary",
    table_name  = "End Uses",
    wide        = TRUE
  )[[1L]]
  saveRDS(dt, file.path(metrics_dir, paste0(case$name, ".rds")))
  # Delete heavy .sql immediately; eplusr resyncs the case inventory right after
  unlink(case$files$sqlite, expand = FALSE)
}

# Skip cases whose external checkpoint already exists (crash-safe recovery)
param$run(
  dir       = out_dir,
  output    = "bare",                    # keep only .sql and .err
  env       = c(OMP_NUM_THREADS = "1"),  # avoid CPU thread oversubscription
  skip      = has_metric,
  on_finish = extract_and_prune
)

# Persist the job cleanly (pruned .sql files verify with zero warnings/errors)
manifest <- file.path(out_dir, "study.json")
save_job(param, manifest, overwrite = TRUE)

# Later session: restore and reuse both the checkpoint predicate and streaming hook
# (For non-streaming workflows without on_finish extraction, skip = restored$status()$job_status$status == "completed" also works.)
restored <- read_job(manifest, validate = TRUE, verify = "error")
restored$run(
  dir       = out_dir,
  output    = "bare",
  env       = c(OMP_NUM_THREADS = "1"),
  skip      = has_metric,
  on_finish = extract_and_prune
)
```
