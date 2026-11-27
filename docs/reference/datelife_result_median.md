# Get a median summary chronogram from a `datelifeResult` object.

Get a median summary chronogram from a `datelifeResult` object.

## Usage

``` r
datelife_result_median(datelife_result, ...)
```

## Arguments

- datelife_result:

  A `datelifeResult` object, usually an output of
  [`get_datelife_result()`](https://bomeara.github.io/datelife/reference/get_datelife_result.md).

- ...:

  Arguments passed on to
  [`summary_matrix_to_phylo`](https://bomeara.github.io/datelife/reference/summary_matrix_to_phylo.md)

  `summ_matrix`

  : Any summary patristic distance matrix, such as the ones obtained
    with
    [`datelife_result_sdm_matrix()`](https://bomeara.github.io/datelife/reference/datelife_result_sdm_matrix.md)
    or
    [`datelife_result_median_matrix()`](https://bomeara.github.io/datelife/reference/datelife_result_median_matrix.md).

  `total_distance`

  : Whether the input `summ_matrix` stores total age distance (from tip
    to tip) or distance from node to tip. Default to `TRUE`, divides the
    matrix in half, if `FALSE` it will take it as is.

  `use`

  : A character vector indicating what type of age to use for summary
    tree. One of the following:

    "mean"

    : It will use the [`mean()`](https://rdrr.io/r/base/mean.html) of
      the node ages in `summ_matrix`.

    "median"

    : It uses the
      [`stats::median()`](https://rdrr.io/r/stats/median.html) age of
      node ages in `summ_matrix`.

    "min"

    : It will use the [`min()`](https://rdrr.io/r/base/Extremes.html)
      age from node ages in `summ_matrix`.

    "max"

    : Choose this if you wanna be conservative; it will use the
      [`max()`](https://rdrr.io/r/base/Extremes.html) age from node ages
      in `summ_matrix`.

    "midpoint"

    : It will use the mean of minimum age and maximum age.

  `target_tree`

  : A `phylo` object. Use this in case you want a specific backbone for
    the output tree.

  `datelife_query`

  : A `datelifeQuery` object, usually an output of
    [`make_datelife_query()`](https://bomeara.github.io/datelife/reference/make_datelife_query.md).

## Value

A `phylo` object.
