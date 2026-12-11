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
geom$rules()                                 # -> named list of GlobalGeometryRules
geom$area(class = NULL, object = NULL, net = FALSE)     # -> 7-col data.table
geom$azimuth(class = NULL, object = NULL)               # -> 7-col data.table
geom$tilt(class = NULL, object = NULL)                  # -> 7-col data.table
geom$coord_system(detailed = NULL, simple = NULL, daylighting = NULL) # -> self
geom$round_digits(digits = 4L)               # -> invisible(parent_idf)
geom$convert(type = c("surface", "subsurface", "shading"))            # -> invisible(parent_idf)
geom$view(new = FALSE, render_by = "surface_type", wireframe = TRUE, x_ray = FALSE, axis = TRUE)
```

Key behaviors:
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

## 3D geometry visualization (`IdfViewer`)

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
