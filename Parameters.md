*Warning: pG-lt currently doesn't run any parameter checks. Please make sure you specify expected values to avoid disappointment. For example, `thoroughness` ranges from 1-3, giving 4 will cause an error.*

## General parameters

These parameters are provided by saving them in a comma-separated text file called `parameters.csv` in every `list_folder`. All or none of the parameters may be provided. Any missing will revert to defaults. The file must have 'Parameter' and 'Value' column headings. Parameter names must match exactlty those given below. Use the default [`parameters.csv`](https://github.com/DomBennett/pG-lt/blob/master/pglt/parameters.csv) as a template.

* `nseqs`: the maximum number of sequences to download for each name for each gene. Default 100.
* `naligns`: the number of alignments to create for each gene. Default 100.
* `nphylos`: the number of phylogenies in the final trees distribution. Default 100.
* `thoroughness`: the search thoroughness for sequences on Genbank, 1 will only search within the gene field name, 2 will search within titles and 3 will search the entire record. All searches will exclude 'predicted', 'unverified' and entire genomic sequences. Default 3. (N.B. RNA sequences are not documented in Genbank in the 'gene' field name, a download thoroughness of 2 for RNA genes will result in no sequences downloaded.)
* `parentid`: the parent taxonomic ID for all names in the list given, use the [NCBI taxonomy browser](http://www.ncbi.nlm.nih.gov/Taxonomy/taxonomyhome.html/). Providing one is optional, but will improve taxonomic name resolution. Nothing given in default.
* `outgroupid`: the taxonomic ID of the user defined outgroup, again use [NCBI taxonomy browser](http://www.ncbi.nlm.nih.gov/Taxonomy/taxonomyhome.html/). By default pG-lt will search for the most sequence rich sister group to the parent ID.
* `maxtrys`: the maximum number of sequential failures to produce trees in the phylogeny stage before quitting. Default 1000.
* `rttstat`: the maximum variance in the root-to-tip distances expected for a phylogeny as measured by the coefficient of variation. Default 0.5 (as determined [here](https://github.com/DomBennett/PREDICTS-PD/blob/master/sanity_checks/rtt_stats.R))
* `constraint`: whether or not to constrain the trees by NCBI's taxonomy. 1 - without, 2 - with, 3 - both. Default 3.
* `minspecies`: the minimum number of species from which to build a tree. Minimum 5. Default 5.
* `minspecies_gene`: the minimum number of species per gene. Minimum 5. Default 5.
* `minnseqs_gene`: the minimum number of sequences per gene. Minimum 1. Default 1.
* `target_ngenes`: the target number of genes to download sequences for. pG-lt aims to download only the genes that represent as many names as possible. Sometimes there may be many genes which have sequences but represent few names. To prevent unnecessary downloads and speed the download stage set this to a low number. Default 6.
* `maxpn`: the maximum proportion of Ns (ambiguous nucleotide identities) in an acceptable sequence. Default 0.1.
* `votesize`: the size of the seed when filtering names and genes that have many matching sequences. When there are many matching sequences, instead of downloading all, the filtering step takes a random `votesize` number of sequences and aligns them. If all the sequences overlap, they are saved for the alignment step. Set a high `votesize` if you expect downloaded sequences to contain many non-overlapping sequences. Default 10.
* `maxvotetrys`: the maximum number of attempts to filter downloaded sequences by consensus voting. Default 100.
* `taxonomic_constraint`: if constraining, the ranks in the taxonomic by which to constrain. This must be named ranks in increasing order separated by hypens based on the NCBI taxonomy. Default 'family-order-class-phylum-kingdom-superkingdom'.

## Gene parameters

These parameters are provided by saving them in a comma-separated text file called `gene_parameters.csv` in every `list_folder`. Only the genes provided in `gene_parameters.csv` will be searched. For a given gene, all or none of the parameters may be provided, those that are not will be filled in using default values (provided the gene is listed in the default gene parameters). Each row must be the name of a gene and each of the headings must be parameter names. See the default [`gene_parameters.csv`](https://github.com/DomBennett/pG-lt/blob/master/pglt/gene_parameters.csv) for a template and to see defaults.

* `gene`: pG-lt name of the gene.
* `names`: alternative synonyms by which the gene is known. If you're adding a new gene, try different searches on Genbank to find alternative names.
* `group`: name of the taxonomic group that has the gene.
* `taxid`: NCBI taxonomic ID of the group.
* `minlen`: the minimum length for a sequence downloaded.
* `maxlen`: the maximum length for a sequence downloaded.
* `mingaps`: the minimum number of gaps (ignoring extensions).
* `minoverlap`: the minimum average number of overlapping sequences over the whole alignment.
* `maxfails`: the maximum number of times a sequence has participated in a failed alignment before it is dropped from the iterative alignment process.
* `maxtrys`: the maximum number of attempts to align the gene before giving up.
* `minseedsize`: the minimum size of a seed during the iterative alignment process.
* `maxseedsize`: the maximum size of a seed during the iterative alignment process.
* `maxseedtrys`: the maximum number of attempts with a seed before giving up.
* `partition`: whether to partition the gene, mt for partitioning using the mitochondrial DNA code (Eukaryotes only) or false. (Nuclear DNA code partitioning not available.)
* `type`: label of the type of gene