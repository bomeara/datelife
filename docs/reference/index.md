# Package index

## All functions

- [`birds_and_cats`](http://phylotastic.org/datelife/reference/birds_and_cats.md)
  : A multiPhylo object with trees resulting from a datelife search of
  some birds and cats species

- [`build_grove_list()`](http://phylotastic.org/datelife/reference/build_grove_list.md)
  : Build grove list

- [`build_grove_matrix()`](http://phylotastic.org/datelife/reference/build_grove_matrix.md)
  : Find the grove for a group of chronograms and build a matrix.

- [`check_conflicting_calibrations()`](http://phylotastic.org/datelife/reference/check_conflicting_calibrations.md)
  : Check for conflicting calibrations.

- [`check_ott_input()`](http://phylotastic.org/datelife/reference/check_ott_input.md)
  :

  Check input for usage in other `datelife` functions

- [`choose_cluster()`](http://phylotastic.org/datelife/reference/choose_cluster.md)
  :

  Choose an ultrametric phylo object from
  [`cluster_patristicmatrix()`](http://phylotastic.org/datelife/reference/cluster_patristicmatrix.md)
  obtained with a particular clustering method, or the next best tree.
  If there are no ultrametric trees, it does not force them to be
  ultrametric.

- [`classification_paths_from_taxonomy()`](http://phylotastic.org/datelife/reference/classification_paths_from_taxonomy.md)
  : Gets classification paths for a vector of taxa

- [`clean_ott_chronogram()`](http://phylotastic.org/datelife/reference/clean_ott_chronogram.md)
  : Clean up some issues with Open Tree of Life chronograms For now
  it 1) checks unmapped taxa and maps them with tnrs_match.phylo, 2)
  roots the chronogram if unrooted

- [`clean_taxon_info_children()`](http://phylotastic.org/datelife/reference/clean_taxon_info_children.md)
  :

  Identify, extract and clean taxonomic children names from a
  `taxonomy_taxon_info()` output.

- [`clean_tnrs()`](http://phylotastic.org/datelife/reference/clean_tnrs.md)
  :

  Eliminates unmatched (NAs) and invalid taxa from a
  [`rotl::tnrs_match_names()`](https://docs.ropensci.org/rotl/reference/tnrs_match_names.html)
  or
  [`tnrs_match()`](http://phylotastic.org/datelife/reference/tnrs_match.md)
  output Useful to get ott ids to retrieve an induced synthetic Open
  Tree of Life. Needed because using `include_suppressed = FALSE` in
  [`rotl::tnrs_match_names()`](https://docs.ropensci.org/rotl/reference/tnrs_match_names.html)
  does not drop all invalid taxa.

- [`cluster_patristicmatrix()`](http://phylotastic.org/datelife/reference/cluster_patristicmatrix.md)
  : Cluster a patristic matrix into a tree with various methods.

- [`congruify_and_check()`](http://phylotastic.org/datelife/reference/congruify_and_check.md)
  : Congruify and Check.

- [`congruify_and_mrca_multiPhylo()`](http://phylotastic.org/datelife/reference/congruify_and_mrca_multiPhylo.md)
  : Congruify nodes of a tree topology to nodes from a source
  chronogram, and find the mrca nodes

- [`congruify_and_mrca_phylo()`](http://phylotastic.org/datelife/reference/congruify_and_mrca_phylo.md)
  : Congruify nodes of a tree topology to nodes from a source
  chronogram, and find the mrca nodes

- [`contributor_cache`](http://phylotastic.org/datelife/reference/contributor_cache.md)
  : Information on contributors, authors, study ids and clades from
  studies with chronograms in Open Tree of Life (Open Tree)

- [`date_with_pbdb()`](http://phylotastic.org/datelife/reference/date_with_pbdb.md)
  : Date with Paleobiology Database and paleotree.

- [`datelife_authors_tabulate()`](http://phylotastic.org/datelife/reference/datelife_authors_tabulate.md)
  : Return the relevant authors for a set of studies.

- [`datelife_result_MRCA()`](http://phylotastic.org/datelife/reference/datelife_result_MRCA.md)
  :

  Get a numeric vector of MRCAs from a `datelifeResult` object. Used in
  [`summarize_datelife_result()`](http://phylotastic.org/datelife/reference/summarize_datelife_result.md).

- [`datelife_result_median()`](http://phylotastic.org/datelife/reference/datelife_result_median.md)
  :

  Get a median summary chronogram from a `datelifeResult` object.

- [`datelife_result_median_matrix()`](http://phylotastic.org/datelife/reference/datelife_result_median_matrix.md)
  :

  Compute a median matrix of a `datelifeResult` object.

- [`datelife_result_sdm_matrix()`](http://phylotastic.org/datelife/reference/datelife_result_sdm_matrix.md)
  :

  Go from a `datelifeResult` object to a Super Distance Matrix (SDM)
  using weighting = "flat"

- [`datelife_result_sdm_phylo()`](http://phylotastic.org/datelife/reference/datelife_result_sdm_phylo.md)
  :

  Reconstruct a supertree from a `datelifeResult` object using the Super
  Distance Matrix (SDM) method.

- [`datelife_result_study_index()`](http://phylotastic.org/datelife/reference/datelife_result_study_index.md)
  : Find the index of relevant studies in a cached chronogram database.

- [`datelife_result_variance_matrix()`](http://phylotastic.org/datelife/reference/datelife_result_variance_matrix.md)
  :

  Compute a variance matrix of a `datelifeResult` object.

- [`datelife_search()`](http://phylotastic.org/datelife/reference/datelife_search.md)
  : Get scientific, peer-reviewed information on time of lineage
  divergence openly available for a given set of taxon names

- [`datelife_use()`](http://phylotastic.org/datelife/reference/datelife_use.md)
  : Generate one or multiple chronograms for a set of given taxon names.

- [`datelife_use_datelifequery()`](http://phylotastic.org/datelife/reference/datelife_use_datelifequery.md)
  :

  Generate one or multiple chronograms for a set of taxon names given as
  a `datelifeQuery` object.

- [`.get_ott_lineage()`](http://phylotastic.org/datelife/reference/dot-get_ott_lineage.md)
  :

  Get the lineage of a set of taxa. `.get_ott_lineage` uses
  [`rotl::taxonomy_taxon_info()`](https://docs.ropensci.org/rotl/reference/taxonomy_taxon_info.html)
  with `include_lineage = TRUE`.

- [`extract_calibrations_dateliferesult()`](http://phylotastic.org/datelife/reference/extract_calibrations_dateliferesult.md)
  :

  Use congruification to extract secondary calibrations from a
  `datelifeResult` object.

- [`extract_calibrations_phylo()`](http://phylotastic.org/datelife/reference/extract_calibrations_phylo.md)
  :

  Use congruification to extract secondary calibrations from a `phylo`
  or `multiPhylo` object with branch lengths proportional to time.

- [`extract_ott_ids()`](http://phylotastic.org/datelife/reference/extract_ott_ids.md)
  : Extract numeric OTT ids from a character vector that combines taxon
  names and OTT ids.

- [`felid_gdr_phylo_all`](http://phylotastic.org/datelife/reference/felid_gdr_phylo_all.md)
  : datelifeSummary of a datelifeResult object of all Felidae species.

- [`felid_sdm`](http://phylotastic.org/datelife/reference/felid_sdm.md)
  : SDM tree of a datelifeResult object of all Felidae species.

- [`filter_for_grove()`](http://phylotastic.org/datelife/reference/filter_for_grove.md)
  :

  Filter a `datelifeResult` object to find the largest grove.

- [`force_ultrametric()`](http://phylotastic.org/datelife/reference/force_ultrametric.md)
  :

  Force a non-ultrametric `phylo` object to be ultrametric with
  [`phytools::force.ultrametric()`](https://rdrr.io/pkg/phytools/man/force.ultrametric.html).

- [`get_all_calibrations()`](http://phylotastic.org/datelife/reference/get_all_calibrations.md)
  : Get secondary calibrations from a chronogram database for a set of
  given taxon names

- [`get_all_descendant_species()`](http://phylotastic.org/datelife/reference/get_all_descendant_species.md)
  : Quickly get all species belonging to a taxon from the Open Tree of
  Life Taxonomy (OTT)

- [`get_best_grove()`](http://phylotastic.org/datelife/reference/get_best_grove.md)
  :

  Get grove from a `datelifeResult` object that can be converted to
  phylo from a median summary matrix

- [`get_biggest_multiphylo()`](http://phylotastic.org/datelife/reference/get_biggest_multiphylo.md)
  : Get the tree with the most tips from a multiPhylo object: the
  biggest tree.

- [`get_bold_data()`](http://phylotastic.org/datelife/reference/get_bold_data.md)
  : Get genetic data from the Barcode of Life Database (BOLD) for a set
  of taxon names.

- [`get_calibrations_datelifequery()`](http://phylotastic.org/datelife/reference/get_calibrations_datelifequery.md)
  :

  Search and extract available secondary calibrations for taxon names in
  a given `datelifeQuery` object

- [`get_calibrations_vector()`](http://phylotastic.org/datelife/reference/get_calibrations_vector.md)
  : Search and extract secondary calibrations for a given character
  vector of taxon names

- [`get_dated_otol_induced_subtree()`](http://phylotastic.org/datelife/reference/get_dated_otol_induced_subtree.md)
  : Get a dated OpenTree induced synthetic subtree from a set of given
  taxon names, from blackrim's FePhyFoFum service.

- [`get_datelife_result()`](http://phylotastic.org/datelife/reference/get_datelife_result.md)
  : Get a patristic matrix of time of lineage divergence data for a
  given set of taxon names

- [`get_datelife_result_datelifequery()`](http://phylotastic.org/datelife/reference/get_datelife_result_datelifequery.md)
  :

  Get a list of patristic matrices from a given `datelifeQuery` object

- [`get_fossil_range()`](http://phylotastic.org/datelife/reference/get_fossil_range.md)
  : Get the ages for a taxon from PBDB

- [`get_goodmatrices()`](http://phylotastic.org/datelife/reference/get_goodmatrices.md)
  :

  Get indices of good matrices to apply Super Distance Matrix (SDM)
  method with
  [`make_sdm()`](http://phylotastic.org/datelife/reference/make_sdm.md).

- [`get_mrbayes_node_constraints()`](http://phylotastic.org/datelife/reference/get_mrbayes_node_constraints.md)
  : Makes a block of node constraints and node calibrations for a
  MrBayes run file from a list of taxa and ages, or from a dated tree

- [`get_opentree_chronograms()`](http://phylotastic.org/datelife/reference/get_opentree_chronograms.md)
  [`get_otol_chronograms()`](http://phylotastic.org/datelife/reference/get_opentree_chronograms.md)
  : Get all chronograms from Open Tree of Life database using direct
  call from Open Tree API

- [`get_opentree_chronograms_slow()`](http://phylotastic.org/datelife/reference/get_opentree_chronograms_slow.md)
  : Get all chronograms from Open Tree of Life database

- [`get_opentree_species()`](http://phylotastic.org/datelife/reference/get_opentree_species.md)
  : Get all species belonging to a taxon from the Open Tree of Life
  Taxonomy (OTT)

- [`get_otol_synthetic_tree()`](http://phylotastic.org/datelife/reference/get_otol_synthetic_tree.md)
  : Get an Open Tree of Life synthetic subtree of a set of given taxon
  names.

- [`get_ott_children()`](http://phylotastic.org/datelife/reference/get_ott_children.md)
  :

  Use this instead of
  [`rotl::tol_subtree()`](https://docs.ropensci.org/rotl/reference/tol_subtree.html)
  when taxa are not in synthesis tree and you still need to get all
  species or an induced OpenTree subtree

- [`get_ott_clade()`](http://phylotastic.org/datelife/reference/get_ott_clade.md)
  : Get the Open Tree of Life Taxonomic identifiers (OTT ids) and name
  of one or several given taxonomic ranks from one or more input taxa.

- [`get_ott_lineage()`](http://phylotastic.org/datelife/reference/get_ott_lineage.md)
  : Get the Open Tree of Life Taxonomic identifier (OTT id) and name of
  all lineages from one or more input taxa.

- [`get_subset_array_dispatch()`](http://phylotastic.org/datelife/reference/get_subset_array_dispatch.md)
  : Figure out which subset function to use.

- [`get_taxon_summary()`](http://phylotastic.org/datelife/reference/get_taxon_summary.md)
  :

  Get a taxon summary of a `datelifeResult` object.

- [`get_tnrs_names()`](http://phylotastic.org/datelife/reference/get_tnrs_names.md)
  : Process a character vector of taxon names with TNRS

- [`get_valid_children()`](http://phylotastic.org/datelife/reference/get_valid_children.md)
  : Extract valid children from given taxonomic name(s) or Open Tree of
  Life Taxonomic identifiers (OTT ids) from a taxonomic source.

- [`input_process()`](http://phylotastic.org/datelife/reference/input_process.md)
  : Process a phylo object or a character string to determine if it's
  correct newick

- [`is_datelife_query()`](http://phylotastic.org/datelife/reference/is_datelife_query.md)
  :

  Check if input is a `datelifeQuery` object

- [`is_datelife_result_empty()`](http://phylotastic.org/datelife/reference/is_datelife_result_empty.md)
  : Check if we obtained an empty search with the given taxon name(s).

- [`is_good_chronogram()`](http://phylotastic.org/datelife/reference/is_good_chronogram.md)
  : Check if a tree is a valid chronogram.

- [`is_n_overlap()`](http://phylotastic.org/datelife/reference/is_n_overlap.md)
  : Function for computing n-overlap for two vectors of names (ie.,
  phy1\$tip.label, phy2\$tip.label) and seeing if they have n overlap

- [`make_all_associations()`](http://phylotastic.org/datelife/reference/make_all_associations.md)
  : Find all authors and where they have deposited their trees

- [`make_bladj_tree()`](http://phylotastic.org/datelife/reference/make_bladj_tree.md)
  : Use the BLADJ algorithm to get a chronogram from a tree topology for
  which you have age data for some of its nodes.

- [`make_bold_otol_tree()`](http://phylotastic.org/datelife/reference/make_bold_otol_tree.md)
  : Use genetic data from the Barcode of Life Database (BOLD) to
  reconstruct branch lengths on a tree.

- [`make_contributor_cache()`](http://phylotastic.org/datelife/reference/make_contributor_cache.md)
  : Create a cache from Open Tree of Life

- [`make_datelife_query()`](http://phylotastic.org/datelife/reference/make_datelife_query.md)
  :

  Go from taxon names to a `datelifeQuery` object

- [`make_datelife_query2()`](http://phylotastic.org/datelife/reference/make_datelife_query2.md)
  :

  Go from taxon names to a `datelifeQuery` object

- [`make_mrbayes_runfile()`](http://phylotastic.org/datelife/reference/make_mrbayes_runfile.md)
  : Make a mrBayes run block file with a constraint topology and a set
  of node calibrations and missing taxa

- [`make_mrbayes_tree()`](http://phylotastic.org/datelife/reference/make_mrbayes_tree.md)
  : Take a constraint tree and use mrBayes to get node ages and branch
  lengths given a set of node calibrations without any data.

- [`make_otol_associations()`](http://phylotastic.org/datelife/reference/make_otol_associations.md)
  : Associate Open Tree of Life authors with studies

- [`make_overlap_table()`](http://phylotastic.org/datelife/reference/make_overlap_table.md)
  : Create an overlap table

- [`make_sdm()`](http://phylotastic.org/datelife/reference/make_sdm.md)
  :

  Make a Super Distance Matrix (SDM) from a list of good matrices
  obtained with
  [`get_goodmatrices()`](http://phylotastic.org/datelife/reference/get_goodmatrices.md)

- [`make_treebase_associations()`](http://phylotastic.org/datelife/reference/make_treebase_associations.md)
  : Associate TreeBase authors with studies

- [`make_treebase_cache()`](http://phylotastic.org/datelife/reference/make_treebase_cache.md)
  : Create a cache from TreeBase

- [`map_nodes_ott()`](http://phylotastic.org/datelife/reference/map_nodes_ott.md)
  : Add Open Tree of Life Taxonomy to tree nodes.

- [`match_all_calibrations()`](http://phylotastic.org/datelife/reference/match_all_calibrations.md)
  : Match calibrations to nodes of a given tree

- [`matrices_to_table()`](http://phylotastic.org/datelife/reference/matrices_to_table.md)
  : Go from a list of patristic distance matrix to a table of node ages

- [`matrix_to_table()`](http://phylotastic.org/datelife/reference/matrix_to_table.md)
  : Go from a patristic distance matrix to a node ages table

- [`message_multiphylo()`](http://phylotastic.org/datelife/reference/message_multiphylo.md)
  :

  Message for a `multiPhylo` input

- [`missing_taxa_check()`](http://phylotastic.org/datelife/reference/missing_taxa_check.md)
  : Checks that missing_taxa argument is ok to be used by
  make_mrbayes_runfile inside tree_add_dates functions.

- [`mrca_calibrations()`](http://phylotastic.org/datelife/reference/mrca_calibrations.md)
  :

  Identify nodes of a tree topology that are most recent common ancestor
  (mrca) of taxon pairs from a `calibrations` object

- [`opentree_chronograms`](http://phylotastic.org/datelife/reference/opentree_chronograms.md)
  : Chronogram database

- [`patristic_matrix_MRCA()`](http://phylotastic.org/datelife/reference/patristic_matrix_MRCA.md)
  :

  Get time of MRCA from patristic matrix. Used in
  [`datelife_result_MRCA()`](http://phylotastic.org/datelife/reference/datelife_result_MRCA.md).

- [`patristic_matrix_array_congruify()`](http://phylotastic.org/datelife/reference/patristic_matrix_array_congruify.md)
  :

  `patristic_matrix_array_congruify` is used for
  patristic_matrix_array_subset_both and
  patristic_matrix_array_congruify.

- [`patristic_matrix_array_phylo_congruify()`](http://phylotastic.org/datelife/reference/patristic_matrix_array_phylo_congruify.md)
  :

  Congruify a patristic matrix array from a given `phylo` object.

- [`patristic_matrix_array_split()`](http://phylotastic.org/datelife/reference/patristic_matrix_array_split.md)
  : Split a patristic matrix array Used inside:
  patristic_matrix_array_congruify

- [`patristic_matrix_array_subset()`](http://phylotastic.org/datelife/reference/patristic_matrix_array_subset.md)
  : Subset a patristic matrix array

- [`patristic_matrix_array_subset_both()`](http://phylotastic.org/datelife/reference/patristic_matrix_array_subset_both.md)
  : Are all desired taxa in the patristic matrix array?

- [`patristic_matrix_list_to_array()`](http://phylotastic.org/datelife/reference/patristic_matrix_list_to_array.md)
  : Convert list of patristic matrices to a 3D array.

- [`patristic_matrix_name_order_test()`](http://phylotastic.org/datelife/reference/patristic_matrix_name_order_test.md)
  : Test the name order of a patristic matrix so that row and column
  labels are in alphabetical order.

- [`patristic_matrix_name_reorder()`](http://phylotastic.org/datelife/reference/patristic_matrix_name_reorder.md)
  : Reorder a matrix so that row and column labels are in alphabetical
  order.

- [`patristic_matrix_pad()`](http://phylotastic.org/datelife/reference/patristic_matrix_pad.md)
  : Fill in empty cells in a patristic matrix for missing taxa.

- [`patristic_matrix_taxa_all_matching()`](http://phylotastic.org/datelife/reference/patristic_matrix_taxa_all_matching.md)
  : Are all desired taxa in the patristic matrix?

- [`patristic_matrix_to_newick()`](http://phylotastic.org/datelife/reference/patristic_matrix_to_newick.md)
  : Convert patristic matrix to a newick string. Used inside:
  summarize_datelife_result.

- [`patristic_matrix_to_phylo()`](http://phylotastic.org/datelife/reference/patristic_matrix_to_phylo.md)
  :

  Convert a patristic matrix to a `phylo` object.

- [`patristic_matrix_unpad()`](http://phylotastic.org/datelife/reference/patristic_matrix_unpad.md)
  :

  Function to remove missing taxa from a `datelifeResult` object.

- [`phylo_check()`](http://phylotastic.org/datelife/reference/phylo_check.md)
  :

  Checks if `phy` is a `phylo` object and/or a chronogram.

- [`phylo_congruify()`](http://phylotastic.org/datelife/reference/phylo_congruify.md)
  :

  Congruify a reference tree and a target tree given as `phylo` objects.

- [`phylo_generate_uncertainty()`](http://phylotastic.org/datelife/reference/phylo_generate_uncertainty.md)
  : Generate uncertainty in branch lengths using a lognormal.

- [`phylo_get_node_numbers()`](http://phylotastic.org/datelife/reference/phylo_get_node_numbers.md)
  : Gets node numbers from any phylogeny

- [`phylo_get_subset_array()`](http://phylotastic.org/datelife/reference/phylo_get_subset_array.md)
  :

  Get a subset array from a `phylo` object

- [`phylo_get_subset_array_congruify()`](http://phylotastic.org/datelife/reference/phylo_get_subset_array_congruify.md)
  :

  Get a congruified subset array from a `phylo` object

- [`phylo_has_brlen()`](http://phylotastic.org/datelife/reference/phylo_has_brlen.md)
  : Check if a tree has branch lengths

- [`phylo_prune_missing_taxa()`](http://phylotastic.org/datelife/reference/phylo_prune_missing_taxa.md)
  :

  Prune missing taxa from a `phylo` object Used inside
  phylo_get_subset_array and phylo_get_subset_array_congruify.

- [`phylo_subset_both()`](http://phylotastic.org/datelife/reference/phylo_subset_both.md)
  :

  Subset a reference and a target tree given as `phylo` objects.

- [`phylo_tiplabel_space_to_underscore()`](http://phylotastic.org/datelife/reference/phylo_tiplabel_space_to_underscore.md)
  : Convert spaces to underscores in trees.

- [`phylo_tiplabel_underscore_to_space()`](http://phylotastic.org/datelife/reference/phylo_tiplabel_underscore_to_space.md)
  : Convert underscores to spaces in trees.

- [`phylo_to_patristic_matrix()`](http://phylotastic.org/datelife/reference/phylo_to_patristic_matrix.md)
  :

  Get a patristic matrix from a `phylo` object.

- [`pick_grove()`](http://phylotastic.org/datelife/reference/pick_grove.md)
  : Pick a grove in the case of multiple groves in a set of trees.

- [`plant_bold_otol_tree`](http://phylotastic.org/datelife/reference/plant_bold_otol_tree.md)
  : Some plants chronogram

- [`problems`](http://phylotastic.org/datelife/reference/problems.md) :
  Problematic chronograms from Open Tree of Life.

- [`recover_mrcaott()`](http://phylotastic.org/datelife/reference/recover_mrcaott.md)
  : Get an mrcaott tag from an OpenTree induced synthetic tree and get
  its name and ott id

- [`relevant_curators_tabulate()`](http://phylotastic.org/datelife/reference/relevant_curators_tabulate.md)
  : Return the relevant curators for a set of studies.

- [`results_list_process()`](http://phylotastic.org/datelife/reference/results_list_process.md)
  : Take results_list and process it.

- [`run()`](http://phylotastic.org/datelife/reference/run.md) : Core
  function to generate results

- [`run_mrbayes()`](http://phylotastic.org/datelife/reference/run_mrbayes.md)
  : Runs MrBayes from R

- [`sample_trees()`](http://phylotastic.org/datelife/reference/sample_trees.md)
  : Sample trees from a file containing multiple trees. Usually from a
  bayesian analysis output trees file.

- [`some_ants_datelife_result`](http://phylotastic.org/datelife/reference/some_ants_datelife_result.md)
  : datelifeResult object of some ants

- [`subset2_search`](http://phylotastic.org/datelife/reference/subset2_search.md)
  : A list with datelifeQuery and datelifeResult objects from a search
  of taxon names from subset2_taxa

- [`subset2_taxa`](http://phylotastic.org/datelife/reference/subset2_taxa.md)
  : Long list of \>2.7k virus, bacteria, plant and animal taxon names

- [`summarize_congruifiedCalibrations()`](http://phylotastic.org/datelife/reference/summarize_congruifiedCalibrations.md)
  :

  Get summary statistics of ages in a `congruifiedCalibrations` object.

- [`summarize_datelife_result()`](http://phylotastic.org/datelife/reference/summarize_datelife_result.md)
  :

  Summarize a `datelifeResult` object.

- [`summarize_fossil_range()`](http://phylotastic.org/datelife/reference/summarize_fossil_range.md)
  : Summarize taxon age from PBDB to just a single min and max age

- [`summarize_summary_matrix()`](http://phylotastic.org/datelife/reference/summarize_summary_matrix.md)
  : Gets all ages per taxon pair from a distance matrix Internal
  function used in summary_matrix_to_phylo_all().

- [`summary(`*`<datelifeResult>`*`)`](http://phylotastic.org/datelife/reference/summary.datelifeResult.md)
  :

  Summarize a `datelifeResult` object.

- [`summary(`*`<matchedCalibrations>`*`)`](http://phylotastic.org/datelife/reference/summary.matchedCalibrations.md)
  :

  Summarize a `matchedCalibrations` object `summary.matchedCalibrations`
  gets the node age distribution from a `matchedCalibrations` object.

- [`summary_matrix_to_phylo()`](http://phylotastic.org/datelife/reference/summary_matrix_to_phylo.md)
  :

  Go from a summary matrix to an ultrametric `phylo` object.

- [`summary_matrix_to_phylo_all()`](http://phylotastic.org/datelife/reference/summary_matrix_to_phylo_all.md)
  :

  Get minimum, median, mean, midpoint, and maximum summary chronograms
  from a summary matrix of a `datelifeResult` object.

- [`summary_patristic_matrix_array()`](http://phylotastic.org/datelife/reference/summary_patristic_matrix_array.md)
  : Summarize patristic matrix array (by default, median). Used inside:
  summarize_datelife_result.

- [`threebirds_dr`](http://phylotastic.org/datelife/reference/threebirds_dr.md)
  :

  `datelifeResult` object of three birds "Rhea americana", "Pterocnemia
  pennata", and "Struthio camelus"

- [`tnrs_match()`](http://phylotastic.org/datelife/reference/tnrs_match.md)
  : Taxon name resolution service (tnrs) applied to a vector of names by
  batches

- [`tree_add_dates()`](http://phylotastic.org/datelife/reference/tree_add_dates.md)
  : Add missing taxa to a dated tree and fabricate node ages for these
  missing taxa.

- [`tree_add_nodelabels()`](http://phylotastic.org/datelife/reference/tree_add_nodelabels.md)
  : Adds labels to nodes with no assigned label

- [`tree_add_outgroup()`](http://phylotastic.org/datelife/reference/tree_add_outgroup.md)
  : Function to add an outgroup to any phylogeny, in phylo or newick
  format

- [`tree_check()`](http://phylotastic.org/datelife/reference/tree_check.md)
  : Checks if a tree is a phylo class object otherwise it uses
  input_process. Additionally it can check if tree is a chronogram with
  phylo_check

- [`tree_fix_brlen()`](http://phylotastic.org/datelife/reference/tree_fix_brlen.md)
  : Take a tree with branch lengths and fix negative or zero length
  branches.

- [`tree_from_taxonomy()`](http://phylotastic.org/datelife/reference/tree_from_taxonomy.md)
  : Gets a taxonomic tree from a vector of taxa

- [`tree_get_node_data()`](http://phylotastic.org/datelife/reference/tree_get_node_data.md)
  : Get node numbers, node names, descendant tip numbers and labels of
  nodes from any tree, and node ages from dated trees.

- [`tree_get_singleton_outgroup()`](http://phylotastic.org/datelife/reference/tree_get_singleton_outgroup.md)
  : Identify the presence of a single lineage outgroup in a phylogeny

- [`tree_node_tips()`](http://phylotastic.org/datelife/reference/tree_node_tips.md)
  : To get tip numbers descending from any given node of a tree

- [`treebase_cache`](http://phylotastic.org/datelife/reference/treebase_cache.md)
  : Information on contributors, authors, study ids and clades from
  studies with chronograms in Open tree of Life

- [`update_all_cached()`](http://phylotastic.org/datelife/reference/update_all_cached.md)
  : Update all data files as data objects for the package

- [`update_datelife_cache()`](http://phylotastic.org/datelife/reference/update_datelife_cache.md)
  : Create an updated OpenTree chronograms database object

- [`use_all_calibrations()`](http://phylotastic.org/datelife/reference/use_all_calibrations.md)
  : Date a given tree topology using a given set of congruified
  calibrations or ages

- [`use_calibrations()`](http://phylotastic.org/datelife/reference/use_calibrations.md)
  : Date a given tree topology using a combined set of given
  calibrations

- [`use_calibrations_bladj()`](http://phylotastic.org/datelife/reference/use_calibrations_bladj.md)
  : Use calibrations to date a topology with the BLADJ algorithm.

- [`use_calibrations_bladj.matchedCalibrations()`](http://phylotastic.org/datelife/reference/use_calibrations_bladj.matchedCalibrations.md)
  : Use calibrations to date a topology with the BLADJ algorithm.

- [`use_calibrations_each()`](http://phylotastic.org/datelife/reference/use_calibrations_each.md)
  : Date a given tree topology by using a given list of calibrations
  independently, to generate multiple hypothesis of time of divergence

- [`use_calibrations_pathd8()`](http://phylotastic.org/datelife/reference/use_calibrations_pathd8.md)
  : Date a tree with secondary calibrations using PATHd8

- [`use_calibrations_treePL()`](http://phylotastic.org/datelife/reference/use_calibrations_treePL.md)
  : Date a tree with initial branch lengths with treePL.
