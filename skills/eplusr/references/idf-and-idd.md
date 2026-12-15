# IDD, IDF, IdfObject, and IdfObjects

Reference for reading, inspecting, navigating, modifying, validating, and saving
EnergyPlus Input Data Dictionary (IDD) and Input Data File (IDF) objects.

## Table of contents
- [IDD loading and inspection](#idd-loading-and-inspection)
- [Reading, creating, and cloning IDFs](#reading-creating-and-cloning-idfs)
- [Querying objects and `$` / `[[` / `[` dispatch](#querying-objects-and----dispatch)
- [Relational navigation](#relational-navigation)
- [Modifying objects (`$add`, `$set`, `$drop`, `$del`, `$reorder`, `$rename`)](#modifying-objects-add-set-drop-del-reorder-rename)
- [Table round-trips (`$to_table`, `$load`, `$update`, `dt_to_load`)](#table-round-trips-to_table-load-update-dt_to_load)
- [Validation and global options](#validation-and-global-options)
- [Saving and external file dependencies](#saving-and-external-file-dependencies)

## IDD loading and inspection

```r
use_idd(idd, download = FALSE, encoding = "unknown") # -> Idd ("auto" downloads if absent)
download_idd(ver = "latest", dir = ".")              # -> invisible 0L with attr "file"
avail_idd()                                          # -> sorted numeric_version or NULL
is_avail_idd(ver)                                    # -> logical (rejects "latest")
idd_object(parent, class)                            # -> IddObject
```

- `encoding = "Latin-1"` is applied automatically for IDD `<= "8.3"`.
- `use_idd()` discovery and `cache_idd = TRUE` honor `EPLUSR_CACHE_DIR`
  (`<cache>/idd`) and the active EnergyPlus discovery rules (`EPLUSR_EPLUS_DIRS`,
  `EPLUSR_STRICT`, `EPLUSR_EPLUS_VERSIONS`; see
  `references/simulation-and-outputs.md`).
- `Idd` and `IddObject` are `cloneable = FALSE`.
- Key `Idd` families (`?Idd` for full list):
  - Metadata: `$version()`, `$build()`, `$path()`, `$group_name()`,
    `$class_name(index, by_group)`, `$from_group()`, `$required_class_name()`,
    `$unique_class_name()`, `$extensible_class_name()`.
  - Checks: `$is_valid_group()` (**case-sensitive**), `$is_valid_class()`
    (**case-insensitive**, underscore-style allowed).
  - Lookup & export: `$object(class)` (or `idd$Class`), `$objects()`,
    `$objects_in_group()`, `$object_relation()`, `$objects_in_relation()`,
    `$to_table(class, all = FALSE)`, `$to_string(...)`.
- Key `IddObject` families (also via `idf$definition(class)`; `?IddObject` for
  full list):
  - Class metadata: `$group_name()`, `$class_name()`, `$min_fields()`,
    `$num_fields()`, `$memo()`, `$has_name()`, `$is_required()`, `$is_unique()`,
    `$is_extensible()`, `$add_extensible_group()` / `$del_extensible_group()`.
  - Field specs: `$field_name()`, `$field_index()`, `$field_type()`,
    `$field_unit()`, `$field_default()` (named typed list), `$field_choice()`,
    `$field_range()`, `$field_possible()`, `$field_relation()`, plus
    `$is_*_field()` predicates (`required`, `numeric`, `real`, `integer`,
    `autosizable`, `autocalculatable`).
  - Documented outputs (IDD `>= 9.5`): `$outputs()`.

## Reading, creating, and cloning IDFs

```r
read_idf(path, idd = NULL, encoding = "unknown") # file, URL, connection, literal string
empty_idf(ver = "latest")                        # IDF containing only Version
idf_object(parent, object = NULL, class = NULL)  # get existing or add new empty object
read_idfeditor_copy(in_ip = FALSE, ver = NULL)   # Windows IDFEditor clipboard helper
```

- Branch with `idf$clone()` (deep Copy-on-Write by default).
- Type checks: `is_idd()`, `is_idf()`, `is_iddobject()`, `is_idfobject()`,
  `is_idfobjects()`, `is_idd_ver(ver, strict = FALSE)`,
  `is_eplus_ver(ver, strict = FALSE, exact = FALSE)`, `parse_eplus_ver(ver)`.
- After `readRDS()` / `load()`, call `reload(idf)` on the parent `Idf` (not on
  `IdfObject` / `IdfObjects`) to restore `data.table` over-allocation.

## Querying objects and `$` / `[[` / `[` dispatch

### `Idf` query methods
```r
idf$version(); idf$path()
idf$group_name(all = FALSE, sorted = TRUE)
idf$class_name(all = FALSE, sorted = TRUE, by_group = FALSE)
idf$is_valid_group(group, all = FALSE)            # case-sensitive
idf$is_valid_class(class, all = FALSE)            # case-insensitive & underscore-style
idf$definition(class = NULL)                      # Idd if NULL, else IddObject
idf$object_id(class = NULL, simplify = FALSE)
idf$object_name(class = NULL, simplify = FALSE)
idf$object_num(class = NULL)
idf$is_valid_id(id, class = NULL)
idf$is_valid_name(name, class = NULL)             # case-insensitive
idf$object(which, class = NULL)                   # -> IdfObject (ID or case-insensitive name)
idf$objects(which)                                # -> IdfObjects
idf$object_unique(class)                          # -> IdfObject
idf$objects_in_class(class)                       # -> IdfObjects (respects $reorder())
idf$objects_in_group(group)                       # -> IdfObjects (case-sensitive group)
idf$search_object(pattern, class = NULL, ignore.case = FALSE, perl = FALSE, fixed = FALSE, useBytes = FALSE)
idf$search_value(pattern, class = NULL, ignore.case = FALSE, perl = FALSE, fixed = FALSE, useBytes = FALSE)
```

### S3 indexing semantics (`$`, `[[`, `[`)

| Expression | Behavior |
|---|---|
| `idf$Class` / `idf[["Class"]]` | Case-insensitive & underscore-style (`idf$Site_Location`). Returns `IdfObject` (unique class), `IdfObjects` (non-unique class), or `NULL` if absent |
| `idf$Class <- val` | Replaces all objects in `Class`; `NULL` deletes all objects in `Class`. Accepts `character`, `data.frame`, `IdfObjects`, list of `IdfObject`, or single `IdfObject` (unique class; use `$<-`, not `[[<-`, for a single `IdfObject`) |
| `objs$ObjName` / `objs[["ObjName"]]` | On `IdfObjects`: **exact-case** lookup returning materialized `IdfObject` or `NULL`. `objs[[i]]` indexes by integer position |
| `objs[i]` / `objs$slice(i)` | Lazy `IdfObjects` subset by integer, logical, or **exact-case** character names |
| `length(objs)` / `names(objs)` / `as.list(objs)` | Count / dynamic names / named list of `IdfObject`s (`lapply`/`vapply` work directly on `IdfObjects`) |
| `obj$Field_Name` | On `IdfObject`: **exact-case** standard or underscore-style field name only |
| `obj[["Field Name"]]` / `obj[[i]]` | Positive integer index or **exact-case standard IDD field name** (spaces, not underscores) |
| `obj[i]` | Calls `obj$value(i)` (named list; accepts indices or case-insensitive/`_`-style names) |
| `obj$Field <- val` / `obj[[i]] <- val` | Sets single field with **`.default = FALSE, .empty = FALSE`** (`NULL` clears to blank) |

### `IdfObject` & `IdfObjects` inspection
- `obj$id()`, `obj$name()`, `obj$class_name()`, `obj$group_name()`,
  `obj$definition()`, `obj$parent()`, `obj$comment(comment, append = TRUE, width = 0L)`,
  `obj$value(which = NULL, all = FALSE, simplify = FALSE, unit = FALSE)`,
  `obj$is_valid_field(which)` (checks fields *present* on this object),
  `obj$value_possible(which = NULL, type = c("auto", "default", "choice", "range", "source"))`.
- `objs$id()`, `objs$name()`, `objs$class_name()`, `objs$group_name()`,
  `objs$object(which)`, `objs$objects(which = NULL)`, `objs$slice(which)`,
  `objs$value(which = NULL, all = FALSE, simplify = FALSE, unit = FALSE)`.

## Relational navigation

```r
idf$object_relation(
  which, direction = c("all", "ref_to", "ref_by", "node"),
  object = NULL, class = NULL, group = NULL, depth = 0L, keep = FALSE,
  class_ref = c("both", "none", "all")
)
idf$objects_in_relation(
  which, direction = c("ref_to", "ref_by", "node"),
  object = NULL, class = NULL, group = NULL, depth = 0L,
  class_ref = c("both", "none", "all")
)

# On IdfObject:
obj$value_relation(which = NULL, direction = c("all", "ref_to", "ref_by", "node"), ...)
obj$ref_to_object(...); obj$ref_by_object(...); obj$ref_to_node(...)
obj$has_ref(...); obj$has_ref_to(...); obj$has_ref_by(...); obj$has_ref_node(...)
```

- `depth = 0L` inspects direct links; `depth = NULL` traces recursively.
- `idf$objects_in_relation()` always includes the queried object(s) first.
- Filter `$ref_to_object()` / `$ref_to_node()` by `class`/`group` or call
  `idf$object_relation()` (see `references/gotchas.md` #13).

## Modifying objects (`$add`, `$set`, `$drop`, `$del`, `$reorder`, `$rename`)

All mutators edit the `Idf` in place, validate under
`eplusr_option("validate_level")`, and rotate UUID:

```r
idf$add(..., .default = TRUE, .all = FALSE)        # -> IdfObjects (or invisible NULL)
idf$set(..., .default = TRUE, .empty = FALSE)      # -> IdfObjects
idf$drop(..., .empty = FALSE)                      # -> IdfObjects
idf$dup(...)                                       # -> IdfObjects
idf$rename(...)                                    # -> IdfObjects (updates inbound refs)
idf$del(..., .ref_by = FALSE, .ref_to = FALSE, .recursive = FALSE, .force = FALSE)
idf$purge(object = NULL, class = NULL, group = NULL)
idf$duplicated(object = NULL, class = NULL, group = NULL)
idf$unique(object = NULL, class = NULL, group = NULL)
idf$reorder(class, object)                         # -> invisible(self), preserves IDs
idf$replace_value(pattern, replacement, class = NULL, ignore.case = FALSE, perl = FALSE, fixed = FALSE, useBytes = FALSE)
idf$insert(..., .unique = TRUE, .empty = FALSE)    # insert IdfObject(s) of matching IDD version

obj$set(..., .default = TRUE, .empty = FALSE)      # -> self
obj$drop(..., .empty = FALSE)                      # -> self
objs$set(..., .default = TRUE, .empty = FALSE)     # -> self (single validated commit)
objs$dup(name = NULL); objs$rename(name); objs$del(...)
```

### Core editing syntax
- **`.()`**: `list()` on RHS, `c()` on LHS of `:=`.
- **`..N`**: object ID on LHS (`..12 = list(...)`), field index on RHS (`list(..5 = 0.2)`).
- **`:=`**: class-wide or multi-object target (`Material := list(...)`,
  `.("Mat1", "Mat2") := list(...)`, `..(cls_var) := list(...)`). In `$add()`,
  `Material := .(c("m1", "m2"), ...)` creates multiple objects in one call.
- **`NULL` clears; `NA` is rejected**: with `.default = TRUE` (default), `NULL`
  resets to IDD default; with `.default = FALSE`, leaves blank.
- **Yes/No logicals (v0.18+)**: `TRUE`/`FALSE` map to IDD casing on Yes/No
  choice fields (rejected on other field types).
- **Formula / function updaters in `$set()` (v0.17+)**:
  ```r
  idf$set(Material := list(Thickness = ~ . * 1.25))
  idf$Material$set(Conductivity = function(x) pmax(x, 0.03))
  ```
  One-sided `~ ...` or 1-arg function returning `character`, `integer`, or
  `double` (length 1 or `n`). Note autosized numeric fields arrive as `NA_real_`.
- **`$drop()`**: removes extensible or numbered repeated fields (e.g.
  `Layer 2`) and shifts remaining slots forward (drop all fields of a
  multi-field extensible group together).
- **`$reorder(class, object)`**: supply every ID or name in `class` once to
  change class ordering without altering IDs.
- **`.comment`**: supported in `$add()`, `$set()`, `obj$set()`, and `objs$set()`.

## Table round-trips (`$to_table`, `$load`, `$update`, `dt_to_load`)

```r
idf$to_table(
  which = NULL, class = NULL, string_value = TRUE, unit = FALSE,
  wide = FALSE, align = FALSE, all = FALSE,
  group_ext = c("none", "group", "index"), force = FALSE, init = FALSE
)
obj$to_table(string_value = TRUE, unit = TRUE, wide = FALSE, all = FALSE, group_ext = ...)
objs$to_table(string_value = TRUE, unit = TRUE, wide = FALSE, align = FALSE, all = FALSE, ...)

dt_to_load(dt, string_value = TRUE)
idf$load(..., .unique = TRUE, .default = TRUE, .empty = FALSE)
idf$update(..., .default = TRUE, .empty = FALSE)
```

- Notice default differences: `Idf$to_table()` uses `unit = FALSE`, while
  `IdfObject$to_table()` / `IdfObjects$to_table()` default to `unit = TRUE`;
  `Idf$to_string()` defaults to `header = TRUE`, while `IdfObjects$to_string()`
  defaults to `header = FALSE`. Pass `field = FALSE` to omit field comments.
- `$to_table(string_value = FALSE)` returns a typed list-column `value` (with
  `units` objects when `unit = TRUE` and the optional `units` package is installed).
  When round-tripping `string_value = FALSE` tables into `$update()`, subset to
  the modified rows first so blank fields (`NA` elements) are excluded.

## Validation and global options

```r
idf$validate(level = eplusr_option("validate_level")) # -> IdfValidity (13 elements)
idf$is_valid(level = eplusr_option("validate_level")) # -> logical(1)
custom_validate(
  required_object = FALSE, unique_object = FALSE, unique_name = FALSE,
  extensible = FALSE, required_field = FALSE, auto_field = FALSE,
  type = FALSE, choice = FALSE, range = FALSE, reference = FALSE
)
level_checks(level = eplusr_option("validate_level"))
```

- Built-in levels: `"none"` (all `FALSE`), `"draft"` (`unique_name`,
  `auto_field`, `type`, `choice`, `range` = `TRUE`), `"final"` (all `TRUE`).
- Scoped overrides (prefer over mutating `eplusr_option()` globally):
  `with_option(opts, expr)`, `with_silent(expr)`, `with_verbose(expr)`,
  `without_checking(expr)` (replaces deprecated `with_speed()`).
- Global options: `verbose_info`, `validate_level`, `view_in_ip`,
  `save_format` (`"asis"`/`"sorted"`/`"new_top"`/`"new_bot"`), `cache_idd`
  (stores parsed IDD RDS files under `EPLUSR_CACHE_DIR` or
  `tools::R_user_dir("eplusr", "cache")`), `num_parallel`.

## Saving and external file dependencies

```r
idf$is_unsaved()
idf$external_deps(full = FALSE)
idf$save(
  path = NULL, format = eplusr_option("save_format"),
  overwrite = FALSE, copy_external = TRUE
)
```

- `copy_external = TRUE` is the actual code default in `Idf$save()`: saving to
  a new directory copies linked external files (`Schedule:File`, `Table:Lookup`,
  FMUs) and rewrites field paths to basenames (pass `copy_external = FALSE` to
  rewrite to absolute paths instead).
- Editing or deleting `Version` is always blocked; use `transition()` instead
  (see `references/transition.md`).
