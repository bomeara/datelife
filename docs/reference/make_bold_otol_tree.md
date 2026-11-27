# Use genetic data from the Barcode of Life Database (BOLD) to reconstruct branch lengths on a tree.

`make_bold_otol_tree` takes taxon names from a tree topology or a vector
of names to search for genetic markers in the Barcode of Life Database
(BOLD), create an alignment, and reconstruct branch lengths on a tree
topology with Maximum Likelihood.

## Usage

``` r
make_bold_otol_tree(
  input = c("Rhea americana", "Struthio camelus", "Gallus gallus"),
  marker = "COI",
  otol_version = "v3",
  chronogram = TRUE,
  doML = FALSE,
  aligner = "muscle",
  ...
)
```

## Arguments

- input:

  One of the following:

  A character vector

  : With taxon names as a single comma separated starting or
    concatenated with [`c()`](https://rdrr.io/r/base/c.html).

  A phylogenetic tree with taxon names as tip labels

  : As a `phylo` or `multiPhylo` object, OR as a newick character
    string.

  A `datelifeQuery` object

  : An output from
    [`make_datelife_query()`](https://bomeara.github.io/datelife/reference/make_datelife_query.md).

- marker:

  A character vector indicating the gene from BOLD system to be used for
  branch length estimation.

- otol_version:

  Version of Open Tree of Life to use

- chronogram:

  Default to `TRUE`, branch lengths returned are estimated with
  [`ape::chronoMPL()`](https://rdrr.io/pkg/ape/man/chronoMPL.html). If
  `FALSE`, branch lengths returned are estimated with
  [`phangorn::acctran()`](https://klausvigo.github.io/phangorn/reference/parsimony.html)
  and represent relative substitution rates.

- doML:

  Default to `FALSE`. If `TRUE`, it does a ML branch length optimization
  with
  [`phangorn::optim.pml()`](https://klausvigo.github.io/phangorn/reference/pml.html).

- aligner:

  A character vector indicating whether to use MAFFT or MUSCLE to align
  BOLD sequences. It is not case sensitive. Default to MUSCLE, supported
  using the
  [msa](https://bioconductor.org/packages/release/bioc/html/msa.html)
  package from Bioconductor, which needs to be installed using
  [`BiocManager::install()`](https://bioconductor.github.io/BiocManager/reference/install.html).

- ...:

  Arguments passed on to
  [`get_otol_synthetic_tree`](https://bomeara.github.io/datelife/reference/get_otol_synthetic_tree.md)

  `resolve`

  : Defaults to `TRUE`. Whether to resolve the tree at random or not.

  `ott_ids`

  : If not NULL, it takes this argument and ignores input. A numeric
    vector of ott ids obtained with
    [`rotl::taxonomy_taxon_info()`](https://docs.ropensci.org/rotl/reference/taxonomy_taxon_info.html)
    or
    [`rotl::tnrs_match_names()`](https://docs.ropensci.org/rotl/reference/tnrs_match_names.html)
    or
    [`tnrs_match()`](https://bomeara.github.io/datelife/reference/tnrs_match.md).

## Value

A `phylo` object. If there are enough BOLD sequences available for the
`input` taxon names, the function returns a tree with branch lengths
proportional to relative substitution rate. If not enough BOLD sequences
are available for the `input` taxon names, the function returns the
topology given as `input`, or a synthetic Open Tree of Life for the
taxon names given in `input`, obtained with
[`get_otol_synthetic_tree()`](https://bomeara.github.io/datelife/reference/get_otol_synthetic_tree.md).

## Details

If `input` is a `phylo` object or a newick string, it is used as
backbone topology. If `input` is a character vector of taxon names, an
induced synthetic OpenTree subtree is used as backbone.
