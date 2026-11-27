# Congruify nodes of a tree topology to nodes from taxon pair calibrations

`congruify_calibrations` get nodes of a tree topology given in `phy`
that correspond to the most recent common ancestor (mrca) of taxon pairs
given in `calibrations`. It uses
[`phytools::findMRCA()`](https://rdrr.io/pkg/phytools/man/findMRCA.html)
to get mrca nodes.

## Usage

``` r
congruify_calibrations(phy, chronograms, calibrations)
```

## Arguments

- phy:

  A `phylo` object.

- chronograms:

  A `phylo` or `multiPhylo` object, output of
  [`datelife_search()`](https://bomeara.github.io/datelife/reference/datelife_search.md).

- calibrations:

  A `calibrations` object, an output of
  [`extract_calibrations_phylo()`](https://bomeara.github.io/datelife/reference/extract_calibrations_phylo.md).

## Value

A list of two elements:

- matched_phy:

  A `phylo` object with nodes renamed to match results of the mrca
  search. Nodes are renamed using
  [`tree_add_nodelabels()`](https://bomeara.github.io/datelife/reference/tree_add_nodelabels.md).

- matched_calibrations:

  A `matchedCalibrations` object, which is the input `calibrations`
  object with two additional columns storing results from the mrca
  search with
  [`phytools::findMRCA()`](https://rdrr.io/pkg/phytools/man/findMRCA.html):
  `$mrca_node_number` and `$mrca_node_name`.

## Details

The function takes pairs of taxon names in a calibrations data frame,
and looks for them in the vector of tip labels of the tree. If both are
present, then it gets the node that represents the most recent common
ancestor (mrca) for that pair of taxa in the tree. Nodes of input `phy`
can be named or not. They will be renamed.
