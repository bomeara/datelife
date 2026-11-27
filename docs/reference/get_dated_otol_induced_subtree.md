# Get a dated OpenTree induced synthetic subtree from a set of given taxon names, from blackrim's FePhyFoFum service.

Get a dated OpenTree induced synthetic subtree from a set of given taxon
names, from blackrim's FePhyFoFum service.

## Usage

``` r
get_dated_otol_induced_subtree(input = NULL, ott_ids = NULL, ...)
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

- ...:

  Arguments passed on to
  [`check_ott_input`](http://phylotastic.org/datelife/reference/check_ott_input.md)

  : 

## Value

A phylo object with edge length proportional to time in Myrs. It will
return NA if any ott_id is invalid.

## Details

OpenTree dated tree from Stephen Smith's OpenTree scaling service at
https://github.com/FePhyFoFum/gophy if you want to make an LTT plot of a
dated OpenTree tree you'll need to get rid of singleton nodes with
[`ape::collapse.singles()`](https://rdrr.io/pkg/ape/man/collapse.singles.html)
and also probably do
[`phytools::force.ultrametric()`](https://rdrr.io/pkg/phytools/man/force.ultrametric.html).
