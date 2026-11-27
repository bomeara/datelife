# Congruify nodes of a tree topology to nodes from a source chronogram, and find the mrca nodes

`congruify_and_mrca_multiPhylo` congruifies a target tree against all
source chronograms in a `multiPhylo` object, and gets nodes of target
tree that correspond to the most recent common ancestor (mrca) of taxon
pairs in the congruified calibrations. It calls
[`congruify_and_mrca_phylo()`](https://bomeara.github.io/datelife/reference/congruify_and_mrca_phylo.md),
and
[`phytools::findMRCA()`](https://rdrr.io/pkg/phytools/man/findMRCA.html)
to get mrca nodes.

## Usage

``` r
congruify_and_mrca_multiPhylo(phy, source_chronograms)
```

## Arguments

- phy:

  A `phylo` object.

- source_chronograms:

  A `multiPhylo` object, output of
  [`datelife_search()`](https://bomeara.github.io/datelife/reference/datelife_search.md).

## Value

a `data.frame` of node ages from `source_chronograms` and corresponding
mrca nodes in target tree `phy`. `attributes(return)$phy` stores the
congruified and mrca matched phylogeny.
