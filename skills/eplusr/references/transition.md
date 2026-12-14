# IDF Version Upgrades (`transition` and `version_updater`)

Reference for upgrading EnergyPlus Input Data Files (`.idf`) to newer
EnergyPlus versions in `eplusr`.

## Table of contents
- [Pure-R `transition()` vs Fortran `version_updater()`](#pure-r-transition-vs-fortran-version_updater)
- [Usage and options](#usage-and-options)
- [Version ranges and prerequisites](#version-ranges-and-prerequisites)

## Pure-R `transition()` vs Fortran `version_updater()`

```r
# Pure-R transition (preferred for v7.2–26.2; >20x faster; no EnergyPlus install needed)
idf_new <- transition(idf, ver, keep_all = FALSE, save = FALSE, dir = NULL)

# EnergyPlus Fortran IDFVersionUpdater wrapper (note swapped dir/keep_all order!)
idf_new <- version_updater(idf, ver, dir = NULL, keep_all = FALSE)
```

| Feature | `transition()` | `version_updater()` |
|---|---|---|
| Engine | Pure R (27 step functions) | EnergyPlus Fortran `Transition-V*-to-V*` |
| Supported range | **v7.2 through v26.2** | Depends on installed E+ binaries |
| EnergyPlus install required | No (needs IDDs only) | Yes (`>= ver`; pre-9.0 to `>= 23.1` also needs E+ `< 23.1` excluding `9.0`) |
| Works on in-memory `Idf` | Yes when `save = FALSE` | No (requires existing file on disk) |
| Error log | Standard R warnings/errors | `attr(res, "errors")` list of `TransitionErrFile`s |

## Usage and options

```r
old_idf <- read_idf("legacy_v88.idf")
new_idf <- transition(old_idf, ver = "26.2", keep_all = FALSE, save = FALSE)
new_idf$validate()
new_idf$save("upgraded_v262.idf", overwrite = TRUE)
```

- Both functions clone the input and leave the caller's `Idf` untouched.
- `keep_all = TRUE` returns a named `list` of `Idf` objects for every
  intermediate version including the starting version (named `"8.8"`, `"8.9"`,
  ...).
- `transition(..., save = TRUE)` requires `idf$path()` on disk and writes
  `<stem>V<major><minor>0.idf` (with `overwrite = TRUE`). `version_updater()`
  always writes `<stem>V<major><minor>0.idf` and removes intermediate files
  when `keep_all = FALSE`.

## Version ranges and prerequisites

- Save any edited `Idf` before calling `transition()` or `version_updater()` —
  both abort when `idf$is_unsaved()` is `TRUE` (unless already at target
  `major.minor`).
- Downgrading (`ver < idf$version()[, 1:2]`) aborts. Patch numbers are ignored
  (only `major.minor` is compared).
- `version_updater()` automatically skips EnergyPlus `9.0` when another version
  is installed (upstream `FenestrationSurface:Detailed` transition bug), and
  honors active EnergyPlus discovery rules (`EPLUSR_EPLUS_DIRS`,
  `EPLUSR_CACHE_DIR`, `EPLUSR_STRICT`, `EPLUSR_EPLUS_VERSIONS`).
