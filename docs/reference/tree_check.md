# Checks if a tree is a phylo class object otherwise it uses input_process. Additionally it can check if tree is a chronogram with phylo_check

Checks if a tree is a phylo class object otherwise it uses
input_process. Additionally it can check if tree is a chronogram with
phylo_check

## Usage

``` r
tree_check(tree = NULL, ...)
```

## Arguments

- tree:

  A tree either as a newick character string or as a `phylo` object.

- ...:

  Arguments passed on to
  [`phylo_check`](https://bomeara.github.io/datelife/reference/phylo_check.md)

  `brlen`

  : Boolean. If `TRUE` it checks if `phylo` object has branch lengths.

  `dated`

  : Boolean. If `TRUE` it checks if `phylo` object is ultrametric.

## Value

If tree is correctly formatted, it returns a `phylo` object.
