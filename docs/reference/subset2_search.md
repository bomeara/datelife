# A list with datelifeQuery and datelifeResult objects from a search of taxon names from subset2_taxa

A list with datelifeQuery and datelifeResult objects from a search of
taxon names from subset2_taxa

## Usage

``` r
subset2_search
```

## Format

A list with two named elements. datelifeResult object with 24 patristic
matrices

- datelife_query:

  A datelifeQuery object using names_subset 2 as input.

- datelife_result:

  A datelifeResult object resulting from a search of names in
  datelifeQuery

## Details

Generated with: datelife_query \<- make_datelife_query(subset2_taxa)
datelife_result \<- get_datelife_result(datelife_query) subset2_search
\<- list(query = datelife_query, result = datelife_result)
usethis::use_data(subset2_search, overwrite = TRUE)
