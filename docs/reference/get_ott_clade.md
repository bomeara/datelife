# Get the Open Tree of Life Taxonomic identifiers (OTT ids) and name of one or several given taxonomic ranks from one or more input taxa.

Get the Open Tree of Life Taxonomic identifiers (OTT ids) and name of
one or several given taxonomic ranks from one or more input taxa.

## Usage

``` r
get_ott_clade(input = NULL, ott_ids = NULL, ott_rank = "family")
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

- ott_rank:

  A character vector with the ranks you wanna get lineage children from.

## Value

A list of named numeric vectors with OTT ids from input and all
requested ranks.
