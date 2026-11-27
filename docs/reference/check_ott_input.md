# Check input for usage in other `datelife` functions

`check_ott_input is currently used in functions `[`get_ott_clade()`](https://bomeara.github.io/datelife/reference/get_ott_clade.md),
[`get_ott_children()`](https://bomeara.github.io/datelife/reference/get_ott_children.md),
and
[`get_otol_synthetic_tree()`](https://bomeara.github.io/datelife/reference/get_otol_synthetic_tree.md).

## Usage

``` r
check_ott_input(input = NULL, ott_ids = NULL, ...)
```

## Arguments

- input:

  Optional. A character vector of names or a `datelifeQuery` object.

- ott_ids:

  If not NULL, it takes this argument and ignores input. A numeric
  vector of ott ids obtained with
  [`rotl::taxonomy_taxon_info()`](https://docs.ropensci.org/rotl/reference/taxonomy_taxon_info.html)
  or
  [`rotl::tnrs_match_names()`](https://docs.ropensci.org/rotl/reference/tnrs_match_names.html)
  or
  [`tnrs_match()`](https://bomeara.github.io/datelife/reference/tnrs_match.md).

- ...:

  Arguments passed on to
  [`make_datelife_query`](https://bomeara.github.io/datelife/reference/make_datelife_query.md)

  `use_tnrs`

  : Whether to use Open Tree of Life's Taxonomic Name Resolution Service
    (TNRS) to process input taxon names. Default to `TRUE`, it corrects
    misspellings and taxonomic name variations with
    [`tnrs_match()`](https://bomeara.github.io/datelife/reference/tnrs_match.md),
    a wrapper of
    [`rotl::tnrs_match_names()`](https://docs.ropensci.org/rotl/reference/tnrs_match_names.html).

  `get_spp_from_taxon`

  : Whether to search ages for all species belonging to a given taxon or
    not. Default to `FALSE`. If `TRUE`, it must have same length as
    input. If input is a newick string with some clades it will be
    converted to a `phylo` object, and the order of `get_spp_from_taxon`
    will match `phy$tip.label`.

  `reference_taxonomy`

  : A character vector specifying the reference taxonomy to use for
    TNRS. Options are "ott", "ncbi", "gbif" or "irmng". The function
    defaults to "ott".

## Value

A named numeric vector of valid Open Tree Taxonomy (OTT) ids.

## Details

By default, it uses the `ott_id` argument if it is not NULL.
