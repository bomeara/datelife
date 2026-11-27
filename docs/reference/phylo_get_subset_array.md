# Get a subset array from a `phylo` object

Get a subset array from a `phylo` object

## Usage

``` r
phylo_get_subset_array(
  reference_tree,
  taxa,
  phy4 = NULL,
  dating_method = "PATHd8"
)
```

## Arguments

- reference_tree:

  A `phylo` object.

- taxa:

  Vector of taxon names to get a subset for.

- phy4:

  A user tree to congruify in `phylo4` format (phylobase).

- dating_method:

  The method used for tree dating.

## Value

A list with a patristic matrix array and a `$problem` if any.
