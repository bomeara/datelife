# Congruify nodes of a tree topology to nodes from a source chronogram, and find the mrca nodes

`congruify_and_mrca` congruifies a target tree against a single source
chronogram, and gets nodes of target tree that correspond to the most
recent common ancestor (mrca) of taxon pairs from the congruified
calibrations. It uses
[`phytools::findMRCA()`](https://rdrr.io/pkg/phytools/man/findMRCA.html)
to get mrca nodes.

## Usage

``` r
# S3 method for phylo
congruify_and_mrca(phy, source_chronogram, study)
```

## Arguments

- phy:

  A `phylo` object.

- source_chronogram:

  A `phylo` object, output of
  [`datelife_search()`](https://bomeara.github.io/datelife/reference/datelife_search.md).

- study:

  A character string indicating the name of the study the
  `source_chronogram` comes from.
