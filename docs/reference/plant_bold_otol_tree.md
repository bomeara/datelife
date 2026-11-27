# Some plants chronogram

Some plants chronogram

## Usage

``` r
plant_bold_otol_tree
```

## Format

A phylo object with 6 tips and 5 internal nodes

- edge:

  Integer vector with edge (branch) numbers

- tip.label:

  Character vector with species names of plants

- Nnode:

  Integer vector with the number of nodes

- node.label:

  Character vector with node names

- edge.length:

  Numeric vector with edge (branch) lengths

## Source

<http://opentreeoflife.org>

<http://www.boldsystems.org>

## Details

Generated with make_bold_otol_tree(input = "((Zea mays,Oryza
sativa),((Arabidopsis thaliana,(Glycine max,Medicago sativa)),Solanum
lycopersicum)Pentapetalae);") usethis::use_data(plant_bold_otol_tree)

## Author

Luna L. Sanchez-Reyes <lsanche7@utk.edu>

Brian O'Meara <bomeara@utk.edu>
