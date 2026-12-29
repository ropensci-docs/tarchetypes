# Expression with literate programming dependencies.

Construct an expression whose global variable dependencies are the
target dependencies of one or more literate programming reports (R
Markdown or `knitr`). This helps third-party developers create their own
third-party target factories for literate programming targets (similar
to
[`tar_knit()`](https://docs.ropensci.org/tarchetypes/reference/tar_knit.md)
and
[`tar_render()`](https://docs.ropensci.org/tarchetypes/reference/tar_render.md)).

## Usage

``` r
tar_knitr_deps_expr(path)
```

## Arguments

- path:

  Character vector, path to one or more R Markdown or `knitr` reports.

## Value

Expression object to name the dependency targets of the `knitr` report,
which will be detected in the static code analysis of `targets`.

## Literate programming dependencies

Upstream target dependencies of a report are detected by static code
analysis of the active code chunks before the pipeline runs. The
analysis looks for calls to
[`tar_load()`](https://docs.ropensci.org/targets/reference/tar_load.html)
and
[`tar_read()`](https://docs.ropensci.org/targets/reference/tar_read.html)
(with or without the `targets::` prefix) and reads the `names` argument
of
[`tar_load()`](https://docs.ropensci.org/targets/reference/tar_load.html)
and the `name` argument of
[`tar_read()`](https://docs.ropensci.org/targets/reference/tar_read.html).
Because target names must be known in advance, only the following forms
are detected:

- Symbols, e.g. `tar_read(x)` (recommended for
  [`tar_read()`](https://docs.ropensci.org/targets/reference/tar_read.html)).

- Character strings, e.g. `tar_read("x")` (superseded syntax).

- Combinations of the above with [`c()`](https://rdrr.io/r/base/c.html),
  e.g. `tar_load(c(x, "y"))`. Empty arguments from trailing commas, as
  in `tar_load(c(x, y, ))`, are ignored (superseded syntax and not
  recommended).

- Literal character strings inside
  [`tidyselect::all_of()`](https://tidyselect.r-lib.org/reference/all_of.html)
  and
  [`tidyselect::any_of()`](https://tidyselect.r-lib.org/reference/all_of.html),
  e.g. `tar_load(all_of(c("x", "y")))`. This is the form recommended by
  the documentation of
  [`targets::tar_load()`](https://docs.ropensci.org/targets/reference/tar_load.html).
  (Inside
  [`all_of()`](https://tidyselect.r-lib.org/reference/all_of.html) and
  [`any_of()`](https://tidyselect.r-lib.org/reference/all_of.html), a
  symbol like `all_of(x)` refers to the value of a variable `x`, not a
  target named `x`, so it is not detected and a warning is thrown.)

Other `tidyselect` selectors such as
[`starts_with()`](https://tidyselect.r-lib.org/reference/starts_with.html),
[`ends_with()`](https://tidyselect.r-lib.org/reference/starts_with.html),
[`contains()`](https://tidyselect.r-lib.org/reference/starts_with.html),
[`matches()`](https://tidyselect.r-lib.org/reference/starts_with.html),
[`num_range()`](https://tidyselect.r-lib.org/reference/starts_with.html),
[`last_col()`](https://tidyselect.r-lib.org/reference/everything.html),
and
[`everything()`](https://tidyselect.r-lib.org/reference/everything.html)
cannot be resolved in advance, so they throw a warning and contribute no
dependencies.
[`tar_load_raw()`](https://docs.ropensci.org/targets/reference/tar_load.html)
and
[`tar_read_raw()`](https://docs.ropensci.org/targets/reference/tar_read.html)
are not detected at all. To check which dependencies are detected in a
report, use
[`tar_knitr_deps()`](https://docs.ropensci.org/tarchetypes/reference/tar_knitr_deps.md).

## See also

Other Literate programming utilities:
[`tar_knitr_deps()`](https://docs.ropensci.org/tarchetypes/reference/tar_knitr_deps.md),
[`tar_quarto_files()`](https://docs.ropensci.org/tarchetypes/reference/tar_quarto_files.md)

## Examples

``` r
lines <- c(
  "---",
  "title: report",
  "output_format: html_document",
  "---",
  "",
  "```{r}",
  "targets::tar_load(data1)",
  "targets::tar_read(data2)",
  "```"
)
report <- tempfile()
writeLines(lines, report)
tar_knitr_deps_expr(report)
#> list(data1, data2)
```
