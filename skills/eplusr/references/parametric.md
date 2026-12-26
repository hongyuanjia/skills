# Parametric Simulations (`ParametricJob`)

Reference for designing, running, saving, and analyzing EnergyPlus parametric
and multi-weather studies with `ParametricJob`.

## Table of contents
- [Creating a `ParametricJob`](#creating-a-parametricjob)
- [Generating cases: `$param()` vs `$apply_measure()`](#generating-cases-param-vs-apply_measure)
- [Multi-weather studies (`$weathers()` and `$cases()`)](#multi-weather-studies-weathers-and-cases)
- [Inspecting, renaming, saving, running, and replacing the seed](#inspecting-renaming-saving-running-and-replacing-the-seed)
- [Collecting and merging outputs](#collecting-and-merging-outputs)

## Creating a `ParametricJob`

```r
param <- param_job(idf, epw)
```

- `idf`: path or saved local `Idf` (`!$is_unsaved()`).
- `epw`: path, saved local `Epw`, vector/list of EPWs, or `NULL` (design-day-only).
- Inherits from `EplusGroupJob` (`cloneable = FALSE`) and injects
  `Output:SQLite` + `Output:VariableDictionary` into its prepared snapshots
  automatically.

## Generating cases: `$param()` vs `$apply_measure()`

**Critical `.names` vs `.case_names` distinction**:
- In **`$param(..., .names, .case_names)`**, `.names` names the **parameters
  (columns)** in `$cases()` — its length must equal the **number of
  parameters**, NOT the number of cases. Use **`.case_names`** to name the
  generated **model cases (rows)** directly (or rename afterward in O(1) RAM
  via `param$models(names = ...)`).
- In **`$apply_measure(measure, ..., .names)`**, `.names` names the **model
  cases (rows)** — parameter column names come from `measure`'s formal argument
  names.

### 1. `$param(..., .names = NULL, .case_names = NULL, .cross = FALSE)` — fast field sweeps

Uses `Idf$set()` syntax (`obj = list(...)`, `.(o1, o2) := list(...)`,
`Class := list(...)`) with value vectors spanning levels:

```r
param$param(
  Material := list(Thickness = c(0.05, 0.10, 0.15)),
  Lights   := list(Lighting_Level = c(600, 900)),
  .names      = c("insul_m", "lights_w"),   # 2 parameters -> 2 parameter names!
  .case_names = "cfg",                      # prefix -> cfg_1..cfg_6 (or length-6 vector)
  .cross      = TRUE                        # 3 x 2 = 6 model cases
)
# Or rename model cases later in place (zero IDF loading, returns invisible self):
param$models(names = paste0("cfg_", seq_len(6)))
```

- `.cross = FALSE` (default): parallel zip (equal vector lengths required).
- `.cross = TRUE`: Cartesian product via `data.table::CJ`.
- `.case_names`: `NULL` -> `case_1..N`; length-1 string with `N > 1` ->
  zero-padded `<prefix>_01..N`; length `N` vector -> case names verbatim
  (uniquified with `_`).
- **Fast path**: when eligible (non-Name, non-reference, non-extensible scalar
  edits in SI mode without external deps), `$param()` applies direct
  **Seed-Delta patching** without full clone + re-validate per case, and marks
  the job `replayable = TRUE` in `save_job()`.

### 2. `$apply_measure(measure, ..., .names = NULL)` — arbitrary transforms

Use `$apply_measure()` for structural edits (adding/deleting objects, swapping
constructions, switching calculation methods, schedule edits, conditional logic):

```r
set_lpd <- function(idf, lpd) {
  idf$set(Lights := list(
    Design_Level_Calculation_Method = "Watts/Area",
    "Watts per Floor Area"          = lpd
  ))
  idf
}

param$apply_measure(
  set_lpd,
  lpd    = c(6, 9, 12),
  .names = c("led", "mid", "base")     # 3 cases -> 3 case names!
)
```

Measure contract:
- At least **2 formal arguments**: `(idf, ...)`. First arg receives a fresh deep
  clone of the seed.
- **Return the modified `Idf`**; leave saving to `ParametricJob` (streams
  models one-by-one into `JobModelStore` in O(1) peak RAM).
- `...` arguments recycle `mapply`-style; expand a Cartesian grid first with
  `data.table::CJ(...)` if needed.
- `.names`: `NULL` -> `<measure_name>_1..N` (`case_1..N` for anonymous
  functions); length-1 string with `N > 1` -> zero-padded `<name>_01..N`;
  length `N` vector -> case names verbatim (uniquified with `_`).

## Multi-weather studies (`$weathers()` and `$cases()`)

```r
param$weathers(
  epws  = c(epw_chicago, epw_miami, epw_seattle),
  names = c("chicago", "miami", "seattle")
)
param$weathers()                             # -> data.table(weather_index, weather_case, epw)
param$weathers(names = c("chi", "mia", "sea")) # rename existing weather cases in place
param$cases("model")                         # -> model parameter cases (read-only)
param$cases("run")                           # -> Cartesian product: model_cases x weather_cases
```

- `$weathers(epws)` preserves existing parametric models, clears prior run
  state, and rebuilds the Cartesian product of run cases. Passing multiple EPWs
  without `$param()`/`$apply_measure()` runs `"seed"` across every weather.
- Run-case naming: 1 weather + models -> `<model_case>`; `> 1` weathers + no
  models -> `<weather_case>`; `> 1` weathers + models ->
  `<model_case>__<weather_case>`.
- `$cases("run")` returns `index`, `case`, `model_index`, `model_case`,
  `weather_index`, `weather_case`, `epw`, plus all parameter columns.

## Inspecting, renaming, saving, running, and replacing the seed

```r
param$version()
param$seed()                                # detached deep clone
param$seed(new = new_idf)                   # replaces seed; marks existing models stale!
param$weather()                             # NULL, single Epw, or named list of Epw/NULL
param$models()                              # returns detached Idf list (loads IDFs from disk)
param$models(names = c("a", "b", "c"))      # lightweight rename in place (zero IDF loading, returns self)
param$weathers(names = c("sf", "golden"))   # lightweight weather rename in place (returns self)
param$save(dir = NULL, separate = TRUE, copy_external = FALSE)
param$run(
  dir = NULL, wait = TRUE, force = FALSE, copy_external = FALSE,
  echo = wait, separate = TRUE, readvars = TRUE, backend = "cli",
  output = "default", on_finish = NULL, skip = NULL, env = NULL
)
```

- `$seed()` and `$models()` (with `names = NULL`) return detached copies;
  editing them leaves the job unchanged. Calling `$models(names = ...)` or
  `$weathers(names = ...)` renames cases in place without loading any IDFs from
  disk, clears prior run state, rebuilds run-case names, and returns `self`
  invisibly (call before `$run()`).
- Replacing the seed via `$seed(new = ...)` clears run state and marks existing
  models stale (`$status()$changed_after == TRUE`) until you re-run `$param()`
  or `$apply_measure()`.
- Keep `separate = TRUE` (default) whenever `copy_external = TRUE` (`$save()`
  forces `copy_external = FALSE` when `separate = FALSE`).
- Avoid materializing `$models()` unnecessarily on hundreds of cases — `$run()`
  streams directly from `JobModelStore`, skips rewriting unchanged destination
  `.idf` files (content-idempotent by size + MD5, preserving `mtime`), and
  supports streaming per-case extraction/pruning (`on_finish`), explicit case
  skipping (`skip`), and subprocess `env` forwarding (e.g.
  `env = c(OMP_NUM_THREADS = "1")`). Pass `output = "minimal"` (`.sql`,
  `.err`, `.rdd`, `.mdd`) or `"bare"` (`.sql`, `.err`) on large sweeps to keep
  disk usage down and skip `ReadVarsESO`/`HVAC_Diagram` by default (see
  `references/simulation-and-outputs.md`).

## Collecting and merging outputs

All `EplusGroupJob` output methods work on `param` with `which = NULL` and
leading `index`, `case` columns:

```r
cases <- param$cases("run")
eui <- param$tabular_data(
  report_name = "AnnualBuildingUtilityPerformanceSummary",
  table_name  = "Site and Source Energy",
  row_name    = "Total Site Energy",
  column_name = "Energy Per Total Building Area",
  wide        = TRUE
)[[1L]]
merged <- merge(cases, eui, by = c("index", "case"))
```

Persist large completed studies with `save_job(param, "study.json")` and reload
later with `read_job("study.json")`. Pass `snapshot = FALSE` (after cases are
materialized/run on disk) to skip `<stem>_files/model_store/`, and
`root = project_dir` when `relative = TRUE` to encode portable paths relative
to a project root (see `references/simulation-and-outputs.md`).
