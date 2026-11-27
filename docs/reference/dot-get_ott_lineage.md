# Get the lineage of a set of taxa. `.get_ott_lineage` uses [`rotl::taxonomy_taxon_info()`](https://docs.ropensci.org/rotl/reference/taxonomy_taxon_info.html) with `include_lineage = TRUE`.

Get the lineage of a set of taxa. `.get_ott_lineage` uses
[`rotl::taxonomy_taxon_info()`](https://docs.ropensci.org/rotl/reference/taxonomy_taxon_info.html)
with `include_lineage = TRUE`.

## Usage

``` r
.get_ott_lineage(input_ott_match)
```

## Arguments

- input_ott_match:

  An Output of check_ott_input function.

## Value

A taxonomy_taxon_info object
