# Geometry and 3D Viewer (`IdfGeometry` and `IdfViewer`)

Reference for extracting building geometry metrics, converting simple geometry
to detailed vertices, and rendering 3D scenes in `eplusr`.

## Table of contents
- [Geometry extraction and transformation (`IdfGeometry`)](#geometry-extraction-and-transformation-idfgeometry)
- [3D geometry visualization (`IdfViewer`)](#3d-geometry-visualization-idfviewer)
- [Optional packages and caveats](#optional-packages-and-caveats)

## Geometry extraction and transformation (`IdfGeometry`)

```r
geom <- idf$geometry()                       # cached on Idf (cloneable = FALSE)
geom <- idf_geometry(parent, object = NULL)  # parent: Idf or IDF path
```

Methods:
```r
geom$parent()                                # -> parent Idf
geom$uuid()                                  # -> length-1 revision UUID (auto-syncs with parent Idf)
geom$rules()                                 # -> named list of GlobalGeometryRules
geom$as_list(coord_system = "world", type = "all", zone = NULL, space = NULL, surface = NULL)
                                             # -> read-only deep-copy 9-element geometry list
geom$area(class = NULL, object = NULL, net = FALSE)     # -> 7-col data.table
geom$azimuth(class = NULL, object = NULL)               # -> 7-col data.table
geom$tilt(class = NULL, object = NULL)                  # -> 7-col data.table
geom$coord_system(detailed = NULL, simple = NULL, daylighting = NULL) # -> self
geom$round_digits(digits = 4L)               # -> invisible(parent_idf)
geom$convert(type = c("surface", "subsurface", "shading"))            # -> invisible(parent_idf)
geom$view(new = FALSE, render_by = "surface_type", wireframe = TRUE, x_ray = FALSE, axis = TRUE) # deprecated rgl view
```

Key behaviors:
- **`$as_list()` (v0.19.0+)**: strictly read-only deep-copy export returning a
  fixed 9-element named list (`rules`, `building`, `zone`, `space`, `surface`,
  `subsurface`, `shading`, `daylighting_point`, `vertices`) with typed 0-row
  schemas, normalized `zone_name`/`space_name` columns on `subsurface` and
  `shading` (`NA` for standalone site/building shading), and coordinate
  conversion (`"world"`/`"absolute"`, `"relative"`, or `NULL` to keep current
  coordinates) without mutating the parent `Idf` or internal cache. Supports
  filtering by `type` (`"all"`, subset of `c("floor", "wall", "roof", "window",
  "door", "shading", "daylighting")`, or `character(0)`), `zone`, `space`, and
  `surface` (case-insensitive names or integer object IDs).
- **`$uuid()` (v0.19.0+)**: returns the current length-1 geometry revision UUID
  and automatically syncs with the parent `Idf` before returning — parent
  geometry edits rotate `$uuid()` immediately (without calling another method
  first), while non-geometry edits (`Material`, `Schedule`, `Output:Variable`)
  keep `$uuid()` unchanged without re-extracting geometry. Mutators
  (`$coord_system()`, `$convert()`, `$round_digits()`) also rotate `$uuid()`.
- `$area()`, `$azimuth()`, and `$tilt()` return a 7-column `data.table`:
  `id`, `name`, `class`, `zone`, `space`, `type`, plus `area` / `azimuth` / `tilt`.
- `net` in `$area(net = FALSE)`: `net = FALSE` returns **gross** area;
  `net = TRUE` returns **net** area with child `Window`/`Door`/`GlazedDoor`
  areas subtracted (code is sensible; roxygen text is inverted).
- `$coord_system()` accepts `"world"`, `"absolute"` (mapped to `"world"`), or
  `"relative"` and returns `self` (`IdfGeometry`).
- `$convert()` converts simple geometry classes (`Wall:Exterior`, `Window`,
  etc.) into detailed vertex classes (`BuildingSurface:Detailed`,
  `FenestrationSurface:Detailed`, `Shading:*:Detailed`), attaching a mapping
  table as `attr(idf, "mapping")`, and returns `invisible(parent_idf)` (same for
  `$round_digits()`).
- `IdfGeometry` tracks parent `Idf` UUID and re-extracts automatically when
  geometry objects change.

## 3D geometry visualization (`IdfViewer`, deprecated in v0.19.0)

> **Deprecation notice (v0.19.0):** The legacy `rgl`-backed `Idf$view()`,
> `IdfGeometry$view()`, `plot.Idf()`, `idf_viewer()`, and `IdfViewer` emit a
> single deduplicated `eplusr_warning_deprecated_fun` warning per user call and
> are scheduled for removal in **eplusr 0.20.0**. Interactive 3D geometry
> inspection, result mapping, and results exploration move to the standalone
> companion package **`eplusviz`** (with `$view()` delegating to `eplusviz` in
> `0.20.0`). In `0.19.0`, existing `rgl` behavior remains intact for transition.

```r
v <- idf$view(new = FALSE, render_by = "surface_type", wireframe = TRUE, x_ray = FALSE, axis = TRUE)
# Equivalents: v <- idf_viewer(idf) | plot(idf)
```

`IdfViewer` methods (`cloneable = FALSE`):
```r
v$parent(); v$geometry(); v$device()
v$background(color = "white")
v$viewpoint(look_at = "iso", theta = NULL, phi = NULL, fov = NULL, zoom = NULL, scale = NULL)
v$win_size(left = 0, top = 0, right = 600, bottom = 600)
v$mouse_mode(left = "trackball", right = "pan", middle = "fov", wheel = "pull")
v$axis(add = TRUE, expand = 2.0, width = 1.5, color = c("red", "green", "blue", "orange"), alpha = 1.0)
v$ground(add = TRUE, expand = 1.02, color = "#EDEDEB", alpha = 1.0)
v$wireframe(add = TRUE, width = 1.5, color = "black", alpha = 1.0)
v$x_ray(on = TRUE)
v$render_by(type = "surface_type")           # "surface_type", "boundary", "construction", "zone", "space", "normal"
v$show(type = "all", zone = NULL, space = NULL, surface = NULL, width = 1.5, dayl_color = "red", dayl_size = 5)
v$focus(); v$close()
v$snapshot(filename, webshot = FALSE, ...)   # -> normalized output path
```

- `viewpoint()`: passing non-`NULL` `theta` or `phi` overrides `look_at`
  (`"iso"`, `"top"`, `"bottom"`, `"front"`, `"back"`, `"left"`, `"right"`).
  `fov = 0` sets orthographic projection.
- `mouse_mode()`: `left`/`right`/`middle` accept `"none"`, `"trackball"`,
  `"xAxis"`, `"yAxis"`, `"zAxis"`, `"polar"`, `"zoom"`, `"fov"`, `"pull"`,
  `"push"`, `"pan"`; `wheel` accepts `"none"`, `"pull"`, `"push"`, `"zoom"`.

## Optional packages and caveats

- `IdfViewer` requires both **`rgl` (`>= 0.105.13`)** and **`decido`**.
- Headless snapshots: native PNG and vector exports (`pdf`, `svg`, `eps`, `ps`,
  `tex`, `pgf`) require an OpenGL device. Under `rgl::rgl.useNULL()`, export PNG
  with `webshot = TRUE` (requires `webshot2`, `chromote`, and Chrome).
- In `v$show()`, filter by `zone` or `surface` — `space` and `width` are
  currently ignored internally (see `references/gotchas.md`).

## Web viewer development branch (`feat/web-3d-explorer` only)

The web viewer adds `IdfViewer$results()` and `$color_by()`. Check that the
installed version exposes these methods before using them.

- On this branch, `v$axis()` defaults to `expand = 1`, `width = 1.5`,
  `color = c("#B16F70", "#62947C", "#6487B5", "#977B58")` and `alpha = 0.72`.
  Fit Model uses the projected building geometry and leaves room for the
  viewport controls. Changing the axis length does not move the camera.
- The web viewer defaults to slate edges in `v$wireframe()` with `width = 1.5`,
  `color = "#3a4c63"` and `alpha = 0.62`. Geometry Inspection draws silhouettes
  more heavily than internal seams. Result Mapping keeps unlit face colors.

- `v$results(sql, variable = "Zone Air Relative Humidity", temporal_agg = "timestep")`
  keeps individual reports for offline analysis. With `stat = NULL`, known
  interval totals such as energy use Sum. Other outputs use Mean. SQL averages
  use reported interval lengths when available.
- By default, `v$results(sql)` embeds only outputs that map to the model.
  To include a facility meter in a 2D report, request it explicitly.
  For example, `v$results(sql, variable = "Electricity:Facility",
  reporting_frequency = "Hourly", temporal_agg = "daily")` embeds daily
  totals from hourly readings. The meter covers the whole facility, so
  it has no 3D map or linked map time.
- If a name matches multiple attached outputs, `v$color_by()` requires
  `reporting_frequency` to select one or the exact `var_id` passed as `variable`.
  It rejects a `temporal_agg` finer than the reported or saved interval.
  For example, a widget containing only daily means cannot show hourly values.
- `v$color_by("Zone Air Relative Humidity", temporal_agg = "daily", stat = "p95")`
  computes the sample 95th percentile for each day. Temperature and humidity
  samples also support Mean, Min and Max. Sum requires an interval total.
- The default `$results()` grain is annual. When SQL observations have already
  been aggregated, static output retains only the chosen statistic.
  `$color_by()` defaults to that statistic and the embedded grain for aggregated
  results. A period P95 requires the original samples.
- For averaged power and flow, `stat = "integral"` uses the reported interval
  lengths and returns kWh, m3 or kg. For example, after attaching hourly
  cooling rates, use `v$color_by("Zone Air System Sensible Cooling Rate",
  temporal_agg = "daily", stat = "integral")`. Keep interval energy on Sum.
  If you export means of interval totals, keep the exported time grain.
  The file lacks per-key sample counts needed to combine those means.
- For recognized on/off outputs, `"duration"` gives hours on and `"share"`
  gives the percentage of observed time on. Missing intervals contribute
  neither on nor off time. `"transitions"` counts changes between adjacent
  native binary observations within each bucket. Averaged hourly status
  cannot recover individual switch events.
- Comparison coverage reports requested, matched, returned and displayed
  keys for each variable. Automatic comparisons use common keys. Select an
  explicit key for an override or compare equipment as a separate reference.
- Displayed CSV includes every page of the current table and retains any
  time sampling. Full-resolution CSV preserves the filters, statistic and
  time grain while removing sampling. For aggregated HTML snapshots, open
  the SQL results to access the original samples.
