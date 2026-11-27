# Choose an ultrametric phylo object from [`cluster_patristicmatrix()`](https://bomeara.github.io/datelife/reference/cluster_patristicmatrix.md) obtained with a particular clustering method, or the next best tree. If there are no ultrametric trees, it does not force them to be ultrametric.

Choose an ultrametric phylo object from
[`cluster_patristicmatrix()`](https://bomeara.github.io/datelife/reference/cluster_patristicmatrix.md)
obtained with a particular clustering method, or the next best tree. If
there are no ultrametric trees, it does not force them to be
ultrametric.

## Usage

``` r
choose_cluster(phycluster, clustering_method = "nj")
```

## Arguments

- phycluster:

  An output from
  [`cluster_patristicmatrix()`](https://bomeara.github.io/datelife/reference/cluster_patristicmatrix.md)

- clustering_method:

  A character vector indicating the method to construct the tree.
  Options are:

  nj

  : Neighbor-Joining method applied with
    [`ape::nj()`](https://rdrr.io/pkg/ape/man/nj.html).

  upgma

  : Unweighted Pair Group Method with Arithmetic Mean method applied
    with
    [`phangorn::upgma()`](https://klausvigo.github.io/phangorn/reference/upgma.html).

  bionj

  : An improved version of the Neighbor-Joining method applied with
    [`ape::bionj()`](https://rdrr.io/pkg/ape/man/bionj.html).

  triangle

  : Triangles method applied with
    [`ape::triangMtd()`](https://rdrr.io/pkg/ape/man/triangMtd.html)

  mvr

  : Minimum Variance Reduction method applied with
    [`ape::mvr()`](https://rdrr.io/pkg/ape/man/mvr.html).

## Value

A `phylo` object or `NA`.
