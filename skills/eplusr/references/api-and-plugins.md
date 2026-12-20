# EnergyPlus Library API, Live Sessions, and R Plugins

Reference for eplusr's experimental C-library API integration (v0.19.0+):
`eplus_api()`, `backend = "api"` / worker initializers, interactive
`eplus_session()` + `$predict()`, and `eplus_plugin()` / `export_eplus_plugin()`.

## Table of contents
- [Prerequisites and version capability matrix](#prerequisites-and-version-capability-matrix)
- [Direct library API (`eplus_api()`)](#direct-library-api-eplus_api)
- [Running jobs with `backend = "api"` or initializer](#running-jobs-with-backend--api-or-initializer)
- [Interactive live sessions (`eplus_session()`) and `$predict()`](#interactive-live-sessions-eplus_session-and-predict)
- [Host R plugins (`eplus_plugin()`) and stock export (`export_eplus_plugin()`)](#host-r-plugins-eplus_plugin-and-stock-export-export_eplus_plugin)
- [Lifecycle and process rules](#lifecycle-and-process-rules)

## Prerequisites and version capability matrix

- **Optional package**: `rdyncall (>= 0.10.3)` from CRAN. Ordinary IDF editing
  and CLI simulations do **not** require `rdyncall`.
- **CRITICAL — keep `rdyncall` unloaded beforehand**: let `eplus_api()` load
  `rdyncall` on demand after running its isolated callback-safety probe.
  Calling `library(rdyncall)` or `requireNamespace("rdyncall")` before
  `eplus_api()` / `eplus_session()` / `backend = "api"` causes eplusr's safety
  probe to abort.
- **Architecture**: 64-bit R must match the EnergyPlus binary architecture.
- **Supported stock EnergyPlus versions**: **`9.4` through `26.2`** (`9.4`,
  `9.5`, `9.6`, `22.1`, `22.2`, `23.1`, `23.2`, `24.1`, `24.2`, `25.1`, `25.2`,
  `26.1`, `26.2`).

| EnergyPlus version | Capabilities & constraints |
|---|---|
| `9.4` | **Worker-only**: direct `eplus_api("9.4")` is rejected; run via `backend = "api"`, `eplus_plugin()`, or `eplus_session()`. Single state lifetime per worker; no `reset_state` or CondFD node count; console output cannot be suppressed |
| `9.4–22.1` | Early stop deferred until completed formal weather zone boundary; no `callback_register_external_hvac_manager` |
| `9.4–23.1` | No `get_api_data`, `list_available_api_data_csv`, `get_global_handle`, or `calendar_year` |
| `23.2–24.1` | API data discovery (`unit = NA`) and `calendar_year` available; `callback_user_defined_component_model` added in `24.1` |
| `24.2–26.2` | Full normalized discovery units (`[C]` -> `C`), EMS globals (`get/set_ems_global_*`), all callbacks |
| `26.1–26.2` | Required for `export_eplus_plugin()` |

Inspect exact per-version availability and parameter signatures at runtime with
`api$methods()`.

## Direct library API (`eplus_api()`)

```r
api <- eplus_api(eplus = "26.2")     # version or E+ install dir
on.exit(api$close(), add = TRUE)

api$info()                           # version, api_version, abi, library, pid, closed
api$methods()                        # authoritative data.frame of every method's status & signature
```

`api` is a locked S3 environment (`"EnergyPlusAPI"`) organized into 4 groups:
- **`api$state_manager`**: `new_state()`, `reset_state(state)`,
  `delete_state(state)`, `status(state)`.
- **`api$functional`**: standalone `psychrometrics(state)` (21 methods),
  `glycol(state, glycol_name)`, `refrigerant(state, refrigerant_name)`,
  `initialize(state)`, `ep_version()`, `callback_error(state, f)`,
  `clear_callbacks()`.
- **`api$runtime`**: `run_energyplus(state, command_line_args)` (program name
  prepended automatically; IDF version must match `eplus`),
  `stop_simulation(state)`, `set_console_output_status(state, print_output)`,
  `issue_{warning,severe,text}(state, message)`, `clear_callbacks()`,
  non-state callbacks (`callback_progress`, `callback_message`), state
  callbacks `callback_*(state, f)` (see `api$methods()`), and
  `callback_user_defined_component_model(state, f, program_name)` (`>= 24.1`).
- **`api$exchange`**:
  - Readiness & discovery: `api_data_fully_ready(state)`, `api_error_flag(state)`,
    `reset_api_error_flag(state)`, `get_api_data(state)`, `list_available_api_data_csv(state)`.
  - Input metadata (managed): `get_input_file_path(state)`,
    `get_weather_file_path(state)`, `get_object_names(state, object_type_name)`.
  - Variables/meters/actuators/internal vars/EMS globals: call
    `request_variable(state, variable_name, variable_key)` **before**
    `run_energyplus()`; resolve handles once `api_data_fully_ready(state)` is
    `TRUE` via `get_{variable,meter,actuator,internal_variable,ems_global}_handle()`,
    then read/write via `get_*_value()` / `set_actuator_value()` / `reset_actuator()`.
  - Clock, environment & weather forecast queries: `year`, `calendar_year`,
    `month`, `day_of_month`, `hour`, `minutes`, `current_time`, `warmup_flag`,
    `kind_of_sim` (`3L` = formal weather run period), `current_sim_time`, and
    `{today,tomorrow}_weather_*_at_time(state, hour, time_step_number)`.

## Running jobs with `backend = "api"` or initializer

All runners (`idf$run()`, `job$run()`, `grp$run()`, `param$run()`, `run_idf()`,
`run_multi()`, `energyplus()`) accept `backend = "api"` or `function(api, state)`:

```r
setup_cb <- function(api, state) {
  api$exchange$request_variable(state, "Zone Mean Air Temperature", "ZONE ONE")
  h_temp <- NULL
  api$runtime$callback_end_zone_timestep_after_zone_reporting(state, function(s) {
    if (!api$exchange$api_data_fully_ready(s) || api$exchange$warmup_flag(s)) return()
    if (is.null(h_temp)) {
      h_temp <<- api$exchange$get_variable_handle(s, "Zone Mean Air Temperature", "ZONE ONE")
    }
    if (api$exchange$get_variable_value(s, h_temp) > 30) api$runtime$stop_simulation(s)
  })
}

job <- idf$run(epw, dir = out_dir, backend = setup_cb)
```

- Each API run executes inside a fresh `callr::r_bg` worker process while
  reusing standard preprocessors, output layout, and SQLite collection.
- Keep `backend` closures serializable: capture plain R data only (never live
  `EnergyPlusAPI`, `EnergyPlusState`, `EnergyPlusHandle`, `EnergyPlusSession`,
  connections, or externalptrs).
- Early stop via `stop_simulation()` yields `status = "stopped"`,
  `exit_status = 1L`, `successful = FALSE`, while still letting `$report_data()`
  and `$tabular_data()` read finalized partial outputs (with a warning).

## Interactive live sessions (`eplus_session()`) and `$predict()`

```r
sess <- eplus_session(
  model,
  weather,                             # non-NULL weather required
  eplus = "26.2",                      # must match model version
  variables = list(t_zone = c("Zone Mean Air Temperature", "SPACE1-1")),
  actuators = list(cool_sp = c("Zone Temperature Control", "Cooling Setpoint", "SPACE1-1")),
  initial_action = NULL,               # named numeric vector, e.g. c(cool_sp = 24)
  controller = NULL,                   # function(observation, controller_state) or script path
  controller_state = NULL,
  dir = NULL,
  timeout = 120,
  record = FALSE,                      # set TRUE to enable $predict()
  sample_every = 1L,
  backend = "api"
)
on.exit(sess$close(), add = TRUE)
```

Session methods (`"EnergyPlusSession"`):
- `obs <- sess$initialize(timeout = ...)` — runs warmup and pauses at the first
  completed formal-weather zone step.
- `obs <- sess$step(action = NULL, n = 1L, timeout = ...)` — applies `action`
  as a **named numeric vector** matching `actuators` (e.g. `c(cool_sp = 23)`;
  `NA_real_` releases an actuator back to native control; `NULL` holds prior
  action), advances `n` zone steps, and pauses.
- `sess$resume(action = NULL)` / `sess$pause()` / `sess$observe(wait = TRUE)` —
  asynchronous streaming with nonblocking snapshots (`sample_every`).
- `sess$status()` — `phase`, `identity`, `observation`, `outcome`.
- `job <- sess$result()` — finalized `EplusJob` after simulation finishes
  (resume to completion first; unavailable while paused).
- `sess$close()` — cleanly terminates worker and releases resources.

Worker-isolated lookahead prediction (`$predict()`):
```r
pred <- sess$predict(
  branches = list(
    # Constant-action shorthands across all `horizon` steps:
    hold    = NULL,                          # hold prior actuator claims
    cool_22 = c(cool_sp = 22),               # constant named numeric vector (or NA_real_ to release)
    # Explicit step-by-step trajectory (must have exact length == horizon):
    ramp    = c(rep(list(c(cool_sp = 24)), 6L), rep(list(c(cool_sp = 22)), 6L)),
    # Or a 2-arg policy function(observation, state) returning list(action = ..., state = ...)
    cool_25 = function(obs, st) list(action = c(cool_sp = 25), state = st)
  ),
  horizon = 12L,
  tolerance = 1e-8,
  timeout = 120,
  history_limit = 128 * 1024^2,
  dir = NULL                           # must be new or empty if supplied
)
```

- Requires `record = TRUE` in `eplus_session()` AND `sess$status()$phase == "paused"`.
- Replays recorded actions deterministically in fresh sequential workers without
  advancing the paused live session.
- Use either manual `action` in `$step()`/`$resume()` OR a `controller`, not
  both.

## Host R plugins (`eplus_plugin()`) and stock export (`export_eplus_plugin()`)

```r
plug <- eplus_plugin(
  hooks = list(
    initialize = function(api, state, plugin) {
      api$exchange$request_variable(state, "Zone Mean Air Temperature", "ZONE ONE")
    },
    end_zone_timestep_after_zone_reporting = function(api, state, plugin) {
      if (is.null(plugin$handles$t_zone)) {
        plugin$handles$t_zone <- api$exchange$get_variable_handle(
          state, "Zone Mean Air Temperature", "ZONE ONE"
        )
      }
      # Managed trends commit AFTER end_zone_timestep_after_zone_reporting hooks!
      # History starts empty and aborts if count > valid_count -> guard step count:
      if (plugin$data$steps >= 4L) {
        h_tr <- api$exchange$get_trend_handle(state, "t_hist")
        plugin$data$last_avg <- api$exchange$get_trend_average(state, h_tr, 4L)
      }
      plugin$data$steps <- plugin$data$steps + 1L
    },
    finalize = function(api, state, plugin) {
      plugin$data$done <- TRUE
    }
  ),
  data   = list(steps = 0L, last_avg = NA_real_),
  warmup = FALSE,
  trends = list(
    t_hist = list(
      source = function(api, state, plugin) {
        api$exchange$get_variable_value(state, plugin$handles$t_zone)
      },
      capacity = 24L, warmup = FALSE, replay = TRUE
    )
  )
)

job <- idf$run(epw, dir = out_dir, backend = plug)
```

- Hook names are `initialize`, `finalize`, or any state-only runtime callback
  name **without the `callback_` prefix** (excludes `progress`, `message`,
  `user_defined_component_model`).
- `plugin` provides per-binding `data`, `handles`, `id`, `identity`, and
  `outcome` (populated before `finalize`).
- **Managed R trends (`trends = ...`)**: native EnergyPlus `get_trend_value()`
  stays disabled across stock releases due to an upstream bounds bug; eplusr's
  managed R trends safely back `get_trend_handle`, `get_trend_value` (1 = newest),
  `get_trend_{average,min,max,sum}` (`count >= 1`), and `get_trend_direction`
  (`count >= 2`, slope in units/hour). Remember histories commit **after**
  `end_zone_timestep_after_zone_reporting` hooks and abort when `count > valid_count`,
  so always guard with a step counter. Any trend with `replay = FALSE` blocks
  `eplus_session()$predict()`.

### Exporting for stock EnergyPlus CLI (`export_eplus_plugin()`)

```r
exp <- export_eplus_plugin(plugin, dir = export_dir, name = "my_rplugin", eplus = "26.2")
# exp$idf holds PythonPlugin:SearchPaths + PythonPlugin:Instance snippets for your IDF
```

- Supported strictly on EnergyPlus **`26.1.0` and `26.2.0`**.
- Export plugins without `trends` (`length(trends) == 0L`) and without
  `register_external_hvac_manager`.
- Because `initialize` runs on first native delivery (after input reading),
  declare needed `Output:Variable` objects in the IDF itself; input-metadata
  queries are unavailable.
- In exported `finalize` hooks, touch R-side `plugin$data` only (native state
  may already be destroyed at shutdown). Re-export whenever `R.home()` or
  `.libPaths()` changes.

## Lifecycle and process rules

- **Pair creation with cleanup**: always register `on.exit(api$close(), add = TRUE)`
  or `on.exit(sess$close(), add = TRUE)` immediately after opening, and invoke
  teardown (`delete_state`, `reset_state`, `close`) only outside active
  callbacks and plugin hooks.
- **Keep handles process-local**: create `eplus_api()` / `eplus_session()`
  inside the process that uses them (PID-checked; cannot serialize across
  processes).
- **Use worker `backend` for sweeps**: each R process holds at most 256 native
  callback slots (`clear_callbacks()` detaches R functions without freeing
  slots), so run multi-case sweeps through `backend = ...` workers rather than
  registering callbacks repeatedly in one process.
