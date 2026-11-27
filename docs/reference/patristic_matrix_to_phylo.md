# Convert a patristic matrix to a `phylo` object.

Function `patristic_matrix_to_phylo` is used inside
[`summarize_datelife_result()`](https://bomeara.github.io/datelife/reference/summarize_datelife_result.md).

## Usage

``` r
patristic_matrix_to_phylo(
  patristic_matrix,
  clustering_method = "nj",
  fix_negative_brlen = TRUE,
  fixing_method = 0,
  ultrametric = TRUE,
  variance_matrix = NULL
)
```

## Arguments

- patristic_matrix:

  A patristic matrix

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

- fix_negative_brlen:

  Boolean indicating whether to fix negative branch lengths in resulting
  tree or not. Default to `TRUE`.

- fixing_method:

  A character vector specifying the method to fix branch lengths:
  "bladj", "mrbayes" or a number to be assigned to all branches meeting
  fixing_criterion

- ultrametric:

  Boolean indicating whether to force ultrametric or not.

- variance_matrix:

  A variance matrix from a `datelifeResult` object, usually an output
  from
  [`datelife_result_variance_matrix()`](https://bomeara.github.io/datelife/reference/datelife_result_variance_matrix.md).
  Only used if `clustering_method = "mvr"`.

## Value

A rooted `phylo` object.

## Details

We might add the option to insert a function as `clustering_method` in
the future. Before, we had hard-coded the function to try
Neighbor-Joining (NJ) first; if it errors, it will try UPGMA. Now, it
uses NJ for a "phylo_all" summary, and we are using our own algorithm to
get a tree from a summary matrix.
