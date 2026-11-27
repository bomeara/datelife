# Get an Open Tree of Life synthetic subtree of a set of given taxon names.

Get an Open Tree of Life synthetic subtree of a set of given taxon
names.

## Usage

``` r
get_otol_synthetic_tree(
  input = NULL,
  ott_ids = NULL,
  otol_version = "v3",
  resolve = FALSE,
  ...
)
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
  [`tnrs_match()`](http://phylotastic.org/datelife/reference/tnrs_match.md).

- otol_version:

  Version of Open Tree of Life to use

- resolve:

  Defaults to `TRUE`. Whether to resolve the tree at random or not.

- ...:

  Arguments passed on to
  [`check_ott_input`](http://phylotastic.org/datelife/reference/check_ott_input.md)

  : 

## Value

A phylo object
