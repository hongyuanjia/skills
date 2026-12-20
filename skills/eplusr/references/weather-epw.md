# Weather Files (`Epw`)

Complete reference for downloading, reading, inspecting, QA/QC cleaning,
editing, and saving EnergyPlus Weather (`.epw`) files in `eplusr`.

## Table of contents
- [Downloading and reading EPW files](#downloading-and-reading-epw-files)
- [Header metadata methods](#header-metadata-methods)
- [Extracting weather data (`$data()`)](#extracting-weather-data-data)
- [QA/QC: abnormal, redundant, missing values, and units](#qaqc-abnormal-redundant-missing-values-and-units)
- [Modifying weather periods (`$add`, `$set`, `$del`)](#modifying-weather-periods-add-set-del)
- [Saving and cloning](#saving-and-cloning)

## Downloading and reading EPW files

```r
download_weather(
  pattern,
  filename = NULL,
  dir = ".",
  type = c("all", "epw", "ddy", "stat"),
  ask = TRUE,
  max_match = 3,
  update = FALSE
)

epw <- read_epw(path, encoding = "unknown")   # file, URL, connection, literal string, raw
is_epw(epw)                                   # -> logical(1)
as_EpwDate(x, leapyear = TRUE)                # EpwDate helper for header dates
```

- `download_weather()` searches both EnergyPlus.net and Climate.OneBuilding.Org
  (spaces in `pattern` are replaced with `.`). For OneBuilding entries, `type`
  is forced to `"all"` (ZIP archive). Set `ask = FALSE` for non-interactive
  scripts (ensure `pattern` matches unambiguously or raise `max_match`).
- **On-demand weather catalog cache (v0.19.0+)**: `WEATHER_DB` is no longer
  bundled in package `sysdata.rda`. `download_weather()` downloads `weather_db.parquet`
  (with SHA-256 verification when `.sha256` is available) into
  `tools::R_user_dir("eplusr", "cache")` on first use and reuses it while
  `update = FALSE`. Pass `update = TRUE` to force a refresh (preserving the
  previous valid cache on failure). Set `options(eplusr.weather_db_url = "<url-or-local-parquet-path>")`
  to point at a mirror URL or read a local `.parquet` index directly offline without
  touching the user cache directory.
- `Epw` is an R6 reference object with `clone(deep = TRUE)`. Always call
  `epw$clone()` before modifying a variant.
- After `readRDS()`/`load()`, call `reload(epw)` to restore internal
  `data.table` over-allocation.

## Header metadata methods

All getters take no arguments; mutable header methods accept named arguments to
update in place and return the updated value:

```r
epw$path()
epw$definition(class)                         # IddObject for EPW header/data class
epw$location(city, state_province, country, data_source, wmo_number,
             latitude, longitude, time_zone, elevation)
epw$design_condition()                        # read-only list(source, heating, cooling, extremes)
epw$typical_extreme_period()                  # read-only 6-col data.table
epw$ground_temperature()                      # read-only 17-col data.table
epw$holiday(leapyear, dst, holiday)           # list(leapyear, dst, holiday data.table)
epw$comment1(comment)                         # NULL or whitespace removes comment
epw$comment2(comment)
epw$num_period()                              # numeric scalar (double)
epw$interval()                                # integer scalar (records per hour)
epw$period(period, name, start_day_of_week)   # 5-col data.table (single period index when editing)
```

Schema / QC reference getters:
- `epw$missing_code()`, `epw$initial_missing_value()`, `epw$range_exist()`,
  `epw$range_valid()`, `epw$fill_action(type = c("missing", "out_of_range"))`.
- Internal `EpwIdd` automatically handles ASHRAE HOF 2021 `DESIGN CONDITIONS`
  schema differences.

## Extracting weather data (`$data()`)

```r
dt <- epw$data(
  period = 1L,
  start_year = NULL,
  align_wday = TRUE,
  tz = "UTC",
  update = FALSE,
  line = FALSE
)
```

- Returns a **copy** as a 36-column `data.table` (37 columns with `line = TRUE`),
  starting with `datetime`, `year`, `month`, `day`, `hour`, `minute`,
  `datasource`, followed by the 29 weather variables (`dry_bulb_temperature`,
  `dew_point_temperature`, `relative_humidity`, `atmospheric_pressure`,
  `global_horizontal_radiation`, `direct_normal_radiation`,
  `diffuse_horizontal_radiation`, `wind_direction`, `wind_speed`, etc.).
- **`start_year` & `align_wday`**:
  - TMY files often contain mixed historical years per month. When
    `start_year = NULL` and `align_wday = TRUE` (default), eplusr keeps each
    row's year or aligns `datetime` so the period starts on the header's
    `start_day_of_week` (without modifying the raw `year` column unless
    `update = TRUE`).
  - Pass `start_year = 2024` (and `update = TRUE` if you want the `year` column
    updated to match `datetime`) for a uniform calendar year.
  - For AMY (Actual Meteorological Year) files where real dates matter, pass
    `align_wday = FALSE` if you want exact calendar timestamps untouched.
- `tz` defaults to `"UTC"`.

## QA/QC: abnormal, redundant, missing values, and units

```r
epw$abnormal_data(
  period = 1L,
  cols = NULL,
  keep_all = TRUE,
  type = c("both", "missing", "out_of_range")
)
epw$redundant_data()                                       # rows outside declared DATA PERIODS

# In-place mutators (return invisible(self))
epw$make_na(missing = FALSE, out_of_range = FALSE)
epw$fill_abnormal(missing = FALSE, out_of_range = FALSE, special = FALSE)
epw$add_unit()                                             # requires optional `units` package
epw$drop_unit()
epw$purge()                                                # deletes redundant rows
```

Critical gotchas:
- **`type` in `$abnormal_data()` is `"both"`, `"missing"`, or `"out_of_range"`**
  — passing `"all"` errors!
- **Defaults on `$make_na()` and `$fill_abnormal()` are `FALSE, FALSE`** —
  calling `epw$make_na()` or `epw$fill_abnormal()` with no arguments does
  nothing. Pass `missing = TRUE` and/or `out_of_range = TRUE` explicitly.
- `$fill_abnormal()` follows EnergyPlus's own weather-processor fill actions
  (inspect `epw$fill_action()`). Set `special = TRUE` to also fill special
  fields (radiation/illuminance/sky cover/precipitation) using EnergyPlus rules.
- `$add_unit()` attaches `units` classes to numeric weather columns in place
  (requires the `units` package from `Suggests`). Drop units with
  `$drop_unit()` before exporting to tools that do not understand `units`.

## Modifying weather periods (`$add`, `$set`, `$del`)

```r
epw$set(data, realyear = FALSE, name = NULL, start_day_of_week = NULL, period = 1L)
epw$add(data, realyear = FALSE, name = NULL, start_day_of_week = NULL, after = 0L)
epw$del(period)                                            # errors if only 1 period exists
```

Requirements for `data` passed to `$set()` / `$add()`:
- Must contain a `POSIXct` `datetime` column (its timezone is reset to UTC) and
  all 29 weather columns with matching types (easiest path: start from
  `dt <- epw$data(update = TRUE)` and edit columns).
- Rows must be strictly ordered in time, non-overlapping with existing periods,
  and match the file's `$interval()` (records per hour).
- `year`, `month`, `day`, `hour`, `minute` are recomputed from `datetime`.
- Set `realyear = TRUE` when writing an AMY period so EnergyPlus uses the exact
  start day-of-week and leap-year flags of those real calendar dates.

## Saving and cloning

```r
epw$is_unsaved()
epw$save(path = NULL, overwrite = FALSE, purge = FALSE, format_digit = TRUE)
```

- `path` **must have a `.epw` extension**.
- If `path = NULL`, overwrites `epw$path()` (requires `overwrite = TRUE` and a
  local `$path()`).
- Any `NA`s created by `$make_na()` or manual edits are automatically written
  back as their EPW missing value codes (e.g. `99.9`, `9999`) on `$save()`.
- `purge = TRUE` drops redundant lines outside `DATA PERIODS` when writing.
- `format_digit = TRUE` formats numeric precision per EPW specification.
