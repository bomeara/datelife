# Test the name order of a patristic matrix so that row and column labels are in alphabetical order.

`patristic_matrix_name_order_test` is only used in
[`patristic_matrix_list_to_array()`](https://bomeara.github.io/datelife/reference/patristic_matrix_list_to_array.md).

## Usage

``` r
patristic_matrix_name_order_test(
  patristic_matrix,
  standard.rownames,
  standard.colnames
)
```

## Arguments

- patristic_matrix:

  A patristic matrix, `rownames` and `colnames` must be taxa.

- standard.rownames:

  A character vector of row names.

- standard.colnames:

  A character vector of column names.

## Value

Boolean.
