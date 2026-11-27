# Find the index of relevant studies in a cached chronogram database.

`datelife_result_study_index` is used in
[`summarize_datelife_result()`](https://bomeara.github.io/datelife/reference/summarize_datelife_result.md).

## Usage

``` r
datelife_result_study_index(datelife_result, cache = "opentree_chronograms")
```

## Arguments

- datelife_result:

  A `datelifeResult` object, usually an output of
  [`get_datelife_result()`](https://bomeara.github.io/datelife/reference/get_datelife_result.md).

- cache:

  The cached chronogram database.

## Value

A vector of indices of studies that have relevant information.
