# Cluster a patristic matrix into a tree with various methods.

Cluster a patristic matrix into a tree with various methods.

## Usage

``` r
cluster_patristicmatrix(patristic_matrix, variance_matrix = NULL)
```

## Arguments

- patristic_matrix:

  A patristic matrix

- variance_matrix:

  A variance matrix from a `datelifeResult` object, usually an output
  from
  [`datelife_result_variance_matrix()`](https://bomeara.github.io/datelife/reference/datelife_result_variance_matrix.md).
  Only used if `clustering_method = "mvr"`.

## Value

A list of trees obtained with clustering methods detailed in
[`patristic_matrix_to_phylo()`](https://bomeara.github.io/datelife/reference/patristic_matrix_to_phylo.md).

## Details

If clustering method fails, `NA` is returned.
