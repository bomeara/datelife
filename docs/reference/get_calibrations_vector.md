# Search and extract secondary calibrations for a given character vector of taxon names

The function searches DateLife's local database of phylogenetic trees
with branch lengths proportional to time (chronograms) with
[`datelife_search()`](https://bomeara.github.io/datelife/reference/datelife_search.md),
and extracts available node ages for each pair of given taxon names with
[`extract_calibrations_phylo()`](https://bomeara.github.io/datelife/reference/extract_calibrations_phylo.md).

## Usage

``` r
get_calibrations_vector(input = NULL, each = FALSE)
```

## Arguments

- input:

  A character vector of taxon names.

- each:

  Boolean, default to `FALSE`: all calibrations are returned in the same
  `data.frame`. If `TRUE`, calibrations from each chronogram are
  returned in separate data frames.

## Value

An object of class `calibrations`, which is a `data.frame` (if
`each = FALSE`) or a list of `data.frames` (if `each = TRUE`) of node
ages for each pair of taxon names. You can access the `input` data from
which the calibrations were extracted with
attributes(output)\$chronograms.

## Details

The function calls
[`datelife_search()`](https://bomeara.github.io/datelife/reference/datelife_search.md)
with `summary_format = "phylo_all"` to get all chronograms in the
database containing at least two taxa in `input`, and generates a
`phylo` or `multiPhylo` object object that will be passed to
[`extract_calibrations_phylo()`](https://bomeara.github.io/datelife/reference/extract_calibrations_phylo.md).
