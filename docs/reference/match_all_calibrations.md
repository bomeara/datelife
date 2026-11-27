# Match calibrations to nodes of a given tree

`match_all_calibrations` searches a given tree for the most recent
common ancestor (mrca) of all taxon name pairs in a
`datelifeCalibration`. It uses
[`phytools::findMRCA()`](https://rdrr.io/pkg/phytools/man/findMRCA.html).

## Usage

``` r
match_all_calibrations(phy, calibrations)
```

## Arguments

- phy:

  A `phylo` object.

- calibrations:

  A `calibrations` object, an output of
  [`extract_calibrations_phylo()`](https://bomeara.github.io/datelife/reference/extract_calibrations_phylo.md).

## Value

A list of two elements:

- phy:

  A `phylo` object with nodes renamed with
  [`tree_add_nodelabels()`](https://bomeara.github.io/datelife/reference/tree_add_nodelabels.md).

- matched_calibrations:

  A `matchedCalibrations` object, which is the input `calibrations`
  object with two additional columns storing results from the mrca
  search with
  [`phytools::findMRCA()`](https://rdrr.io/pkg/phytools/man/findMRCA.html):
  `$mrca_node_number` and `$mrca_node_name`.

## Details

The function takes pairs of taxon names in a secondary calibrations data
frame, and looks for them in the vector of tip labels of the tree. If
both are present, then it gets the node that represents the most recent
common ancestor (mrca) for that pair of taxa in the tree. Nodes of input
`phy` can be named or not.
