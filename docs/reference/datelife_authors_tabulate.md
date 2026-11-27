# Return the relevant authors for a set of studies.

Return the relevant authors for a set of studies.

## Usage

``` r
datelife_authors_tabulate(results.index, cache = "opentree_chronograms")
```

## Arguments

- results.index:

  A vector from
  [`datelife_result_study_index()`](https://bomeara.github.io/datelife/reference/datelife_result_study_index.md)
  with the indices of the relevant studies.

- cache:

  The cached chronogram database.

## Value

A vector with counts of each author, with names equal to author names.
