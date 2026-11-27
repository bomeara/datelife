# Making a BLADJ chronogram

\
[`library`](https://rdrr.io/r/base/library.html)`(`[`datelife`](https://github.com/phylotastic/datelife)`)`\
[`library`](https://rdrr.io/r/base/library.html)`(`[`phangorn`](https://github.com/KlausVigo/phangorn)`)`\
`#> Loading required package: ape`

When we have no initial branch lengths to perform a phylogenetic dating
analysis, we can use programs like BLADJ or MrBayes that can smooth node
ages in the absence of any genetic data.

The function
[`use_calibrations_bladj.matchedCalibrations()`](https://bomeara.github.io/datelife/reference/use_calibrations_bladj.matchedCalibrations.md)
takes the output of function
[`get_all_calibrations()`](https://bomeara.github.io/datelife/reference/get_all_calibrations.md):

\
[`make_bold_otol_tree`](https://bomeara.github.io/datelife/reference/make_bold_otol_tree.md)`(``input ``=`` ``"Canis"``)`
