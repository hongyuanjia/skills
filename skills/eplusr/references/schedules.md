# `Schedule:Compact` (`IdfScheduleCompact`)

Reference for creating, editing, validating, and extracting EnergyPlus
`Schedule:Compact` objects in `eplusr`.

## Table of contents
- [Constructor and class hierarchy](#constructor-and-class-hierarchy)
- [Editing single-period schedules (`$set()`)](#editing-single-period-schedules-set)
- [Editing multi-period schedules (`$update()`)](#editing-multi-period-schedules-update)
- [Extracting time-series profiles (`$extract()`)](#extracting-time-series-profiles-extract)
- [Validation and caveats](#validation-and-caveats)

## Constructor and class hierarchy

```r
sch <- schedule_compact(parent, name, new = FALSE)   # parent FIRST
# R6 constructor takes object FIRST: IdfScheduleCompact$new(object, parent, new = FALSE)
```

`IdfScheduleCompact` inherits from `IdfSchedule` -> `IdfObject`, so all
`IdfObject` methods remain available, plus:

```r
sch$type_limits(name)                                # getter if omitted; setter -> list(name, range)
sch$set(..., .check_range = TRUE)                    # single-period Through: 12/31 shorthand
sch$update(data, check_range = TRUE, compact = FALSE)# full multi-period table replacement
sch$extract(daytype = NULL, timestep = NULL)         # -> data.table(year_day, id, daytype, time, value)
sch$validate(level = eplusr_option("validate_level"))# checks syntax + ScheduleTypeLimits
sch$is_valid(level = eplusr_option("validate_level"))
```

When `new = TRUE`, `name` must be a string and the new empty `Schedule:Compact`
object is immediately added to `parent`.

## Editing single-period schedules (`$set()`)

```r
sch <- schedule_compact(idf, "Office_Occ", new = TRUE)
sch$type_limits("Fraction")
sch$set(
  c("weekday", "summerdesignday") := list(
    ..6 = 0.0, "8:00" = 0.5, ..18 = 1.0, "24:00" = 0.0
  ),
  allotherdays := list(..24 = 0.0)
)
```

- LHS takes case-insensitive daytype name(s) (`c(...)` for groups); RHS takes
  `..H` (hour integer) or `"HH:MM"` keys mapped to numeric values.
- `$set()` always writes a single `Through: 12/31` period (`compact = FALSE`).

## Editing multi-period schedules (`$update()`)

Use `$update(data, check_range = TRUE, compact = FALSE)` when a schedule has
multiple `Through:` date periods. `data` must contain:
- `year_day`: `"mm/dd"`, `"mm-dd"`, `Date`, or integer Julian day (`1L..365L`),
- optional `id`: integer period/daytype group,
- `daytype`: case-insensitive daytype string (comma-separated allowed),
- `time`: `"HH:MM"`, integer minutes from `00:00`, `hms`, `difftime`, or `ITime`,
- `value`: numeric.

With `compact = TRUE`, `Holiday`, `CustomDay1`, and `CustomDay2` are compacted
into `AllOtherDays` when identical.

## Extracting time-series profiles (`$extract()`)

```r
sch$extract(daytype = NULL, timestep = NULL)
```

- `daytype`:
  - `NULL`: preserve raw comma-joined groups from the schedule,
  - `TRUE` / `"expand"`: expand to all 12 individual day types,
  - `FALSE` / `"compact"`: collapse into `Weekday` / `Weekend` / `AllOtherDay` where possible,
  - character vector: keep specified day types and collapse the rest to `AllOtherDay` where possible.
- `timestep`:
  - `NULL` (keep breakpoints as written), `"auto"` (compress consecutive equal
    values), or a minute/hour interval string such as `"15 mins"` or `"1 hour"`.
  - Sub-minute `"sec"` / `"secs"` strings (including `"60 secs"`) are rejected
    by `parse_sch_timestep()` — express intervals in minutes or hours.
- Returns `time` with class `hms` when the optional `hms` package is installed,
  otherwise plain `difftime` (`units = "secs"`). Trailing `s` is stripped from
  returned `daytype` names (e.g. `Weekday`, `AllDay`, `AllOtherDay`).

## Validation and caveats

- `$validate()` / `$is_valid()` check schedule syntax and validate values
  against the referenced `ScheduleTypeLimits` (`Continuous` -> numeric range;
  `Discrete` -> choice set).
- Neither `$set()` nor `$update()` writes `Interpolate:` fields (`Interpolate: No`
  is assumed), though `$extract()` parses existing `Interpolate:` schedules.
- See `references/gotchas.md` for constructor argument-order caveats.
