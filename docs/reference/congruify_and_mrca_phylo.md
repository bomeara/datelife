# Congruify nodes of a tree topology to nodes from a source chronogram, and find the mrca nodes

`congruify_and_mrca` congruifies a target tree against a single source
chronogram, and gets nodes of target tree that correspond to the most
recent common ancestor (mrca) of taxon pairs from the congruified
calibrations. It uses
[`phytools::findMRCA()`](https://rdrr.io/pkg/phytools/man/findMRCA.html)
to get mrca nodes.

## Usage

``` r
congruify_and_mrca_phylo(phy, source_chronogram, reference)
```

## Arguments

- phy:

  A `phylo` object.

- source_chronogram:

  A `phylo` object, output of
  [`datelife_search()`](https://bomeara.github.io/datelife/reference/datelife_search.md).

- reference:

  A character string indicating the study reference that the
  `source_chronogram` comes from.

## Value

a `data.frame` of node ages from `source_chronograms` and corresponding
mrca nodes in target tree `phy`.
