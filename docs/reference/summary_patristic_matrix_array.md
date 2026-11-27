# Summarize patristic matrix array (by default, median). Used inside: summarize_datelife_result.

Summarize patristic matrix array (by default, median). Used inside:
summarize_datelife_result.

## Usage

``` r
summary_patristic_matrix_array(patristic_matrix_array, fn = stats::median)
```

## Arguments

- patristic_matrix_array:

  3D array of patristic matrices

- fn:

  The function to use to summarize

## Value

A 2d array with the median (or max, or mean, etc) of the input array
