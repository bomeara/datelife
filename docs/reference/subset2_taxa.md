# Long list of \>2.7k virus, bacteria, plant and animal taxon names

Long list of \>2.7k virus, bacteria, plant and animal taxon names

## Usage

``` r
subset2_taxa
```

## Format

A character vector of length 2778

## Source

<https://github.com/phylotastic/rphylotastic/tree/master/tests/testthat>

## Details

Generated with: subset2_taxa \<-
rphylotastic::url_get_scientific_names("https://github.com/phylotastic/rphylotastic/blob/master/tests/testthat/subset2.txt")
usethis::use_data(subset2_taxa)
