# Convert list of patristic matrices to a 3D array.

`patristic_matrix_list_to_array` us ised inside
[`summarize_datelife_result()`](https://bomeara.github.io/datelife/reference/summarize_datelife_result.md),
[`patristic_matrix_array_congruify()`](https://bomeara.github.io/datelife/reference/patristic_matrix_array_congruify.md).

## Usage

``` r
patristic_matrix_list_to_array(patristic_matrix_list, pad = TRUE)
```

## Arguments

- patristic_matrix_list:

  List of patristic matrices

- pad:

  If TRUE, pad missing entries

## Value

A 3d array of patristic matrices
