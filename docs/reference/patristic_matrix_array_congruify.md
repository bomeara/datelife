# `patristic_matrix_array_congruify` is used for patristic_matrix_array_subset_both and patristic_matrix_array_congruify.

`patristic_matrix_array_congruify` is used for
patristic_matrix_array_subset_both and patristic_matrix_array_congruify.

## Usage

``` r
patristic_matrix_array_congruify(
  patristic_matrix_array,
  taxa,
  phy = NULL,
  dating_method = "PATHd8"
)
```

## Arguments

- patristic_matrix_array:

  A patristic matrix array, `rownames` and `colnames` must be taxa.

- taxa:

  Vector of taxon names to get a subset for.

- phy:

  A user tree to congruify as `phylo` object (ape).

- dating_method:

  The method used for tree dating.

## Value

A patristic matrix with ages for the target taxa.
