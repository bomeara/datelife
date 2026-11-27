# Check if we obtained an empty search with the given taxon name(s).

Check if we obtained an empty search with the given taxon name(s).

## Usage

``` r
is_datelife_result_empty(datelife_result, use_tnrs = FALSE)
```

## Arguments

- datelife_result:

  A `datelifeResult` object, usually an output of
  [`get_datelife_result()`](https://bomeara.github.io/datelife/reference/get_datelife_result.md).

- use_tnrs:

  Whether to use Open Tree of Life's Taxonomic Name Resolution Service
  (TNRS) to process input taxon names. Default to `TRUE`, it corrects
  misspellings and taxonomic name variations with
  [`tnrs_match()`](https://bomeara.github.io/datelife/reference/tnrs_match.md),
  a wrapper of
  [`rotl::tnrs_match_names()`](https://docs.ropensci.org/rotl/reference/tnrs_match_names.html).

## Value

Boolean. If `TRUE`, no chronograms were found for the given taxon
name(s). If `FALSE`, the chronogram search was successful.
