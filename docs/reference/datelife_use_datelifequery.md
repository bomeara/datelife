# Generate one or multiple chronograms for a set of taxon names given as a `datelifeQuery` object.

`datelife_use` gets secondary calibrations available for any pair of
given taxon names, mined from the
[opentree_chronograms](https://bomeara.github.io/datelife/reference/opentree_chronograms.md)
object, congruifies them, and uses them to date a given tree topology
with the algorithm defined in `dating_method`. If no tree topology is
provided, it will attempt to get one for the given taxon names from Open
Tree of Life synthetic tree, using
[`make_bold_otol_tree()`](https://bomeara.github.io/datelife/reference/make_bold_otol_tree.md).

## Usage

``` r
datelife_use_datelifequery(
  datelife_query = NULL,
  dating_method = "bladj",
  each = FALSE
)
```

## Arguments

- datelife_query:

  A `datelifeQuery` object, usually an output of
  [`make_datelife_query()`](https://bomeara.github.io/datelife/reference/make_datelife_query.md).

- dating_method:

  Tree dating algorithm to use. Options are "bladj" or "pathd8" (Webb et
  al., 2008,
  [doi:10.1093/bioinformatics/btn358](https://doi.org/10.1093/bioinformatics/btn358)
  ; Britton et al., 2007,
  [doi:10.1080/10635150701613783](https://doi.org/10.1080/10635150701613783)
  ).

- each:

  Boolean, default to `FALSE`: all calibrations are returned in the same
  `data.frame`. If `TRUE`, calibrations from each chronogram are
  returned in separate data frames.

## Value

A `phylo` or `multiPhylo` object with branch lengths proportional to
time.

## Details

If `phy` has no branch lengths, `dating_method` is ignores, and the
function applies secondary calibrations to date the tree with the BLADJ
algorithm. See
[`make_bladj_tree()`](https://bomeara.github.io/datelife/reference/make_bladj_tree.md)
and
[`use_calibrations_bladj()`](https://bomeara.github.io/datelife/reference/use_calibrations_bladj.md).
If `phy` has branch lengths, the function can use the PATHd8 algorithm.
See
[`use_calibrations_pathd8()`](https://bomeara.github.io/datelife/reference/use_calibrations_pathd8.md).

## More

The output object stores the used `calibrations` and `dating_method` as
`attributes(output)$datelife_calibrations` and
`attributes(output)$dating_method`.
